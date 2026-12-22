# INT315: Cluster Computing — Complete Exam & Practical Master Guide

> **Exam Survival & Practical Handbook** covering **100% of the INT315 Syllabus (Units I–VI, CO1–CO6, and all 5 Lab Practicals)**.
>
> **How to use this file tonight:**
> 1. **Need to learn coding fast (RDDs, Tables, Maps, Filters, SQL, ML)?** Start at **Section 0 (Hands-On Coding Bootcamp)** and **Practicals Walkthrough**.
> 2. **Need theory + 5-mark / 10-mark exam answers?** Read **Units I–VI** in order — every topic from your official syllabus PDF is covered with definitions, comparison tables, diagrams, formulas, and code.
> 3. **Want to actually run the code right now?** Your `big-data-lab` Docker cluster is already running — copy-paste the commands in each Practical!

---

## Course Outcomes (CO1–CO6) Quick Map

| CO | Outcome | Primary Unit(s) |
| :--- | :--- | :--- |
| **CO1** | Analyze similarities and differences between Spark and Hadoop | Unit I |
| **CO2** | Discover features and functions of Scala language for Apache Spark | Unit II |
| **CO3** | Discuss in-memory computation of RDDs for faster processing in Spark | Unit I, Unit III |
| **CO4** | Apply Spark MLlib for performing machine learning in big data environment | Unit VI |
| **CO5** | Analyze workflows as well as processing and analysis of big data using Apache Spark | Unit IV, Unit V |
| **CO6** | Apply Spark GraphX for performing graph processing in big data environment | Unit III |

---

## Section 0: Hands-On Coding Bootcamp (Maps, Filters, Tables from RDDs, SQL, Streaming, ML)

If you remember **only one practical coding section** for tomorrow's exam, master these patterns. Everything in Spark exams builds on them.

### 0.1 How to Make a Table from an RDD ("Make a Table in RDDs" -> DataFrame + SQL View)

In Spark, an **RDD** has *no columns or schema* — it is just a distributed collection of tuples/objects. To **make a table** out of an RDD so you can run `SELECT ... FROM ...`, you do **two steps**:
1. **Convert the RDD into a DataFrame** (adds column names + types).
2. **Register a Temporary View** (gives the DataFrame a SQL table name).

#### Method 1 — In Scala (`spark-shell`) using `.toDF()` (Fastest for Exams)
```scala
import spark.implicits._   // REQUIRED for .toDF() in Scala!

// Step 1: Create an RDD of tuples
val rdd = sc.parallelize(Seq(
  (1, "Aarav", "CS", 8.9),
  (2, "Diya",  "IT", 9.2),
  (3, "Rohan", "CS", 7.8)
))

// Step 2: Convert RDD -> DataFrame (Table with column names)
val df = rdd.toDF("id", "name", "dept", "cgpa")
df.printSchema()
df.show()

// Step 3: Register as a SQL Table (Temporary View)
df.createOrReplaceTempView("students")

// Step 4: Run SQL queries on it!
spark.sql("SELECT name, cgpa FROM students WHERE cgpa >= 8.5 ORDER BY cgpa DESC").show()
```

#### Method 2 — In Scala using a `case class` (Gives Explicit Column Names + Types)
```scala
import spark.implicits._

case class Student(id: Int, name: String, dept: String, cgpa: Double)

val rdd = sc.parallelize(Seq(
  Student(1, "Aarav", "CS", 8.9),
  Student(2, "Diya",  "IT", 9.2)
))

val df = rdd.toDF()   // Automatically uses case class field names & types!
df.createOrReplaceTempView("students")
spark.sql("SELECT * FROM students").show()
```

#### Method 3 — In PySpark (`pyspark`) using `toDF()` / `createDataFrame()` (Inferred Schema)
```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("RDDtoTable").master("local[*]").getOrCreate()
sc = spark.sparkContext

# Step 1: Create RDD
raw_rdd = sc.parallelize([
    (101, "Algorithms", 4),
    (102, "Distributed Systems", 4),
    (103, "Cloud Architecture", 3)
])

# Step 2a: Using toDF()
df1 = raw_rdd.toDF(["course_id", "course_name", "credits"])

# Step 2b: Using spark.createDataFrame()
df2 = spark.createDataFrame(raw_rdd, ["course_id", "course_name", "credits"])

# Step 3: Register SQL table & query
df2.createOrReplaceTempView("courses")
spark.sql("SELECT * FROM courses WHERE credits >= 4").show()
```

#### Method 4 — In PySpark with Explicit `StructType` Schema (Production / Viva Favorite)
```python
from pyspark.sql.types import StructType, StructField, IntegerType, StringType

schema = StructType([
    StructField("course_id", IntegerType(), nullable=False),
    StructField("course_name", StringType(), nullable=False),
    StructField("credits", IntegerType(), nullable=True)
])

df_explicit = spark.createDataFrame(raw_rdd, schema=schema)
df_explicit.printSchema()
df_explicit.createOrReplaceTempView("courses_strict")
spark.sql("SELECT course_name, credits FROM courses_strict").show()
```

#### Method 5 — From a CSV or JSON File Directly into a Table
```python
# CSV -> DataFrame -> Table
students_df = spark.read.csv("/workspace/datasets/raw/students.csv", header=True, inferSchema=True)
students_df.createOrReplaceTempView("students")

# JSON -> DataFrame -> Table
employees_df = spark.read.json("/workspace/datasets/raw/employees.json")
employees_df.createOrReplaceTempView("employees")

spark.sql("SELECT department, COUNT(*) AS total, ROUND(AVG(cgpa), 2) AS avg_cgpa FROM students GROUP BY department").show()
```

> **Exam Tip — `createOrReplaceTempView` vs `createGlobalTempView`:**
> - `createOrReplaceTempView("emp")`: Scoped to the **current `SparkSession` only**. Dropped when session ends.
> - `createGlobalTempView("emp")`: Shared **across all `SparkSession`s** in the Spark app; queried using `SELECT * FROM global_temp.emp`.

---

### 0.2 How to Make `map`, `flatMap`, `filter`, `reduceByKey`, `groupByKey`, `join`

Think of RDD transformations as an assembly line. **Nothing runs until an Action** (`collect()`, `count()`, `take(n)`, `reduce()`, `show()`) is called!

#### Quick Mental Cheat Sheet
| Function | Input -> Output Ratio | Purpose | Shuffle? (Narrow/Wide) |
| :--- | :--- | :--- | :--- |
| **`map(f)`** | 1 element -> 1 element | Transform every element | Narrow (Fast) |
| **`flatMap(f)`** | 1 element -> 0, 1, or N elements | Transform + flatten nested lists | Narrow (Fast) |
| **`filter(cond)`** | N elements -> <= N elements | Keep only rows where `cond` is `true` | Narrow (Fast) |
| **`reduceByKey(f)`** | `(K, V)` pairs -> `(K, aggregated V)` | Combine values per key *before* shuffling | Wide (Faster than `groupByKey`) |
| **`groupByKey()`** | `(K, V)` pairs -> `(K, Iterable[V])` | Group all values for each key | Wide (Heavy shuffle!) |
| **`sortByKey()`** | `(K, V)` pairs -> sorted `(K, V)` | Sort pairs by key (`true`=asc, `false`=desc) | Wide |
| **`join(other)`** | `(K, V)` + `(K, W)` -> `(K, (V, W))` | Inner join two Pair RDDs by key | Wide |
| **`union(other)`** | RDD + RDD -> combined RDD | Combine all elements (keeps duplicates) | Narrow |
| **`distinct()`** | RDD -> unique elements | Remove duplicates | Wide |

#### Side-by-Side Scala vs. PySpark Examples

##### 1. `map` and `filter` (Transform + Keep Matching Elements)
**Problem:** Given salaries, keep salaries `> 40000` and give them a `10%` raise.

*Scala:*
```scala
val salaries = sc.parallelize(Seq(("Aman", 35000), ("Riya", 50000), ("Kabir", 45000)))
val updated = salaries
  .filter { case (_, sal) => sal > 40000 }        // or .filter(x => x._2 > 40000)
  .map    { case (name, sal) => (name, sal * 1.1) } // or .map(x => (x._1, x._2 * 1.1))

updated.collect().foreach(println)
// Output:
// (Riya,55000.0)
// (Kabir,49500.0)
```

*PySpark:*
```python
salaries = sc.parallelize([("Aman", 35000), ("Riya", 50000), ("Kabir", 45000)])
updated = (salaries
           .filter(lambda x: x[1] > 40000)
           .map(lambda x: (x[0], x[1] * 1.1)))
print(updated.collect())
# Output: [('Riya', 55000.0), ('Kabir', 49500.0)]
```

##### 2. `map` vs `flatMap` (Classic Exam Question!)
Suppose `lines = ["Spark is fast", "Big Data"]`:
- **`map(line => line.split(" "))`** produces **2 elements** (nested arrays):
  `[ ["Spark", "is", "fast"], ["Big", "Data"] ]`
- **`flatMap(line => line.split(" "))`** produces **5 elements** (flattened):
  `[ "Spark", "is", "fast", "Big", "Data" ]`

##### 3. Word Count (`flatMap` + `map` + `reduceByKey`) — #1 Exam Program!
*Scala:*
```scala
val lines = sc.parallelize(Seq("Spark is fast", "Spark uses RDD", "RDD is resilient"))
val counts = lines
  .flatMap(line => line.toLowerCase.split(" "))
  .filter(word => word.nonEmpty)
  .map(word => (word, 1))
  .reduceByKey((a, b) => a + b)   // or .reduceByKey(_ + _)

counts.collect().foreach(println)
```

*PySpark:*
```python
lines = sc.parallelize(["Spark is fast", "Spark uses RDD", "RDD is resilient"])
counts = (lines
          .flatMap(lambda line: line.lower().split(" "))
          .filter(lambda w: len(w) > 0)
          .map(lambda w: (w, 1))
          .reduceByKey(lambda a, b: a + b))
for word, cnt in counts.collect():
    print(f"{word} -> {cnt}")
```

##### 4. Scala Collections `map` and `filter` (Without Spark — Unit II!)
Exams also ask `map` and `filter` on plain **Scala `List` and `Map`**!
```scala
// Scala List map & filter
val nums = List(1, 2, 3, 4, 5, 6)
val evens = nums.filter(x => x % 2 == 0)     // List(2, 4, 6)
val doubled = nums.map(_ * 2)                // List(2, 4, 6, 8, 10, 12)
val evenSquares = nums.filter(_ % 2 == 0).map(x => x * x) // List(4, 16, 36)

// Scala Map (key -> value dictionary)
val marks = Map("Alice" -> 88, "Bob" -> 62, "Charlie" -> 95)
val passed = marks.filter { case (name, score) => score >= 70 } // Map(Alice -> 88, Charlie -> 95)
val boosted = marks.map { case (name, score) => (name, score + 5) }
// Access safely:
marks.getOrElse("David", 0) // 0
```

---

## UNIT I: Introduction to Apache Spark & Hadoop (CO1, CO3)

### 1.1 Limitations of Hadoop MapReduce
Hadoop MapReduce processes huge datasets across clusters using HDFS, but it has major bottlenecks:
1. **Disk-Bound Execution (High I/O Latency):** After every `Map` and `Reduce` phase, intermediate results are written to and read from disk/HDFS. Slow for multi-step workflows.
2. **Poor for Iterative Algorithms:** Machine learning (K-Means, Logistic Regression) and Graph algorithms (PageRank) loop over data 10–100+ times. MapReduce reloads from disk every iteration.
3. **Batch-Only Processing:** Cannot handle real-time streaming or sub-second interactive queries.
4. **Rigid Programming Model:** Everything must be forced into `Map` + `Reduce` pairs; complex pipelines require chaining multiple independent MapReduce jobs.
5. **No In-Memory Caching:** No built-in mechanism to persist working datasets in RAM across jobs.

### 1.2 Batch vs. Real-Time (Stream) Processing

| Dimension | Batch Processing | Real-Time / Stream Processing |
| :--- | :--- | :--- |
| **Data Input** | Bounded, stored static datasets (files, DBs) | Unbounded, continuous data streams |
| **Latency** | Minutes to hours | Milliseconds to a few seconds |
| **Execution Trigger** | Scheduled / manual (e.g., nightly payroll) | Continuous / micro-batch / event-driven |
| **Resource Usage** | High burst compute during batch window | Steady, continuous compute |
| **Examples** | Monthly billing, ETL warehouse load, log archive | Fraud detection, IoT sensor alerts, live dashboard |
| **Tools** | Hadoop MapReduce, Spark Batch | Apache Kafka + Spark Structured Streaming, Flink |

### 1.3 Application of Stream Processing & In-Memory Processing
- **In-Memory Processing:** Keeps intermediate datasets in cluster **RAM** instead of writing to disk after every step, delivering **up to 100x faster** performance in memory (and ~10x on disk) vs MapReduce. Essential for iterative ML, interactive SQL analytics, and graph traversal.
- **Stream Processing Applications:** Credit card fraud detection, stock market anomaly alerts, IoT telemetry monitoring, clickstream personalization, and network intrusion detection.

### 1.4 Apache Spark: Features, Benefits & Architecture
- **What is Spark?** An open-source, unified, distributed in-memory cluster computing framework originally developed at UC Berkeley AMPLab (2009) and donated to Apache.
- **Key Features & Benefits:**
  1. **Speed:** In-memory computation + DAG execution engine + Catalyst/Tungsten optimization.
  2. **Unified Engine:** One platform for Batch (Core/RDD), SQL (Spark SQL), Streaming (Structured Streaming), ML (MLlib), and Graphs (GraphX).
  3. **Polyglot APIs:** Write applications in **Scala**, **Python (PySpark)**, **Java**, **R**, or **SQL**.
  4. **Lazy Evaluation & DAG Optimizer:** Builds an optimal execution plan before running anything.
  5. **Fault Tolerance:** Automatically recovers lost partitions via RDD **Lineage** (no costly replication needed for intermediate data).
  6. **Flexible Deployment:** Runs on Standalone, YARN, Kubernetes, or Mesos; reads HDFS, S3, Kafka, Cassandra, JDBC, etc.

#### Spark Cluster Architecture
```mermaid
flowchart LR
    subgraph Driver["Driver Program"]
        SC["SparkContext / SparkSession"]
        DAG["DAG Scheduler & Task Scheduler"]
    end
    CM["Cluster Manager\n(Standalone Master / YARN / K8s)"]
    subgraph W1["Worker Node 1"]
        E1["Executor\n[Tasks + Cache RAM]"]
    end
    subgraph W2["Worker Node 2"]
        E2["Executor\n[Tasks + Cache RAM]"]
    end
    SC <--> CM
    CM --> W1
    CM --> W2
    DAG -->|"Assigns Tasks"| E1
    DAG -->|"Assigns Tasks"| E2
```
- **Driver:** Runs `main()`, holds `SparkContext`/`SparkSession`, converts transformations into a DAG of **Stages** and **Tasks**.
- **Cluster Manager:** Allocates CPU & memory across nodes (Standalone Master, YARN, Kubernetes).
- **Worker Nodes & Executors:** Worker hosts JVM **Executor** processes; Executors run parallel **Tasks** on data partitions and store cached RDDs/DataFrames in memory.

### 1.5 Spark vs. Hadoop Ecosystem Comparison (Guaranteed Exam Table!)

| Feature | Apache Hadoop (MapReduce) | Apache Spark |
| :--- | :--- | :--- |
| **Storage vs Compute** | Includes **HDFS** (storage) + **MapReduce** (compute) | **Compute engine only** (uses HDFS, S3, local FS, Kafka, etc.) |
| **Processing Model** | Disk-based batch only | **In-memory** DAG engine (Batch + Streaming + SQL + ML + Graph) |
| **Speed** | Slower (disk read/write every stage) | Up to **100x faster** in memory |
| **Iterative Workloads** | Very slow (re-reads HDFS every loop) | Very fast (`.cache()` / `.persist()` in RAM) |
| **Fault Tolerance** | Data replication across HDFS blocks (default 3x) | **RDD Lineage** recomputation |
| **Ease of Use** | Verbose Java boilerplate | Concise functional APIs in Scala, Python, SQL, Java, R |
| **Cost / Hardware** | Cheaper commodity disks | Needs higher RAM (though falls back to disk if needed) |
| **Real-Time Support** | Not native (needs Storm/Flink/etc.) | Native **Spark Streaming / Structured Streaming** |

### 1.6 Installation of Spark as a Standalone User
**Traditional Standalone Setup (Linux):**
1. Install Java (JDK 8/11/17) and set `JAVA_HOME`.
2. Download Spark tarball (e.g., `spark-3.5.3-bin-hadoop3.tgz`), extract to `/opt/spark`, set `SPARK_HOME` and add `$SPARK_HOME/bin:$SPARK_HOME/sbin` to `PATH`.
3. Start Standalone Master: `start-master.sh` (Master URL `spark://<host>:7077`, Web UI port `8080`).
4. Start Standalone Worker: `start-worker.sh spark://<host>:7077`.
5. Submit job: `spark-submit --master spark://<host>:7077 app.py` or open `spark-shell` / `pyspark`.

**In Your Lab (`big-data-lab` Docker Cluster):**
- Master runs on `spark://spark-master:7077` (Web UI: `http://127.0.0.1:8085`).
- Two workers run on `http://127.0.0.1:8086` and `http://127.0.0.1:8087`.

---

## UNIT II: Introduction to Programming in Scala (CO2)

### 2.1 Features of Scala
Scala = **Sca**lable **La**nguage (created by Martin Odersky, runs on JVM):
1. **Object-Oriented + Functional Hybrid:** Every value is an object, and every function is a first-class value.
2. **Statically Typed with Type Inference:** Catches type bugs at compile time without verbose type annotations.
3. **Runs on JVM & Java Interoperable:** Can directly call Java libraries and runs anywhere Java runs (native language of Apache Spark).
4. **Immutability by Default:** Encourages `val` and immutable collections for safe concurrency/distributed computing.
5. **Concise & Expressive Syntax:** Semicolons are optional, pattern matching is powerful, higher-order functions simplify data transformations.

### 2.2 `val` vs `var` & Type Inference
- **`val` (Value — Immutable):** Cannot be reassigned after initialization (like `final` in Java). **Preferred in Spark/Scala.**
- **`var` (Variable — Mutable):** Can be reassigned later.
- **Type Inference:** Scala compiler automatically deduces the data type from the assigned literal/expression.

```scala
val pi: Double = 3.14159     // Explicit type, immutable
val count = 100              // Compiler infers Int
val name = "Spark"           // Compiler infers String
// count = 200               // COMPILE ERROR: reassignment to val

var score = 50               // Mutable, inferred Int
score = 75                   // Allowed
```

### 2.3 Basic Data Types & Literals in Scala

Scala Type Hierarchy: `Any` -> (`AnyVal` for value types + `AnyRef` for reference/object types).
| Data Type | Description | Example Literal |
| :--- | :--- | :--- |
| `Byte`, `Short`, `Int`, `Long` | Signed integers (8, 16, 32, 64-bit) | `42`, `1000L` |
| `Float`, `Double` | IEEE 754 floating-point (32, 64-bit) | `3.14f`, `3.14159` |
| `Boolean` | Logical truth value | `true`, `false` |
| `Char` | 16-bit Unicode character | `'A'` |
| `String` | Immutable text sequence (from `java.lang.String`) | `"Cluster Computing"`, `s"Val=$x"` |
| `Unit` | Represents "no meaningful value" (like `void`) | `()` |
| `Null` / `Nothing` | `Null` = subtype of all `AnyRef`; `Nothing` = subtype of all types | `null` |

### 2.4 Operators and Methods in Scala
In Scala, **all operators are actually methods on objects!**
```scala
val a = 10
val b = 20

val r1 = a + b        // Infix operator notation
val r2 = a.+(b)       // Exact same thing as a method call!

val s1 = "hello world" indexOf 'o'     // Infix method call -> 4
val s2 = "hello world".indexOf('o')    // Dot notation -> 4
```
Categories: Arithmetic (`+`, `-`, `*`, `/`, `%`), Relational (`==`, `!=`, `<`, `>`, `<=`, `>=`), Logical (`&&`, `||`, `!`), Bitwise (`&`, `|`, `^`, `<<`, `>>`), Assignment (`=`, `+=`, `-=`).
*(Note: `==` in Scala compares **value equality**, unlike Java where `==` checks reference equality!)*

### 2.5 Mutable vs. Immutable Collections: Lists, Maps, and Streams

| Collection | Package | Can Add/Update In-Place? | Characteristics |
| :--- | :--- | :--- | :--- |
| **Immutable** | `scala.collection.immutable._` (Default!) | **No** (returns a new collection) | Thread-safe, functional, default `List`, `Map`, `Set`, `Vector` |
| **Mutable** | `scala.collection.mutable._` (Must import) | **Yes** (`+=`, `update`, etc.) | Modifies memory in-place (`ArrayBuffer`, `mutable.Map`, `mutable.Set`) |

#### 1. `List` (Immutable Linked List — Ordered, Allows Duplicates)
```scala
val nums = List(10, 20, 30, 40)
val prepended = 5 :: nums              // List(5, 10, 20, 30, 40)  ('::' cons operator)
val combined = nums ::: List(50, 60)   // Concatenate two lists
println(nums.head)                     // 10 (first element)
println(nums.tail)                     // List(20, 30, 40) (all except head)
println(nums.isEmpty)                  // false
println(nums.map(_ * 2))               // List(20, 40, 60, 80)
println(nums.filter(_ > 20))           // List(30, 40)
```

#### 2. `Map` (Key-Value Pairs — Unique Keys)
```scala
// Immutable Map (default)
val dept = Map("CS" -> "Computer Science", "IT" -> "Information Tech")
println(dept("CS"))                           // "Computer Science" (throws exception if missing!)
println(dept.getOrElse("EC", "Not Found"))    // Safe lookup -> "Not Found"
val dept2 = dept + ("EC" -> "Electronics")    // Returns a NEW map

// Mutable Map
import scala.collection.mutable
val scores = mutable.Map("Alice" -> 85, "Bob" -> 90)
scores("Charlie") = 95                        // Modifies in-place
scores += ("Dave" -> 88)
scores -= "Bob"
```

#### 3. `Stream` (Lazy List — Evaluated Only When Needed!)
A **Stream** (in Scala 2.12; renamed `LazyList` in Scala 2.13+) is a lazy collection whose tail elements are **not computed until accessed**. This allows representing **infinite sequences** without running out of memory!
- Operator **`#::`** is the lazy cons operator (like `::` for `List`).

```scala
// Infinite Fibonacci Stream in Scala 2.12
val fibStream: Stream[BigInt] = {
  def loop(h: BigInt, n: BigInt): Stream[BigInt] = h #:: loop(n, h + n)
  loop(0, 1)
}

// Nothing beyond the first element is computed until requested!
val first10 = fibStream.take(10).toList
println(first10) // List(0, 1, 1, 2, 3, 5, 8, 13, 21, 34)
```

### 2.6 Functions in Scala
1. **Standard Method (`def`):**
   ```scala
   def add(a: Int, b: Int): Int = {
     a + b   // Last expression is automatically returned (no 'return' needed)
   }
   ```
2. **Default & Named Arguments:**
   ```scala
   def greet(name: String, prefix: String = "Hello"): String = s"$prefix, $name!"
   greet("Aarav")                      // "Hello, Aarav!"
   greet(prefix = "Hi", name = "Diya") // "Hi, Diya!"
   ```
3. **Anonymous Function (Lambda) / Function Value:**
   ```scala
   val square: Int => Int = (x: Int) => x * x
   val addOne = (x: Int) => x + 1
   ```
4. **Higher-Order Function (Takes a function as parameter or returns a function):**
   ```scala
   def applyOp(x: Int, f: Int => Int): Int = f(x)
   println(applyOp(6, square))     // 36
   println(applyOp(6, _ * 10))     // 60 (placeholder '_')
   ```
5. **Recursive Function (requires explicit return type!):**
   ```scala
   def factorial(n: Int): BigInt = if (n <= 1) 1 else n * factorial(n - 1)
   ```

---

## UNIT III: RDDs & Spark GraphX Analytics (CO3, CO6)

### 3.1 RDD Definition & Core Properties
**RDD (Resilient Distributed Dataset):** Spark's fundamental, **immutable**, **partitioned**, **fault-tolerant**, **lazily evaluated**, **in-memory** distributed collection of elements.
- **Resilient:** Recovers lost partitions automatically using the **Lineage Graph** (DAG of parent RDDs + operations).
- **Distributed:** Partitioned across worker nodes in a cluster.
- **Dataset:** Typed collection of records.

### 3.2 Invoking the Spark Shell
```bash
# Scala Spark Shell (provides pre-built 'sc' SparkContext and 'spark' SparkSession)
docker exec -it big-data-dev spark-shell
# Useful REPL commands: :paste (multi-line), :help, :quit

# Python PySpark Shell
docker exec -it big-data-dev pyspark
```
*(In Spark UI / shell logs, `[Stage 0:> (0 + 4) / 4]` means `0` tasks completed, `4` tasks running, `4` total tasks.)*

### 3.3 Creating RDDs (4 Ways)
1. **From an in-memory collection (`parallelize`):** `val r1 = sc.parallelize(Seq(1, 2, 3, 4), numSlices = 2)`
2. **From external storage (`textFile`):** `val r2 = sc.textFile("/workspace/datasets/raw/sample_text.txt")`
3. **From an existing RDD (via transformation):** `val r3 = r2.flatMap(_.split(" "))`
4. **From a DataFrame (`df.rdd`):** `val r4 = df.rdd`

### 3.4 Narrow vs. Wide Transformations & Actions
- **Transformations (Lazy -> return new RDD):**
  - **Narrow (No shuffle, 1-to-1 partition):** `map`, `flatMap`, `filter`, `union`, `mapPartitions`.
  - **Wide (Triggers network shuffle -> new Stage):** `reduceByKey`, `groupByKey`, `join`, `distinct`, `sortByKey`, `repartition`.
- **Actions (Eager -> trigger DAG execution & return value to driver):**
  `collect()`, `count()`, `take(n)`, `first()`, `top(n)`, `reduce(f)`, `countByValue()`, `foreach(f)`, `saveAsTextFile(path)`.

> **`reduceByKey` vs `groupByKey` (Classic Exam Question!):**
> - **`groupByKey()`** sends **all** `(K, V)` pairs over the network during shuffle, then groups them into `(K, Iterable[V])`. High network & memory overhead (can cause OOM).
> - **`reduceByKey(func)`** performs **map-side combining (local aggregation)** on each partition *before* shuffling across the network. **Much faster and safer!**

### 3.5 Persistence (`cache()` vs `persist()`)
- `rdd.cache()` is shorthand for `rdd.persist(StorageLevel.MEMORY_ONLY)`.
- Other levels: `MEMORY_AND_DISK`, `MEMORY_ONLY_SER`, `DISK_ONLY`, `MEMORY_AND_DISK_2` (2x replicated).
- Free memory manually when done: `rdd.unpersist()`.

### 3.6 Shared Variables: Broadcast Variables & Accumulators
Normally, Spark ships a copy of variables used inside closures to every task. For large lookups or global counters, Spark provides two special shared variables:

1. **Broadcast Variables (`sc.broadcast(value)`):**
   - **Read-only** variable cached once per **worker node** (instead of sent with every task).
   - **Use case:** Lookup tables / small dimension dictionaries (e.g., mapping `"CA"` -> `"California"` across millions of rows — broadcast join!).
   ```scala
   val stateMap = sc.broadcast(Map("CA" -> "California", "NY" -> "New York"))
   val res = codesRdd.map(code => stateMap.value.getOrElse(code, "Other"))
   ```

2. **Accumulators (`sc.longAccumulator("name")`):**
   - **Write-only** by worker tasks (`add()`), **read-only** by the driver (`.value`).
   - Used for distributed counters/sums (e.g., counting blank/corrupted lines, error counts) without triggering extra jobs.
   - *Exam caveat:* Update accumulators inside **Actions** (like `foreach`) or be aware that lazy transformations re-run if a partition fails or an RDD is uncached and recomputed!
   ```scala
   val blankCount = sc.longAccumulator("BlankLines")
   val valid = lines.filter { l => if (l.trim.isEmpty) { blankCount.add(1); false } else true }
   valid.count()
   println(blankCount.value)
   ```

---

### 3.7 Spark GraphX & Graph Analytics (CO6)

#### What is GraphX?
**Spark GraphX** is Apache Spark's API for **graphs and graph-parallel computation**. It unifies ETL, exploratory analysis, and iterative graph algorithms (like PageRank, Connected Components, Triangle Counting) on top of RDDs.

> **Important Exam Fact:** Spark GraphX is available in **Scala and Java only** — there is **no official Python (PySpark) API for GraphX**. In Python, **GraphFrames** (built on DataFrames) is used instead.

#### Core GraphX Data Model: Property Graph
A **Property Graph** is a directed multigraph with user-defined properties attached to each vertex and edge:
- **Vertices:** `VertexRDD[VD]` = `RDD[(VertexId, VD)]` where **`VertexId` is `Long` (`64-bit` integer)** (why `Long`? Handles billions of vertices uniquely and fits compactly in primitive JVM arrays without object boxing overhead!).
- **Edges:** `EdgeRDD[ED]` = `RDD[Edge[ED]]` where `Edge(srcId: VertexId, dstId: VertexId, attr: ED)`.
- **Triplets:** `EdgeTriplet[VD, ED]` combines `(srcId, srcAttr, dstId, dstAttr, attr)` — lets you see source node + edge + destination node together!

```mermaid
flowchart LR
    V1["Vertex 1L\n('Prof. Sharma', 'Advisor')"] -->|"Edge(1L, 2L, 'advises')"| V2["Vertex 2L\n('Alice', 'PhD Student')"]
    V1 -->|"Edge(1L, 3L, 'advises')"| V3["Vertex 3L\n('Bob', 'Masters')"]
    V2 -->|"Edge(2L, 3L, 'collaborates')"| V3
```

#### Key GraphX Features
1. **Immutability & Fault Tolerance:** Backed by Spark RDDs and vertex-cut partitioning (edges are partitioned; vertices may be replicated across partitions).
2. **Unified Graph + Collection Views:** View the same data as a graph (`graph.triplets`) or as RDDs (`graph.vertices`, `graph.edges`).
3. **Pregel API (`graph.pregel(...)`):** Bulk-Synchronous Parallel (BSP) iterative message-passing engine ("think like a vertex") for shortest paths, PageRank, etc.
4. **Built-in Algorithms:** PageRank, Connected Components, Strongly Connected Components, Triangle Count, Label Propagation, SVD++.

#### Essential GraphX Operations (from `Unit3_GraphXAnalytics.scala`)
- **Structural Properties:** `graph.numVertices`, `graph.numEdges`, `graph.inDegrees`, `graph.outDegrees`, `graph.degrees`
- **Property Operators:**
  - `graph.mapVertices((id, attr) => newAttr)`
  - `graph.mapEdges(edge => newAttr)`
  - `graph.mapTriplets(triplet => newAttr)`
- **Structural Operators:**
  - `graph.reverse` (flips edge directions)
  - `graph.subgraph(epred = e => ..., vpred = (id, attr) => ...)` (filters vertices/edges while maintaining valid graph)
  - `graph.mask(otherGraph)` (intersection)
  - `graph.groupEdges((e1, e2) => mergedAttr)` (merges parallel edges)
- **Join Operators:**
  - `graph.joinVertices(table)((id, oldAttr, tableVal) => newAttr)` (updates matched vertices, keeps same type `VD`)
  - `graph.outerJoinVertices(table)((id, oldAttr, optTableVal) => newAttr)` (can change vertex type `VD2`, handles missing keys with `Option`)
- **Neighborhood Aggregation:** `graph.aggregateMessages(sendMsg, mergeMsg)` (replaces older `mapReduceTriplets`).
- **Built-in Graph Algorithms:**
  - `graph.pageRank(0.001).vertices` — Computes importance/influence rank of nodes.
  - `graph.connectedComponents().vertices` — Finds connected clusters (labels each node with lowest vertex ID in its component).
  - `graph.triangleCount().vertices` — Counts triangles passing through each vertex (social network clustering).

### 3.8 Feature Extraction and Transformation (Unit III / ML Bridge)
Syllabus lists **"Feature extraction and transformation"** in Unit III (and used heavily in Unit VI):
Raw data (text, categories, unscaled numbers) cannot be fed directly into ML/Graph algorithms. Spark provides **Feature Transformers & Estimators** in `pyspark.ml.feature`:
1. **Feature Extraction (from raw data -> numeric vectors):**
   - `Tokenizer` / `RegexTokenizer`: Splits text sentences into word arrays.
   - `StopWordsRemover`: Removes common filler words (`"the"`, `"is"`, `"a"`).
   - `HashingTF` + `IDF` (TF-IDF) or `CountVectorizer`: Converts word tokens into numeric term-frequency vectors.
   - `Word2Vec`: Maps words into dense semantic vectors.
2. **Feature Transformation (modifying/combining columns):**
   - `StringIndexer`: Converts categorical strings (`"CS"`, `"IT"`) into numeric indices (`0.0`, `1.0`).
   - `OneHotEncoder`: Converts indexed categories into binary vectors to avoid false ordinal ordering.
   - `VectorAssembler`: Combines multiple feature columns into a single dense/sparse `features` vector column (required by all Spark ML algorithms).
   - `StandardScaler` / `MinMaxScaler`: Normalizes numeric features so large scales (e.g., `sqft=2500` vs `bedrooms=3`) don't dominate the model.
   - `PCA` (Principal Component Analysis) / `Binarizer` / `Bucketizer`.

---

## UNIT IV: Running SQL Queries using Spark SQL (CO5)

### 4.1 Importance & Features of Spark SQL
**Spark SQL** is Spark's module for structured and semi-structured data processing (**it is a query engine, NOT a database**). It arose to solve **Apache Hive's limitations** (MapReduce disk latency on 10–200 GB data, no resume capability on failure).

**Key Features:**
1. **Integrated:** Seamlessly mix SQL queries with Python/Scala/Java code.
2. **Unified Data Access:** Single DataFrame API reads CSV, JSON, Parquet, Avro, ORC, Hive tables, JDBC/ODBC databases.
3. **Hive Compatibility:** Reuses Hive MetaStore, UDFs, and HiveQL.
4. **Standard Connectivity:** Supports JDBC/ODBC for BI tools (Tableau, Power BI).
5. **High Performance & Scalability:** Powered by **Catalyst Optimizer** & **Project Tungsten**.

### 4.2 Spark SQL Architecture: Catalyst Optimizer & Project Tungsten
```mermaid
flowchart LR
    SQL["SQL Query or DataFrame API"] --> ULP["Unresolved Logical Plan"]
    ULP -->|"Catalog Analysis"| LP["Analyzed Logical Plan"]
    LP -->|"Catalyst Optimization\n(Predicate Pushdown,\nConstant Folding,\nProjection Pruning)"| OLP["Optimized Logical Plan"]
    OLP -->|"Cost-Based Planning"| PP["Physical Plan\n(BroadcastHashJoin,\nHashAggregate)"]
    PP -->|"Tungsten Whole-Stage Codegen"| EXEC["Fast Bytecode Execution on RDDs"]
```
- **Catalyst Optimizer:** Tree-based query optimizer that applies rules like **Predicate Pushdown** (filter rows as early as possible, e.g., at Parquet read) and **Column Pruning** (read only requested columns). Because both `spark.sql(...)` and DataFrame API (`df.filter(...).select(...)`) pass through Catalyst, **they run at the exact same speed!**
- **Project Tungsten:** Optimizes CPU & memory by storing binary data **off-heap** (bypassing JVM Garbage Collection overhead), cache-aware computation, and whole-stage bytecode generation.

### 4.3 RDD vs. DataFrame vs. Dataset

| Feature | RDD | DataFrame | Dataset (Scala/Java only) |
| :--- | :--- | :--- | :--- |
| **Data Representation** | Opaque JVM/Python objects | Structured rows (`Row`) + named columns | Strongly-typed JVM objects (`Dataset[T]`) |
| **Schema** | None | Yes (runtime checked) | Yes (compile-time + runtime) |
| **Optimization** | Manual (No Catalyst) | Catalyst + Tungsten | Catalyst + Tungsten |
| **Type Safety** | Compile-time (in Scala) | **Runtime only** (syntax errors caught at runtime) | **Compile-time** type safety |
| **Languages** | Scala, Java, Python, R | Scala, Java, Python, R | **Scala & Java only** (Python lacks static types) |

### 4.4 Converting RDDs to DataFrames
*(See Section 0.1 above for all 5 code examples: `.toDF(...)`, `case class` + `.toDF()`, `spark.createDataFrame(rdd, cols)`, `spark.createDataFrame(rdd, StructType)`, and `spark.read.csv/json/parquet`.)*

### 4.5 Joins, `groupBy`, `orderBy`, Aggregate Functions & SQL Wildcards

#### 1. Aggregate Functions
`COUNT(*)`, `COUNT(col)`, `SUM(col)`, `AVG(col)`, `MIN(col)`, `MAX(col)`, `ROUND(val, n)`.
- **`WHERE` vs `HAVING`:** `WHERE` filters individual rows **before** `GROUP BY`; `HAVING` filters groups **after** `GROUP BY` + aggregation!

```sql
SELECT
    department,
    COUNT(*) AS student_count,
    ROUND(AVG(cgpa), 2) AS avg_cgpa,
    MAX(cgpa) AS max_cgpa,
    MIN(cgpa) AS min_cgpa
FROM students
WHERE cgpa >= 6.0
GROUP BY department
HAVING AVG(cgpa) > 8.0
ORDER BY avg_cgpa DESC
```

#### 2. SQL Wildcards (`LIKE` Operator)
Used in `WHERE` clauses for pattern matching:
- **`%`** — Matches **zero, one, or multiple** characters.
- **`_`** — Matches **exactly ONE** single character.

```sql
-- Names starting with 'A' (e.g., Aarav, Ananya)
SELECT name FROM students WHERE name LIKE 'A%';

-- Cities containing 'gal' anywhere (e.g., Bengaluru)
SELECT name, city FROM students WHERE city LIKE '%gal%';

-- Exactly 4-letter names ending in 'a' (e.g., Riya, Diya)
SELECT name FROM students WHERE name LIKE '___a';
```

#### 3. Joins in Spark SQL & DataFrame API
Assume `employees (emp_id, name, dept_id, salary)` and `departments (dept_id, dept_name, location)`:

| Join Type | Behavior | SQL Syntax | DataFrame API (`how=`) |
| :--- | :--- | :--- | :--- |
| **INNER JOIN** | Only matching keys in both tables | `FROM employees e INNER JOIN departments d ON e.dept_id = d.dept_id` | `emp.join(dept, "dept_id", "inner")` |
| **LEFT (OUTER) JOIN** | All left rows + matched right (`NULL` if no match) | `LEFT JOIN ... ON ...` | `emp.join(dept, "dept_id", "left")` |
| **RIGHT (OUTER) JOIN** | All right rows + matched left (`NULL` if no match) | `RIGHT JOIN ... ON ...` | `emp.join(dept, "dept_id", "right")` |
| **FULL OUTER JOIN** | All rows from both (`NULL` where unmatched) | `FULL OUTER JOIN ... ON ...` | `emp.join(dept, "dept_id", "outer")` |
| **CROSS JOIN** | Cartesian product (`M x N` rows) | `CROSS JOIN` | `emp.crossJoin(dept)` |
| **LEFT SEMI JOIN** | Left rows that *have* a match in right (no right cols) | `LEFT SEMI JOIN` | `emp.join(dept, "dept_id", "left_semi")` |
| **LEFT ANTI JOIN** | Left rows that have *NO* match in right | `LEFT ANTI JOIN` | `emp.join(dept, "dept_id", "left_anti")` |

---

## UNIT V: Spark Streaming with Apache Kafka (CO5)

### 5.1 Fundamentals of Apache Kafka
- **What is Apache Kafka?** An open-source, distributed **event streaming platform** (originally built at LinkedIn) designed for high-throughput, low-latency, fault-tolerant, persistent publish-subscribe messaging.
- **Why Kafka?** Decouples data producers (sensors, web apps, logs) from data consumers (Spark, databases, dashboards) and buffers bursts safely on disk.

### 5.2 Apache Kafka Cluster Architecture
```mermaid
flowchart LR
    P["Producers\n(IoT / Web Apps)"] -->|"Publish Events"| T["Topic: lab-events"]
    subgraph Cluster["Kafka Cluster (KRaft Mode / Brokers)"]
        T --> P0["Partition 0: [0][1][2]..."]
        T --> P1["Partition 1: [0][1][2]..."]
        T --> P2["Partition 2: [0][1][2]..."]
    end
    P0 & P1 & P2 -->|"Pull by Offset"| CG["Consumer Group\n(Spark / Python Consumers)"]
```

**Core Building Blocks:**
1. **Broker:** A Kafka server storing topics/partitions and serving produce/fetch requests. Multiple brokers form a cluster.
2. **Topic:** A logical category/feed name to which records are published (e.g., `lab-events`).
3. **Partition:** Topics are split into ordered, immutable logs called **partitions** for parallelism and horizontal scaling.
4. **Offset:** A unique sequential integer (`0, 1, 2, ...`) identifying each message inside a partition. Consumers track their own offset!
5. **Replication & Leader/Follower:** Each partition has 1 **Leader** (handles all reads/writes) and `N-1` **Followers** (replicas in ISR = In-Sync Replicas) for fault tolerance.
6. **ZooKeeper vs. KRaft Mode:**
   - **Legacy (ZooKeeper):** External ZooKeeper cluster managed broker metadata & controller election.
   - **Modern (KRaft — Kafka Raft, Kafka 3.x+):** Metadata is stored inside Kafka itself via Raft consensus—simpler, faster failover, zero ZooKeeper needed (used in your `big-data-lab` with Kafka `3.7.0`).

### 5.3 Producer & Consumer Messaging Model
- **Producers:** Push records (`key, value, timestamp`) to topics.
  - If `key` is `null` -> Round-robin / sticky partitioning across partitions.
  - If `key` is provided (e.g., `device_id`) -> `hash(key) % num_partitions` -> guarantees **same key always goes to same partition (preserving order per key)**.
  - **`acks` setting:** `acks=0` (fire-and-forget), `acks=1` (leader ack), `acks=all` (leader + all ISR replicas ack — strongest durability).
- **Consumers & Consumer Groups (How Kafka Supports BOTH Queuing & Pub-Sub!):**
  - Consumers **pull** messages at their own pace using offsets.
  - **Same Consumer Group (`group_id`):** Partitions are divided among consumers in the group -> **Point-to-Point / Queue** (load-balancing; each message processed once by the group).
  - **Different Consumer Groups:** Each group gets a full copy of all messages -> **Publish-Subscribe (Broadcast)**!
  - *Rule:* Max active consumers in a group = number of partitions (extra consumers sit idle).

### 5.4 Kafka Installation & Essential CLI Commands
In `big-data-lab` (running in `kafka` container on `kafka:9092` internal / `127.0.0.1:9092` host):
```bash
# 1. Create a topic with 3 partitions
docker exec kafka /opt/kafka/bin/kafka-topics.sh --create \
  --topic lab-events --bootstrap-server localhost:9092 \
  --partitions 3 --replication-factor 1

# 2. List topics
docker exec kafka /opt/kafka/bin/kafka-topics.sh --list --bootstrap-server localhost:9092

# 3. Describe topic (partitions, leader, replicas, ISR)
docker exec kafka /opt/kafka/bin/kafka-topics.sh --describe --topic lab-events --bootstrap-server localhost:9092

# 4. Console Producer & Consumer
docker exec -it kafka /opt/kafka/bin/kafka-console-producer.sh --topic lab-events --bootstrap-server localhost:9092
docker exec -it kafka /opt/kafka/bin/kafka-console-consumer.sh --topic lab-events --from-beginning --bootstrap-server localhost:9092
```

### 5.5 Integration of Apache Kafka with Spark (Structured Streaming)
Spark Structured Streaming treats a live Kafka stream as an **unbounded DataFrame table** where new messages arrive as new rows!

**Standard 4-Step Structured Streaming Pipeline (from `kafka_streaming_unit5.py`):**
1. **`readStream` from Kafka:** Connects to `kafka:9092`, subscribes to `lab-events`.
2. **Cast & Parse JSON (`from_json`):** Kafka gives binary `key` and `value` -> cast `value` to `STRING` -> parse with `StructType` schema.
3. **Transform / Aggregate:** Group by `device_id` (or time window) and compute `count`, `avg`, `max`.
4. **`writeStream` to Sink:** Output to `console`, `parquet`, `kafka`, or `memory`, with a **`checkpointLocation`** for fault tolerance.

```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import from_json, col, avg, count
from pyspark.sql.types import StructType, StructField, StringType, DoubleType

spark = SparkSession.builder.appName("KafkaStream").getOrCreate()

schema = StructType([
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

parsed = (raw_stream
          .selectExpr("CAST(value AS STRING) AS json_str")
          .select(from_json(col("json_str"), schema).alias("data"))
          .select("data.*"))

agg_df = parsed.groupBy("device_id").agg(count("*").alias("events"), avg("temperature").alias("avg_temp"))

query = (agg_df.writeStream
         .outputMode("complete")
         .format("console")
         .option("checkpointLocation", "/tmp/spark-kafka-checkpoint")
         .start())
query.awaitTermination(30)
```

**Three Streaming Output Modes:**
| Mode | Behavior | When to Use |
| :--- | :--- | :--- |
| **`append`** (Default) | Writes only **new** rows added since last trigger | Non-aggregated queries or windowed queries with watermarks |
| **`complete`** | Writes the **entire** updated result table every trigger | Aggregations (`groupBy` without watermark) |
| **`update`** | Writes only rows that **changed** since last trigger | Aggregations when downstream supports upserts |

### 5.6 Kafka Pipeline & Ingestion Patterns
- **Pipeline:** `Source (IoT/Apps/DB) -> Kafka Producer -> Kafka Topic (Partitions) -> Spark Structured Streaming -> Sink (Data Lake / DB / Dashboard)`.
- **Common Ingestion Patterns:**
  1. **Direct App/IoT Event Ingestion:** Microservices/sensors push JSON/Avro directly via Producer API.
  2. **CDC (Change Data Capture):** Tools like Debezium stream DB `INSERT/UPDATE/DELETE` logs into Kafka.
  3. **Log Aggregation:** Filebeat/Fluentd tails logs into Kafka for centralized analytics.
  4. **Kappa vs. Lambda Architecture:**
     - **Lambda:** Separate Batch layer + Speed (streaming) layer merged in Serving layer.
     - **Kappa:** Everything goes through Kafka as a single streaming pipeline (replayable from offsets).

---

## UNIT VI: Spark ML Programming and PySpark (CO4)

### 6.1 Techniques of Machine Learning
1. **Supervised Learning (Labeled Data `(X, y)`):**
   - **Regression (Continuous numeric target):** Predicting house prices, temperature -> *Linear Regression*.
   - **Classification (Discrete category target):** Spam vs Not Spam, Churn (0/1) -> *Logistic Regression, Decision Tree, SVM, Naive Bayes*.
2. **Unsupervised Learning (Unlabeled Data `X` only):**
   - **Clustering:** Grouping similar customers/items -> *K-Means*.
   - **Dimensionality Reduction / Association:** *PCA, FP-Growth*.
3. **Reinforcement Learning:** Agent learns by trial-and-error via rewards/penalties in an environment.

### 6.2 Spark `spark.mllib` vs `spark.ml` & Key Concepts of Spark ML

| Feature | `spark.mllib` (Legacy) | `spark.ml` (Modern — Standard) |
| :--- | :--- | :--- |
| **Underlying Data Structure** | Raw **RDDs** (`LabeledPoint`, `Vector`) | **DataFrames** (Catalyst + Tungsten) |
| **Status** | Maintenance mode since Spark 2.0 | Active primary ML API |
| **Workflow Support** | Manual step-by-step chaining | Unified **`Pipeline`** API |

**4 Core Spark ML Concepts:**
1. **DataFrame:** Holds input features, labels, predictions.
2. **Transformer (`.transform(df)`):** Takes a DataFrame and produces a new DataFrame by adding a column (e.g., `VectorAssembler`, `StandardScaler`, or a trained `Model` adding `prediction`).
3. **Estimator (`.fit(df)`):** Learns parameters from training DataFrame and returns a `Transformer` (Model) (e.g., `LinearRegression`, `LogisticRegression`, `KMeans`).
4. **Pipeline (`Pipeline(stages=[...])`):** Chains multiple Transformers and Estimators into one reproducible workflow (prevents train/test leakage!).
5. **Evaluator (`.evaluate(predictions_df)`):** Computes performance metrics (`RegressionEvaluator`, `MulticlassClassificationEvaluator`, `ClusteringEvaluator`).

### 6.3 All 6 Spark ML Algorithms in PySpark (from `spark_ml_unit6.py`)

> **Golden Rule of Spark ML:** Every algorithm expects a single vector column (typically `"features"`) created by `VectorAssembler`!

#### 1. Linear Regression (Supervised — Regression)
Models a linear relationship $y = w_0 + w_1 x_1 + \dots + w_n x_n$.
```python
from pyspark.ml.feature import VectorAssembler, StandardScaler
from pyspark.ml.regression import LinearRegression
from pyspark.ml import Pipeline

assembler = VectorAssembler(inputCols=["sqft", "bedrooms", "bathrooms", "age_years"], outputCol="raw_features")
scaler = StandardScaler(inputCol="raw_features", outputCol="features", withStd=True, withMean=True)
lr = LinearRegression(featuresCol="features", labelCol="price", maxIter=20, regParam=0.1)

model = Pipeline(stages=[assembler, scaler, lr]).fit(train_df)
preds = model.transform(test_df)
```

#### 2. Logistic Regression (Supervised — Classification)
Uses the **Sigmoid function** $\sigma(z) = \frac{1}{1 + e^{-z}}$ to output class probabilities between 0 and 1.
```python
from pyspark.ml.classification import LogisticRegression
logr = LogisticRegression(featuresCol="features", labelCol="churn", maxIter=20)
```

#### 3. Decision Tree Classifier (Supervised — Classification / Regression)
Builds an interpretable tree of `if-else` splits choosing features that maximize information gain (Gini impurity or Entropy). Handles non-linear boundaries well and needs no feature scaling.
```python
from pyspark.ml.classification import DecisionTreeClassifier
dt = DecisionTreeClassifier(featuresCol="features", labelCol="churn", maxDepth=4)
```

#### 4. Support Vector Machine — `LinearSVC` (Supervised — Binary Classification)
Finds the optimal separating hyperplane that **maximizes the margin** between two classes (`0` and `1`).
```python
from pyspark.ml.classification import LinearSVC
svm = LinearSVC(featuresCol="features", labelCol="churn", maxIter=20)
```

#### 5. Naive Bayes Classifier (Supervised — Classification)
Probabilistic classifier based on **Bayes' Theorem** $P(y|X) \propto P(y)\prod P(x_i|y)$ assuming conditional independence of features. Fast and great for text classification. **Important caveat:** Requires **non-negative** feature values (`>= 0`).
```python
from pyspark.ml.classification import NaiveBayes
nb = NaiveBayes(featuresCol="features", labelCol="churn", modelType="multinomial")
```

#### 6. K-Means Clustering (Unsupervised — Clustering)
Partitions data into **$k$ clusters** by iteratively assigning points to the nearest **centroid** (Euclidean distance) and recomputing centroids until convergence.
```python
from pyspark.ml.clustering import KMeans
from pyspark.ml.evaluation import ClusteringEvaluator

kmeans = KMeans(featuresCol="features", predictionCol="cluster", k=3, seed=42)
model_km = kmeans.fit(assembled_df)
preds_km = model_km.transform(assembled_df)
print(model_km.clusterCenters())
silhouette = ClusteringEvaluator(featuresCol="features", predictionCol="cluster").evaluate(preds_km)
```

### 6.4 Evaluation Metrics & Performance Matrix (Memorize Formulas for Tomorrow!)

#### A. Regression Metrics (`RegressionEvaluator`)
Let $y_i$ = actual value, $\hat{y}_i$ = predicted value, $\bar{y}$ = mean of actual values, $n$ = number of samples:

1. **MAE (Mean Absolute Error):** Average absolute error (same units as $y$, less sensitive to outliers):
   $$\text{MAE} = \frac{1}{n}\sum_{i=1}^{n}|y_i - \hat{y}_i|$$
2. **RMSE (Root Mean Squared Error):** Square root of average squared error (penalizes large errors heavily):
   $$\text{RMSE} = \sqrt{\frac{1}{n}\sum_{i=1}^{n}(y_i - \hat{y}_i)^2}$$
3. **$R^2$ (Coefficient of Determination):** Fraction of variance explained by the model (`1.0` = perfect, `0.0` = no better than predicting mean):
   $$R^2 = 1 - \frac{\sum_{i=1}^{n}(y_i - \hat{y}_i)^2}{\sum_{i=1}^{n}(y_i - \bar{y})^2}$$

#### B. Classification Metrics & Confusion Matrix (`MulticlassClassificationEvaluator`)
```text
                    Predicted: 0      Predicted: 1
Actual: 0              TN                FP   (Type I Error / False Alarm)
Actual: 1              FN                TP   (Type II Error / Missed Case)
```
- **Accuracy:** $\frac{TP + TN}{TP + TN + FP + FN}$ *(Misleading on imbalanced datasets!)*
- **Precision:** $\frac{TP}{TP + FP}$ *(Of all predicted positives, how many are truly positive?)*
- **Recall (Sensitivity):** $\frac{TP}{TP + FN}$ *(Of all actual positives, how many did we catch?)*
- **F1-Score:** $2 \times \frac{\text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}}$ *(Harmonic mean of Precision & Recall)*

#### C. Clustering Metric (`ClusteringEvaluator`)
- **Silhouette Score** ($-1$ to $+1$): Measures how close points are to their own cluster vs. nearest neighboring cluster. Higher (closer to `1`) = well-separated clusters.

#### D. Correlation Matrix & Correlation Heatmap
- **Pearson Correlation ($r \in [-1, +1]$):** Measures linear strength & direction between pairs of numeric features (`+1` = strong positive, `0` = none, `-1` = strong negative). Helps detect **multicollinearity** before Linear/Logistic Regression.
```python
from pyspark.ml.stat import Correlation
pearson_matrix = Correlation.corr(corr_df, "corr_features").head()[0].toArray()
# Visualize heatmap on small matrix using seaborn:
# import seaborn as sns; sns.heatmap(pearson_matrix, annot=True, cmap="coolwarm")
```

---

## Lab Practicals Walkthrough (All 5 Syllabus Practicals — Ready to Run!)

Your `big-data-lab` cluster is running right now. Here is how each of the **5 official syllabus practicals** maps to the repository and how to run & explain them in a viva/exam:

| Syllabus Practical | Lab File(s) | Run Command (`big-data-dev` container) |
| :--- | :--- | :--- |
| **1. Producer & Consumer in Apache Kafka** | `kafka/producers/event_producer.py`<br>`kafka/consumers/event_consumer.py` | `docker exec -it big-data-dev python3 kafka/producers/event_producer.py 10 0.2`<br>`docker exec -it big-data-dev python3 kafka/consumers/event_consumer.py 10` |
| **2. Spark Streaming in Apache Spark** | `pyspark/streaming/kafka_streaming_unit5.py` | `docker exec -it big-data-dev python3 pyspark/streaming/kafka_streaming_unit5.py 30` |
| **3. Spark SQL in Apache Spark** | `pyspark/sql/spark_sql_unit4.py` | `docker exec -it big-data-dev python3 pyspark/sql/spark_sql_unit4.py` |
| **4. GraphX in Apache Spark** | `scala/src/main/scala/Unit3_GraphXAnalytics.scala`<br>(`pyspark/graphx/graph_analytics_unit3.py` for relational comparison) | `docker exec -it big-data-dev sbt "runMain com.bigdata.lab.unit3.Unit3_GraphXAnalytics"` |
| **5. MLlib in Apache Spark** | `pyspark/ml/spark_ml_unit6.py` | `docker exec -it big-data-dev python3 pyspark/ml/spark_ml_unit6.py` |
| *(Bonus Core/Scala/RDD)* | `pyspark/batch/spark_basics_unit1.py`<br>`scala/src/main/scala/Unit2_ScalaBasics.scala`<br>`scala/src/main/scala/Unit3_RDDOperations.scala` | `docker exec -it big-data-dev python3 pyspark/batch/spark_basics_unit1.py spark://spark-master:7077`<br>`docker exec -it big-data-dev sbt "runMain com.bigdata.lab.unit3.Unit3_RDDOperations"` |

---

## Top 20 Rapid-Fire Viva & Exam Questions (Last-Minute Review!)

1. **Why is Spark up to 100x faster than Hadoop MapReduce?**
   In-memory computation (RAM instead of disk between stages), DAG scheduler, lazy evaluation, and Catalyst/Tungsten optimization.
2. **What is an RDD? Why is it called *Resilient*?**
   Resilient Distributed Dataset; it is *resilient* because lost partitions are automatically rebuilt using its **lineage graph** (DAG of transformations).
3. **Difference between Transformation and Action?**
   Transformations (`map`, `filter`, `flatMap`) are **lazy** and return a new RDD. Actions (`collect`, `count`, `reduce`, `take`) are **eager** and trigger execution to return a result/write output.
4. **Difference between `map()` and `flatMap()`?**
   `map()` is 1-to-1 (each input yields 1 output). `flatMap()` is 1-to-many and flattens the resulting sequences into a single RDD.
5. **Difference between `reduceByKey()` and `groupByKey()`?**
   `reduceByKey()` aggregates values locally per partition *before* shuffling (fast, low memory). `groupByKey()` shuffles all raw values across the network (slow, risk of OOM).
6. **How do you convert an RDD into a SQL table?**
   Convert RDD -> DataFrame via `.toDF(cols)` or `spark.createDataFrame(rdd, schema)`, then call `df.createOrReplaceTempView("table_name")`, then query with `spark.sql("SELECT ...")`.
7. **Difference between `val` and `var` in Scala?**
   `val` is immutable (cannot be reassigned); `var` is mutable.
8. **What is a `Stream` (`LazyList`) in Scala?**
   A lazily evaluated sequence whose elements are computed only when accessed, allowing infinite sequences with `#::`.
9. **What are Broadcast Variables and Accumulators?**
   Broadcast = read-only data cached once per worker node (for lookups/joins). Accumulator = distributed write-only counter updated by workers and read by driver.
10. **Why is `VertexId` of type `Long` in GraphX?**
    To support billions of graph vertices (64-bit) while keeping primitive storage fast without boxing overhead.
11. **Can we use GraphX in PySpark?**
    No, GraphX has only Scala/Java APIs; Python users use **GraphFrames** (DataFrame-based).
12. **What are Catalyst and Tungsten in Spark SQL?**
    Catalyst = query optimizer (predicate pushdown, column pruning, physical planning). Tungsten = execution engine (off-heap binary memory, cache efficiency, codegen).
13. **Difference between `WHERE` and `HAVING` in SQL?**
    `WHERE` filters rows *before* `GROUP BY`; `HAVING` filters aggregated groups *after* `GROUP BY`.
14. **What are `%` and `_` in SQL `LIKE`?**
    `%` matches 0 or more characters; `_` matches exactly 1 character.
15. **What is Kafka KRaft mode?**
    Kafka Raft metadata mode introduced in Kafka 3.x that removes the need for Apache ZooKeeper.
16. **How do Consumer Groups enable both Queue and Pub-Sub in Kafka?**
    Consumers in the *same* `group_id` share partitions (Queue / load-balancing). Consumers in *different* `group_id`s each get all messages (Pub-Sub / broadcast).
17. **What are the 3 Output Modes in Spark Structured Streaming?**
    `append` (new rows only), `complete` (full aggregated table), `update` (only changed rows).
18. **Why is `spark.ml` preferred over `spark.mllib`?**
    `spark.ml` uses DataFrames + Catalyst/Tungsten + unified `Pipeline` APIs; `spark.mllib` is RDD-based and in maintenance mode.
19. **What does `VectorAssembler` do?**
    Merges multiple numeric feature columns into a single vector column required by Spark ML algorithms.
20. **Why can't Naive Bayes take negative numbers in `spark.ml`?**
    Multinomial/Bernoulli Naive Bayes models word/event counts or probabilities which must be non-negative (`>= 0`).
