---
excalidraw-plugin: parsed
tags:
  - excalidraw
---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'



# nsmm

Excellent clarification. Here is a complete set of **expert-level notes on the Java Stream API (`java.util.stream`)**—a deep dive that covers not just *how* to use streams but *how they work under the hood*, the full taxonomy of operations, and the principles that separate expert usage from naive usage.

---

# Java Stream API: The Complete Expert Guide

## 1. What Is a Stream? The Conceptual Foundation

A **Stream** in Java is *not* a data structure. It is a **declarative, functional abstraction for processing sequences of data elements**. Think of it as a conveyor belt in a factory: raw materials (the data source) enter at one end, pass through a series of machines (intermediate operations), and finished products (the result) emerge at the other end. The stream itself is not a container that holds data; it is a *pipeline* that describes a computation to be performed on data that lives elsewhere—typically in a collection, an array, or an I/O source.

**The key philosophical shift from pre-Java-8 programming:**

| Imperative Style (Pre-Streams) | Declarative Style (Streams) |
|--------------------------------|----------------------------|
| *How* to do it: loop, accumulate, mutate | *What* you want: filter, transform, collect |
| External iteration (you control the loop) | Internal iteration (the library controls the loop) |
| Mutable state, accidental complexity | Immutability, functional purity |
| Sequential by default; parallelism is a rewrite | `.parallelStream()` is a one-word change |

A stream pipeline consists of three parts:
1.  **A source** – a collection, array, generator function, or I/O channel.
2.  **Zero or more intermediate operations** – `filter`, `map`, `sorted`, etc. These are *lazy*; they merely set up the pipeline without processing data.
3.  **A single terminal operation** – `collect`, `forEach`, `reduce`, `count`, etc. This triggers the execution of the entire pipeline.

---

## 2. How Streams Handle Everything: The Execution Model

Understanding *how* streams execute is what separates developers who write correct, performant stream code from those who write accidental complexity.

### 2.1 Laziness: The Core Principle

**Intermediate operations are lazy.** When you write:

```java
list.stream()
    .filter(x -> x > 10)
    .map(x -> x * 2)
    .limit(5)
```

…nothing happens yet. The pipeline is merely *assembled*. Only when a terminal operation is invoked does the stream begin pulling elements from the source.

This laziness enables two critical optimizations:

1.  **Short‑circuiting**. Operations like `limit(5)`, `findFirst()`, `anyMatch()` can terminate early. The stream doesn't process element 6 if you only asked for 5 results. This is impossible to achieve cleanly with a traditional for‑loop without manual break logic.

2.  **Loop fusion**. Instead of performing three separate passes over the data (one for `filter`, one for `map`, one for `limit`), the stream fuses them into a single traversal. Each element is pulled from the source, pushed through the entire pipeline, and the next element is processed only if needed. This minimizes intermediate data structures and improves cache locality.

### 2.2 The `Spliterator` and Fork/Join Backbone

The `stream()` method on a `Collection` does not directly pull elements. It relies on a `Spliterator` (split + iterator)—an object that can iterate over elements and, crucially, *split itself into sub‑spliterators* to support parallel decomposition.

When you call `parallelStream()`, the `Spliterator` divides the data source into chunks (using a fork/join pool behind the scenes), and each chunk is processed independently through the pipeline. The results are merged at the terminal operation. This is transparent to the pipeline logic but relies on the data source being efficiently splittable (an `ArrayList` splits beautifully; a `LinkedList` does not).

### 2.3 Stateless vs. Stateful Operations

This distinction directly impacts performance and memory:

| Type | Definition | Examples |
|------|------------|----------|
| **Stateless** | Each element can be processed independently; no knowledge of other elements is needed. | `filter`, `map`, `flatMap`, `peek` |
| **Stateful** | Processing an element requires information about previously processed elements. | `distinct`, `sorted`, `limit`, `skip` |

Stateful operations are **more expensive** and can become **bottlenecks in parallel streams** because they require coordination (e.g., `distinct` must maintain a `HashSet` of all previously seen elements; `sorted` must buffer the entire stream before emitting any output). While short‑circuiting stateful operations like `limit()` are efficient, unbounded stateful operations on large or infinite streams must be used with caution.

---

## 3. Stream Creation: All the Ways to Obtain a Stream

The `stream()` method on `Collection` is the most common source, but Java provides a rich taxonomy of stream sources.

### 3.1 From Collections

```java
List<String> list = Arrays.asList("a", "b", "c");
Stream<String> s1 = list.stream();          // sequential (default)
Stream<String> s2 = list.parallelStream();  // parallel; uses common ForkJoinPool

// Specialized numeric streams (avoid boxing overhead)
IntStream intStream = IntStream.of(1, 2, 3);
DoubleStream doubleStream = DoubleStream.of(1.0, 2.0, 3.0);
LongStream longStream = LongStream.range(1, 100); // 1..99
```

### 3.2 From Arrays

```java
String[] arr = {"x", "y", "z"};
Stream<String> s = Arrays.stream(arr);

// Primitive arrays return numeric streams directly
int[] nums = {1, 2, 3};
IntStream ints = Arrays.stream(nums);
```

### 3.3 From Values, Ranges, and Generators

```java
// Static factory
Stream<String> s = Stream.of("a", "b", "c");

// Numeric ranges (more efficient than boxing ints to Integers)
IntStream.range(0, 100);          // 0..99  (exclusive upper bound)
IntStream.rangeClosed(1, 100);    // 1..100 (inclusive)

// Infinite streams (generate lazily)
Stream<Double> randoms = Stream.generate(Math::random);
Stream<Integer> sequence = Stream.iterate(0, n -> n + 1);

// Java 9+: iterate with predicate (finite stream)
Stream<Integer> finite = Stream.iterate(0, n -> n < 100, n -> n + 1);
```

### 3.4 From Files and I/O

```java
// Lines of a file (try-with-resources ensures closure)
try (Stream<String> lines = Files.lines(Path.of("data.txt"))) {
    lines.filter(line -> !line.isEmpty()).forEach(System.out::println);
}

// Directory walking
Stream<Path> files = Files.list(Path.of("."));

// BufferedReader
BufferedReader reader = ...;
Stream<String> lines = reader.lines();
```

### 3.5 From a Builder

```java
Stream<String> s = Stream.<String>builder()
    .add("one")
    .add("two")
    .add("three")
    .build();
```

---

## 4. Intermediate Operations: The Transformation Toolkit

Intermediate operations return a new `Stream` and are **lazy**. They do not begin processing until a terminal operation is invoked.

### 4.1 Filtering and Slicing

| Operation | Purpose | Key Behavior |
|-----------|---------|--------------|
| `filter(Predicate)` | Retain elements that match | Stateless, can reduce stream size |
| `distinct()` | Remove duplicates via `equals()` | Stateful; uses `HashSet` internally |
| `limit(long n)` | Truncate to first n elements | Stateful, short‑circuiting; extremely efficient |
| `skip(long n)` | Discard first n elements | Stateful; must process skipped elements |
| `takeWhile(Predicate)` (Java 9+) | Take elements while predicate true; stop at first false | Short‑circuiting; works well on ordered streams |
| `dropWhile(Predicate)` (Java 9+) | Drop elements while predicate true; emit rest | Must buffer until first false match |

**Example:**
```java
names.stream()
    .filter(name -> name.startsWith("A"))
    .distinct()
    .limit(10)
    .forEach(System.out::println);
```

### 4.2 Mapping (Transformation)

| Operation | Purpose | Key Behavior |
|-----------|---------|--------------|
| `map(Function)` | Transform each element of type T to type R | One-to-one; stateless |
| `flatMap(Function<Stream<R>>)` | Transform each element to a stream, then flatten | One-to-many; merges sub‑streams |
| `mapToInt`, `mapToDouble`, `mapToLong` | Map to primitive stream, avoiding boxing | Essential for numeric calculations |

**`flatMap` is the most underused and misunderstood operation.** It accepts a function that returns a `Stream` for each element, and then concatenates all those streams into a single output stream. It is the canonical way to handle nested structures:

```java
// Example: get all unique characters across all words
List<String> words = Arrays.asList("hello", "world");
List<String> chars = words.stream()
    .flatMap(word -> Arrays.stream(word.split("")))
    .distinct()
    .collect(Collectors.toList());  // [h, e, l, o, w, r, d]
```

### 4.3 Sorting

```java
stream.sorted();                           // natural order
stream.sorted(Comparator.reverseOrder());  // custom comparator
```
`sorted()` is **stateful** and requires buffering the entire stream before emitting any elements. For very large streams, this is a significant memory cost.

### 4.4 Peeking (Debugging)

```java
stream.peek(System.out::println)  // prints each element as it passes through
     .filter(...)
```
`peek` is primarily for debugging. **Do not use `peek` for mutating state**—it is a side‑effect in a functional pipeline and breaks the contract of stateless operations, leading to unpredictable behavior in parallel streams.

---

## 5. Terminal Operations: Triggering the Pipeline

Terminal operations are **eager**: they execute the pipeline and produce a result or a side-effect. After a terminal operation, the stream is consumed and cannot be reused.

### 5.1 Reduction and Aggregation

| Operation | Purpose | Returns |
|-----------|---------|---------|
| `reduce(BinaryOperator)` | Combine elements into a single value | `Optional<T>` |
| `reduce(identity, BinaryOperator)` | Combine with an initial value | `T` |
| `count()` | Count elements | `long` |
| `min(Comparator)` | Minimum element | `Optional<T>` |
| `max(Comparator)` | Maximum element | `Optional<T>` |

**`reduce` example:**
```java
Optional<Integer> sum = numbers.stream().reduce((a, b) -> a + b);
// Equivalent: .reduce(0, Integer::sum)
```

### 5.2 Searching and Matching (Short‑Circuiting)

| Operation | Purpose |
|-----------|---------|
| `anyMatch(Predicate)` | True if any element matches |
| `allMatch(Predicate)` | True if all elements match |
| `noneMatch(Predicate)` | True if no element matches |
| `findFirst()` | First element (respects encounter order) |
| `findAny()` | Any element (optimized for parallel streams) |

All are **short‑circuiting**, making them efficient for large or infinite streams.

### 5.3 Iteration

```java
stream.forEach(System.out::println);            // sequential (respects order)
stream.forEachOrdered(System.out::println);     // parallel-safe ordering
```
**Important:** `forEach` on a parallel stream may not respect encounter order. Use `forEachOrdered` if order matters.

### 5.4 Collecting: The Most Powerful Terminal Operation

`collect()` transforms the stream into a concrete result—a `List`, `Set`, `Map`, or anything you define—via a `Collector`. The `Collectors` utility class provides dozens of pre‑built collectors.

**Core collectors:**
```java
// To collections
List<String> list = stream.collect(Collectors.toList());
Set<String> set = stream.collect(Collectors.toSet());

// To maps (requires key and value mappers)
Map<String, Integer> map = people.stream()
    .collect(Collectors.toMap(Person::getName, Person::getAge));

// Joining
String joined = stream.collect(Collectors.joining(", "));

// Grouping (creates Map<Key, List<Value>>)
Map<String, List<Person>> byCity = people.stream()
    .collect(Collectors.groupingBy(Person::getCity));

// Partitioning (creates Map<Boolean, List<Value>>)
Map<Boolean, List<Integer>> evenOdd = numbers.stream()
    .collect(Collectors.partitioningBy(n -> n % 2 == 0));

// Summarizing (count, sum, min, average, max in one pass)
IntSummaryStatistics stats = numbers.stream()
    .collect(Collectors.summarizingInt(Integer::intValue));
```

**Advanced: downstream collectors**
```java
// Group by city, then count members per city
Map<String, Long> cityCount = people.stream()
    .collect(Collectors.groupingBy(
        Person::getCity,
        Collectors.counting()
    ));

// Group by city, then collect only names
Map<String, List<String>> namesByCity = people.stream()
    .collect(Collectors.groupingBy(
        Person::getCity,
        Collectors.mapping(Person::getName, Collectors.toList())
    ));
```

### 5.5 Custom Collectors

When the built‑in `Collectors` aren't sufficient, you can implement the `Collector` interface directly, or use the generic `Collector.of()` method. This requires supplying:
- **Supplier:** creates the mutable result container.
- **Accumulator:** folds each element into the container.
- **Combiner:** merges two containers (for parallel execution).
- (Optional) **Finisher:** transforms the container into the final result.

```java
Collector<Integer, int[], int[]> toArrayCollector = Collector.of(
    () -> new int[0],
    (arr, val) -> { /* append logic */ },
    (arr1, arr2) -> { /* merge logic */ },
    Collector.Characteristics.IDENTITY_FINISH
);
```

---

## 6. Parallel Streams: Power and Peril

Parallel streams use the `ForkJoinPool.commonPool()` (default size = number of CPU cores - 1) and require no code changes beyond calling `.parallelStream()` or `.parallel()`:

```java
int sum = numbers.parallelStream()
    .filter(n -> n > 0)
    .mapToInt(Integer::intValue)
    .sum();
```

**The critical prerequisites for safe and efficient parallelism:**

1.  **Stateless operations.** Avoid stateful lambdas (mutating external variables, using `peek` for mutation). Use `ConcurrentHashMap` or the `Collectors.toConcurrentMap()` collector when collecting in parallel.

2.  **Splittable data sources.** `ArrayList`, arrays, `IntStream.range`, and `HashSet` split efficiently. `LinkedList`, `BlockingQueue`, and `Files.lines()` do not—their sequential nature makes parallel overhead worse than the gain.

3.  **Sufficient computation per element.** Micro‑benchmarks show that parallel streams only outperform sequential streams when the per‑element work is non‑trivial (typically > 100 µs). For simple `filter`/`map` on small lists, the fork/join overhead dominates.

4.  **Avoid `forEachOrdered` in parallel streams** unless absolutely required—it nullifies the parallelism benefits by forcing ordered output.

5.  **Custom ForkJoinPool.** The common pool is shared across the JVM. For dedicated parallelism, wrap your stream in a `ForkJoinPool`:
    ```java
    ForkJoinPool customPool = new ForkJoinPool(4);
    customPool.submit(() -> list.parallelStream().collect(...)).get();
    ```

**Golden rule:** Always measure. The parallel/sequential decision should be driven by benchmarking, not instinct.

---

## 7. Performance and Common Pitfalls

### 7.1 Boxing Overhead

`Stream<Integer>` boxes every `int` into an `Integer`, incurring allocation and garbage collection pressure. Always prefer `IntStream`, `LongStream`, `DoubleStream` for numeric computations:

```java
// Bad: boxing
List<Integer> nums = ...;
int sum = nums.stream().reduce(0, Integer::sum); // unboxing at every step

// Good: primitive stream
int sum = nums.stream().mapToInt(Integer::intValue).sum();
```

### 7.2 Reuse Is Forbidden

A stream can be consumed only once. Attempting to operate on a consumed stream throws `IllegalStateException`. If you need the data again, re‑create the stream from the source.

### 7.3 Exception Handling

Stream lambdas cannot throw checked exceptions. The workaround is to wrap checked exceptions in `RuntimeException` (or use a library like `Unchecked` from `jOOL`):

```java
// Unchecked wrapper
stream.map(item -> {
    try {
        return riskyOperation(item);
    } catch (IOException e) {
        throw new UncheckedIOException(e); // wrap in an unchecked exception
    }
});
```

A better pattern catches the exception and wraps it in a purpose‑built unchecked exception, preserving the original as the cause for debugging.

### 7.4 `Optional` Handling

Methods like `findFirst()`, `findAny()`, `min()`, `max()`, and `reduce()` without identity return `Optional<T>`. Never call `get()` directly without checking—it defeats the purpose. Always use `isPresent()` or, better, `orElse()`, `orElseGet()`, `orElseThrow()`:

```java
String result = stream.findFirst().orElse("default");
```

### 7.5 Ordering and Parallelism

`findAny()` is optimized for parallel streams and does not guarantee any specific element. Use `findFirst()` when encounter order matters, understanding that it forces some synchronization overhead in parallel execution.

---

## 8. Complete Examples: Streams in Action

### 8.1 Data Transformation Pipeline

```java
// Given a list of transactions, find the three highest-value
// completed transactions from New York, sorted by value descending.
List<Transaction> top3 = transactions.stream()
    .filter(t -> t.isCompleted())
    .filter(t -> "New York".equals(t.getCity()))
    .sorted(Comparator.comparing(Transaction::getValue).reversed())
    .limit(3)
    .collect(Collectors.toList());
```

### 8.2 Text Analysis: Word Frequency

```java
// Count word frequency from a file, ignoring case.
Map<String, Long> wordFreq = Files.lines(Path.of("article.txt"))
    .flatMap(line -> Arrays.stream(line.toLowerCase().split("\\W+")))
    .filter(word -> !word.isEmpty())
    .collect(Collectors.groupingBy(
        Function.identity(),
        Collectors.counting()
    ));
```

### 8.3 Nested Data and `flatMap`

```java
// Given a list of orders, each with a list of items,
// find all unique item names across all orders.
Set<String> uniqueItems = orders.stream()
    .flatMap(order -> order.getItems().stream())
    .map(Item::getName)
    .collect(Collectors.toSet());
```

### 8.4 Custom Reduce: Concatenate Strings with a Separator

```java
String result = words.stream()
    .reduce("", (a, b) -> a.isEmpty() ? b : a + ", " + b);
// Better: use Collectors.joining(", ")
```

---

## 9. Decision Framework: When to Use Streams vs. Loops

```
┌──────────────────────────────────────────────────────────┐
│ Use Streams when:                                        │
├──────────────────────────────────────────────────────────┤
│  • The logic is a pipeline: filter → map → reduce/collect│
│  • You want declarative, self‑documenting code            │
│  • Parallelism might be beneficial (now or later)         │
│  • The operations are stateless and clean                 │
│  • You're working with primitive streams for performance  │
├──────────────────────────────────────────────────────────┤
│ Use Traditional Loops when:                               │
├──────────────────────────────────────────────────────────┤
│  • The logic involves complex control flow (break,       │
│    continue, multiple accumulators interleaved)          │
│  • You need to mutate local state frequently             │
│  • Exception handling would be awkward in lambdas        │
│  • Performance profiling shows stream overhead is a      │
│    bottleneck in a hot loop (rare, but possible)         │
│  • Debugging stream internals is necessary               │
└──────────────────────────────────────────────────────────┘
```

---

## Summary

**The Java Stream API (`java.util.stream`) is a declarative, functional‑style framework for processing sequences of data.** It is not a data structure but a pipeline abstraction consisting of a source, intermediate operations (which are lazy), and a terminal operation (which triggers execution). The execution model is built on `Spliterator` and the fork/join framework, enabling both optimized single‑pass evaluation and transparent parallelism.

The core operations form a complete data‑processing language: `filter` and `distinct` for selection; `map` and `flatMap` for transformation; `limit`, `skip`, `takeWhile`, and `dropWhile` for slicing; `sorted` for ordering (with caution); and `reduce`, `collect`, `count`, and matching operations (`anyMatch`, `allMatch`, `findFirst`) for termination. The `Collectors` class provides a rich library of reduction strategies—`toList`, `groupingBy`, `partitioningBy`, `joining`, and summarizing statistics—allowing complex aggregations to be expressed concisely.

Expert usage demands understanding the distinction between stateless and stateful operations, the cost of boxing, the single‑consumption contract, the short‑circuiting guarantees, and the preconditions for safe and profitable parallelism. When applied correctly, streams produce code that is more readable, more maintainable, and often more performant than equivalent imperative loops. When misapplied—with side‑effects, improper parallelization, or boxing‑heavy numeric pipelines—they can degrade both clarity and performance.

---

If you'd like to dive deeper into any specific area—such as **custom collector design with detailed examples**, **parallel stream performance tuning with JMH benchmarks**, or a **side‑by‑side comparison of equivalent stream vs. imperative implementations for common problem sets**—please let me know.

# Excalidraw Data

## Text Elements
FUNCTIONAL Requirements 
     ^Soxl42Hz

Able to login and Signup 
Search train by searching station A to B 
Book ticket
Show available tickets or seats

 ^0myYBpC7

Low Level Design 
     ^o3d8CCxn

Entities 
    User  ^y1D04uNo

String Name 
string UserID 
string HashedPassword
Tickets Booked (list>
 ^N7cpNLSZ

Ticket 
    String ticket is
    String Userid
    DateTime
    String source 
    String Destination
    Train

Train
    String trainid
    String trainno
    Datetime Departtime
    DateTime Arrivaltime
    list<list<boolean>>seats ^XU712LL7

Service The Business logic that will use the entities  ^Suv4EkEt

User Booking Service
    login user (user used)
    signup(user used)
    fetchbooking(user used)
    cancelbooking
 ^tZX27NGa

Train Service  ^Cw0fb3bn

Searchtrain (string a, stringb)
getseatsavailable ^KF9WS2SB

%%
## Drawing
```compressed-json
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
```
%%