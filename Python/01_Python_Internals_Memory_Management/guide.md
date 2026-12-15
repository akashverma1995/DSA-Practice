# Module 1 — Python Internals & Memory Management (Deep Dive)

> **Topics:** Variables, Objects, References, Stack vs. Heap, Garbage Collection, Memory Leaks, Profiling, Generators.

---

## 1. Variables, Objects, References & `PyObject`

### 1. What
In CPython, **variables are not memory containers**—they are **names (pointers)** bound to **heap-allocated `PyObject` structures**. Every value in Python (`int`, `str`, `list`, `function`, `class`) is an object with:
- **Identity (`id(obj)`):** Memory address in CPython.
- **Type (`type(obj)`):** Determines valid operations and mutability.
- **Reference Count (`ob_refcnt`):** Number of active references pointing to this object.

### 2. Why
- Passing a 100 MB list to a function takes $O(1)$ time and 0 extra bytes because only a pointer is copied.
- Prevents catastrophic bugs from **unintended aliasing**, **shallow vs. deep copies**, and **mutable default arguments**.

### 3. Analogy
Think of **warehouse boxes (`PyObject`)** on shelves (Heap) and **sticky notes (Variables)** on a whiteboard (Stack). Multiple sticky notes (`a`, `b`) can point to the *same* box. If the box is mutable (`list`), putting an item in via `b` changes what `a` sees.

### 4. Internal Working
```mermaid
flowchart LR
    subgraph Stack["Call Stack (PyFrameObject)"]
        V1["a (PyObject*)"]
        V2["b (PyObject*)"]
    end
    subgraph Heap["Private Python Heap (pymalloc)"]
        Obj["PyListObject\nob_refcnt = 2\nob_type = &PyList_Type\nob_item -> [PyLong(1), PyLong(2)]"]
    end
    V1 --> Obj
    V2 --> Obj
```
- **Small Integer Caching:** CPython pre-allocates `[-5, 256]` at startup.
- **String Interning:** Identifiers and short compile-time strings are interned (`sys.intern()`), so `a is b` may be `True` for `"hello"` by accident—never rely on `is` for value comparison!

### 5. Coding (Basic $\to$ Production)
```python
import copy
from typing import Any

# Basic: Aliasing vs Shallow Copy vs Deep Copy
original = [[1, 2], [3, 4]]
alias = original                  # Same list object
shallow = original.copy()         # New outer list, SAME inner lists!
deep = copy.deepcopy(original)    # Fully independent recursively

# Production: Safe immutable defaults & defensive copying
def normalize_payload(
    payload: dict[str, Any],
    extra_tags: list[str] | None = None,
) -> dict[str, Any]:
    tags = list(extra_tags) if extra_tags is not None else []
    result = copy.deepcopy(payload)
    result.setdefault("tags", []).extend(tags)
    return result
```

### 6. Failure Scenarios
- **Mutable Default Argument Bug:** `def append_log(msg, buf=[]):` creates `buf` **once at function definition time (`__defaults__`)**, leaking data across user requests.
- **Comparing Values with `is`:** `x is 1000` is `False` even when `x == 1000` (outside `[-5, 256]`). Only use `is` for `None` / singletons.

### 7. Interview + Exercise
<details>
<summary><b>Interview Q1:</b> Why are Python tuples faster and smaller than lists?</summary>

Tuples are **immutable**: CPython allocates a single fixed-size memory block (`PyTupleObject`), doesn't over-allocate capacity for `.append()`, and can even reuse small freed tuples from a free-list. Lists (`PyListObject`) allocate an extra pointer array and over-allocate (~12.5% growth) for amortized $O(1)$ appends.

</details>

<details>
<summary><b>Interview Q2:</b> What happens to <code>a += [4]</code> on a tuple containing a list: <code>t = ([1, 2],)</code>?</summary>

`t[0] += [4]` mutates the list in-place (succeeds) and then attempts to reassign `t[0] = ...`, raising `TypeError: 'tuple' object does not support item assignment`—**yet the list inside the tuple WAS mutated!**

</details>

---

## 2. Stack vs. Heap & `pymalloc`

### 1. What
- **Call Stack:** Stores function execution frames (`PyFrameObject`), local variable bindings, and return addresses. Automatically freed when a function returns.
- **Private Heap:** Stores all Python objects, managed by CPython's **`pymalloc`** allocator (not raw OS `malloc` for small objects $\le 512$ bytes).

### 2. Why
Calling OS `malloc`/`free` for millions of tiny `int`/`str` objects would be slow and fragment memory. `pymalloc` pre-allocates 256 KB **Arenas**, splits them into 4 KB **Pools**, and slices pools into fixed-size **Blocks** (8, 16, ..., 512 bytes).

### 3. Analogy
Instead of driving to the hardware store every time you need a single screw (OS `malloc`), you buy bulk organizer trays (`Arenas` $\to$ `Pools` $\to$ `Blocks`) and hand out screws instantly from the nearest tray.

### 4. Internal Working
```mermaid
flowchart TD
    Req["Object Allocation"] --> Size{"Size <= 512 bytes?"}
    Size -->|Yes| PyMalloc["pymalloc: Arena (256KB) -> Pool (4KB) -> Block"]
    Size -->|No| OSMalloc["System malloc() / mmap()"]
```
- **Important:** Freed small objects are returned to `pymalloc` pools, **not always immediately back to the OS** (`RSS` stays high even after `del`).

### 5. Coding
```python
import sys

class PointRegular:
    def __init__(self, x: float, y: float):
        self.x = x
        self.y = y

class PointSlots:
    __slots__ = ("x", "y")  # Eliminates per-instance __dict__!
    def __init__(self, x: float, y: float):
        self.x = x
        self.y = y

p1, p2 = PointRegular(1.0, 2.0), PointSlots(1.0, 2.0)
print(sys.getsizeof(p1) + sys.getsizeof(p1.__dict__), "vs", sys.getsizeof(p2))
```

### 6. Failure Scenarios
- **High Memory Footprint for Millions of Objects:** Creating 5M ORM/dataclass instances without `slots=True` wastes gigabytes on per-object `__dict__` hash tables.
- **Confusing `RSS` with Leak:** Seeing container memory stay flat after processing a spike isn't necessarily a leak—`pymalloc` holds arenas for reuse.

### 7. Interview + Exercise
<details>
<summary><b>Interview Q:</b> How does <code>__slots__</code> save memory and speed up attribute access?</summary>

It replaces the per-instance dynamic `__dict__` hash table with fixed C-struct-like descriptor offsets on the class, cutting memory per instance by ~40–60% and making attribute lookup faster.

</details>

---

## 3. Garbage Collection & Memory Leaks

### 1. What
CPython uses two complementary mechanisms:
1. **Reference Counting (Immediate):** Frees an object the instant `ob_refcnt` hits `0`.
2. **Generational Cyclic GC (Periodic):** Detects and frees **reference cycles** (`a.next = b; b.next = a`) that refcounting alone cannot reclaim.

### 2. Why
Refcounting gives deterministic cleanup for 99% of objects, while Cyclic GC prevents unreachable cycles from leaking memory forever.

### 3. Analogy
- **Refcounting:** Automatic motion-sensor lights—turn off immediately when the last person exits.
- **Cyclic GC:** A night guard who checks locked rooms where two people are holding each other's hands (cycle) even though nobody from outside can reach them.

### 4. Internal Working
```mermaid
flowchart LR
    G0["Gen 0 (New Container Objects)\nthreshold=700"] -->|"Survivors"| G1["Gen 1\nthreshold=10"]
    G1 -->|"Survivors"| G2["Gen 2 (Long-lived)\nthreshold=10"]
```
Only **container** objects (`list`, `dict`, `class instance`, `tuple` of containers) are tracked by Cyclic GC—atomic types (`int`, `str`, `float`) cannot form cycles.

### 5. Coding (Preventing Leaks in Production)
```python
import gc
import weakref
from functools import lru_cache

# BAD: @lru_cache on instance method pins `self` forever!
# GOOD: Use WeakValueDictionary or bounded external cache
class ModelCache:
    def __init__(self):
        self._cache: weakref.WeakValueDictionary[str, object] = weakref.WeakValueDictionary()

    def get_or_create(self, key: str, factory):
        obj = self._cache.get(key)
        if obj is None:
            obj = factory()
            self._cache[key] = obj
        return obj
```

### 6. Failure Scenarios
1. **Unbounded Global Dicts / Lists:** Request metrics or caches that only grow (`CACHE[req_id] = data`).
2. **`@lru_cache` on Instance Methods:** Holds strong reference to `self` in the cache key.
3. **Exception Tracebacks in Variables:** Saving `exc.__traceback__` in a frame variable creates a frame-to-frame reference cycle.
4. **Gen-2 GC Latency Spikes:** Loading millions of small objects at startup triggers long Gen-2 pauses (Instagram famously called `gc.freeze()` after startup!).

### 7. Interview + Exercise
<details>
<summary><b>Interview Q:</b> Does Python's Cyclic GC run on `int` or `str` objects?</summary>

No. Only mutable/container objects that can hold references to other objects are tracked by the cyclic GC (`gc.is_tracked(123)` is `False`).

</details>

---

## 4. Memory Profiling (`tracemalloc`) & Generators

### 1. What
- **`tracemalloc`:** Built-in CPython module that hooks memory allocations and records the exact file & line number where memory was allocated.
- **Generators (`yield`):** Lazy iterators producing one value at a time on demand instead of materializing an entire collection in RAM.

### 2. Why
- **Without `tracemalloc`:** You guess where memory is leaking. With `tracemalloc.take_snapshot()`, you diff two snapshots and pinpoint the exact leaking line.
- **Without Generators:** Streaming a 10 GB file with `.readlines()` causes `OOMKilled` (Exit Code 137) in Docker/Kubernetes.

### 3. Analogy
- **List:** Downloading an entire 4K movie before watching frame 1.
- **Generator:** Video streaming—only buffering the current frame in memory.

### 4. Internal Working
A generator function returns a `PyGenObject` containing a suspended `PyFrameObject` on the heap (`gi_frame`). Calling `next(g)` resumes bytecode execution from `f_lasti` until the next `yield`, returning the value without tearing down the stack frame.

### 5. Coding (Production Streaming Pipeline + Snapshot Diff)
```python
import tracemalloc
from typing import Iterator

def read_chunks(lines: Iterator[str], keyword: str) -> Iterator[str]:
    for line in lines:
        if keyword in line:
            yield line.strip()

def profile_memory_diff(fn):
    tracemalloc.start()
    snap1 = tracemalloc.take_snapshot()
    fn()
    snap2 = tracemalloc.take_snapshot()
    tracemalloc.stop()
    for stat in snap2.compare_to(snap1, "lineno")[:5]:
        print(stat)
```

### 6. Failure Scenarios
- **Re-iterating an Exhausted Generator:** A generator is single-pass; calling `sum(gen)` then `len(list(gen))` returns `0`!
- **Forgetting `.close()` on Generators Holding Resources:** If a generator opens a file/DB cursor inside `try...finally`, wrap it in `contextlib.closing(gen)` if you exit early.

### 7. Interview + Exercise
Run all hands-on profiling, weakref, and generator exercises in [practice.ipynb](file:///d:/Akash-Data/DSA/NEW%20DSA/DSA/Practice/DSA-Practice/Python/01_Python_Internals_Memory_Management/practice.ipynb).
