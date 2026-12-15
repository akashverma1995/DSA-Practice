# Module 4 — Production API Engineering (Deep Dive)

> **Topics:** FastAPI, Middleware, Dependency Injection, Async/Sync, Background Tasks, Rate Limiting, API Performance.

---

## 1. FastAPI, ASGI & Pydantic Validation

### 1. What
- **ASGI (Asynchronous Server Gateway Interface):** Modern Python web standard (`uvicorn` / `hypercorn`) supporting `async/await`, WebSockets, and HTTP/2—replacing synchronous WSGI (`gunicorn` + `flask`).
- **FastAPI + Pydantic v2:** Uses Python type annotations + Rust-powered Pydantic v2 to validate JSON payloads at C-speed and auto-generate OpenAPI/Swagger schemas.

### 2. Why
Catches malformed payloads at the API boundary (`422 Unprocessable Entity`) before they ever touch your database, with 5–20x faster serialization than pure-Python validators.

### 3. Analogy
An automated airport boarding gate: scans your passport (Pydantic schema) in milliseconds and rejects invalid tickets before you ever step onto the jet bridge (your business logic).

### 4. Internal Working
```mermaid
flowchart LR
    Client["Client"] --> Uvicorn["Uvicorn (ASGI Event Loop)"]
    Uvicorn --> MW["Middleware Stack"]
    MW --> Router["FastAPI Router + Pydantic v2"]
    Router --> DI["Depends() Graph"]
    DI --> Handler["Endpoint Handler"]
```

---

## 2. Middleware & Dependency Injection (`Depends`)

### 1. What
- **Middleware:** Wraps *every* HTTP request/response globally (request IDs, latency logging, CORS, security headers).
- **Dependency Injection (`Depends`):** Per-route or per-router composable providers (DB sessions, current authenticated user, feature flags) with automatic `yield` cleanup.

### 2. Why
- Keeps route handlers thin and focused on business logic.
- In tests, `app.dependency_overrides[get_db] = get_test_db` swaps production Postgres for an isolated test DB in 1 line!

### 3. Coding (Production FastAPI Pattern)
```python
# Reference FastAPI structure
# from fastapi import FastAPI, Depends, Request, HTTPException
# from starlette.middleware.base import BaseHTTPMiddleware
#
# class TimingMiddleware(BaseHTTPMiddleware):
#     async def dispatch(self, request: Request, call_next):
#         req_id = request.headers.get("X-Request-ID", uuid.uuid4().hex)
#         t0 = time.perf_counter()
#         response = await call_next(request)
#         response.headers["X-Request-ID"] = req_id
#         response.headers["X-Process-Time-Ms"] = f"{(time.perf_counter() - t0)*1000:.2f}"
#         return response
#
# async def get_db():
#     async with AsyncSessionLocal() as session:
#         yield session
```

### 4. Failure Scenarios
- **Using `BaseHTTPMiddleware` with Streaming Responses:** Starlette's `BaseHTTPMiddleware` buffers responses in memory and can break streaming; for high-throughput streaming, write a pure ASGI middleware (`__call__(scope, receive, send)`).

---

## 3. Async vs. Sync Routes & Background Tasks

### 1. What
- **`async def` route:** Runs **directly on the event loop**. Every I/O call inside MUST be `await`ed (`httpx.AsyncClient`, `asyncpg`, `redis.asyncio`).
- **`def` (sync) route:** FastAPI automatically runs it in an **AnyIO worker threadpool** (default 40 threads).
- **`BackgroundTasks`:** Runs lightweight post-response tasks (audit log, small email) in the same process after sending the HTTP response.

### 2. Failure Scenarios (Critical Production Traps!)
1. **Calling `time.sleep()` or `requests.get()` inside `async def`:** Freezes the **entire event loop**! Zero other users can be served while that call blocks.
2. **Threadpool Starvation in `def` routes:** If 40 slow sync requests block all 40 AnyIO threads, all sync routes stall.
3. **Using `BackgroundTasks` for Critical Jobs:** If the pod restarts 100ms after returning `200 OK`, the background task is lost forever! Use a durable queue (Celery / ARQ / Kafka) for critical jobs.

---

## 4. Rate Limiting & API Performance

### 1. What
- **Rate Limiting:** Protecting endpoints from abuse/DDoS using **Token Bucket** or **Sliding Window** algorithms (returning `429 Too Many Requests` + `Retry-After`).
- **Performance Optimizations:**
  - Reuse a single `httpx.AsyncClient` via FastAPI `lifespan` (connection pooling).
  - Use `ORJSONResponse` for fast JSON serialization.
  - Eliminate **N+1 queries** (`selectinload` / `joinedload`).
  - Use **cursor pagination** instead of `OFFSET`.

### 2. Coding (Distributed Redis Sliding Window Rate Limiter)
```python
# Atomic Redis Rate Limiter concept (Lua or Pipeline):
# Key = f"rl:{user_id}:{current_minute}"
# count = await redis.incr(key)
# if count == 1:
#     await redis.expire(key, 60)
# if count > LIMIT:
#     raise HTTPException(status_code=429, headers={"Retry-After": "60"})
```

### 3. Interview + Exercise
<details>
<summary><b>Interview Q:</b> How do you prevent an N+1 query problem in an API returning 100 orders and their items?</summary>

Instead of querying `SELECT * FROM items WHERE order_id = ?` inside a loop (1 + 100 queries), use eager loading (`joinedload` or `selectinload` in SQLAlchemy) to fetch all items in **1 or 2 queries** (`WHERE order_id IN (...)`).

</details>

Run the **Token Bucket Rate Limiter** and **DI + Middleware Simulation** in [practice.ipynb](file:///d:/Akash-Data/DSA/NEW%20DSA/DSA/Practice/DSA-Practice/Python/04_Production_API_Engineering/practice.ipynb).
