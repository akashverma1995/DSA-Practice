# Module 1 — Python Internals & Memory Management

> **Topics:** Variables, Objects, References, Stack vs. Heap, Garbage Collection, Memory Leaks, Profiling, Generators.

---

## Concept 1: Variables, Objects, References & Stack vs. Heap

### 1. What
In Python, variables are **names (labels/pointers)** bound to **objects** stored in memory—not fixed-size boxes holding raw values.

### 2. Why
Understanding references prevents subtle mutation bugs (e.g., modifying a list through an alias or mutable default arguments) and explains why passing large objects to functions is $O(1)$ without copying.

### 3. Analogy
Think of **sticky notes (variables)** placed on **warehouse boxes (objects)**. Two sticky notes (`a` and `b`) can point to the exact same box. Changing what's inside the box via `b` is visible through `a`.

### 4. Internal Working
```mermaid
flowchart LR
    subgraph Stack["Call Stack (Frames)"]
        A["a (ref)"]
        B["b (ref)"]
    end
    subgraph Heap["Private Python Heap"]
        Obj["PyObject: list [1, 2, 3]\nrefcount = 2 | type = list"]
    end
    A --> Obj
    B --> Obj
```
- **Stack:** Stores stack frames, local variable names, and references (pointers).
- **Private Heap:** Stores all `PyObject` instances (`PyLongObject`, `PyListObject`, etc.) managed by `pymalloc`.
- **Small Integer Caching & Interning:** CPython pre-allocates integers `[-5, 256]` and interns short identifier strings.

### 5. Coding (Basic $\to$ Production)
```python
import copy

# Basic: aliasing vs shallow/deep copy
a = [[1, 2], [3, 4]]
alias = a                  # Same reference
shallow = a.copy()         # New outer list, shared inner lists
deep = copy.deepcopy(a)    # Completely independent

# Production: avoid mutable default arguments
def append_item(item: str, target: list[str] | None = None) -> list[str]:
    if target is None:
        target = []
    target.append(item)
    return target
```

### 6. Failure Scenarios
- **Mutable Default Argument Bug:** `def f(x, buf=[]):` shares `buf` across every call, leaking state between user requests.
- **Accidental Aliasing:** Mutating a dict passed into a helper mutates the caller's config/payload.

### 7. Interview + Exercise
<details>
<summary><b>Interview Q:</b> What is the difference between <code>is</code> and <code>==</code>?</summary>

- `==` checks **value equality** (`__eq__`).
- `is` checks **identity** (`id(a) == id(b)` — same memory address). Always use `is None` / `is not None`.

</details>

---

## Concept 2: Garbage Collection & Memory Leaks

### 1. What
Automatic memory reclamation using **Reference Counting** (primary) + **Generational Cyclic GC** (secondary).

### 2. Why
Prevents manual `free()` bugs while still needing awareness of reference cycles and global caches that cause memory leaks in long-running services.

### 3. Analogy
- **Reference Counting:** A room light that turns off the instant the last person leaves (`refcount == 0`).
- **Cyclic GC:** A building manager who periodically checks for locked rooms where two people are holding onto each other so neither ever leaves (reference cycle).

### 4. Internal Working
```mermaid
flowchart TD
    Obj["Object Created (refcount = 1)"] --> Inc["New Reference (refcount += 1)"]
    Inc --> Dec["del / scope exit (refcount -= 1)"]
    Dec --> Zero{"refcount == 0?"}
    Zero -->|Yes| Free["Immediate Deallocation"]
    Zero -->|No| Gen["Tracked in Gen 0 -> Gen 1 -> Gen 2"]
    Gen --> Cycle["Cyclic GC sweeps unreachable cycles"]
```

### 5. Coding
```python
import gc, weakref

# Production: use WeakValueDictionary for caches so unused objects can be GC'd
class Resource:
    def __init__(self, name: str):
        self.name = name

cache: weakref.WeakValueDictionary[str, Resource] = weakref.WeakValueDictionary()
```

### 6. Failure Scenarios
- **Unbounded Global Caches / Logs:** Appending to a module-level list or `@lru_cache` without `maxsize` on instance methods (pins `self` forever!).
- **Reference Cycles with `__del__`:** Heavy objects in cycles wait for Gen-2 GC pauses, causing latency spikes.

### 7. Interview + Exercise
<details>
<summary><b>Interview Q:</b> Why can `@lru_cache` on a class method cause a memory leak?</summary>

`lru_cache` stores `self` as part of the cache key tuple, keeping a strong reference to every instance so it is never garbage collected. Use `functools.cached_property` or bound-size caches outside the instance.

</details>

---

## Concept 3: Memory Profiling & Generators

### 1. What
- **Profiling (`tracemalloc`, `sys.getsizeof`):** Measuring memory allocations and finding hotspots.
- **Generators (`yield`):** Lazy iterators that produce one item at a time instead of materializing an entire list in memory.

### 2. Why
Loading a 5 GB CSV/log file into a `list` crashes a 2 GB container (`OOMKilled`). Generators process it in $O(1)$ memory.

### 3. Analogy
- **List:** Buying 10,000 bricks and stacking them in your living room before laying the first one.
- **Generator:** A conveyor belt delivering one brick at a time exactly when you need it.

### 4. Internal Working
A generator function compiles to a **Generator Object** holding its instruction pointer (`gi_frame.f_lasti`) and local variables on the heap. Calling `next()` resumes execution until the next `yield`, suspending the frame without destroying it.

### 5. Coding
```python
import tracemalloc

def stream_lines(lines: list[str]):
    for line in lines:
        if "ERROR" in line:
            yield line.strip()

# Production: pipeline of generators (zero intermediate lists)
tracemalloc.start()
# ... run pipeline ...
current, peak = tracemalloc.get_traced_memory()
tracemalloc.stop()
```

### 6. Failure Scenarios
- **Exhausted Generator Reuse:** Iterating over a generator twice silently yields 0 items the second time.
- **Calling `list(gen)`:** Defeats lazy evaluation and spikes memory back to $O(N)$.

### 7. Interview + Exercise
Complete the exercises in [practice.ipynb](file:///d:/Akash-Data/DSA/NEW%20DSA/DSA/Practice/Python/01_Python_Internals_Memory_Management/practice.ipynb) (profiling a generator vs. list, detecting reference cycles, and fixing a leaky cache).
