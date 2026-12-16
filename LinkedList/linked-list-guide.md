# Complete Visual & Interactive Linked List Guide (Basic to Advanced)

> [!TIP]
> **How to use this guide:** Study the Mermaid pattern diagrams, trace the dry runs, and test yourself with the collapsible **Checkpoint Quizzes** before opening [linked-list-practice.ipynb](file:///d:/Akash-Data/DSA/NEW%20DSA/DSA/Practice/DSA-Practice/LinkedList/linked-list-practice.ipynb) to code!

---

## Quick Decision Flowchart: Which Linked List Pattern Should I Use?

```mermaid
flowchart TD
    Start["Start: Linked List Problem"] --> Q1{"Cycle, Middle, or Kth from End?"}
    Q1 -->|Yes| FS["Fast & Slow Pointers O(N), O(1) space"]
    Q1 -->|No| Q2{"Reverse full list, sublist, or k-group?"}
    Q2 -->|Yes| Rev["3-Pointer In-Place Reversal (prev, curr, nxt)"]
    Q2 -->|No| Q3{"Head might be deleted/modified?"}
    Q3 -->|Yes| Dummy["Dummy (Sentinel) Node + One/Two Pointers"]
    Q3 -->|No| Q4{"Palindrome or Reorder List?"}
    Q4 -->|Yes| Comp["Find Middle + Reverse 2nd Half + Merge/Compare"]
    Q4 -->|No| Q5{"Merge K Sorted Lists?"}
    Q5 -->|Yes| Heap["Min-Heap or Divide & Conquer O(N log K)"]
    Q5 -->|No| Q6{"O(1) Get/Put + Eviction (LRU/LFU)?"}
    Q6 -->|Yes| DLL["Doubly Linked List + HashMap O(1)"]
    Q6 -->|No| Hash["HashMap (e.g. Random Pointer) / Two Pointers"]
```

---

## 1. Linked List Basics & Complexity

A **Linked List** stores elements in **non-contiguous nodes** connected by pointers (`next` for singly, `prev` & `next` for doubly). Unlike arrays, there is no $O(1)$ random access by index.

```mermaid
flowchart LR
    H(["head"]) --> N1["10 | next"] --> N2["20 | next"] --> N3["30 | next"] --> Null(["None"])
```

| Operation | Array (Dynamic) | Singly Linked List | Doubly Linked List |
| :--- | :--- | :--- | :--- |
| **Access `i`-th element** | $O(1)$ | $O(N)$ | $O(N)$ |
| **Insert / Delete at Head** | $O(N)$ | $O(1)$ | $O(1)$ |
| **Insert / Delete at Tail** | $O(1)$ amortized | $O(N)$ (or $O(1)$ with `tail`) | $O(1)$ (with `tail`) |
| **Delete a given node `node`** | $O(N)$ | $O(N)$ (need `prev`) | $O(1)$ (has `node.prev`) |
| **Search by value** | $O(N)$ | $O(N)$ | $O(N)$ |

> [!WARNING]
> **Always guard against `None` (`null`)!** Before reading `curr.next`, verify `curr is not None`. Also, never overwrite `curr.next` before saving it in a temporary variable (`nxt = curr.next`)—otherwise you lose the rest of the list!

---

## 2. The Dummy (Sentinel) Node Pattern

Whenever an operation might **delete, insert before, or replace `head`** (e.g., merging lists, removing elements, partitioning), create a `dummy` node before `head` and return `dummy.next`.

```mermaid
flowchart LR
    D["dummy (0)"] --> N1["1"] --> N2["2"] --> N3["6"] --> N4["3"] --> Null(["None"])
```

- **Why it works:** Every real node (including `head`) now has a non-null `prev` node, eliminating special-case `if curr == head` logic.
- **Classic Uses:** Merge Two Sorted Lists (LC 21), Remove Linked List Elements (LC 203), Add Two Numbers (LC 2), Partition List (LC 86).

---

## 3. Fast & Slow Pointers (Tortoise & Hare)

### A. Finding the Middle Node (LC 876)
Move `slow` by 1 step and `fast` by 2 steps. When `fast` reaches the end, `slow` is at the middle.
- `while fast and fast.next:` $\to$ on even-length `[1, 2, 3, 4]`, `slow` stops at `3` (second middle).
- `while fast.next and fast.next.next:` $\to$ on even-length `[1, 2, 3, 4]`, `slow` stops at `2` (first middle — useful before splitting a list!).

### B. Cycle Detection & Finding Cycle Start (LC 141 & LC 142)

```mermaid
flowchart LR
    H["head"] --> A["... (a steps) ..."] --> Entry["Cycle Entry"]
    Entry --> B["... (b steps) ..."] --> Meet["Meet Point"]
    Meet --> C["... (c steps) ..."] --> Entry
```

1. **Detect Cycle (LC 141):** Move `slow` (+1) and `fast` (+2). If `slow == fast`, a cycle exists. If `fast` hits `None`, no cycle.
2. **Find Cycle Start (LC 142):** After `slow == fast`, reset `slow = head`, then move **both** `slow` and `fast` by **1 step** at a time. They will meet at the **Cycle Entry**.

### C. K-th Node from the End (LC 19)
1. Attach `dummy = ListNode(0, head)` and set `slow = fast = dummy`.
2. Advance `fast` by `n + 1` steps so there is an `n`-node gap between `slow` and `fast`.
3. Move both 1 step until `fast` is `None`. Now `slow.next` is the target node to remove (`slow.next = slow.next.next`).

<details>
<summary><b>Checkpoint 1:</b> Why does resetting <code>slow = head</code> and moving both pointers 1 step at a time guarantee they meet at the cycle start?</summary>

When they first meet, `slow` has traveled $a + b$ steps and `fast` has traveled $2(a + b)$ steps. Since `fast` also traveled $a + b + kL$ (where $L = b + c$ is the cycle length and $k \ge 1$), we have:
$$2(a + b) = a + b + kL \implies a + b = kL \implies a = kL - b = (k - 1)L + c$$
So the distance from `head` to the Cycle Entry ($a$) equals the distance from the Meet Point to the Cycle Entry ($c$) modulo $L$. Moving both 1 step per turn makes them collide right at the Cycle Entry!

</details>

---

## 4. In-Place Reversal (3-Pointer Dance)

Reverse a singly linked list in $O(N)$ time and $O(1)$ space using `prev`, `curr`, and `nxt`:

```mermaid
flowchart LR
    P["prev"] -. "curr.next = prev" .- C["curr"] --> N["nxt = curr.next"] --> Rest["..."]
```

```python
prev, curr = None, head
while curr:
    nxt = curr.next      # 1. Save next node
    curr.next = prev     # 2. Reverse pointer
    prev = curr          # 3. Advance prev
    curr = nxt           # 4. Advance curr
return prev              # New head
```

**Dry Run on `[1 -> 2 -> 3 -> None]`:**

| Step | `prev` | `curr` | `nxt` | List State After Step |
| :--- | :--- | :--- | :--- | :--- |
| Init | `None` | `1` | — | `1 -> 2 -> 3 -> None` |
| 1 | `1` | `2` | `2` | `None <- 1` , `2 -> 3 -> None` |
| 2 | `2` | `3` | `3` | `None <- 1 <- 2` , `3 -> None` |
| 3 | `3` | `None` | `None` | `None <- 1 <- 2 <- 3` (return `3`) |

- **Reverse Sublist `[left, right]` (LC 92):** Walk `prev` to node `left - 1` (using a `dummy` node), then reverse `right - left + 1` nodes and reconnect the sublist ends.
- **Reverse Nodes in k-Group (LC 25):** Check if `k` nodes remain ahead; if so, reverse the group of `k` and stitch `group_prev.next` to the new group head.

---

## 5. Compound Patterns (Middle + Reverse + Merge)

Many medium/hard Linked List problems are simply **combinations** of the primitives above:

1. **Palindrome Linked List (LC 234):**
   - Find middle (`slow`) $\to$ Reverse second half $\to$ Compare first half and reversed second half node-by-node. ($O(N)$ time, $O(1)$ space).
2. **Reorder List (LC 143 — $L_0 \to L_n \to L_1 \to L_{n-1} \dots$):**
   - Find first middle $\to$ Split into two halves $\to$ Reverse second half $\to$ Interleave (zip) both halves.
3. **Intersection of Two Linked Lists (LC 160):**
   - Run `pA = headA`, `pB = headB`. When `pA` hits `None`, redirect to `headB`; when `pB` hits `None`, redirect to `headA`. Both travel $len(A) + len(B)$ steps and meet at the intersection (or `None`).

---

## 6. Merging K Sorted Lists & Deep Copy with Random Pointers

### A. Merge K Sorted Lists (LC 23)
- **Min-Heap Approach:** Push `(node.val, idx, node)` for each of the $K$ list heads into a min-heap (tie-break with `idx` since `ListNode` isn't comparable). Pop smallest, attach to `tail`, push `node.next`. **Time:** $O(N \log K)$, **Space:** $O(K)$.
- **Divide & Conquer Approach:** Pairwise merge lists in $\log K$ rounds. **Time:** $O(N \log K)$, **Space:** $O(1)$ iterative.

### B. Copy List with Random Pointer (LC 138)
- **HashMap ($O(N)$ space):** Pass 1 creates `old_to_copy[curr] = Node(curr.val)`. Pass 2 wires `copy.next` and `copy.random` using the map.
- **Interweaving ($O(1)$ space):** Insert each copy right after its original (`A -> A' -> B -> B'`), set `curr.next.random = curr.random.next`, then unweave into two lists.

---

## 7. Doubly Linked List + HashMap (LRU Cache — LC 146)

An **LRU (Least Recently Used) Cache** requires $O(1)$ `get(key)` and $O(1)$ `put(key, val)`.

```mermaid
flowchart LR
    HM["HashMap: key -> Node"] -.-> N1
    subgraph DLL["Doubly Linked List (Dummy Sentinels)"]
        L["left (LRU)"] <--> N1["k1: v1"] <--> N2["k2: v2"] <--> R["right (MRU)"]
    end
```

- **HashMap:** Maps `key -> Node` for $O(1)$ lookup.
- **Doubly Linked List:** Maintains recency order between two dummy sentinels `left` (LRU) and `right` (MRU).
  - `get(key)`: Lookup in map $\to$ `remove(node)` $\to$ `insert_at_right(node)`.
  - `put(key, val)`: If exists, `remove(node)` first. Insert new node at `right`. If `len(cache) > capacity`, evict `left.next` from both DLL and HashMap!

<details>
<summary><b>Checkpoint 2:</b> Why can't you use a Singly Linked List for an O(1) LRU Cache?</summary>

On `get(key)` or `put(key, val)` for an existing key, you look up `node` directly in the HashMap and must **remove it from the middle** of the list to move it to the MRU end. In a Singly Linked List, deleting an arbitrary node requires its `prev` pointer, which takes $O(N)$ traversal to find. A Doubly Linked List stores `node.prev`, making middle removal $O(1)$.

</details>

---

## 8. Top Interview Practice Roadmap

| Level | Problem | Pattern |
| :--- | :--- | :--- |
| **Basic** | Reverse Linked List (LC 206) | 3-Pointer In-Place Reversal |
| **Basic** | Merge Two Sorted Lists (LC 21) | Dummy Node + Two Pointers |
| **Basic** | Linked List Cycle (LC 141) | Fast & Slow Pointers |
| **Basic** | Middle of the Linked List (LC 876) | Fast & Slow Pointers |
| **Basic** | Remove Linked List Elements (LC 203) | Dummy Node |
| **Intermediate** | Remove Nth Node From End (LC 19) | Dummy Node + Fixed-Gap Two Pointers |
| **Intermediate** | Linked List Cycle II (LC 142) | Floyd's Cycle Detection |
| **Intermediate** | Palindrome Linked List (LC 234) | Middle + Reverse 2nd Half |
| **Intermediate** | Reorder List (LC 143) | Middle + Reverse + Interleave |
| **Intermediate** | Add Two Numbers (LC 2) | Dummy Node + Carry Simulation |
| **Intermediate** | Copy List with Random Pointer (LC 138) | HashMap / Node Interweaving |
| **Intermediate** | Intersection of Two Linked Lists (LC 160) | Two Pointers Head-Switching |
| **Advanced** | LRU Cache (LC 146) | Doubly Linked List + HashMap |
| **Advanced** | Merge k Sorted Lists (LC 23) | Min-Heap / Divide & Conquer |
| **Advanced** | Reverse Nodes in k-Group (LC 25) | Group Reversal + Stitching |
