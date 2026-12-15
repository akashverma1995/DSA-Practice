# Module 7 — Testing & Debugging

> **Topics:** Pytest, Mocking, Integration Testing, Load Testing, Profiling, Benchmarking.

---

## Concept 1: Unit Testing, Pytest & Mocking

### 1. What
- **Unit Tests:** Fast, isolated tests verifying a single function/class in milliseconds.
- **Mocking (`unittest.mock.patch`, `MagicMock`):** Replacing external dependencies (payment APIs, email servers, clocks) with controlled test doubles.

### 2. Why
You cannot charge a real credit card or wait for a 30-second network timeout during every CI run.

### 3. Analogy
A **flight simulator**: pilots test engine failure and storm landings without crashing a real \$100M airplane.

### 4. Internal Working
`unittest.mock.patch("module.func")` temporarily swaps the attribute reference in `module`'s namespace during the `with` block (or decorator) and restores the original reference on exit.

### 5. Failure Scenarios
- **Patching Where Defined Instead of Where Imported:** If `service.py` does `from db import query`, patching `db.query` won't affect `service.py`—you must patch `service.query`!
- **Over-Mocking:** Mocking everything so tightly that tests pass even when the real integration is broken.

---

## Concept 2: Integration Testing & Load Testing

### 1. What
- **Integration Testing:** Testing real interactions (FastAPI `TestClient` + real/ephemeral SQLite or Postgres testcontainer).
- **Load Testing (`locust` / `k6`):** Simulating hundreds of concurrent users to measure **Throughput (RPS)** and **P95 / P99 Latency**.

### 2. Why
Unit tests prove components work alone; integration & load tests prove they work together under real concurrency and DB locking.

### 3. Analogy
Testing a car's engine on a stand (unit test) vs. driving it on a highway at 120 km/h with 4 passengers (integration + load test).

---

## Concept 3: Profiling & Benchmarking (`cProfile`, `timeit`)

### 1. What
- **Benchmarking (`timeit`):** Measuring exact execution time of small code snippets.
- **CPU Profiling (`cProfile` + `pstats`):** Finding *which functions* consume the most cumulative CPU time.

### 2. Why
*"Premature optimization is the root of all evil."* Always profile first—90% of CPU time is usually spent in 10% of the code.

### 3. Interview + Exercise
<details>
<summary><b>Interview Q:</b> What is the difference between <code>tottime</code> and <code>cumtime</code> in Python's <code>cProfile</code>?</summary>

- `tottime`: Time spent **exclusively** inside that function (excluding sub-calls).
- `cumtime`: Total time spent in that function **including** all functions it calls.

</details>

Run the **Mocking**, **Integration Test**, **`cProfile` Bottleneck Finder**, and **`timeit` Benchmark** exercises in [practice.ipynb](file:///d:/Akash-Data/DSA/NEW%20DSA/DSA/Practice/Python/07_Testing_Debugging/practice.ipynb).
