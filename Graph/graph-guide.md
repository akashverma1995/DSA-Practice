# Complete Visual & Interactive Graph Guide (Basic to Advanced)

> [!TIP]
> **How to use this guide:** Study the visual Mermaid diagrams, trace the step-by-step dry runs, and test yourself with the collapsible **Checkpoint Quizzes** before opening [graph-practice.ipynb](file:///d:/Akash-Data/DSA/NEW%20DSA/DSA/Practice/DSA-Practice/Graph/graph-practice.ipynb) to code!

---

## Quick Decision Flowchart: Which Algorithm Should I Use?

```mermaid
flowchart TD
    Start["Start: Graph Problem"] --> Q1{"Need Shortest Path?"}
    Q1 -->|Yes| Q2{"Edge Weights?"}
    Q2 -->|"Unweighted (all 1)"| BFS["Use BFS: O(V + E)"]
    Q2 -->|"Only 0 and 1"| ZeroOne["Use 0-1 BFS (Deque): O(V + E)"]
    Q2 -->|"Non-negative (>= 0)"| Dijk["Use Dijkstra (Min-Heap): O((V + E) log V)"]
    Q2 -->|"Negative weights"| BF["Use Bellman-Ford: O(V * E)"]
    Q2 -->|"All-pairs (small V)"| FW["Use Floyd-Warshall: O(V^3)"]

    Q1 -->|No| Q3{"Need Ordering / Dependencies?"}
    Q3 -->|Yes| Topo["Topological Sort (Kahn's BFS / DFS)"]
    Q3 -->|No| Q4{"Dynamic Connectivity / Grouping?"}
    Q4 -->|Yes| DSU["Union-Find (DSU) or DFS Components"]
    Q4 -->|No| Q5{"Connect All Nodes Min Cost?"}
    Q5 -->|Yes| MST["Kruskal's or Prim's MST"]
    Q5 -->|No| Trav["Standard BFS / DFS / Tarjan's"]
```

---

## 1. Graph Basics & Visual Types

A **Graph** $G = (V, E)$ consists of **Vertices ($V$)** and **Edges ($E$)**.

### Visual Comparison of Graph Types

#### A. Undirected vs. Directed vs. Weighted vs. DAG

```mermaid
flowchart LR
    subgraph Undirected["Undirected Graph"]
        U0((0)) --- U1((1))
        U1 --- U2((2))
        U2 --- U0
    end

    subgraph Directed["Directed Graph (Cycle)"]
        D0((0)) --> D1((1))
        D1 --> D2((2))
        D2 --> D0
    end

    subgraph Weighted["Weighted Graph"]
        W0((0)) -- "4" --> W1((1))
        W0 -- "1" --> W2((2))
        W2 -- "2" --> W1
    end

    subgraph DAG["DAG (Directed Acyclic)"]
        A((A)) --> B((B))
        A --> C((C))
        B --> D((D))
        C --> D
    end
```

| Type | Edge Rule | Typical Interview Examples |
| :--- | :--- | :--- |
| **Undirected** | $(u, v) \iff (v, u)$ | Friendships, Islands, Connected Components |
| **Directed (Digraph)** | $u \to v$ (one-way) | Followers, Web links, State machines |
| **Weighted** | Each edge has cost $w$ | Road networks, Flight prices, Network delay |
| **DAG** | Directed + **no cycles** | Course prerequisites, Build dependencies |

<details>
<summary><b>Checkpoint 1:</b> Can a tree be a DAG? What makes a connected undirected graph a tree?</summary>

- **Yes!** If you orient all edges of a rooted tree away from the root, it is a DAG.
- A connected undirected graph with $V$ vertices is a **Tree** iff it has **no cycles** (which means it has exactly $V - 1$ edges).

</details>

---

## 2. Graph Representations

Consider this undirected graph:

```mermaid
graph LR
    0((0)) --- 1((1))
    0 --- 2((2))
    1 --- 3((3))
    2 --- 3
    3 --- 4((4))
```

### A. Adjacency List (Default Choice in Interviews)
```text
0 -> [1, 2]
1 -> [0, 3]
2 -> [0, 3]
3 -> [1, 2, 4]
4 -> [3]
```

### B. Adjacency Matrix
```text
    0  1  2  3  4
0 [ 0, 1, 1, 0, 0 ]
1 [ 1, 0, 0, 1, 0 ]
2 [ 1, 0, 0, 1, 0 ]
3 [ 0, 1, 1, 0, 1 ]
4 [ 0, 0, 0, 1, 0 ]
```

| Representation | Space | Check Edge $(u, v)$ | Iterate Neighbors | Best Used For |
| :--- | :--- | :--- | :--- | :--- |
| **Adjacency List** | $O(V + E)$ | $O(\text{deg}(u))$ | $O(\text{deg}(u))$ | Sparse graphs (95% of interviews) |
| **Adjacency Matrix** | $O(V^2)$ | $O(1)$ | $O(V)$ | Dense graphs, Floyd-Warshall |
| **Edge List** | $O(E)$ | $O(E)$ | $O(E)$ | Kruskal's MST, Bellman-Ford |

---

## 3. Core Traversals: BFS vs. DFS

### Breadth-First Search (BFS) — Level by Level
Uses a **Queue (`deque`)**. Visits all nodes at distance $d$ before distance $d + 1$.

```mermaid
flowchart LR
    L0["Level 0: 0"] --> L1a["Level 1: 1"]
    L0 --> L1b["Level 1: 2"]
    L1a --> L2["Level 2: 3"]
    L1b --> L2
    L2 --> L3["Level 3: 4"]
```

**Dry Run from `0`:**
1. `queue = [0]`, `visited = {0}`
2. Pop `0` $\to$ push `1, 2` $\implies$ `queue = [1, 2]`
3. Pop `1` $\to$ push `3` $\implies$ `queue = [2, 3]`
4. Pop `2` $\to$ `3` already visited $\implies$ `queue = [3]`
5. Pop `3` $\to$ push `4` $\implies$ `queue = [4]`
6. Pop `4` $\to$ done! **Order:** `[0, 1, 2, 3, 4]`

> [!IMPORTANT]
> Always mark a node **visited when pushing it into the queue**, not when popping it! Otherwise the same node can be enqueued multiple times, causing $O(V^2)$ blowups or TLE.

---

### Depth-First Search (DFS) — Deepest First
Uses **Recursion (Call Stack)** or an explicit **Stack**.

```mermaid
flowchart TD
    0((0)) -->|"1st"| 1((1))
    1 -->|"2nd"| 3((3))
    3 -->|"3rd"| 2((2))
    3 -->|"4th (after backtrack)"| 4((4))
```

**Order from `0`:** `0 -> 1 -> 3 -> 2 -> (backtrack to 3) -> 4`

<details>
<summary><b>Checkpoint 2:</b> Why is BFS preferred over DFS for shortest path in an unweighted graph?</summary>

BFS explores nodes in strictly non-decreasing order of distance from the source, so the **first time** it reaches the target is guaranteed to be the shortest path. DFS might reach the target via a long, winding path first.

</details>

---

## 4. Grid as a Graph (Implicit Graph)

Every cell `(r, c)` in a 2D grid connects to its 4 neighbors:

```mermaid
flowchart TD
    Top["(r - 1, c)"] --- Center["(r, c)"]
    Left["(r, c - 1)"] --- Center
    Center --- Right["(r, c + 1)"]
    Center --- Bottom["(r + 1, c)"]
```

### Multi-Source BFS Pattern (e.g., Rotting Oranges)
Instead of running BFS from each rotten orange one by one, **push ALL initially rotten oranges into the queue at $t = 0$**:
- Minute 0: All `2`s in queue
- Minute 1: All adjacent `1`s rot simultaneously
- Minute 2: Next layer of `1`s rot

---

## 5. Cycle Detection

### A. Undirected Graph (Parent Tracking)
If neighbor `v` of `u` is already visited and `v != parent`, a cycle exists!

```mermaid
graph LR
    0((0)) --- 1((1))
    1 --- 2((2))
    2 -. "Back-edge to 0 (0 != parent 1)" .-> 0
```

### B. Directed Graph (3-State DFS)
Track `state[node]`:
- `0` = Unvisited
- `1` = **Visiting** (currently on recursion stack)
- `2` = **Visited** (completely explored)

```mermaid
flowchart LR
    0["0 (State: 1 Visiting)"] --> 1["1 (State: 1 Visiting)"]
    1 --> 2["2 (State: 1 Visiting)"]
    2 -. "Sees State 1 -> CYCLE!" .-> 0
```

> [!WARNING]
> In a directed graph, seeing an already-visited node with `state == 2` is **NOT** a cycle (it's just a cross-edge or forward-edge, like in a diamond DAG `0 -> 1 -> 3` and `0 -> 2 -> 3`). Only `state == 1` indicates a cycle!

---

## 6. Topological Sort (Kahn's Algorithm)

A **Topological Ordering** puts every prerequisite `u` before `v` for all directed edges `u -> v`.

```mermaid
flowchart LR
    0["0 (in=0)"] --> 1["1 (in=1)"]
    0 --> 2["2 (in=1)"]
    1 --> 3["3 (in=2)"]
    2 --> 3
```

**Kahn's Step-by-Step Trace:**
1. Initial `in_degree`: `{0: 0, 1: 1, 2: 1, 3: 2}` $\to$ `queue = [0]`
2. Pop `0` $\to$ decrement `1, 2` $\to$ `in_degree[1]=0, in_degree[2]=0` $\to$ `queue = [1, 2]`
3. Pop `1` $\to$ decrement `3` (`in_degree[3]=1`)
4. Pop `2` $\to$ decrement `3` (`in_degree[3]=0`) $\to$ `queue = [3]`
5. Pop `3` $\to$ **Order:** `[0, 1, 2, 3]`

<details>
<summary><b>Checkpoint 3:</b> What happens in Kahn's Algorithm if the graph has a cycle?</summary>

Nodes inside (or reachable only from) the cycle will never reach `in_degree == 0`. Thus, the loop finishes with `len(order) < n`, which immediately tells you a **cycle exists**!

</details>

---

## 7. Bipartite Graph Check (2-Coloring)

A graph is **Bipartite** if you can color every node with 2 colors (Blue / Orange) such that no edge connects two nodes of the same color.

```mermaid
flowchart LR
    subgraph Bipartite["Bipartite (Even Cycle - Valid)"]
        B0["0 (Blue)"] --- B1["1 (Orange)"]
        B1 --- B2["2 (Blue)"]
        B2 --- B3["3 (Orange)"]
        B3 --- B0
    end

    subgraph NonBipartite["Not Bipartite (Odd Cycle - Conflict)"]
        N0["0 (Blue)"] --- N1["1 (Orange)"]
        N1 --- N2["2 (Blue)"]
        N2 -. "Conflict! Blue --- Blue" .- N0
    end
```

---

## 8. Disjoint Set Union (Union-Find)

Union-Find maintains connected components as trees and flattens them with **Path Compression**:

```mermaid
flowchart TD
    subgraph Before["Before Path Compression: find(3)"]
        R0((0)) --> R1((1))
        R1 --> R2((2))
        R2 --> R3((3))
    end

    subgraph After["After Path Compression: find(3)"]
        A0((0)) --> A1((1))
        A0 --> A2((2))
        A0 --> A3((3))
    end
```

- **Time per operation:** $O(\alpha(N)) \approx O(1)$ amortized.
- **Cycle Detection in Undirected Graph:** If `find(u) == find(v)` before `union(u, v)`, adding `(u, v)` creates a cycle!

---

## 9. Shortest Path: Dijkstra vs. Bellman-Ford

### Dijkstra's Algorithm (Non-Negative Weights)

```mermaid
flowchart LR
    0((0)) -- "4" --> 1((1))
    0 -- "1" --> 2((2))
    2 -- "2" --> 1
    1 -- "1" --> 3((3))
    2 -- "5" --> 3
```

**Dry Run from `0`:**
| Step | Popped `(dist, node)` | `dist` array `[0, 1, 2, 3]` | Min-Heap `pq` |
| :--- | :--- | :--- | :--- |
| Init | — | `[0, inf, inf, inf]` | `[(0, 0)]` |
| 1 | `(0, 0)` | `[0, 4, 1, inf]` | `[(1, 2), (4, 1)]` |
| 2 | `(1, 2)` | `[0, 3, 1, 6]` | `[(3, 1), (4, 1), (6, 3)]` |
| 3 | `(3, 1)` | `[0, 3, 1, 4]` | `[(4, 1), (4, 3), (6, 3)]` |
| 4 | `(4, 1)` | Skip (`4 > dist[1]=3`) | `[(4, 3), (6, 3)]` |
| 5 | `(4, 3)` | `[0, 3, 1, 4]` | `[(6, 3)]` |

<details>
<summary><b>Checkpoint 4:</b> Why does Dijkstra fail on negative edge weights, and what should you use instead?</summary>

Dijkstra assumes that once a node is popped with the minimum distance, no future path can ever make it shorter. A negative edge weight can break that greedy assumption by reducing the distance later. Use **Bellman-Ford** ($O(V \cdot E)$) for negative weights.

</details>

---

## 10. Minimum Spanning Tree (Kruskal's Algorithm)

Given a weighted undirected graph, pick $V - 1$ edges with **minimum total weight** and **no cycles**:

```mermaid
graph LR
    subgraph Original["All Edges"]
        O0((0)) -- "10" --- O1((1))
        O0 -- "6" --- O2((2))
        O0 -- "5" --- O3((3))
        O1 -- "15" --- O3
        O2 -- "4" --- O3
    end

    subgraph MST["Selected MST (Total = 19)"]
        M2((2)) -- "4" --- M3((3))
        M0((0)) -- "5" --- M3
        M0 -- "10" --- M1((1))
    end
```

**Sorted Edges:** `(2-3: 4)` $\checkmark$, `(0-3: 5)` $\checkmark$, `(0-2: 6)` $\times$ (cycle!), `(0-1: 10)` $\checkmark$ $\implies$ Done ($V-1 = 3$ edges).

---

## 11. Advanced: Tarjan's Bridges (Critical Connections)

A **Bridge** is an edge whose removal increases the number of connected components.
Condition for edge `u -> v` to be a bridge: `low[v] > disc[u]`.

```mermaid
graph LR
    0["0 (disc=0, low=0)"] --- 1["1 (disc=1, low=0)"]
    1 --- 2["2 (disc=2, low=0)"]
    2 --- 0
    1 == "BRIDGE (low[3]=3 > disc[1]=1)" ==> 3["3 (disc=3, low=3)"]
```

---

## 12. Top Interview Practice Roadmap

| Level | Problem | Pattern |
| :--- | :--- | :--- |
| **Basic** | Find if Path Exists in Graph (LC 1971) | BFS / DFS / DSU |
| **Basic** | Number of Provinces (LC 547) | Connected Components |
| **Basic** | Flood Fill (LC 733) | Grid DFS / BFS |
| **Basic** | Number of Islands (LC 200) | Grid DFS / BFS |
| **Intermediate** | Clone Graph (LC 133) | HashMap + DFS / BFS |
| **Intermediate** | Rotting Oranges (LC 994) | Multi-Source BFS |
| **Intermediate** | Is Graph Bipartite? (LC 785) | 2-Coloring BFS / DFS |
| **Intermediate** | Course Schedule I & II (LC 207, 210) | Cycle Detection & Kahn's |
| **Intermediate** | Pacific Atlantic Water Flow (LC 417) | Reverse Multi-Source DFS |
| **Intermediate** | Redundant Connection (LC 684) | Union-Find Cycle |
| **Intermediate** | Accounts Merge (LC 721) | Union-Find / DFS |
| **Advanced** | Network Delay Time (LC 743) | Dijkstra |
| **Advanced** | Path With Minimum Effort (LC 1631) | Dijkstra on Grid |
| **Advanced** | Cheapest Flights Within K Stops (LC 787) | Bellman-Ford / BFS |
| **Advanced** | Word Ladder (LC 127) | Shortest Path BFS |
| **Advanced** | Min Cost to Connect All Points (LC 1584) | Kruskal's / Prim's MST |
| **Advanced** | Alien Dictionary (LC 269) | Topological Sort |
| **Advanced** | Critical Connections in a Network (LC 1192) | Tarjan's Bridges |
