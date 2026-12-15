# Module 6 — Production Architecture

> **Topics:** Structured Logging, Monitoring, Tracing, Docker, Configuration, Health Checks, CI/CD.

---

## Concept 1: Structured Logging, Monitoring & Distributed Tracing

### 1. What
- **Structured Logging:** Emitting machine-parseable JSON logs with `timestamp`, `level`, `request_id`, and context instead of plain `print()`.
- **Monitoring (Metrics):** Aggregated numbers over time (RED metrics: **R**ate, **E**rrors, **D**uration P50/P95/P99).
- **Tracing:** Tracking a single request across multiple services via a `trace_id` / `correlation_id`.

### 2. Why
When production breaks at 3 AM, `print("error happened")` is useless. Structured JSON logs + `trace_id` let you filter all logs for one failing user request in seconds.

### 3. Analogy
- **Metrics:** A car's dashboard (speed, RPM, engine temp).
- **Logs:** A flight's black-box event recorder.
- **Tracing:** A package tracking number showing every warehouse scan from pickup to delivery.

### 4. Internal Working
Use `contextvars.ContextVar` in Python to attach `request_id` automatically to every log line across `async` tasks without passing `request_id` into every function signature!

### 5. Failure Scenarios
- **Logging Sensitive Data (PII):** Printing passwords, JWT tokens, or credit cards into logs creates severe security/compliance incidents.
- **High-Cardinality Metric Labels:** Putting `user_id` as a Prometheus label explodes time-series memory and crashes your monitoring server.

---

## Concept 2: Configuration (12-Factor App) & Health Checks

### 1. What
- **Configuration:** Loading secrets and environment settings from **environment variables** (validated at startup via Pydantic `BaseSettings`), never hardcoded in Git.
- **Health Checks:**
  - **Liveness (`/health/live`):** Is the process alive (not deadlocked)?
  - **Readiness (`/health/ready`):** Can it serve traffic (DB + Redis reachable)?

### 2. Why
Allows the exact same Docker image to run in `dev`, `staging`, and `prod`, and lets Kubernetes avoid routing traffic to pods whose DB connection isn't ready yet.

### 3. Analogy
- **Liveness:** "Are you awake?"
- **Readiness:** "Do you have your tools and are you ready to take customers?"

### 4. Failure Scenarios
- **Checking Downstream APIs in `/health/live`:** If Stripe goes down, your liveness probe fails $\to$ Kubernetes restarts all your pods in a crash loop! Only check local process health in `/health/live`.

---

## Concept 3: Docker & CI/CD

### 1. What
- **Docker:** Packaging app + exact Python version + dependencies into a reproducible container image (multi-stage builds, non-root user).
- **CI/CD:** Automated pipeline: `lint (ruff)` $\to$ `typecheck (mypy)` $\to$ `test (pytest)` $\to$ `build image` $\to$ `deploy`.

### 2. Why
Eliminates *"works on my machine"* and catches regressions before code ever reaches production.

### 3. Production Dockerfile Pattern
```dockerfile
FROM python:3.12-slim AS base
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
RUN useradd -m appuser && USER appuser
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 4. Interview + Exercise
<details>
<summary><b>Interview Q:</b> Why should you put <code>COPY requirements.txt</code> and <code>pip install</code> before <code>COPY . .</code> in a Dockerfile?</summary>

Docker caches layers sequentially. Putting dependency installation before copying application source code ensures `pip install` is cached whenever only `.py` files change, making CI builds 10x faster.

</details>

Run the **JSON Structured Logger with `contextvars`**, **Startup Config Validator**, and **Liveness/Readiness Health Checker** in [practice.ipynb](file:///d:/Akash-Data/DSA/NEW%20DSA/DSA/Practice/Python/06_Production_Architecture/practice.ipynb).
