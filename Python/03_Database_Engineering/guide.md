# Module 3 — Database Engineering

> **Topics:** SQL Connections, Connection Pooling, Transactions, Rollback, Batch Processing, Checkpointing, Cursors, Idempotency, Recovery.

---

## Concept 1: SQL Connections & Connection Pooling

### 1. What
A **Connection Pool** pre-creates and reuses a bounded set of database TCP connections instead of opening/closing a new connection per request.

### 2. Why
Opening a Postgres/MySQL connection involves TCP + TLS handshake + authentication + server process/thread spawn (~20–100ms). Under 1,000 RPS, opening connections per request crashes the DB (`max_connections` exhausted).

### 3. Analogy
A **fleet of delivery trucks (pool)** parked at the warehouse: drivers borrow a truck, make a delivery, and return it to the pool—rather than manufacturing a new truck for every package.

### 4. Internal Working
```mermaid
flowchart LR
    App["App Workers"] -->|"acquire()"| Pool["Connection Pool (size=10, max_overflow=5)"]
    Pool -->|"Checkout idle conn"| DB[("Database")]
    DB -->|"Return conn on context exit"| Pool
```

### 5. Coding
```python
import sqlite3
from contextlib import contextmanager

@contextmanager
def transaction(conn: sqlite3.Connection):
    try:
        yield conn
        conn.commit()
    except Exception:
        conn.rollback()
        raise
```

### 6. Failure Scenarios
- **Connection Leak:** Forgetting `conn.close()` or not using `with` blocks exhausts the pool, hanging all requests.
- **Stale Connections:** DB restarts or firewall drops idle TCP connections (`pool_pre_ping=True` in SQLAlchemy solves this).

---

## Concept 2: Transactions, Rollback, Cursors & Batch Processing

### 1. What
- **Transaction (ACID):** Groups multiple SQL statements so **all succeed (`COMMIT`)** or **none apply (`ROLLBACK`)**.
- **Batch Processing + Server-Side Cursors:** Reading/writing millions of rows in chunks (`batch_size=1000`) instead of `fetchall()` into RAM.

### 2. Why
Prevents partial updates (e.g., debiting Account A without crediting Account B) and prevents OOM crashes during ETL jobs.

### 3. Analogy
- **Transaction:** Buying a house—money and keys only exchange if *both* signatures succeed.
- **Batching:** Moving 10,000 books in boxes of 50 instead of trying to carry all 10,000 at once.

### 4. Internal Working
Databases use a **Write-Ahead Log (WAL)** and **MVCC** (Multi-Version Concurrency Control). Uncommitted changes are isolated until `COMMIT`; on `ROLLBACK` or crash, undo/redo logs restore consistency.

### 5. Failure Scenarios
- **`SELECT *` + `fetchall()` on 10M rows:** Crashes Python worker with `MemoryError`.
- **Huge Single Transaction:** Updating 5M rows in one transaction locks tables and bloats WAL logs. Always commit in batches!

---

## Concept 3: Checkpointing, Idempotency & Crash Recovery

### 1. What
- **Idempotency:** Executing the same operation multiple times produces the **exact same state** as executing it once (via `idempotency_key` / `UPSERT` `ON CONFLICT DO NOTHING/UPDATE`).
- **Checkpointing:** Persisting the last successfully processed `offset` / `cursor_id` so a crashed job resumes from the checkpoint instead of row 0.

### 2. Why
Networks fail, pods restart, and jobs get retried. Without idempotency + checkpointing, retries cause duplicate charges or 10-hour restarts.

### 3. Analogy
- **Checkpointing:** Video game save points—if you lose a life, you restart from the last checkpoint, not Level 1.
- **Idempotency:** An elevator button—pressing it 5 times still calls the elevator once.

### 4. Internal Working
```mermaid
flowchart TD
    Start["Read Checkpoint (last_id)"] --> Fetch["Fetch Next Batch (id > last_id LIMIT 500)"]
    Fetch --> Empty{"Empty?"}
    Empty -->|Yes| Done["Job Complete"]
    Empty -->|No| Tx["BEGIN TX: Upsert Rows (Idempotent) + Update Checkpoint"]
    Tx --> Commit["COMMIT"]
    Commit --> Fetch
```

### 5. Interview + Exercise
<details>
<summary><b>Interview Q:</b> How do you make an ETL pipeline both resumable and idempotent?</summary>

1. Use **deterministic primary/idempotency keys** with `INSERT ... ON CONFLICT DO UPDATE/NOTHING` (Upsert).
2. Update the **checkpoint table inside the same DB transaction** as the batch write so they commit atomically.

</details>

Run the hands-on SQLite transaction, batching, checkpointing, and idempotency simulations in [practice.ipynb](file:///d:/Akash-Data/DSA/NEW%20DSA/DSA/Practice/Python/03_Database_Engineering/practice.ipynb).
