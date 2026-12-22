# Unit 3: RDD and Spark GraphX

> **Course:** INT315 – Cluster Computing | **Course Outcomes:** CO3 (In-memory computation of RDDs) & CO6 (Spark GraphX for graph processing)
>
> **Official Syllabus Topics:**
> Features of RDD • Creating RDDs • RDD functions, operations and methods • Invoking the Spark shell • Shared variables • Introduction to Spark GraphX • Spark GraphX Features • Spark GraphX Operations • Feature extraction and transformation
>
> **Environment Note:** All Scala examples are **Scala 2.12.18** and **Spark 3.5.3** compatible for your `big-data-dev` Docker container. **Note:** Spark **GraphX is Scala/Java only** — Spark has no official Python API for GraphX.
>
> **Source Transparency:** Primary content comes from `unit 3 Introduction to RDD [Autosaved] [Autosaved].pptx`, `What is GraphX.docx`, `23. Graphx -I .pptx`, and `Why Long.docx`. Sections marked **[Additional Clarification]** fill gaps where teacher files are missing or image-only (`24. Mllib_feature transformer.pptx` and most slides of `23. Graphx -I .pptx` are images; Shared Variables are from your `Unit3_RDDOperations.scala` lab code).

---

## Quick Key Terms (Glossary)

| Term | Simple Meaning |
| :--- | :--- |
| **RDD** | Resilient Distributed Dataset — Spark's core fault-tolerant, distributed data collection. |
| **Partition** | A smaller slice/chunk of an RDD processed independently on a cluster node. |
| **Lineage** | The recipe/history of transformations used to create an RDD (enables recovery). |
| **Lazy Evaluation** | Spark delays running transformations until an action asks for a real result. |
| **Shuffle** | Moving data across the network between cluster nodes (slow; caused by wide ops). |
| **SparkContext (`sc`)** | Low-level entry point connecting your program to the Spark cluster (used for RDDs). |
| **Vertex (Node)** | An entity/object in a graph (e.g., a person, city, or webpage), identified by a `Long` ID. |
| **Edge** | A directed relationship connecting a source vertex to a destination vertex. |
| **Triplet** | Combined view of `(Source Vertex, Destination Vertex, Edge Property)`. |

---

## PART A: Resilient Distributed Datasets (RDD)

## 1. What is an RDD? & Features of RDD

1. **Definition:** **RDD (Resilient Distributed Dataset)** is the fundamental data abstraction of Apache Spark — a **fault-tolerant**, **immutable**, **partitioned** collection of records spread across multiple machines so they can be processed in parallel.
2. **Why do we need it?** Without RDDs, programmers would have to manually split data, copy it across computers, handle crashes, and coordinate parallel threads. RDDs hide partitioning and distribution automatically.
3. **Meaning of the name (from teacher PPT):**
   - **Resilient:** Fault-tolerant — if a machine crashes, lost partitions are rebuilt using **lineage**.
   - **Distributed:** Split across multiple nodes in a cluster.
   - **Dataset:** Collection of partitioned data records.
4. **Core Features of RDD:**
   - **In-Memory Computation:** Keeps data in RAM as long as possible for fast access.
   - **Immutable (Read-Only):** Once created, an RDD cannot be changed. A transformation creates a **new** child RDD while keeping the original parent RDD untouched.
   - **Lazy Evaluated:** Transformations are remembered, not executed immediately, until an **action** is called.
   - **Parallel Processing:** Partitions are processed simultaneously across executors.
   - **Partitioned:** Like chapters of a book — RDD = full book; Partition 0 = pages 1–100, Partition 1 = pages 101–200, Partition 2 = pages 201–300.
5. **Real-life company example:** An e-commerce site loads millions of daily clickstream logs into an RDD, filters out bots, and aggregates page views across dozens of servers simultaneously.
6. **Exam answer:** An RDD (Resilient Distributed Dataset) is Spark's immutable, fault-tolerant, in-memory, lazily evaluated, and partitioned collection of records distributed across cluster nodes for parallel processing.

### RDD Lineage Diagram (How Transformations + Action Work)

```mermaid
flowchart LR
    R0["rawRDD (textFile)"] -->|"map / filter (Lazy)"| R1["filteredRDD"]
    R1 -->|"flatMap (Lazy)"| R2["wordsRDD"]
    R2 -->|"reduceByKey (Lazy)"| R3["countsRDD"]
    R3 -->|"collect() (ACTION - Trigger!)"| OUT["Driver Output"]
```

**Explanation:** Spark does **nothing** when `map`, `filter`, `flatMap`, or `reduceByKey` are called — it only records the lineage graph. Only when the action `collect()` is called does Spark execute the entire pipeline across cluster nodes. If a node fails midway, Spark knows how to recompute the lost partition from `rawRDD`.

---

## 2. Invoking the Spark Shell

The **Spark Shell** is an interactive REPL where you can run Spark code line by line without compiling a project.

```bash
# 1. Start Scala Spark Shell inside your Docker container
docker exec -it big-data-dev spark-shell

# 2. Useful commands inside spark-shell:
#    sc        -> pre-created SparkContext (for RDDs)
#    spark     -> pre-created SparkSession (for DataFrames/SQL)
#    :paste    -> enter multi-line paste mode (press Ctrl+D to execute)
#    :help     -> show shell commands
#    :quit     -> exit shell

# 3. Start Python PySpark Shell (optional alternative)
docker exec -it big-data-dev pyspark
```

> **Understanding `(0 + 4) / 4` progress notation (from teacher PPT):**
> When Spark runs an action across 4 tasks, `(0 + 4) / 4` means:
> `0` = tasks completed • `4` = tasks currently running/pending • `4` = total tasks assigned.

---

## 3. Four Ways to Create an RDD (from teacher PPT)

### Method 1: `sc.parallelize()` (from a Scala/Python collection)
Best for **learning and testing** (data starts on one machine — the driver).
```scala
val data = Seq(("A", 1), ("B", 2), ("C", 3))
val r1 = sc.parallelize(data, 3)       // 3 partitions: P0, P1, P2
println("Partitions: " + r1.getNumPartitions) // 3
r1.collect().foreach(println)
```

> **Why use `r1.collect().foreach(println)` instead of `r1.foreach(println)`?**
> `r1.foreach(println)` runs in parallel inside separate executors, so output order is **not guaranteed** and can mix with Spark logs. Calling `collect()` first brings data to the Driver, then prints cleanly in order! (Only use `collect()` for **small** datasets.)

### Method 2: `sc.textFile()` (from an external file)
Reads lines from a file into an RDD of `String`:
```scala
val r2 = sc.textFile("/workspace/datasets/raw/sample_text.txt")
r2.take(2).foreach(println)
```

### Method 3: From an existing RDD (using a transformation like `flatMap`)
```scala
val r3 = r2.flatMap(line => line.split(" "))
r3.take(5).foreach(println)
```

### Method 4: From an existing DataFrame (using `.rdd`)
```scala
val r4 = spark.range(1, 6).toDF("num").rdd
r4.collect().foreach(println)
```

### Inspecting Partitions with `getNumPartitions` and `glom()`
```scala
val rdd = sc.parallelize(1 to 12, 3)     // 3 partitions
println(rdd.getNumPartitions)            // Output: 3
rdd.glom().collect().foreach(arr => println(arr.mkString(",")))
// Output:
// 1,2,3,4
// 5,6,7,8
// 9,10,11,12
```
*(Note: `glom()` returns each partition as an Array. Without `mkString(",")`, Scala prints Java array hashcodes like `[I@4b12`.)*

---

## 4. RDD Operations: Transformations vs. Actions

> **Teacher's Golden Rule:**
> - **Transformation = "Tell Spark WHAT to do"** → Returns a **new RDD** → **Lazy** (does not execute yet).
> - **Action = "Tell Spark DO IT NOW"** → Returns a **non-RDD value** (array, count, number, etc.) → **Eager** (triggers execution!).

| Feature | Transformation | Action |
| :--- | :--- | :--- |
| **Return Type** | A **new RDD** | A **value** (Int, Long, Array, Map, Unit) |
| **Evaluation** | **Lazy** (recorded in lineage) | **Eager** (triggers a Spark Job) |
| **Modifies original RDD?** | No (RDDs are immutable) | No |
| **Examples** | `map`, `filter`, `flatMap`, `union`, `distinct`, `reduceByKey`, `groupByKey`, `join`, `sortByKey`, `coalesce` | `collect`, `count`, `take`, `top`, `first`, `reduce`, `countByValue`, `foreach`, `max`, `min`, `sum` |

### Narrow vs. Wide Transformations **[Additional Clarification]**

```mermaid
flowchart LR
    subgraph Narrow["Narrow Transformation (No Shuffle - Fast)"]
        N1["Partition 0"] --> N1O["Output P0"]
        N2["Partition 1"] --> N2O["Output P1"]
    end
    subgraph Wide["Wide Transformation (Shuffle - Slower)"]
        W1["Partition 0"] --> W1O["Output P0"]
        W1 --> W2O["Output P1"]
        W2["Partition 1"] --> W1O
        W2 --> W2O
    end
```

- **Narrow** (`map`, `filter`, `flatMap`, `union`): Each output partition depends on **one** input partition. No network shuffle — very fast!
- **Wide** (`groupByKey`, `reduceByKey`, `join`, `distinct`, `sortByKey`): Data must move across nodes (**shuffle**). Creates a new **Stage**.

---

## 5. Deep-Dive on Core RDD Operations (Step-by-Step)

### 5.1 Core Transformations

#### 1. `map(func)`
1. **What it does:** Applies a function to **every element** and returns a new RDD with **one output element per input element** (1-to-1).
2. **Basic syntax:** `rdd.map(element => expression)`
3. **Argument:** A function taking one element and returning one transformed element.
4. **Working example:**
   ```scala
   val prices = sc.parallelize(Seq(100, 200, 300))   // 1. Create RDD of prices
   val withTax = prices.map(p => p * 1.18)           // 2. Add 18% GST to each price
   withTax.collect().foreach(println)                // 3. Trigger & print
   ```
5. **Expected output:**
   ```text
   118.0
   236.0
   354.0
   ```
6. **Real-life company use case:** An e-commerce site converts all product prices from USD to INR, or extracts the customer ID from each log line.

---

#### 2. `flatMap(func)`
1. **What it does:** Applies a function to each element that can return **zero, one, or multiple elements**, and **flattens** the results into a single RDD (1-to-many).
2. **Basic syntax:** `rdd.flatMap(element => collection)`
3. **Argument:** A function returning a sequence/array of output elements for each input element.
4. **Working example:**
   ```scala
   val lines = sc.parallelize(Seq("Spark is fast", "Spark is easy")) // 1. Two sentences
   val words = lines.flatMap(line => line.split(" "))                // 2. Split & flatten into words
   words.collect().foreach(println)                                  // 3. Trigger & print
   ```
5. **Expected output:**
   ```text
   Spark
   is
   fast
   Spark
   is
   easy
   ```
6. **Real-life company use case:** A news agency splits thousands of articles into individual words to calculate trending topics or build a search index.

> **`map()` vs. `flatMap()` Comparison:**
> On `Seq("Spark is", "Big data")`:
> - `map(_.split(" "))` → `Array(Array("Spark", "is"), Array("Big", "data"))` (nested — 2 elements)
> - `flatMap(_.split(" "))` → `Array("Spark", "is", "Big", "data")` (flat — 4 elements)

---

#### 3. `filter(condition)`
1. **What it does:** Selects only elements that satisfy a **Boolean condition** (similar to SQL `WHERE`).
2. **Basic syntax:** `rdd.filter(element => booleanCondition)`
3. **Argument:** A predicate function returning `true` (keep element) or `false` (drop element).
4. **Working example:**
   ```scala
   val customers = sc.parallelize(Seq(("Aarav", 450), ("Diya", 1200), ("Rohan", 800))) // 1. (Name, Purchase)
   val vip = customers.filter(c => c._2 >= 800)                                        // 2. Keep amount >= 800
   vip.collect().foreach(println)                                                      // 3. Trigger & print
   ```
5. **Expected output:**
   ```text
   (Diya,1200)
   (Rohan,800)
   ```
6. **Real-life company use case:** A retail company filters customers whose purchase amount exceeds ₹1,000 to send them loyalty-discount coupons.

---

### 5.2 Other Syllabus / Teacher-PPT Transformations (Quick Reference)

```scala
val r1 = sc.parallelize(Array(1, 2, 3, 4))
val r2 = sc.parallelize(Array(4, 6, 7, 8))

r1.union(r2).collect()          // Array(1, 2, 3, 4, 4, 6, 7, 8) - combines both (keeps duplicates)
r1.intersection(r2).collect()   // Array(4) - common elements
sc.parallelize(Array(1,2,2,3)).distinct().collect() // Array(1, 2, 3) - removes duplicates

// Pair-RDD transformations (Key-Value tuples)
val pairs = sc.parallelize(Seq(('a', 1), ('b', 2), ('a', 5), ('b', 3)))
pairs.groupByKey().collect()    // Groups all values per key: ('a', CompactBuffer(1, 5)), ('b', CompactBuffer(2, 3))
pairs.reduceByKey(_ + _).collect() // Combines values per key: ('a', 6), ('b', 5)  <-- faster than groupByKey!

val kv = sc.parallelize(Seq(("C", 3), ("A", 1), ("B", 2)))
kv.sortByKey().collect()        // Array((A,1), (B,2), (C,3)) - sorts by key

val q = sc.parallelize(Seq(('a', 1), ('b', 2)))
val p = sc.parallelize(Seq(('a', 4), ('b', 3)))
q.join(p).collect()             // Array((a,(1,4)), (b,(2,3))) - inner join by key

val big = sc.parallelize(1 to 100, 6)
val smaller = big.coalesce(3)   // Reduces partitions 6 -> 3 without full shuffle
println(smaller.getNumPartitions) // 3

sc.parallelize(Array(5, 1, 3)).sortBy(x => x, ascending = false).collect() // Array(5, 3, 1)
```

> **`groupByKey()` vs. `reduceByKey()`:**
> Always prefer **`reduceByKey()`** for sums/counts! `reduceByKey()` combines values **locally on each node first** before shuffling across the network (much less network traffic), whereas `groupByKey()` shuffles **every raw value** across the network.

---

### 5.3 Core Actions

#### 4. `collect()`
1. **What it does:** Brings **all** elements of the distributed RDD back to the Driver program as a local array.
2. **Basic syntax:** `rdd.collect()`
3. **Argument:** None.
4. **Working example:**
   ```scala
   val scores = sc.parallelize(Seq(85, 92, 78))  // 1. Create RDD
   val allScores = scores.collect()              // 2. Pull all data to driver
   allScores.foreach(println)                    // 3. Print locally
   ```
5. **Expected output:** `85`, `92`, `78` (on separate lines).
6. **Real-life use case:** Retrieving a small final summary report (e.g., top 10 sales regions) to display in a dashboard. *(Warning: never call `collect()` on terabyte RDDs — it can crash the Driver with OutOfMemoryError!)*

#### 5. `count()`
1. **What it does:** Returns the total number of elements in the RDD (like SQL `COUNT(*)`).
2. **Basic syntax:** `rdd.count()`
3. **Argument:** None. Returns a `Long`.
4. **Working example:**
   ```scala
   val students = sc.parallelize(Seq("Aarav", "Diya", "Rohan", "Meera"))
   println("Total students: " + students.count())
   ```
5. **Expected output:** `Total students: 4`
6. **Real-life use case:** Counting total daily website visitors or total error lines in server logs.

#### 6. `reduce(func)`
1. **What it does:** Aggregates all elements of an RDD into a **single value** by repeatedly applying a binary function (e.g., sum, max).
2. **Basic syntax:** `rdd.reduce((a, b) => expression)`
3. **Argument:** An associative/commutative function taking two elements and returning one combined element.
4. **Working example:**
   ```scala
   val sales = sc.parallelize(Seq(1200, 800, 1500, 500))  // 1. Daily sales amounts
   val totalSales = sales.reduce((a, b) => a + b)         // 2. Add pairs until one sum remains
   println("Total Sales: " + totalSales)                  // 3. Print result
   ```
5. **Expected output:** `Total Sales: 4000`
6. **Real-life company use case:** Calculating total daily revenue across millions of retail checkout transactions.

### 5.4 Other Important Actions (from teacher PPT)

```scala
val nums = sc.parallelize(Array(10, 20, 30, 40, 50))

nums.first()               // 10 (first element)
nums.take(3)               // Array(10, 20, 30) (first 3 elements, like SQL LIMIT)
nums.top(2)                // Array(50, 40) (highest 2 elements)
nums.takeSample(false, 2)  // Random array of 2 elements (without replacement)
nums.max()                 // 50
nums.min()                 // 10
nums.sum()                 // 150.0
nums.mean()                // 30.0
nums.stdev()               // 14.142...
nums.isEmpty()             // false

val items = sc.parallelize(Seq("A", "B", "A", "C", "A", "B"))
items.countByValue()       // Map(A -> 3, B -> 2, C -> 1)
```

---

## 6. Shared Variables: Broadcast Variables & Accumulators

> **[Additional Clarification]:** Not covered in the teacher's PPT slides, but explicitly listed in the official syllabus and implemented in your lab file `scala/src/main/scala/Unit3_RDDOperations.scala`.

Normally, when Spark sends a task to executors, it copies any variable used inside the function **with every single task**. Shared variables solve two common problems:

| Feature | Broadcast Variable | Accumulator |
| :--- | :--- | :--- |
| **Access Mode** | **Read-only** on executors | **Write-only** (add-only) on executors; read on Driver |
| **Purpose** | Send a **lookup table / small data** once per node (not per task) | Maintain **global counters / sums** (e.g., blank lines, error count) |
| **How to Create** | `sc.broadcast(myMap)` | `sc.longAccumulator("Name")` |
| **How to Use** | `bVar.value` (read inside `map`/`filter`) | `acc.add(1)` (update inside tasks); `acc.value` (read on Driver) |

```scala
// 1. Broadcast Variable: send state codes ONCE to each worker node
val stateCodes = Map("CA" -> "California", "NY" -> "New York", "WA" -> "Washington")
val broadcastStates = sc.broadcast(stateCodes)

val users = sc.parallelize(Seq(("Alice", "CA"), ("Bob", "NY")))
val enriched = users.map { case (name, code) =>
  (name, broadcastStates.value.getOrElse(code, "Other"))
}
enriched.collect().foreach(println)
// Output: (Alice,California)  and  (Bob,New York)

// 2. Accumulator: count blank lines while filtering
val blankLines = sc.longAccumulator("BlankLines")
val lines = sc.parallelize(Seq("Hello Spark", "", "   ", "RDD"))
val valid = lines.filter { line =>
  if (line.trim.isEmpty) { blankLines.add(1); false } else true
}
println("Valid lines: " + valid.count())      // 2
println("Blank lines: " + blankLines.value)   // 2
```

> **Exam Tip:** Update accumulators safely inside **actions** or remember that if a transformation is re-run on failure/twice, an accumulator inside a transformation can be double-counted.

---

## PART B: Apache Spark GraphX

## 7. Introduction to Spark GraphX

1. **Definition:** **GraphX** is Apache Spark's built-in **Scala/Java API** for distributed **graph processing and graph analytics**. It represents data as a **property graph** built on top of RDDs.
2. **Why do we need it?** Normal tables struggle with heavily connected data (social networks, airline routes, citation webs, fraud rings). Graphs model **entities** and **relationships** directly.
3. **Graph Structure — `Graph[VD, ED]`:**
   - **Vertices (Nodes):** Entities, represented as `(VertexId, VertexProperty)` where `VertexId` is a **`Long`**.
   - **Edges:** Directed connections, represented as `Edge(srcId, dstId, EdgeProperty)`.
   - **Triplets (`EdgeTriplet`):** Combine source vertex + edge + destination vertex into `((srcId, srcAttr), (dstId, dstAttr), edgeAttr)`.
   - **Default Vertex Property:** A fallback property (e.g., `"nowhere"` or `("Unknown", "Missing")`) assigned if an edge refers to a vertex ID missing from the vertex RDD.

### Why `Long` (64-bit) for Vertex IDs? (from `Why Long.docx` & `23. Graphx -I .pptx`)
- An `Int` is only 32-bit (max ~2.1 billion).
- A **`Long`** is **64-bit** (`-9,223,372,036,854,775,808` to `9,223,372,036,854,775,807`).
- GraphX defines `type VertexId = Long` so distributed graphs with billions of users/nodes never run out of unique IDs. That is why we write **`1L`, `2L`, `3L`**.

### GraphX Property Graph & Triplet Diagram

```mermaid
flowchart LR
    V1["Vertex 1L: SFO (String)"] -->|"Edge(1L, 2L, 1800)"| V2["Vertex 2L: ORD (String)"]
    V2 -->|"Edge(2L, 3L, 800)"| V3["Vertex 3L: DFW (String)"]
    V3 -->|"Edge(3L, 1L, 1400)"| V1
```

**Very Important Difference: Vertex vs. Edge vs. Triplet (from `What is GraphX.docx`):**

| Element | Example | Meaning |
| :--- | :--- | :--- |
| **Vertex** | `(1L, "SFO")` | `(ID, Property)` |
| **Edge** | `Edge(1L, 2L, 1800)` | `(Source ID, Destination ID, Property)` |
| **Triplet** | `((1L, "SFO"), (2L, "ORD"), 1800)` | `(Source Vertex, Destination Vertex, Edge Property)` |

### GraphX Features **[Additional Clarification — `23. Graphx -I .pptx` is mostly images]**
- **Unified Graph + Data-Parallel Model:** Seamlessly treats graphs as RDDs (`graph.vertices`, `graph.edges`).
- **Immutability & Fault Tolerance:** Built on RDDs, inheriting lineage-based fault recovery.
- **In-Memory Speed:** Caches vertex/edge structures in RAM for iterative graph algorithms like **PageRank**.
- **Built-in Graph Algorithms:** PageRank, Connected Components, Triangle Counting, Shortest Paths (via Pregel API).
- **Real-life company examples:** Social media friend/follower suggestions (LinkedIn/Facebook), flight route optimization, web-page ranking (Google PageRank concept), and bank fraud-ring detection.

---

## 8. GraphX Operations (with Complete Scala Example)

### Essential GraphX Operations Table

| Operation | What It Returns / Does |
| :--- | :--- |
| `Graph(vRDD, eRDD, defaultProp)` | Builds a Property Graph from vertex & edge RDDs |
| `graph.vertices` | `VertexRDD[VD]` — all `(id, prop)` vertices |
| `graph.edges` | `EdgeRDD[ED]` — all `Edge(srcId, dstId, prop)` edges |
| `graph.triplets` | `RDD[EdgeTriplet[VD, ED]]` — combined src + edge + dst |
| `graph.numVertices` / `graph.numEdges` | Count of vertices / edges (`Long`) |
| `graph.vertices.filter { ... }` | Filter vertices matching a condition |
| `graph.edges.filter { ... }` | Filter edges matching a condition |
| `graph.inDegrees` | Number of **incoming** edges per vertex |
| `graph.outDegrees` | Number of **outgoing** edges per vertex |
| `graph.degrees` | Total degree = `in-degree + out-degree` |
| `graph.subgraph(epred = ...)` | Extract a smaller subgraph matching edge/vertex rules |
| `graph.connectedComponents()` | Finds groups (components) of connected vertices |
| `graph.pageRank(tol)` | Measures structural importance/influence of each vertex |

### Understanding PageRank (from `What is GraphX.docx`)
- **What is it?** Originally created to rank web pages. A vertex receives a **higher PageRank** when important vertices link **into** it.
- **Tolerance parameter (`0.0001`):** `graph.pageRank(0.0001)` tells GraphX to keep iterating until rank changes drop below `0.0001` (convergence). Smaller tolerance = tighter accuracy, more iterations.
- **Damping factor:** Commonly `0.85` (handled automatically by GraphX).

### Sorting Triplets by Longest Route (from `23. Graphx -I .pptx`, Slide 14)
```scala
graph.triplets
  .sortBy(_.attr, ascending = false)
  .map(t => s"Distance ${t.attr} from ${t.srcAttr} to ${t.dstAttr}.")
  .collect()
  .foreach(println)
// Output:
// Distance 1800 from SFO to ORD.
// Distance 1400 from DFW to SFO.
// Distance 800 from ORD to DFW.
```

---

## 9. Feature Extraction and Transformation

> **[Additional Clarification]:** Your teacher's `24. Mllib_feature transformer.pptx` is image-only (no extractable text), so this section summarizes the standard syllabus concepts using beginner-friendly examples aligned with `unit 6 Pyspark_MLlib.txt`.

Machine Learning algorithms **cannot understand raw text or string categories directly**—they require **numeric feature vectors**. Spark ML (`pyspark.ml.feature`) provides two kinds of steps:
- **Feature Extraction:** Deriving numeric numbers from raw data (especially text).
- **Feature Transformation:** Modifying/combining/scaling existing columns so models train better.

| Tool (`pyspark.ml.feature`) | Category | What It Does | Example |
| :--- | :--- | :--- | :--- |
| **`Tokenizer`** | Extraction | Splits a sentence into a list of lowercase words | `"Spark is fast"` → `["spark", "is", "fast"]` |
| **`HashingTF` + `IDF`** | Extraction | Converts word lists into **TF-IDF** numeric vectors | Important words get higher scores |
| **`StringIndexer`** | Transformation | Maps text categories to numbers (most frequent = `0.0`) | `"red"→0.0, "orange"→1.0, "blue"→2.0` |
| **`VectorAssembler`** | Transformation | Combines multiple numeric columns into **one vector column** | `[age, salary]` → `[25.0, 50000.0]` |
| **`StandardScaler`** | Transformation | Scales features so no large column dominates smaller ones | Mean = 0, Std Dev = 1 (when enabled) |

```python
# Quick PySpark example (from teacher's unit 6 Pyspark_MLlib.txt)
from pyspark.ml.feature import StringIndexer, VectorAssembler, StandardScaler

df = spark.createDataFrame([(1, "red", 10, 50000), (2, "blue", 2, 20000), (3, "red", 5, 35000)],
                           ["id", "color", "exp", "salary"])

# 1. Encode text column -> numeric index
df = StringIndexer(inputCol="color", outputCol="color_idx").fit(df).transform(df)

# 2. Combine columns into a single 'features' vector
df = VectorAssembler(inputCols=["color_idx", "exp", "salary"], outputCol="features").transform(df)

# 3. Scale features so salary (50000) does not dominate exp (10)
scaled = StandardScaler(inputCol="features", outputCol="scaled_features").fit(df).transform(df)
scaled.select("id", "color_idx", "features", "scaled_features").show(truncate=False)
```

---

## 10. Important Practical Programs

### Program 1: Word Count & RDD Practice Exercises (from teacher PPT)
**Problem Statement:** Given sentences in an RDD, count how often each word appears using `flatMap`, `map`, and `reduceByKey`.

```scala
val textRDD = sc.parallelize(Seq(
  "Big data is powerful",
  "Spark is great for big data",
  "Machine learning with Spark"
))

val wordCounts = textRDD
  .flatMap(line => line.toLowerCase.split(" "))
  .map(word => (word, 1))
  .reduceByKey(_ + _)

wordCounts.collect().foreach(println)
```
**Run Command:** `docker exec -it big-data-dev spark-shell` → `:paste` → paste code → `Ctrl+D`.
**Expected Output (order may vary):**
```text
(spark,2)
(data,2)
(big,2)
(is,2)
(powerful,1)
(great,1)
(for,1)
(machine,1)
(learning,1)
(with,1)
```
**Also run your existing lab program:**
```bash
docker exec -it big-data-dev sbt "runMain com.bigdata.lab.unit3.Unit3_RDDOperations"
```

---

### Program 2: GraphX Network Analysis — Degrees, Filter & PageRank (from `What is GraphX.docx`)
**Problem Statement:** Build a collaboration graph of 4 people (`rxin`, `jgonzal`, `franklin`, `istoica`), count postdocs, count edges where `srcId > dstId`, compute degrees, and run PageRank.

```scala
import org.apache.spark.graphx._

val vertices = sc.parallelize(Array(
  (3L, ("rxin", "student")),
  (7L, ("jgonzal", "postdoc")),
  (5L, ("franklin", "prof")),
  (2L, ("istoica", "prof"))
))

val edges = sc.parallelize(Array(
  Edge(3L, 7L, "collab"),
  Edge(5L, 3L, "advisor"),
  Edge(2L, 5L, "colleague"),
  Edge(5L, 7L, "pi")
))

val defaultUser = ("john doe", "missing")
val graph = Graph(vertices, edges, defaultUser)

// Count vertices and edges
println("Vertices: " + graph.numVertices)   // 4
println("Edges: " + graph.numEdges)         // 4

// Filter vertices: count postdocs
val postdocs = graph.vertices.filter { case (id, (name, pos)) => pos == "postdoc" }.count()
println("Postdocs: " + postdocs)            // 1

// Filter edges: srcId > dstId
val reverseEdges = graph.edges.filter { case Edge(src, dst, prop) => src > dst }.count()
println("Edges with src > dst: " + reverseEdges) // 1 (Edge 5 -> 3)

// Triplets & Degrees
graph.triplets.collect().foreach(println)
println("In-Degrees:");  graph.inDegrees.collect().foreach(println)
println("Out-Degrees:"); graph.outDegrees.collect().foreach(println)
println("Total Degrees:"); graph.degrees.collect().foreach(println)

// PageRank
val ranks = graph.pageRank(0.0001).vertices
println("PageRank:")
println(ranks.collect().mkString("\n"))
```
**Run Command:** `docker exec -it big-data-dev spark-shell` → `:paste` → paste code → `Ctrl+D`.
**Expected Output (key lines):**
```text
Vertices: 4
Edges: 4
Postdocs: 1
Edges with src > dst: 1
PageRank:
(2,0.5037...)
(3,0.8997...)
(5,0.9318...)
(7,1.6645...)
```
*(jgonzal, vertex `7L`, has the highest PageRank because both `3L` and `5L` point into it.)*

**Also run your existing GraphX lab program:**
```bash
docker exec -it big-data-dev sbt "runMain com.bigdata.lab.unit3.Unit3_GraphXAnalytics"
```

---

## 11. Important Viva Questions (Short Q&A)

1. **Q: What does RDD stand for?**
   **A:** Resilient Distributed Dataset.
2. **Q: What are the two types of RDD operations?**
   **A:** Transformations (lazy, return new RDD) and Actions (eager, return non-RDD value).
3. **Q: What is lazy evaluation in Spark?**
   **A:** Spark delays computing transformations until an action is called, allowing it to optimize the execution plan.
4. **Q: Why is `map()` different from `flatMap()`?**
   **A:** `map()` returns exactly one output element per input element; `flatMap()` can return multiple elements and flattens them into one RDD.
5. **Q: Why is `reduceByKey()` better than `groupByKey()`?**
   **A:** `reduceByKey()` combines values locally on each partition before shuffling across the network, reducing network traffic.
6. **Q: What is the difference between `collect()` and `foreach(println)`?**
   **A:** `collect()` pulls all data to the Driver (ordered output, risky for huge data); `foreach()` runs on executors (unordered output).
7. **Q: What is the difference between a Broadcast Variable and an Accumulator?**
   **A:** Broadcast Variables are read-only lookup data cached once per worker; Accumulators are write-only counters aggregated back on the Driver.
8. **Q: What does `sc` stand for in `spark-shell`?**
   **A:** `SparkContext`, the connection object between your program and the Spark cluster.
9. **Q: What is Spark GraphX and which language supports it?**
   **A:** Spark's distributed graph processing library built on RDDs. It supports Scala and Java (no official PySpark API).
10. **Q: Why are vertex IDs of type `Long` in GraphX?**
    **A:** `Long` is a 64-bit integer providing a massive ID space for distributed graphs with billions of vertices.
11. **Q: What is the purpose of the third argument in `Graph(vRDD, eRDD, defaultProp)`?**
    **A:** It provides a default vertex property if an edge references a vertex ID missing from the vertex RDD.
12. **Q: Explain Vertex vs. Edge vs. Triplet.**
    **A:** Vertex = `(ID, Property)`; Edge = `Edge(srcId, dstId, Property)`; Triplet = `(srcVertex, dstVertex, edgeProperty)`.
13. **Q: What are `inDegrees`, `outDegrees`, and `degrees`?**
    **A:** Incoming edge count, outgoing edge count, and their sum (total connections) for each vertex.
14. **Q: What does `graph.pageRank(0.0001)` mean?**
    **A:** Computes the importance score of each vertex, iterating until rank changes fall below tolerance `0.0001`.
15. **Q: Why do we use `VectorAssembler` before Spark ML algorithms?**
    **A:** Spark ML algorithms require all input features combined inside a single numeric vector column.

---

## 12. Likely Theory Questions (with Exam-Ready Answers)

### 2-Mark Questions
1. **List four features of an RDD.**
   In-memory, Immutable, Lazily evaluated, Fault-tolerant (resilient), Distributed, Parallel.
2. **What is RDD lineage?**
   The recorded chain of transformations used to build an RDD from its source. If a partition is lost, Spark uses lineage to recompute it.
3. **Explain the notation `(0 + 4) / 4` in Spark shell output.**
   `0` tasks completed, `4` tasks running/pending, out of `4` total tasks.
4. **What is `coalesce()`?**
   A transformation that reduces the number of partitions in an RDD without performing a full shuffle.

### 5-Mark Questions
1. **Explain the four ways to create an RDD in Spark with Scala examples.**
   Cover `sc.parallelize()`, `sc.textFile()`, from existing RDD via `flatMap()`, and from a DataFrame via `.rdd` (Section 3).
2. **Differentiate between Transformations and Actions, and between `map()` and `flatMap()`.**
   Include the Section 4 comparison table + `map` vs `flatMap` example.
3. **Explain Broadcast Variables and Accumulators with code examples.**
   Use Section 6 comparison table and state-code/blank-line examples.
4. **Explain Vertex, Edge, Triplet, and Degrees in Spark GraphX with a small diagram.**
   Draw the 3-node flight diagram (SFO → ORD → DFW), show the Vertex/Edge/Triplet table, and define `inDegrees`, `outDegrees`, `degrees`.

### 10-Mark Questions
1. **Explain RDD architecture, features, transformations, and actions with examples.**
   Include RDD meaning (Resilient, Distributed, Dataset), lineage Mermaid diagram, narrow vs wide transformations, and at least 5 transformations (`map`, `flatMap`, `filter`, `reduceByKey`, `join`) + 5 actions (`collect`, `count`, `take`, `top`, `reduce`) with small Scala examples.
2. **Explain Apache Spark GraphX in detail: data model, why `Long` IDs, key operations, and PageRank with a complete Scala example.**
   Include `Graph[VD, ED]`, why 64-bit `Long`, default vertex property, Vertex/Edge/Triplet distinction, filtering, degrees, subgraph, connected components, PageRank tolerance, and the complete 4-person collaboration graph program from Section 10.
