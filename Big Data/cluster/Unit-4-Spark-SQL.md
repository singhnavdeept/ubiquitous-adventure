# Unit 4: Running SQL Queries using Spark SQL

> **Course:** INT315 – Cluster Computing | **Course Outcome:** CO5 (Analyze workflows, processing and analysis of big data using Apache Spark)
>
> **Official Syllabus Topics:**
> Importance and features of Spark SQL • Methods to convert RDDs to DataFrames • Concepts of Spark SQL • Joins • `groupBy` • `orderBy` • Aggregate functions • SQL wildcards
>
> **Environment Note:** Examples are provided in **both Scala 2.12 (`spark-shell`) and PySpark 3.5.3 (`pyspark`)** and use your real Docker lab datasets in `/workspace/datasets/raw/`: `students.csv`, `employees.json`, and `departments.csv`.
>
> **Source Transparency:** Primary content comes from `unit 4 Spark SQL.ppt` (74 slides) and your `pyspark/sql/spark_sql_unit4.py` lab code. Sections marked **[Additional Clarification]** expand topics briefly missing from the PPT (such as RDD vs DataFrame table and SQL wildcard `%` / `_` details).

---

## Quick Key Terms (Glossary)

| Term | Simple Meaning |
| :--- | :--- |
| **Structured Data** | Data organized into rows and named columns with types (like CSV, JSON, SQL tables). |
| **DataFrame** | A distributed table of rows and named columns in Spark (built on top of RDDs). |
| **Schema** | Structure of a table — column names and their data types (`Int`, `String`, `Double`). |
| **Temporary View** | A virtual table name registered in memory so you can run SQL queries on a DataFrame. |
| **Catalyst Optimizer** | Spark SQL's brain that rewrites your query into the fastest execution plan. |
| **Tungsten Engine** | Spark's physical execution engine that manages memory and CPU very efficiently. |
| **Wildcard** | Special symbols (`%`, `_`) used with SQL `LIKE` for partial text matching. |

---

## 1. Importance and Features of Spark SQL

### 1.1 What is Spark SQL?
1. **Definition:** **Spark SQL** is an Apache Spark module for **structured data processing**. It introduces the **DataFrame** abstraction and works as a **distributed SQL query engine** — **it is NOT a database** (it does not store data permanently like MySQL).
2. **Why do we need it? (Apache Hive Limitations — from teacher PPT):**
   Spark SQL originally grew out of running Hive on Spark to overcome **Apache Hive's** limitations:
   - Hive runs **MapReduce** jobs underneath, which are slow on medium-sized datasets (**10–200 GB**).
   - Hive has **no resume capability** — if a workflow crashes midway, it cannot resume from where it stopped.
   - Hive hits errors dropping encrypted databases in cascade when trash is enabled (requires `PURGE`).
3. **How does it work? (5 steps from teacher PPT):**
   1. **Data Ingestion:** Read structured data from CSV, JSON, Parquet, Hive, JDBC, or Cassandra.
   2. **Schema Detection & Registration:** Infer (or enforce) column types and register as a temporary view/table.
   3. **Query Execution:** Run ANSI SQL queries (`spark.sql(...)`) or DataFrame API methods.
   4. **Optimization:** **Catalyst Optimizer** restructures the query; **Tungsten Engine** optimizes execution.
   5. **Distributed Processing & Results:** Executes across the Spark cluster and returns results.
4. **Real-life company example:** Analysts at a retail or fintech company run SQL queries over billions of sales records stored in Parquet/JSON files without learning low-level RDD programming.
5. **Key Features of Spark SQL (from teacher PPT):**
   - **Integrated:** Mix SQL queries seamlessly with Scala/Python/Java Spark code.
   - **Unified Data Access:** Single interface for Hive, Parquet, JSON, CSV, Avro, JDBC, Cassandra.
   - **Hive Compatibility:** Reuses Hive MetaStore, frontend, UDFs, and runs unmodified Hive queries.
   - **Standard Connectivity:** Industry-standard **JDBC** and **ODBC** connectivity for BI tools (Tableau, Power BI).
   - **Scalability:** Uses Spark's RDD model underneath for fault tolerance on both quick and long queries.
6. **Exam answer:** Spark SQL is Spark's module for structured data processing (not a database). Built to overcome Hive's MapReduce latency, it provides DataFrames, SQL querying, unified data access, Hive compatibility, JDBC/ODBC connectivity, scalability, and automatic optimization via Catalyst and Tungsten.

---

### 1.2 Spark SQL Architecture Diagram (3-Layer Architecture from Teacher PPT)

```mermaid
flowchart TB
    L1["Layer 1: Language API (Scala, Python, Java, R, HiveQL)"]
    L2["Layer 2: Schema RDD / DataFrame & Catalyst Optimizer"]
    L3["Layer 3: Data Sources (Parquet, JSON, CSV, Hive, JDBC, Cassandra)"]
    CORE["Spark Core Execution Engine (Tungsten + RDDs across Cluster)"]

    L1 --> L2
    L2 --> CORE
    L3 --> L2
```

**Component Explanation:**
- **Layer 1 — Language API:** Developers write queries/code in Python, Scala, Java, R, or HiveQL.
- **Layer 2 — Schema RDD / DataFrame:** Organizes data into schemas, tables, and records (originally called *SchemaRDD*, now called **DataFrame**). The **Catalyst Optimizer** turns SQL/DataFrame operations into the fastest logical & physical plan.
- **Layer 3 — Data Sources:** Reads structured formats (Parquet, JSON, CSV, Hive tables, JDBC databases, Cassandra).
- **Spark Core Engine:** Executes the optimized physical plan in parallel across cluster executors using **Tungsten** memory/CPU optimizations.

---

### 1.3 Catalyst Optimizer & Query Execution Flow **[Additional Clarification]**

```mermaid
flowchart LR
    Q["SQL Query or DataFrame Code"] --> UP["Unresolved Logical Plan"]
    UP -->|"Analyze Schema / Catalog"| LP["Logical Plan"]
    LP -->|"Catalyst Optimizer (Rules)"| OLP["Optimized Logical Plan"]
    OLP -->|"Choose Best Strategy"| PP["Physical Plan (Tungsten)"]
    PP --> RDD["Executed as RDDs on Cluster"]
```

**Explanation:** Whether you write SQL (`SELECT name FROM students WHERE cgpa > 8.5`) or DataFrame code (`df.filter("cgpa > 8.5").select("name")`), **both go through Catalyst** and generate the **exact same fast execution plan**!

---

### 1.4 Comparison Table: Spark SQL vs. Apache Hive **[Additional Clarification]**

| Feature | Apache Hive | Spark SQL |
| :--- | :--- | :--- |
| **Execution Engine** | Hadoop MapReduce (disk-based) | Spark Core / Tungsten (in-memory) |
| **Processing Speed** | Slower (high latency) | Much faster (in-memory + Catalyst) |
| **Medium Data (10–200 GB)** | Lags due to MapReduce overhead | Fast and interactive |
| **Optimization** | Basic optimizer | **Catalyst Optimizer** + **Tungsten** |
| **Resume on Failure** | No resume capability | Fault-tolerant via RDD lineage |
| **Data Formats** | Mainly HDFS / Hive tables | Parquet, JSON, CSV, Avro, Hive, JDBC, Cassandra |

---

## 2. Introduction to DataFrames & RDD vs. DataFrame

1. **Definition:** A **DataFrame** is a distributed collection of structured data organized into **rows and named columns**, just like a table in a relational database (or a Pandas DataFrame, but distributed across a cluster).
2. **Features of DataFrames (from teacher PPT):**
   - **Schema Enforcement:** Every column has a name and a defined data type.
   - **Optimized Performance:** Automatically tuned by **Catalyst Optimizer** and **Tungsten**.
   - **Multi-Language Support:** Scala, Python, Java, R.
   - **SQL Compatibility:** Queryable using standard SQL after creating a temp view.
   - **Multiple Data Sources:** Reads CSV, JSON, Parquet, Avro, Hive, JDBC.

### Comparison Table: RDD vs. DataFrame **[Additional Clarification — Syllabus Essential]**

| Feature | RDD | DataFrame |
| :--- | :--- | :--- |
| **Data Organization** | Unstructured/semi-structured objects | Structured **rows and named columns** |
| **Schema** | No built-in schema | **Has a schema** (column names & types) |
| **Optimization** | Manual optimization by programmer | Automatic via **Catalyst Optimizer & Tungsten** |
| **Performance** | Slower (Java/Python serialization overhead) | **Faster** (especially in PySpark!) |
| **Ease of Use** | Lower-level functional code (`map`/`reduce`) | High-level SQL & table-like API (`select`/`groupBy`) |
| **Best Use Case** | Fine-grained control, unstructured text/logs | Tabular analytics, ETL, SQL queries, Spark ML |

---

## 3. Methods to Convert RDDs to DataFrames (and Reading Files)

### In Scala (`spark-shell`) — from teacher PPT
```scala
import spark.implicits._    // Required for .toDF()

val data = Seq(("India", 300), ("Australia", 280), ("England", 275))
val rdd = spark.sparkContext.parallelize(data)

// Method 1: toDF() (without and with column names)
val df1 = rdd.toDF()                      // Default column names: _1, _2
val df2 = rdd.toDF("team", "matches")     // Custom column names
df2.show()

// Method 2: spark.createDataFrame(rdd).toDF(cols:_*)
val cols = Seq("team", "matches")
val df3 = spark.createDataFrame(rdd).toDF(cols: _*)
df3.show()

// Method 3: Reading external files directly into DataFrame
val studentsDF = spark.read.option("header", "true").option("inferSchema", "true")
  .csv("/workspace/datasets/raw/students.csv")
val empDF = spark.read.json("/workspace/datasets/raw/employees.json")
// Also supported: spark.read.parquet("path"), spark.read.text("path")
```

### In PySpark (`pyspark`) — from `spark_sql_unit4.py`
```python
from pyspark.sql import SparkSession
from pyspark.sql.types import StructType, StructField, IntegerType, StringType

spark = SparkSession.builder.appName("Unit4-RDDtoDF").getOrCreate()
sc = spark.sparkContext

raw_rdd = sc.parallelize([
    (101, "Algorithms", 4),
    (102, "Distributed Systems", 4),
    (103, "Big Data", 3)
])

# Method A: toDF() or createDataFrame() with column names (inferred types)
df_inferred = raw_rdd.toDF(["course_id", "course_name", "credits"])
# Same as: spark.createDataFrame(raw_rdd, ["course_id", "course_name", "credits"])

# Method B: Explicit StructType schema (production-safe, exact types)
schema = StructType([
    StructField("course_id", IntegerType(), False),
    StructField("course_name", StringType(), False),
    StructField("credits", IntegerType(), True)
])
df_explicit = spark.createDataFrame(raw_rdd, schema=schema)
df_explicit.printSchema()
df_explicit.show()

# Method C: Reading CSV and JSON files directly
students_df = spark.read.csv("/workspace/datasets/raw/students.csv", header=True, inferSchema=True)
employees_df = spark.read.json("/workspace/datasets/raw/employees.json")
```

---

## 4. Core Spark SQL Concepts: `SparkSession`, Temp Views & DataFrame API

### Steps to Run SQL Queries in Spark (from teacher PPT)
1. **Create a `SparkSession`:** Entry point for Spark SQL.
2. **Load or create a DataFrame:** From CSV/JSON/RDD.
3. **Register a Temporary View:** `df.createOrReplaceTempView("table_name")`.
4. **Execute SQL queries:** `spark.sql("SELECT ...").show()`.

> **Temp View Note:** `createOrReplaceTempView("students")` lives only for the current `SparkSession` and disappears when Spark stops. Use `createGlobalTempView()` if you need to share it across sessions in the same application **[Additional Clarification]**.

### Core DataFrame Operations (with Syntax, Example & Use Case)

| Operation | What It Does | Basic Syntax (PySpark / Scala) |
| :--- | :--- | :--- |
| **`select()`** | Picks specific columns | `df.select("name", "cgpa")` |
| **`filter()` / `where()`** | Keeps rows matching a condition | `df.filter(df.cgpa >= 8.5)` |
| **`groupBy()`** | Groups rows sharing a column value | `df.groupBy("department").avg("cgpa")` |
| **`orderBy()` / `sort()`** | Sorts rows ascending or descending | `df.orderBy(col("cgpa").desc())` |
| **`agg()`** | Runs one or more aggregate functions | `df.agg(avg("cgpa"), max("cgpa"))` |
| **`join()`** | Combines two DataFrames on a key | `emp.join(dept, "dept_id", "inner")` |
| **`show(n)`** | Displays top `n` rows (default 20) | `df.show(5)` |
| **`printSchema()`** | Prints column names and data types | `df.printSchema()` |

#### Comparison: DataFrame API vs. SQL Queries
```python
# Task: Find Computer Science students with CGPA >= 8.5, sorted highest first

# Way 1: DataFrame API
from pyspark.sql.functions import col
students_df.select("name", "department", "cgpa") \
    .filter((col("department") == "Computer Science") & (col("cgpa") >= 8.5)) \
    .orderBy(col("cgpa").desc()) \
    .show()

# Way 2: Spark SQL
students_df.createOrReplaceTempView("students")
spark.sql("""
    SELECT name, department, cgpa
    FROM students
    WHERE department = 'Computer Science' AND cgpa >= 8.5
    ORDER BY cgpa DESC
""").show()
```
**Expected Output (both produce identical result):**
```text
+--------------+----------------+----+
|          name|      department|cgpa|
+--------------+----------------+----+
|   Meera Joshi|Computer Science| 9.5|
|  Aarav Sharma|Computer Science| 8.9|
|Tanvi Deshmukh|Computer Science| 8.7|
+--------------+----------------+----+
```
**Real-life company use case:** A university portal finds top-scoring CS students for scholarship eligibility.

---

## 5. `groupBy`, `orderBy`, Aggregate Functions & SQL Wildcards

### 5.1 Aggregate Functions Table

| Function | Purpose | SQL Example |
| :--- | :--- | :--- |
| **`COUNT(*)`** | Counts number of rows | `SELECT COUNT(*) FROM students` |
| **`SUM(col)`** | Adds up numeric values | `SELECT SUM(salary) FROM employees` |
| **`AVG(col)`** | Computes average value | `SELECT AVG(cgpa) FROM students` |
| **`MIN(col)`** | Finds smallest value | `SELECT MIN(salary) FROM employees` |
| **`MAX(col)`** | Finds largest value | `SELECT MAX(salary) FROM employees` |
| **`ROUND(x, d)`** | Rounds decimal to `d` places | `SELECT ROUND(AVG(cgpa), 2) FROM students` |

### 5.2 `GROUP BY`, `HAVING` & `ORDER BY` Example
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
    HAVING AVG(cgpa) >= 7.5
    ORDER BY avg_cgpa DESC
""").show()
```
**Expected Output:**
```text
+--------------------+-------------+--------+--------+--------+
|          department|student_count|avg_cgpa|max_cgpa|min_cgpa|
+--------------------+-------------+--------+--------+--------+
|Information Techn...|            3|    8.83|     9.2|     8.3|
|    Computer Science|            5|     8.6|     9.5|     7.8|
|         Electronics|            2|    7.95|     8.5|     7.4|
+--------------------+-------------+--------+--------+--------+
```
*(Notice **Mechanical** has avg `(6.9+6.5)/2 = 6.7`, so `HAVING AVG(cgpa) >= 7.5` filters it out!)*

### 5.3 SQL Wildcards (`LIKE`) **[Additional Clarification — syllabus topic used in `spark_sql_unit4.py`]**

Wildcards let you search text columns for **partial patterns** using the `LIKE` operator:

| Wildcard | Meaning | Example Pattern | Matches | Does NOT Match |
| :--- | :--- | :--- | :--- | :--- |
| **`%`** | **Zero, one, or many** characters | `'Beng%'` | `'Bengaluru'` | `'Mumbai'` |
| **`%`** | Contains substring anywhere | `'%Science%'` | `'Computer Science'` | `'Mechanical'` |
| **`_`** | **Exactly one** single character | `'D_ya'` | `'Diya'`, `'Daya'` | `'Divya'` |

```python
spark.sql("""
    SELECT name, department, city
    FROM students
    WHERE city LIKE 'Beng%' OR department LIKE '%Science'
""").show()
```
**Real-life company use case:** Customer support searches all customers whose city starts with `"Mum%"` or whose email ends with `"%@gmail.com"`.

*(Bonus SQL filters: `IN ('Delhi', 'Mumbai')`, `BETWEEN 8.0 AND 9.0`, `IS NULL` / `IS NOT NULL`.)*

---

## 6. Joins in Spark SQL

### 6.1 Visual Overview of Join Types

```mermaid
flowchart LR
    subgraph Inner["INNER JOIN"]
        I1["Matching rows in BOTH tables only"]
    end
    subgraph Left["LEFT OUTER JOIN"]
        L1["ALL Left rows + matching Right (NULL if no match)"]
    end
    subgraph Right["RIGHT OUTER JOIN"]
        R1["ALL Right rows + matching Left (NULL if no match)"]
    end
    subgraph Full["FULL OUTER JOIN"]
        F1["ALL rows from BOTH tables (NULL where unmatched)"]
    end
```

### 6.2 Join Types Summary Table (from teacher PPT)

| Join Type | Spark SQL Name | What It Returns |
| :--- | :--- | :--- |
| **Inner Join** | `inner` (default) | Only rows with matching keys in **both** tables |
| **Left Outer Join** | `left` / `left_outer` | All rows from **left** table + matching right rows (`NULL` if no match) |
| **Right Outer Join** | `right` / `right_outer` | All rows from **right** table + matching left rows (`NULL` if no match) |
| **Full Outer Join** | `full` / `full_outer` | All rows from **both** tables (`NULL` where no match exists) |
| **Cross Join** | `cross` (`crossJoin()`) | Every row of Table A paired with every row of Table B (Cartesian product — **avoid on large tables!**) |
| **Left Semi Join** | `left_semi` | Rows from **left** table that have a match in right (returns left columns only) |
| **Self Join** | `INNER JOIN` on same table | Joins a table to **itself** using aliases (e.g., employee → manager) |

### 6.3 Join Examples (Both PySpark DataFrame API & SQL)

```python
emp = spark.read.json("/workspace/datasets/raw/employees.json")
dept = spark.read.csv("/workspace/datasets/raw/departments.csv", header=True, inferSchema=True)

emp.createOrReplaceTempView("employees")
dept.createOrReplaceTempView("departments")

# DataFrame API Joins (Scala syntax is almost identical using Seq("dept_id"))
emp.join(dept, "dept_id", "inner").show()
emp.join(dept, "dept_id", "left_outer").show()
emp.join(dept, "dept_id", "right_outer").show()
emp.join(dept, "dept_id", "full_outer").show()
emp.join(dept, "dept_id", "left_semi").show()
# emp.crossJoin(dept).show()   # 8 x 4 = 32 rows (Cartesian product)

# SQL Join with Aliases, WHERE filter & GROUP BY aggregation
spark.sql("""
    SELECT
        d.dept_name,
        COUNT(e.emp_id) AS headcount,
        ROUND(AVG(e.salary), 2) AS avg_salary
    FROM employees e
    INNER JOIN departments d ON e.dept_id = d.dept_id
    WHERE e.salary >= 60000
    GROUP BY d.dept_name
    ORDER BY avg_salary DESC
""").show()
```

**Expected Output:**
```text
+---------------+---------+----------+
|      dept_name|headcount|avg_salary|
+---------------+---------+----------+
|   Data Science|        3| 116666.67|
|    Engineering|        3|   84000.0|
|      Marketing|        1|   65000.0|
|Human Resources|        1|   60000.0|
+---------------+---------+----------+
```

**Self Join Example (from teacher PPT — comparing employee & manager):**
```sql
SELECT e1.name AS employee, e2.name AS manager
FROM employees e1
JOIN employees e2 ON e1.manager_id = e2.emp_id
```

**Scala Join Syntax (from teacher PPT):**
```scala
val emp1 = sc.parallelize(List((10,"Inventory","Hybd"), (20,"Finance","Bglr"), (30,"HR","Mumbai")))
  .toDF("Deptno", "Dname", "Loc")
val emp2 = sc.parallelize(List((111,"Saketh",10), (222,"Sudha",20), (333,"Jagan",10)))
  .toDF("Empno", "Ename", "Deptno")

emp1.join(emp2, Seq("Deptno"), "inner").show()
emp1.join(emp2, Seq("Deptno"), "left_outer").show()   // Shows dept 30 (HR) with null Empno/Ename!
```

---

## 7. Important Practical Programs

### Program 1: Complete Spark SQL Lab Script (Students, Employees & Departments)
**Problem Statement:** Load `students.csv`, `employees.json`, and `departments.csv`, convert an RDD to a DataFrame, register temporary views, and run `WHERE`, `GROUP BY`, `ORDER BY`, `LIKE` wildcard, and `INNER JOIN` queries.

**Execution Command (already in your `big-data-lab`!):**
```bash
docker exec -it big-data-dev python3 pyspark/sql/spark_sql_unit4.py
```
**Expected Output (summary):** Prints inferred & explicit schemas, top 5 rows of each dataset, high achievers (`cgpa >= 8.5`), department CGPA stats, wildcard matches (`city LIKE 'Beng%' OR department LIKE '%Science'`), joined employee-department table, and native DataFrame API payroll summary.

---

### Program 2: Sales Data Analysis (from Teacher PPT Practice Question 2)
**Problem Statement:** Create a `sales_data` DataFrame from a Scala collection in `spark-shell` and find: (1) total Laptop sales, (2) average transaction amount, (3) count of transactions > 1000.

```scala
import spark.implicits._

val salesData = Seq(
  (1, "Laptop", 1000),
  (2, "Phone", 500),
  (3, "Laptop", 1200),
  (4, "TV", 800)
)
val salesDF = spark.sparkContext.parallelize(salesData).toDF("id", "product", "amount")
salesDF.createOrReplaceTempView("sales_data")

spark.sql("SELECT SUM(amount) AS Total_Laptop_Sales FROM sales_data WHERE product = 'Laptop'").show()
spark.sql("SELECT AVG(amount) AS Avg_Amount FROM sales_data").show()
spark.sql("SELECT COUNT(*) AS Tx_Over_1000 FROM sales_data WHERE amount > 1000").show()
```
**Run Command:** `docker exec -it big-data-dev spark-shell` → `:paste` → paste code → `Ctrl+D`.
**Expected Output:**
```text
Total_Laptop_Sales: 2200
Avg_Amount:         875.0
Tx_Over_1000:       1
```

---

### Program 3: Employee Data Queries (from Teacher PPT Practice Question 1, PySpark)
```python
from pyspark.sql import SparkSession
spark = SparkSession.builder.appName("EmpSQL").getOrCreate()

data = [("John", 30, "IT", 50000), ("Alice", 35, "HR", 60000), ("Bob", 40, "Finance", 70000)]
df = spark.createDataFrame(data, ["Name", "Age", "Department", "Salary"])
df.createOrReplaceTempView("emp")

spark.sql("SELECT AVG(Age) AS Avg_Age FROM emp").show()
spark.sql("SELECT Name FROM emp WHERE Department = 'Finance'").show()
spark.sql("SELECT SUM(Salary) AS Total_Salary_Budget FROM emp").show()
spark.stop()
```
**Expected Output:** `Avg_Age = 35.0`, `Finance Employee = Bob`, `Total_Salary_Budget = 180000`.

---

## 8. Important Viva Questions (Short Q&A)

1. **Q: What is Spark SQL?**
   **A:** A Spark module for structured data processing using DataFrames and SQL queries.
2. **Q: Is Spark SQL a database?**
   **A:** No — it is a distributed query/processing engine, not a permanent storage database.
3. **Q: Why is Spark SQL faster than Apache Hive?**
   **A:** Hive runs disk-based MapReduce jobs; Spark SQL processes in memory and optimizes queries with Catalyst and Tungsten.
4. **Q: What is a DataFrame?**
   **A:** A distributed collection of data organized into named columns and rows with a schema.
5. **Q: What is the Catalyst Optimizer?**
   **A:** Spark SQL's query optimizer that transforms SQL/DataFrame queries into the most efficient execution plan automatically.
6. **Q: What is the Tungsten Engine?**
   **A:** Spark's physical execution engine that optimizes CPU and memory usage for fast DataFrame execution.
7. **Q: Name three ways to create a DataFrame.**
   **A:** (1) `rdd.toDF()`, (2) `spark.createDataFrame(rdd, schema)`, (3) `spark.read.csv()` / `.json()` / `.parquet()`.
8. **Q: Why do we write `import spark.implicits._` in Scala?**
   **A:** It enables the `.toDF()` conversion method on RDDs and Sequences.
9. **Q: What does `createOrReplaceTempView("emp")` do?**
   **A:** Registers a DataFrame as a temporary SQL table named `emp` so you can run `spark.sql("SELECT ... FROM emp")`.
10. **Q: What is the difference between `inferSchema=True` and explicit `StructType`?**
    **A:** `inferSchema=True` scans the file to guess column types; `StructType` defines exact types upfront (faster and safer).
11. **Q: What is the difference between `%` and `_` wildcards in SQL `LIKE`?**
    **A:** `%` matches zero or more characters; `_` matches exactly one character.
12. **Q: What is a Cross Join and why should it be avoided on large tables?**
    **A:** It returns the Cartesian product (every row × every row), which explodes in size and can crash memory/clusters.
13. **Q: What is the difference between `LEFT OUTER JOIN` and `LEFT SEMI JOIN`?**
    **A:** `LEFT OUTER` returns all left rows plus matched right columns (`NULL` if unmatched). `LEFT SEMI` returns **only** matching left rows and **only** left columns.
14. **Q: What is the difference between `WHERE` and `HAVING`?**
    **A:** `WHERE` filters individual rows *before* `GROUP BY`; `HAVING` filters grouped/aggregated results *after* `GROUP BY`.
15. **Q: What does `df.printSchema()` display?**
    **A:** Every column name, its data type (`integer`, `string`, `double`), and whether it can contain `null` values.

---

## 9. Likely Theory Questions (with Exam-Ready Answers)

### 2-Mark Questions
1. **State any two limitations of Apache Hive.**
   (1) Uses MapReduce internally, causing slow performance on 10–200 GB datasets. (2) Has no resume capability if a workflow fails midway.
2. **Define a Temporary View in Spark SQL.**
   A session-scoped virtual table created via `createOrReplaceTempView()` that allows executing ANSI SQL queries against a DataFrame.
3. **What is `StructType`?**
   A schema object composed of `StructField` entries specifying column name, data type, and nullability when creating a DataFrame.
4. **Give an example of SQL wildcards with `LIKE`.**
   `WHERE city LIKE 'Beng%'` matches cities starting with `Beng` (e.g., `Bengaluru`); `LIKE 'D_ya'` matches 4-letter names starting with `D` and ending with `ya`.

### 5-Mark Questions
1. **Explain the five key features of Spark SQL.**
   Cover: Integrated, Unified Data Access, Hive Compatibility, Standard Connectivity (JDBC/ODBC), and Scalability (Section 1.1).
2. **Compare RDD and DataFrame in Spark.**
   Use the comparison table from Section 2 covering structure, schema, optimization, performance, ease of use, and best use case.
3. **Explain the different methods to convert an RDD to a DataFrame with code examples.**
   Show `toDF()`, `spark.createDataFrame(rdd).toDF(cols:_*)`, and explicit `StructType` schema (Section 3).
4. **Explain `GROUP BY`, `ORDER BY`, Aggregate Functions, and SQL Wildcards with one query example.**
   Use the department CGPA query (`COUNT`, `ROUND(AVG)`, `MAX`, `MIN`, `GROUP BY`, `HAVING`, `ORDER BY`) and `LIKE` example from Section 5.

### 10-Mark Questions
1. **Draw and explain Spark SQL Architecture and how a query is executed using Catalyst Optimizer and Tungsten Engine.**
   Draw both Mermaid diagrams from Sections 1.2 and 1.3. Explain the 3 layers (Language API, Schema RDD/DataFrame, Data Sources), the 5 steps from ingestion to distributed results, Hive limitations, and include the Spark SQL vs Hive comparison table.
2. **Explain all Join types supported by Spark SQL with suitable DataFrame/SQL code examples.**
   Cover `INNER`, `LEFT OUTER`, `RIGHT OUTER`, `FULL OUTER`, `CROSS`, `LEFT SEMI`, and `SELF JOIN` using the `employees` and `departments` tables from Section 6, including the visual diagram and summary table.
