# Module 2 — Exception Handling & Fault Tolerance (Deep Dive)

> **Topics:** Exceptions, Custom Exceptions, Retry, Exponential Backoff + Jitter, Timeout, Circuit Breaker, Graceful Shutdown.

---

## 1. Exceptions & Custom Exception Hierarchies

### 1. What
Structured error propagation (`try / except / else / finally`) paired with domain-specific exception classes (`TransientError`, `PermanentError`, `ValidationError`).

### 2. Why
In production, **not all errors are equal**. A `503 Service Unavailable` or `TimeoutError` should be retried; a `400 Bad Request` or `InsufficientFundsError` must fail immediately and return a clean client error.

### 3. Analogy
A hospital ER triage: a sprained ankle goes to waiting room, a heart attack triggers immediate defibrillation. Treating all errors with `except Exception: pass` is like turning off the ER alarm because it's noisy.

### 4. Internal Working
- Since Python 3.11+, **"Zero-Cost" Exception Handling** uses a static `co_exceptiontable` on code objects: entering a `try` block has **zero runtime overhead** when no exception is raised.
- When raised, CPython unwinds frames, matching exception types via `isinstance`, and always executes `finally` blocks.
- Use `raise NewError(...) from original_exc` to preserve `__cause__` for debugging.

### 5. Coding (Production Error Hierarchy)
```python
class ServiceError(Exception):
    code = "INTERNAL_ERROR"
    http_status = 500
    retryable = False

    def __init__(self, message: str, *, context: dict | None = None):
        super().__init__(message)
        self.message = message
        self.context = context or {}

class UpstreamTimeoutError(ServiceError):
    code = "UPSTREAM_TIMEOUT"
    http_status = 504
    retryable = True

class InvalidOrderError(ServiceError):
    code = "INVALID_ORDER"
    http_status = 400
    retryable = False
```

### 6. Failure Scenarios
- **Bare `except:`:** Catches `SystemExit`, `KeyboardInterrupt`, and `MemoryError`, making the process unkillable via `Ctrl+C`.
- **Swallowing Exceptions:** `except Exception: return None` turns a DB outage into silent data corruption downstream.

### 7. Interview + Exercise
<details>
<summary><b>Interview Q:</b> When does the <code>else</code> block in <code>try / except / else / finally</code> execute?</summary>

`else` runs **only if no exception was raised** in the `try` block (and before `finally`). Putting follow-up logic in `else` avoids accidentally catching exceptions from code you didn't intend to guard.

</details>

---

## 2. Retry, Exponential Backoff & Full Jitter

### 1. What
Re-trying failed **transient** operations with exponentially growing delays plus randomness (**jitter**):
$$\text{sleep} = \text{random}(0, \min(\text{cap}, \text{base} \cdot 2^{\text{attempt}}))$$

### 2. Why
- Transient network blips, DNS hiccups, and DB leader failovers resolve in milliseconds.
- **Without jitter**, 5,000 clients failing at `t=0` all retry at `t=1s`, `t=2s`, `t=4s` in lockstep—creating a **Thundering Herd** that keeps the recovering server down.

### 3. Analogy
If a highway tollbooth crashes for 10 seconds, if all 1,000 cars honk and surge forward at the exact same millisecond, they cause a pileup. Randomizing when each car restarts clears the jam smoothly.

### 4. Internal Working
```mermaid
flowchart TD
    Start["Attempt 0"] --> Call["Invoke Downstream (with Timeout)"]
    Call --> OK{"Success?"}
    OK -->|Yes| Return["Return Response"]
    OK -->|No| Retryable{"Is Error Retryable?"}
    Retryable -->|No| Raise["Fail Fast (Raise)"]
    Retryable -->|Yes| Left{"Attempts Left?"}
    Left -->|No| Raise
    Left -->|Yes| Sleep["Sleep: Full Jitter Backoff"]
    Sleep --> Call
```

### 5. Coding (Production Retry Decorator)
```python
import functools, logging, random, time

def retry(max_attempts=3, base_delay=0.1, max_delay=5.0, retry_on=(TransientError,)):
    def decorator(fn):
        @functools.wraps(fn)
        def wrapper(*args, **kwargs):
            for attempt in range(max_attempts):
                try:
                    return fn(*args, **kwargs)
                except retry_on as exc:
                    if attempt == max_attempts - 1:
                        raise
                    cap = min(max_delay, base_delay * (2 ** attempt))
                    delay = random.uniform(0, cap)  # Full jitter
                    logging.warning("Retrying %s (attempt %d) in %.3fs: %s", fn.__name__, attempt + 1, delay, exc)
                    time.sleep(delay)
        return wrapper
    return decorator
```

### 6. Failure Scenarios
- **Retrying Non-Idempotent Writes:** Retrying `POST /payments` without an idempotency key charges the user 3 times!
- **Retry Amplification:** Service A retries 3x $\to$ Service B retries 3x $\to$ Service C retries 3x = $3 \times 3 \times 3 = 27\times$ load spike! Always set a **total request deadline** and limit retries at the edge.

---

## 3. Timeouts

### 1. What
Upper bound on how long a caller waits for **connection establishment** (`connect_timeout`) and **response bytes** (`read_timeout`).

### 2. Why
Python's `requests.get(url)` has **NO default timeout (`timeout=None`)**! One hung upstream socket will freeze a worker thread forever until all threads are exhausted and the entire API goes down.

### 3. Analogy
Ordering pizza with a rule: "If it's not here in 30 minutes, cancel and cook at home." Without a timeout, you starve waiting forever.

### 4. Coding
```python
import asyncio

# Sync HTTP: ALWAYS pass (connect_timeout, read_timeout)
# requests.get("https://api.example.com", timeout=(2.0, 5.0))

# Asyncio: Python 3.11+ asyncio.timeout()
async def fetch_with_deadline(coro):
    async with asyncio.timeout(3.0):
        return await coro
```

### 5. Failure Scenarios
- **Timeout > Load Balancer Timeout:** If your API timeout is 60s but Nginx/ALB times out at 30s, the client gets `504` while your backend keeps wasting CPU.

---

## 4. Circuit Breaker

### 1. What
A stateful wrapper (`CLOSED` $\to$ `OPEN` $\to$ `HALF_OPEN`) that stops calling a failing dependency so it can recover and your service fails fast (e.g., returning cached/fallback data in 1ms instead of waiting 5s to timeout).

### 2. Why
Prevents **cascading failures** where one slow microservice exhausts threads/connections in every upstream service.

### 3. Internal Working
```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> OPEN: Failures >= threshold in window
    OPEN --> HALF_OPEN: Cooldown timer expires
    HALF_OPEN --> CLOSED: Probe request(s) succeed
    HALF_OPEN --> OPEN: Probe fails
```

### 4. Failure Scenarios
- **Shared State Missing in Multi-Worker Deployments:** In-memory circuit breakers work per-worker; for cluster-wide coordination, store failure counters in Redis (or use service mesh like Envoy/Istio).

---

## 5. Graceful Shutdown

### 1. What
Catching `SIGTERM` (sent by Docker/Kubernetes on deploy/scale-down) to:
1. Mark readiness probe `/health/ready` as `503` (stop receiving new traffic).
2. Finish in-flight requests / DB transactions.
3. Close DB pools, HTTP clients, and flush logs before exiting `0`.

### 2. Coding
```python
import signal

shutdown_requested = False

def handle_sigterm(signum, frame):
    global shutdown_requested
    shutdown_requested = True

signal.signal(signal.SIGTERM, handle_sigterm)
```

### 3. Failure Scenarios
- **Ignoring `SIGTERM`:** Kubernetes waits `terminationGracePeriodSeconds` (default 30s) and sends `SIGKILL`, corrupting mid-flight writes and dropping active user requests (`502 Bad Gateway`).

### 4. Interview + Exercise
Practice building a **Retry + Circuit Breaker** in [practice.ipynb](file:///d:/Akash-Data/DSA/NEW%20DSA/DSA/Practice/DSA-Practice/Python/02_Exception_Handling_Fault_Tolerance/practice.ipynb).
