# Unit 6: Spark ML Programming and PySpark

> **Course:** INT315 – Cluster Computing | **Course Outcome:** CO4 (Apply Spark MLlib for performing machine learning in a Big Data environment)
>
> **Official Syllabus Topics:**
> Introduction to Machine Learning and PySpark • Techniques of Machine Learning • Introduction to Spark MLlib • Key concepts of Spark ML • Spark ML Algorithms using PySpark: Linear Regression, Logistic Regression, Decision Tree, K-Means, SVM, Naive Bayes • Evaluation and performance metrics: Confusion Matrix, R², RMSE, MAE, Correlation Heat Map
>
> **Environment Note:** All PySpark examples are **Spark 3.5.3** compatible and use your real Docker lab datasets in `/workspace/datasets/raw/`: `housing.csv`, `customer_churn.csv`, and `customer_segments.csv`.
>
> **Source Transparency:** Primary content comes from `Machine learning.docx`, `Import SparkSession.docx`, `What does it mean.docx`, `unit 6 Pyspark_MLlib.txt`, `linear_regression.txt`, `logistic regression.txt`, `naive bayes.txt`, `irisclassification.txt`, `dt.pdf`, `24.-Support-Vector-Machine.pdf`, `L5-Nave Bayes Classifier.pptx`, and `L2-Similarity-Measures.pptx`. Note that `intro to ML.pptx`, `naive bayes.pptx`, and `Clustering.pdf` are image-only/scanned PDFs, so sections marked **[Additional Clarification]** supply concise text explanations where teacher slides could not be extracted.

---

## Quick Key Terms (Glossary)

| Term | Simple Meaning |
| :--- | :--- |
| **Feature** | An input column used to make a prediction (e.g., `sqft`, `bedrooms`, `study_hours`). |
| **Label** | The target/output column we want to predict (e.g., `price`, `churn`, `pass/fail`). |
| **Training Set** | Portion of data (e.g., 70–80%) used to **teach** the model patterns. |
| **Testing Set** | Unseen portion (e.g., 20–30%) used to **evaluate** how well the model generalizes. |
| **`seed=42`** | Fixed random number so train/test splits are **reproducible** every run (no magic in 42!). |
| **Overfitting** | Model memorizes training data (including noise) and performs poorly on new data. |
| **Underfitting** | Model is too simple and misses real patterns in the data. |
| **Hyperplane** | A dividing boundary line/plane separating classes in SVM. |
| **Cluster** | A group of similar data points discovered without labels (e.g., K-Means). |
| **Correlation** | Number from `-1` to `+1` showing strength/direction of a linear relationship between two variables. |

---

## 1. Introduction to Machine Learning & PySpark

### 1.1 What is Machine Learning?
1. **Definition:** **Machine Learning (ML)** is a branch of Artificial Intelligence where computers **learn patterns directly from data** to make predictions or decisions, instead of being given explicit if-else rules for every case.
2. **Why do we need it?** Writing manual rules for spam detection, fraud detection, or house pricing is impossible because patterns are complex and keep changing.
3. **Basic ML Workflow Diagram (from `Machine learning.docx`):**
   ```mermaid
   flowchart LR
       DC["Data Collection"] --> CL["Cleaning & Preprocessing"]
       CL --> FE["Feature Engineering (VectorAssembler)"]
       FE --> SP["Train-Test Split (e.g., 80/20)"]
       SP --> TR["Model Training (.fit)"]
       TR --> PR["Prediction (.transform)"]
       PR --> EV["Evaluation (R2 / Accuracy / Matrix)"]
   ```
4. **Real-life company example:** Netflix learns viewing patterns to recommend movies; banks predict loan defaults; universities predict student pass/fail using study hours, attendance, and previous marks.
5. **Exam answer:** Machine Learning enables systems to learn patterns from historical data and predict outcomes on unseen data through a structured pipeline of collection, preprocessing, feature engineering, splitting, training, prediction, and evaluation.

### 1.2 What is PySpark? (Why PySpark over Pandas?)
1. **Definition:** **PySpark** is the **Python API for Apache Spark**, allowing Python programmers to perform distributed big data processing, SQL queries, streaming, and machine learning across a cluster.
2. **Why PySpark instead of Pandas?** Pandas runs on a **single machine** and crashes or slows down when datasets exceed local RAM. PySpark distributes data and computation across multiple cores/machines using **in-memory processing, fault tolerance, DataFrames, SQL, MLlib, and streaming**.
3. **PySpark Architecture:** `Driver Program (SparkSession / SparkContext)` → coordinates `Cluster Manager` → dispatches tasks to `Executors` running on `Worker Nodes`.
4. **Creating a `SparkSession` (from `Import SparkSession.docx`):**
   ```python
   from pyspark.sql import SparkSession
   spark = SparkSession.builder \
       .appName("MyMLApp") \
       .getOrCreate()
   sc = spark.sparkContext   # Low-level SparkContext for RDDs
   ```
   - `.appName(...)` names the app in the Spark Web UI.
   - `.getOrCreate()` reuses an existing session or creates a new one.

---

## 2. Techniques of Machine Learning

```mermaid
flowchart TB
    ML["Machine Learning"]
    SUP["Supervised Learning (Labelled Data)"]
    UNSUP["Unsupervised Learning (No Labels)"]
    RL["Reinforcement Learning (Rewards & Penalties)"]
    REG["Regression: Linear Regression"]
    CLF["Classification: Logistic Reg, Decision Tree, SVM, Naive Bayes"]
    CLU["Clustering: K-Means, Hierarchical, PCA"]
    AGT["Agent <-> Environment (Robotics, Games)"]

    ML --> SUP
    ML --> UNSUP
    ML --> RL
    SUP --> REG
    SUP --> CLF
    UNSUP --> CLU
    RL --> AGT
```

| Technique | Has Labels? | Goal | Syllabus / PPT Examples | Real-Life Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Supervised Learning** | **Yes** (input + known output) | Predict a number (**Regression**) or category (**Classification**) | Linear Regression, Logistic Regression, Decision Tree, SVM, Naive Bayes | House price prediction, spam detection, disease prediction |
| **Unsupervised Learning** | **No** (input only) | Discover hidden groups or patterns | **K-Means**, K-Medoids, Hierarchical Clustering, PCA | Customer segmentation (low/medium/high spenders) |
| **Reinforcement Learning** | **No** (feedback via **reward/penalty**) | Agent learns best actions in an environment | Robotics, game playing, autonomous systems | Self-driving cars, game AI |

---

## 3. Introduction to Spark MLlib & Key Concepts of Spark ML

### 3.1 `pyspark.ml` (Modern) vs. `pyspark.mllib` (Legacy)

| Feature | `pyspark.mllib` (Legacy) | `pyspark.ml` (Modern — use this!) |
| :--- | :--- | :--- |
| **Built On** | Low-level **RDDs** | **DataFrames** + Catalyst + Tungsten |
| **Pipeline Support** | No standard Pipeline API | Built-in **Pipeline API** |
| **Status** | Maintenance mode since Spark 2.0 | **Primary recommended API** (Spark 3.5.3) |

### 3.2 Key Concepts of Spark ML (from `Machine learning.docx` & `What does it mean.docx`)

| Concept | Simple Meaning | Example |
| :--- | :--- | :--- |
| **DataFrame** | Distributed table of rows & named columns | `df = spark.read.csv("housing.csv", header=True, inferSchema=True)` |
| **Feature** | Input column(s) fed into the model | `sqft`, `bedrooms`, `bathrooms`, `age_years` |
| **Label** | Target column to predict | `price` (regression) or `churn` (classification) |
| **`VectorAssembler`** | Combines multiple numeric columns into **one vector column** | `VectorAssembler(inputCols=[...], outputCol="features")` |
| **`StringIndexer`** | Encodes text categories into numbers (most frequent = `0.0`) | `"red"→0.0`, `"orange"→1.0`, `"white"→2.0`, `"blue"→3.0` |
| **`StandardScaler`** | Scales numeric features so large columns do not dominate small ones | e.g., `salary` (50,000) vs `experience` (5) |
| **Transformer** | Converts one DataFrame into another using `.transform(df)` | `VectorAssembler`, trained `model` |
| **Estimator** | Algorithm that **learns** from data via `.fit(train)` and produces a Model | `LinearRegression()`, `DecisionTreeClassifier()` |
| **Pipeline** | Chains multiple Transformers & Estimators in exact order | `Pipeline(stages=[assembler, scaler, lr])` |
| **Evaluator** | Measures how good predictions are | `RegressionEvaluator`, `MulticlassClassificationEvaluator` |
| **`randomSplit([0.8, 0.2], seed=42)`** | Splits data 80% train / 20% test. `seed=42` ensures **reproducible** splits! | Same split every time you re-run |

```mermaid
flowchart LR
    RAW["Raw DataFrame"] --> ST1["StringIndexer / VectorAssembler (Transformer)"]
    ST1 --> ST2["StandardScaler (Estimator -> Model)"]
    ST2 --> ST3["ML Algorithm (Estimator -> .fit)"]
    ST3 --> MOD["PipelineModel (Transformer -> .transform)"]
    MOD --> OUT["Predictions DataFrame"]
```

---

## 4. The Six Spark ML Algorithms Using PySpark

### Quick Summary Comparison Table

| Algorithm | Learning Type | Task | Output | PySpark Class (`pyspark.ml`) |
| :--- | :--- | :--- | :--- | :--- |
| **Linear Regression** | Supervised | Regression | Continuous number | `LinearRegression` |
| **Logistic Regression** | Supervised | Classification | Class + probability | `LogisticRegression` |
| **Decision Tree** | Supervised | Classification / Regression | Class or number | `DecisionTreeClassifier` / `Regressor` |
| **K-Means** | Unsupervised | Clustering | Cluster ID (`0, 1, 2...`) | `KMeans` |
| **SVM (`LinearSVC`)** | Supervised | **Binary** Classification | Class (`0` or `1`) | `LinearSVC` |
| **Naive Bayes** | Supervised | Classification | Class + probability | `NaiveBayes` |

---

### 4.1 Linear Regression
1. **Definition:** A supervised algorithm that predicts a **continuous numerical value** by fitting a straight line (or plane) through the data: `y = b0 + b1*x1 + b2*x2 + ... + bn*xn`.
2. **Why do we need it?** To forecast numbers such as house prices, salaries, temperatures, or sales.
3. **Real-life example:** Real-estate portals estimate home prices from `sqft`, `bedrooms`, `bathrooms`, and `age_years`.
4. **Advantages / Limitations:** Simple, fast, easy to interpret • Assumes linear relationship; sensitive to extreme outliers.
5. **PySpark Code (using `/workspace/datasets/raw/housing.csv`):**
   ```python
   from pyspark.sql import SparkSession
   from pyspark.ml.feature import VectorAssembler
   from pyspark.ml.regression import LinearRegression
   from pyspark.ml.evaluation import RegressionEvaluator

   spark = SparkSession.builder.appName("LinearReg").getOrCreate()
   df = spark.read.csv("/workspace/datasets/raw/housing.csv", header=True, inferSchema=True)

   # 1. Combine feature columns into a single 'features' vector
   assembler = VectorAssembler(inputCols=["sqft", "bedrooms", "bathrooms", "age_years"], outputCol="features")
   data = assembler.transform(df)

   # 2. Split into 80% train and 20% test (fixed seed for reproducibility)
   train, test = data.randomSplit([0.8, 0.2], seed=42)

   # 3. Create & train Linear Regression model
   lr = LinearRegression(featuresCol="features", labelCol="price", maxIter=20, regParam=0.1)
   model = lr.fit(train)

   # 4. Predict & show
   preds = model.transform(test)
   preds.select("sqft", "bedrooms", "price", "prediction").show()

   # 5. Evaluate with RMSE, MAE, R2
   for metric in ["rmse", "mae", "r2"]:
       val = RegressionEvaluator(labelCol="price", predictionCol="prediction", metricName=metric).evaluate(preds)
       print(f"{metric.upper()}: {val:.4f}")
   ```
   *(Teacher also used `model.evaluate(test).meanAbsoluteError` on `boston_housing.csv` — both work in Spark 3.5.3!)*

---

### 4.2 Logistic Regression
1. **Definition:** Despite the word "regression", Logistic Regression is a **supervised classification** algorithm. It uses the **sigmoid function** `P = 1 / (1 + e^(-(b0 + b1*X)))` to output a probability between `0` and `1` (threshold `0.5` separates class `0` and class `1`).
2. **Why do we need it?** To predict discrete categories with meaningful probabilities (e.g., 85% chance a customer will churn).
3. **Real-life example:** Telecom companies predict whether a customer will **churn (1)** or **stay (0)** based on monthly charges and support tickets.
4. **Advantages / Limitations:** Outputs calibrated probabilities, fast, works well for linear boundaries • Struggles with complex non-linear patterns.
5. **PySpark Code (using `/workspace/datasets/raw/customer_churn.csv`):**
   ```python
   from pyspark.ml.feature import VectorAssembler
   from pyspark.ml.classification import LogisticRegression
   from pyspark.ml.evaluation import MulticlassClassificationEvaluator

   churn = spark.read.csv("/workspace/datasets/raw/customer_churn.csv", header=True, inferSchema=True)
   cols = ["account_age_months", "monthly_charges", "total_charges", "support_tickets", "contract_long"]
   data = VectorAssembler(inputCols=cols, outputCol="features").transform(churn)

   train, test = data.randomSplit([0.7, 0.3], seed=42)
   lr_clf = LogisticRegression(featuresCol="features", labelCol="churn", maxIter=20)
   model = lr_clf.fit(train)
   preds = model.transform(test)
   preds.select("churn", "prediction", "probability").show(truncate=False)

   acc = MulticlassClassificationEvaluator(labelCol="churn", predictionCol="prediction", metricName="accuracy").evaluate(preds)
   print(f"Accuracy: {acc:.2f}")
   ```

---

### 4.3 Decision Tree
1. **Definition:** A supervised algorithm that learns simple **if-else decision rules** from labelled data, arranging them as a tree. Works for both **Classification** (predicts class) and **Regression** (predicts mean value).
2. **Anatomy of a Decision Tree (from `dt.pdf`):**
   ```mermaid
   flowchart TB
       R["Root Node: Attendance >= 75%?"] -->|"No"| D["Decision Node: Study hours >= 3?"]
       R -->|"Yes"| L1["Leaf: Pass"]
       D -->|"No"| L2["Leaf: Fail"]
       D -->|"Yes"| L3["Leaf: Pass"]
   ```
   - **Root:** Starting test • **Decision Node:** Internal feature test • **Branch:** Outcome • **Leaf:** Final prediction.
3. **How It Chooses the Best Split (from `dt.pdf` — key theory terms!):**
   - **Entropy:** Measures uncertainty/impurity in a node (`0` = pure single class, `1` = 50/50 balanced mix).
   - **Information Gain (IG):** Reduction in entropy after splitting — **higher IG is better** (used by **ID3**).
   - **Gini Impurity:** Alternative impurity measure (`0` = pure, `0.5` = 50/50 mix) — **lower Gini is better** (used by **CART** and Spark default!).
   - **Algorithms:** **ID3** (Information Gain) • **C4.5** (Gain Ratio, handles continuous features) • **CART** (binary trees, Gini for classification / squared error for regression).
4. **Overfitting & Pruning (from `dt.pdf`):**
   - A very deep tree **overfits** (memorizes noise); a too-shallow tree **underfits**.
   - **Pre-pruning:** Limit tree growth with `maxDepth`.
   - **Post-pruning:** Grow full tree, then remove weak branches.
5. **Advantages / Limitations:** Easy to visualize/explain, handles non-linear rules, little scaling needed • Deep trees overfit; small data changes alter the tree.
6. **Real-life example:** Banks assessing loan approval / credit risk; healthcare risk classification; customer churn prediction.
7. **PySpark Code:**
   ```python
   from pyspark.ml.classification import DecisionTreeClassifier

   dt = DecisionTreeClassifier(featuresCol="features", labelCol="churn", maxDepth=4)
   dt_model = dt.fit(train)
   dt_preds = dt_model.transform(test)
   dt_preds.select("churn", "prediction").show()
   print(dt_model.toDebugString)   # Prints the learned if-else rules!
   ```
   *(Teacher also demonstrated `DecisionTreeClassifier` on `iris.csv` using `StringIndexer` on `species`.)*

---

### 4.4 K-Means Clustering (and Similarity/Distance Measures)
> **[Additional Clarification]:** `Clustering.pdf` is a scanned image PDF with no extractable text; this section combines `Machine learning.docx`, `spark_ml_unit6.py`, and your teacher's `L2-Similarity-Measures.pptx`.

1. **Definition:** An **unsupervised** algorithm that groups unlabelled data points into **K clusters** based on similarity/distance.
2. **How It Works (Step-by-Step):**
   1. Choose number of clusters **`K`** (e.g., `K = 3`).
   2. Randomly place `K` initial **centroids** (cluster centers).
   3. Assign each data point to its **nearest** centroid.
   4. Recalculate each centroid as the **average** of all points in its cluster.
   5. Repeat steps 3–4 until centroids stop moving (**convergence**).
3. **Real-life example:** Mall/e-commerce **customer segmentation** grouping customers into low, medium, and high spenders by annual income and spending score.
4. **Advantages / Limitations:** Fast, simple, scales well on Spark • Must choose `K` in advance; sensitive to outliers and initial centers.
5. **PySpark Code (using `/workspace/datasets/raw/customer_segments.csv`):**
   ```python
   from pyspark.ml.feature import VectorAssembler
   from pyspark.ml.clustering import KMeans
   from pyspark.ml.evaluation import ClusteringEvaluator

   seg = spark.read.csv("/workspace/datasets/raw/customer_segments.csv", header=True, inferSchema=True)
   seg_data = VectorAssembler(inputCols=["annual_income_k", "spending_score_1_to_100"], outputCol="features").transform(seg)

   kmeans = KMeans(featuresCol="features", predictionCol="cluster", k=3, seed=42)
   km_model = kmeans.fit(seg_data)
   km_preds = km_model.transform(seg_data)

   for i, center in enumerate(km_model.clusterCenters()):
       print(f"Cluster {i} center:", center)

   sil = ClusteringEvaluator(featuresCol="features", predictionCol="cluster", metricName="silhouette").evaluate(km_preds)
   print(f"Silhouette Score: {sil:.4f}")   # Closer to +1 = cleaner clusters
   km_preds.groupBy("cluster").count().show()
   ```

#### Similarity & Distance Measures (from teacher's `L2-Similarity-Measures.pptx`)
Used in clustering and text analytics to measure how alike two vectors are:

| Measure | Type | Range | Simple Idea |
| :--- | :--- | :--- | :--- |
| **Cosine Similarity** | Similarity | `[0, 1]` or `[-1, 1]` | Measures angle between two vectors (great for text/TF-IDF) |
| **Jaccard Coefficient** | Similarity | `[0, 1]` | Overlap of shared items (binary; *Extended Jaccard* for numeric vectors) |
| **Dice Coefficient** | Similarity | `[0, 1]` | Similar to Jaccard, gives double weight to common terms |
| **Pearson Correlation** | Similarity | `[-1, +1]` | Linear relationship between two vectors |
| **Euclidean Distance** | Distance | `[0, ∞)` | Straight-line distance — **most common in K-Means** |
| **Manhattan Distance** | Distance | `[0, ∞)` | Grid/city-block distance (sum of horizontal + vertical steps) |
| **Minkowski Distance** | Distance | `[0, ∞)` | Generalized form (`p=1` → Manhattan, `p=2` → Euclidean) |

*(Teacher PPT also lists Canberra and Bray-Curtis distances for specialized use.)*

---

### 4.5 Support Vector Machine (SVM)
1. **Definition:** A supervised algorithm (mainly classification) that plots data points in space and finds the **optimal hyperplane** with the **maximum margin** separating the two classes (`MMH` = Maximum Marginal Hyperplane).
2. **Visual Concept (from `24.-Support-Vector-Machine.pdf`):**
   ```mermaid
   flowchart LR
       A["Class A points (o o o)"] --- M["Margin (gap) | Optimal Hyperplane | Support Vectors"] --- B["Class B points (x x x)"]
   ```
   - **Hyperplane:** The dividing boundary separating classes.
   - **Support Vectors:** The data points **closest** to the hyperplane that control its position.
   - **Margin:** Perpendicular gap between the hyperplane and closest support vectors — **wider margin = better generalization**.
   - **Kernel Trick:** When classes are **not linearly separable**, kernels (**Linear, Polynomial, Radial Basis Function (RBF), Sigmoid**) map data into higher dimensions so a flat plane can separate them. *(For RBF, high `gamma` fits too tightly and can overfit.)*
3. **Real-life example:** OCR / handwritten letter recognition (26 alphabet classes in teacher PDF), image classification, binary spam/fraud detection.
4. **Advantages / Limitations:** Effective in high dimensions with clear margins • **Important PySpark Note:** `LinearSVC` in Spark ML supports **binary classification only (`0` or `1`)** and uses a linear boundary.
5. **PySpark Code:**
   ```python
   from pyspark.ml.classification import LinearSVC

   svm = LinearSVC(featuresCol="features", labelCol="churn", maxIter=20)
   svm_model = svm.fit(train)
   svm_preds = svm_model.transform(test)
   svm_preds.select("churn", "prediction").show()
   ```

---

### 4.6 Naive Bayes Classifier
1. **Definition:** A fast probabilistic classifier based on **Bayes' Theorem**:
   `P(A | B) = [ P(B | A) × P(A) ] / P(B)`
   - **`P(A | B)`** = **Posterior** probability (class given evidence)
   - **`P(B | A)`** = **Likelihood** (evidence given class)
   - **`P(A)`** = **Prior** probability (overall frequency of class)
   - **`P(B)`** = **Marginal** probability (overall frequency of evidence)
2. **Why "Naive"?** It assumes every feature is **independent** of every other feature given the class (e.g., for an apple, *red*, *round*, and *sweet* each vote independently).
3. **Simple Example Idea (Play Tennis from `L5-Nave Bayes Classifier.pptx`):**
   Given a new day `(Sunny, Cool, High Humidity, Strong Wind)`, Naive Bayes multiplies the lookup probabilities from past data:
   - Score for `Play = Yes` = `0.0053`
   - Score for `Play = No` = `0.0206`
   Since `No` has the higher score, it predicts **`Play = No`**!
4. **Real-life examples:** Email **spam filtering**, sentiment analysis, news/document categorization, medical diagnosis, credit scoring.
5. **Advantages / Limitations:** Very fast (eager learner), great for text & multi-class problems • Assumption of feature independence is rarely strictly true in real data.
6. **PySpark Code (`modelType="multinomial"` vs `"gaussian"`):**
   - Use **`"multinomial"`** for counts / **non-negative** features (like `customer_churn.csv` or text counts).
   - Use **`"gaussian"`** for continuous bell-curve features (used in teacher's `naive bayes.txt` on heart disease).
   ```python
   from pyspark.ml.classification import NaiveBayes

   nb = NaiveBayes(featuresCol="features", labelCol="churn", modelType="multinomial")
   nb_model = nb.fit(train)
   nb_preds = nb_model.transform(test)
   nb_preds.select("churn", "prediction", "probability").show(truncate=False)
   ```

---

## 5. Evaluation and Performance Metrics

### 5.1 Classification Metrics & Confusion Matrix

```mermaid
flowchart TB
    CM["Confusion Matrix (Binary Classification)"]
    CM --> TP["TP: Actual=1, Predicted=1 (Correct Positive)"]
    CM --> FN["FN: Actual=1, Predicted=0 (Missed Positive)"]
    CM --> FP["FP: Actual=0, Predicted=1 (False Alarm)"]
    CM --> TN["TN: Actual=0, Predicted=0 (Correct Negative)"]
```

| Metric | Formula | Simple Question It Answers |
| :--- | :--- | :--- |
| **Accuracy** | `(TP + TN) / (TP + TN + FP + FN)` | Overall, what fraction of predictions were right? |
| **Precision** | `TP / (TP + FP)` | Of all predicted Positives, how many were truly Positive? |
| **Recall** | `TP / (TP + FN)` | Of all actual Positives, how many did we catch? |
| **F1-Score** | `2 × (Precision × Recall) / (Precision + Recall)` | Balance of Precision and Recall (great for imbalanced data!) |

**Worked Example (from `Machine learning.docx`):**
`TP = 80, TN = 90, FP = 10, FN = 20` →
- **Accuracy** = `(80 + 90) / 200` = **`0.85` (85%)**
- **Precision** = `80 / (80 + 10)` = **`0.89`**
- **Recall** = `80 / (80 + 20)` = **`0.80`**
- **F1-Score** = `2 × (0.89 × 0.80) / (0.89 + 0.80)` ≈ **`0.84`**

**PySpark Code for Confusion Matrix & Classification Metrics:**
```python
from pyspark.sql.functions import col
from pyspark.ml.evaluation import MulticlassClassificationEvaluator

for m in ["accuracy", "weightedPrecision", "weightedRecall", "f1"]:
    score = MulticlassClassificationEvaluator(labelCol="churn", predictionCol="prediction", metricName=m).evaluate(preds)
    print(f"{m}: {score:.4f}")

tp = preds.filter((col("churn") == 1) & (col("prediction") == 1.0)).count()
tn = preds.filter((col("churn") == 0) & (col("prediction") == 0.0)).count()
fp = preds.filter((col("churn") == 0) & (col("prediction") == 1.0)).count()
fn = preds.filter((col("churn") == 1) & (col("prediction") == 0.0)).count()
print(f"Confusion Matrix -> TP={tp}, FP={fp}, FN={fn}, TN={tn}")
```

---

### 5.2 Regression Metrics: R², RMSE, and MAE

| Metric | Meaning | Good Value | Key Characteristic |
| :--- | :--- | :--- | :--- |
| **MAE** (Mean Absolute Error) | Average of `\|actual - predicted\|` | **Lower** (closer to `0`) | Easy to interpret in original units |
| **RMSE** (Root Mean Squared Error) | Square root of average squared errors | **Lower** (closer to `0`) | **Penalizes large errors** much more heavily |
| **R²** (Coefficient of Determination) | % of target variation explained by model | **Higher** (closer to `1`) | `R² = 0.90` ≈ explains 90% of variation |

**Quick Worked Example (from `Machine learning.docx`):**
- Actual: `[10, 20, 30]`, Predicted: `[12, 18, 29]`, Differences: `[-2, 2, 1]`
- **MAE** = `(2 + 2 + 1) / 3` = **`1.67`**
- **RMSE** = `sqrt((4 + 4 + 1) / 3)` = `sqrt(3)` = **`1.73`**

---

### 5.3 Correlation & Correlation Heat Map

1. **Correlation (Pearson `r`):** Measures the strength and direction of a **linear** relationship between two numerical columns (`-1 ≤ r ≤ +1`):
   | Value of `r` | Interpretation |
   | :--- | :--- |
   | **`+1.0`** | Perfect positive relationship (both rise together) |
   | **`+0.7` to `+0.9`** | Strong positive relationship (e.g., `sqft` vs `price`) |
   | **`0.0`** | No linear relationship |
   | **`-0.7` to `-0.9`** | Strong negative relationship (one rises, other falls) |
   | **`-1.0`** | Perfect negative relationship |
   > **Remember:** **Correlation ≠ Causation!** Two variables moving together does not prove one causes the other.

2. **Correlation Heat Map:** A color-coded grid visualizing the correlation matrix so strong positive (warm) and negative (cool) pairs jump out instantly.

**PySpark + Seaborn Correlation Matrix & Heat Map Code:**
```python
from pyspark.ml.feature import VectorAssembler
from pyspark.ml.stat import Correlation
import seaborn as sns
import matplotlib.pyplot as plt

# Option 1: Distributed Pearson Correlation Matrix in PySpark
cols = ["sqft", "bedrooms", "bathrooms", "age_years", "price"]
vec_df = VectorAssembler(inputCols=cols, outputCol="corr_vec").transform(df)
corr_matrix = Correlation.corr(vec_df, "corr_vec", method="pearson").head()[0].toArray()
print(corr_matrix)

# Option 2: Plot Correlation Heatmap (using Pandas/Seaborn on small aggregated/sampled data)
pdf = df.select(cols).toPandas()
sns.heatmap(pdf.corr(), annot=True, cmap="coolwarm")
plt.title("Housing Correlation Heatmap")
plt.savefig("/workspace/datasets/processed/housing_heatmap.png")   # Works inside Docker without GUI!
```

---

## 6. Important Practical Programs

### Program 1: Complete Unit VI ML Lab (All 6 Algorithms + Metrics + Correlation Matrix)
**Problem Statement:** Run Linear Regression on `housing.csv`, Logistic Regression / Decision Tree / LinearSVC / Naive Bayes on `customer_churn.csv`, and K-Means on `customer_segments.csv` with full evaluation metrics.

**Execution Command (already in your `big-data-lab`!):**
```bash
docker exec -it big-data-dev python3 pyspark/ml/spark_ml_unit6.py
```
**Expected Output (summary):**
- Pearson correlation matrix across `[sqft, bedrooms, bathrooms, age_years]`
- Linear Regression predictions + **RMSE**, **MAE**, **R²**
- Accuracy, F1-Score, and **Confusion Matrix (`TP, FP, FN, TN`)** for Logistic Regression, Decision Tree, SVM (`LinearSVC`), and Naive Bayes
- K-Means cluster centers, **Silhouette Score**, and cluster counts

---

### Program 2: Standalone Pipeline Example — House Price Prediction
```python
from pyspark.sql import SparkSession
from pyspark.ml import Pipeline
from pyspark.ml.feature import VectorAssembler, StandardScaler
from pyspark.ml.regression import LinearRegression
from pyspark.ml.evaluation import RegressionEvaluator

spark = SparkSession.builder.appName("HousePipeline").getOrCreate()
df = spark.read.csv("/workspace/datasets/raw/housing.csv", header=True, inferSchema=True)

assembler = VectorAssembler(inputCols=["sqft", "bedrooms", "bathrooms", "age_years"], outputCol="raw_features")
scaler = StandardScaler(inputCol="raw_features", outputCol="features", withStd=True, withMean=True)
lr = LinearRegression(featuresCol="features", labelCol="price", maxIter=20, regParam=0.1)

pipeline = Pipeline(stages=[assembler, scaler, lr])
train, test = df.randomSplit([0.8, 0.2], seed=42)

model = pipeline.fit(train)
preds = model.transform(test)
preds.select("sqft", "price", "prediction").show()

r2 = RegressionEvaluator(labelCol="price", predictionCol="prediction", metricName="r2").evaluate(preds)
print(f"R2 Score: {r2:.4f}")
spark.stop()
```
**Execution Command:** `docker exec -it big-data-dev pyspark` (paste code) or save and run with `python3`.

---

## 7. Important Viva Questions (Short Q&A)

1. **Q: What is PySpark?**
   **A:** The Python API for Apache Spark enabling distributed data processing and ML across clusters.
2. **Q: What is the difference between `pyspark.ml` and `pyspark.mllib`?**
   **A:** `pyspark.ml` is the modern DataFrame/Pipeline API; `pyspark.mllib` is the legacy RDD-based API in maintenance mode.
3. **Q: What is the difference between Supervised and Unsupervised learning?**
   **A:** Supervised uses labelled data (known outputs); Unsupervised finds patterns/clusters without labels.
4. **Q: What is the difference between a Transformer and an Estimator?**
   **A:** A Transformer converts a DataFrame via `.transform()`; an Estimator learns from data via `.fit()` and produces a Model (which is a Transformer).
5. **Q: Why do we use `VectorAssembler`?**
   **A:** Spark ML algorithms require all input features packed inside a single vector column.
6. **Q: What does `StringIndexer` do?**
   **A:** Converts string category columns into numeric indices (most frequent category gets `0.0`).
7. **Q: Why do we write `seed=42` in `randomSplit`?**
   **A:** To make the random train/test split reproducible every time the code runs (42 is just a popular convention).
8. **Q: Is Logistic Regression a regression or classification algorithm?**
   **A:** A **classification** algorithm — it predicts class probabilities (`0` to `1`) using the sigmoid function.
9. **Q: What is Gini impurity and Information Gain in Decision Trees?**
   **A:** Measures to pick the best split — higher Information Gain (lower Entropy) or lower Gini means purer child nodes.
10. **Q: What is the "naive" assumption in Naive Bayes?**
    **A:** That all input features are conditionally independent of each other given the class.
11. **Q: What are Support Vectors and Margin in SVM?**
    **A:** Support Vectors are data points closest to the dividing hyperplane; Margin is the gap around the hyperplane (wider = better).
12. **Q: Can Spark ML's `LinearSVC` handle 3 classes?**
    **A:** No — `LinearSVC` supports **binary classification only** (`0` or `1`).
13. **Q: How does K-Means work in one sentence?**
    **A:** It assigns points to the nearest of `K` cluster centers and repeatedly updates each center to the cluster mean until convergence.
14. **Q: What is the difference between RMSE and MAE?**
    **A:** MAE averages absolute errors equally; RMSE squares errors before averaging, penalizing **large errors** much more heavily.
15. **Q: Does high correlation mean causation?**
    **A:** No — correlation only measures linear association (`-1` to `+1`), not cause-and-effect.

---

## 8. Likely Theory Questions (with Exam-Ready Answers)

### 2-Mark Questions
1. **Define Feature and Label in Spark ML.**
   Features are input variables used to make predictions; Label is the target column the model learns to predict.
2. **What is a Spark ML Pipeline?**
   A chain of Transformers and Estimators executed in a fixed sequence (e.g., `VectorAssembler → StandardScaler → LinearRegression`).
3. **Define the Kernel Trick in SVM.**
   Mapping non-linearly separable data into a higher-dimensional space (using Linear, Polynomial, RBF, or Sigmoid kernels) so a flat hyperplane can separate the classes.
4. **What does `R² = 0.90` mean?**
   The regression model explains approximately 90% of the variation in the target variable.

### 5-Mark Questions
1. **Explain the three types of Machine Learning with examples.**
   Use Section 2 diagram and table: Supervised (Regression + Classification), Unsupervised (Clustering/K-Means), and Reinforcement Learning (agent, environment, reward).
2. **Explain Confusion Matrix, Accuracy, Precision, Recall, and F1-Score with a numerical example.**
   Use Section 5.1 diagram, formula table, and the `TP=80, TN=90, FP=10, FN=20` worked calculation.
3. **Explain Decision Tree anatomy, splitting criteria (Entropy, IG, Gini), and overfitting/pruning.**
   Draw the attendance/study-hours tree, define ID3/C4.5/CART, and explain pre-pruning (`maxDepth`) vs post-pruning (Section 4.3).
4. **Explain Correlation and Correlation Heat Map with PySpark/Python code.**
   Cover Pearson `r` range (`-1` to `+1`), interpretation table, correlation ≠ causation, and the `Correlation.corr` + `seaborn.heatmap` code (Section 5.3).

### 10-Mark Questions
1. **Explain Spark ML architecture and key concepts (DataFrame, VectorAssembler, StringIndexer, StandardScaler, Transformer, Estimator, Pipeline) with a complete PySpark ML workflow example.**
   Include `pyspark.ml` vs `pyspark.mllib`, the Pipeline Mermaid diagram (Section 3.2), and the house price Pipeline code (Section 6).
2. **Compare Linear Regression, Logistic Regression, Decision Tree, K-Means, SVM, and Naive Bayes. Write a short PySpark code snippet for any two.**
   Use the comparison table from Section 4, briefly explain how each algorithm works + real-life use cases, and include clean PySpark snippets (e.g., `LinearRegression` + `KMeans` or `DecisionTreeClassifier`).
