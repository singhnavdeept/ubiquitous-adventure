# Graph Mastery Ladder (LeetCode 2000+ | Python)

> **Who this is for:** You learn best by studying *why* a solution works—not memorizing code. Every problem below is numbered **2000+** on LeetCode, arranged from **foundational graph instincts** to **contest-hard boss problems**.
>
> **How to use this sheet:**
> 1. Read the **Problem Summary** and try to identify the graph model (nodes, edges, weights, directed vs. undirected) for 5 minutes.
> 2. Read **Why Naive Fails / The Trap** before jumping to the solution.
> 3. Study the **Intuition & Mental Model**—this is the transferable insight you will reuse on unseen problems.
> 4. Trace the **Annotated Python Solution** on paper with a small example, then code it from scratch without looking.

---

## Mastery Roadmap (25 Problems)

| # | LC ID | Title | Difficulty | Core Pattern | Key Insight | Time |
|:-:|:-----:|-------|:----------:|--------------|-------------|------|
| **Tier 1** | | **Foundations: Modeling, Degrees & Components** | | | | |
| 1 | 2285 | [Maximum Total Importance of Roads](https://leetcode.com/problems/maximum-total-importance-of-roads/) | Medium | Degree Counting + Greedy | Total sum = $\sum \text{deg}[u] \cdot \text{val}[u]$ | $O(V \log V + E)$ |
| 2 | 2368 | [Reachable Nodes With Restrictions](https://leetcode.com/problems/reachable-nodes-with-restrictions/) | Medium | BFS / DFS with Blocklist | Pre-mark restricted nodes as visited | $O(V + E)$ |
| 3 | 2685 | [Count the Number of Complete Components](https://leetcode.com/problems/count-the-number-of-complete-components/) | Medium | Component Invariants | Complete iff $E = V(V-1)/2$ | $O(V + E)$ |
| 4 | 2492 | [Minimum Score of a Path Between Two Cities](https://leetcode.com/problems/minimum-score-of-a-path-between-two-cities/) | Medium | Reachability vs. Shortest Path | Re-visiting allowed $\implies$ min edge in component | $O(V + E)$ |
| **Tier 2** | | **Directed Graphs, Topological Sort & DAG DP** | | | | |
| 5 | 2924 | [Find Champion II](https://leetcode.com/problems/find-champion-ii/) | Medium | DAG In-Degree Counting | Unique champion $\iff$ exactly one node has in-degree 0 | $O(V + E)$ |
| 6 | 2115 | [Find All Possible Recipes from Given Supplies](https://leetcode.com/problems/find-all-possible-recipes-from-given-supplies/) | Medium | Kahn's Algorithm (Dependency Graph) | Directed edges `ingredient -> recipe`; seed with supplies | $O(V + E)$ |
| 7 | 2192 | [All Ancestors of a Node in a Directed Acyclic Graph](https://leetcode.com/problems/all-ancestors-of-a-node-in-a-directed-acyclic-graph/) | Medium | Reverse/Forward Reachability | Forward DFS/BFS from $0 \dots n-1$ yields sorted ancestors automatically | $O(V(V + E))$ |
| 8 | 2050 | [Parallel Courses III](https://leetcode.com/problems/parallel-courses-iii/) | Hard | Topological Sort + DAG DP | Critical path = longest weighted path in a DAG | $O(V + E)$ |
| **Tier 3** | | **Shortest Paths, 0-1 BFS & State Graphs** | | | | |
| 9 | 3243 | [Shortest Distance After Road Addition Queries I](https://leetcode.com/problems/shortest-distance-after-road-addition-queries-i/) | Medium | Dynamic DAG / Incremental BFS or DP | Forward-only edges keep graph a DAG; update `dp` or run BFS | $O(Q(V + E))$ |
| 10 | 2976 | [Minimum Cost to Convert String I](https://leetcode.com/problems/minimum-cost-to-convert-string-i/) | Medium | Graph Modeling + Floyd-Warshall | Map 26 chars to vertices; precompute $26 \times 26$ APSP | $O(26^3 + |S|)$ |
| 11 | 2290 | [Minimum Obstacle Removal to Reach Corner](https://leetcode.com/problems/minimum-obstacle-removal-to-reach-corner/) | Hard | 0-1 BFS (`deque`) | Weights $\in \{0,1\}$: push `0`-cost to front, `1`-cost to back | $O(MN)$ |
| 12 | 3112 | [Minimum Time to Visit Disappearing Nodes](https://leetcode.com/problems/minimum-time-to-visit-disappearing-nodes/) | Medium | Constrained Dijkstra | Prune relaxation if `new_t >= disappear[v]` | $O((V + E) \log V)$ |
| **Tier 4** | | **Disjoint Set Union (DSU) & Temporal/Math Graphs** | | | | |
| 13 | 2316 | [Count Unreachable Pairs of Nodes in an Undirected Graph](https://leetcode.com/problems/count-unreachable-pairs-of-nodes-in-an-undirected-graph/) | Medium | DSU Component Counting | Unreachable pairs = $\binom{n}{2} - \sum \binom{\text{size}_i}{2}$ | $O(V + E\alpha(V))$ |
| 14 | 2076 | [Process Restricted Friend Requests](https://leetcode.com/problems/process-restricted-friend-requests/) | Hard | DSU with Rollback-Free Validation | Simulate merge via `find(u), find(v)` against restrictions | $O(Q \cdot R \cdot \alpha(V))$ |
| 15 | 2092 | [Find All People With Secret](https://leetcode.com/problems/find-all-people-with-secret/) | Hard | Temporal Batching + Resettable DSU | Process meetings by timestamp; reset non-secret participants | $O(M \log M + N)$ |
| 16 | 2709 | [Greatest Common Divisor Traversal](https://leetcode.com/problems/greatest-common-divisor-traversal/) | Hard | Prime Factor Hub Nodes + DSU | Connect index `i` to its prime factors to avoid $O(N^2)$ edges | $O(N \log \max A)$ |
| **Tier 5** | | **Advanced Shortest Paths & Cycle Structures** | | | | |
| 17 | 2045 | [Second Minimum Time to Reach Destination](https://leetcode.com/problems/second-minimum-time-to-reach-destination/) | Hard | K-Shortest BFS (`dist1`, `dist2`) | Track strictly 1st and 2nd min arrival; traffic-light modulo math | $O(V + E)$ |
| 18 | 2203 | [Minimum Weighted Subgraph With the Required Paths](https://leetcode.com/problems/minimum-weighted-subgraph-with-the-required-paths/) | Hard | Meet-in-the-Middle + Reverse Graph Dijkstra | Minimize `d(src1, x) + d(src2, x) + d_rev(dest, x)` over all $x$ | $O((V + E) \log V)$ |
| 19 | 2577 | [Minimum Time to Visit a Cell In a Grid](https://leetcode.com/problems/minimum-time-to-visit-a-cell-in-a-grid/) | Hard | Parity Dijkstra | Bounce between neighbors (+2s); arrival parity fixes wait time | $O(MN \log(MN))$ |
| 20 | 2608 | [Shortest Cycle in a Graph](https://leetcode.com/problems/shortest-cycle-in-a-graph/) | Hard | All-Roots BFS Cycle Detection | In BFS from $s$, non-parent visited neighbor gives cycle `d[u]+d[v]+1` | $O(V(V + E))$ |
| **Tier 6** | | **Boss Level: Functional Graphs, Eulerian & Tree-DSU** | | | | |
| 21 | 2360 | [Longest Cycle in a Graph](https://leetcode.com/problems/longest-cycle-in-a-graph/) | Hard | Functional Graph Timestamping | Out-degree $\le 1$: track `(visit_id, step)` iteratively in $O(N)$ | $O(N)$ |
| 22 | 2127 | [Maximum Employees to Be Invited to a Meeting](https://leetcode.com/problems/maximum-employees-to-be-invited-to-a-meeting/) | Hard | Functional Graph Decomposition | Max of (largest cycle $\ge 3$) vs. (sum of 2-cycles + longest chains) | $O(N)$ |
| 23 | 2097 | [Valid Arrangement of Pairs](https://leetcode.com/problems/valid-arrangement-of-pairs/) | Hard | Directed Eulerian Path (Hierholzer) | Find `out - in == 1` start; post-order stack walk + reverse | $O(E)$ |
| 24 | 2421 | [Number of Good Paths](https://leetcode.com/problems/number-of-good-paths/) | Hard | Value-Ordered DSU on Tree | Process nodes smallest-to-largest; count pairs in same component | $O(N \log N)$ |
| 25 | 2493 | [Divide Nodes Into the Maximum Number of Groups](https://leetcode.com/problems/divide-nodes-into-the-maximum-number-of-groups/) | Hard | Bipartite Check + Max BFS Diameter | Odd cycle $\implies -1$; else sum max BFS depth per component | $O(V(V + E))$ |

---

## Core Python Building Blocks

Keep these idiomatic patterns sharp—nearly all 25 problems build on top of them:

1. **Avoid `RecursionError` in Python:** LeetCode graphs go up to $N = 10^5$. A linear chain of $10^5$ nodes will crash recursive DFS (Python's default recursion limit is 1000). **Prefer iterative BFS (`deque`), iterative DFS (explicit `stack`), or DSU.**
2. **DSU with Path Compression + Size:**
   ```python
   class DSU:
       def __init__(self, n: int):
           self.parent = list(range(n))
           self.size = [1] * n

       def find(self, x: int) -> int:
           while self.parent[x] != x:
               self.parent[x] = self.parent[self.parent[x]]  # path halving (iterative!)
               x = self.parent[x]
           return x

       def union(self, a: int, b: int) -> bool:
           ra, rb = self.find(a), self.find(b)
           if ra == rb:
               return False
           if self.size[ra] < self.size[rb]:
               ra, rb = rb, ra
           self.parent[rb] = ra
           self.size[ra] += self.size[rb]
           return True
   ```
3. **Dijkstra Lazy-Deletion Rule:** Always check `if d > dist[u]: continue` right after `heappop`. Because Python's `heapq` has no `decrease-key`, pushing duplicate entries and skipping stale ones is standard and fast.

---

# Tier 1: Foundations — Modeling, Degrees & Components

---

## 1. LC 2285 — Maximum Total Importance of Roads
**Difficulty:** Medium | **Pattern:** Degree Counting & Greedy Assignment

### Problem Summary
You are given $n$ cities ($0$ to $n-1$) and undirected `roads[i] = [a, b]`. You must assign each city a **unique** integer importance from $1$ to $n$. The importance of a road is `val[a] + val[b]`. Return the **maximum possible total importance** across all roads.
*Constraints:* $2 \le n \le 5 \cdot 10^4$, $1 \le \text{len(roads)} \le 5 \cdot 10^4$.

### Why Naive Fails / The Trap
Trying permutations of values $[1..n]$ is $O(n!)$. Even worse, beginners often try to run BFS/DFS or look at connected components—none of the graph topology matters except **how many edges touch each node**.

### Intuition & Mental Model
Write out the total importance sum algebraically:
$$\text{Total} = \sum_{(a, b) \in \text{roads}} (\text{val}[a] + \text{val}[b])$$
Every time city $u$ appears as an endpoint of a road, $\text{val}[u]$ gets added once to the sum. How many times does city $u$ appear across all roads? Exactly $\text{deg}[u]$ times!
So the formula simplifies to:
$$\text{Total} = \sum_{u=0}^{n-1} \text{deg}[u] \cdot \text{val}[u]$$
By the **Rearrangement Inequality**, to maximize $\sum a_i b_i$, pair the largest $a_i$ with the largest $b_i$ and the smallest $a_i$ with the smallest $b_i$.

### Step-by-Step Approach
1. Initialize `deg = [0] * n`.
2. For each `[a, b]` in `roads`, increment `deg[a]` and `deg[b]`.
3. Sort `deg` in ascending order.
4. Assign value `1` to `deg[0]`, `2` to `deg[1]`, ..., `n` to `deg[n - 1]`, and sum `(i + 1) * d`.

### Annotated Python Solution
```python
from typing import List

class Solution:
    def maximumImportance(self, n: int, roads: List[List[int]]) -> int:
        # Count how many roads touch each city (degree)
        deg = [0] * n
        for a, b in roads:
            deg[a] += 1
            deg[b] += 1

        # Sort degrees ascending so the highest-degree city gets value n
        deg.sort()

        total = 0
        for val, d in enumerate(deg, start=1):
            total += val * d
        return total
```

### Complexity & Takeaway
* **Time:** $O(n \log n + E)$ — sorting the degrees dominates.
* **Space:** $O(n)$ — for the degree array (we never even need an adjacency list!).
* **Pattern Trigger:** *"Assign weights to nodes to maximize/minimize a sum over edges"* $\implies$ rewrite the sum from *per-edge* to *per-node* using degrees.
* Another similar problem can have count the frequency like and then  multiply with actual value sort both so you will get an output that will always be increasing 


---

## 2. LC 2368 — Reachable Nodes With Restrictions
**Difficulty:** Medium | **Pattern:** Tree Traversal with Blocked Set

### Problem Summary
Given an undirected **tree** with $n$ nodes ($0$ to $n-1$), `edges`, and a list `restricted`, return the maximum number of nodes you can reach starting from node `0` **without visiting any restricted node**.
*Constraints:* $2 \le n \le 10^5$, `0` is guaranteed not to be in `restricted`.

### Why Naive Fails / The Trap
1. Checking `if node in restricted` using a Python `list` takes $O(R)$ per check, turning traversal into $O(N \cdot R)$ = TLE! Always convert `restricted` to a `set` (or boolean array).
2. Using recursive DFS without raising `sys.setrecursionlimit` can crash on a skewed chain tree of length $10^5$.

### Intuition & Mental Model
Think of `restricted` nodes as **already visited walls**. If a BFS/DFS skips any node already in `visited`, pre-seeding `visited` with `restricted` (or checking `if nxt not in blocked`) automatically seals off every subtree behind a restricted node—because in a tree, there is only one path from `0` to any node!

### Step-by-Step Approach
1. Build an undirected adjacency list `adj`.
2. Convert `restricted` into a `blocked = set(restricted)` for $O(1)$ lookup.
3. Run iterative BFS (or stack DFS) from `0`, maintaining `visited = {0}`.
4. Only enqueue neighbors that are neither in `visited` nor in `blocked`.
5. Return `len(visited)` (or increment a counter on each visit).

### Annotated Python Solution
```python
from collections import deque
from typing import List

class Solution:
    def reachableNodes(self, n: int, edges: List[List[int]], restricted: List[int]) -> int:
        adj = [[] for _ in range(n)]
        for u, v in edges:
            adj[u].append(v)
            adj[v].append(u)

        blocked = set(restricted)
        visited = [False] * n
        visited[0] = True

        q = deque([0])
        count = 0

        while q:
            u = q.popleft()
            count += 1
            for v in adj[u]:
                # Treat blocked nodes like impassable walls
                if not visited[v] and v not in blocked:
                    visited[v] = True
                    q.append(v)

        return count
```

### Complexity & Takeaway
* **Time:** $O(n)$ — each node and tree edge ($n - 1$ edges) is inspected at most once.
* **Space:** $O(n)$ — adjacency list, `visited` array, and queue.
* **Pattern Trigger:** *"Blocked/forbidden nodes during traversal"* $\implies$ pre-populate `visited` with the forbidden set (just check the start node isn't forbidden).

---

## 3. LC 2685 — Count the Number of Complete Components
**Difficulty:** Medium | **Pattern:** Connected Component Invariants

### Problem Summary
Given $n$ vertices ($0$ to $n-1$) and undirected `edges`, return the number of **connected components** that are **complete** (every pair of distinct vertices in the component has an edge between them).
*Constraints:* $1 \le n \le 50$, $0 \le \text{len(edges)} \le n(n-1)/2$. (Note: even if $n$ were $10^5$, the optimal solution below runs in $O(V + E)$!)

### Why Naive Fails / The Trap
Checking "every pair in component has an edge" by nested loops inside each component takes $O(V^2)$ per component and requires storing an adjacency matrix or edge set. There is a clean mathematical invariant!

### Intuition & Mental Model
In a simple undirected graph (no self-loops, no duplicate edges), a component with $V$ vertices can have **at most** $\frac{V(V - 1)}{2}$ edges.
It is a **complete graph ($K_V$)** if and only if it achieves that exact maximum:
$$E_{\text{component}} = \frac{V(V - 1)}{2}$$
How do we count $E_{\text{component}}$ during a BFS/DFS without double-counting edges?
By the **Handshaking Lemma**, the sum of degrees of all vertices in a component equals $2 \cdot E_{\text{component}}$! So just sum `len(adj[u])` over all $u$ in the component, and check if `deg_sum == V * (V - 1)`.

*(Alternative invariant: every vertex $u$ in the component has `len(adj[u]) == V - 1`.)*

### Step-by-Step Approach
1. Build adjacency list `adj`.
2. Iterate `i` from `0` to `n - 1`. When `i` is unvisited, run BFS to collect all nodes in its component.
3. Track `v_count` (number of vertices in component) and `deg_sum` ($\sum \text{len(adj[u])}$).
4. If `deg_sum == v_count * (v_count - 1)`, increment answer.

### Annotated Python Solution
```python
from collections import deque
from typing import List

class Solution:
    def countCompleteComponents(self, n: int, edges: List[List[int]]) -> int:
        adj = [[] for _ in range(n)]
        for u, v in edges:
            adj[u].append(v)
            adj[v].append(u)

        visited = [False] * n
        complete = 0

        for start in range(n):
            if visited[start]:
                continue

            # Explore entire connected component via BFS
            q = deque([start])
            visited[start] = True
            v_count = 0
            deg_sum = 0

            while q:
                u = q.popleft()
                v_count += 1
                deg_sum += len(adj[u])
                for v in adj[u]:
                    if not visited[v]:
                        visited[v] = True
                        q.append(v)

            # Handshaking lemma: sum of degrees = 2 * edges.
            # Complete graph has edges = V * (V - 1) / 2  <=>  deg_sum = V * (V - 1)
            if deg_sum == v_count * (v_count - 1):
                complete += 1

        return complete
```

### Complexity & Takeaway
* **Time:** $O(V + E)$ — every vertex and edge visited once.
* **Space:** $O(V + E)$ — adjacency list and `visited`.
* **Pattern Trigger:** *"Is this subgraph a clique / complete / a tree?"* $\implies$ test graph invariants (`deg_sum == V*(V-1)` for complete, `edges == V - 1` for tree) instead of brute-force pair checks.

---

## 4. LC 2492 — Minimum Score of a Path Between Two Cities
**Difficulty:** Medium | **Pattern:** Reachability vs. Shortest Path

### Problem Summary
Given $n$ cities ($1$ to $n$) and undirected weighted `roads[i] = [a, b, distance]`, the **score** of a path between `1` and `n` is the **minimum edge weight** along that path. Paths may revisit cities and roads multiple times. Return the minimum possible score of a path from `1` to `n` (guaranteed at least one path exists).
*Constraints:* $2 \le n \le 10^5$, $1 \le \text{len(roads)} \le 10^5$.

### Why Naive Fails / The Trap
People see "weighted graph" + "path from 1 to $n$" + "minimum" and immediately reach for **Dijkstra** or **DP**!
Wait: if you only track simple paths from `1` to `n`, you might miss a super cheap edge sitting on a dead-end branch off node `1`! Because **revisiting nodes and edges is allowed**, you can walk from `1` to that dead-end edge, step across it, walk back to `1`, and then walk to `n`.

### Intuition & Mental Model
Since `1` and `n` are guaranteed to be connected, and you can walk back and forth arbitrarily:
**Any edge anywhere in node `1`'s connected component can be included in a valid `1 -> n` walk!**
And no edge outside `1`'s connected component can ever be reached.
Therefore, the problem is simply: **Find the minimum weight of any edge in the connected component containing node `1`.**

### Step-by-Step Approach
1. Build weighted adjacency list `adj[u].append((v, w))`.
2. Run BFS starting from `1`.
3. For every edge `(u, v, w)` seen while exploring from `1` (even if `v` is already visited!), update `ans = min(ans, w)`.
   - *Critical bug to avoid:* Update `ans = min(ans, w)` **before** checking `if not visited[v]`, otherwise you'll ignore back-edges/cycle edges whose weight might be the smallest!

### Annotated Python Solution
```python
from collections import deque
from typing import List

class Solution:
    def minScore(self, n: int, roads: List[List[int]]) -> int:
        adj = [[] for _ in range(n + 1)]
        for u, v, w in roads:
            adj[u].append((v, w))
            adj[v].append((u, w))

        visited = [False] * (n + 1)
        visited[1] = True
        q = deque([1])
        ans = float("inf")

        while q:
            u = q.popleft()
            for v, w in adj[u]:
                # MUST inspect every incident edge, even if v is already visited!
                if w < ans:
                    ans = w
                if not visited[v]:
                    visited[v] = True
                    q.append(v)

        return ans
```

### Complexity & Takeaway
* **Time:** $O(V + E)$ — single BFS over node `1`'s component.
* **Space:** $O(V + E)$ — adjacency list and `visited`.
* **Pattern Trigger:** *"Paths can revisit nodes/edges freely"* $\implies$ path structure collapses to **connected component properties**. Also remember: when finding min/max over *edges* during BFS/DFS, inspect the edge before skipping visited neighbors.

---

# Tier 2: Directed Graphs, Topological Sort & DAG Thinking

---

## 5. LC 2924 — Find Champion II
**Difficulty:** Medium | **Pattern:** DAG Source / In-Degree Uniqueness

### Problem Summary
There are $n$ teams ($0$ to $n-1$) in a tournament represented as a **DAG** where edge `[u, v]` means team `u` is stronger than team `v`. Team `a` is the **champion** if no team `b` is stronger than `a`. Return the unique champion if one exists, otherwise `-1`.
*Constraints:* $1 \le n \le 100$, $0 \le \text{len(edges)} \le n(n-1)/2$.

### Why Naive Fails / The Trap
Running DFS/BFS from every node to check if it reaches all other nodes is unnecessary—and even if a champion exists, it doesn't have to reach every node directly if other nodes aren't comparable! Wait: re-read carefully!
If `0 -> 1` and `2` is isolated, is `0` a champion? No, because nobody is stronger than `2` either (`in_degree[2] == 0`), so both `0` and `2` are unbeaten -> no *unique* champion -> return `-1`.

### Intuition & Mental Model
"No team `b` is stronger than `a`" means there is **no directed path** from any other node `b` to `a`.
In a **DAG** (acyclic!), a node has no ancestors if and only if its **in-degree is `0`**.
*(Proof: If every node had in-degree $\ge 1$, you could walk backwards infinitely in a finite graph, forcing a cycle—impossible in a DAG!)*
So:
- Every node with `in_degree == 0` has nobody stronger than it.
- If **exactly one** node has `in_degree == 0`, it is the unique champion (and by transitivity in a finite DAG, every other node has at least one ancestor, so it must descend from this unique source!).
- If 2 or more nodes have `in_degree == 0`, there is no unique champion $\implies -1$.

### Step-by-Step Approach
1. Compute `in_degree[v] += 1` for every `[u, v]` in `edges`.
2. Collect all nodes `i` with `in_degree[i] == 0`.
3. Return `champs[0]` if `len(champs) == 1` else `-1`.

### Annotated Python Solution
```python
from typing import List

class Solution:
    def findChampion(self, n: int, edges: List[List[int]]) -> int:
        in_degree = [0] * n
        for _, v in edges:
            in_degree[v] += 1

        # In a DAG, a node has no ancestors iff its in-degree is 0
        champions = [i for i in range(n) if in_degree[i] == 0]
        return champions[0] if len(champions) == 1 else -1
```

### Complexity & Takeaway
* **Time:** $O(V + E)$ — single pass over edges and nodes.
* **Space:** $O(V)$ — no adjacency list needed!
* **Pattern Trigger:** *"Find the unique root/winner/source in a DAG"* $\implies$ check nodes with `in_degree == 0`.

---

## 6. LC 2115 — Find All Possible Recipes from Given Supplies
**Difficulty:** Medium | **Pattern:** Kahn's Algorithm on Dependency Graphs

### Problem Summary
You have `recipes` (list of strings), `ingredients[i]` (list of strings needed to make `recipes[i]`), and `supplies` (list of strings available infinitely). A recipe can become an ingredient for another recipe. Return all recipes you can create (in any order). Note: recipes can have **circular dependencies** (e.g., A needs B, B needs A) or need ingredients that don't exist at all!
*Constraints:* $1 \le \text{len(recipes)} \le 100$.

### Why Naive Fails / The Trap
Simple DFS without cycle detection gets trapped in infinite recursion when recipe A requires B and B requires A. Also, repeatedly looping through all recipes until no new recipe can be made works for $N=100$ ($O(N^2 \cdot M)$), but **Kahn's Algorithm** solves it cleanly in $O(V + E)$ and handles cycles automatically!

### Intuition & Mental Model
Model dependencies as directed edges: **`ingredient -> recipe`** ("unlocking `ingredient` brings `recipe` one step closer to being cooked").
- Each recipe starts with `in_degree[recipe] =` number of ingredients it needs that are **not yet** in `supplies`.
- Anything already in `supplies` is immediately available (we don't even need to count it in `in_degree`, or equivalently we put all `supplies` into our initial BFS queue!).
- Whenever a recipe's `in_degree` drops to `0`, we can cook it! Once cooked, it becomes an available ingredient, so we push it into the queue and decrement the `in_degree` of every recipe that waited on it.
- Any recipe stuck in a cycle (or waiting on a missing raw ingredient) will **never** reach `in_degree == 0`, so Kahn's algorithm ignores it automatically!

### Step-by-Step Approach
1. Put `supplies` into `available = set(supplies)`.
2. Build `graph[ing].append(recipe)` and `in_degree[recipe]` only for ingredients not in `available`.
3. Push all recipes with `in_degree[r] == 0` into `deque`.
4. Pop `curr`, append to `ans`, and decrement `in_degree[nxt]` for each `nxt` in `graph[curr]`; push `nxt` when `in_degree[nxt] == 0`.

### Annotated Python Solution
```python
from collections import defaultdict, deque
from typing import List

class Solution:
    def findAllRecipes(
        self, recipes: List[str], ingredients: List[List[str]], supplies: List[str]
    ) -> List[str]:
        available = set(supplies)
        graph = defaultdict(list)      # missing_ingredient -> [recipes that need it]
        in_degree = {}

        for recipe, ing_list in zip(recipes, ingredients):
            missing = 0
            for ing in ing_list:
                if ing not in available:
                    graph[ing].append(recipe)
                    missing += 1
            in_degree[recipe] = missing

        # Recipes with 0 missing ingredients can be made immediately
        q = deque([r for r, deg in in_degree.items() if deg == 0])
        result = []

        while q:
            curr = q.popleft()
            result.append(curr)
            # Now curr is cooked, unlock any recipes waiting for it
            for nxt_recipe in graph[curr]:
                in_degree[nxt_recipe] -= 1
                if in_degree[nxt_recipe] == 0:
                    q.append(nxt_recipe)

        return result
```

### Complexity & Takeaway
* **Time:** $O(S + \sum \text{len(ingredients}[i]))$ — linear in input size.
* **Space:** $O(S + \sum \text{len(ingredients}[i]))$ — dependency graph and `available` set.
* **Pattern Trigger:** *"Items unlock other items; circular dependencies must fail"* $\implies$ Kahn's Topological Sort naturally separates reachable DAG nodes from cycles and deadlocks.

---

## 7. LC 2192 — All Ancestors of a Node in a Directed Acyclic Graph
**Difficulty:** Medium | **Pattern:** DAG Reachability & Sorted Output Trick

### Problem Summary
Given a DAG with $n$ nodes ($0$ to $n-1$) and directed `edges[i] = [from, to]`, return `answer[i]` containing **all ancestors of node `i` sorted in ascending order**.
*Constraints:* $1 \le n \le 1000$, $0 \le \text{len(edges)} \le 2000$.

### Why Naive Fails / The Trap
If you use Kahn's algorithm and merge `set`s of ancestors along every edge (`anc[v] |= anc[u] | {u}`), each edge triggers a $O(N)$-sized set union $\implies O(E \cdot N)$ time and $O(N^2)$ memory for sets, *plus* you still have to sort each list at the end!
There is a much cleaner trick that avoids both `set` unions and `sorted()`!

### Intuition & Mental Model
Flip the question: instead of asking *"for node `v`, who are all its ancestors?"*, ask:
**"For a fixed ancestor `src`, which descendants can it reach?"**
If we run DFS/BFS starting from `src = 0`, then `src = 1`, ..., up to `src = n - 1`:
1. Every node `v` reached during the traversal from `src` (excluding `src` itself) has `src` as an ancestor!
2. Because we iterate `src` in increasing order `0, 1, ..., n - 1`, `src` is appended to `ans[v]` **already in strictly sorted order**! No `set` deduplication (since each BFS visits `v` at most once per `src`) and no `.sort()` needed!

### Step-by-Step Approach
1. Build directed adjacency list `adj[u].append(v)`.
2. Initialize `ans = [[] for _ in range(n)]`.
3. For `src` from `0` to `n - 1`:
   - Run BFS from `src` with a fresh `visited` array (or stamp `visited[v] == src` to save allocations!).
   - Whenever `v` is visited for the first time in this BFS, append `src` to `ans[v]`.

### Annotated Python Solution
```python
from collections import deque
from typing import List

class Solution:
    def getAncestors(self, n: int, edges: List[List[int]]) -> List[List[int]]:
        adj = [[] for _ in range(n)]
        for u, v in edges:
            adj[u].append(v)

        ans = [[] for _ in range(n)]
        # Stamp array avoids allocating a new visited array/set on every iteration
        seen_from = [-1] * n

        # Iterating src from 0..n-1 guarantees ans[v] is naturally sorted!
        for src in range(n):
            q = deque([src])
            seen_from[src] = src

            while q:
                u = q.popleft()
                for v in adj[u]:
                    if seen_from[v] != src:
                        seen_from[v] = src
                        ans[v].append(src)
                        q.append(v)

        return ans
```

### Complexity & Takeaway
* **Time:** $O(V(V + E))$ — $n \le 1000, E \le 2000 \implies \le 3 \cdot 10^6$ operations, blazingly fast.
* **Space:** $O(V + E)$ auxiliary (plus $O(V^2)$ for the required output).
* **Pattern Trigger:** *"Need sorted ancestor lists or reachability from all sources"* $\implies$ running traversal from `src = 0..n-1` in sorted order eliminates both sets and post-sorting.

---

## 8. LC 2050 — Parallel Courses III
**Difficulty:** Hard | **Pattern:** Topological Sort + Longest Path DP on a DAG

### Problem Summary
There are $n$ courses (`1` to $n`), `relations[i] = [prevCourse, nextCourse]` (a DAG), and `time[i]` (0-indexed duration of course `i + 1`). You can take **any number of courses simultaneously** as long as their prerequisites are finished. Return the minimum months needed to finish all courses.
*Constraints:* $1 \le n \le 5 \cdot 10^4$, $0 \le \text{len(relations)} \le \min(n(n-1)/2, 5 \cdot 10^4)$.

### Why Naive Fails / The Trap
Level-by-level BFS ("take the max course duration in each semester/wave") is **WRONG**!
Why? Suppose Course 1 takes 10 months and unlocks Course 3 (1 month). Meanwhile Course 2 takes 2 months and unlocks Course 4 (3 months). Course 4 doesn't have to wait 10 months for Course 1! It starts at month 2 and finishes at month 5—while Course 1 is still running!

### Intuition & Mental Model
Think in terms of **Critical Path Scheduling**:
Course $v$ can start the instant *all* of its prerequisites finish—that is, at `max(finish_time[u] for u -> v)`.
Therefore, the earliest time course $v$ can finish is:
$$\text{finish}[v] = \text{time}[v - 1] + \max_{(u \to v)} \text{finish}[u]$$
(with $\max = 0$ if $v$ has no prerequisites).
Notice this is literally the **Longest Weighted Path in a DAG**! Because we process nodes in **Topological Order** (Kahn's algorithm), by the time `in_degree[v]` hits `0`, every prerequisite $u$ has already been processed and pushed its `finish[u]` into `finish[v]`.

### Step-by-Step Approach
1. Build directed adjacency list `adj` (`1..n`) and `in_degree` array.
2. Initialize `finish[i] = time[i - 1]` for all `i` in `1..n`, and enqueue all `i` with `in_degree[i] == 0`.
3. Pop `u`; for each `v` in `adj[u]`:
   - `finish[v] = max(finish[v], finish[u] + time[v - 1])`
   - Decrement `in_degree[v]`; if `0`, push `v`.
4. Return `max(finish)`.

### Annotated Python Solution
```python
from collections import deque
from typing import List

class Solution:
    def minimumTime(self, n: int, relations: List[List[int]], time: List[int]) -> int:
        adj = [[] for _ in range(n + 1)]
        in_degree = [0] * (n + 1)

        for prev_c, next_c in relations:
            adj[prev_c].append(next_c)
            in_degree[next_c] += 1

        # finish[i] = earliest month course i can complete
        finish = [0] * (n + 1)
        q = deque()

        for i in range(1, n + 1):
            finish[i] = time[i - 1]
            if in_degree[i] == 0:
                q.append(i)

        while q:
            u = q.popleft()
            for v in adj[u]:
                # v cannot start until ALL its prerequisites finish
                if finish[u] + time[v - 1] > finish[v]:
                    finish[v] = finish[u] + time[v - 1]
                in_degree[v] -= 1
                if in_degree[v] == 0:
                    q.append(v)

        return max(finish)
```

### Complexity & Takeaway
* **Time:** $O(V + E)$ — linear Kahn's traversal.
* **Space:** $O(V + E)$ — adjacency list, `in_degree`, and `finish`.
* **Pattern Trigger:** *"Minimum total time with unlimited parallelism and prerequisites"* $\implies$ **Longest Path in a DAG** via topological DP (`finish[v] = max(finish[v], finish[u] + cost[v])`).

---

# Tier 3: Shortest Paths, 0-1 BFS & State Graphs

---

## 9. LC 3243 — Shortest Distance After Road Addition Queries I
**Difficulty:** Medium | **Pattern:** Incremental DAG Shortest Path

### Problem Summary
You start with $n$ cities ($0$ to $n-1$) connected in a line: $0 \to 1 \to 2 \to \dots \to n-1$. You receive `queries`, where each `[u, v]` ($u < v$) adds a directed shortcut road $u \to v$. After **each** query, return the shortest path length from `0` to `n - 1`.
*Constraints:* $3 \le n \le 500$, $1 \le \text{len(queries)} \le 500$.

### Why Naive Fails / The Trap
Notice `n <= 500` and `queries <= 500`, so re-running BFS from `0` after every query is $O(Q(V + E)) \approx 500 \times 1000 = 5 \cdot 10^5$, which passes easily. **However**, thinking about how to update distances *incrementally* prepares you for harder dynamic graph problems (and LC 3244!).

### Intuition & Mental Model
Notice that every edge $u \to v$ satisfies $u < v$! That means:
1. The graph is **always a DAG** sorted in topological order `0, 1, ..., n - 1`.
2. Let `dist[i]` be the shortest distance from `i` to `n - 1` (or from `0` to `i`).
When we add a single edge $u \to v$:
- Can `dist_from_0[v]` improve? Yes, to `dist_from_0[u] + 1`!
- And if `dist_from_0[v]` improves, that improvement only needs to propagate forward from `v` (`v, v+1, ..., n-1`) using BFS or topological relaxation!
Even simpler: with `n <= 500`, a clean BFS from `0` after each query is rock-solid, while the incremental relaxation below shows the $O(Q \cdot (V + E))$ worst-case / much faster average-case update!

### Step-by-Step Approach (Incremental Forward Relaxation / BFS)
1. Maintain `adj[i]` initially containing `[i + 1]` for `0 <= i < n - 1`, and `dist[i] = i`.
2. When query `[u, v]` arrives:
   - Append `v` to `adj[u]`.
   - If `dist[u] + 1 < dist[v]`, update `dist[v] = dist[u] + 1` and run a tiny BFS starting ONLY from `v` to relax any downstream nodes whose shortest path improves!
3. Append `dist[n - 1]` to `ans`.

### Annotated Python Solution
```python
from collections import deque
from typing import List

class Solution:
    def shortestDistanceAfterQueries(self, n: int, queries: List[List[int]]) -> List[int]:
        adj = [[i + 1] for i in range(n - 1)] + [[]]
        dist = list(range(n))  # dist[i] = shortest distance from 0 to i
        ans = []

        for u, v in queries:
            adj[u].append(v)

            # Only propagate if the new edge actually improves dist[v]
            if dist[u] + 1 < dist[v]:
                dist[v] = dist[u] + 1
                q = deque([v])
                while q:
                    curr = q.popleft()
                    for nxt in adj[curr]:
                        if dist[curr] + 1 < dist[nxt]:
                            dist[nxt] = dist[curr] + 1
                            q.append(nxt)

            ans.append(dist[n - 1])

        return ans
```

### Complexity & Takeaway
* **Time:** $O(Q \cdot (V + E))$ worst case, much faster in practice because updates stop as soon as `dist[curr] + 1 >= dist[nxt]`.
* **Space:** $O(V + Q)$ — adjacency list and `dist`.
* **Pattern Trigger:** *"Edges only added dynamically, asking for shortest path after each"* $\implies$ only relax downstream from the updated endpoint `v` when `dist[u] + w < dist[v]`.

---

## 10. LC 2976 — Minimum Cost to Convert String I
**Difficulty:** Medium | **Pattern:** Modeling Hidden Graphs + Floyd-Warshall

### Problem Summary
Given strings `source` and `target` of equal length, and transformation rules `(original[i], changed[i], cost[i])`, you may replace character `original[i]` with `changed[i]` for `cost[i]`. Return the minimum cost to convert `source` to `target`, or `-1` if impossible.
*Constraints:* `1 <= len(source) <= 10^5`, `1 <= len(cost) <= 2000`, lowercase English letters `'a'..'z'`.

### Why Naive Fails / The Trap
1. Searching for a path per character in `source` (up to $10^5$ times) is too slow if you run BFS/Dijkstra per index.
2. **Duplicate directed edges trap:** Input may contain two rules converting `'a'` to `'b'` with different costs (`5` and `2`)! You MUST take `min(dist[u][v], w)` when initializing the adjacency matrix, not overwrite `dist[u][v] = w`.
3. Multi-step conversions are allowed (`a -> c -> b` can be cheaper than `a -> b`).

### Intuition & Mental Model
Notice there are only **26 characters**. Every character `'a'..'z'` is a vertex ($V = 26$), and each rule is a weighted directed edge!
Since $V = 26$, $V^3 = 26^3 = 17{,}576$ operations!
Running **Floyd-Warshall** once precomputes the exact shortest transformation cost between *every* pair of characters `(i, j)` in negligible time. Then transforming `source` to `target` becomes a simple linear scan of $O(|S|)$ lookups!

### Step-by-Step Approach
1. Create a $26 \times 26$ `dist` matrix initialized to `inf`, with `dist[i][i] = 0`.
2. Populate edges with `dist[u][v] = min(dist[u][v], w)`.
3. Run Floyd-Warshall (`k` outer loop, then `i`, then `j`).
4. Loop over `zip(source, target)`: if `dist[s][t] == inf`, return `-1`; else add to total cost.

### Annotated Python Solution
```python
from typing import List

class Solution:
    def minimumCost(
        self,
        source: str,
        target: str,
        original: List[str],
        changed: List[str],
        cost: List[int],
    ) -> int:
        INF = float("inf")
        dist = [[INF] * 26 for _ in range(26)]
        for i in range(26):
            dist[i][i] = 0

        # Multiple edges between same pair can exist -> keep the cheapest
        for o, c, w in zip(original, changed, cost):
            u, v = ord(o) - 97, ord(c) - 97
            if w < dist[u][v]:
                dist[u][v] = w

        # Floyd-Warshall: k MUST be the outermost loop!
        for k in range(26):
            for i in range(26):
                if dist[i][k] == INF:
                    continue
                for j in range(26):
                    if dist[i][k] + dist[k][j] < dist[i][j]:
                        dist[i][j] = dist[i][k] + dist[k][j]

        total = 0
        for s_ch, t_ch in zip(source, target):
            if s_ch == t_ch:
                continue
            d = dist[ord(s_ch) - 97][ord(t_ch) - 97]
            if d == INF:
                return -1
            total += d

        return total
```

### Complexity & Takeaway
* **Time:** $O(26^3 + |E| + |S|) = O(|E| + |S|)$ — Floyd-Warshall is constant time because the alphabet size is 26.
* **Space:** $O(26^2) = O(1)$ — constant space matrix.
* **Pattern Trigger:** *"Small fixed alphabet/state space ($V \le 200$) + many shortest-path queries"* $\implies$ **Floyd-Warshall** precomputation.

---

## 11. LC 2290 — Minimum Obstacle Removal to Reach Corner
**Difficulty:** Hard | **Pattern:** 0-1 BFS (Double-Ended Queue)

### Problem Summary
Given an $m \times n$ binary grid where `0` is empty and `1` is an obstacle, you start at `(0, 0)` and want to reach `(m - 1, n - 1)` moving 4-directionally. You can remove obstacles at cost `1` each. Return the **minimum number of obstacles to remove**.
*Constraints:* $1 \le m, n \le 10^5$, $2 \le m \cdot n \le 10^5$.

### Why Naive Fails / The Trap
- Standard BFS fails because stepping into `0` costs `0` while stepping into `1` costs `1`, so fewer *steps* doesn't mean fewer *obstacles*.
- Standard Dijkstra works in $O(MN \log(MN))$, which passes, **but** wastes a $\log(MN)$ heap factor when edge weights are only `0` or `1`!

### Intuition & Mental Model
Why does a priority queue work in Dijkstra? Because it keeps the frontier sorted by distance!
When every edge weight is **strictly `0` or `1`**, the queue only ever holds nodes at distance `d` and `d + 1`!
Using a `collections.deque`:
- Moving to an **empty cell (`0`)** keeps distance at `d` $\implies$ **`appendleft`** (process immediately before any `d + 1` nodes!).
- Moving to an **obstacle (`1`)** increases distance to `d + 1` $\implies$ **`append`** (process after all `d` nodes!).
This keeps the deque **sorted by distance at all times** in $O(1)$ per push/pop!

### Step-by-Step Approach
1. Initialize `dist` matrix of size $m \times n$ with `inf`, `dist[0][0] = 0`.
2. Push `(0, 0)` to `dq = deque([(0, 0)])`.
3. Pop `(r, c)` from the left. If `(r, c) == (m - 1, n - 1)`, return `dist[r][c]`.
4. For each 4-neighbor `(nr, nc)`:
   - `nd = dist[r][c] + grid[nr][nc]`
   - If `nd < dist[nr][nc]`: update `dist[nr][nc] = nd` and push `(nr, nc)` to **left** if `grid[nr][nc] == 0`, else to **right**.

### Annotated Python Solution
```python
from collections import deque
from typing import List

class Solution:
    def minimumObstacles(self, grid: List[List[int]]) -> int:
        m, n = len(grid), len(grid[0])
        INF = float("inf")
        dist = [[INF] * n for _ in range(m)]
        dist[0][0] = 0

        dq = deque([(0, 0)])
        dirs = ((0, 1), (0, -1), (1, 0), (-1, 0))

        while dq:
            r, c = dq.popleft()
            if r == m - 1 and c == n - 1:
                return dist[r][c]

            d = dist[r][c]
            for dr, dc in dirs:
                nr, nc = r + dr, c + dc
                if 0 <= nr < m and 0 <= nc < n:
                    w = grid[nr][nc]
                    if d + w < dist[nr][nc]:
                        dist[nr][nc] = d + w
                        if w == 0:
                            dq.appendleft((nr, nc))  # 0-cost goes to front
                        else:
                            dq.append((nr, nc))      # 1-cost goes to back

        return dist[m - 1][n - 1]
```

### Complexity & Takeaway
* **Time:** $O(m \cdot n)$ — true linear time, faster than Dijkstra!
* **Space:** $O(m \cdot n)$ — for `dist` and `dq`.
* **Pattern Trigger:** *"Shortest path where edge weights are only 0 and 1 (e.g., free moves vs. paid flips/removals)"* $\implies$ **0-1 BFS with `deque`**.

---

## 12. LC 3112 — Minimum Time to Visit Disappearing Nodes
**Difficulty:** Medium | **Pattern:** Constrained Dijkstra

### Problem Summary
Given an undirected weighted graph with $n$ nodes ($0$ to $n-1$) and an array `disappear`, node `i` permanently disappears at time `disappear[i]`. You start at node `0` at time `0`. You can only visit node `v` if you arrive **strictly before** `disappear[v]` (`arrival_time < disappear[v]`). Return an array `answer` of shortest times to each node (`-1` if unreachable).
*Constraints:* $1 \le n \le 5 \cdot 10^4$, $0 \le \text{len(edges)} \le 10^5$, `1 <= disappear[i] <= 10^5`.

### Why Naive Fails / The Trap
1. **Multi-edges & self-loops exist!** Standard graph constraints don't forbid multiple roads between `u` and `v` with different lengths, so don't store edges in a single dict `edge[u, v] = w` without taking `min`. Using an adjacency list handles multi-edges naturally.
2. You cannot compute normal Dijkstra first and then filter `dist[i] < disappear[i]` at the end! Why? Because if an intermediate node `u` disappears before you arrive at `u`, **any path passing through `u` is invalid**, even if later nodes have huge `disappear` values!

### Intuition & Mental Model
Dijkstra relaxes edges greedily in increasing order of arrival time.
If we simply add one guard during edge relaxation:
$$\text{if } t + w < \text{disappear}[v] \text{ and } t + w < \text{dist}[v]$$
then:
- Any path reaching `v` at or after `disappear[v]` is **never pushed** onto the heap, so `v` can never serve as a stepping stone for invalid future paths!
- Because Dijkstra pops the globally earliest valid arrival time for each node first, greedy optimality still holds completely!

### Step-by-Step Approach
1. Build adjacency list `adj[u].append((v, length))` (both directions).
2. Run standard Dijkstra from `0` with `dist = [inf] * n`, `dist[0] = 0`.
3. Skip stale heap entries (`if t > dist[u]: continue`).
4. Only relax neighbor `v` if `t + w < disappear[v]` **and** `t + w < dist[v]`.
5. Convert remaining `inf` entries to `-1`.

### Annotated Python Solution
```python
import heapq
from typing import List

class Solution:
    def minimumTime(
        self, n: int, edges: List[List[int]], disappear: List[int]
    ) -> List[int]:
        adj = [[] for _ in range(n)]
        for u, v, w in edges:
            adj[u].append((v, w))
            adj[v].append((u, w))

        INF = float("inf")
        dist = [INF] * n
        dist[0] = 0
        pq = [(0, 0)]  # (arrival_time, node)

        while pq:
            t, u = heapq.heappop(pq)
            if t > dist[u]:
                continue  # stale entry

            for v, w in adj[u]:
                nt = t + w
                # Must arrive STRICTLY before disappear[v] to use v
                if nt < disappear[v] and nt < dist[v]:
                    dist[v] = nt
                    heapq.heappush(pq, (nt, v))

        return [d if d != INF else -1 for d in dist]
```

### Complexity & Takeaway
* **Time:** $O((V + E) \log V)$ — standard Dijkstra complexity.
* **Space:** $O(V + E)$ — adjacency list, `dist`, and heap.
* **Pattern Trigger:** *"Deadlines / disappearing nodes / valid time windows on nodes"* $\implies$ filter **during** Dijkstra relaxation so dead nodes never propagate paths onward.

---

# Tier 4: Disjoint Set Union (DSU) & Temporal/Math Graphs

---

## 13. LC 2316 — Count Unreachable Pairs of Nodes in an Undirected Graph
**Difficulty:** Medium | **Pattern:** DSU Component Sizes + Combinatorics

### Problem Summary
Given $n$ nodes ($0$ to $n-1$) and undirected `edges`, return the number of **pairs of different nodes `(u, v)`** ($u < v$) that are **unreachable** from each other.
*Constraints:* $1 \le n \le 10^5$, $0 \le \text{len(edges)} \le 2 \cdot 10^5$.

### Why Naive Fails / The Trap
If there are $k$ connected components of sizes $s_1, s_2, \dots, s_k$, iterating over all pairs of components $(i, j)$ takes $O(k^2)$, which is $O(N^2)$ when there are $10^5$ isolated nodes (`edges = []`) $\implies$ TLE!

### Intuition & Mental Model
Two ways to compute $\sum_{i < j} s_i s_j$ in $O(k)$ instead of $O(k^2)$:
1. **Complementary Counting:** Total pairs of nodes = $\frac{n(n - 1)}{2}$. Pairs *within* component $i$ = $\frac{s_i(s_i - 1)}{2}$.
   $$\text{Unreachable Pairs} = \frac{n(n - 1)}{2} - \sum_{i=1}^{k} \frac{s_i(s_i - 1)}{2}$$
2. **Prefix Sum Accumulation:** Each new component of size $s_i$ pairs with all `remaining = n - seen_so_far - s_i` nodes, or `ans += s_i * (n - s_i)` divided by 2!

### Step-by-Step Approach
1. Initialize a DSU of size `n` tracking `size[root]`.
2. Union every `[u, v]` in `edges`.
3. Collect all root sizes (`i == find(i)`).
4. Return `n * (n - 1) // 2 - sum(s * (s - 1) // 2 for s in component_sizes)`.

### Annotated Python Solution
```python
from typing import List

class Solution:
    def countPairs(self, n: int, edges: List[List[int]]) -> int:
        parent = list(range(n))
        size = [1] * n

        def find(x: int) -> int:
            while parent[x] != x:
                parent[x] = parent[parent[x]]
                x = parent[x]
            return x

        for u, v in edges:
            ru, rv = find(u), find(v)
            if ru != rv:
                if size[ru] < size[rv]:
                    ru, rv = rv, ru
                parent[rv] = ru
                size[ru] += size[rv]

        total_pairs = n * (n - 1) // 2
        reachable_pairs = 0
        for i in range(n):
            if parent[i] == i:  # i is a component root
                s = size[i]
                reachable_pairs += s * (s - 1) // 2

        return total_pairs - reachable_pairs
```

### Complexity & Takeaway
* **Time:** $O(V + E \cdot \alpha(V))$ — near linear, avoids $O(k^2)$ component pairing.
* **Space:** $O(V)$ — DSU arrays only (no adjacency list needed!).
* **Pattern Trigger:** *"Sum of products $s_i \cdot s_j$ across all pairs of components"* $\implies$ use complementary counting `n*(n-1)//2 - sum(s*(s-1)//2)` or running prefix sum.

---

## 14. LC 2076 — Process Restricted Friend Requests
**Difficulty:** Hard | **Pattern:** DSU with Speculative Conflict Checking

### Problem Summary
There are $n$ people ($0$ to $n-1$). You are given `restrictions`, where `[x, y]` means `x` and `y` can **never** become friends (directly or indirectly). You process `requests` one by one in order: if merging `u` and `v`'s friend groups violates **any** restriction, reject it (`False`); otherwise merge them permanently (`True`). Return the boolean results array.
*Constraints:* $2 \le n \le 1000$, $0 \le \text{len(restrictions)} \le 1000$, $1 \le \text{len(requests)} \le 1000$.

### Why Naive Fails / The Trap
You might think: *"Just build a graph of accepted requests and run BFS to see if `x` and `y` become connected."* That's $O(Q \cdot (V + E))$ per request, plus you'd have to undo edges on failure. Worse, people sometimes check `restrictions` only against `u` and `v` directly—forgetting that merging component $A$ and component $B$ connects **everyone** in $A$ to **everyone** in $B$!

### Intuition & Mental Model
Suppose `u` belongs to DSU root `ru` and `v` belongs to DSU root `rv`.
- If `ru == rv`, they are already in the same friend group $\implies$ automatically `True`!
- Otherwise, merging `ru` and `rv` merges *only* those two sets.
When does merging `ru` and `rv` violate a restriction `[x, y]`?
Let `rx = find(x)` and `ry = find(y)`. Before the merge, we already know `rx != ry` (no past merge violated restrictions). After merging `ru` and `rv`, `x` and `y` would end up in the same component **if and only if** one of them is in `ru` and the other is in `rv`:
$$(\text{rx} == \text{ru} \text{ and } \text{ry} == \text{rv}) \quad \text{or} \quad (\text{rx} == \text{rv} \text{ and } \text{ry} == \text{ru})$$
We check this **before** mutating `parent`! No rollback needed!

### Step-by-Step Approach
1. Initialize DSU of size `n`.
2. For each `[u, v]` in `requests`:
   - `ru, rv = find(u), find(v)`
   - If `ru == rv`: append `True` and continue.
   - Check all `[x, y]` in `restrictions`: if `{find(x), find(y)} == {ru, rv}`, mark invalid and break.
   - If valid: union `ru` and `rv`, append `True`; else append `False`.

### Annotated Python Solution
```python
from typing import List

class Solution:
    def friendRequests(
        self, n: int, restrictions: List[List[int]], requests: List[List[int]]
    ) -> List[bool]:
        parent = list(range(n))
        rank = [0] * n

        def find(x: int) -> int:
            while parent[x] != x:
                parent[x] = parent[parent[x]]
                x = parent[x]
            return x

        ans = []
        for u, v in requests:
            ru, rv = find(u), find(v)
            if ru == rv:
                ans.append(True)
                continue

            # Speculatively test whether merging {ru, rv} unites any forbidden pair
            allowed = True
            for x, y in restrictions:
                rx, ry = find(x), find(y)
                if (rx == ru and ry == rv) or (rx == rv and ry == ru):
                    allowed = False
                    break

            if allowed:
                if rank[ru] < rank[rv]:
                    ru, rv = rv, ru
                parent[rv] = ru
                if rank[ru] == rank[rv]:
                    rank[ru] += 1
            ans.append(allowed)

        return ans
```

### Complexity & Takeaway
* **Time:** $O(Q \cdot R \cdot \alpha(n))$ — at most $10^6$ fast operations for $Q, R \le 1000$.
* **Space:** $O(n)$ — just DSU arrays.
* **Pattern Trigger:** *"Dynamic merges with forbidden pairs"* $\implies$ test `{find(x), find(y)} == {find(u), find(v)}` before mutating DSU.

---

## 15. LC 2092 — Find All People With Secret
**Difficulty:** Hard | **Pattern:** Temporal Graph Batching + Resettable DSU

### Problem Summary
There are $n$ people ($0$ to $n-1$). At time `0`, person `0` and `firstPerson` know a secret. `meetings[i] = [x, y, time]` means `x` and `y` meet at `time` and instantaneously share the secret if either knows it. **Multiple meetings can happen at the exact same timestamp**, so a secret can chain across multiple meetings within the same timestamp! Return all people who know the secret after all meetings.
*Constraints:* $2 \le n \le 10^5$, $1 \le \text{len(meetings)} \le 10^5$.

### Why Naive Fails / The Trap
1. **Trap 1 (Ignoring simultaneous chains):** If at `t = 5` we have `[1, 2, 5]` and `[0, 1, 5]` in that order, processing meetings one-by-one fails unless you group all meetings at `t = 5` together!
2. **Trap 2 (Permanently merging people who don't know the secret):** Suppose at `t = 5`, `[3, 4, 5]` meet, and neither knows the secret yet. Then at `t = 10`, `[0, 3, 10]` meet. Person `4` must **NOT** learn the secret at `t = 10` because their meeting with `3` happened *before* `3` knew it!

### Intuition & Mental Model
Group meetings by timestamp in ascending order. For each timestamp batch $T$:
1. Union every `(x, y)` meeting at time $T$ inside our DSU.
2. Any person `p` in this batch who is now connected to `find(0)` **learns the secret** (and stays merged with `0`'s component permanently!).
3. Any person `p` in this batch who is **NOT** connected to `find(0)` did **not** learn the secret at time $T$—so we **reset** `parent[p] = p`! Because we only reset participants of batch $T$ that aren't in `0`'s group, we never touch earlier secret-holders, and we erase all transient `t = T` edges that had no secret!

### Step-by-Step Approach
1. Sort `meetings` by `time` (`x[2]`).
2. Initialize DSU `parent = list(range(n))` and `union(0, firstPerson)`.
3. Loop through `meetings` in slices of equal timestamp `t`:
   - Collect `participants = set()` while calling `union(x, y)` for all meetings in the slice.
   - Compute `secret_root = find(0)`.
   - For each `p` in `participants`: if `find(p) != secret_root`, reset `parent[p] = p` (and `size[p] = 1` if using size).
4. After all slices, compute `secret_root = find(0)` and return `[i for i in range(n) if find(i) == secret_root]`.
   - *Subtle bug check:* Always compare against `find(0)`, **not** `0`, because `union` might make `firstPerson` or someone else the root of `0`'s component!

### Annotated Python Solution
```python
from typing import List

class Solution:
    def findAllPeople(
        self, n: int, meetings: List[List[int]], firstPerson: int
    ) -> List[int]:
        meetings.sort(key=lambda m: m[2])

        parent = list(range(n))

        def find(x: int) -> int:
            while parent[x] != x:
                parent[x] = parent[parent[x]]
                x = parent[x]
            return x

        def union(a: int, b: int) -> None:
            ra, rb = find(a), find(b)
            if ra != rb:
                parent[rb] = ra

        union(0, firstPerson)

        i, m = 0, len(meetings)
        while i < m:
            t = meetings[i][2]
            participants = []
            while i < m and meetings[i][2] == t:
                x, y, _ = meetings[i]
                union(x, y)
                participants.append(x)
                participants.append(y)
                i += 1

            # Crucial: compare against find(0), and reset anyone NOT connected to secret!
            secret_root = find(0)
            for p in participants:
                if find(p) != secret_root:
                    parent[p] = p

        secret_root = find(0)
        return [p for p in range(n) if find(p) == secret_root]
```

### Complexity & Takeaway
* **Time:** $O(M \log M + N + M \alpha(N))$ — sorting meetings dominates; each meeting participant is reset at most once per meeting.
* **Space:** $O(N + M)$ — DSU + temporary batch list (and sort stack).
* **Pattern Trigger:** *"Time-stamped / temporary edges where connectivity only matters within the same timestamp"* $\implies$ sort by time, process equal-time batches in DSU, and **reset** non-qualifying nodes afterward.

---

## 16. LC 2709 — Greatest Common Divisor Traversal
**Difficulty:** Hard | **Pattern:** Prime-Factor Bipartite Hub + DSU

### Problem Summary
Given a 0-indexed integer array `nums`, you can jump between indices `i` and `j` ($i \ne j$) if $\gcd(\text{nums}[i], \text{nums}[j]) > 1$. Return `True` if you can travel between **every** pair of indices (the graph is a single connected component), else `False`.
*Constraints:* $1 \le \text{len(nums)} \le 10^5$, $1 \le \text{nums}[i] \le 10^5$.

### Why Naive Fails / The Trap
Checking all pairs `(i, j)` for $\gcd(\text{nums}[i], \text{nums}[j]) > 1$ takes $O(N^2 \log A) \approx 10^{10}$ operations $\implies$ instant TLE!
Also, **watch the `n == 1` vs `1 in nums` edge case:**
- If `nums = [1]`: `n == 1`, there are **zero** pairs $i < j$, so the answer is **`True`**!
- If `n > 1` and `1 in nums`: since $\gcd(1, x) = 1$, that `1` can never connect to anything, so the answer is immediately **`False`**!

### Intuition & Mental Model
Two numbers share $\gcd > 1$ **if and only if they share at least one prime factor $p$**!
Instead of connecting every pair of indices directly (which creates up to $N^2$ edges), create a **virtual hub node** for each prime factor `p` (or map each prime `p` to the *first* index `first_idx[p]` that had factor `p`!).
- Suppose index `0` has value `6` ($2 \times 3$): `first[2] = 0`, `first[3] = 0`.
- Index `1` has value `15` ($3 \times 5$): prime `3` was already seen at `0` $\implies$ `union(1, 0)`! Prime `5` is new $\implies$ `first[5] = 1`.
- Index `2` has value `10` ($2 \times 5$): `union(2, first[2])` and `union(2, first[5])`.
Every number $\le 10^5$ has **at most 6 distinct prime factors** ($2 \cdot 3 \cdot 5 \cdot 7 \cdot 11 \cdot 13 \cdot 17 > 10^5$), so each element triggers at most 6 `union`s!

### Step-by-Step Approach
1. Handle `n == 1` (`True`) and `1 in nums` (`False`).
2. Precompute Smallest Prime Factor (`spf`) up to `max(nums)` using a sieve (or factorize each unique number via trial division up to $\sqrt{x}$).
3. Maintain `first_seen = {}` mapping prime `p -> first index` and a DSU of size `n` (with `components = n`).
4. For each index `i`, factorize `nums[i]` into distinct primes `p`:
   - If `p` is in `first_seen`: `union(i, first_seen[p])`.
   - Else: `first_seen[p] = i`.
5. Return `components == 1`.

### Annotated Python Solution
```python
from typing import List

class Solution:
    def canTraverseAllPairs(self, nums: List[int]) -> bool:
        n = len(nums)
        if n == 1:
            return True
        if 1 in nums:
            return False

        max_val = max(nums)
        # Sieve for Smallest Prime Factor (SPF) for fast O(log x) factorization
        spf = list(range(max_val + 1))
        for i in range(2, int(max_val ** 0.5) + 1):
            if spf[i] == i:
                for j in range(i * i, max_val + 1, i):
                    if spf[j] == j:
                        spf[j] = i

        parent = list(range(n))
        size = [1] * n
        components = n

        def find(x: int) -> int:
            while parent[x] != x:
                parent[x] = parent[parent[x]]
                x = parent[x]
            return x

        def union(a: int, b: int) -> None:
            nonlocal components
            ra, rb = find(a), find(b)
            if ra != rb:
                if size[ra] < size[rb]:
                    ra, rb = rb, ra
                parent[rb] = ra
                size[ra] += size[rb]
                components -= 1

        first_idx = {}
        for i, val in enumerate(nums):
            x = val
            while x > 1:
                p = spf[x]
                if p in first_idx:
                    union(i, first_idx[p])
                else:
                    first_idx[p] = i
                while x % p == 0:
                    x //= p

        return components == 1
```

### Complexity & Takeaway
* **Time:** $O(M \log \log M + N \log M \cdot \alpha(N))$ where $M = \max(\text{nums})$.
* **Space:** $O(M + N)$ — `spf` table + DSU.
* **Pattern Trigger:** *"Implicit graph where nodes connect if they share an attribute (prime factor, bit, row/col, email)"* $\implies$ **star/hub trick**: link nodes to the *first representative* of each shared attribute instead of linking all pairs!

---

# Tier 5: Advanced Shortest Paths & Cycle Structures

---

## 17. LC 2045 — Second Minimum Time to Reach Destination
**Difficulty:** Hard | **Pattern:** K-Shortest BFS (`dist1`, `dist2`) + Cycle Wait Math

### Problem Summary
You are given a connected undirected graph with $n$ vertices ($1$ to $n$). Every edge takes `time` minutes to cross. Every vertex has a traffic signal that switches simultaneously between **green** and **red** every `change` minutes (green during `[0, change)`, red during `[change, 2*change)`, green `[2*change, 3*change)`, ...). You can enter a vertex on red, wait if leaving on red, and **may revisit vertices/edges**. Return the **strictly second minimum time** to go from `1` to `n`.
*Constraints:* $2 \le n \le 10^4$, $n - 1 \le \text{len(edges)} \le \min(2 \cdot 10^4, n(n-1)/2)$.

### Why Naive Fails / The Trap
1. **Strictly second minimum:** If the shortest path takes `10` minutes via two different routes (`10` and `10`), the answer is **NOT** `10`! You need the smallest time $> 10$.
2. **Visiting nodes more than twice:** If you only track a `visited` boolean, you can't reach `n` a second time. If you allow unlimited visits, BFS loops forever.
3. **Why is BFS enough (no Dijkstra heap needed)?** Every edge takes the **exact same `time`**! And traffic-light waiting is a **monotonic** function of arrival time (arriving earlier can never make you depart *later*!). Thus, a path with fewer edges *always* arrives at or before a path with more edges! Standard `deque` BFS already pops states in non-decreasing arrival time!

### Intuition & Mental Model
For each node $v$, we only ever need to remember its **best arrival time (`dist1[v]`)** and its **strictly second-best arrival time (`dist2[v]`)**.
Why never a 3rd? Because any 3rd distinct arrival time at `v` can at best produce a 3rd-best path to `n` (never needed for 1st or 2nd!).
**Traffic Light Math:**
When you arrive at node `u` at time `t`, which phase is the light in?
Compute `phase = t // change`.
- If `phase` is **even** (`phase % 2 == 0`), the light is **green** $\implies$ leave immediately at `t`.
- If `phase` is **odd** (`phase % 2 == 1`), the light is **red** $\implies$ wait until the next green boundary `(phase + 1) * change`.

### Step-by-Step Approach
1. Build adjacency list `adj` (`1..n`).
2. Initialize `dist1 = [inf]*(n+1)`, `dist2 = [inf]*(n+1)`, `dist1[1] = 0`.
3. Queue stores `(u, t)` starting with `[(1, 0)]`.
4. When popping `(u, t)`:
   - Compute departure time `depart`: if `(t // change) % 2 == 1`, `depart = (t // change + 1) * change`, else `t`.
   - `arrival = depart + time`.
   - For each neighbor `v`:
     - If `arrival < dist1[v]`: shift `dist2[v] = dist1[v]`, `dist1[v] = arrival`, push `(v, arrival)`.
     - Else if `dist1[v] < arrival < dist2[v]`: set `dist2[v] = arrival`, push `(v, arrival)`.
       *(Notice the strict `<` prevents duplicates of `dist1[v]` or `dist2[v]` from clogging the queue!)*
5. Return `dist2[n]`.

### Annotated Python Solution
```python
from collections import deque
from typing import List

class Solution:
    def secondMinimum(
        self, n: int, edges: List[List[int]], time: int, change: int
    ) -> int:
        adj = [[] for _ in range(n + 1)]
        for u, v in edges:
            adj[u].append(v)
            adj[v].append(u)

        INF = float("inf")
        dist1 = [INF] * (n + 1)
        dist2 = [INF] * (n + 1)
        dist1[1] = 0

        q = deque([(1, 0)])  # (node, arrival_time)

        while q:
            u, t = q.popleft()

            # Traffic light check: odd intervals [change, 2*change) are RED
            if (t // change) % 2 == 1:
                depart = (t // change + 1) * change
            else:
                depart = t

            arrival = depart + time

            for v in adj[u]:
                if arrival < dist1[v]:
                    dist2[v] = dist1[v]
                    dist1[v] = arrival
                    q.append((v, arrival))
                elif dist1[v] < arrival < dist2[v]:
                    dist2[v] = arrival
                    q.append((v, arrival))
                    # Shortcut: once dist2[n] is set in BFS, it's guaranteed optimal
                    if v == n:
                        return dist2[n]

        return dist2[n]
```

### Complexity & Takeaway
* **Time:** $O(V + E)$ — each node enters the queue at most **twice** (once for `dist1`, once for `dist2`).
* **Space:** $O(V + E)$ — adjacency list, `dist1`, `dist2`, queue.
* **Pattern Trigger:** *"Strictly 2nd shortest path"* $\implies$ maintain `(dist1, dist2)` per node with strict inequality `dist1[v] < new_d < dist2[v]` (every node enters queue $\le 2$ times).

---

## 18. LC 2203 — Minimum Weighted Subgraph With the Required Paths
**Difficulty:** Hard | **Pattern:** Meet-in-the-Middle + Reverse Graph Dijkstra

### Problem Summary
Given a **directed weighted** graph with $n$ nodes ($0$ to $n-1$) and three nodes `src1`, `src2`, `dest`, find the **minimum total weight of a subgraph** such that `dest` is reachable from both `src1` and `src2`. Return `-1` if impossible.
*Constraints:* $3 \le n \le 10^5$, $0 \le \text{len(edges)} \le 10^5$.

### Why Naive Fails / The Trap
Running Dijkstra from `src1` to `dest` and from `src2` to `dest` independently and adding them **OVERCOUNTS shared edges**!
Suppose `src1 -> X` costs `2`, `src2 -> X` costs `2`, and `X -> dest` costs `100`.
Independent shortest paths pay `100` **twice** (`102 + 102 = 204`).
In a subgraph, you only have to buy the edge(s) `X -> dest` **once**, so the true cost is `2 + 2 + 100 = 104`!

### Intuition & Mental Model
Think about the shape of *any* optimal subgraph reaching `dest` from both `src1` and `src2`:
Their paths can stay separate for a while, merge at some intermediate junction node **`x`** (note: `x` could even be `src1`, `src2`, or `dest`!), and share a single path from `x` to `dest`!
*(Wait: could two optimal paths split apart and merge again later? If they split after `x`, picking the cheaper branch between `x` and `dest` is strictly cheaper and still connects both! So the optimal subgraph is ALWAYS a "Y-shape" centered at some node `x`!)*

So for a candidate meeting point `x`, the total cost is:
$$\text{cost}(x) = \text{dist}(\text{src1} \to x) + \text{dist}(\text{src2} \to x) + \text{dist}(x \to \text{dest})$$
How do we compute $\text{dist}(x \to \text{dest})$ for **all** $n$ nodes $x$ at once?
**Reverse all edges** in the graph (`u -> v` becomes `v -> u`), and run **one single Dijkstra from `dest`**!
Then take $\min_{x=0}^{n-1} (\text{d1}[x] + \text{d2}[x] + \text{d\_rev}[x])$.

### Step-by-Step Approach
1. Build forward graph `g` and reversed graph `rev_g`.
2. Run Dijkstra 3 times:
   - `d1 = dijkstra(src1, g)`
   - `d2 = dijkstra(src2, g)`
   - `d_dest = dijkstra(dest, rev_g)`
3. Take `min(d1[x] + d2[x] + d_dest[x] for x in range(n))`.
4. Return `-1` if `ans == inf`, else `ans`.

### Annotated Python Solution
```python
import heapq
from typing import List

class Solution:
    def minimumWeight(
        self, n: int, edges: List[List[int]], src1: int, src2: int, dest: int
    ) -> int:
        g = [[] for _ in range(n)]
        rev_g = [[] for _ in range(n)]
        for u, v, w in edges:
            g[u].append((v, w))
            rev_g[v].append((u, w))

        def dijkstra(start: int, graph: List[List[tuple]]) -> List[float]:
            INF = float("inf")
            dist = [INF] * n
            dist[start] = 0
            pq = [(0, start)]
            while pq:
                d, u = heapq.heappop(pq)
                if d > dist[u]:
                    continue
                for v, w in graph[u]:
                    nd = d + w
                    if nd < dist[v]:
                        dist[v] = nd
                        heapq.heappush(pq, (nd, v))
            return dist

        d1 = dijkstra(src1, g)
        d2 = dijkstra(src2, g)
        d_dest = dijkstra(dest, rev_g)

        ans = min(d1[x] + d2[x] + d_dest[x] for x in range(n))
        return -1 if ans == float("inf") else ans
```

### Complexity & Takeaway
* **Time:** $O((V + E) \log V)$ — just 3 runs of Dijkstra!
* **Space:** $O(V + E)$ — forward + reverse adjacency lists and 3 distance arrays.
* **Pattern Trigger:** *"Two sources merging into one destination without double-counting shared path"* $\implies$ **Y-shaped junction `x` + Reverse Graph Dijkstra from `dest`**.

---

## 19. LC 2577 — Minimum Time to Visit a Cell In a Grid
**Difficulty:** Hard | **Pattern:** Parity Dijkstra (Ping-Pong Waiting)

### Problem Summary
Given an $m \times n$ grid of non-negative integers where `grid[r][c]` is the **minimum time** at which you are allowed to enter cell `(r, c)`. You start at `(0, 0)` at time `t = 0` and must move 4-directionally every second (each move takes 1 second; **you cannot stay in place**). Return the minimum time to reach `(m - 1, n - 1)`, or `-1` if impossible.
*Constraints:* $2 \le m, n \le 1000$, `grid[0][0] == 0`.

### Why Naive Fails / The Trap
1. **Can't stand still, so how do you wait?** By bouncing back and forth (`(r, c) -> prev -> (r, c)`), which adds **+2 seconds** per bounce!
2. **When is it impossible?** Only if you are trapped at `(0, 0)` on turn 1 (`grid[0][1] > 1 and grid[1][0] > 1`). As soon as you can take **at least 1 step** from `(0, 0)`, you forever have a visited neighbor to bounce back and forth with—so you can stall arbitrarily long and **every cell in the grid becomes reachable**!

### Intuition & Mental Model
Suppose you are at `(r, c)` at time `t` and want to reach neighbor `(nr, nc)` whose unlock time is `req = grid[nr][nc]`.
- **Case 1 (`t + 1 >= req`):** You step right in at `t + 1`.
- **Case 2 (`t + 1 < req`):** You must bounce back and forth on an adjacent cell `k` times (`+2k` seconds), then step into `(nr, nc)` (`+1` second).
  Your arrival time is `t + 2k + 1`.
  Notice the **parity**: `t + 2k + 1` ALWAYS has the **opposite parity** to `t`!
  - If `(req - t)` is **odd** (meaning `req` has opposite parity to `t`), you can land on `(nr, nc)` at **exact time `req`**!
  - If `(req - t)` is **even** (meaning `req` has the *same* parity as `t`), you cannot hit `req` directly; the earliest valid time after `req` with opposite parity is **`req + 1`**!

Putting both cases into one crisp formula:
$$\text{wait} = 1 \text{ if } (\text{req} - t) \% 2 == 0 \text{ else } 0, \qquad nt = \max(t + 1, \text{req} + \text{wait})$$
Once `nt` depends solely on `t` monotonically, **Dijkstra** finds the optimal arrival time at `(m - 1, n - 1)`!

### Step-by-Step Approach
1. Early exit: if `grid[0][1] > 1 and grid[1][0] > 1`, return `-1`.
2. Initialize Dijkstra `pq = [(0, 0, 0)]` and `dist` matrix (or `visited` matrix—first pop in Dijkstra is optimal!).
3. Pop `(t, r, c)`. If `(r, c) == (m - 1, n - 1)`, return `t`.
4. For each 4-neighbor `(nr, nc)`: compute `nt = max(t + 1, grid[nr][nc] + (1 if (grid[nr][nc] - t) % 2 == 0 else 0))`, push if `nt < dist[nr][nc]`.

### Annotated Python Solution
```python
import heapq
from typing import List

class Solution:
    def minimumTime(self, grid: List[List[int]]) -> int:
        # If both first steps are locked at t=1, we cannot bounce anywhere -> stuck
        if grid[0][1] > 1 and grid[1][0] > 1:
            return -1

        m, n = len(grid), len(grid[0])
        INF = float("inf")
        dist = [[INF] * n for _ in range(m)]
        dist[0][0] = 0

        pq = [(0, 0, 0)]  # (time, r, c)
        dirs = ((0, 1), (0, -1), (1, 0), (-1, 0))

        while pq:
            t, r, c = heapq.heappop(pq)
            if r == m - 1 and c == n - 1:
                return t
            if t > dist[r][c]:
                continue

            for dr, dc in dirs:
                nr, nc = r + dr, c + dc
                if 0 <= nr < m and 0 <= nc < n:
                    # Bouncing changes time by +2, so arrival parity is ALWAYS opposite to t.
                    # If grid[nr][nc] shares parity with t, earliest arrival is grid[nr][nc] + 1.
                    wait = 1 if (grid[nr][nc] - t) % 2 == 0 else 0
                    nt = max(t + 1, grid[nr][nc] + wait)
                    if nt < dist[nr][nc]:
                        dist[nr][nc] = nt
                        heapq.heappush(pq, (nt, nr, nc))

        return -1
```

### Complexity & Takeaway
* **Time:** $O(MN \log(MN))$ — standard grid Dijkstra.
* **Space:** $O(MN)$ — `dist` grid and priority queue.
* **Pattern Trigger:** *"Must keep moving every step + timed unlocks"* $\implies$ back-and-forth bouncing preserves `t % 2` parity, turning stalling into a parity-adjusted `max()`.

---

## 20. LC 2608 — Shortest Cycle in a Graph
**Difficulty:** Hard | **Pattern:** All-Roots BFS Cycle Detection

### Problem Summary
Given $n$ vertices ($0$ to $n-1$) and undirected `edges` (no self-loops, no duplicate edges), return the length of the **shortest cycle** in the graph, or `-1` if no cycle exists.
*Constraints:* $2 \le n \le 1000$, $1 \le \text{len(edges)} \le 1000$.

### Why Naive Fails / The Trap
**DFS back-edge length (`depth[u] - depth[v] + 1`) DOES NOT find the shortest cycle!**
Why? Because DFS can snake around a long chord before hitting a back-edge, whereas BFS explores vertices in **strictly increasing shortest-path distance** from the root `s`!
Also, if you run BFS from just *one* arbitrary root `s`, an edge `(u, v)` on a cycle that doesn't contain `s` gives `dist[u] + dist[v] + 1` which includes the tail from `s` to the cycle—overestimating the cycle length!

### Intuition & Mental Model
Run a fresh **BFS from every vertex `s` (`0` to `n - 1`)**, tracking both `dist[x]` and `parent[x]` in the BFS tree!
Why does this guarantee finding the exact shortest cycle?
Suppose the true shortest cycle $C$ has length $L$. Pick **any** node `s` on $C$, and consider the BFS started from `s`:
- As BFS expands outward from `s` in two directions around $C$, both halves meet at an edge `(u, v)` on the far side of $C$.
- Because `dist[u]` and `dist[v]` are the shortest distances from `s` to `u` and `v`, and `v != parent[u]`, the sum `dist[u] + dist[v] + 1` gives the cycle length $L$! (Could a shortcut make `dist[u]` smaller? Only if there were an even *shorter* cycle, contradicting $L$ being shortest!)

### Step-by-Step Approach
1. Build undirected adjacency list `adj`.
2. For `s` from `0` to `n - 1`:
   - Initialize `dist = [-1] * n`, `parent = [-1] * n`, `dist[s] = 0`, `q = deque([s])`.
   - Pop `u`. For each `v` in `adj[u]`:
     - If `dist[v] == -1`: `dist[v] = dist[u] + 1`, `parent[v] = u`, `q.append(v)`.
     - Else if `v != parent[u]`: we found a cycle of length `dist[u] + dist[v] + 1`! Update `ans = min(ans, dist[u] + dist[v] + 1)`.
3. Return `ans` if `ans != inf` else `-1`.

### Annotated Python Solution
```python
from collections import deque
from typing import List

class Solution:
    def findShortestCycle(self, n: int, edges: List[List[int]]) -> int:
        adj = [[] for _ in range(n)]
        for u, v in edges:
            adj[u].append(v)
            adj[v].append(u)

        INF = float("inf")
        ans = INF

        # Run BFS from every node s; if s lies on the shortest cycle,
        # the two BFS waves around that cycle meet at dist[u] + dist[v] + 1 == cycle_len.
        for s in range(n):
            dist = [-1] * n
            parent = [-1] * n
            dist[s] = 0
            q = deque([s])

            while q:
                u = q.popleft()
                for v in adj[u]:
                    if dist[v] == -1:
                        dist[v] = dist[u] + 1
                        parent[v] = u
                        q.append(v)
                    elif v != parent[u]:
                        ans = min(ans, dist[u] + dist[v] + 1)

        return -1 if ans == INF else ans
```

### Complexity & Takeaway
* **Time:** $O(V(V + E))$ — for $V, E \le 1000$, at most $2 \cdot 10^6$ operations.
* **Space:** $O(V + E)$ — adjacency list and per-BFS `dist`/`parent` arrays.
* **Pattern Trigger:** *"Shortest cycle in an unweighted undirected graph (girth)"* $\implies$ **BFS from every node**, NOT DFS!

---

# Tier 6: Boss Level — Functional Graphs, Eulerian Paths & Tree-DSU

---

## 21. LC 2360 — Longest Cycle in a Graph
**Difficulty:** Hard | **Pattern:** Functional Graph Timestamping (Iterative $O(N)$)

### Problem Summary
You are given a directed graph of $n$ nodes ($0$ to $n-1$) where each node has **at most one outgoing edge**: `edges[i]` is the node `i` points to (or `-1` if none). Return the length of the **longest cycle** in the graph, or `-1` if no cycle exists.
*Constraints:* $2 \le n \le 10^5$.

### Why Naive Fails / The Trap
1. **Naive `O(N^2)`:** Resetting a `visited` set for every starting node takes $O(N^2)$ on a long chain (`0 -> 1 -> 2 -> ... -> N-1`) $\implies$ TLE!
2. **Naive global `visited` without path tracking:** Suppose walk 1 visits `0 -> 1 -> 2 -> 3` (no cycle). Walk 2 starts at `4 -> 2`: it sees `2` is already `visited`! Is `2` a cycle? **NO!** `2` belonged to an *earlier* walk, NOT the current walk!
3. **Recursion limit:** A chain of $10^5$ nodes crashes recursive Python DFS.

### Intuition & Mental Model
A graph where every node has $\text{out-degree} \le 1$ is called a **Functional Graph**.
Notice its geometry: **every node can belong to at most ONE cycle** (since it only has 1 outgoing edge, it can never branch into two cycles!). Every component is just "trees/chains funneling into at most one cycle."

So we use a **global monotonic clock `time`** (`visit_time[u]`):
- Before starting a walk from an unvisited node `i`, record `start_time = time`.
- Walk forward `u -> edges[u] -> ...`, assigning `visit_time[u] = time` and incrementing `time += 1`.
- Stop when `u == -1` OR `visit_time[u] != 0`:
  - If `visit_time[u] >= start_time`: we hit a node visited **during THIS exact walk**! That's a cycle of length `time - visit_time[u]`!
  - If `visit_time[u] < start_time`: we merged into a path already explored by an **earlier** walk—stop immediately, zero wasted work!

### Step-by-Step Approach
1. Maintain `visit_time = [0] * n` and `clock = 1`.
2. Loop `i` from `0` to `n - 1`:
   - If `visit_time[i] != 0`, skip.
   - Set `start_time = clock`, `u = i`.
   - While `u != -1` and `visit_time[u] == 0`:
     - `visit_time[u] = clock`
     - `clock += 1`
     - `u = edges[u]`
   - If `u != -1` and `visit_time[u] >= start_time`:
     - `ans = max(ans, clock - visit_time[u])`

### Annotated Python Solution
```python
from typing import List

class Solution:
    def longestCycle(self, edges: List[int]) -> int:
        n = len(edges)
        visit_time = [0] * n
        clock = 1
        ans = -1

        for i in range(n):
            if visit_time[i] != 0:
                continue

            start_time = clock
            u = i
            # Iterative walk: out-degree <= 1 means there are no branches!
            while u != -1 and visit_time[u] == 0:
                visit_time[u] = clock
                clock += 1
                u = edges[u]

            # If we stopped at a node stamped during THIS walk (>= start_time), it's a cycle!
            if u != -1 and visit_time[u] >= start_time:
                ans = max(ans, clock - visit_time[u])

        return ans
```

### Complexity & Takeaway
* **Time:** $O(N)$ — each node is stamped **at most once** across the entire algorithm!
* **Space:** $O(N)$ — just `visit_time` (no recursion stack, no adjacency list).
* **Pattern Trigger:** *"Every node has at most 1 outgoing edge (`edges[i]`)"* $\implies$ **Functional Graph**: iterative walk + global `visit_time` vs. `start_time` solves cycles in strict $O(N)$.

---

## 22. LC 2127 — Maximum Employees to Be Invited to a Meeting
**Difficulty:** Hard | **Pattern:** Functional Graph Decomposition (Kahn's Peeling + 2-Cycle Chains)

### Problem Summary
There are $n$ employees ($0$ to $n-1$). Employee `i` will attend only if seated next to `favorite[i]` (`favorite[i] != i`). You want to seat the **maximum number of employees** around a **circular table** such that everyone sits next to their favorite person.
*Constraints:* $2 \le n \le 10^5$.

### Why Naive Fails / The Trap
Many people find the longest cycle and stop—**AND FAIL!**
Why? Look at a **2-cycle** (`A <-> B`):
`A` wants `B`, and `B` wants `A`. Once `A` and `B` sit next to each other, **both are already satisfied!**
Now suppose `X -> Y -> A` and `Z -> B`.
You can seat them in a line segment: `X — Y — A — B — Z`!
- `X` sits next to `Y` (satisfied!)
- `Y` sits next to `A` (satisfied!)
- `A` sits next to `B` (satisfied!)
- `B` sits next to `A` (satisfied!)
- `Z` sits next to `B` (satisfied!)
**And unlike a cycle of length $\ge 3$**, you can put **ALL independent 2-cycle chains** around the same circular table side-by-side (`[chain1-A-B-chain2] + [chain3-C-D-chain4]`), because the endpoints `X` and `Z` don't care who sits on their *other* side!

### Intuition & Mental Model
Draw the functional graph `i -> favorite[i]`. Every component is a cycle with incoming trees/chains. There are **only two possible valid seating structures**:
1. **A single pure cycle of length $\ge 3$:** Everyone in the cycle is happy, and **nobody outside the cycle can join** (because every node in a cycle of length $\ge 3$ needs its predecessor *and* successor around it—wait: its favorite is in the cycle, and any tree tail pointing into a cycle node `c` can't steal `c`'s other seat without breaking the cycle? Actually `c` only needs ONE neighbor to be `favorite[c]`, which is already in the cycle, while a tail node `t` pointing to `c` needs to sit next to `c`, which forces `c` to sit next to `t`, breaking the cycle closure at `c`'s other side!). So a cycle of length $L \ge 3$ gives **exactly $L$** seats, and you can only pick **one** such cycle.
2. **Sum of ALL 2-cycles plus their longest incoming chains:** For every mutual pair `(u, v)` (`favorite[u] == v` and `favorite[v] == u`), we take `longest_chain_to[u] + longest_chain_to[v]`, and **sum across ALL 2-cycles**!

**How to compute `longest_chain_to[u]` and isolate cycles cleanly?**
Run **Kahn's Topological Sort**!
- Nodes with `in_degree == 0` are tree leaves.
- As Kahn's peels off leaves `u -> v = favorite[u]`, propagate `depth[v] = max(depth[v], depth[u] + 1)`.
- When Kahn's finishes, **ONLY cycle nodes still have `in_degree > 0`**! Every tree branch has already deposited its exact maximum chain length into the cycle node it attaches to!

### Step-by-Step Approach
1. Compute `in_degree[favorite[i]] += 1` for all `i`.
2. Initialize `depth = [1] * n` and queue `q = [i for i in range(n) if in_degree[i] == 0]`.
3. Run Kahn's algorithm: pop `u`, set `v = favorite[u]`, `depth[v] = max(depth[v], depth[u] + 1)`, decrement `in_degree[v]`, enqueue if `0`.
4. Now scan `i` from `0` to `n - 1`: any node with `in_degree[i] > 0` belongs to an unvisited cycle!
   - Walk the cycle setting `in_degree[curr] = 0` and counting `cycle_len`.
   - If `cycle_len == 2`: `two_cycle_sum += depth[i] + depth[favorite[i]]`.
   - Else (`cycle_len >= 3`): `max_cycle = max(max_cycle, cycle_len)`.
5. Return `max(max_cycle, two_cycle_sum)`.

### Annotated Python Solution
```python
from collections import deque
from typing import List

class Solution:
    def maximumInvitations(self, favorite: List[int]) -> int:
        n = len(favorite)
        in_degree = [0] * n
        for f in favorite:
            in_degree[f] += 1

        # depth[u] = longest chain ending at u (counting u itself)
        depth = [1] * n
        q = deque(i for i in range(n) if in_degree[i] == 0)

        # Phase 1: Peel off all non-cycle tree branches via Kahn's algorithm
        while q:
            u = q.popleft()
            v = favorite[u]
            if depth[u] + 1 > depth[v]:
                depth[v] = depth[u] + 1
            in_degree[v] -= 1
            if in_degree[v] == 0:
                q.append(v)

        # Phase 2: Only cycle nodes remain with in_degree > 0
        max_cycle = 0
        two_cycle_total = 0

        for i in range(n):
            if in_degree[i] == 0:
                continue

            cycle_len = 0
            curr = i
            while in_degree[curr] != 0:
                in_degree[curr] = 0
                cycle_len += 1
                curr = favorite[curr]

            if cycle_len == 2:
                # 2-cycles can all be combined with their longest incoming arms
                two_cycle_total += depth[i] + depth[favorite[i]]
            else:
                max_cycle = max(max_cycle, cycle_len)

        return max(max_cycle, two_cycle_total)
```

### Complexity & Takeaway
* **Time:** $O(N)$ — Kahn's visits every acyclic node once; cycle walk visits every cycle node once.
* **Space:** $O(N)$ — `in_degree`, `depth`, and `q`.
* **Pattern Trigger:** *"Functional graph where 2-cycles behave differently from $\ge 3$-cycles"* $\implies$ **Kahn's peeling** simultaneously computes longest incoming chain depths AND leaves *only* cycle nodes untouched!

---

## 23. LC 2097 — Valid Arrangement of Pairs
**Difficulty:** Hard | **Pattern:** Directed Eulerian Path (Hierholzer's Algorithm)

### Problem Summary
You are given `pairs` where `pairs[i] = [start_i, end_i]`. Rearrange all pairs in any valid order such that `pair[i][1] == pair[i + 1][0]` for every `i`. At least one valid arrangement is guaranteed to exist.
*Constraints:* $1 \le \text{len(pairs)} \le 10^5$, `0 <= start_i, end_i <= 10^9`.

### Why Naive Fails / The Trap
1. Backtracking over pairs is $O(E!)$ $\implies$ impossible for $E = 10^5$.
2. Greedy DFS ("just keep picking any next edge") **gets stuck in a dead end**! If you enter a cycle prematurely and burn through an edge, you might leave unvisited loops behind.
3. Value coordinates go up to $10^9$ $\implies$ use `defaultdict(list)`, NOT fixed-size arrays!

### Intuition & Mental Model
Treat every unique integer as a **node**, and every `[u, v]` pair as a **directed edge `u -> v`**.
Using every pair once in a chain means finding a **Directed Eulerian Path** (a walk that visits every **edge** exactly once)!

**1. Where must the Eulerian Path start?**
- In an Eulerian *circuit* (closed loop), every node has `out_degree == in_degree`. Any node with `out_degree > 0` works as start!
- In an Eulerian *path* (open trail), **exactly one** node has `out_degree[s] - in_degree[s] == 1` (extra outgoing edge $\implies$ MUST be the start!), and one node has `in_degree - out_degree == 1` (end).

**2. How does Hierholzer's Algorithm avoid getting stuck?**
Think of walking greedily until you hit a dead end (no unused outgoing edges left). Where MUST that dead end be? **At the end of the Eulerian path!**
Because every node except `end` has enough outgoing edges to leave whenever it enters, you can ONLY get stranded at the true finish!
So Hierholzer's uses a stack:
- While `adj[stack[-1]]` is non-empty, keep popping an edge and pushing the neighbor onto `stack`.
- When `stack[-1]` has **no outgoing edges left**, pop it from `stack` and append it to `route` (we've finalized the *tail* of the path!).
- Reverse `route` at the end and zip consecutive pairs!

### Step-by-Step Approach
1. Build `adj[u].append(v)`, `out_deg[u] += 1`, `in_deg[v] += 1`.
2. Find `start`: pick any `u` with `out_deg[u] - in_deg[u] == 1`; if none exists (Eulerian circuit), pick `pairs[0][0]`.
3. Iterative Hierholzer:
   - `stack = [start]`, `route = []`.
   - While `stack`:
     - If `adj[stack[-1]]`: push `adj[stack[-1]].pop()` onto `stack`.
     - Else: `route.append(stack.pop())`.
4. `route.reverse()` and return `[[route[i], route[i + 1]] for i in range(len(route) - 1)]`.

### Annotated Python Solution
```python
from collections import defaultdict
from typing import List

class Solution:
    def validArrangement(self, pairs: List[List[int]]) -> List[List[int]]:
        adj = defaultdict(list)
        in_deg = defaultdict(int)
        out_deg = defaultdict(int)

        for u, v in pairs:
            adj[u].append(v)
            out_deg[u] += 1
            in_deg[v] += 1

        # Start at node with out_deg - in_deg == 1 (Eulerian path),
        # or any node if it's an Eulerian circuit.
        start = pairs[0][0]
        for node in out_deg:
            if out_deg[node] - in_deg[node] == 1:
                start = node
                break

        # Iterative Hierholzer's Algorithm (avoids RecursionError for 10^5 edges)
        stack = [start]
        route = []
        while stack:
            curr = stack[-1]
            if adj[curr]:
                stack.append(adj[curr].pop())
            else:
                route.append(stack.pop())

        route.reverse()
        return [[route[i], route[i + 1]] for i in range(len(route) - 1)]
```

### Complexity & Takeaway
* **Time:** $O(V + E) = O(E)$ — every edge is pushed and popped once.
* **Space:** $O(E)$ — adjacency list, degree maps, stack, and output.
* **Pattern Trigger:** *"Use every edge/pair/domino exactly once in a chain"* $\implies$ **Eulerian Path (Hierholzer's Algorithm)**.

---

## 24. LC 2421 — Number of Good Paths
**Difficulty:** Hard | **Pattern:** Value-Ordered DSU on a Tree

### Problem Summary
Given a **tree** with $n$ nodes ($0$ to $n-1$) where node `i` has value `vals[i]`. A **good path** is a simple path where:
1. Starting and ending nodes have the **same value**.
2. All nodes along the path have values **$\le$** the starting/ending value.
Return the total number of distinct good paths (note: single-node paths of length 0 count, so answer is at least $n$).
*Constraints:* $1 \le n \le 3 \cdot 10^4$, $0 \le \text{vals}[i] \le 10^5$.

### Why Naive Fails / The Trap
Running DFS from every node stops at values $> \text{vals}[\text{start}]$, which is still $O(N^2)$ on a star or equal-value tree (`vals = [1, 1, ..., 1]`) $\implies$ TLE!

### Intuition & Mental Model
Think of **"flooding the tree from lowest elevation to highest elevation"**!
Suppose we sort nodes by `vals[u]` ascending and activate them in increasing batches of value `v`:
- When we are currently at elevation `v`, **only nodes with value $\le v$ have been activated and unioned in our DSU!**
- Therefore, **no node with value $> v$ exists in any DSU component yet!**
- That means two nodes `a` and `b` both having `vals[a] == vals[b] == v` can reach each other using ONLY nodes $\le v$ **if and only if they currently lie in the SAME DSU component!**
- If a DSU component currently contains $c$ nodes of value `v`, how many new multi-node good paths of value `v` are formed within that component? Exactly $\binom{c}{2} = \frac{c(c - 1)}{2}$!

### Step-by-Step Approach
1. Build adjacency list storing only edges `u -> v` where `vals[v] <= vals[u]` (or iterate over `adj[u]` checking `if vals[nei] <= vals[u]`).
2. Group node indices by value: `groups[val].append(u)`.
3. Initialize DSU of size `n` and `ans = n` (all single-node paths).
4. For `v` in `sorted(groups.keys())`:
   - For each `u` in `groups[v]`: for each neighbor `nei` with `vals[nei] <= v`, `union(u, nei)`.
   - Count how many nodes in `groups[v]` belong to each DSU root: `cnt = Counter(find(u) for u in groups[v])`.
   - For each count `c`: `ans += c * (c - 1) // 2`.
5. Return `ans`.

### Annotated Python Solution
```python
from collections import Counter, defaultdict
from typing import List

class Solution:
    def numberOfGoodPaths(self, vals: List[int], edges: List[List[int]]) -> int:
        n = len(vals)
        adj = [[] for _ in range(n)]
        for u, v in edges:
            adj[u].append(v)
            adj[v].append(u)

        groups = defaultdict(list)
        for i, v in enumerate(vals):
            groups[v].append(i)

        parent = list(range(n))
        size = [1] * n

        def find(x: int) -> int:
            while parent[x] != x:
                parent[x] = parent[parent[x]]
                x = parent[x]
            return x

        def union(a: int, b: int) -> None:
            ra, rb = find(a), find(b)
            if ra != rb:
                if size[ra] < size[rb]:
                    ra, rb = rb, ra
                parent[rb] = ra
                size[ra] += size[rb]

        ans = n  # Every single node is a trivial good path

        # Activate nodes in strictly increasing value order
        for v in sorted(groups.keys()):
            nodes = groups[v]
            for u in nodes:
                for nei in adj[u]:
                    # Only connect to neighbors <= v (already active or in current batch)
                    if vals[nei] <= v:
                        union(u, nei)

            # Nodes of value v in the same DSU component can reach each other
            # without ever stepping through any node > v!
            comp_counts = Counter(find(u) for u in nodes)
            for c in comp_counts.values():
                ans += c * (c - 1) // 2

        return ans
```

### Complexity & Takeaway
* **Time:** $O(N \log N + N \cdot \alpha(N))$ — sorting distinct node values dominates; each edge is unioned at most once.
* **Space:** $O(N)$ — tree adjacency list, `groups`, and DSU.
* **Pattern Trigger:** *"Paths constrained by max/min node or edge weight along the path"* $\implies$ **sort by threshold + sweep incrementally with DSU** (Kruskal-style offline ordering).

---

## 25. LC 2493 — Divide Nodes Into the Maximum Number of Groups
**Difficulty:** Hard | **Pattern:** Bipartite Verification + Max BFS Diameter per Component

### Problem Summary
Given an undirected graph with $n$ nodes ($1$ to $n$) and `edges`, partition all nodes into $m$ groups (numbered $1$ to $m$) such that for **every** edge `[a, b]`, `|group[a] - group[b]| == 1`. Maximize $m$, or return `-1` if impossible.
*Constraints:* $1 \le n \le 500$, $1 \le \text{len(edges)} \le 10^4$.

### Why Naive Fails / The Trap
1. **When is it impossible?** `|group[a] - group[b]| == 1` forces adjacent nodes to alternate parity (`odd` vs `even` group IDs)! That means **the graph MUST be bipartite** (no odd-length cycles!).
2. **Picking an arbitrary BFS root per component fails!** Consider a chain `1 - 2 - 3`.
   - BFS from middle node `2` gives groups `{2}` and `{1, 3}` $\implies$ `2` groups.
   - BFS from endpoint `1` gives `{1}`, `{2}`, `{3}` $\implies$ `3` groups!
   So within each component, you must try **every** node as the BFS starting root (`group 1`) and take the **maximum** BFS depth!

### Intuition & Mental Model
Break the problem into two clean facts:
1. **Bipartiteness Gate:** Check if every connected component is 2-colorable. If any component contains an odd cycle, return `-1`.
2. **Component Independence:** Because there are no edges *between* different connected components, if component $C_1$ can be partitioned into $k_1$ consecutive groups `[1..k1]` and component $C_2$ into $k_2$ groups, we can shift $C_2$'s groups to `[k1 + 1 .. k1 + k2]`! So the global answer is simply the **sum** of the best number of groups for each component!
3. **Why is $\max_{u \in C} \text{BFS\_levels}(u)$ always achievable and optimal?**
   - *Achievable:* In any bipartite graph, BFS layers `dist[x]` satisfy `|dist[a] - dist[b]| <= 1` (BFS property) AND `dist[a] % 2 != dist[b] % 2` (bipartite property), so `|dist[a] - dist[b]| == 1` holds for **every** edge!
   - *Optimal:* If the farthest node from `u` has shortest path distance $D$, then `|group[u] - group[farthest]| <= D`, so you can never stretch a component across more than $\max_{u, v} \text{dist}(u, v) + 1$ groups!

### Step-by-Step Approach
1. Build adjacency list `adj` (`1..n`).
2. Iterate `i` from `1` to `n` to discover connected components and simultaneously verify bipartiteness with 2-coloring (`color[x] in {0, 1}`). Return `-1` on any color conflict.
3. For each connected component `comp`:
   - Run BFS from every node `u` in `comp` to find `max_depth(u)` (starting at depth `1`).
   - Add `max(max_depth(u) for u in comp)` to `total_groups`.
4. Return `total_groups`.

### Annotated Python Solution
```python
from collections import deque
from typing import List

class Solution:
    def magnificentSets(self, n: int, edges: List[List[int]]) -> int:
        adj = [[] for _ in range(n + 1)]
        for u, v in edges:
            adj[u].append(v)
            adj[v].append(u)

        color = [-1] * (n + 1)
        components = []

        # Phase 1: Split into connected components & check bipartiteness (no odd cycles)
        for i in range(1, n + 1):
            if color[i] != -1:
                continue
            color[i] = 0
            q = deque([i])
            comp = [i]
            while q:
                u = q.popleft()
                for v in adj[u]:
                    if color[v] == -1:
                        color[v] = 1 - color[u]
                        q.append(v)
                        comp.append(v)
                    elif color[v] == color[u]:
                        return -1  # Odd cycle found -> impossible!
            components.append(comp)

        # Stamp array avoids re-allocating visited/dist arrays across 500 BFS calls
        seen = [0] * (n + 1)
        stamp = 0

        def bfs_depth(start: int) -> int:
            nonlocal stamp
            stamp += 1
            seen[start] = stamp
            q = deque([start])
            levels = 0
            while q:
                levels += 1
                for _ in range(len(q)):
                    u = q.popleft()
                    for v in adj[u]:
                        if seen[v] != stamp:
                            seen[v] = stamp
                            q.append(v)
            return levels

        # Phase 2: Sum the maximum BFS diameter (+1) across each independent component
        total_groups = 0
        for comp in components:
            total_groups += max(bfs_depth(u) for u in comp)

        return total_groups
```

### Complexity & Takeaway
* **Time:** $O(V(V + E))$ — $n \le 500, E \le 10^4 \implies \le 5 \cdot 10^6$ fast operations.
* **Space:** $O(V + E)$ — adjacency list, `color`, `seen`, and BFS queue.
* **Pattern Trigger:** *"Assign consecutive integer labels with `|label[u] - label[v]| == 1`"* $\implies$ **Bipartiteness check + max BFS tree depth per component**.

---

## Mastery Checklist & Study Strategy

- [ ] **Tier 1 (Warm-up):** Solve #1–#4 without looking at solutions. Focus on *degree algebra* and *when a path collapses to a component*.
- [ ] **Tier 2 (DAGs):** Solve #5–#8. Be able to write Kahn's algorithm from memory in under 2 minutes.
- [ ] **Tier 3 (Shortest Paths):** Solve #9–#12. Know when to swap Dijkstra for 0-1 BFS (`deque`), and when to prune inside relaxation.
- [ ] **Tier 4 (DSU):** Solve #13–#16. Internalize *resettable DSU* (#15) and *virtual hub nodes* (#16).
- [ ] **Tier 5 (Tricky Paths & Cycles):** Solve #17–#20. Re-derive the reverse-graph Y-junction (#18) and parity bounce formula (#19) on paper.
- [ ] **Tier 6 (Bosses):** Solve #21–#25. Master *functional graph peeling* (#22), *Hierholzer* (#23), and *offline value-ordered DSU* (#24).
