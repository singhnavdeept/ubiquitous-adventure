# Unit 5: Spark Streaming with Apache Kafka

> **Course:** INT315 – Cluster Computing | **Course Outcome:** CO5 (Analyze workflows, processing and analysis of big data using Apache Spark)
>
> **Official Syllabus Topics:**
> Fundamentals of Apache Kafka • Apache Kafka Cluster Architecture • Apache Kafka Installation • Integration of Apache Kafka with Spark • Producer & consumer messaging model • Kafka pipeline • Ingestion patterns
>
> **Environment Note (IMPORTANT):** Your teacher's PPT shows **Apache Kafka with ZooKeeper** on Windows (`.bat`). Your Docker lab (`big-data-lab`) runs **Apache Kafka 3.7.0 in KRaft mode** (no ZooKeeper!) on Linux with hostname `kafka:9092` inside Docker (`localhost:9094` from host) and **Spark 3.5.3** with pre-bundled Kafka JARs in `/workspace/jars/`. **Both modes are explained here** so you are ready for theory exams AND Docker practicals.
>
> **Source Transparency:** Primary content comes from `unit 5 kafka.pptx`, `Option A.docx`, `apache kafka steps.txt`, and `KAFKA-SPARK INTEGRATION.txt`. Sections marked **[Additional Clarification]** supply formal syllabus details (e.g., KRaft vs ZooKeeper, formal ingestion patterns, output modes) where teacher slides are brief.

---

## Quick Key Terms (Glossary)

| Term | Simple Meaning |
| :--- | :--- |
| **Event / Message** | A single piece of data sent to Kafka (e.g., a sensor reading or order event). |
| **Producer** | Application that **sends (publishes)** messages to a Kafka topic. |
| **Consumer** | Application that **reads (subscribes)** to messages from a Kafka topic. |
| **Topic** | A named category/channel storing related messages (e.g., `orders`, `sensor-data`). |
| **Partition** | An ordered, immutable log splitting a topic so data can be processed in parallel. |
| **Offset** | A unique sequential ID (`0, 1, 2, ...`) given to every message inside a partition. |
| **Broker** | A Kafka server that stores topic partitions and serves producers/consumers. |
| **Consumer Group** | A team of consumers sharing partitions of a topic to process messages in parallel. |
| **Consumer Lag** | How many messages a consumer is behind the latest message in a partition. |
| **ZooKeeper / KRaft** | Metadata managers that track active brokers and elect partition leaders. |
| **Retention Period** | How long Kafka keeps messages on disk (even after consumers have read them). |

---

## 1. Fundamentals of Apache Kafka

1. **Definition:** **Apache Kafka** is an open-source **distributed event streaming platform** built to ingest, store, and process huge real-time data feeds between producers and consumers with **high throughput, low latency, durability, and fault tolerance**. Originally created at **LinkedIn**, it is now an Apache project.
2. **Why do we need it? (Tightly Coupled vs. Decoupled):**
   In older tightly coupled systems, every source app connected directly to every destination app (messy and fragile). Kafka acts as a **central, durable buffer** between senders and receivers.
3. **The Newspaper Analogy (from teacher PPT — great for exams!):**
   - **Producers** → Writers who create news articles (messages).
   - **Topics** → Newspaper sections (`Sports`, `Politics`, `Business`).
   - **Partitions** → Multiple printing presses working in parallel.
   - **Brokers** → Printing and distribution centers (servers).
   - **Consumers** → Readers who subscribe to sections they like.
   - **Retention (Back Issues)** → Multiple readers can read the same paper, and past issues stay available for a set period.
   - **ZooKeeper / Controller** → Editor-in-Chief managing presses and reassigning work if one fails.
4. **Core Characteristics (from teacher PPT):**
   - **Durability:** Log-based disk storage retains messages safely.
   - **Scalability:** Scales horizontally by adding more brokers and partitions.
   - **Fault Tolerance:** Replicates partitions across multiple brokers (Leader + Followers).
   - **High Performance:** Handles millions of messages per second.
5. **Real-life company examples:** LinkedIn (activity tracking), Uber (live rides), Netflix (log aggregation & recommendations), banks (real-time fraud alerts), e-commerce (`Orders`, `Payments`, `Shipping` topics).
6. **Advantages and limitations:**
   - **Advantages:** Decouples apps, ultra-high throughput, fault-tolerant replication, replayable offsets, multiple independent consumers.
   - **Limitations:** Operational complexity to tune clusters, not designed as a general-purpose SQL database or long-term warehouse.
7. **Exam answer:** Apache Kafka is a distributed event streaming platform created by LinkedIn that decouples data producers and consumers using topics, partitions, and brokers. It provides high throughput, low latency, durability (log retention), scalability, and fault tolerance (replication).

---

## 2. Apache Kafka Cluster Architecture

### 2.1 Kafka Architecture Diagram

```mermaid
flowchart LR
    P1["Producer 1 (Sensors / Apps)"]
    P2["Producer 2 (Web Logs)"]

    subgraph Cluster["Kafka Cluster"]
        subgraph B1["Broker 1 (Leader P0)"]
            T0["Topic: sensor-data | Partition 0 [0,1,2,3]"]
            T1R["Partition 1 (Follower Replica)"]
        end
        subgraph B2["Broker 2 (Leader P1)"]
            T1["Topic: sensor-data | Partition 1 [0,1,2]"]
            T0R["Partition 0 (Follower Replica)"]
        end
        COORD["Cluster Metadata: ZooKeeper (older) / KRaft Controller (3.7+)"]
    end

    subgraph CG["Consumer Group: analytics-group"]
        C1["Consumer 1 (reads P0)"]
        C2["Consumer 2 (reads P1)"]
    end

    P1 -->|"Write (key / round-robin)"| T0
    P2 -->|"Write (key / round-robin)"| T1
    T0 -.->|"Replicate"| T0R
    T1 -.->|"Replicate"| T1R
    COORD -.->|"Health & Leader Election"| B1
    COORD -.->|"Health & Leader Election"| B2
    T0 -->|"Pull (track offset)"| C1
    T1 -->|"Pull (track offset)"| C2
```

**Component Explanation:**
- **Producer:** Pushes messages asynchronously to a topic. Chooses partition using a **key** (same key → same partition) or **round-robin** if no key is given.
- **Topic:** Logical category name (e.g., `sensor-data`). Multiple producers and consumers can use it simultaneously.
- **Partition:** Physical subdivision of a topic — an **ordered, immutable append-only log**. Enables parallel reads and writes.
- **Offset:** Unique integer ID inside each partition (`0, 1, 2, ...`). Messages are never deleted right after reading; they stay until the retention period expires.
- **Broker:** A Kafka server with a unique ID that stores partition logs. For each partition, **one broker is the Leader** (handles read/write) and others are **Followers** (keep backup copies for fault tolerance).
- **Consumer & Consumer Group:** Consumers pull messages and track progress via committed **offsets**. Within one group, each partition is read by **at most one consumer** for parallel load balancing.
- **ZooKeeper / KRaft Controller:** Tracks broker health, metadata, and elects a new Leader if a broker crashes.

### 2.2 Kafka Message Structure (Record)

| Field | Meaning |
| :--- | :--- |
| **Key** | Optional identifier used to route related messages to the **same partition** (e.g., `device_id`) |
| **Value** | The actual message payload (e.g., JSON string `{"temp": 29.5}` or plain text `"30"`) |
| **Offset** | Unique sequential ID assigned automatically by Kafka inside that partition |
| **Timestamp** | Time when the event was created/appended **[Additional Clarification]** |

### 2.3 ZooKeeper Mode vs. KRaft Mode **[Additional Clarification]**

| Feature | ZooKeeper Mode (Teacher PPT) | KRaft Mode (Your Docker Lab — Kafka 3.7) |
| :--- | :--- | :--- |
| **Metadata Storage** | External **Apache ZooKeeper** service | Built directly inside Kafka (**Raft** quorum) |
| **Extra Process Needed?** | Yes — must start ZooKeeper **before** Kafka | **No** — only start Kafka! |
| **Failure Recovery** | Slower controller failover | Faster, simpler recovery |
| **Status** | Legacy / deprecated in newer Kafka | Modern default (Kafka 3.3+ / 3.7.0) |

---

## 3. Producer & Consumer Messaging Model

### 3.1 Offset Tracking & Consumer Groups Diagram

```mermaid
flowchart LR
    subgraph Topic["Topic: partition-demo (3 Partitions)"]
        P0["Partition 0: [0, 1, 2, 3]"]
        P1["Partition 1: [0, 1, 2]"]
        P2["Partition 2: [0, 1, 2, 3, 4]"]
    end

    subgraph G1["Group A: analytics-group (Shares Work)"]
        A1["Consumer A1"]
        A2["Consumer A2"]
    end

    subgraph G2["Group B: alert-group (Reads Independently)"]
        B1["Consumer B1"]
    end

    P0 --> A1
    P1 --> A1
    P2 --> A2
    P0 --> B1
    P1 --> B1
    P2 --> B1
```

**Golden Rule (from `Option A.docx`):**
- **Same Consumer Group ID:** Consumers **share the work** (each partition goes to at most one consumer in the group → load balancing).
- **Different Consumer Group IDs:** **Each group reads the entire topic independently** (like two separate apps: analytics dashboard + fraud alert system).

### 3.2 Reading Options (from `Option A.docx`)

| Option | Behavior | When to Use |
| :--- | :--- | :--- |
| **Default (no flag)** | Reads **only new messages** arriving after start | Live monitoring |
| **`--from-beginning`** | Reads **all retained messages** from offset `0` | Testing / replaying past data |
| **`--group my-group`** | **Remembers committed offset**; resumes after restart | Real production / fault recovery |

**Consumer Offset Example:**
If Partition 0 has offsets `0→28°C, 1→29°C, 2→30°C, 3→31°C` and your consumer committed offset `2`, after restart it reads **offset `3`** next!

---

## 4. Apache Kafka Installation & CLI Commands

### 4.1 Native Installation Steps — Teacher's Windows Steps (from `apache kafka steps.txt` & `unit 5 kafka.pptx`)
1. Download and extract Apache Kafka archive (e.g., `C:\kafka\kafka_2.13-3.9.0`).
2. Configure environment variables (`PATH` / `JAVA_HOME`).
3. Edit `config/zookeeper.properties` (`dataDir=...`) and `config/server.properties` (`log.dirs=...`).
4. **Start ZooKeeper** (Terminal 1):
   ```bat
   .\bin\windows\zookeeper-server-start.bat .\config\zookeeper.properties
   ```
5. **Start Kafka Broker** (Terminal 2):
   ```bat
   .\bin\windows\kafka-server-start.bat .\config\server.properties
   ```
6. **Verify / Run CLI commands** (Terminal 3): create topic, start producer, start consumer.

*(On Linux native ZooKeeper install, replace `.\bin\windows\*.bat` with `./bin/*.sh`.)*

### 4.2 Your Docker Lab Setup (KRaft Mode — No ZooKeeper!)
```bash
# Start Spark + Kafka + Kafka UI (from big-data-lab directory)
./scripts/lab-up.sh streaming
# OR start everything (Spark + Kafka + JupyterLab)
./scripts/lab-up.sh all

# Open Kafka Web UI in browser:
#   http://localhost:8088
```

### 4.3 Essential Kafka CLI Commands (Both Docker/Linux & Windows)

| Task | Docker Lab (`kafka` container) | Native Windows (Teacher PPT) |
| :--- | :--- | :--- |
| **Create Topic (3 partitions)** | `docker exec -it kafka /opt/kafka/bin/kafka-topics.sh --create --topic sensor-data --partitions 3 --bootstrap-server kafka:9092` | `.\bin\windows\kafka-topics.bat --create --topic sensor-data --partitions 3 --bootstrap-server localhost:9092` |
| **List Topics** | `docker exec -it kafka /opt/kafka/bin/kafka-topics.sh --list --bootstrap-server kafka:9092` | `.\bin\windows\kafka-topics.bat --list --bootstrap-server localhost:9092` |
| **Describe Topic** | `docker exec -it kafka /opt/kafka/bin/kafka-topics.sh --describe --topic sensor-data --bootstrap-server kafka:9092` | `.\bin\windows\kafka-topics.bat --describe --topic sensor-data --bootstrap-server localhost:9092` |
| **Delete Topic** | `docker exec -it kafka /opt/kafka/bin/kafka-topics.sh --delete --topic sensor-data --bootstrap-server kafka:9092` | `.\bin\windows\kafka-topics.bat --delete --topic sensor-data --bootstrap-server localhost:9092` |
| **Console Producer** | `docker exec -it kafka /opt/kafka/bin/kafka-console-producer.sh --topic sensor-data --bootstrap-server kafka:9092` | `.\bin\windows\kafka-console-producer.bat --topic sensor-data --bootstrap-server localhost:9092` |
| **Console Consumer (from start)** | `docker exec -it kafka /opt/kafka/bin/kafka-console-consumer.sh --topic sensor-data --from-beginning --bootstrap-server kafka:9092` | `.\bin\windows\kafka-console-consumer.bat --topic sensor-data --from-beginning --bootstrap-server localhost:9092` |
| **Consumer Group Status / Lag** | `docker exec -it kafka /opt/kafka/bin/kafka-consumer-groups.sh --describe --group analytics-group --bootstrap-server kafka:9092` | `.\bin\windows\kafka-consumer-groups.bat --describe --group analytics-group --bootstrap-server localhost:9092` |

*(Shortcut inside `big-data-dev`: you can also use `./kafka/topics/manage_topics.sh create lab-events 2 1`, `list`, `describe lab-events`, `delete lab-events`!)*

---

## 5. Integration of Apache Kafka with Spark (Structured Streaming)

### 5.1 Spark + Kafka Integration Pipeline Diagram

```mermaid
flowchart LR
    SRC["Sources (IoT Sensors / Producer App)"] -->|"Send Events"| KAFKA["Apache Kafka Broker (Topic: lab-events / temp)"]
    KAFKA -->|"spark.readStream (format: kafka)"| SPARK["Spark Structured Streaming Engine"]
    SPARK -->|"CAST value AS STRING / Parse JSON / Window & Agg"| PROC["Aggregated Stream DataFrame"]
    PROC -->|"writeStream (outputMode + checkpoint)"| SINK["Sink (Console / Database / HDFS / Dashboard)"]
```

**Component Explanation:**
- **Producer / Source:** Sends raw numbers (like `"28.5"`) or JSON payloads (`{"device_id": "s1", "temperature": 29.5}`) into a Kafka topic.
- **Kafka Broker:** Buffers and stores events reliably with offsets until Spark pulls them.
- **`spark.readStream`:** Continuously reads new Kafka records in micro-batches as an unbounded DataFrame.
- **Transformation:** Converts binary `value` bytes to `STRING` (mandatory because Kafka stores raw bytes!), parses JSON with `from_json()` if needed, and performs aggregations (`avg`, `count`, `window`).
- **`writeStream` + Checkpoint:** Outputs results to console/storage and saves progress offsets in `checkpointLocation` for **fault tolerance** (resuming without losing data).

### 5.2 Structured Streaming Output Modes **[Additional Clarification]**

| Output Mode | What Gets Written to Sink | Best Used When |
| :--- | :--- | :--- |
| **`append`** (default) | Only **new** rows added since last trigger | Simple filters / stateless transforms |
| **`complete`** | The **entire** updated result table every trigger | Aggregations (`groupBy` + `count`/`avg`) |
| **`update`** | Only rows that **changed** since last trigger | Windowed aggregations (like teacher's temp example) |

### 5.3 Structured Streaming vs. Legacy DStreams **[Additional Clarification]**

| Feature | Legacy DStreams (RDD-based) | Structured Streaming (DataFrame-based, modern) |
| :--- | :--- | :--- |
| **API** | Low-level RDD (`StreamingContext`) | High-level DataFrame / SQL (`spark.readStream`) |
| **Optimization** | No Catalyst optimizer | Uses **Catalyst Optimizer & Tungsten** |
| **Status** | Legacy / maintenance | Recommended standard in **Spark 3.5.3** |

---

## 6. Kafka Pipeline & Ingestion Patterns **[Additional Clarification — Formal Syllabus Terms]**

A **Kafka Pipeline** moves data reliably from source → Kafka topic → processing engine → destination:
`Producer → Topic (Partitions) → Spark Structured Streaming → Sink (Console / DB / Data Lake)`.

### Key Ingestion & Messaging Patterns

| Pattern | How It Works | Example |
| :--- | :--- | :--- |
| **Point-to-Point (Queue)** | Consumers share the **same Consumer Group**; each message is processed once by one worker | Multiple order workers sharing `orders` topic |
| **Publish-Subscribe (Pub-Sub)** | Consumers use **different Consumer Groups**; every group receives all messages | Same payment stream feeds Billing, Fraud, and Email apps |
| **Push vs. Pull** | Producers **push** to Kafka; Consumers **pull** from Kafka at their own pace (prevents consumer overload!) | Spark pulls micro-batches when ready |
| **Batch Ingestion** | Collects data periodically and loads in bulk | Nightly database dump via Sqoop |
| **Micro-Batch Streaming** | Buffers tiny slices (e.g., 1s or 1 min) and processes rapidly | **Apache Spark Structured Streaming** |
| **True Event-by-Event Streaming** | Processes each record instantly as it arrives | Apache Flink |
| **Tumbling Window + Watermark** | Groups events into fixed non-overlapping time buckets (e.g., every 1 minute) while dropping very late data | Teacher's average temperature per minute |

---

## 7. Important Practical Programs

### Program 1: Basic Python Kafka Producer & Consumer (`kafka-python`)
**Problem Statement:** Send student/sensor events to Kafka topic `test-events` using Python and read them back with partition and offset details.

**Producer (`simple_producer.py`):**
```python
import json
from kafka import KafkaProducer

producer = KafkaProducer(
    bootstrap_servers="kafka:9092",
    value_serializer=lambda v: json.dumps(v).encode("utf-8"),
    key_serializer=lambda k: k.encode("utf-8")
)

events = [
    {"device_id": "sensor-1", "temperature": 28.5},
    {"device_id": "sensor-2", "temperature": 31.2},
    {"device_id": "sensor-1", "temperature": 29.0},
]

for ev in events:
    meta = producer.send("test-events", key=ev["device_id"], value=ev).get(timeout=10)
    print(f"Sent to {meta.topic} [partition={meta.partition}, offset={meta.offset}]: {ev}")

producer.flush()
producer.close()
```

**Consumer (`simple_consumer.py`):**
```python
import json
from kafka import KafkaConsumer

consumer = KafkaConsumer(
    "test-events",
    bootstrap_servers="kafka:9092",
    auto_offset_reset="earliest",
    group_id="demo-group",
    value_deserializer=lambda x: json.loads(x.decode("utf-8")),
    consumer_timeout_ms=5000
)

for msg in consumer:
    print(f"Partition={msg.partition} | Offset={msg.offset} | Key={msg.key.decode()} | Value={msg.value}")

consumer.close()
```

**Execution Commands (run existing lab scripts in `big-data-dev`):**
```bash
# Terminal 1: Create topic (or let auto-create)
docker exec -it big-data-dev ./kafka/topics/manage_topics.sh create lab-events 2 1

# Terminal 2: Run Producer (sends 10 sensor events)
docker exec -it big-data-dev python3 kafka/producers/event_producer.py 10 0.5

# Terminal 3: Run Consumer (reads 10 sensor events with offset info)
docker exec -it big-data-dev python3 kafka/consumers/event_consumer.py 10
```

**Expected Output (Producer):**
```text
[001] Sent to lab-events [partition 0 @ offset 0]: {'device_id': 'sensor-alpha', 'temperature': 27.4, ...}
```
**Expected Output (Consumer):**
```text
[001] Partition: 0 | Offset: 0 | Key: sensor-alpha
      Payload: {'device_id': 'sensor-alpha', 'temperature': 27.4, ...}
```

---

### Program 2: Spark + Kafka Average Temperature (from Teacher's `KAFKA-SPARK INTEGRATION.txt` — Scala 2.12 + Spark 3.5.3)
**Problem Statement:** Read plain temperature numbers (e.g., `25`, `30`, `35`) streamed from Kafka topic `temp` and compute the 1-minute windowed average temperature in `spark-shell`.

**Step 1 — Create topic `temp`:**
```bash
docker exec -it kafka /opt/kafka/bin/kafka-topics.sh --create --bootstrap-server kafka:9092 --topic temp
```
**Step 2 — Start `spark-shell` using pre-bundled JARs inside `big-data-dev` (no internet needed!):**
```bash
docker exec -it big-data-dev spark-shell --jars /workspace/jars/*
```
*(In teacher's Windows guide, `--packages org.apache.spark:spark-sql-kafka-0-10_2.13:3.4.4` is shown; in our container use **Scala 2.12 + Spark 3.5.3** pre-bundled `/workspace/jars/*`!)*

**Step 3 — Paste inside `spark-shell` (`:paste`):**
```scala
import org.apache.spark.sql.functions._

val kafkaStreamDF = spark.readStream
  .format("kafka")
  .option("kafka.bootstrap.servers", "kafka:9092")
  .option("subscribe", "temp")
  .option("startingOffsets", "earliest")
  .load()

// Kafka value arrives as binary bytes -> CAST to STRING, then double
val valuesDF = kafkaStreamDF
  .selectExpr("CAST(value AS STRING) AS value")
  .withColumn("temp", col("value").cast("double"))
  .withColumn("timestamp", current_timestamp())

val avgDF = valuesDF
  .withWatermark("timestamp", "1 minute")
  .groupBy(window(col("timestamp"), "1 minute").as("window"))
  .agg(avg("temp").alias("average_temperature"))

val query = avgDF.writeStream
  .outputMode("update")
  .format("console")
  .option("truncate", "false")
  .start()

query.awaitTermination()
```
**Step 4 — In another terminal, send temperature values via console producer:**
```bash
docker exec -it kafka /opt/kafka/bin/kafka-console-producer.sh --bootstrap-server kafka:9092 --topic temp
# Type: 25 [Enter]  30 [Enter]  35 [Enter]
```
**Expected Output (in Spark shell):**
```text
+------------------------------------------+-------------------+
|window                                    |average_temperature|
+------------------------------------------+-------------------+
|{2026-12-18 17:00:00, 2026-12-18 17:01:00}|30.0               |
+------------------------------------------+-------------------+
```

---

### Program 3: Full PySpark Structured Streaming + Kafka Lab Script
**Execution Command (already in your `big-data-lab`!):**
```bash
# Terminal 1: Start producer sending events to 'lab-events'
docker exec -it big-data-dev python3 kafka/producers/event_producer.py 20 0.5

# Terminal 2: Run Spark Structured Streaming (runs for 30 seconds)
docker exec -it big-data-dev python3 /workspace/pyspark/streaming/kafka_streaming_unit5.py 30
```
**Short Explanation:** Reads JSON sensor events from `lab-events`, parses them with `from_json()` + `StructType`, computes per-device event count, avg/max temperature, and avg humidity using `outputMode("complete")` with checkpointing at `/tmp/spark-kafka-checkpoint`.

---

## 8. Important Viva Questions (Short Q&A)

1. **Q: What is Apache Kafka?**
   **A:** An open-source distributed event streaming platform for high-throughput, low-latency, fault-tolerant real-time messaging.
2. **Q: Who originally developed Kafka?**
   **A:** LinkedIn (later open-sourced as an Apache Software Foundation project).
3. **Q: What is a Kafka Topic?**
   **A:** A logical category/channel where producers publish messages and consumers read them (like sections of a newspaper).
4. **Q: Why are topics divided into partitions?**
   **A:** For horizontal scalability and parallel processing — different brokers store partitions and different consumers read them simultaneously.
5. **Q: What is an offset in Kafka?**
   **A:** A unique sequential integer ID assigned to each message within a partition to track consumer reading progress.
6. **Q: What happens when a consumer finishes reading a message?**
   **A:** Nothing — Kafka retains the message on disk until the retention period expires so other consumers can read it too.
7. **Q: What is the difference between same consumer group and different consumer groups?**
   **A:** Same group = consumers share partitions (load balancing). Different groups = each group independently reads the entire topic.
8. **Q: What is consumer lag?**
   **A:** The difference between the latest message offset in a partition and the consumer's current committed offset (how far behind it is).
9. **Q: What is a Broker? What are Leader and Follower?**
   **A:** A Broker is a Kafka server. For each partition, one Leader handles reads/writes, while Followers replicate data for fault tolerance.
10. **Q: What is the difference between ZooKeeper and KRaft mode?**
    **A:** ZooKeeper is an older separate service for cluster metadata; KRaft (used in Kafka 3.7) manages metadata natively inside Kafka without ZooKeeper.
11. **Q: Why do we write `CAST(value AS STRING)` when reading Kafka in Spark?**
    **A:** Because Kafka stores `key` and `value` as raw binary bytes (`binary` type).
12. **Q: What are the three output modes in Spark Structured Streaming?**
    **A:** `append` (new rows only), `complete` (entire result table), and `update` (changed rows only).
13. **Q: What is checkpointing (`checkpointLocation`) used for?**
    **A:** Storing streaming progress/offsets so the job can recover from crashes without losing or duplicating work.
14. **Q: Does Kafka push messages to consumers or do consumers pull them?**
    **A:** Producers **push** to brokers; consumers **pull** from brokers at their own pace.
15. **Q: What is the internal Kafka port vs. host port in our Docker lab?**
    **A:** `kafka:9092` inside the Docker network, and `localhost:9094` from the host machine (`http://localhost:8088` for Kafka UI).

---

## 9. Likely Theory Questions (with Exam-Ready Answers)

### 2-Mark Questions
1. **List the four main characteristics of Apache Kafka.**
   Durability (log-based retention), Scalability (partitions/brokers), Fault Tolerance (replication), and High Performance (millions of messages/sec).
2. **Define Consumer Group.**
   A logical group of consumers reading from the same topic; each partition is assigned to at most one consumer inside the group for parallel processing.
3. **What are the fields of a Kafka message (record)?**
   Key (routing), Value (actual payload), Offset (unique sequence ID in partition), and Timestamp.
4. **What is the purpose of `--from-beginning` in Kafka console consumer?**
   It instructs the consumer to start reading all retained messages from offset `0` rather than waiting only for new incoming messages.

### 5-Mark Questions
1. **Explain the Newspaper Analogy for Apache Kafka.**
   Map Writer → Producer, Newspaper Section → Topic, Printing Press → Partition, Distribution Center → Broker, Reader → Consumer, Back Issues → Retention, and Editor-in-Chief → ZooKeeper/Controller (Section 1).
2. **Explain Kafka Producer-Consumer messaging model and Consumer Offsets.**
   Draw/explain same group vs different groups (Section 3.1), offset example (`0→28, 1→29, 2→30, 3→31`), and the 3 consumer CLI options (new only, `--from-beginning`, `--group`).
3. **Compare ZooKeeper Mode vs. KRaft Mode and list Kafka CLI commands for topic management.**
   Use Section 2.3 table and list `create`, `list`, `describe`, and `delete` commands from Section 4.3.
4. **Explain Kafka Ingestion Patterns (Point-to-Point vs Pub-Sub, Push vs Pull, Micro-batch vs True Streaming).**
   Present Section 6 table clearly with one real-life example for each pattern.

### 10-Mark Questions
1. **Draw and explain Apache Kafka Cluster Architecture in detail.**
   Draw the Mermaid diagram from Section 2.1. Explain Producer, Consumer, Consumer Group, Topic, Partition, Offset, Broker (Leader/Follower replication), ZooKeeper vs KRaft, and Kafka message structure. Include installation steps (both ZooKeeper and Docker KRaft overview).
2. **Explain the integration of Apache Kafka with Apache Spark Structured Streaming using an end-to-end example.**
   Draw the pipeline diagram from Section 5.1 (`Producer → Kafka → readStream → Transform → writeStream + Checkpoint → Sink`). Explain output modes (`append`, `complete`, `update`), why `CAST(value AS STRING)` and `checkpointLocation` are needed, and write the complete average-temperature or JSON sensor-aggregation code from Section 7.
