# Unit 2: Introduction to Programming in Scala

> **Course:** INT315 – Cluster Computing | **Course Outcome:** CO2 (Discover the features and functions of Scala language for Apache Spark)
>
> **Official Syllabus Topics:**
> Features of Scala • Basic data types and literals used in Scala • Operators and methods used in Scala • Introduction to type inference • Mutable vs. immutable collections • Functions in Scala • Lists, maps, and streams in Scala
>
> **Environment Note:** Your Docker lab runs **Scala 2.12.18** with **Spark 3.5.3**. All code in this note is **Scala 2.12 compatible**.
>
> **Source Transparency:** Primary content comes from `unit 2 Introduction to Scala [Autosaved] (1).pptx`, `Hadoop and Scala Presentation.pptx`, `Apache Spark and Scala.pptx`, and `Why Long.docx`. Sections marked **[Additional Clarification]** fill blanks in the slides (e.g., Call-by-Value vs Call-by-Name).
>
> **Important Syntax Corrections vs. Teacher Slides:**
> - Scala is **case-sensitive**: use lowercase `val`, `var`, `println`, `print`, `printf` (some slides capitalize them).
> - Scala does **not** have built-in `**` or `**=` exponent operators; use `math.pow(x, y)`.
> - Scala uses `&&`, `||`, `!` for logical operators (not the words `and`, `or`, `not`).

---

## Quick Key Terms (Glossary)

| Term | Simple Meaning |
| :--- | :--- |
| **JVM** | Java Virtual Machine — the runtime that executes compiled Java/Scala bytecode. |
| **Immutable (`val`)** | Value cannot be changed/reassigned after initialization (like a constant). |
| **Mutable (`var`)** | Value can be changed/reassigned later in the program. |
| **Type Inference** | Compiler automatically guesses a variable's data type from its assigned value. |
| **Literal** | A fixed value written directly in code, like `10`, `3.14`, `'A'`, or `"Hello"`. |
| **OOP** | Object-Oriented Programming — organizing code using classes and objects. |
| **FP** | Functional Programming — treating functions as values and favoring immutable data. |
| **Boilerplate Code** | Repetitive, verbose code required by languages like Java that Scala removes. |
| **REPL** | Read-Eval-Print Loop — interactive shell (`scala` or `spark-shell`). |

---

## 1. Introduction and History of Scala

1. **Definition:** **Scala** stands for **Scalable Language**. It is a general-purpose, strongly statically typed programming language created by **Martin Odersky** (first released for the JVM in **2004**) that combines **Object-Oriented (OOP)** and **Functional Programming (FP)**.
2. **Why do we need it (especially for Spark)?**
   - Apache Spark itself is **written in Scala**, so new Spark APIs appear in Scala first.
   - Much less boilerplate code than Java.
   - Compiles to Java bytecode and runs on the **JVM** (full Java interoperability).
   - Functional features (`map`, `filter`, `reduce`) match Spark's distributed data model.
   - File extensions: `.scala` (source files) or `.sc` (script files).
3. **Real-life company example:** Companies like **Twitter, LinkedIn, Netflix, Sony, Quora, Tumblr, and Foursquare** use Scala for backend services and Big Data pipelines.
4. **Advantages and limitations:**
   - **Advantages:** Concise syntax, strong static typing + type inference, full Java interoperability, immutable-first safety for concurrency, native Spark language.
   - **Limitations:** Steeper learning curve for beginners coming from Python/C, slower compile times than Java.
5. **Exam answer:** Scala ("Scalable Language"), designed by Martin Odersky in 2004, is a JVM-based language unifying OOP and FP. It is Spark's native language because of its concise syntax, immutability, type inference, Java interoperability, and functional operations.

---

## 2. Features of Scala (from teacher PPT)

1. **Pure OOP & Functional:** Every value is an object, every operation is a method call, and every function is a value.
2. **Type Inference:** You do not have to write data types explicitly when the compiler can deduce them.
3. **Immutability:** Encourages `val` (read-only) and immutable collections, which makes parallel/cluster programming safer.
4. **Singleton Object:** Scala has **no `static` keyword**; instead it uses `object Name { ... }`, which defines a class with exactly one instance.
5. **Lazy Computation:** Using `lazy val`, an expression is evaluated only the first time it is actually needed.
6. **Case Classes & Pattern Matching:** `case class` defines lightweight immutable data models; `match { case ... => }` matches values, types, or tuples cleanly.
7. **Higher-Order Functions:** Functions can accept other functions as arguments or return functions.
8. **String Interpolation:** Embed variables and expressions inside strings using `s"..."`, `f"..."`, and `raw"..."`.
9. **Concurrency Control:** Supports actor-based concurrency (e.g., **Akka** framework) and `Future` for asynchronous tasks.
10. **Traits & Rich Collection Library:** Traits allow reusable behavior (similar to Java interfaces with implementations); collections come in both **immutable** and **mutable** packages.

### Quick Examples of Key Features
```scala
// 1. Singleton Object (no 'static' keyword needed)
object Calculator {
  def add(a: Int, b: Int): Int = a + b
}
println(Calculator.add(10, 20))   // Output: 30

// 2. Lazy Computation (evaluated only when accessed)
lazy val x = {
  println("Calculating...")
  100
}
println("Before using x")
println(x)                        // Prints "Calculating..." then "100"

// 3. Case Class + Pattern Matching
case class Student(name: String, marks: Double)
val s1 = Student("Rahul", 85.5)
s1 match {
  case Student(n, m) => println(s"$n scored $m")
}
// Output: Rahul scored 85.5
```

---

## 3. Variables (`val` vs `var`) & Type Inference

### 3.1 Variable Declaration
- **Syntax:** `keyword variableName: DataType = initialValue`
- **With type inference:** `keyword variableName = initialValue`

| Keyword | Type | Can Reassign? | When to Use |
| :--- | :--- | :--- | :--- |
| **`val`** | Immutable | **No** (compile error) | Default choice — safe in Spark/concurrency |
| **`var`** | Mutable | **Yes** | Only when value genuinely needs updating |

```scala
val message: String = "hello world"
// message = "new message"   // ERROR: reassignment to val

var msg: String = "hello"
msg = "hi"                   // OK!
println(msg)                 // Output: hi
```

### 3.2 Type Inference
1. **Definition:** Scala's ability to automatically determine a variable's data type or a function's return type from the value/last expression.
2. **Why do we need it?** Removes clutter while keeping strong compile-time type safety (unlike dynamically typed Python).
3. **Example:**
   ```scala
   val age = 25          // Compiler infers Int
   val name = "Deepak"   // Compiler infers String
   val marks = 89.5      // Compiler infers Double
   val passed = true     // Compiler infers Boolean
   val nums = List(1, 2, 3) // Compiler infers List[Int]

   // Explicit types are still allowed
   val explicitAge: Int = 25
   ```
4. **Exam answer:** Type inference lets the Scala compiler deduce variable and return types automatically at compile time, reducing verbosity while preserving static type safety.

---

## 4. Basic Data Types, Type Hierarchy & Literals

### 4.1 Scala Type Hierarchy Diagram **[based on teacher PPT slides 31–38]**

```mermaid
flowchart TB
    ANY["Any (Supertype of everything: equals, hashCode, toString)"]
    ANYVAL["AnyVal (Value Types - store value directly)"]
    ANYREF["AnyRef (Reference Types - store memory address)"]
    VALS["Double, Float, Long, Int, Short, Byte, Char, Boolean, Unit"]
    REFS["String, List, Array, Map, User Classes"]
    NULL["Null (subtype of all AnyRef)"]
    NOTHING["Nothing (subtype of everything)"]

    ANY --> ANYVAL
    ANY --> ANYREF
    ANYVAL --> VALS
    ANYREF --> REFS
    REFS --> NULL
    VALS --> NOTHING
    NULL --> NOTHING
```

**Value Type vs. Reference Type (teacher's paper analogy):**
- **Value Type (`AnyVal`):** Writing your name directly on paper — the variable holds the **actual value**.
- **Reference Type (`AnyRef`):** Writing your house address on paper — the variable holds the **memory address** pointing to the object.

### 4.2 Nine Value Types in Scala

| Data Type | Description | Example |
| :--- | :--- | :--- |
| `Byte` | 8-bit signed integer | `val b: Byte = 0xa` |
| `Short` | 16-bit signed integer | `val s: Short = 1` |
| `Int` | 32-bit signed integer (default integer) | `val i: Int = 275` |
| `Long` | 64-bit signed integer (suffix `L`) | `val l: Long = 2750000L` |
| `Float` | 32-bit decimal (suffix `f`/`F`) | `val f: Float = 2.75f` |
| `Double` | 64-bit decimal (default decimal) | `val d: Double = 2.75` |
| `Char` | Single 16-bit Unicode character (single quotes) | `val c: Char = 'a'` |
| `Boolean` | `true` or `false` | `val flag: Boolean = true` |
| `Unit` | Represents "no meaningful value" (like `void`) | `val u: Unit = ()` |

### 4.3 Type Casting (Implicit Widening)
Scala automatically converts smaller numeric types into larger ones in this order:
`Byte → Short → Int → Long → Float → Double`, and `Char → Int`.

```scala
val oldChar: Char = 'A'
val charCode: Int = oldChar       // 65 (OK: Char -> Int)

val oldLong: Long = 92637128L
val newFloat: Float = oldLong     // OK: Long -> Float
// val backToLong: Long = newFloat // ERROR: Float -> Long not automatic!
val safeLong: Long = newFloat.toLong // Explicit conversion using .toLong
```

### 4.4 Literals Used in Scala

| Literal Type | Meaning | Example |
| :--- | :--- | :--- |
| **Integer Literal** | Decimal or hexadecimal whole number | `val dec = 245`, `val hex = 0x0F5`, `val id = 1L` |
| **Floating-Point Literal** | Decimal number (`Float` with `F`, `Double` default) | `val pi = 3.14F`, `val big = 1.2345e4` |
| **Character Literal** | Single character in single quotes | `val ch: Char = 'A'` |
| **String Literal** | Sequence of characters in double quotes | `val str: String = "Hello"` |
| **Boolean Literal** | Logical truth values | `val ok: Boolean = true` |

---

## 5. Printing, User Input, Control Flow & Operators

### 5.1 Printing Methods & Paste Mode
```scala
print("Hello ")                    // Same line (no newline)
println("World")                   // Adds newline after printing
printf("Score=%d, Avg=%.2f\n", 90, 88.456) // Formatted output

// In spark-shell / scala REPL for multi-line code:
// :paste     (enter paste mode)
// Ctrl + D   (execute pasted block)
```

### 5.2 Reading Input from User (`scala.io.StdIn`)
```scala
import scala.io.StdIn._
print("Enter name: ")
val name = readLine()
print("Enter age: ")
val age = readInt()
print("Enter percentage: ")
val pct = readDouble()
println(s"Name: $name, Age: $age, Percentage: $pct")
```

### 5.3 Operators and Methods
In Scala, **every operator is actually a method call** on an object:
`x + y` is identical to `x.+(y)`!

| Category | Operators | Example (`a = 10, b = 7`) | Result |
| :--- | :--- | :--- | :--- |
| **Arithmetic** | `+`, `-`, `*`, `/`, `%` *(use `math.pow` for exponent)* | `a + b`, `a / b`, `a % b` | `17`, `1`, `3` |
| **Relational** | `==`, `!=`, `>`, `<`, `>=`, `<=` | `a > b`, `a == b` | `true`, `false` |
| **Logical** | `&&` (AND), `\|\|` (OR), `!` (NOT) | `(a > 5) && (b < 10)` | `true` |
| **Assignment** | `=`, `+=`, `-=`, `*=`, `/=`, `%=` *(for `var` only)* | `var x = 10; x += 7` | `17` |
| **Bitwise** | `&`, `\|`, `^`, `~`, `<<`, `>>`, `>>>` | `12 & 5` (`1100 & 0101`) | `4` |

### 5.4 Two Ways to Call Methods
1. **Dot notation:** `objectName.methodName(argument)`
2. **Infix (operator) notation** (for single-argument methods): `objectName methodName argument`
```scala
val s = "hello world"
println(s.indexOf('w'))    // 6 (dot notation)
println(s indexOf 'w')     // 6 (infix notation)
```

### 5.5 Strings, Interpolation & Regex
```scala
// 1. String interpolation: s, f, raw
val student = "Sam"
val pi = 3.14159F
println(s"Hello $student, 3+4=${3+4}")        // Hello Sam, 3+4=7
println(f"Pi is $pi%.2f")                     // Pi is 3.14
println(raw"Line1\nLine2")                    // Line1\nLine2 (no newline!)

// 2. Splitting and comparing
val parts = "Java,Scala,Spark".split(",")     // Array("Java", "Scala", "Spark")
println("ABC".equals("abc"))                  // false
println("ABC".equalsIgnoreCase("abc"))        // true
println("abc".compareTo("abd"))               // negative (< 0)

// 3. Regular expressions (.r)
val digits = "[1-5]+".r
digits.findAllIn("12 67 93 48 51").foreach(println) // 12, 4, 51
println("8201530".replaceAll("[01]", "x"))          // 82xx53x
```

### 5.6 Control Flow: `if-else` and `match-case`
```scala
// if-else is an expression (it returns a value!)
val marks = 72
val status = if (marks >= 40) "Pass" else "Fail"
println(status) // Pass

// match-case with guard (from Why Long.docx)
val grade = marks match {
  case m if m >= 90 => "A+"
  case m if m >= 80 => "A"
  case m if m >= 70 => "B"
  case _            => "C"
}
println(grade) // B
```

---

## 6. Mutable vs. Immutable Collections

### 6.1 Concept & Comparison Table

1. **Immutable Collections (`scala.collection.immutable`, default):** Cannot be modified after creation. Every "update" returns a **new** collection and leaves the old one untouched. Safe for Spark and parallel threads.
2. **Mutable Collections (`scala.collection.mutable`, must import):** Can be updated, added to, or deleted **in place** without creating a new collection.

| Feature | Immutable Collection | Mutable Collection |
| :--- | :--- | :--- |
| **Package** | `scala.collection.immutable` (default) | `scala.collection.mutable` (explicit import) |
| **Modifiable in place?** | **No** — returns a new collection | **Yes** — changes original collection |
| **Thread / Spark Safety** | Very safe (no accidental overwrite) | Risky in parallel code |
| **Examples** | `List`, `Vector`, `Set`, `Map`, `Stream`/`LazyList` | `Array` (elements mutable, fixed size), `ArrayBuffer`, `mutable.Map`, `mutable.Set` |

### 6.2 Top-Level Categories: `Seq`, `Set`, and `Map`

```mermaid
flowchart TB
    COLL["Scala Collections"]
    SEQ["Seq (Ordered, indexed from 0)"]
    SET["Set (Unique elements, no duplicates)"]
    MAP["Map (Key-Value pairs, unique keys)"]
    LIN["LinearSeq: List, Stream / LazyList"]
    IDX["IndexedSeq: Vector, Array, ArrayBuffer"]

    COLL --> SEQ
    COLL --> SET
    COLL --> MAP
    SEQ --> LIN
    SEQ --> IDX
```

**How `apply()` differs across them (from teacher PPT):**
- `Seq(2, 4, 6).apply(1)` → `4` (argument is an **index**, returns element)
- `Set("apple", "banana").apply("apple")` → `true` (argument is an **element**, returns Boolean)
- `Map("a" -> 97, "b" -> 98).apply("b")` → `98` (argument is a **key**, returns value)

---

### 6.3 Lists, Arrays, ArrayBuffers, Vectors, Maps & Streams

#### A. `Array` and `ArrayBuffer` (Mutable)
```scala
// Array: fixed length, elements can change
val arr = Array("CS", "IT", "EC")
arr(1) = "AI"                           // Updates element in place
val nums = Array.range(0, 5)            // Array(0, 1, 2, 3, 4)
val repeated = Array.fill(3)("Spark")   // Array("Spark", "Spark", "Spark")

// ArrayBuffer: resizable mutable sequence
import scala.collection.mutable.ArrayBuffer
val buf = ArrayBuffer[String]("Spark", "Hadoop")
buf += "Kafka"                          // Add element
buf -= "Hadoop"                         // Remove by value
buf.remove(0)                           // Remove by index
println(buf)                            // ArrayBuffer(Kafka)
```

#### B. `List` (Immutable Linked List)
1. **What it does:** Stores an ordered sequence of elements that **cannot** be modified in place.
2. **Basic creation & operations:**
   ```scala
   val fruits = List("orange", "banana", "apple")
   val rangeList = List.range(1, 6)          // List(1, 2, 3, 4, 5)
   val filled = List.fill(3)("ABC")          // List("ABC", "ABC", "ABC")

   // Cons operator (::) and Nil (empty list)
   val letters = "a" :: "b" :: "c" :: Nil    // List("a", "b", "c")
   val prepended = "z" :: letters            // List("z", "a", "b", "c")
   val appended = letters :+ "d"             // List("a", "b", "c", "d")
   val combined = letters ::: List("x", "y") // List("a", "b", "c", "x", "y")

   println(letters.head)                     // "a" (first element)
   println(letters.tail)                     // List("b", "c") (all except first)
   ```
3. **Real-life use case:** Holding an immutable list of course IDs or student names in a Spark driver before calling `sc.parallelize()`.

#### C. `Vector` (Immutable Indexed Sequence)
Better than `List` when you frequently look up elements by index (`vector(i)`):
```scala
val v1 = Vector("a", "b", "c")
val v2 = v1 :+ "d"                   // Append -> Vector("a", "b", "c", "d")
val v3 = "z" +: v2                   // Prepend -> Vector("z", "a", "b", "c", "d")
val v4 = v3 ++ Vector("e", "f")      // Concatenate
println(v4(2))                       // "b"
```

#### D. `Map` (Key-Value Pairs)
1. **What it does:** Stores `(key -> value)` pairs where every **key is unique**. Immutable by default.
2. **Basic syntax & example:**
   ```scala
   // Immutable Map
   val deptMap = Map("CS" -> "Computer Science", "IT" -> "Information Tech")
   println(deptMap("CS"))                            // Computer Science
   println(deptMap.getOrElse("ME", "Unknown Dept"))  // Unknown Dept (safe lookup)
   val deptMap2 = deptMap + ("EC" -> "Electronics")  // Returns NEW Map

   // Mutable Map
   import scala.collection.mutable
   val scores = mutable.Map("Alice" -> 85, "Bob" -> 90)
   scores("Charlie") = 95                            // Adds/updates in place
   scores("Alice") = 88
   println(scores)
   ```
3. **Expected output:**
   ```text
   Computer Science
   Unknown Dept
   Map(Bob -> 90, Charlie -> 95, Alice -> 88)
   ```
4. **Real-life use case:** Mapping department codes (`"101" -> "Engineering"`) or product IDs to prices for fast lookup.

#### E. `Stream` (Scala 2.12) vs. `LazyList` (Scala 2.13+)
1. **Definition:** A lazy immutable sequence that computes elements **only when needed**, instead of allocating everything in memory at once.
2. **Why do we need it?** Creating `List.range(1, 100000000)` crashes memory (OutOfMemoryError). A `Stream` can even represent an **infinite** sequence safely!
3. **Scala version note (IMPORTANT):**
   - **Scala 2.12 (your Docker container!):** Use **`Stream`** with `#::` and `Stream.empty`. The **head** is evaluated immediately; the tail is lazy.
   - **Scala 2.13+:** `Stream` was replaced by **`LazyList`** with `#::` and `LazyList.empty` (both head and tail are lazy).
4. **Working example (Scala 2.12 compatible):**
   ```scala
   // Finite Stream
   val s = 1 #:: 2 #:: 3 #:: Stream.empty
   println(s.take(2).toList)      // Output: List(1, 2)

   // Infinite Fibonacci Stream (safe because it is lazy!)
   def fib(a: BigInt, b: BigInt): Stream[BigInt] = a #:: fib(b, a + b)
   val first8 = fib(0, 1).take(8).toList
   println(first8)                // Output: List(0, 1, 1, 2, 3, 5, 8, 13)
   ```
5. **Real-life use case:** Processing huge sequences or live log streams one record at a time without loading all records into memory.

#### F. Essential Collection Methods (`foreach`, `map`, `filter`)
```scala
val marks = List(45, 78, 32, 90, 66)
marks.foreach(println)                    // Prints each mark on a new line
val curved = marks.map(m => m + 5)        // List(50, 83, 37, 95, 71)
val passed = marks.filter(_ >= 40)        // List(45, 78, 90, 66)
```

---

## 7. Functions in Scala

### 7.1 User-Defined Functions (`def`)
- **Syntax:** `def functionName(param1: Type1, param2: Type2): ReturnType = { body }`
- The **last expression** in the body is automatically returned (`return` keyword is optional).
- Functions that return nothing have return type **`Unit`**.

```scala
// With parameters and return type
def sum(a: Int, b: Int): Int = {
  a + b
}

// Procedure returning Unit (prints only)
def greet(name: String): Unit = {
  println(s"Hello, $name!")
}

// Calling a function inside another function
def square(x: Double): Double = x * x
def squareSum(x: Double, y: Double): Double = square(x) + square(y)

println(sum(10, 20))          // 30
greet("Aarav")                // Hello, Aarav!
println(squareSum(2, 5))      // 29.0
```

### 7.2 Higher-Order Functions & Anonymous (Lambda) Functions
1. **Definition:** A **higher-order function** either takes another function as a parameter or returns a function. An **anonymous (lambda) function** is a quick unnamed function written with `=>`.
2. **Example:**
   ```scala
   // f: Int => Int means "a function taking an Int and returning an Int"
   def calculate(x: Int, f: Int => Int): Int = f(x)

   val doubled = calculate(5, n => n * 2)   // lambda passed directly
   println(doubled)                         // Output: 10
   ```
3. **Why important for Spark?** `rdd.map(...)`, `rdd.filter(...)`, and `rdd.reduce(...)` are all **higher-order functions**!

### 7.3 Recursive Functions
A function that calls itself with a **base case** to stop:
```scala
def factorial(n: Int): Int = {
  if (n <= 1) 1
  else n * factorial(n - 1)
}
println(factorial(4))   // Output: 24
```

### 7.4 Call-by-Value vs. Call-by-Name **[Additional Clarification — slides 198–199 in teacher PPT are blank headings]**

| Feature | Call-by-Value (`x: Int`) | Call-by-Name (`x: => Int`) |
| :--- | :--- | :--- |
| **Syntax** | `def f(x: Int)` | `def f(x: => Int)` |
| **When argument is evaluated** | **Once, before** the function body runs | **Every time** `x` is used inside the function body |
| **If argument is never used inside function** | Still evaluated | **Never evaluated** (lazy) |

```scala
def noisy(): Int = {
  println("Evaluating noisy()...")
  10
}

def byValue(x: Int): Int = x + x        // Evaluates noisy() ONCE
def byName(x: => Int): Int = x + x      // Evaluates noisy() TWICE

println("By Value: " + byValue(noisy()))
// Prints "Evaluating noisy()..." ONCE, then "By Value: 20"

println("By Name: " + byName(noisy()))
// Prints "Evaluating noisy()..." TWICE, then "By Name: 20"
```

---

## 8. Important Practical Programs

### Program 1: Student Age Category & Greeting (from teacher PPT)
**Problem Statement:** Accept a student's name and age (or hardcode for non-interactive run) and print their age category using string interpolation.

```scala
import scala.io.StdIn.{readLine, readInt}

print("Enter name: ")
val name = readLine()
print("Enter age: ")
val age = readInt()

if (age < 13) {
  println(s"$name, you are a child.")
} else if (age <= 19) {
  println(s"$name, you are a teenager.")
} else if (age <= 59) {
  println(s"$name, you are an adult.")
} else {
  println(s"$name, you are a senior.")
}
```
**Run in `spark-shell`:** `docker exec -it big-data-dev spark-shell`, type `:paste`, paste code, press `Ctrl+D`.
**Sample Output:** `Enter name: Aarav` / `Enter age: 21` → `Aarav, you are an adult.`

---

### Program 2: Check Sign, Even/Odd, Leap Year & Max of Three (from teacher PPT)
```scala
def checkSign(num: Int): String = {
  if (num > 0) "Positive"
  else if (num < 0) "Negative"
  else "Zero"
}

def checkEvenOdd(num: Int): String = if (num % 2 == 0) "Even" else "Odd"

def isLeapYear(year: Int): Boolean =
  (year % 4 == 0 && year % 100 != 0) || (year % 400 == 0)

def maxOfThree(a: Int, b: Int, c: Int): Int = {
  if (a >= b && a >= c) a
  else if (b >= a && b >= c) b
  else c
}

println(checkSign(-5))            // Negative
println(checkEvenOdd(8))          // Even
println(isLeapYear(2024))         // true
println(maxOfThree(10, 25, 18))   // 25
```
**Execution Command:** Run inside `spark-shell` using `:paste`.

---

### Program 3: Complete Scala Lab Demo (Collections, Maps, HOF, Streams)
**Execution Command (already inside your `big-data-lab`!):**
```bash
docker exec -it big-data-dev sbt "runMain com.bigdata.lab.unit2.Unit2_ScalaBasics"
```
**Expected Output (summary):** Prints data types, `val` vs `var`, type inference, `x.+(y)` method notation, higher-order function `applyOperation`, immutable `List` (`map`/`filter`) and `Map`, mutable `ArrayBuffer` and `mutable.Map`, and the first 10 Fibonacci numbers computed via `Stream`.

---

## 9. Important Viva Questions (Short Q&A)

1. **Q: What does SCALA stand for and who created it?**
   **A:** Scalable Language, created by Martin Odersky (first released on the JVM in 2004).
2. **Q: Why is Scala used for Apache Spark?**
   **A:** Spark is written in Scala, offering direct access to APIs, concise code, JVM performance, immutability, and functional methods like `map`/`filter`.
3. **Q: What is the difference between `val` and `var`?**
   **A:** `val` creates an immutable variable (cannot be reassigned); `var` creates a mutable variable (can be reassigned).
4. **Q: What is type inference?**
   **A:** The compiler automatically detects a variable's or return value's type without explicitly writing it.
5. **Q: Does Scala have primitive types like Java's `int`?**
   **A:** Conceptually no — in Scala everything is an object (`Int`, `Double`, etc. extend `AnyVal`).
6. **Q: What is the supertype of all types in Scala?**
   **A:** `Any` (with two main subclasses: `AnyVal` for value types and `AnyRef` for reference types).
7. **Q: What does `Unit` mean in Scala?**
   **A:** Similar to `void` in Java/C — indicates a function returns no meaningful value (`()`).
8. **Q: What is a singleton object?**
   **A:** Declared with `object` instead of `class`; Scala's replacement for `static` members, having only one instance.
9. **Q: What is the difference between `List` and `ArrayBuffer`?**
   **A:** `List` is immutable (fixed, creating a new list on updates); `ArrayBuffer` is mutable and resizable.
10. **Q: What are `::`, `Nil`, and `:::` in Scala Lists?**
    **A:** `::` (cons) prepends an element to a list; `Nil` is an empty list; `:::` concatenates two lists.
11. **Q: How does `s"..."` differ from `raw"..."`?**
    **A:** `s"..."` interprets escape sequences like `\n`; `raw"..."` prints them literally without interpreting escapes.
12. **Q: What is the difference between `Stream` and `LazyList`?**
    **A:** `Stream` (Scala 2.12) evaluates its head immediately and tail lazily; `LazyList` (Scala 2.13+) evaluates both head and tail lazily.
13. **Q: What is a higher-order function?**
    **A:** A function that takes another function as an argument or returns a function.
14. **Q: What is the difference between Call-by-Value and Call-by-Name?**
    **A:** Call-by-Value (`x: Int`) evaluates the argument once before calling the function; Call-by-Name (`x: => Int`) re-evaluates it each time it is used.
15. **Q: What command enables multi-line input in `spark-shell`?**
    **A:** `:paste` to start, and `Ctrl+D` to finish and run.

---

## 10. Likely Theory Questions (with Exam-Ready Answers)

### 2-Mark Questions
1. **Explain `val` vs `var` with an example.**
   `val x = 10` is immutable (`x = 20` causes an error). `var y = 10` is mutable (`y = 20` is allowed).
2. **What is string interpolation? Name its three types.**
   Embedding variables/expressions directly into string literals. The three interpolators are `s` (variable substitution), `f` (printf-style formatting), and `raw` (ignores escape sequences).
3. **Define `case class` in Scala.**
   A lightweight immutable class used for modeling data; it automatically supports pattern matching and object creation without the `new` keyword.
4. **What is a `Stream` in Scala?**
   A lazy immutable sequence (`#::`, `Stream.empty`) whose elements are computed on demand, allowing huge or infinite sequences without filling RAM.

### 5-Mark Questions
1. **Explain the Scala Type Hierarchy with a diagram.**
   Draw the Mermaid hierarchy from Section 4.1 (`Any` → `AnyVal` / `AnyRef`, down to `Null` and `Nothing`). Explain Value Types vs Reference Types using the paper analogy and list at least 6 value types.
2. **Compare Mutable and Immutable Collections in Scala.**
   Use Section 6.1 table and show brief code examples for `List` (immutable), `Map` (immutable), `ArrayBuffer` (mutable), and `mutable.Map` (mutable).
3. **Explain Scala Functions: User-Defined, Anonymous, Higher-Order, and Recursive with examples.**
   Present concise code snippets for each from Section 7.
4. **Explain String operations and Pattern Matching in Scala with examples.**
   Cover `s`/`f`/`raw` interpolation, `split()`, `equals()`/`equalsIgnoreCase()`, regex `.r`, and `match { case ... => }` with guards.

### 10-Mark Questions
1. **Explain the key features of Scala and why it is preferred for Apache Spark.**
   Cover: Martin Odersky/JVM history, all 10 features from Section 2 (Pure OOP+FP, Type Inference, Immutability, Singleton Object, Lazy Computation, Case Classes & Pattern Matching, Higher-Order Functions, String Interpolation, Concurrency/Akka, Rich Collections) with small code examples for each, and tie back to Spark's distributed model.
2. **Describe Lists, Maps, Vectors, Arrays, ArrayBuffers, and Streams in Scala with syntax and working examples.**
   Explain `Seq`, `Set`, `Map` categories and `apply()` differences, then give syntax, code, and expected output for each collection type (highlighting Scala 2.12 `Stream` vs Scala 2.13 `LazyList`).
