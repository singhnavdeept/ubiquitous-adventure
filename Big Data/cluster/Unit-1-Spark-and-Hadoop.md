# Unit 1: Introduction to Spark and Hadoop

> **Course:** INT315 – Cluster Computing | **Course Outcome:** CO1 (Analyze similarities and differences between Spark and Hadoop)
>
> **Official Syllabus Topics:**
> Limitations of MapReduce in Hadoop • Comparison of batch vs. real-time analytics • Applications of stream processing and in-memory processing • Features and benefits of Spark • Installation of Spark as a standalone user • Compare Spark vs. Hadoop ecosystem
>
> **Source Transparency:** Primary content comes from your teacher's PPTs and PDFs (`unit 1introduction to spark.pptx`, `Apache Spark and Scala.pptx`, `Hadoop and Scala Presentation.pptx`, `a.pptx`, `batch_vs_realtime.pdf`, `Stream Processing.pptx`, `What is In-Memory Processing_.pptx`, `streamprocessing and in memory processing.pdf`). Sections marked **[Additional Clarification]** supply concepts needed by the syllabus where teacher slides are brief or missing.

---

## Quick Key Terms (Glossary)

| Term | Simple Meaning |
| :--- | :--- |
| **Cluster** | A group of connected computers (nodes) working together as one system. |
| **Commodity Hardware** | Standard, affordable computers rather than expensive supercomputers. |
| **Latency** | The delay/time taken to get a result after data arrives. Lower latency = faster response. |
| **Throughput** | The amount of data processed per second. Higher throughput = more data handled. |
| **Disk I/O** | Reading from or writing to a hard drive (HDD/SSD), which is much slower than RAM. |
| **In-Memory (RAM)** | Keeping data in Random Access Memory (RAM) instead of disk for very fast access. |
| **Fault Tolerance** | The ability to continue working and recover data even if one machine crashes. |
| **Iterative Algorithm** | An algorithm that repeats over the same dataset many times (common in Machine Learning). |
| **DAG** | Directed Acyclic Graph — a flowchart of steps with no loops that Spark uses to plan execution. |

---

## 1. Apache Hadoop Overview & Evolution

### 1.1 Evolution of Hadoop (from teacher PPT)
- **2003:** Google published the **GFS** (Google File System) paper on distributed storage.
- **2004:** Google published the **MapReduce** paper on distributed processing.
- **2005:** **Doug Cutting** and **Mike Cafarella** began developing Hadoop while working on the **Nutch** search engine (named after Doug's son's yellow toy elephant).
- **2006:** Hadoop became a top-level Apache project with heavy support from Yahoo!.
- **2008:** Mainstream adoption by Yahoo, Facebook, and LinkedIn.
- **2011+:** Ecosystem expanded with tools like **Hive, Pig, HBase, Sqoop, Flume, Oozie, and Spark**.

### 1.2 What is Apache Hadoop?
1. **Definition:** An open-source framework designed to store and process very large datasets across clusters of commodity hardware using distributed storage and parallel processing.
2. **Why do we need it?** A single computer runs out of storage and CPU power when data grows to terabytes (TB) or petabytes (PB). Hadoop spreads both storage and computation across many cheap machines.
3. **How does it work?**
   - Large files are split into fixed-size **blocks** (default **128 MB** or **256 MB**).
   - Blocks are copied (replicated) across multiple machines for fault tolerance.
   - Processing jobs are sent to the machines where the data already lives.
4. **Real-life company example:** Yahoo and Facebook used Hadoop to store massive web crawl logs and user activity histories across thousands of servers for offline batch analytics.
5. **Advantages and limitations:**
   - **Advantages:** Fault tolerance via replication, scales to thousands of nodes, cost-effective on commodity hardware, handles huge batch datasets.
   - **Limitations:** High disk I/O latency, poor for small files and real-time processing, complex programming (detailed below).
6. **Exam answer:** Apache Hadoop is an open-source Big Data framework that provides distributed storage (HDFS) and parallel batch processing (MapReduce) over clusters of commodity hardware, managed by YARN.

---

### 1.3 Hadoop Ecosystem Architecture Diagram

```mermaid
flowchart TB
    subgraph Apps["Higher-Level Tools"]
        HIVE["Apache Hive (SQL Queries)"]
        PIG["Apache Pig (Scripting)"]
        SPARK["Apache Spark (Fast Processing)"]
        HBASE["HBase (NoSQL DB)"]
    end

    subgraph Ingest["Data Ingestion & Workflow"]
        SQOOP["Sqoop (DB Import/Export)"]
        FLUME["Flume (Log Streaming)"]
        OOZIE["Oozie (Job Scheduling)"]
    end

    subgraph Core["Hadoop Core Pillars"]
        MR["MapReduce (Batch Processing)"]
        YARN["YARN (Resource Management)"]
        HDFS["HDFS (Distributed Storage)"]
        COMMON["Hadoop Common (Shared Libraries)"]
    end

    HIVE --> MR
    PIG --> MR
    SPARK --> YARN
    HBASE --> HDFS
    SQOOP --> HDFS
    FLUME --> HDFS
    OOZIE --> YARN
    MR --> YARN
    YARN --> HDFS
    HDFS --> COMMON
```

**Component Explanation:**
- **HDFS (Hadoop Distributed File System):** The distributed storage layer that splits huge files into blocks and replicates them across servers.
- **YARN (Yet Another Resource Negotiator):** The resource manager that decides which jobs get CPU and memory across the cluster.
- **MapReduce:** The batch processing engine that runs parallel `Map` and `Reduce` tasks on stored data.
- **Hadoop Common:** Shared Java libraries and utilities required by all other Hadoop modules.
- **Hive & Pig:** Easier query/scripting tools built on top of Hadoop so users do not write raw MapReduce Java code.
- **HBase:** Scalable NoSQL database built on top of HDFS for fast random reads/writes.
- **Sqoop / Flume / Oozie:** Sqoop moves data between SQL databases and Hadoop; Flume collects streaming logs; Oozie schedules chained jobs.
- **Apache Spark:** A faster processing engine that can run alongside Hadoop (using YARN and reading from HDFS).

---

### 1.4 HDFS Architecture Diagram **[Additional Clarification — standard diagram supporting teacher's NameNode/Block notes]**

```mermaid
flowchart LR
    CLIENT["Client Application"] -->|"1. Metadata Request (file blocks)"| NN["NameNode (Master)"]
    NN -->|"2. Block Locations"| CLIENT
    CLIENT -->|"3. Read / Write Blocks directly"| DN1["DataNode 1 (Block A, Block B)"]
    CLIENT -->|"3. Read / Write Blocks directly"| DN2["DataNode 2 (Block B, Block C)"]
    CLIENT -->|"3. Read / Write Blocks directly"| DN3["DataNode 3 (Block A, Block C)"]
    DN1 -.->|"Heartbeat & Block Report"| NN
    DN2 -.->|"Heartbeat & Block Report"| NN
    DN3 -.->|"Heartbeat & Block Report"| NN
```

**Component Explanation:**
- **Client Application:** The user program asking to read or store a file in HDFS.
- **NameNode (Master):** Stores **metadata** only (file names, directory tree, which blocks belong to which file, and which DataNodes hold them). It does **not** store actual file data. Having millions of tiny files overloads the NameNode's memory.
- **DataNodes (Workers):** Store the actual **data blocks** (default 128 MB each) and handle read/write requests directly with the client. Replicas (usually 3 copies) protect against disk failure.
- **Heartbeat & Block Report:** Periodic signals from DataNodes telling the NameNode they are alive and which blocks they hold.

---

### 1.5 MapReduce Workflow Diagram **[Additional Clarification]**

```mermaid
flowchart LR
    IN["Input File (in HDFS)"] --> SPLIT["Split into Chunks"]
    SPLIT --> M1["Map Task 1"]
    SPLIT --> M2["Map Task 2"]
    M1 --> D1["Write Temp Output to Disk"]
    M2 --> D2["Write Temp Output to Disk"]
    D1 --> SHUF["Shuffle & Sort (Network)"]
    D2 --> SHUF
    SHUF --> R1["Reduce Task 1"]
    SHUF --> R2["Reduce Task 2"]
    R1 --> OUT["Write Final Output to HDFS"]
    R2 --> OUT
```

**Component Explanation:**
- **Input Split:** HDFS breaks a large file into chunks so multiple machines can read in parallel.
- **Map Tasks:** Convert each input record into `(key, value)` pairs (for example, `(word, 1)`).
- **Intermediate Disk Write:** **Crucial bottleneck** — MapReduce writes intermediate results to the local hard disk before shuffling.
- **Shuffle & Sort:** Groups all values sharing the same key across the network and sorts them.
- **Reduce Tasks:** Aggregate values per key (for example, summing counts for each word).
- **Final Output:** Written back to HDFS on disk. Because every chained job repeats this disk write/read cycle, MapReduce is slow for iterative workloads.

---

## 2. Limitations of Hadoop and MapReduce

1. **Definition:** Drawbacks of Hadoop/MapReduce that prevent it from running fast, interactive, iterative, or real-time workloads efficiently.
2. **Why do we need to know them?** These exact limitations explain **why Apache Spark was created**.
3. **Key Limitations (preserving your teacher's terminology):**
   - **Problem with Small Files:** HDFS uses large blocks (**128 MB to 256 MB**). Millions of small files overload the **NameNode** because every file needs metadata in memory.
   - **Disk-Based Processing / High Up Processing (High Disk I/O):** MapReduce constantly reads and writes intermediate data to disk. In-memory calculations are not supported natively, causing high latency and processing overhead.
   - **High Latency / Poor for Iterative Algorithms:** Machine Learning algorithms scan the same dataset many times. Reloading data from disk on every iteration makes MapReduce extremely slow.
   - **Supports Only Batch Processing:** Hadoop core runs background batch jobs with no user interaction and cannot produce low-latency real-time output.
   - **Complex Programming:** Requires writing verbose code and chaining multiple separate MapReduce jobs together for multi-step workflows.
   - **Low Performance in Small Data Surroundings:** Hadoop is built for massive datasets (TB/PB); its overhead makes it inefficient for small datasets.
   - **Lack of Security & Vulnerability (from teacher PPT):** Security is disabled by default; **Kerberos** is difficult to manage and lacks built-in storage/network encryption by default. Being written in Java, unpatched Java vulnerabilities can also expose clusters.
4. **Real-life company example:** A bank trying to detect fraudulent credit-card transactions within milliseconds cannot wait for a MapReduce batch job that writes to disk and finishes minutes or hours later.
5. **Exam answer:** Hadoop MapReduce suffers from heavy disk I/O (high latency), supports only batch processing, struggles with iterative ML workloads, gets overloaded by many small files (NameNode surcharge), requires complex job chaining, performs poorly on small data, and has default security limitations (Kerberos complexity).

---

## 3. Batch Processing vs. Real-Time Processing

### 3.1 Batch Processing (Batch Analytics)
1. **Definition:** Collecting large volumes of data over time and processing it all together at scheduled intervals (e.g., hourly, nightly, monthly).
2. **Why do we need it?** It is efficient, cost-effective, and simple for historical reporting where instant results are not required.
3. **How does it work?**
   - Collect and store raw data (e.g., in HDFS or a database).
   - Run a scheduled batch job during off-peak hours (e.g., 2:00 AM).
   - Generate bulk reports/results.
4. **Real-life company example:** Companies running **monthly employee payroll**, **electricity/phone billing systems**, and **end-of-day bank financial reports**.
5. **Advantages and limitations:**
   - **Advantages:** Efficient for huge datasets, cost-effective (runs off-peak), simpler pipelines, provides a good **audit trail**.
   - **Limitations:** **High latency** (delayed results), master file is not always up to date, unsuitable for urgent decisions, a one-time urgent run can be very slow.
6. **Exam answer:** Batch processing accumulates data over a period and processes it in bulk at scheduled times. It offers high throughput, cost efficiency, and good audit trails (e.g., payroll, billing) but suffers from high latency.

### 3.2 Real-Time Processing (Real-Time Analytics)
1. **Definition:** Processing data continuously as soon as it arrives, giving immediate insights and updated outputs with very low delay.
2. **Why do we need it?** Time-sensitive applications cannot wait hours for results—decisions must happen in milliseconds or seconds.
3. **How does it work?**
   - Data streams continuously from sources (ATMs, sensors, apps).
   - System ingests, processes, and outputs results immediately.
   - The master record stays continuously up to date.
4. **Real-life company example:** **Bank ATMs**, **Point of Sale (POS) systems**, **radar systems**, **credit-card fraud detection**, and **Uber/Lyft live driver matching**.
5. **Advantages and limitations:**
   - **Advantages:** **Low latency** (near-instant response), data is always up to date, immediate threat/opportunity detection, enables instant alerts.
   - **Limitations:** **Complex and expensive** to build and maintain, requires continuous computing resources, **difficult to audit** and debug.
6. **Exam answer:** Real-time processing continuously processes incoming data with minimal latency so organizations can react immediately (e.g., ATMs, fraud detection). It keeps data always up to date but is more complex, costly, and harder to audit than batch processing.

### 3.3 Comparison Table: Batch Processing vs. Real-Time Processing

| Feature | Batch Processing | Real-Time Processing |
| :--- | :--- | :--- |
| **Processing Mode** | Collects data over time and processes in bulk | Processes data continuously as it arrives |
| **Latency** | **High latency** (minutes, hours, or days) | **Low latency** (milliseconds to seconds) |
| **Data Freshness** | Master file is **not always up to date** | Master file is **always up to date** |
| **Resource Usage** | Scheduled during off-peak hours (cheaper) | Requires continuous resources (expensive) |
| **Complexity** | Simpler pipelines, easy to audit | Complex infrastructure, harder to audit |
| **Typical Engine** | Hadoop MapReduce, Hive | Apache Spark Streaming, Kafka, Flink |
| **Use Cases** | Payroll, billing, end-of-day reports, ETL | ATMs, fraud detection, POS, live monitoring |

> **Hybrid Approach (from `batch_vs_realtime.pdf`):** Many companies combine both—using **batch processing** for historical analysis and **real-time processing** for immediate alerts.

---

## 4. Stream Processing and In-Memory Processing

### 4.1 Stream Processing
1. **Definition:** Processing continuous data "on the fly" as it flows into the system, without waiting to store the whole dataset first.
2. **Why do we need it?** Modern apps, sensors, and websites never stop producing data; waiting to store everything misses urgent events.
3. **How does it work?**
   ```mermaid
   flowchart LR
       S["Sources (Sensors, Apps, Logs)"] --> B["Broker / Ingestion (Apache Kafka)"]
       B --> E["Stream Engine (Spark Streaming / Flink)"]
       E --> O["Output (Dashboards, DB, Alerts)"]
   ```
   - **Sources** continuously generate events.
   - **Broker (Kafka)** ingests, buffers, and queues messages safely.
   - **Engine (Spark Streaming / Flink / Storm)** filters, transforms, or aggregates events in real time.
   - **Output** pushes results to dashboards, databases, or automated alert systems.
4. **Real-life company examples (from teacher PPTs):**
   - **Fraud Detection:** Banks flag suspicious transactions before funds leave the account.
   - **IoT Data Processing:** Smart cities, smart factories, predictive maintenance from sensor feeds.
   - **Social Media Monitoring:** Tracking brand mentions, hashtags, and sentiment live.
   - **Stock Market Trading:** Monitoring live price changes for automated trading.
   - **Ride-Sharing (Uber/Lyft):** Live driver GPS, incoming requests, dynamic ETA, and route optimization.
5. **Advantages and limitations:**
   - **Advantages:** Low latency, event-driven reactions, horizontal scalability (millions of events/sec), fault tolerance.
   - **Limitations:** Complex logic, higher continuous compute cost, harder distributed debugging, needs reliable infrastructure.
6. **Exam answer:** Stream processing analyzes live data continuously as it arrives via ingestion tools like Kafka and engines like Spark Streaming. It enables fraud detection, IoT monitoring, social media analytics, and live ride-sharing ETAs.

---

### 4.2 In-Memory Processing
1. **Definition:** Storing and processing data directly inside **RAM (Random Access Memory)** instead of repeatedly reading/writing from slower hard drives (HDD/SSD).
2. **Why do we need it?** Traditional disk-based flow (`Disk → Read → CPU → Write to Disk`) wastes massive time on slow disk I/O. Keeping data in RAM removes that bottleneck.
3. **How does it work?**
   ```mermaid
   flowchart LR
       subgraph Disk["Disk-Based (Slow - MapReduce)"]
           D1["Data on Disk"] --> D2["Read Disk"] --> D3["CPU"] --> D4["Write Disk"]
       end
       subgraph Mem["In-Memory (Fast - Spark)"]
           M1["Raw Data"] --> M2["Load into RAM"] --> M3["CPU (Repeated Passes)"] --> M4["Fast Results"]
       end
   ```
   - Data is loaded once from storage (HDFS, database, cloud) into executors' **RAM**.
   - Intermediate results are **cached** in memory for fast reuse by CPUs.
4. **Real-life company examples (from teacher PPTs):**
   - **Database Caching:** In-memory stores (e.g., Redis, SAP HANA) serve frequent lookups instantly.
   - **Recommendation Engines:** Netflix and Amazon hold user profiles and catalogs in memory to recommend items fast.
   - **Machine Learning:** Iterative model training loops reuse data in RAM without disk reloads.
   - **Interactive BI & Data Warehousing:** Instant dashboard filtering and sales queries.
   - **Simulation & Scientific Modeling:** Weather forecasting and genomics.
5. **Advantages and limitations:**
   - **Advantages:** Extreme speed (low latency), drastically reduced disk I/O, ideal for iterative ML and interactive analytics.
   - **Limitations:** Higher RAM requirements, **more expensive** per GB than disk, **data volatility** (RAM clears on power failure unless replicated/checkpointed), petabyte-scale data may exceed total cluster RAM.
6. **Exam answer:** In-memory processing keeps active and intermediate datasets inside RAM to avoid slow disk I/O, dramatically accelerating iterative machine learning, interactive BI dashboards, caching, and recommendation engines—at the cost of higher RAM expense and volatility.

### 4.3 Comparison Table: Stream Processing vs. In-Memory Processing

| Feature | Stream Processing | In-Memory Processing |
| :--- | :--- | :--- |
| **Purpose** | Process continuously arriving data | Speed up data processing using RAM |
| **Data Type** | Live streaming data (**data in motion**) | Any dataset loaded into memory (**data at rest or motion**) |
| **Latency** | Milliseconds to seconds | Very low due to direct RAM access |
| **Key Technologies** | Spark Streaming, Apache Flink, Storm, Kafka | Apache Spark, SAP HANA, Redis |
| **Typical Uses** | Fraud detection, IoT telemetry, stock ticks | Machine learning, BI dashboards, caching, simulations |

> **Combined Power:** Apache Spark combines **both**—ingesting streams (e.g., from Kafka) and processing them in memory for maximum speed.

---

## 5. Apache Spark: Features, Benefits & Architecture

### 5.1 What is Apache Spark?
1. **Definition:** Apache Spark is an open-source, unified **cluster computing framework** designed for fast, distributed, **in-memory** processing of both batch and real-time big data.
2. **Why do we need it?** It solves Hadoop MapReduce's slowness (disk I/O), lack of streaming, poor iterative performance, and complex coding.
3. **How does it work?** Spark splits data into distributed partitions across worker nodes, builds an optimized execution plan (**DAG**), and processes data **in RAM** across parallel tasks.
4. **Real-life company example:** Netflix uses Spark for personalized recommendations and large-scale ETL; banks use it for live fraud detection.
5. **Key Features & Benefits (from teacher PPTs):**
   - **Speed (In-Memory Processing):** Up to **100× faster** than Hadoop MapReduce in memory (and ~10× faster on disk **[Additional Clarification]**) by avoiding intermediate disk writes.
   - **Distributed Computing:** Divides massive datasets into partitions processed simultaneously across many nodes.
   - **Fault Tolerance:** Uses **RDD lineage** (record of transformations) to recompute lost partitions automatically without restarting the whole job.
   - **Unified Platform (Spark Ecosystem):** Combines **Spark Core**, **Spark SQL**, **Spark Streaming**, **MLlib**, and **GraphX** in one framework.
   - **Multi-Language Support:** Native **Scala**, plus **Python (PySpark)**, **Java**, and **R**.
   - **Lazy Evaluation:** Delays computation until an action is requested, allowing optimization.
6. **Limitations of Spark [Additional Clarification]:** Requires more RAM (costly), has no built-in distributed storage layer (relies on HDFS, S3, etc.), and small-file/tuning management still matters.
7. **Exam answer:** Apache Spark is a unified open-source cluster computing engine that processes big data in memory up to 100× faster than MapReduce. It provides fault tolerance via RDD lineage, distributed parallel execution, and built-in libraries for SQL, Streaming, MLlib, and GraphX.

---

### 5.2 Apache Spark Architecture Diagram

```mermaid
flowchart TB
    subgraph DriverNode["Driver Program (Master Process)"]
        SS["SparkSession / SparkContext"]
        DAG["DAG Scheduler & Task Scheduler"]
    end

    CM["Cluster Manager (Standalone / YARN / Kubernetes)"]

    subgraph W1["Worker Node 1"]
        subgraph E1["Executor 1 (JVM)"]
            T1["Task"]
            T2["Task"]
            C1["Cache (RAM)"]
        end
    end

    subgraph W2["Worker Node 2"]
        subgraph E2["Executor 2 (JVM)"]
            T3["Task"]
            T4["Task"]
            C2["Cache (RAM)"]
        end
    end

    SS --> DAG
    DriverNode <-->|"1. Request Resources"| CM
    CM -->|"2. Allocate Executors"| W1
    CM -->|"2. Allocate Executors"| W2
    DAG -->|"3. Send Tasks"| E1
    DAG -->|"3. Send Tasks"| E2
    E1 -->|"4. Return Results / Status"| DriverNode
    E2 -->|"4. Return Results / Status"| DriverNode
```

**Component Explanation:**
- **Driver Program:** The "brain" of a Spark application. It runs `main()`, creates the `SparkSession` / `SparkContext`, converts user code into a **DAG** of stages and tasks, and schedules tasks on executors.
- **Cluster Manager:** Allocates CPU cores and RAM across machines. Supported types: **Standalone** (built into Spark, used in our Docker lab), **YARN** (Hadoop), **Kubernetes**, or Apache Mesos.
- **Worker Nodes:** Physical or virtual machines in the cluster that provide CPU/RAM to execute jobs.
- **Executors:** JVM processes launched on Worker Nodes specifically for your application. They execute tasks in parallel, store cached data in RAM, and report results back to the Driver.
- **Task:** The smallest unit of work sent to an executor (one task processes one data partition).
- **Cache:** RAM area inside each executor where frequently reused partitions are kept.

---

### 5.3 Spark Execution Workflow Diagram **[Additional Clarification]**

```mermaid
flowchart LR
    CODE["User Code (Transformations + Action)"] --> DAG["Logical Plan / DAG"]
    DAG -->|"Action Triggered"| JOB["Job"]
    JOB -->|"Split at Shuffles"| STG["Stages (Narrow vs Wide)"]
    STG -->|"One per Partition"| TASK["Tasks (Sent to Executors)"]
    TASK --> RES["Results Returned to Driver / Storage"]
```

**Step-by-Step Explanation:**
1. **User Code:** You write transformations (`map`, `filter`). Spark **does not run them yet** (lazy evaluation).
2. **Action Triggered:** Calling an action (`collect`, `count`, `show`) triggers a **Job**.
3. **Stages:** Spark breaks the Job into **Stages** wherever data must be shuffled across nodes (wide transformations like `groupByKey` or `join`).
4. **Tasks:** Each stage is split into parallel **Tasks** (one per partition) and sent to **Executors** on Worker Nodes.
5. **Result:** Executors compute results in memory and send them back to the Driver or write them to storage.

---

### 5.4 The Spark Ecosystem (from teacher PPT)

| Component | Purpose | Course Unit |
| :--- | :--- | :--- |
| **Spark Core** | Foundation: scheduling, memory management, fault recovery, **RDD** API | Unit I & III |
| **Spark SQL** | Structured data processing with **DataFrames** and SQL queries | Unit IV |
| **Spark Streaming / Structured Streaming** | Scalable real-time stream processing (e.g., with Apache Kafka) | Unit V |
| **MLlib / Spark ML** | Distributed machine learning algorithms and pipelines | Unit VI |
| **GraphX** | Distributed graph processing and algorithms (e.g., PageRank) | Unit III |

---

## 6. Hadoop vs. Spark & MapReduce vs. Spark

### 6.1 Comparison Table: Hadoop MapReduce vs. Apache Spark (from teacher PPT)

| Feature | Hadoop MapReduce | Apache Spark |
| :--- | :--- | :--- |
| **Processing Engine** | **Disk-based** (reads/writes HDFS between steps) | **In-memory (RAM)** |
| **Execution Speed** | Slower (high disk I/O) | Up to **100× faster** in memory |
| **Programming Model** | Complex, rigid Map and Reduce functions | Simpler APIs (Scala, Python, Java, R), lazy evaluation |
| **Machine Learning** | Limited; very slow for iterative loops | Built-in scalable **MLlib** |
| **Data Streaming** | Not natively supported (batch only) | Supported via **Spark Streaming / Structured Streaming** |
| **Iterative Algorithms** | Poor performance (reloads disk each loop) | Excellent performance (caches data in RAM) |
| **Fault Tolerance** | Data replication in HDFS + task retry | **RDD lineage** (recomputes lost partitions) |
| **Hardware Cost** | Lower (relies mainly on cheap disks) | Higher (requires more RAM) |

### 6.2 Comparison Table: Hadoop Ecosystem vs. Spark Ecosystem **[Additional Clarification]**

| Feature | Apache Hadoop Ecosystem | Apache Spark Ecosystem |
| :--- | :--- | :--- |
| **Primary Role** | Complete Big Data **storage + batch processing** platform | Unified fast **processing/compute** engine |
| **Storage Layer** | Includes **HDFS** (built-in distributed storage) | **No built-in storage** (uses HDFS, S3, local disk, JDBC) |
| **Resource Manager** | **YARN** | Built-in **Standalone**, or YARN / Kubernetes |
| **Processing Style** | Batch only (MapReduce) | Batch, Streaming, Interactive SQL, ML, Graph |
| **SQL Interface** | Apache Hive (slower, MapReduce-based) | **Spark SQL** (fast, Catalyst optimizer) |
| **Best Used When** | Massive archival storage & cheap offline batch jobs | Fast analytics, ML, real-time streaming, ETL |
| **Can Work Together?** | Yes — Spark commonly runs **on top of HDFS & YARN** | Yes — Spark does not have to replace Hadoop storage |

---

## 7. Installation of Spark as a Standalone User

> **[Additional Clarification]:** Teacher slides do not include step-by-step installation commands. Below are **both** the standard exam-theory steps for native standalone installation **and** the exact Docker commands for your `big-data-lab` container.

### 7.1 Standard Native Standalone Installation Steps (for Theory Exams)
1. **Install Java (JDK 8/11/17):** Spark runs on the JVM. Verify with `java -version`.
2. **Download Apache Spark:** Fetch a pre-built archive (e.g., `spark-3.5.3-bin-hadoop3.tgz`) from the official Apache Spark website.
3. **Extract the Archive:**
   ```bash
   tar -xvzf spark-3.5.3-bin-hadoop3.tgz
   mv spark-3.5.3-bin-hadoop3 /opt/spark
   ```
4. **Set Environment Variables** (in `~/.bashrc` on Linux or System Variables on Windows):
   ```bash
   export SPARK_HOME=/opt/spark
   export PATH=$PATH:$SPARK_HOME/bin:$SPARK_HOME/sbin
   ```
5. **Verify Installation:** Run `spark-shell` (Scala) or `pyspark` (Python) and check the banner prints Spark version `3.5.3`.
6. **Optional Standalone Cluster Daemons:**
   - Start Master: `$SPARK_HOME/sbin/start-master.sh` (Web UI on port `8080`).
   - Start Worker: `$SPARK_HOME/sbin/start-worker.sh spark://<master-host>:7077`.

### 7.2 Your Docker Standalone Cluster (`big-data-lab`)
Your lab already runs a **3-node Spark 3.5.3 Standalone Cluster** (`spark-master`, `spark-worker-1`, `spark-worker-2`) plus the dev container (`big-data-dev`):

```bash
# 1. Start the core Spark cluster from the big-data-lab directory
./scripts/lab-up.sh core

# 2. Check container health and ports
./scripts/lab-health.sh

# 3. Open the Web UIs in your browser (host ports)
#    Spark Master UI   -> http://localhost:8085
#    Spark Worker 1 UI -> http://localhost:8086
#    Spark Worker 2 UI -> http://localhost:8087

# 4. Open a shell inside the dev container
docker exec -it big-data-dev bash
```

---

## 8. Important Practical Programs

### Program 1: Verify Spark Version, Cluster Mode & In-Memory Caching (PySpark)
**Problem Statement:** Connect to Spark (local or standalone cluster), inspect Spark version/parallelism, and demonstrate in-memory speedup by caching an RDD across two passes.

```python
from pyspark.sql import SparkSession
import time

spark = SparkSession.builder \
    .appName("Unit1-Demo") \
    .master("spark://spark-master:7077") \
    .getOrCreate()

sc = spark.sparkContext
sc.setLogLevel("WARN")

print("Spark Version:", spark.version)
print("Application ID:", sc.applicationId)
print("Default Parallelism:", sc.defaultParallelism)

# Create an RDD and cache it in RAM
nums = sc.parallelize(range(1, 500001), 4).cache()

# Pass 1: computes AND stores data in RAM
t0 = time.time()
s1 = nums.map(lambda x: x * 2).reduce(lambda a, b: a + b)
t1 = time.time()
print(f"Pass 1 (compute + cache): {s1} in {t1 - t0:.4f}s")

# Pass 2: reads directly from RAM (faster)
t2 = time.time()
s2 = nums.map(lambda x: x * 3).reduce(lambda a, b: a + b)
t3 = time.time()
print(f"Pass 2 (from RAM cache):  {s2} in {t3 - t2:.4f}s")

spark.stop()
```

**Execution Command (in Docker):**
```bash
# Run the existing lab script directly
docker exec -it big-data-dev python3 pyspark/batch/spark_basics_unit1.py spark://spark-master:7077

# Or run interactively in PySpark shell
docker exec -it big-data-dev pyspark
```

**Expected Output (approximate timings vary):**
```text
Spark Version: 3.5.3
Application ID: app-2026...
Default Parallelism: 4
Pass 1 (compute + cache): 250000500000 in 0.85s
Pass 2 (from RAM cache):  375000750000 in 0.25s
```

**Short Explanation:** Calling `.cache()` tells Spark to keep `nums` in executor RAM after Pass 1 finishes. Pass 2 reuses the cached partitions directly from memory, finishing noticeably faster.

---

### Program 2: Distributed Line & Word Count on Lab Text File (PySpark)
**Problem Statement:** Read `/workspace/datasets/raw/sample_text.txt` and count total lines and total words.

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("Unit1-WordCount").master("local[*]").getOrCreate()
sc = spark.sparkContext
sc.setLogLevel("WARN")

lines = sc.textFile("/workspace/datasets/raw/sample_text.txt")
print("Total lines:", lines.count())
print("Total words:", lines.flatMap(lambda line: line.split(" ")).count())

spark.stop()
```

**Execution Command:**
```bash
docker exec -it big-data-dev pyspark
# Paste the lines above (or save as count.py and run: docker exec -it big-data-dev python3 count.py)
```

**Expected Output:**
```text
Total lines: 11
Total words: 162
```
*(Exact count depends on trailing/empty lines; `sample_text.txt` has 11 lines.)*

**Short Explanation:** `textFile()` reads the file into a distributed RDD of lines. `flatMap()` splits each line into words, and `count()` returns the total number of elements.

---

## 9. Important Viva Questions (Short Q&A)

1. **Q: What is Apache Spark?**
   **A:** An open-source, unified cluster computing framework for fast, distributed, in-memory data processing supporting batch, streaming, SQL, ML, and graphs.
2. **Q: What is the main reason Spark is faster than Hadoop MapReduce?**
   **A:** Spark keeps intermediate data in RAM (in-memory processing), whereas MapReduce writes intermediate outputs to slow disk storage between stages.
3. **Q: What is the default block size in HDFS?**
   **A:** 128 MB (often configured up to 256 MB).
4. **Q: Why does Hadoop fail with many small files?**
   **A:** Every file creates metadata in the NameNode's memory; millions of small files overload (surcharge) the NameNode.
5. **Q: Give two examples of batch processing and two of real-time processing.**
   **A:** Batch: payroll systems, monthly billing. Real-time: bank ATMs, credit-card fraud detection.
6. **Q: What is the difference between stream processing and in-memory processing?**
   **A:** Stream processing processes continuously arriving data in motion; in-memory processing keeps data in RAM to make any computation faster.
7. **Q: What are the four main components of Spark architecture?**
   **A:** Driver Program, Cluster Manager, Worker Nodes, and Executors.
8. **Q: Which cluster managers does Spark support?**
   **A:** Standalone, Hadoop YARN, Kubernetes (and Apache Mesos).
9. **Q: What is `SparkSession`?**
   **A:** The main entry point for Spark applications (created via `SparkSession.builder.getOrCreate()`), which also gives access to `SparkContext` (`spark.sparkContext`).
10. **Q: Does Spark have its own storage system like HDFS?**
    **A:** No. Spark is a compute engine only and reads from storage systems such as HDFS, local disk, S3, or databases.
11. **Q: What are the core components of the Hadoop ecosystem?**
    **A:** HDFS, MapReduce, YARN, and Hadoop Common.
12. **Q: Why is Kerberos mentioned as a Hadoop limitation?**
    **A:** Security in Hadoop is off by default; Kerberos setup is complex and does not automatically encrypt stored or network data.
13. **Q: Name the four main libraries built on top of Spark Core.**
    **A:** Spark SQL, Spark Streaming (Structured Streaming), MLlib, and GraphX.
14. **Q: How is Spark fault-tolerant?**
    **A:** Through RDD lineage—it remembers the steps used to build data and recomputes lost partitions if a node fails.
15. **Q: What is the port of the Spark Master Web UI in our Docker lab?**
    **A:** `http://localhost:8085` on the host machine (mapped from container port `8080`).

---

## 10. Likely Theory Questions (with Exam-Ready Answers)

### 2-Mark Questions
1. **Define Hadoop and name its inventor.**
   Hadoop is an open-source framework for distributed storage (HDFS) and batch processing (MapReduce) across commodity hardware. It was developed by Doug Cutting and Mike Cafarella in 2005.
2. **What is latency?**
   Latency is the delay between data arrival/request and producing the processed output. Batch processing has high latency; real-time processing has low latency.
3. **Define in-memory processing.**
   In-memory processing stores and processes data directly in RAM instead of disk drives to avoid slow disk I/O and drastically reduce processing time.
4. **What is an Executor in Spark?**
   An Executor is a JVM process running on a Worker Node that runs tasks assigned by the Driver, caches data in RAM, and returns results to the Driver.

### 5-Mark Questions
1. **Explain the limitations of Hadoop MapReduce.**
   Include: (1) High disk I/O / high up processing, (2) Supports only batch processing (no real-time), (3) Poor iterative performance for ML, (4) Small files problem overloading the NameNode (128 MB–256 MB blocks), (5) Low efficiency in small data environments, (6) Complex job chaining, (7) Default security disabled / Kerberos complexity.
2. **Compare Batch Processing and Real-Time Processing with examples.**
   Use the comparison table in Section 3.3 covering processing mode, latency, freshness, resources, complexity, engine, and real-life examples (payroll/billing vs ATM/fraud detection).
3. **List and explain applications of Stream Processing and In-Memory Processing.**
   - *Stream processing:* Fraud detection, IoT sensor monitoring, social media sentiment tracking, stock trading, ride-sharing (Uber/Lyft).
   - *In-memory processing:* Database caching, interactive BI dashboards, recommendation engines (Netflix/Amazon), ML training loops, scientific simulations.
4. **Explain the steps to install Apache Spark as a standalone user.**
   Present the 6 steps from Section 7.1 (Install Java → Download Spark → Extract → Configure `SPARK_HOME` & `PATH` → Verify with `spark-shell`/`pyspark` → Optional Master/Worker daemons).

### 10-Mark Questions
1. **Draw and explain Apache Spark Architecture and its execution workflow.**
   - Draw the Spark Architecture Mermaid diagram (Section 5.2) showing Driver (`SparkSession`, DAG Scheduler), Cluster Manager, Worker Nodes, Executors, Tasks, and Cache.
   - Explain each component's role clearly.
   - Explain the Spark Execution Workflow (User Code → DAG → Job triggered by Action → Stages split at shuffles → Parallel Tasks on Executors).
   - Mention Spark Ecosystem modules (Core, SQL, Streaming, MLlib, GraphX).
2. **Compare Hadoop Ecosystem and Spark Ecosystem in detail. Why did Spark become popular over MapReduce?**
   - Draw Hadoop Ecosystem diagram (Section 1.3) and summarize HDFS, YARN, MapReduce, Common.
   - List Hadoop MapReduce limitations (Section 2).
   - Provide both comparison tables: MapReduce vs Spark (Section 6.1) and Hadoop vs Spark Ecosystem (Section 6.2).
   - Conclude with how Spark works *alongside* Hadoop (running over HDFS/YARN) rather than only replacing it.
