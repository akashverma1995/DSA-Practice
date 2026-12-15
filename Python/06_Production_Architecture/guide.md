# Module 6 — Production Architecture (Deep Dive)

> **Topics:** Structured Logging, Monitoring, Tracing, Docker, Configuration, Health Checks, CI/CD.

---

## 1. Observability: Structured Logging, Metrics & Tracing

### 1. What
The **Three Pillars of Observability**:
1. **Structured Logs (JSON):** Event records with `timestamp`, `level`, `request_id`, `user_id`, `latency_ms`.
2. **Metrics (Prometheus):** Numeric time-series (**RED**: Rate, Errors, Duration; **USE**: Utilization, Saturation, Errors).
3. **Distributed Tracing (OpenTelemetry):** End-to-end waterfall of spans across services via `traceparent` HTTP headers.

### 2. Why
When P99 latency spikes from 40ms to 4,000ms, metrics tell you *when* it happened, traces tell you *which microservice/SQL query* was slow, and logs tell you *why* it failed.

### 3. Internal Working (`contextvars`)
```mermaid
flowchart LR
    Req["HTTP Request (X-Request-ID: abc)"] --> CV["ContextVar.set('abc')"]
    CV --> Log1["JSON Log 1: {req_id: abc, msg: 'start'}"]
    CV --> Async["await db.query()"]
    Async --> Log2["JSON Log 2: {req_id: abc, msg: 'done'}"]
```
Python's `contextvars.ContextVar` is **async-task-safe** (unlike `threading.local()`), so concurrent coroutines never bleed `request_id`s into each other's logs!

### 4. Failure Scenarios
- **PII / Secret Leakage:** Logging raw request headers or payloads dumps `Authorization: Bearer ...` or passwords into Datadog/ELK. Always redact sensitive keys!
- **High-Cardinality Metric Labels:** Never put `user_id`, `email`, or `request_id` in Prometheus labels (explodes time-series RAM). Keep those in logs/traces only.

---

## 2. Configuration Management & Health Checks

### 1. What
- **12-Factor Config:** Store config in environment variables, validate **at startup** (fail fast if `DATABASE_URL` is missing).
- **Kubernetes Probes:**
  - **Liveness (`/health/live`):** Is the event loop / process alive? (No external DB checks!)
  - **Readiness (`/health/ready`):** Are DB, Redis, and pools ready to serve traffic?
  - **Startup (`/health/startup`):** Has heavy initialization (ML model load) finished?

### 2. Failure Scenarios
- **Checking Postgres in `/health/live`:** If Postgres has a 10s hiccup, Kubernetes kills and restarts all your API pods simultaneously, turning a blip into a total outage!

---

## 3. Docker & CI/CD

### 1. What
- **Docker Best Practices:**
  1. Multi-stage build (`builder` installs wheels $\to$ `runtime` copies only site-packages + app).
  2. Put `COPY requirements.txt` + `pip install` **before** `COPY . .` for layer caching.
  3. Run as **non-root user** (`USER appuser`).
  4. Use **exec form** `CMD ["uvicorn", ...]` so `uvicorn` is PID 1 and receives `SIGTERM` directly (shell form `CMD uvicorn ...` wraps it in `/bin/sh -c` which swallows `SIGTERM`!).
- **CI/CD Pipeline:**
  `ruff check` (lint) $\to$ `mypy` (types) $\to$ `pytest --cov` (tests) $\to$ `docker build` $\to$ `trivy` (vuln scan) $\to$ Canary/Rolling deploy.

### 2. Interview + Exercise
<details>
<summary><b>Interview Q:</b> Why must Docker <code>CMD</code> use JSON exec form <code>["python", "app.py"]</code> instead of shell form <code>python app.py</code>?</summary>

Shell form runs `/bin/sh -c "python app.py"`, making `sh` PID 1. When Kubernetes sends `SIGTERM`, `sh` often does not forward it to Python, causing graceful shutdown to fail and forcing a hard `SIGKILL` after 30s.

</details>

Run the **`contextvars` JSON Logger** and **Readiness Health Checker** in [practice.ipynb](file:///d:/Akash-Data/DSA/NEW%20DSA/DSA/Practice/DSA-Practice/Python/06_Production_Architecture/practice.ipynb).
