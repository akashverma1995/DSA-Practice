# Complete Visual & Interactive Trees Guide (Basic to Advanced)

> [!TIP]
> **How to use this guide:** Study the Mermaid tree diagrams, trace the recursive/iterative dry runs, and test yourself with the collapsible **Checkpoint Quizzes** before opening [trees-practice.ipynb](file:///d:/Akash-Data/DSA/NEW%20DSA/DSA/Practice/DSA-Practice/Trees/trees-practice.ipynb) to code!

---

## Quick Decision Flowchart: Which Tree Pattern Should I Use?

```mermaid
flowchart TD
    Start["Start: Tree Problem"] --> Q1{"Need Level-by-Level / Views / Min Depth?"}
    Q1 -->|Yes| BFS["Use BFS (Queue): Level-Order / Right View"]
    Q1 -->|No| Q2{"Is it a Binary Search Tree (BST)?"}
    Q2 -->|Yes| BST["Use BST Property (left < root < right) or Inorder"]
    Q2 -->|No| Q3{"Need Subtree Info (Height, Diameter, LCA, Max Path)?"}
    Q3 -->|Yes| Post["Use Postorder DFS (Bottom-Up)"]
    Q3 -->|No| Q4{"Need Path from Root / State Passed Down?"}
    Q4 -->|Yes| Pre["Use Preorder DFS (Top-Down)"]
    Q4 -->|No| Q5{"Prefix / String Matching?"}
    Q5 -->|Yes| Trie["Use Trie (Prefix Tree)"]
    Q5 -->|No| DFS["Standard DFS"]
```

---

## 1. Tree Basics & Types

A **Tree** is a connected, acyclic undirected graph with $N$ nodes and $N - 1$ edges. In interviews, we almost always work with **Rooted Binary Trees** (each node has at most 2 children: `left` and `right`).

### Key Terminology

```mermaid
flowchart TD
    1["1 (Root, Depth=0, Height=2)"] --> 2["2 (Internal, Depth=1)"]
    1 --> 3["3 (Leaf, Depth=1, Height=0)"]
    2 --> 4["4 (Leaf, Depth=2, Height=0)"]
    2 --> 5["5 (Leaf, Depth=2, Height=0)"]
```

- **Depth:** Distance from the **root** down to a node (Root has depth `0`).
- **Height:** Longest path from a node down to a **leaf** (Leaf has height `0`).

### Common Binary Tree Types

```mermaid
flowchart TD
    subgraph Full["Full Binary Tree (0 or 2 children)"]
        F1((1)) --> F2((2))
        F1 --> F3((3))
        F2 --> F4((4))
        F2 --> F5((5))
    end

    subgraph Complete["Complete Binary Tree (filled left-to-right)"]
        C1((1)) --> C2((2))
        C1 --> C3((3))
        C2 --> C4((4))
        C2 --> C5((5))
        C3 --> C6((6))
    end

    subgraph BST["Binary Search Tree (left < root < right)"]
        B4((4)) --> B2((2))
        B4 --> B6((6))
        B2 --> B1((1))
        B2 --> B3((3))
        B6 --> B5((5))
        B6 --> B7((7))
    end
```

<details>
<summary><b>Checkpoint 1:</b> What is the maximum number of nodes at level $L$ (0-indexed), and what is the height of a balanced binary tree with $N$ nodes?</summary>

- Max nodes at level $L$: $2^L$.
- Height of a balanced binary tree with $N$ nodes: $O(\log N)$ (whereas a skewed tree has height $O(N)$).

</details>

---

## 2. Tree Traversals (DFS & BFS)

Consider this binary tree:

```mermaid
flowchart TD
    1((1)) --> 2((2))
    1 --> 3((3))
    2 --> 4((4))
    2 --> 5((5))
    3 --> 6((6))
    3 --> 7((7))
```

| Traversal | Order Rule | Output on Above Tree | Primary Interview Use Case |
| :--- | :--- | :--- | :--- |
| **Preorder (DFS)** | `Root -> Left -> Right` | `[1, 2, 4, 5, 3, 6, 7]` | Copying/serializing tree, top-down path problems |
| **Inorder (DFS)** | `Left -> Root -> Right` | `[4, 2, 5, 1, 6, 3, 7]` | **BST sorted order**, Kth smallest, validate BST |
| **Postorder (DFS)** | `Left -> Right -> Root` | `[4, 5, 2, 6, 7, 3, 1]` | **Bottom-up** height, diameter, deleting tree, LCA |
| **Level-Order (BFS)** | Level 0 $\to$ Level 1 $\to$ Level 2 | `[[1], [2, 3], [4, 5, 6, 7]]` | Shortest path/min depth, right side view, zigzag |

> [!IMPORTANT]
> **Recursion Space Complexity:** Even though DFS doesn't use an explicit queue, the recursion call stack takes $O(H)$ space, where $H$ is the tree height ($O(\log N)$ balanced, $O(N)$ worst-case skewed).

---

## 3. Core Bottom-Up Pattern (Postorder DFS)

Many medium/hard tree problems follow the same **Bottom-Up** template:
1. Ask `left` subtree for its answer.
2. Ask `right` subtree for its answer.
3. Combine them at `root` (and optionally update a global `ans`).

### Example: Diameter of Binary Tree (LC 543)
The **diameter** is the longest path between any two nodes (measured in edges). At any node, the longest path passing *through* it is `left_height + right_height`.

```mermaid
flowchart TD
    1["1 (L=2, R=1 -> path=3)"] --> 2["2 (L=1, R=1 -> path=2)"]
    1 --> 3["3 (L=0, R=0 -> path=0)"]
    2 --> 4["4 (leaf)"]
    2 --> 5["5 (leaf)"]
```

---

## 4. Lowest Common Ancestor (LCA)

The **LCA** of two nodes `p` and `q` is the deepest node that has both `p` and `q` as descendants.

```mermaid
flowchart TD
    3((3)) --> 5((5))
    3 --> 1((1))
    5 --> 6((6))
    5 --> 2((2))
    2 --> 7((7))
    2 --> 4((4))
```

- **LCA(6, 4) = 5** (since `6` is in left subtree of `5`, `4` is in right subtree of `5`).
- **LCA(5, 4) = 5** (a node can be a descendant of itself).

### BST Optimization (LC 235)
In a **BST**, you don't need to search both subtrees:
- If `p.val < root.val` and `q.val < root.val` $\to$ go **Left**.
- If `p.val > root.val` and `q.val > root.val` $\to$ go **Right**.
- Otherwise, `root` is the **split point** $\implies$ `root` is the LCA! ($O(H)$ time, $O(1)$ space iteratively).

---

## 5. Binary Search Tree (BST) Patterns

### Validate BST (LC 98) — Common Trap!

> [!WARNING]
> Checking only `left.val < root.val < right.val` at each node is **WRONG**!
> A node in the right subtree of `10` could be `5`, which is valid locally under `15` (`5 < 15`) but invalid globally because `5 < 10`.

```mermaid
flowchart TD
    10["10 (-inf, +inf)"] --> 5["5 (-inf, 10)"]
    10 --> 15["15 (10, +inf)"]
    15 --> 6["6 (10, 15) -> INVALID! 6 < 10"]
    15 --> 20["20 (15, +inf)"]
```

**Fix:** Pass `(low, high)` bounds down recursively, OR verify that **Inorder traversal** is strictly increasing!

---

## 6. Tree Construction & Serialization

### Build Tree from Preorder + Inorder (LC 105)
- **Preorder[0]** is always the **Root**.
- Find `Root` in **Inorder** at index `mid`:
  - Elements to the left of `mid` form the **Left Subtree**.
  - Elements to the right of `mid` form the **Right Subtree**.

```mermaid
flowchart LR
    Pre["Preorder: [3 | 9 | 20, 15, 7]"] --> Root["Root = 3"]
    In["Inorder: [9 | 3 | 15, 20, 7]"] --> Left["Left: [9]"]
    In --> Right["Right: [15, 20, 7]"]
```

<details>
<summary><b>Checkpoint 2:</b> Can you uniquely reconstruct a general binary tree from only Preorder and Postorder?</summary>

**No** (unless it is a Full Binary Tree where every node has 0 or 2 children). Without Inorder, you cannot tell whether a single child belongs to the left or right subtree.

</details>

---

## 7. Advanced: Max Path Sum & Trie (Prefix Tree)

### A. Binary Tree Maximum Path Sum (LC 124 — Hard)
At each node:
- **Global Max Update:** `left_gain + node.val + right_gain` (path bends through `node`).
- **Return to Parent:** `node.val + max(left_gain, right_gain)` (can only extend *one* branch upward!).
- Clamp negative gains to `0`: `max(dfs(child), 0)`.

### B. Trie (Prefix Tree) (LC 208)
Stores strings character-by-character for $O(L)$ insert, search, and prefix lookup (where $L$ is word length).

```mermaid
flowchart TD
    Root["(root)"] -->|a| A1((a))
    A1 -->|p| P1((p))
    P1 -->|p| P2["p (is_end=True: 'app')"]
    P2 -->|l| L1((l))
    L1 -->|e| E1["e (is_end=True: 'apple')"]
```

---

## 8. Top Interview Practice Roadmap

| Level | Problem | Pattern |
| :--- | :--- | :--- |
| **Basic** | Maximum Depth of Binary Tree (LC 104) | DFS / BFS |
| **Basic** | Invert Binary Tree (LC 226) | Preorder / Postorder DFS |
| **Basic** | Same Tree (LC 100) & Symmetric Tree (LC 101) | Simultaneous DFS |
| **Basic** | Binary Tree Level Order Traversal (LC 102) | BFS Queue |
| **Intermediate** | Diameter of Binary Tree (LC 543) | Bottom-Up Postorder |
| **Intermediate** | Balanced Binary Tree (LC 110) | Bottom-Up Height (`-1` sentinel) |
| **Intermediate** | Binary Tree Right Side View (LC 199) | BFS (last node per level) |
| **Intermediate** | Lowest Common Ancestor of BT (LC 236) | Postorder DFS |
| **Intermediate** | Validate Binary Search Tree (LC 98) | Range Bounds `(low, high)` |
| **Intermediate** | Kth Smallest Element in a BST (LC 230) | Iterative Inorder |
| **Intermediate** | Construct BT from Preorder & Inorder (LC 105) | Divide & Conquer + HashMap |
| **Intermediate** | Implement Trie (Prefix Tree) (LC 208) | Trie |
| **Advanced** | Binary Tree Maximum Path Sum (LC 124) | Bottom-Up Gain + Global Max |
| **Advanced** | Serialize and Deserialize Binary Tree (LC 297) | Preorder / BFS with `#` nulls |
| **Advanced** | Vertical Order Traversal (LC 987) | BFS + `(col, row)` Sorting |
