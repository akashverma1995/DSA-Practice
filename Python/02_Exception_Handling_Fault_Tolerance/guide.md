# Module 2 — Exception Handling & Fault Tolerance

> **Topics:** Exceptions, Custom Exceptions, Retry, Exponential Backoff + Jitter, Timeout, Circuit Breaker, Graceful Shutdown.

---

## Concept 1: Exceptions & Custom Exception Hierarchies

### 1. What
Structured error signaling (`try / except / else / finally`) and domain-specific exception classes inheriting from `Exception`.

### 2. Why
Distinguishes **recoverable transient errors** (network timeout $\to$ retry) from **permanent business/validation errors** (invalid card $\to$ fail fast).

### 3. Analogy
A hospital triage desk: a paper cut goes to a nurse, a fracture goes to X-ray, and a cardiac arrest triggers an immediate code blue—never swallow all alarms into one silent bucket.

### 4. Internal Working
Raising an exception unwinds the CPython call stack frame by frame, looking for a matching `except` table entry (`co_exceptiontable` in Python 3.11+ gives zero-cost `try` blocks when no exception occurs). `finally` is guaranteed to execute even on `return` or re-raise.

### 5. Coding
```python
class AppError(Exception):
    """Base application exception."""

class TransientError(AppError):
    """Safe to retry (e.g., 503, timeout)."""

class ValidationError(AppError):
    """Do NOT retry; fix input."""
```

### 6. Failure Scenarios
- **Bare `except:` or `except Exception: pass`:** Silently hides bugs, `KeyboardInterrupt`, or DB corruption.
- **Losing Stack Trace:** Using `raise new_err` instead of `raise new_err from original_err`.

### 7. Interview + Exercise
<details>
<summary><b>Interview Q:</b> What is the difference between `except:` and `except Exception:`?</summary>

Bare `except:` catches `BaseException`, which includes `SystemExit` and `KeyboardInterrupt` (Ctrl+C), preventing clean process termination. Always catch `Exception` or specific subclasses.

</details>

---

## Concept 2: Retry, Exponential Backoff & Jitter + Timeout

### 1. What
Automatically re-attempting failed transient operations with exponentially increasing delays (`base * 2^attempt`) plus random **jitter**, bounded by strict **timeouts**.

### 2. Why
Without backoff + jitter, 10,000 clients retrying at the exact same second create a **Thundering Herd** that DDoSes your own recovering server.

### 3. Analogy
If a busy restaurant line is disconnected, waiting 1s, then 2s + random seconds, then 4s + random seconds gives the kitchen time to clear orders instead of everyone redialing simultaneously.

### 4. Internal Working
```mermaid
flowchart LR
    Call["Call Service (with Timeout)"] --> OK{"Success?"}
    OK -->|Yes| Done["Return Result"]
    OK -->|Transient Error| Check{"attempt < max_retries?"}
    Check -->|Yes| Wait["Sleep: min(cap, base * 2^attempt) + random_jitter"]
    Wait --> Call
    Check -->|No| Fail["Raise Final Error"]
```

### 5. Coding
```python
import random, time

def retry_with_backoff(fn, max_retries=3, base_delay=0.1):
    for attempt in range(max_retries + 1):
        try:
            return fn()
        except TransientError:
            if attempt == max_retries:
                raise
            delay = base_delay * (2 ** attempt) + random.uniform(0, 0.05)
            time.sleep(delay)
```

### 6. Failure Scenarios
- **Retrying Non-Idempotent Operations:** Retrying a `POST /charge` without an idempotency key double-charges the customer!
- **Missing Timeouts:** A hung socket blocks a worker thread forever until all threads are exhausted.

---

## Concept 3: Circuit Breaker & Graceful Shutdown

### 1. What
- **Circuit Breaker:** State machine (`CLOSED -> OPEN -> HALF_OPEN`) that fails fast when a downstream dependency is unhealthy.
- **Graceful Shutdown:** Handling `SIGTERM` / `SIGINT` to stop accepting new work and finish in-flight requests before exiting.

### 2. Why
Prevents **cascading failures** across microservices and prevents corrupting in-progress database writes during Kubernetes pod restarts.

### 3. Analogy
An electrical **circuit breaker** trips (`OPEN`) when there's a short circuit so your house doesn't burn down, then periodically lets you test flipping it back (`HALF_OPEN`).

### 4. Internal Working
```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> OPEN: failure_count >= threshold
    OPEN --> HALF_OPEN: recovery_timeout elapsed
    HALF_OPEN --> CLOSED: probe succeeds
    HALF_OPEN --> OPEN: probe fails
```

### 5. Failure Scenarios
- **No Half-Open Probe:** Circuit stays `OPEN` forever even after downstream recovers.
- **Ignoring `SIGTERM`:** Container orchestrator sends `SIGKILL` after 30s, killing active DB transactions mid-flight.

### 6. Interview + Exercise
Open [practice.ipynb](file:///d:/Akash-Data/DSA/NEW%20DSA/DSA/Practice/Python/02_Exception_Handling_Fault_Tolerance/practice.ipynb) to run and build a working **Circuit Breaker** and **Retry with Exponential Backoff + Jitter**.
