# Module 8 — Real-World Capstone Projects (Deep Dive)

> **Projects:** Multi-Database ETL Pipeline, Resilient FastAPI Service, Large-Scale Background Processing System.

---

## Project 1: Multi-Database Resumable ETL Pipeline

### 1. Architecture
```mermaid
flowchart LR
    Src[("Source DB")] -->|"Keyset Batch (id > last_id LIMIT 500)"| Gen["Generator Stream (O(1) RAM)"]
    Gen -->|"Validate + Retry"| Trans["Transform"]
    Trans -->|"Valid Rows"| Dst[("Target DB: Idempotent Upsert + Checkpoint")]
    Trans -->|"Poison-Pill Rows"| DLQ[("Dead Letter Queue")]
```

### 2. Production Checklist
- **Memory:** Keyset pagination + generator streaming (never `fetchall()`).
- **Fault Tolerance:** Transient DB errors retried with exponential backoff + full jitter; malformed rows routed to **DLQ** so one bad row doesn't stall 10M good rows.
- **Recovery & Idempotency:** `INSERT ... ON CONFLICT DO UPDATE` + updating `etl_checkpoint` inside the **same atomic transaction**.

---

## Project 2: Resilient FastAPI Service

### 1. Architecture
```mermaid
flowchart LR
    Client["Client"] --> RL["Rate Limiter (429)"]
    RL --> MW["Correlation ID + Timing Middleware"]
    MW --> CB["Circuit Breaker"]
    CB -->|"CLOSED / HALF_OPEN"| Route["Route + Depends(get_db) + Timeout"]
    CB -->|"OPEN"| Fallback["Fast Fallback / 503"]
```

### 2. Production Checklist
- **Lifespan:** Create DB pool + `httpx.AsyncClient` once at startup; close cleanly on `SIGTERM`.
- **Probes:** `/health/live` (process only) and `/health/ready` (DB + Redis).
- **Observability:** `contextvars` JSON logs with `request_id` + Prometheus latency histogram.

---

## Project 3: Large-Scale Background Processing System

### 1. Architecture
```mermaid
flowchart LR
    API["API / Producers"] -->|"Bounded Queue (Backpressure)"| Q["Queue / Broker"]
    Q --> W1["Async Worker 1"]
    Q --> W2["Async Worker 2"]
    Q --> W3["Async Worker N"]
    W1 & W2 & W3 -->|"Idempotency Key Check"| DB[("DB")]
    W1 & W2 & W3 -->|"SIGTERM -> Drain -> Exit"| Drain["Graceful Shutdown"]
```

### 2. Production Checklist
- **Backpressure:** Bounded queue (`maxsize`) + `asyncio.Semaphore(N)` so workers don't OOM or DDoS downstream DBs.
- **Graceful Shutdown:** Stop accepting new jobs, push `None` sentinels, `await queue.join()`, and flush metrics.

---

Run the working end-to-end implementations of **Project 1 (Resumable ETL + DLQ)** and **Project 3 (Async Worker Pool + Graceful Drain)** in [practice.ipynb](file:///d:/Akash-Data/DSA/NEW%20DSA/DSA/Practice/DSA-Practice/Python/08_Real_World_Projects/practice.ipynb)!
