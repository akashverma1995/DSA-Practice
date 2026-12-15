# Complete Visual & Interactive String Guide (Basic to Advanced)

> [!TIP]
> **How to use this guide:** Study the Mermaid pattern diagrams, trace the dry runs, and test yourself with the collapsible **Checkpoint Quizzes** before opening [string-interview-guide.ipynb](file:///d:/Akash-Data/DSA/NEW%20DSA/DSA/Practice/DSA-Practice/String/string-interview-guide.ipynb) to code!

---

## Quick Decision Flowchart: Which String Pattern Should I Use?

```mermaid
flowchart TD
    Start["Start: String Problem"] --> Q1{"Substring / Contiguous Window?"}
    Q1 -->|Yes| Q2{"Need Shortest/Longest with Char Constraint?"}
    Q2 -->|Yes| SW["Sliding Window + Freq Map O(N)"]
    Q2 -->|No| Q3{"Palindrome Substring?"}
    Q3 -->|Yes| Pal["Expand Around Center O(N^2) or Manacher O(N)"]
    Q3 -->|No| Match["Pattern Matching: KMP / Rabin-Karp / Z-Algo"]

    Q1 -->|No| Q4{"Anagrams / Frequency / Isomorphic?"}
    Q4 -->|Yes| Freq["26-char Array or HashMap O(N)"]
    Q4 -->|No| Q5{"Brackets / Nested Expressions?"}
    Q5 -->|Yes| Stack["Stack O(N)"]
    Q5 -->|No| Q6{"Transform / Compare Two Strings?"}
    Q6 -->|Yes| DP["2D DP (Edit Distance / LCS) O(N*M)"]
    Q6 -->|No| TP["Two Pointers / String Builder"]
```

---

## 1. String Fundamentals & Immutability

In Python and Java, **strings are immutable**. Modifying a string creates a brand new string!

> [!WARNING]
> **The $O(N^2)$ Concatenation Trap:**
> Doing `res += char` inside a loop of length $N$ copies the entire string each time: $1 + 2 + \dots + N = O(N^2)$!
> **Always** collect characters in a `list` and call `"".join(res)` at the end ($O(N)$).

### Frequency Representation
- **Lowercase English (`'a'..'z'`):** Fixed array `[0] * 26` using `ord(ch) - ord('a')` $\implies O(1)$ space!
- **General ASCII / Unicode:** `collections.Counter` or `dict`.

---

## 2. Two Pointers & Palindromes

### A. Valid Palindrome (LC 125)
Use `left = 0`, `right = len(s) - 1`, skip non-alphanumeric characters, and compare lowercase characters.

### B. Expand Around Center (Longest Palindromic Substring — LC 5)
Every palindrome has a **center**! There are $2N - 1$ possible centers ($N$ odd-length single chars + $N - 1$ even-length pairs):

```mermaid
flowchart LR
    C["Center: 'b'"] --> E1["Expand 1: 'aba'"]
    E1 --> E2["Expand 2: 'c' != 'd' -> Stop"]
```

- **Time:** $O(N^2)$ | **Space:** $O(1)$ (beats DP's $O(N^2)$ space!).

---

## 3. Sliding Window on Strings

### Longest Substring Without Repeating Characters (LC 3)
Maintain `last_seen = {}` mapping each character to its latest index. When `s[right]` is seen inside the current window (`last_seen[ch] >= left`), jump `left = last_seen[ch] + 1`!

```mermaid
flowchart LR
    S["s = 'abcabcbb'"] --> W1["[abc] -> len 3"]
    W1 --> W2["see 'a' at idx 3 -> jump left to 1 -> [bca]"]
```

### Minimum Window Substring (LC 76 — Hard)
1. Expand `right` until `formed == required` (all target character counts satisfied).
2. Shrink `left` while `formed == required`, recording the smallest valid window.

<details>
<summary><b>Checkpoint 1:</b> In Longest Repeating Character Replacement (LC 424), when is a window `[left..right]` valid with at most $k$ replacements?</summary>

A window is valid when:
`window_length - max_freq <= k`
where `max_freq` is the count of the most frequent character in the current window. You don't even need to shrink `max_freq` when moving `left`, keeping it strictly $O(N)$!

</details>

---

## 4. Anagrams, Hashing & Isomorphic Strings

- **Valid Anagram (LC 242):** Two strings are anagrams iff their 26-letter frequency arrays are identical.
- **Group Anagrams (LC 49):** Group words by canonical key: either `tuple(sorted(word))` ($O(N \cdot K \log K)$) or `tuple(freq_26)` ($O(N \cdot K)$).
- **Isomorphic Strings (LC 205):** Must check a **bijection** (1-to-1 mapping) in **both** directions: `s -> t` AND `t -> s`!

```mermaid
flowchart LR
    subgraph Valid["Isomorphic: 'egg' <-> 'add'"]
        e --> a
        g --> d
    end
    subgraph Invalid["NOT Isomorphic: 'foo' <-> 'bar'"]
        f --> b
        o1["o"] --> a2["a"]
        o1 -. "Conflict! o -> r" .-> r
    end
```

---

## 5. Stack-Based String Parsing

- **Valid Parentheses (LC 20):** Push opening brackets `(`, `{`, `[`. On closing bracket, check if stack top matches.
- **Decode String (LC 394, e.g. `"3[a2[c]]"`):** Push `(prev_str, k)` onto stack when seeing `[`, pop and build `prev_str + k * curr_str` when seeing `]`.

---

## 6. Advanced Pattern Matching: KMP, Rabin-Karp & Z-Algorithm

Searching for pattern `P` (length $M$) inside text `T` (length $N$):

| Algorithm | Core Idea | Time (Avg / Worst) | Space |
| :--- | :--- | :--- | :--- |
| **Brute Force** | Check every shift | $O(N \cdot M)$ | $O(1)$ |
| **KMP** | Precompute **LPS** (Longest Prefix Suffix) array to never backtrack `T` | $O(N + M)$ / $O(N + M)$ | $O(M)$ |
| **Rabin-Karp** | **Rolling Hash** of window; verify on hash match | $O(N + M)$ / $O(N \cdot M)$ | $O(1)$ |
| **Z-Algorithm** | Compute `Z[i]` = longest substring starting at `i` matching prefix of `P + '$' + T` | $O(N + M)$ / $O(N + M)$ | $O(N + M)$ |

### How KMP's LPS Array Works
For pattern `"ABABC"`:

```text
Index:  0  1  2  3  4
Char:   A  B  A  B  C
LPS:   [0, 0, 1, 2, 0]
```
When a mismatch happens at index `4` (`'C'`), KMP jumps `j = lps[3] = 2` instead of restarting from `0`!

<details>
<summary><b>Checkpoint 2:</b> How do you find the minimum characters to prepend to make a string `s` a palindrome in $O(N)$ time (LC 214)?</summary>

Build `combined = s + "#" + s[::-1]` and compute KMP's **LPS array**. The last value `lps[-1]` is the length of the **longest palindromic prefix** of `s`. Prepend the remaining suffix reversed!

</details>

---

## 7. Dynamic Programming on Strings (Edit Distance — LC 72)

Given `word1` and `word2`, find minimum operations (**Insert**, **Delete**, **Replace**) to convert `word1` to `word2`:
- If `word1[i-1] == word2[j-1]`: `dp[i][j] = dp[i-1][j-1]` (no cost)
- Else: `dp[i][j] = 1 + min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1])` (Delete, Insert, Replace)

---

## 8. Top Interview Practice Roadmap

| Level | Problem | Pattern |
| :--- | :--- | :--- |
| **Basic** | Reverse String (LC 344) & Valid Palindrome (LC 125) | Two Pointers |
| **Basic** | Valid Anagram (LC 242) | Frequency Array |
| **Basic** | Longest Common Prefix (LC 14) | Vertical Scan / Sorting |
| **Basic** | Valid Parentheses (LC 20) | Stack |
| **Intermediate** | Longest Substring Without Repeating Chars (LC 3) | Sliding Window |
| **Intermediate** | Longest Repeating Character Replacement (LC 424) | Sliding Window |
| **Intermediate** | Longest Palindromic Substring (LC 5) | Expand Around Center |
| **Intermediate** | Group Anagrams (LC 49) | Canonical Hash Key |
| **Intermediate** | String Compression (LC 443) | Two Pointers (In-place RLE) |
| **Intermediate** | Isomorphic Strings (LC 205) & Word Pattern (LC 290) | Bijection HashMaps |
| **Intermediate** | Find Index of First Occurrence / strStr (LC 28) | KMP / Sliding Window |
| **Advanced** | Minimum Window Substring (LC 76) | Sliding Window (Two Maps) |
| **Advanced** | Edit Distance (LC 72) | 2D Dynamic Programming |
| **Advanced** | Shortest Palindrome (LC 214) | KMP LPS Array |
