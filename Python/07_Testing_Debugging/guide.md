# Module 7 — Testing & Debugging (Deep Dive)

> **Topics:** Pytest, Mocking, Integration Testing, Load Testing, Profiling, Benchmarking.

---

## 1. Pytest (Fixtures, Parametrize, Scopes)

### 1. What
Python's standard testing framework featuring concise `assert` introspection, composable **fixtures** (`@pytest.fixture`), and data-driven **`@pytest.mark.parametrize`**.

### 2. Why
Replaces verbose `unittest.TestCase` boilerplate and lets you share expensive setup (DB engine, test client) cleanly via `conftest.py`.

### 3. Internal Working (Fixture Scopes)
- `scope="function"` (default): Fresh setup/teardown per test.
- `scope="module"` / `"session"`: Shared once per file or entire test run (great for starting a Postgres Testcontainer once, while wrapping each test in a rolled-back transaction!).

### 4. Coding (Production Pytest Pattern)
```python
# import pytest
#
# @pytest.mark.parametrize("amount,expected_fee", [(100, 3), (0, 0), (1000, 30)])
# def test_fee_calculation(amount, expected_fee):
#     assert calculate_fee(amount) == expected_fee
```

---

## 2. Mocking (`unittest.mock`) & Integration Testing

### 1. What
- **Mocking (`patch`, `MagicMock`, `AsyncMock`):** Isolating unit tests from external HTTP APIs, clocks, or S3.
- **Integration Testing:** Testing the real FastAPI app + real SQLite/Postgres DB together (no mocking your own DB queries!).

### 2. Failure Scenarios (Classic Mocking Traps!)
1. **Patching Where Defined Instead of Where Imported:**
   If `orders.py` has `from payments import charge`, you MUST `patch("orders.charge")`, **not** `patch("payments.charge")`!
2. **Missing `autospec=True`:** Without `autospec=True`, `mock.non_existent_method()` silently succeeds instead of catching signature mismatches!
3. **Forgetting `AsyncMock`:** Patching an `async def` function with `MagicMock` fails with `TypeError: object MagicMock can't be used in 'await' expression`.

---

## 3. Load Testing, Profiling & Benchmarking

### 1. What
- **Load Testing (`locust` / `k6`):** Simulating realistic concurrent users to measure **RPS**, **Error Rate**, and **P95/P99 Latency**, plus **Soak Tests** (running 2+ hours to catch slow memory leaks).
- **Profiling:**
  - `cProfile` + `pstats`: Deterministic CPU profiling in dev (`tottime` vs `cumtime`).
  - `py-spy`: Zero-overhead **sampling profiler** that attaches to a live production PID (`py-spy top --pid 1234`) without restarting the server!
  - `tracemalloc`: Pinpointing memory allocation lines.
  - `timeit`: Micro-benchmarking small expressions.

### 2. Internal Working
```mermaid
flowchart LR
    Load["Load Test (Locust / k6)"] -->|"Finds slow endpoint"| Prof["Profile (py-spy / cProfile)"]
    Prof -->|"Pinpoints hot function"| Fix["Optimize (Batching / Caching / Algorithm)"]
    Fix -->|"Verify improvement"| Bench["Benchmark (timeit / Load Test)"]
```

### 3. Interview + Exercise
<details>
<summary><b>Interview Q:</b> Why is <code>py-spy</code> preferred over <code>cProfile</code> in production?</summary>

`cProfile` instruments every single Python function call, adding 2x–10x CPU overhead. `py-spy` is written in Rust and samples stack frames from outside the Python process memory via OS syscalls with <1% overhead.

</details>

Run the **Mocking (`patch.object`)**, **`timeit`**, and **`cProfile`** labs in [practice.ipynb](file:///d:/Akash-Data/DSA/NEW%20DSA/DSA/Practice/DSA-Practice/Python/07_Testing_Debugging/practice.ipynb).
