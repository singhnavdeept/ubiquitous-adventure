# **Apache Spark (Scala, Spark SQL, GraphX, Streaming & MLlib) — Coding Questions with Answers**

Structured just like [`RDD's.md`](./RDD's.md), these **25 practical coding questions** cover everything else in your **INT315: Cluster Computing** syllabus: **Scala collections**, **converting RDDs into SQL tables (DataFrames)**, **Spark SQL queries & joins**, **Shared Variables & GraphX**, **Kafka + Spark Structured Streaming**, and **PySpark MLlib**.

Every question is runnable in your `big-data-dev` container (`spark-shell` for Scala, `pyspark` or `python3` for PySpark).

---

## **Level 1 — Scala Fundamentals: Lists, Maps, Streams & Functions**

### **Q1. Create an immutable `List` of product prices. Filter prices above ₹500, apply a 10% discount to them using `map()`, and print the final list.**

**Answer (Scala):**

```scala
val prices = List(250, 800, 450, 1200, 600, 150)

val discounted = prices
  .filter(p => p > 500)
  .map(p => p * 0.90)

println("Original: " + prices)
println("Discounted (> 500): " + discounted)
```

**Output:**

```text
Original: List(250, 800, 450, 1200, 600, 150)
Discounted (> 500): List(720.0, 1080.0, 540.0)
```

**What this covers:**

- Immutable `List` creation.
- `filter()` — keeps elements matching a Boolean condition.
- `map()` — transforms each element 1-to-1.
- Immutability — `prices` remains unchanged.

---

### **Q2. Create an immutable `Map` of department codes and names, and a mutable `Map` of student scores. Safely look up a missing key, add a new student, and filter students scoring 80 or above.**

**Answer (Scala):**

```scala
import scala.collection.mutable

// 1. Immutable Map
val deptMap = Map("CS" -> "Computer Science", "IT" -> "Information Tech")
println("CS: " + deptMap.getOrElse("CS", "Unknown"))
println("ME: " + deptMap.getOrElse("ME", "Unknown"))

// 2. Mutable Map
val scores = mutable.Map("Aman" -> 85, "Riya" -> 72, "Kabir" -> 91)
scores("Neha") = 88                 // Add new entry in-place
scores("Riya") = 79                 // Update existing entry in-place

val topStudents = scores.filter { case (name, mark) => mark >= 80 }
println("Top Students (>= 80): " + topStudents)
```

**Output:**

```text
CS: Computer Science
ME: Unknown
Top Students (>= 80): Map(Aman -> 85, Kabir -> 91, Neha -> 88)
```

**What this covers:**

- Immutable `Map` vs `scala.collection.mutable.Map`.
- `getOrElse()` — avoids `NoSuchElementException` on missing keys.
- Filtering a `Map` using pattern matching `{ case (k, v) => ... }`.

---

### **Q3. Use a Scala `Stream` (lazy collection) to represent an infinite sequence of Fibonacci numbers and extract only the first 8 values.**

**Answer (Scala 2.12 — used in Spark 3.5.3):**

```scala
val fibStream: Stream[BigInt] = {
  def loop(a: BigInt, b: BigInt): Stream[BigInt] = a #:: loop(b, a + b)
  loop(0, 1)
}

val first8 = fibStream.take(8).toList
println("First 8 Fibonacci numbers: " + first8)
```

**Output:**

```text
First 8 Fibonacci numbers: List(0, 1, 1, 2, 3, 5, 8, 13)
```

**What this covers:**

- `Stream` — lazily evaluated list (elements computed only when requested).
- `#::` — lazy cons operator (analogue of `::` for `List`).
- `take(n).toList` — forces evaluation of only the first `n` items without hanging on an infinite sequence.

---

### **Q4. Write a higher-order function `applyDiscount` that takes a price and a discount function, and call it with both a named function and an anonymous lambda.**

**Answer (Scala):**

```scala
def flatTenPercent(price: Double): Double = price * 0.90

def applyDiscount(price: Double, rule: Double => Double): Double = {
  rule(price)
}

println("Using named function: " + applyDiscount(1000.0, flatTenPercent))
println("Using lambda (20% off): " + applyDiscount(1000.0, p => p * 0.80))
```

**Output:**

```text
Using named function: 900.0
Using lambda (20% off): 800.0
```

**What this covers:**

- Function types (`Double => Double`).
- Higher-order functions (passing a function as a parameter).
- Anonymous functions / lambdas (`p => p * 0.80`).

---

## **Level 2 — Converting RDDs to DataFrames & Making SQL Tables**

### **Q5. Create an RDD of employee tuples `(name, age, department, salary)`. Convert it into a DataFrame with named columns, register it as a temporary SQL table, and find the average salary.**

**Answer (Scala — `spark-shell`):**

```scala
import spark.implicits._

val rdd = sc.parallelize(Seq(
  ("Aman", 28, "IT", 55000),
  ("Riya", 32, "HR", 60000),
  ("Kabir", 35, "IT", 75000),
  ("Neha", 29, "Finance", 65000)
))

// Convert RDD to DataFrame (Table)
val df = rdd.toDF("name", "age", "department", "salary")
df.printSchema()
df.show()

// Register as a SQL table (Temporary View)
df.createOrReplaceTempView("employees")

// Run SQL query
spark.sql("SELECT ROUND(AVG(salary), 2) AS avg_salary FROM employees").show()
```

**Output:**

```text
root
 |-- name: string (nullable = true)
 |-- age: integer (nullable = false)
 |-- department: string (nullable = true)
 |-- salary: integer (nullable = false)

+-----+---+----------+------+
| name|age|department|salary|
+-----+---+----------+------+
| Aman| 28|        IT| 55000|
| Riya| 32|        HR| 60000|
|Kabir| 35|        IT| 75000|
| Neha| 29|   Finance| 65000|
+-----+---+----------+------+

+----------+
|avg_salary|
+----------+
|   63750.0|
+----------+
```

**What this covers:**

- `import spark.implicits._` — required for `.toDF()` in Scala.
- `.toDF(colNames...)` — converts an RDD into a DataFrame with column names.
- `createOrReplaceTempView("employees")` — creates a session-scoped SQL table.
- `spark.sql(...)` — executes ANSI SQL queries against the table.

---

### **Q6. Convert an RDD into a DataFrame in Scala using a `case class` so column names and types are enforced automatically, then filter rows using SQL.**

**Answer (Scala):**

```scala
import spark.implicits._

case class Course(courseId: Int, title: String, credits: Int)

val courseRdd = sc.parallelize(Seq(
  Course(101, "Algorithms", 4),
  Course(102, "Distributed Systems", 4),
  Course(103, "Cloud Basics", 3)
))

val courseDf = courseRdd.toDF()   // Column names & types taken from Course case class
courseDf.createOrReplaceTempView("courses")

spark.sql("SELECT title, credits FROM courses WHERE credits = 4").show()
```

**Output:**

```text
+-------------------+-------+
|              title|credits|
+-------------------+-------+
|         Algorithms|      4|
|Distributed Systems|      4|
+-------------------+-------+
```

**What this covers:**

- `case class` schema mapping in Scala Spark.
- Automatic schema inference without manually specifying column name strings.

---

### **Q7. In PySpark, convert an RDD into a DataFrame using an explicit `StructType` schema (without schema inference), register a temp view, and display the table.**

**Answer (PySpark):**

```python
from pyspark.sql import SparkSession
from pyspark.sql.types import StructType, StructField, IntegerType, StringType, DoubleType

spark = SparkSession.builder.appName("ExplicitSchema").master("local[*]").getOrCreate()
sc = spark.sparkContext

raw_rdd = sc.parallelize([
    (1, "Aarav", "Computer Science", 8.9),
    (2, "Diya", "Information Tech", 9.2),
    (3, "Rohan", "Computer Science", 7.8)
])

schema = StructType([
    StructField("id", IntegerType(), nullable=False),
    StructField("name", StringType(), nullable=False),
    StructField("department", StringType(), nullable=True),
    StructField("cgpa", DoubleType(), nullable=True)
])

df = spark.createDataFrame(raw_rdd, schema=schema)
df.printSchema()
df.createOrReplaceTempView("students")

spark.sql("SELECT name, cgpa FROM students WHERE cgpa >= 8.5").show()
```

**Output:**

```text
root
 |-- id: integer (nullable = false)
 |-- name: string (nullable = false)
 |-- department: string (nullable = true)
 |-- cgpa: double (nullable = true)

+-----+----+
| name|cgpa|
+-----+----+
|Aarav| 8.9|
| Diya| 9.2|
+-----+----+
```

**What this covers:**

- `StructType` and `StructField` — explicit schema definition in PySpark.
- `spark.createDataFrame(rdd, schema=...)` — production-safe RDD-to-DataFrame conversion.

---

### **Q8. Load structured CSV and JSON files into DataFrames, inspect their schemas, and register both as temporary SQL views.**

**Answer (PySpark — using your lab datasets):**

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("LoadFiles").master("local[*]").getOrCreate()

students_df = spark.read.csv("/workspace/datasets/raw/students.csv", header=True, inferSchema=True)
employees_df = spark.read.json("/workspace/datasets/raw/employees.json")

students_df.printSchema()
students_df.show(5)
employees_df.show(5)

students_df.createOrReplaceTempView("students")
employees_df.createOrReplaceTempView("employees")
```

*(In Scala: `spark.read.option("header", "true").option("inferSchema", "true").csv("...")` and `spark.read.json("...")`.)*

**What this covers:**

- `spark.read.csv(..., header=True, inferSchema=True)`.
- `spark.read.json(...)` (supports JSON Lines format).
- `printSchema()` and `show(n)`.

---

## **Level 3 — Spark SQL Queries: `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`, Aggregates & Wildcards**

### **Q9. Write a Spark SQL query (and its DataFrame API equivalent) to find all students with CGPA `>= 8.5`, sorted from highest to lowest CGPA.**

**Answer (PySpark):**

```python
from pyspark.sql.functions import col

# Method 1: Spark SQL
spark.sql("""
    SELECT id, name, department, cgpa
    FROM students
    WHERE cgpa >= 8.5
    ORDER BY cgpa DESC
""").show()

# Method 2: DataFrame API
(students_df
    .select("id", "name", "department", "cgpa")
    .filter(col("cgpa") >= 8.5)
    .orderBy(col("cgpa").desc())
    .show())
```

**What this covers:**

- `SELECT`, `WHERE`, `ORDER BY ... DESC`.
- Equivalence of `spark.sql(...)` and DataFrame `.select().filter().orderBy()` (both compile through Catalyst Optimizer!).

---

### **Q10. Group students by `department`, compute student count, average CGPA (rounded to 2 decimals), maximum CGPA, and minimum CGPA, and display only departments whose average CGPA exceeds `8.0`.**

**Answer (PySpark):**

```python
spark.sql("""
    SELECT
        department,
        COUNT(*) AS student_count,
        ROUND(AVG(cgpa), 2) AS avg_cgpa,
        MAX(cgpa) AS max_cgpa,
        MIN(cgpa) AS min_cgpa
    FROM students
    GROUP BY department
    HAVING AVG(cgpa) > 8.0
    ORDER BY avg_cgpa DESC
""").show()
```

**What this covers:**

- Aggregate functions: `COUNT(*)`, `AVG()`, `MAX()`, `MIN()`, `ROUND()`.
- `GROUP BY` — groups rows sharing a column value.
- `HAVING` — filters groups *after* aggregation (`WHERE` filters individual rows *before* grouping).

---

### **Q11. Use SQL wildcards (`LIKE`, `%`, `_`) to find students whose city starts with `"Beng"`, whose department ends with `"Science"`, or whose name has `'a'` as the second letter.**

**Answer (PySpark / Spark SQL):**

```python
# % matches zero or more characters
spark.sql("""
    SELECT name, department, city
    FROM students
    WHERE city LIKE 'Beng%' OR department LIKE '%Science'
""").show()

# _ matches exactly ONE character
spark.sql("""
    SELECT name, city
    FROM students
    WHERE name LIKE '_a%'
""").show()
```

**What this covers:**

| Wildcard | Meaning | Example | Matches |
| :--- | :--- | :--- | :--- |
| `%` | Zero, one, or many characters | `'Beng%'` | `"Bengaluru"` |
| `_` | Exactly one single character | `'_a%'` | `"Kabir"`, `"Rani"` |

---

### **Q12. Create a DataFrame of sales records `(region, product, amount)`, compute total and average sales per region using the DataFrame API (without writing SQL strings), and sort by total sales descending.**

**Answer (PySpark):**

```python
from pyspark.sql.functions import col, sum as spark_sum, avg, count

sales_df = spark.createDataFrame([
    ("North", "Laptop", 55000),
    ("South", "Phone", 25000),
    ("North", "Tablet", 30000),
    ("East", "Monitor", 15000),
    ("South", "Laptop", 60000)
], ["region", "product", "amount"])

summary_df = (sales_df
              .groupBy("region")
              .agg(
                  count("*").alias("orders"),
                  spark_sum("amount").alias("total_sales"),
                  avg("amount").alias("avg_order")
              )
              .orderBy(col("total_sales").desc()))

summary_df.show()
```

**Output:**

```text
+------+------+-----------+---------+
|region|orders|total_sales|avg_order|
+------+------+-----------+---------+
| North|     2|      85000|  42500.0|
| South|     2|      85000|  42500.0|
|  East|     1|      15000|  15000.0|
+------+------+-----------+---------+
```

**What this covers:**

- DataFrame `.groupBy().agg(...)` with multiple aggregate aliases.
- Note why `sum` is imported as `spark_sum` (to avoid shadowing Python's built-in `sum()`).

---

## **Level 4 — Joins & Integrated Spark SQL Practicals**

### **Q13. Load `employees.json` and `departments.csv`. Perform an `INNER JOIN` on `dept_id` using both Spark SQL and the DataFrame API to display employee name, salary, department name, and location.**

**Answer (PySpark):**

```python
emp_df = spark.read.json("/workspace/datasets/raw/employees.json")
dept_df = spark.read.csv("/workspace/datasets/raw/departments.csv", header=True, inferSchema=True)

emp_df.createOrReplaceTempView("employees")
dept_df.createOrReplaceTempView("departments")

# Way 1: Spark SQL
spark.sql("""
    SELECT e.emp_id, e.name AS employee_name, e.salary, d.dept_name, d.location
    FROM employees e
    INNER JOIN departments d ON e.dept_id = d.dept_id
    ORDER BY e.salary DESC
""").show()

# Way 2: DataFrame API
(emp_df.join(dept_df, on="dept_id", how="inner")
       .select("emp_id", "name", "salary", "dept_name", "location")
       .orderBy(col("salary").desc())
       .show())
```

**What this covers:**

- Multi-source join (JSON DataFrame joined with CSV DataFrame).
- SQL `INNER JOIN ... ON` vs DataFrame `.join(..., on="dept_id", how="inner")`.

---

### **Q14. Demonstrate `LEFT JOIN`, `RIGHT JOIN`, `FULL OUTER JOIN`, and `LEFT ANTI JOIN` on two small DataFrames to show how unmatched rows behave.**

**Answer (PySpark):**

```python
emp = spark.createDataFrame([(1, "Aman", 10), (2, "Riya", 20), (3, "Kabir", 99)], ["id", "name", "dept_id"])
dept = spark.createDataFrame([(10, "IT"), (20, "HR"), (30, "Finance")], ["dept_id", "dept_name"])

print("LEFT JOIN (keeps Kabir with NULL dept_name):")
emp.join(dept, "dept_id", "left").show()

print("RIGHT JOIN (keeps Finance with NULL employee):")
emp.join(dept, "dept_id", "right").show()

print("FULL OUTER JOIN (keeps both unmatched):")
emp.join(dept, "dept_id", "outer").show()

print("LEFT ANTI JOIN (employees with NO matching department):")
emp.join(dept, "dept_id", "left_anti").show()
```

**Output:**

```text
LEFT JOIN:
+-------+---+-----+---------+
|dept_id| id| name|dept_name|
+-------+---+-----+---------+
|     10|  1| Aman|       IT|
|     20|  2| Riya|       HR|
|     99|  3|Kabir|     null|
+-------+---+-----+---------+

LEFT ANTI JOIN:
+-------+---+-----+
|dept_id| id| name|
+-------+---+-----+
|     99|  3|Kabir|
+-------+---+-----+
```

**What this covers:**

- Difference between `inner`, `left`, `right`, `outer`, and `left_anti` joins.

---

### **Q15. Explain and demonstrate `createOrReplaceTempView` vs `createGlobalTempView` across two SparkSessions.**

**Answer (PySpark):**

```python
df = spark.createDataFrame([(1, "Alice"), (2, "Bob")], ["id", "name"])

# Session-scoped view
df.createOrReplaceTempView("local_users")

# Application-scoped global view (stored in 'global_temp' database)
df.createGlobalTempView("global_users")

# Create a second SparkSession sharing the same SparkContext
spark2 = spark.newSession()

# Works across sessions:
spark2.sql("SELECT * FROM global_temp.global_users").show()

# Fails in spark2 because local_users belongs only to 'spark':
# spark2.sql("SELECT * FROM local_users").show()  -> AnalysisException!
```

**What this covers:**

- `createOrReplaceTempView` (current session only) vs `createGlobalTempView` (accessible via `global_temp.<name>` across sessions).

---

### **Q16. Using Spark SQL, find the highest-paid employee in each department and compute total payroll per department.**

**Answer (PySpark):**

```python
spark.sql("""
    SELECT
        d.dept_name,
        COUNT(e.emp_id) AS headcount,
        SUM(e.salary) AS total_payroll,
        MAX(e.salary) AS highest_salary,
        ROUND(AVG(e.salary), 2) AS avg_salary
    FROM employees e
    INNER JOIN departments d ON e.dept_id = d.dept_id
    GROUP BY d.dept_name
    ORDER BY total_payroll DESC
""").show()
```

**What this covers:**

- Combining `INNER JOIN` + `GROUP BY` + multiple aggregate functions (`COUNT`, `SUM`, `MAX`, `AVG`) + `ORDER BY`.

---

## **Level 5 — Shared Variables & Spark GraphX Analytics (Scala)**

### **Q17. Use a Broadcast Variable to enrich an RDD of `(user, stateCode)` pairs with full state names without shuffling the lookup map.**

**Answer (Scala):**

```scala
val stateCodes = Map("CA" -> "California", "NY" -> "New York", "WA" -> "Washington")
val broadcastStates = sc.broadcast(stateCodes)

val users = sc.parallelize(Seq(("Alice", "CA"), ("Bob", "NY"), ("Dave", "TX")))

val enriched = users.map { case (name, code) =>
  val full = broadcastStates.value.getOrElse(code, "Other")
  (name, code, full)
}

enriched.collect().foreach(println)
```

**Output:**

```text
(Alice,CA,California)
(Bob,NY,New York)
(Dave,TX,Other)
```

**What this covers:**

- `sc.broadcast(...)` — caches a read-only variable once per worker node.
- Accessing broadcasted data via `.value`.

---

### **Q18. Use an Accumulator to count how many blank lines exist in a text RDD while simultaneously filtering out valid lines.**

**Answer (Scala):**

```scala
val blankLines = sc.longAccumulator("BlankLineCounter")

val rawLines = sc.parallelize(Seq("Spark Core", "", "GraphX", "   ", "Spark SQL"))

val validLines = rawLines.filter { line =>
  if (line.trim.isEmpty) {
    blankLines.add(1)
    false
  } else {
    true
  }
}

println("Valid lines count: " + validLines.count())
println("Blank lines count: " + blankLines.value)
```

**Output:**

```text
Valid lines count: 3
Blank lines count: 2
```

**What this covers:**

- `sc.longAccumulator("name")` — distributed write-only counter (`add(1)`) read back on the driver (`.value`) after an action (`count()`).

---

### **Q19. Build a GraphX Property Graph of researchers and relationships. Display vertices, edges, triplets (`src --[rel]--> dst`), and vertex in-degrees / out-degrees.**

**Answer (Scala — `spark-shell` or `Unit3_GraphXAnalytics.scala`):**

```scala
import org.apache.spark.graphx._
import org.apache.spark.rdd.RDD

val users: RDD[(VertexId, (String, String))] = sc.parallelize(Array(
  (1L, ("Prof. Sharma", "Advisor")),
  (2L, ("Alice", "PhD Student")),
  (3L, ("Bob", "Masters Student")),
  (4L, ("Charlie", "Undergrad"))
))

val relationships: RDD[Edge[String]] = sc.parallelize(Array(
  Edge(1L, 2L, "advises"),
  Edge(1L, 3L, "advises"),
  Edge(2L, 3L, "collaborates"),
  Edge(2L, 4L, "mentors")
))

val graph = Graph(users, relationships, ("Unknown", "Missing"))

println("Vertices: " + graph.numVertices + ", Edges: " + graph.numEdges)

println("--- Triplets ---")
graph.triplets.collect().foreach { t =>
  println(s"${t.srcAttr._1} --[${t.attr}]--> ${t.dstAttr._1}")
}

println("--- Out-Degrees ---")
graph.outDegrees.collect().foreach(println)

println("--- In-Degrees ---")
graph.inDegrees.collect().foreach(println)
```

**Output:**

```text
Vertices: 4, Edges: 4
--- Triplets ---
Prof. Sharma --[advises]--> Alice
Prof. Sharma --[advises]--> Bob
Alice --[collaborates]--> Bob
Alice --[mentors]--> Charlie
--- Out-Degrees ---
(1,2)
(2,2)
--- In-Degrees ---
(2,1)
(3,2)
(4,1)
```

**What this covers:**

- GraphX `VertexId` (`Long`), `Edge(srcId, dstId, attr)`, `Graph(vertices, edges, defaultVertex)`.
- `graph.triplets`, `graph.outDegrees`, `graph.inDegrees`.

---

### **Q20. On a GraphX graph, filter a `subgraph` containing only `"advises"` edges, run `connectedComponents()`, and compute `pageRank` scores.**

**Answer (Scala):**

```scala
// 1. Subgraph: keep only "advises" relationships
val advisingSubgraph = graph.subgraph(epred = e => e.attr == "advises")
advisingSubgraph.triplets.collect().foreach { t =>
  println(s"Advising: ${t.srcAttr._1} -> ${t.dstAttr._1}")
}

// 2. Connected Components (returns lowest VertexId in each connected cluster)
val cc = graph.connectedComponents().vertices
cc.join(users).collect().foreach { case (id, (compId, (name, _))) =>
  println(s"Vertex $id ($name) -> Component $compId")
}

// 3. PageRank (tolerance 0.001)
val ranks = graph.pageRank(0.001).vertices
ranks.join(users).collect().sortBy(-_._2._1).foreach { case (id, (rank, (name, _))) =>
  println(f"PageRank: $rank%1.4f | $name")
}
```

**What this covers:**

- `graph.subgraph(epred = ...)` — structural filtering.
- `graph.connectedComponents()` — finds connected sub-clusters.
- `graph.pageRank(tol)` — ranks node importance in the graph.

---

## **Level 6 — Kafka Streaming & PySpark MLlib**

### **Q21. Write a Python Kafka Producer that sends JSON sensor events keyed by `device_id` to topic `lab-events`, and a Consumer that reads them using a consumer group.**

**Answer (Python — from `event_producer.py` & `event_consumer.py`):**

```python
# Producer
import json
from kafka import KafkaProducer

producer = KafkaProducer(
    bootstrap_servers="kafka:9092",
    value_serializer=lambda v: json.dumps(v).encode("utf-8"),
    key_serializer=lambda k: k.encode("utf-8")
)

event = {"device_id": "sensor-alpha", "temperature": 31.5, "status": "NORMAL"}
meta = producer.send("lab-events", key=event["device_id"], value=event).get(timeout=10)
print(f"Sent to partition {meta.partition} @ offset {meta.offset}")
producer.flush()
```

```python
# Consumer
import json
from kafka import KafkaConsumer

consumer = KafkaConsumer(
    "lab-events",
    bootstrap_servers="kafka:9092",
    group_id="lab-consumer-group-1",
    auto_offset_reset="earliest",
    value_deserializer=lambda x: json.loads(x.decode("utf-8")),
    consumer_timeout_ms=5000
)

for msg in consumer:
    print(f"Partition={msg.partition}, Offset={msg.offset}, Key={msg.key.decode()}, Value={msg.value}")
```

**What this covers:**

- Keyed partitioning (`key=device_id` keeps events for the same sensor ordered in one partition).
- `group_id` and `auto_offset_reset="earliest"`.

---

### **Q22. Build a Spark Structured Streaming pipeline that reads JSON messages from Kafka topic `lab-events`, parses them with a schema, computes running average temperature per `device_id`, and prints results to the console.**

**Answer (PySpark — from `kafka_streaming_unit5.py`):**

```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import from_json, col, avg, count
from pyspark.sql.types import StructType, StructField, StringType, DoubleType

spark = SparkSession.builder.appName("KafkaStreaming").master("local[*]").getOrCreate()
spark.sparkContext.setLogLevel("WARN")

event_schema = StructType([
    StructField("timestamp", StringType(), True),
    StructField("device_id", StringType(), True),
    StructField("temperature", DoubleType(), True),
    StructField("humidity", DoubleType(), True),
    StructField("status", StringType(), True)
])

raw_stream = (spark.readStream
              .format("kafka")
              .option("kafka.bootstrap.servers", "kafka:9092")
              .option("subscribe", "lab-events")
              .option("startingOffsets", "earliest")
              .load())

parsed_df = (raw_stream
             .selectExpr("CAST(value AS STRING) AS json_value")
             .select(from_json(col("json_value"), event_schema).alias("data"))
             .select("data.*"))

agg_df = parsed_df.groupBy("device_id").agg(
    count("*").alias("event_count"),
    avg("temperature").alias("avg_temp")
)

query = (agg_df.writeStream
         .outputMode("complete")
         .format("console")
         .option("truncate", "false")
         .option("checkpointLocation", "/tmp/spark-kafka-checkpoint")
         .start())

query.awaitTermination(30)
query.stop()
```

**What this covers:**

- `readStream.format("kafka")` -> `CAST(value AS STRING)` -> `from_json()` -> `groupBy()` -> `writeStream`.
- `outputMode("complete")` (required for aggregations without watermarks) and `checkpointLocation`.

---

### **Q23. Train a Linear Regression Pipeline (`VectorAssembler` -> `StandardScaler` -> `LinearRegression`) on `housing.csv` and evaluate it using RMSE, MAE, and $R^2$.**

**Answer (PySpark — from `spark_ml_unit6.py`):**

```python
from pyspark.sql import SparkSession
from pyspark.ml import Pipeline
from pyspark.ml.feature import VectorAssembler, StandardScaler
from pyspark.ml.regression import LinearRegression
from pyspark.ml.evaluation import RegressionEvaluator

spark = SparkSession.builder.appName("HousingLR").master("local[*]").getOrCreate()
housing_df = spark.read.csv("/workspace/datasets/raw/housing.csv", header=True, inferSchema=True)

feature_cols = ["sqft", "bedrooms", "bathrooms", "age_years"]
assembler = VectorAssembler(inputCols=feature_cols, outputCol="raw_features")
scaler = StandardScaler(inputCol="raw_features", outputCol="features", withStd=True, withMean=True)
lr = LinearRegression(featuresCol="features", labelCol="price", maxIter=20, regParam=0.1)

pipeline = Pipeline(stages=[assembler, scaler, lr])
train_df, test_df = housing_df.randomSplit([0.8, 0.2], seed=42)

model = pipeline.fit(train_df)
preds = model.transform(test_df)
preds.select("sqft", "price", "prediction").show(5)

for metric in ["rmse", "mae", "r2"]:
    val = RegressionEvaluator(labelCol="price", predictionCol="prediction", metricName=metric).evaluate(preds)
    print(f"{metric.upper()}: {val:.4f}")
```

**What this covers:**

- Spark ML `Pipeline` (`Transformer` + `Estimator`).
- `VectorAssembler`, `StandardScaler`, `LinearRegression`, and `RegressionEvaluator`.

---

### **Q24. Train and evaluate Classification models (Logistic Regression, Decision Tree, LinearSVC, Naive Bayes) on `customer_churn.csv`, and print Accuracy, F1-Score, and the Confusion Matrix (`TP, FP, FN, TN`).**

**Answer (PySpark — from `spark_ml_unit6.py`):**

```python
from pyspark.sql.functions import col
from pyspark.ml import Pipeline
from pyspark.ml.feature import VectorAssembler
from pyspark.ml.classification import LogisticRegression, DecisionTreeClassifier, LinearSVC, NaiveBayes
from pyspark.ml.evaluation import MulticlassClassificationEvaluator

churn_df = spark.read.csv("/workspace/datasets/raw/customer_churn.csv", header=True, inferSchema=True)
features = ["account_age_months", "monthly_charges", "total_charges", "support_tickets", "contract_long"]

assembler = VectorAssembler(inputCols=features, outputCol="features")
train_c, test_c = churn_df.randomSplit([0.7, 0.3], seed=42)

classifiers = {
    "Logistic Regression": LogisticRegression(featuresCol="features", labelCol="churn", maxIter=20),
    "Decision Tree": DecisionTreeClassifier(featuresCol="features", labelCol="churn", maxDepth=4),
    "Linear SVM": LinearSVC(featuresCol="features", labelCol="churn", maxIter=20),
    "Naive Bayes": NaiveBayes(featuresCol="features", labelCol="churn", modelType="multinomial")
}

acc_eval = MulticlassClassificationEvaluator(labelCol="churn", predictionCol="prediction", metricName="accuracy")
f1_eval = MulticlassClassificationEvaluator(labelCol="churn", predictionCol="prediction", metricName="f1")

for name, clf in classifiers.items():
    preds = Pipeline(stages=[assembler, clf]).fit(train_c).transform(test_c)
    acc = acc_eval.evaluate(preds)
    f1 = f1_eval.evaluate(preds)
    tp = preds.filter((col("churn") == 1) & (col("prediction") == 1.0)).count()
    tn = preds.filter((col("churn") == 0) & (col("prediction") == 0.0)).count()
    fp = preds.filter((col("churn") == 0) & (col("prediction") == 1.0)).count()
    fn = preds.filter((col("churn") == 1) & (col("prediction") == 0.0)).count()
    print(f"{name} -> Accuracy: {acc:.4f}, F1: {f1:.4f} | TP={tp}, FP={fp}, FN={fn}, TN={tn}")
```

**What this covers:**

- All 4 classification algorithms in your Unit VI syllabus.
- Manual Confusion Matrix extraction (`TP`, `FP`, `FN`, `TN`) + `MulticlassClassificationEvaluator`.

---

### **Q25. Perform K-Means Clustering (`k = 3`) on `customer_segments.csv` and compute the Pearson Correlation Matrix on `housing.csv`.**

**Answer (PySpark):**

```python
from pyspark.ml.feature import VectorAssembler
from pyspark.ml.clustering import KMeans
from pyspark.ml.evaluation import ClusteringEvaluator
from pyspark.ml.stat import Correlation

# 1. K-Means Clustering
seg_df = spark.read.csv("/workspace/datasets/raw/customer_segments.csv", header=True, inferSchema=True)
assembled = VectorAssembler(inputCols=["annual_income_k", "spending_score_1_to_100"], outputCol="features").transform(seg_df)

kmeans_model = KMeans(featuresCol="features", predictionCol="cluster", k=3, seed=42).fit(assembled)
preds = kmeans_model.transform(assembled)

for i, center in enumerate(kmeans_model.clusterCenters()):
    print(f"Cluster {i} Center: {center}")

silhouette = ClusteringEvaluator(featuresCol="features", predictionCol="cluster", metricName="silhouette").evaluate(preds)
print(f"Silhouette Score: {silhouette:.4f}")
preds.groupBy("cluster").count().show()

# 2. Pearson Correlation Matrix
corr_vec = VectorAssembler(inputCols=["sqft", "bedrooms", "bathrooms", "age_years"], outputCol="corr_features").transform(housing_df)
corr_matrix = Correlation.corr(corr_vec, "corr_features").head()[0].toArray()
print("Pearson Correlation Matrix:\n", corr_matrix)
```

**What this covers:**

- `KMeans`, `clusterCenters()`, `ClusteringEvaluator` (Silhouette Score).
- `Correlation.corr(..., "pearson")` for correlation matrix / heatmap data.

---

## **Quick Revision: Spark SQL, GraphX, Streaming & MLlib Operations**

| Operation / Class | Module | What It Does |
| :--- | :--- | :--- |
| `rdd.toDF(cols)` | Spark SQL (Scala/Py) | Converts an RDD into a DataFrame |
| `spark.createDataFrame(rdd, schema)` | Spark SQL | Converts RDD to DataFrame with explicit `StructType` |
| `df.createOrReplaceTempView("tbl")` | Spark SQL | Registers DataFrame as a session-scoped SQL table |
| `spark.sql("SELECT ...")` | Spark SQL | Runs ANSI SQL query on registered views |
| `df.select()` / `df.filter()` | Spark SQL | Column projection & row filtering |
| `df.groupBy().agg()` / `df.orderBy()` | Spark SQL | Grouping, aggregation, sorting |
| `df1.join(df2, "key", "inner")` | Spark SQL | Relational join (`inner`, `left`, `right`, `outer`, `left_anti`) |
| `sc.broadcast(val)` / `sc.longAccumulator()` | Spark Core | Cluster-wide read-only lookup / distributed counter |
| `Graph(vertices, edges)` | GraphX (Scala) | Builds a Property Graph |
| `graph.triplets`, `inDegrees`, `outDegrees` | GraphX (Scala) | Inspects connected pairs and vertex degrees |
| `graph.subgraph()`, `pageRank()`, `connectedComponents()` | GraphX (Scala) | Filters graph / runs graph algorithms |
| `spark.readStream.format("kafka")` | Structured Streaming | Reads live stream from Kafka topic |
| `from_json(col("value"), schema)` | Structured Streaming | Parses Kafka JSON string into structured columns |
| `writeStream.outputMode("complete")` | Structured Streaming | Outputs full updated aggregation table |
| `VectorAssembler`, `StandardScaler` | Spark MLlib | Combines & scales numeric feature columns |
| `Pipeline(stages=[...])` | Spark MLlib | Chains feature transformers & ML estimators |
| `RegressionEvaluator` / `MulticlassClassificationEvaluator` / `ClusteringEvaluator` | Spark MLlib | Computes RMSE/MAE/R², Accuracy/F1, Silhouette |

---

## **What I Would Prioritise for Tomorrow's Exam**

If you are revising tonight alongside [`RDD's.md`](./RDD's.md), drill these first:

1. **Q5 & Q7** — Converting an RDD to a DataFrame (`toDF`, `StructType`) + `createOrReplaceTempView` (making a table from an RDD).
2. **Q9, Q10 & Q11** — `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`, aggregate functions, and `LIKE` wildcards (`%`, `_`).
3. **Q13 & Q14** — `INNER`, `LEFT`, `RIGHT`, `FULL`, `LEFT ANTI` joins in SQL & DataFrame API.
4. **Q19 & Q20** — GraphX `Graph(users, relationships)`, `triplets`, `inDegrees`, `subgraph`, `pageRank`.
5. **Q22** — Kafka + Spark Structured Streaming 4-step pipeline (`readStream` -> `from_json` -> `groupBy` -> `writeStream`).
6. **Q23, Q24 & Q25** — `VectorAssembler` + `Pipeline` + `LinearRegression` / `LogisticRegression` / `KMeans` + Confusion Matrix & RMSE/R².
