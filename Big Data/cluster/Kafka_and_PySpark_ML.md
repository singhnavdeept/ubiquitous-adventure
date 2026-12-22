# **Apache Kafka & PySpark MLlib — Syllabus-Aligned Coding & Practical Questions with Answers**

Structured just like [`RDD's.md`](./RDD's.md) and [`Spark.md`](./Spark.md), this file strictly covers the remaining **INT315: Cluster Computing** syllabus topics:
- **Unit V — Spark Streaming with Apache Kafka** *(CO5, Practicals 4 & 5)*
- **Unit VI — Spark ML Programming and PySpark** *(CO4, Practical 1)*
- **Unit III Bridge — Feature Extraction and Transformation** *(used directly in Spark ML pipelines)*

Every code snippet is aligned with your `big-data-lab` Docker environment (`kafka:9092`, `big-data-dev`, and `/workspace/datasets/raw/`).

---

## **PART A: Apache Kafka & Spark Streaming (Unit V)**

### **Level 1 — Kafka Fundamentals, Architecture & Installation (CLI)**

#### **Q1. Explain Apache Kafka fundamentals, Cluster Architecture, and KRaft vs. ZooKeeper mode.**

**Answer:**
- **Apache Kafka:** A distributed, fault-tolerant, high-throughput **publish-subscribe event streaming platform** that stores streams of records in durable, ordered logs.
- **Cluster Architecture Components:**
  1. **Producer:** Publishes messages `(key, value, timestamp)` to a topic.
  2. **Broker:** A Kafka server that stores topic partitions and serves client read/write requests. Multiple brokers form a cluster.
  3. **Topic:** A logical named category/feed of messages (e.g., `lab-events`).
  4. **Partition:** A topic is split into ordered, immutable append-only log segments called partitions for horizontal scalability and parallel consumption.
  5. **Offset:** A unique sequential `64-bit` ID (`0, 1, 2, ...`) assigned to each record within a partition.
  6. **Replication (Leader & Followers / ISR):** Each partition has 1 **Leader** (handles reads/writes) and $N-1$ **Followers** (replicates data). Replicas caught up with the leader form the **ISR (In-Sync Replicas)**.
  7. **Consumer & Consumer Group:** Reads messages from partitions by tracking offsets.

```mermaid
flowchart LR
    P["Producers"] -->|"Write (Key/Round-Robin)"| B["Kafka Topic: lab-events"]
    subgraph Cluster["Kafka Cluster (KRaft Mode)"]
        B --> P0["Partition 0 [0,1,2...] (Leader)"]
        B --> P1["Partition 1 [0,1,2...] (Leader)"]
    end
    P0 & P1 -->|"Pull by Offset"| CG["Consumer Group"]
```

| Feature | Legacy ZooKeeper Mode | Modern KRaft Mode (Kafka 3.x+) |
| :--- | :--- | :--- |
| **Metadata Storage** | External Apache ZooKeeper cluster | Internal `__cluster_metadata` topic via Raft |
| **Extra Service Needed?** | Yes (ZooKeeper quorum) | **No** (single system, used in `big-data-lab`) |
| **Controller Failover** | Slower | Faster, unified cluster state |

---

#### **Q2. How is Apache Kafka installed/configured in standalone or cluster mode, and how do you create, list, and describe topics via CLI?**

**Answer:**

**Standard Standalone Installation Steps:**
1. Install Java (JDK 11/17) and download Apache Kafka (`kafka_2.13-3.7.0.tgz`).
2. Format KRaft storage with a Cluster UUID:
   `KAFKA_CLUSTER_ID=$(bin/kafka-storage.sh random-uuid)`
   `bin/kafka-storage.sh format -t $KAFKA_CLUSTER_ID -c config/kraft/server.properties`
3. Start Kafka server:
   `bin/kafka-server-start.sh config/kraft/server.properties`

**Topic Management & Console CLI Commands (Runnable in your `kafka` container):**

```bash
# 1. Create a topic with 3 partitions and replication-factor 1
docker exec kafka /opt/kafka/bin/kafka-topics.sh --create \
  --if-not-exists \
  --topic lab-events \
  --bootstrap-server localhost:9092 \
  --partitions 3 \
  --replication-factor 1

# 2. List all topics
docker exec kafka /opt/kafka/bin/kafka-topics.sh --list \
  --bootstrap-server localhost:9092

# 3. Describe topic (shows PartitionCount, Leader, Replicas, ISR)
docker exec kafka /opt/kafka/bin/kafka-topics.sh --describe \
  --topic lab-events \
  --bootstrap-server localhost:9092

# 4. Console Producer & Consumer (for quick CLI testing)
docker exec -it kafka /opt/kafka/bin/kafka-console-producer.sh \
  --topic lab-events --bootstrap-server localhost:9092

docker exec -it kafka /opt/kafka/bin/kafka-console-consumer.sh \
  --topic lab-events --from-beginning --bootstrap-server localhost:9092
```

*(In `big-data-dev`, you can also use `./kafka/topics/manage_topics.sh create lab-events 2 1`.)*

**What this covers:**

- Apache Kafka installation (KRaft storage formatting + server startup).
- Topic creation, listing, inspection, and CLI console producer/consumer.

---

### **Level 2 — Producer & Consumer Messaging Model (Python)**

#### **Q3. Demonstrate a Kafka Producer in Python that sends JSON IoT sensor events keyed by `device_id` to `lab-events`, and explain how partitioning and `acks` work.**

**Answer (`kafka/producers/event_producer.py` pattern):**

```python
import os
import json
import time
import random
from datetime import datetime
from kafka import KafkaProducer

bootstrap_servers = os.environ.get("KAFKA_BOOTSTRAP_SERVERS", "kafka:9092")
topic = "lab-events"

producer = KafkaProducer(
    bootstrap_servers=bootstrap_servers,
    value_serializer=lambda v: json.dumps(v).encode("utf-8"),
    key_serializer=lambda k: k.encode("utf-8") if k else None,
    acks="all",    # Wait for leader + all ISR replicas (strongest durability)
    retries=5
)

devices = ["sensor-alpha", "sensor-beta", "sensor-gamma"]

for i in range(1, 6):
    device = random.choice(devices)
    temp = round(random.uniform(22.0, 36.0), 2)
    event = {
        "timestamp": datetime.utcnow().isoformat() + "Z",
        "device_id": device,
        "temperature": temp,
        "humidity": round(random.uniform(40.0, 80.0), 2),
        "status": "ALERT" if temp > 32.0 else "NORMAL"
    }
    future = producer.send(topic, key=device, value=event)
    meta = future.get(timeout=10)
    print(f"[{i}] Sent to {meta.topic} [partition {meta.partition} @ offset {meta.offset}] -> {event}")
    time.sleep(0.3)

producer.flush()
producer.close()
```

**Expected Output:**

```text
[1] Sent to lab-events [partition 1 @ offset 0] -> {'timestamp': '...', 'device_id': 'sensor-alpha', 'temperature': 33.4, 'humidity': 52.1, 'status': 'ALERT'}
[2] Sent to lab-events [partition 0 @ offset 0] -> {'timestamp': '...', 'device_id': 'sensor-beta', 'temperature': 25.8, 'humidity': 61.3, 'status': 'NORMAL'}
```

**What this covers:**

- **Keyed Partitioning:** Sending `key=device` hashes the key (`hash(key) % num_partitions`), ensuring all events for the same `device_id` land in the **same partition in strict chronological order**. If `key=None`, Kafka distributes messages across partitions (sticky/round-robin).
- **Producer `acks`:**
  - `acks=0`: Fire and forget (fastest, may lose data).
  - `acks=1`: Leader writes to its log and acknowledges.
  - `acks=all` (`-1`): Leader + all ISR replicas acknowledge (no data loss).

---

#### **Q4. Demonstrate a Kafka Consumer in Python and explain how Consumer Groups support both Point-to-Point (Queue) and Publish-Subscribe messaging models.**

**Answer (`kafka/consumers/event_consumer.py` pattern):**

```python
import os
import json
from kafka import KafkaConsumer

bootstrap_servers = os.environ.get("KAFKA_BOOTSTRAP_SERVERS", "kafka:9092")

consumer = KafkaConsumer(
    "lab-events",
    bootstrap_servers=bootstrap_servers,
    group_id="lab-consumer-group-1",
    auto_offset_reset="earliest",   # Read from offset 0 if no committed offset exists
    enable_auto_commit=True,
    value_deserializer=lambda x: json.loads(x.decode("utf-8")),
    consumer_timeout_ms=5000
)

for count, msg in enumerate(consumer, start=1):
    key = msg.key.decode("utf-8") if msg.key else "None"
    print(f"[{count}] Partition={msg.partition} | Offset={msg.offset} | Key={key} | Value={msg.value}")

consumer.close()
```

**How Kafka's Messaging Model Works (Exam Favorite!):**

| Scenario | Consumer Group Setup | Messaging Pattern | Behavior |
| :--- | :--- | :--- | :--- |
| **Load Balancing** | Multiple consumers share the **same `group_id`** | **Point-to-Point (Queue)** | Each partition is assigned to **one** consumer in the group; each message is processed once. |
| **Broadcasting** | Consumers use **different `group_id`s** | **Publish-Subscribe** | Every group independently receives **all** messages in the topic. |

*(Rule: Maximum parallel active consumers in a single group = number of partitions in the topic.)*

---

### **Level 3 — Integration of Apache Kafka with Spark Structured Streaming**

#### **Q5. Build a Spark Structured Streaming job that reads live JSON events from Kafka topic `lab-events`, parses the JSON payload with a `StructType` schema, computes per-device temperature/humidity aggregations, and writes output to the console with checkpointing.**

**Answer (`pyspark/streaming/kafka_streaming_unit5.py`):**

```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import from_json, col, avg, max as spark_max, count
from pyspark.sql.types import StructType, StructField, StringType, DoubleType

spark = (SparkSession.builder
         .appName("KafkaStructuredStreaming")
         .master("local[*]")
         .config("spark.sql.shuffle.partitions", "2")
         .getOrCreate())

spark.sparkContext.setLogLevel("WARN")

# 1. Define JSON payload schema
event_schema = StructType([
    StructField("timestamp", StringType(), True),
    StructField("device_id", StringType(), True),
    StructField("temperature", DoubleType(), True),
    StructField("humidity", DoubleType(), True),
    StructField("status", StringType(), True)
])

# 2. Read stream from Kafka
kafka_df = (spark.readStream
            .format("kafka")
            .option("kafka.bootstrap.servers", "kafka:9092")
            .option("subscribe", "lab-events")
            .option("startingOffsets", "earliest")
            .option("failOnDataLoss", "false")
            .load())

# 3. Cast binary value -> STRING, then parse JSON
parsed_df = (kafka_df
             .selectExpr("CAST(key AS STRING) AS msg_key", "CAST(value AS STRING) AS json_value")
             .select(from_json(col("json_value"), event_schema).alias("data"))
             .select("data.*"))

# 4. Streaming aggregation per device
agg_df = parsed_df.groupBy("device_id").agg(
    count("*").alias("event_count"),
    avg("temperature").alias("avg_temp"),
    spark_max("temperature").alias("max_temp"),
    avg("humidity").alias("avg_humidity")
)

# 5. Write stream to console with checkpointing
query = (agg_df.writeStream
         .outputMode("complete")
         .format("console")
         .option("truncate", "false")
         .option("checkpointLocation", "/tmp/spark-kafka-checkpoint")
         .start())

query.awaitTermination(30)
query.stop()
spark.stop()
```

**Expected Output (Micro-batch table):**

```text
-------------------------------------------
Batch: 0
-------------------------------------------
+------------+-----------+--------+--------+------------+
|device_id   |event_count|avg_temp|max_temp|avg_humidity|
+------------+-----------+--------+--------+------------+
|sensor-alpha|4          |29.85   |33.4    |56.20       |
|sensor-beta |3          |25.40   |28.1    |62.10       |
+------------+-----------+--------+--------+------------+
```

**What this covers:**

- `spark.readStream.format("kafka")` — subscribes to Kafka as an unbounded DataFrame.
- `CAST(value AS STRING)` + `from_json(...)` — decodes Kafka's raw `byte[]` payload.
- `checkpointLocation` — stores processed Kafka offsets & state so the job recovers cleanly on restart.

---

#### **Q6. Filter `ALERT` events (`temperature > 32.0`) from a Kafka stream in `append` mode, and explain the 3 Spark Structured Streaming Output Modes plus Kafka ingestion & pipeline patterns.**

**Answer (PySpark — Stateless Filter Stream in `append` mode):**

```python
alerts_df = parsed_df.filter(col("temperature") > 32.0)

alert_query = (alerts_df.writeStream
               .outputMode("append")
               .format("console")
               .option("truncate", "false")
               .option("checkpointLocation", "/tmp/spark-alert-checkpoint")
               .start())
```

**1. Streaming Output Modes:**

| Output Mode | What Gets Written Each Trigger | Allowed Queries |
| :--- | :--- | :--- |
| **`append`** (Default) | Only **new** rows appended since last trigger | Stateless (`select`, `filter`), or windowed aggregations with `withWatermark()` |
| **`complete`** | The **entire** updated result table | Aggregations (`groupBy`), not supported without aggregation |
| **`update`** | Only rows that **changed** since last trigger | Aggregations or stateless queries |

**2. Kafka Pipeline & Ingestion Patterns (Unit V Syllabus):**

- **Standard Kafka Pipeline:**
  `Data Sources (IoT / Web Apps / DBs) -> Kafka Producer -> Kafka Topic (Partitions) -> Spark Structured Streaming -> Sink (Parquet / Data Lake / DB / Alerts)`.
- **Key Ingestion Patterns:**
  1. **Direct Event / Telemetry Ingestion:** Apps or IoT devices push JSON/Avro events directly via Kafka Producer API.
  2. **Log Aggregation:** Agents (Filebeat / Fluentd) tail server logs into Kafka topics for centralized real-time parsing.
  3. **Change Data Capture (CDC):** Connectors (Kafka Connect / Debezium) stream database `INSERT/UPDATE/DELETE` row changes into Kafka.
  4. **Lambda vs. Kappa Architecture:**
     - **Lambda:** Separate Batch layer (historical accuracy) + Speed layer (real-time views) merged at query time.
     - **Kappa:** Unified streaming-only pipeline using Kafka's retained log as the single source of truth (replay from offset 0 when reprocessing).

---

## **PART B: Feature Extraction & PySpark Machine Learning (Unit III Bridge + Unit VI)**

### **Level 4 — ML Concepts, Feature Extraction & Feature Transformation**

#### **Q7. Explain `spark.mllib` vs `spark.ml`, Machine Learning techniques, and the core Spark ML concepts (`DataFrame`, `Transformer`, `Estimator`, `Pipeline`, `Evaluator`).**

**Answer:**

**1. Techniques of Machine Learning:**

| Technique | Input Data | Goal | Syllabus Algorithms |
| :--- | :--- | :--- | :--- |
| **Supervised — Regression** | Labeled `(X, continuous y)` | Predict a numeric quantity | Linear Regression |
| **Supervised — Classification** | Labeled `(X, discrete class y)` | Predict a category (`0/1`, spam/ham) | Logistic Regression, Decision Tree, SVM (`LinearSVC`), Naive Bayes |
| **Unsupervised — Clustering** | Unlabeled `X` only | Group similar records | K-Means |
| **Reinforcement Learning** | Environment states + rewards | Learn optimal policy via trial & error | *(Concept only)* |

**2. Legacy `spark.mllib` vs. Modern `spark.ml`:**

| Aspect | `spark.mllib` (Legacy) | `spark.ml` (Modern Standard) |
| :--- | :--- | :--- |
| **Data Structure** | Raw RDDs (`LabeledPoint`, `Vector`) | **DataFrames** (Catalyst + Tungsten) |
| **Workflow API** | Manual function calls | Unified **`Pipeline`** API |
| **Status** | Maintenance mode since Spark 2.0 | Primary actively developed API |

**3. Key Concepts of Spark ML:**
- **`DataFrame`:** Stores feature columns, labels, and predictions.
- **`Transformer` (`.transform(df)`):** Takes a DataFrame and returns a new DataFrame with an added column (e.g., `VectorAssembler`, `StandardScaler`, or a trained `Model`).
- **`Estimator` (`.fit(df)`):** Learns parameters from training data and outputs a `Transformer` (Model) (e.g., `LinearRegression`, `KMeans`).
- **`Pipeline` (`Pipeline(stages=[...])`):** Chains multiple Transformers and Estimators into one clean, leak-free workflow.
- **`Evaluator` (`.evaluate(preds)`):** Measures model quality (`RegressionEvaluator`, `MulticlassClassificationEvaluator`, `ClusteringEvaluator`).

---

#### **Q8. Demonstrate Feature Extraction (`Tokenizer`, `HashingTF`, `IDF`) on text reviews and Feature Transformation (`StringIndexer`, `OneHotEncoder`, `VectorAssembler`, `StandardScaler`) on tabular data.**

**Answer (PySpark):**

```python
from pyspark.sql import SparkSession
from pyspark.ml import Pipeline
from pyspark.ml.feature import (
    Tokenizer, StopWordsRemover, HashingTF, IDF,
    StringIndexer, OneHotEncoder, VectorAssembler, StandardScaler
)

spark = SparkSession.builder.appName("FeatureEngineering").master("local[*]").getOrCreate()

# --- PART 1: Text Feature Extraction (TF-IDF) ---
docs = spark.createDataFrame([
    (0, "Apache Spark is fast and distributed"),
    (1, "Kafka streams real time events to Spark")
], ["id", "text"])

tokenizer = Tokenizer(inputCol="text", outputCol="words")
remover = StopWordsRemover(inputCol="words", outputCol="filtered")
hashing_tf = HashingTF(inputCol="filtered", outputCol="raw_features", numFeatures=64)
idf = IDF(inputCol="raw_features", outputCol="tfidf_features")

tfidf_df = Pipeline(stages=[tokenizer, remover, hashing_tf, idf]).fit(docs).transform(docs)
tfidf_df.select("id", "filtered", "tfidf_features").show(truncate=False)

# --- PART 2: Tabular Feature Transformation ---
people = spark.createDataFrame([
    ("CS", 22, 8.9),
    ("IT", 24, 9.2),
    ("EC", 21, 7.8)
], ["dept", "age", "cgpa"])

indexer = StringIndexer(inputCol="dept", outputCol="dept_idx")
encoder = OneHotEncoder(inputCols=["dept_idx"], outputCols=["dept_vec"])
assembler = VectorAssembler(inputCols=["dept_vec", "age", "cgpa"], outputCol="raw_num_features")
scaler = StandardScaler(inputCol="raw_num_features", outputCol="features", withMean=True, withStd=True)

transformed = Pipeline(stages=[indexer, encoder, assembler, scaler]).fit(people).transform(people)
transformed.select("dept", "dept_idx", "features").show(truncate=False)
```

**What this covers:**

- **Feature Extraction:** `Tokenizer` -> `StopWordsRemover` -> `HashingTF` + `IDF` (converts raw text into TF-IDF numeric vectors).
- **Feature Transformation:** `StringIndexer` (string -> index), `OneHotEncoder` (index -> binary vector), `VectorAssembler` (combines columns into a single `"features"` vector), `StandardScaler` (zero mean, unit variance).

---

### **Level 5 — Spark ML Algorithms in PySpark (All 6 Syllabus Models)**

#### **Q9. Build a `LinearRegression` pipeline on `housing.csv` to predict house `price`, and evaluate it using RMSE, MAE, and $R^2$.**

**Answer (PySpark — from `spark_ml_unit6.py`):**

```python
from pyspark.sql import SparkSession
from pyspark.ml import Pipeline
from pyspark.ml.feature import VectorAssembler, StandardScaler
from pyspark.ml.regression import LinearRegression
from pyspark.ml.evaluation import RegressionEvaluator

spark = SparkSession.builder.appName("Unit6-LinearRegression").master("local[*]").getOrCreate()
housing_df = spark.read.csv("/workspace/datasets/raw/housing.csv", header=True, inferSchema=True)

feature_cols = ["sqft", "bedrooms", "bathrooms", "age_years"]
assembler = VectorAssembler(inputCols=feature_cols, outputCol="raw_features")
scaler = StandardScaler(inputCol="raw_features", outputCol="features", withStd=True, withMean=True)
lr = LinearRegression(featuresCol="features", labelCol="price", maxIter=20, regParam=0.1)

pipeline_lr = Pipeline(stages=[assembler, scaler, lr])
train_h, test_h = housing_df.randomSplit([0.8, 0.2], seed=42)

model_lr = pipeline_lr.fit(train_h)
pred_lr = model_lr.transform(test_h)

pred_lr.select("sqft", "bedrooms", "price", "prediction").show(5)

rmse = RegressionEvaluator(labelCol="price", predictionCol="prediction", metricName="rmse").evaluate(pred_lr)
mae  = RegressionEvaluator(labelCol="price", predictionCol="prediction", metricName="mae").evaluate(pred_lr)
r2   = RegressionEvaluator(labelCol="price", predictionCol="prediction", metricName="r2").evaluate(pred_lr)

print(f"RMSE: {rmse:,.2f} | MAE: {mae:,.2f} | R2: {r2:.4f}")
```

**Formulas & Interpretation (Exam Must-Know):**
- **MAE:** $\frac{1}{n}\sum |y_i - \hat{y}_i|$ (average absolute error in target units).
- **RMSE:** $\sqrt{\frac{1}{n}\sum (y_i - \hat{y}_i)^2}$ (penalizes large errors more heavily).
- **$R^2$:** $1 - \frac{\sum (y_i - \hat{y}_i)^2}{\sum (y_i - \bar{y})^2}$ (closer to `1.0` = better fit).

---

#### **Q10. Train a `LogisticRegression` classifier on `customer_churn.csv` and compute the Confusion Matrix (`TP, FP, FN, TN`), Accuracy, Precision, Recall, and F1-Score.**

**Answer (PySpark):**

```python
from pyspark.sql.functions import col
from pyspark.ml import Pipeline
from pyspark.ml.feature import VectorAssembler
from pyspark.ml.classification import LogisticRegression
from pyspark.ml.evaluation import MulticlassClassificationEvaluator

churn_df = spark.read.csv("/workspace/datasets/raw/customer_churn.csv", header=True, inferSchema=True)
churn_features = ["account_age_months", "monthly_charges", "total_charges", "support_tickets", "contract_long"]

assembler = VectorAssembler(inputCols=churn_features, outputCol="features")
train_c, test_c = churn_df.randomSplit([0.7, 0.3], seed=42)

logr = LogisticRegression(featuresCol="features", labelCol="churn", maxIter=20)
model_logr = Pipeline(stages=[assembler, logr]).fit(train_c)
preds = model_logr.transform(test_c)

preds.select("churn", "probability", "prediction").show(5, truncate=False)

acc = MulticlassClassificationEvaluator(labelCol="churn", predictionCol="prediction", metricName="accuracy").evaluate(preds)
f1  = MulticlassClassificationEvaluator(labelCol="churn", predictionCol="prediction", metricName="f1").evaluate(preds)

tp = preds.filter((col("churn") == 1) & (col("prediction") == 1.0)).count()
tn = preds.filter((col("churn") == 0) & (col("prediction") == 0.0)).count()
fp = preds.filter((col("churn") == 0) & (col("prediction") == 1.0)).count()
fn = preds.filter((col("churn") == 1) & (col("prediction") == 0.0)).count()

print(f"Accuracy: {acc * 100:.2f}% | F1-Score: {f1:.4f}")
print(f"Confusion Matrix -> TP={tp}, FP={fp}, FN={fn}, TN={tn}")
```

**Confusion Matrix & Formulas:**

```text
                    Predicted: 0      Predicted: 1
Actual: 0              TN                FP  (False Alarm)
Actual: 1              FN (Missed)       TP
```

- **Accuracy** $= \frac{TP + TN}{TP + TN + FP + FN}$
- **Precision** $= \frac{TP}{TP + FP}$
- **Recall** $= \frac{TP}{TP + FN}$
- **F1-Score** $= 2 \times \frac{\text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}}$

---

#### **Q11. Compare Decision Tree, Support Vector Machine (`LinearSVC`), and Naive Bayes classifiers on `customer_churn.csv` using `spark.ml` Pipelines.**

**Answer (PySpark — from `spark_ml_unit6.py`):**

```python
from pyspark.ml.classification import DecisionTreeClassifier, LinearSVC, NaiveBayes

models = {
    "Decision Tree": DecisionTreeClassifier(featuresCol="features", labelCol="churn", maxDepth=4),
    "Linear SVM":    LinearSVC(featuresCol="features", labelCol="churn", maxIter=20),
    "Naive Bayes":   NaiveBayes(featuresCol="features", labelCol="churn", modelType="multinomial")
}

acc_eval = MulticlassClassificationEvaluator(labelCol="churn", predictionCol="prediction", metricName="accuracy")
f1_eval  = MulticlassClassificationEvaluator(labelCol="churn", predictionCol="prediction", metricName="f1")

for name, clf in models.items():
    pipe = Pipeline(stages=[assembler, clf])
    preds = pipe.fit(train_c).transform(test_c)
    print(f"[{name}] Accuracy={acc_eval.evaluate(preds)*100:.2f}% | F1={f1_eval.evaluate(preds):.4f}")
```

**Key Theory Differences (Viva Favorite!):**
- **Decision Tree:** Splits features recursively using Gini impurity / Entropy; handles non-linear boundaries; no scaling needed.
- **SVM (`LinearSVC`):** Finds the **maximum-margin** hyperplane separating two classes (`0` and `1`); works well on high-dimensional spaces.
- **Naive Bayes:** Probabilistic classifier using Bayes' theorem assuming feature independence; **requires non-negative (`>= 0`) features**!

---

#### **Q12. Perform Unsupervised Clustering using `KMeans` (`k = 3`) on `customer_segments.csv`, print cluster centroids and counts, and evaluate using Silhouette Score.**

**Answer (PySpark — from `spark_ml_unit6.py`):**

```python
from pyspark.ml.feature import VectorAssembler
from pyspark.ml.clustering import KMeans
from pyspark.ml.evaluation import ClusteringEvaluator

seg_df = spark.read.csv("/workspace/datasets/raw/customer_segments.csv", header=True, inferSchema=True)

seg_assembler = VectorAssembler(
    inputCols=["annual_income_k", "spending_score_1_to_100"],
    outputCol="features"
)
assembled_seg = seg_assembler.transform(seg_df)

kmeans = KMeans(featuresCol="features", predictionCol="cluster", k=3, seed=42)
model_km = kmeans.fit(assembled_seg)
pred_km = model_km.transform(assembled_seg)

print("Cluster Centroids (Income, Spending Score):")
for i, center in enumerate(model_km.clusterCenters()):
    print(f"  Cluster {i}: {center}")

silhouette = ClusteringEvaluator(
    featuresCol="features", predictionCol="cluster", metricName="silhouette"
).evaluate(pred_km)

print(f"Silhouette Score: {silhouette:.4f}")
pred_km.groupBy("cluster").count().show()
```

**What this covers:**

- Unsupervised learning (`KMeans` has no `labelCol`, only `featuresCol` and `predictionCol="cluster"`).
- **Silhouette Score** ranges from `-1` to `+1` (closer to `+1` means dense, well-separated clusters).

---

#### **Q13. Compute the Pearson Correlation Matrix in PySpark (`Correlation.corr`) and show how to generate a Correlation Heatmap.**

**Answer (PySpark + Seaborn):**

```python
from pyspark.ml.feature import VectorAssembler
from pyspark.ml.stat import Correlation
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

housing_df = spark.read.csv("/workspace/datasets/raw/housing.csv", header=True, inferSchema=True)
cols = ["sqft", "bedrooms", "bathrooms", "age_years", "price"]

vec_df = VectorAssembler(inputCols=cols, outputCol="corr_features").transform(housing_df)
corr_matrix = Correlation.corr(vec_df, "corr_features", method="pearson").head()[0].toArray()

print("Pearson Correlation Matrix:")
print(corr_matrix)

# Convert small N x N matrix to Pandas DataFrame and plot Correlation Heatmap
corr_pd = pd.DataFrame(corr_matrix, index=cols, columns=cols)
plt.figure(figsize=(7, 5))
sns.heatmap(corr_pd, annot=True, cmap="coolwarm", fmt=".2f")
plt.title("Housing Features Correlation Heatmap")
plt.savefig("/tmp/correlation_heatmap.png")
```

**What this covers:**

- `Correlation.corr(df, "corr_features", method="pearson")` — computes distributed correlation across Spark workers.
- Pearson coefficient $r \in [-1, +1]$: `+1` = strong positive linear correlation, `0` = no linear correlation, `-1` = strong negative linear correlation.
- Correlation heatmaps help spot strongly predictive features and **multicollinearity** before training regression/classification models.

---

## **Quick Revision: Kafka & PySpark ML Reference Table**

| Component / Class | Unit | Purpose |
| :--- | :--- | :--- |
| `KafkaProducer(..., key_serializer, value_serializer)` | Unit V | Sends serialized records to Kafka topic |
| `KafkaConsumer(..., group_id, auto_offset_reset)` | Unit V | Reads records by partition/offset in consumer groups |
| `kafka-topics.sh --create / --list / --describe` | Unit V | Manages topics, partitions, replicas, ISR |
| `spark.readStream.format("kafka")` | Unit V | Reads live Kafka stream as DataFrame |
| `from_json(col("value"), schema)` | Unit V | Parses JSON payload into structured columns |
| `writeStream.outputMode("complete" \| "append" \| "update")` | Unit V | Controls streaming sink output behavior |
| `option("checkpointLocation", path)` | Unit V | Saves stream offsets & state for fault tolerance |
| `Tokenizer`, `HashingTF`, `IDF` | Unit III/VI | Text feature extraction (TF-IDF) |
| `StringIndexer`, `OneHotEncoder` | Unit III/VI | Categorical feature encoding |
| `VectorAssembler`, `StandardScaler` | Unit III/VI | Merges & standardizes features into `"features"` vector |
| `Pipeline(stages=[...])` | Unit VI | Chains transformers & estimators (`fit` -> `transform`) |
| `LinearRegression` | Unit VI | Continuous regression (`RMSE`, `MAE`, `R2`) |
| `LogisticRegression`, `DecisionTreeClassifier`, `LinearSVC`, `NaiveBayes` | Unit VI | Classification (`Accuracy`, `F1`, Confusion Matrix) |
| `KMeans` | Unit VI | Unsupervised clustering (`clusterCenters()`, Silhouette) |
| `Correlation.corr(..., "pearson")` | Unit VI | Computes feature correlation matrix for heatmaps |

---

## **What I Would Prioritise for Tomorrow's Exam**

1. **Q1 & Q4** — Kafka Cluster Architecture (Broker, Topic, Partition, Offset, ISR, KRaft vs. ZooKeeper) and Consumer Groups (Queue vs. Pub-Sub).
2. **Q5 & Q6** — Spark Structured Streaming pipeline (`readStream` -> `from_json` -> `groupBy` -> `writeStream`) + `append` / `complete` / `update` modes + Lambda vs. Kappa.
3. **Q7 & Q8** — `spark.ml` vs `spark.mllib`, `Transformer` / `Estimator` / `Pipeline`, and `VectorAssembler` + `StandardScaler`.
4. **Q9, Q10 & Q12** — Linear Regression (`RMSE`, `MAE`, $R^2$), Logistic Regression + Confusion Matrix (`TP/FP/FN/TN`, Accuracy/Precision/Recall/F1), and K-Means (`clusterCenters`, Silhouette).
5. **Q11 & Q13** — Differences between Decision Tree, `LinearSVC` (SVM), and Naive Bayes (`>= 0` constraint), plus Pearson Correlation Matrix / Heatmap.
