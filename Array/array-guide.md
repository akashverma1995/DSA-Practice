# Complete Visual & Interactive Array Guide (Basic to Advanced)

> [!TIP]
> **How to use this guide:** Study the Mermaid pattern diagrams, trace the dry runs, and test yourself with the collapsible **Checkpoint Quizzes** before opening [array-interview-guide.ipynb](file:///d:/Akash-Data/DSA/NEW%20DSA/DSA/Practice/DSA-Practice/Array/array-interview-guide.ipynb) to code!

---

## Quick Decision Flowchart: Which Array Pattern Should I Use?

```mermaid
flowchart TD
    Start["Start: Array Problem"] --> Q1{"Is the Array Sorted?"}
    Q1 -->|Yes| Sorted["Binary Search O(log N) or Opposite Two Pointers O(N)"]
    Q1 -->|No| Q2{"Contiguous Subarray / Window?"}
    Q2 -->|Yes| Q3{"Fixed or Monotonic Condition?"}
    Q3 -->|Yes| SW["Sliding Window O(N)"]
    Q3 -->|"Negative numbers / Exact Sum K"| PS["Prefix Sum + HashMap O(N)"]
    Q3 -->|"Max Subarray Sum"| Kadane["Kadane's Algorithm O(N)"]

    Q2 -->|No| Q4{"Values in range 1..N or 0..N?"}
    Q4 -->|Yes| Cyclic["Cyclic Sort / Index Marking O(N), O(1) space"]
    Q4 -->|No| Q5{"Next Greater/Smaller or Area?"}
    Q5 -->|Yes| Mono["Monotonic Stack O(N)"]
    Q5 -->|No| Q6{"Intervals / Overlapping Ranges?"}
    Q6 -->|Yes| Intervals["Sort by Start + Merge O(N log N)"]
    Q6 -->|No| Hash["HashMap / Sorting / Two Pointers"]
```

---

## 1. Array Basics & Complexity

An **Array** stores elements in **contiguous memory**, giving $O(1)$ random access by index.

```mermaid
flowchart LR
    I0["idx 0: [10]"] --- I1["idx 1: [20]"] --- I2["idx 2: [30]"] --- I3["idx 3: [40]"] --- I4["idx 4: [50]"]
```

| Operation | Time Complexity | Why? |
| :--- | :--- | :--- |
| **Access `arr[i]`** | $O(1)$ | Direct offset calculation: `base + i * size` |
| **Append (Dynamic Array)** | $O(1)$ amortized | Occasional $O(N)$ resize (doubles capacity) |
| **Insert / Delete at Middle** | $O(N)$ | Must shift all subsequent elements |
| **Linear Search** | $O(N)$ | Check each element |
| **Binary Search (Sorted)** | $O(\log N)$ | Halve search space each step |

> [!WARNING]
> **Python `list.insert(0, x)` and `list.pop(0)` are $O(N)$!** If you need $O(1)$ pops from the front, use `collections.deque`.

---

## 2. Two Pointers (Opposite Ends & Fast/Slow)

### A. Opposite Ends (Sorted Array / Pair Sum / Container)
```mermaid
flowchart LR
    L["left -> [1]"] --- M1["[2]"] --- M2["[4]"] --- M3["[6]"] --- R["[8] <- right"]
```
- If `arr[left] + arr[right] < target` $\to$ `left += 1`
- If `arr[left] + arr[right] > target` $\to$ `right -= 1`

### B. Fast & Slow Pointers (In-Place Filtering)
- `slow` marks the boundary of valid elements kept so far.
- `fast` scans every element.

<details>
<summary><b>Checkpoint 1:</b> When can you use Opposite-End Two Pointers for Two Sum, and when must you use a HashMap instead?</summary>

- Use **Two Pointers** ($O(N)$ time, $O(1)$ space) when the array is **sorted** (or you only need values, not original indices).
- Use a **HashMap** ($O(N)$ time, $O(N)$ space) when the array is **unsorted** and you must return **original indices**.

</details>

---

## 3. Sliding Window (Fixed & Variable)

Used for **contiguous subarray** problems. Instead of recomputing from scratch ($O(N \cdot K)$), slide the window by adding `arr[right]` and removing `arr[left]`.

```mermaid
flowchart LR
    subgraph Window["Current Window [left ... right]"]
        W1["arr[left]"] --- W2["..."] --- W3["arr[right]"]
    end
    Prev["Dropped: arr[left-1]"] -.-> Window
    Window -.-> Next["Added: arr[right+1]"]
```

- **Fixed Window:** Move `left` and `right` together once `right - left + 1 == k`.
- **Variable Window:** Expand `right`; while condition is violated (or satisfied), shrink `left`.

---

## 4. Prefix Sum + HashMap (Subarray Sum = K)

```mermaid
flowchart LR
    A["arr: [1, 2, 3, -2, 5]"] --> P["prefix: [0, 1, 3, 6, 4, 9]"]
```

- **Range Sum $[L, R]$:** `prefix[R + 1] - prefix[L]` in $O(1)$!
- **Subarray Sum Equals K (LC 560):** If `curr_sum - k` has appeared `freq` times before, there are `freq` subarrays ending here with sum `k`! Works even with **negative numbers** (where Sliding Window fails!).

---

## 5. Kadane's Algorithm (Maximum Subarray Sum — LC 53)

At each element `x`, decide: **extend** the previous subarray or **start fresh** at `x`?
$$\text{curr} = \max(x, \text{curr} + x), \quad \text{best} = \max(\text{best}, \text{curr})$$

**Dry Run on `[-2, 1, -3, 4, -1, 2, 1, -5, 4]`:**
| `x` | `curr = max(x, curr + x)` | `best` |
| :--- | :--- | :--- |
| `-2` | `-2` | `-2` |
| `1` | `max(1, -1) = 1` | `1` |
| `-3` | `max(-3, -2) = -2` | `1` |
| `4` | `max(4, 2) = 4` | `4` |
| `-1` | `3` | `4` |
| `2` | `5` | `5` |
| `1` | `6` | **`6`** |

---

## 6. Dutch National Flag (3-Way Partitioning — LC 75)

Sort an array of `0`s, `1`s, and `2`s in **one pass** ($O(N)$ time, $O(1)$ space):

```mermaid
flowchart LR
    S0["[0 ... low-1]: All 0s"] --- S1["[low ... mid-1]: All 1s"] --- S2["[mid ... high]: Unsorted"] --- S3["[high+1 ... n-1]: All 2s"]
```

- `arr[mid] == 0`: swap `low, mid`; `low += 1`; `mid += 1`
- `arr[mid] == 1`: `mid += 1`
- `arr[mid] == 2`: swap `mid, high`; `high -= 1` (**do NOT increment `mid`**, because the swapped element from `high` hasn't been inspected yet!)

---

## 7. Boyer-Moore Voting & Cyclic Sort

### A. Boyer-Moore Majority Element ($> N/2$) (LC 169)
Maintain `candidate` and `count`. If `count == 0`, pick new `candidate`. Increment `count` if `num == candidate`, else decrement. Since the majority element appears $> N/2$ times, it always survives cancellation!

### B. Cyclic Sort (Values in `1..N`)
Place each number `x` at its home index `x - 1` by swapping until `arr[i] == arr[arr[i] - 1]`. Finds missing/duplicate numbers in $O(N)$ time, $O(1)$ space.

---

## 8. Monotonic Stack & Binary Search on Answer

### A. Monotonic Stack (Next Greater Element / Trapping Rain Water)
Keep a stack of indices in **decreasing** (or increasing) order. When a larger element arrives, pop smaller elements and resolve their "Next Greater" answer in $O(N)$ amortized time.

### B. Binary Search on Answer Space (LC 875 — Koko Eating Bananas)
When the answer lies in a monotonic range `[low, high]` (e.g., speed `1..max(piles)`), binary search on the **answer** and write a `can_finish(mid)` helper!

<details>
<summary><b>Checkpoint 2:</b> Why can't you use Sliding Window for "Subarray Sum Equals K" when the array contains negative numbers?</summary>

Sliding Window relies on **monotonicity**: expanding `right` increases the sum and shrinking `left` decreases it. With negative numbers, expanding `right` can decrease the sum, so you don't know when to shrink `left`. Use **Prefix Sum + HashMap** instead.

</details>

---

## 9. Top Interview Practice Roadmap

| Level | Problem | Pattern |
| :--- | :--- | :--- |
| **Basic** | Two Sum (LC 1) & Two Sum II (LC 167) | HashMap / Two Pointers |
| **Basic** | Best Time to Buy and Sell Stock (LC 121) | Running Min / Kadane |
| **Basic** | Move Zeroes (LC 283) & Remove Duplicates (LC 26) | Fast/Slow Two Pointers |
| **Basic** | Majority Element (LC 169) | Boyer-Moore Voting |
| **Intermediate** | Maximum Subarray (LC 53) | Kadane's Algorithm |
| **Intermediate** | Product of Array Except Self (LC 238) | Prefix & Suffix Products |
| **Intermediate** | Sort Colors (LC 75) | Dutch National Flag |
| **Intermediate** | Container With Most Water (LC 11) | Opposite Two Pointers |
| **Intermediate** | 3Sum (LC 15) | Sort + Two Pointers |
| **Intermediate** | Subarray Sum Equals K (LC 560) | Prefix Sum + HashMap |
| **Intermediate** | Merge Intervals (LC 56) | Sort + Merge |
| **Intermediate** | Search in Rotated Sorted Array (LC 33) | Modified Binary Search |
| **Advanced** | Trapping Rain Water (LC 42) | Two Pointers / Monotonic Stack |
| **Advanced** | Sliding Window Maximum (LC 239) | Monotonic Deque |
| **Advanced** | First Missing Positive (LC 41) | Cyclic Sort ($O(1)$ space) |
