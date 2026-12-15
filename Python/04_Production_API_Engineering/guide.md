# Module 4 — Production API Engineering

> **Topics:** FastAPI, Middleware, Dependency Injection, Async vs. Sync, Background Tasks, Rate Limiting, API Performance.

---

## Concept 1: FastAPI, Dependency Injection & Middleware

### 1. What
- **FastAPI:** High-performance ASGI web framework using Python type hints + Pydantic for automatic validation and OpenAPI docs.
- **Dependency Injection (`Depends`):** Declaratively providing DB sessions, auth users, or config to route handlers.
- **Middleware:** Code wrapping every request/response (request IDs, timing, auth, CORS).

### 2. Why
Eliminates boilerplate validation, decouples business logic from infrastructure (easy to mock in tests), and centralizes cross-cutting concerns.

### 3. Analogy
- **Middleware:** Airport security—every passenger passes through it before reaching any gate.
- **Dependency Injection:** A surgeon asking for "a sterilized scalpel" (`Depends(get_db)`) without having to manufacture it inside the operating room.

### 4. Internal Working
```mermaid
flowchart LR
    Req["HTTP Request"] --> MW1["Middleware: Request ID & Timer"]
    MW1 --> Val["Pydantic Validation"]
    Val --> DI["Dependency Injection (get_db, get_user)"]
    DI --> Route["Route Handler"]
    Route --> Cleanup["DI Cleanup (yield teardown)"]
    Cleanup --> MW2["Middleware: Log Latency"]
    MW2 --> Resp["HTTP Response"]
```

### 5. Coding (FastAPI Pattern)
```python
# Production FastAPI pattern (reference)
# from fastapi import FastAPI, Depends, Request
# app = FastAPI()
#
# def get_db():
#     db = SessionLocal()
#     try:
#         yield db
#     finally:
#         db.close()
#
# @app.get("/users/{user_id}")
# async def read_user(user_id: int, db=Depends(get_db)):
#     return {"user_id": user_id}
```

### 6. Failure Scenarios
- **Blocking the Event Loop:** Calling `time.sleep()` or synchronous `requests.get()` inside an `async def` route freezes the *entire* server for all concurrent users!
- **Leaking DB Sessions:** Using `return db` instead of `yield db` in `Depends` skips `finally: db.close()`.

---

## Concept 2: Async vs. Sync Routes & Background Tasks

### 1. What
- **`async def`:** Runs directly on the single-threaded **asyncio event loop** (must only `await` non-blocking I/O).
- **`def` (sync) in FastAPI:** Automatically offloaded to AnyIO's **worker threadpool** so blocking calls don't freeze the event loop.
- **Background Tasks:** Returning `202 Accepted` immediately while sending emails/webhooks after the response.

### 2. Why
Maximizes throughput for I/O-bound APIs and keeps P99 latency low by moving slow non-critical work off the request path.

### 3. Analogy
A restaurant waiter (`async def`) takes orders from 10 tables while the kitchen cooks (`await`), rather than standing motionless staring at the stove for 15 minutes (`time.sleep`).

### 4. Failure Scenarios
- **CPU-heavy work in `async def` or `BackgroundTasks`:** Blocks the event loop or dies if the pod restarts. Heavy/critical async jobs belong in a durable queue (Celery / RQ / Kafka).

---

## Concept 3: Rate Limiting & API Performance

### 1. What
Controlling request rates per user/IP (e.g., **Token Bucket** or **Sliding Window**) and optimizing API latency (pagination, caching, connection reuse, compression).

### 2. Why
Protects APIs from abusive traffic, DDoS, and noisy neighbors, while keeping P95/P99 latency fast.

### 3. Analogy
A **Token Bucket** is like a bucket that refills at $R$ tokens/sec up to capacity $C$. Each API request spends 1 token; if the bucket is empty, return `429 Too Many Requests`.

### 4. Internal Working
```mermaid
flowchart TD
    Req["Incoming Request"] --> Bucket{"Tokens >= 1?"}
    Bucket -->|Yes| Dec["tokens -= 1 -> Process Request (200 OK)"]
    Bucket -->|No| Reject["Return 429 Too Many Requests + Retry-After"]
```

### 5. Interview + Exercise
<details>
<summary><b>Interview Q:</b> In FastAPI, when should you use <code>def</code> vs <code>async def</code> for an endpoint?</summary>

Use `async def` when using **async** libraries (`httpx`, `asyncpg`). Use plain `def` when calling **blocking/sync** libraries (`requests`, `psycopg2`, `sqlite3`) so FastAPI runs it in a threadpool instead of blocking the event loop.

</details>

Test a working **Token Bucket Rate Limiter** and **Middleware + DI Pipeline** in [practice.ipynb](file:///d:/Akash-Data/DSA/NEW%20DSA/DSA/Practice/Python/04_Production_API_Engineering/practice.ipynb).
