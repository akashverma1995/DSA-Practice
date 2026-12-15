# Module 5 — Concurrency & Parallel Processing

> **Topics:** Threading, Multiprocessing, Asyncio, Event Loop, Locks, Race Conditions, Queues, Producer-Consumer.

---

## Concept 1: Threading vs. Multiprocessing vs. Asyncio (The GIL)

### 1. What
- **Threading (`threading`):** Multiple threads sharing the same memory space; in CPython, only one thread executes Python bytecode at a time due to the **GIL (Global Interpreter Lock)**.
- **Multiprocessing (`multiprocessing`):** Separate OS processes, each with its own Python interpreter and memory—bypasses the GIL for true multi-core CPU parallelism.
- **Asyncio (`asyncio`):** Single-threaded cooperative multitasking driven by an **Event Loop** (`epoll` / `kqueue` / `IOCP`).

### 2. Why
Choosing the wrong concurrency model wastes resources or actually makes your program *slower*.

### 3. Analogy
- **Asyncio:** One super-fast chess master playing 50 boards simultaneously (makes a move, moves to the next board while opponent thinks).
- **Threading:** 4 chefs sharing 1 knife (GIL) — great when 3 chefs are waiting for ovens (I/O), useless if all 4 need to chop (CPU).
- **Multiprocessing:** 4 separate kitchens, each with its own chef and knife — true parallel chopping!

### 4. Internal Working
```mermaid
flowchart TD
    Task{"Workload Type?"} -->|I/O-Bound: High Concurrency 1000+| Async["asyncio (1 Thread, Event Loop)"]
    Task -->|I/O-Bound: Blocking Libraries| Thread["ThreadPoolExecutor (GIL released during I/O)"]
    Task -->|CPU-Bound: ML, Hashing, Parsing| MP["ProcessPoolExecutor (Multiple Cores, No GIL)"]
```

### 5. Failure Scenarios
- **Using `threading` for CPU-bound loops:** GIL contention makes it slower than single-threaded code.
- **Unbounded `asyncio.gather()` on 100k URLs:** Opens 100k sockets, hitting `Too many open files` or OOM. Always bound concurrency with `asyncio.Semaphore(N)`.

---

## Concept 2: Race Conditions, Locks & Deadlocks

### 1. What
- **Race Condition:** Two threads read-modify-write shared state concurrently, losing updates (`balance += 1` is NOT atomic!).
- **Lock (`threading.Lock`):** Mutual exclusion ensuring only one thread enters a critical section at a time.

### 2. Why
Without synchronization, concurrent counter updates, inventory deductions, or cache writes silently corrupt data.

### 3. Analogy
Two people editing the same Google Doc without locking—both read `v1`, both save their own `v2`, and one person's edits are silently overwritten.

### 4. Internal Working
In Python bytecode, `x += 1` is 3+ instructions (`LOAD_FAST`, `BINARY_OP`, `STORE_FAST`). A thread switch can occur *between* `LOAD` and `STORE`.

### 5. Failure Scenarios
- **Deadlock:** Thread A holds Lock 1 and waits for Lock 2; Thread B holds Lock 2 and waits for Lock 1. Fix: always acquire locks in a consistent global order or use timeouts (`lock.acquire(timeout=1.0)`).

---

## Concept 3: Queues & Producer-Consumer Pattern

### 1. What
Decoupling work **producers** from **consumers** using a thread-safe/async-safe bounded `Queue` (`queue.Queue` or `asyncio.Queue`), using a sentinel (`None`) for graceful shutdown.

### 2. Why
Provides **backpressure** (if consumers are slow, `queue.put()` blocks instead of letting memory grow infinitely).

### 3. Analogy
A restaurant ticket rail: waiters (producers) hang orders on the rail; chefs (consumers) pull orders as fast as they can cook. If the rail is full (`maxsize`), waiters pause taking new orders.

### 4. Interview + Exercise
<details>
<summary><b>Interview Q:</b> Why does `threading` still speed up I/O-bound Python code despite the GIL?</summary>

CPython **releases the GIL** whenever a thread performs blocking I/O (network sockets, file reads, `time.sleep`), allowing other threads to run while the OS waits for the I/O to complete.

</details>

Run the **Race Condition vs. Lock**, **Producer-Consumer Queue**, and **Asyncio Semaphore** demos in [practice.ipynb](file:///d:/Akash-Data/DSA/NEW%20DSA/DSA/Practice/Python/05_Concurrency_Parallel_Processing/practice.ipynb).
