# Module 5 — Concurrency & Parallel Processing (Deep Dive)

> **Topics:** Threading, Multiprocessing, Asyncio, Event Loop, Locks, Race Conditions, Queues, Producer-Consumer.

---

## 1. Threading, Multiprocessing, Asyncio & The GIL

### 1. What
- **Threading (`threading`):** OS threads sharing one memory space; CPython's **GIL (Global Interpreter Lock)** allows only one thread to execute Python bytecode at a time.
- **Multiprocessing (`multiprocessing`):** Separate OS processes, each with its own GIL and memory—true multi-core CPU parallelism.
- **Asyncio (`asyncio`):** Single-threaded cooperative multitasking using `async`/`await` and an OS I/O event loop (`epoll`/`kqueue`/`IOCP`).

### 2. Why
Choosing the wrong model can make code **slower** (e.g., threads on CPU-bound math) or **crash** (e.g., spawning 1,000 OS processes).

### 3. Analogy
- **Asyncio:** 1 chess grandmaster playing 50 games—makes a move and switches boards while opponents think (I/O wait).
- **Threading:** 4 cooks sharing 1 knife (GIL)—only 1 can chop at a time, but great when 3 are waiting for water to boil (I/O).
- **Multiprocessing:** 4 separate kitchens—4 cooks chopping simultaneously.

### 4. Internal Working
```mermaid
flowchart TD
    W{"Workload Type"} -->|"I/O-Bound (1000s concurrent sockets)"| A["asyncio (Event Loop, ~KB per task)"]
    W -->|"I/O-Bound (Legacy sync libs)"| T["ThreadPoolExecutor (GIL released on I/O, ~8MB stack/thread)"]
    W -->|"CPU-Bound (Image, ML, Crypto)"| M["ProcessPoolExecutor (Multi-core, no GIL, IPC pickling)"]
```

### 5. Failure Scenarios
- **Unbounded `asyncio.gather(*100k_tasks)`:** Exhausts OS file descriptors (`ulimit -n`). Always bound with `asyncio.Semaphore(N)`.
- **Multiprocessing on Windows/macOS without `if __name__ == "__main__":`:** `spawn` re-imports the main module, causing an infinite process-spawn fork bomb!
- **Pickling Bottleneck in Multiprocessing:** Passing 500 MB DataFrames between processes serializes/deserializes via `pickle`—use `multiprocessing.shared_memory` instead.

---

## 2. Locks, Race Conditions & Deadlocks

### 1. What
- **Race Condition:** Interleaved read-modify-write across threads corrupting shared state (`x += 1` is NOT atomic!).
- **Synchronization Primitives:**
  - `Lock`: Mutual exclusion (1 holder).
  - `RLock`: Re-entrant lock (same thread can acquire multiple times).
  - `Semaphore(N)`: Limits concurrent access to `N` slots.
  - `Event`: One-to-many signal flag (`event.set()`, `await event.wait()`).

### 2. Internal Working
`x += 1` compiles to `LOAD_FAST x` $\to$ `LOAD_CONST 1` $\to$ `BINARY_OP +` $\to$ `STORE_FAST x`. CPython switches threads every ~5ms (`sys.getswitchinterval()`), which can interrupt *between* `LOAD` and `STORE`!

### 3. Coding (Deadlock-Free Lock Ordering)
```python
import threading

def transfer(lock_a: threading.Lock, lock_b: threading.Lock, id_a: int, id_b: int):
    # Always acquire locks in consistent global order to prevent deadlocks!
    first, second = (lock_a, lock_b) if id_a < id_b else (lock_b, lock_a)
    with first:
        with second:
            pass  # Safe atomic transfer
```

### 4. Failure Scenarios
- **Deadlock:** Thread 1 holds `Lock(A)` waiting for `Lock(B)`, while Thread 2 holds `Lock(B)` waiting for `Lock(A)`.
- **Holding a `threading.Lock` across `await`:** Never use `threading.Lock` in `async` code—use `asyncio.Lock` instead, or you deadlock the event loop!

---

## 3. Queues & Producer-Consumer Pattern

### 1. What
Decoupling producers from consumers via a bounded `queue.Queue(maxsize=N)` or `asyncio.Queue(maxsize=N)` with **sentinel (`None`)** shutdown.

### 2. Why
Enforces **backpressure**: if consumers slow down (e.g., DB is slow), `put()` pauses producers instead of buffering millions of items until OOM.

### 3. Interview + Exercise
<details>
<summary><b>Interview Q:</b> What is the difference between <code>asyncio.gather()</code> and Python 3.11+ <code>asyncio.TaskGroup()</code>?</summary>

`asyncio.TaskGroup` provides **structured concurrency**: if one task raises an exception, it automatically **cancels all sibling tasks**, waits for them to clean up, and raises an `ExceptionGroup`—preventing orphaned background tasks.

</details>

Run the **Lock vs. Race Condition**, **Producer-Consumer Queue**, and **Asyncio Semaphore** labs in [practice.ipynb](file:///d:/Akash-Data/DSA/NEW%20DSA/DSA/Practice/DSA-Practice/Python/05_Concurrency_Parallel_Processing/practice.ipynb).
