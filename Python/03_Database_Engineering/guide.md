# Module 3 — Database Engineering (Deep Dive)

> **Topics:** SQL Connections, Connection Pooling, Transactions, Rollback, Batch Processing, Checkpointing, Cursors, Idempotency, Recovery.

---

## 1. SQL Connections & Connection Pooling

### 1. What
A **Connection Pool** maintains a warm cache of open TCP/TLS database connections shared across application threads/tasks.

### 2. Why
Creating a Postgres connection costs ~20–100ms (TCP + TLS + auth + backend process fork) and ~10 MB RAM on the DB server. At 500 RPS without pooling, the DB spends 100% CPU on handshakes and hits `FATAL: remaining connection slots are reserved`.

### 3. Analogy
A **fleet of taxis** parked outside a hotel: guests hop into an idle taxi and drop it off for the next guest, rather than assembling a new car from scratch for every trip.

### 4. Internal Working
```mermaid
flowchart LR
    W1["Worker 1"] -->|"checkout"| Pool["Pool (pool_size=10, max_overflow=5)"]
    W2["Worker 2"] -->|"checkout"| Pool
    Pool -->|"pool_pre_ping (SELECT 1)"| DB[("PostgreSQL / MySQL")]
```
Key SQLAlchemy / Psycopg Pool Parameters:
- `pool_size`: Steady-state open connections.
- `max_overflow`: Extra burst connections allowed temporarily.
- `pool_timeout`: Seconds to wait before raising `TimeoutError` if pool is full.
- `pool_pre_ping=True`: Runs lightweight `SELECT 1` before checkout to discard stale/dropped connections.
- `pool_recycle=1800`: Reconnects connections older than 30 mins (avoids firewall/NAT idle drops).

### 5. Failure Scenarios
- **Connection Leak:** Opening a connection without `with` / `try...finally: conn.close()` permanently removes it from the pool until the app hangs.
- **Over-sized Pools:** 20 app pods $\times$ `pool_size=25` = 500 connections, overwhelming Postgres! Use **PgBouncer** in transaction pooling mode.

---

## 2. Transactions, Isolation Levels & Rollback

### 1. What
A **Transaction** wraps multiple SQL operations into an atomic **ACID** unit (`BEGIN` $\to$ `COMMIT` or `ROLLBACK`).

### 2. Why
Ensures **Atomicity** (debit + credit both happen or neither happens) and **Isolation** (concurrent transactions don't corrupt each other's reads).

### 3. Internal Working (Isolation Levels)
| Level | Dirty Read | Non-Repeatable Read | Phantom Read | Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **READ COMMITTED** (Postgres default) | No | Possible | Possible | Standard CRUD |
| **REPEATABLE READ** (MySQL default) | No | No | Prevented in PG | Financial reports |
| **SERIALIZABLE** | No | No | No | Strict inventory / ledger |

### 4. Coding (Safe Transaction Context Manager + Row Locking)
```python
import sqlite3
from contextlib import contextmanager

@contextmanager
def atomic_tx(conn: sqlite3.Connection):
    try:
        yield conn
        conn.commit()
    except Exception:
        conn.rollback()
        raise

# In Postgres, prevent race conditions on balance updates with:
# SELECT balance FROM accounts WHERE id = %s FOR UPDATE;
```

### 5. Failure Scenarios
- **Read-Modify-Write Race (Lost Update):** Two requests read `balance=100`, both subtract `30`, both write `70` instead of `40`. Fix: use `UPDATE accounts SET balance = balance - 30 WHERE id = 1 AND balance >= 30` or `SELECT ... FOR UPDATE`.
- **Deadlocks:** TX1 locks row A then wants row B; TX2 locks row B then wants row A. Fix: always lock rows in **sorted ID order** and retry on deadlock (`SerializationFailure`).

---

## 3. Batch Processing, Cursors & Keyset Pagination

### 1. What
Processing large datasets in bounded chunks (`1,000` rows at a time) using **server-side cursors** or **keyset pagination** (`WHERE id > last_id LIMIT 1000`).

### 2. Why
- `cursor.fetchall()` on 10M rows loads gigabytes into Python RAM $\to$ `OOMKilled`.
- `OFFSET 1000000 LIMIT 1000` forces the DB to scan and discard 1,000,000 rows ($O(N)$ per page $\to$ $O(N^2)$ total!). **Keyset pagination** (`id > last_id`) uses the B-Tree index in $O(\log N)$!

### 3. Analogy
To resume reading a 1,000-page book, you use a **bookmark (`id > last_id`)** rather than counting from Page 1 every time (`OFFSET 850`).

### 4. Failure Scenarios
- **Long-Running Single Transaction:** Updating 5M rows in one transaction holds locks for minutes and bloats the DB Write-Ahead Log (WAL). Commit in batches of 500–5,000 rows.

---

## 4. Checkpointing, Idempotency & Crash Recovery

### 1. What
- **Idempotency:** Running the same operation $N$ times yields the exact same DB state as running it once (`INSERT ... ON CONFLICT DO UPDATE/NOTHING`).
- **Checkpointing:** Storing the last committed `cursor_id` / `offset` atomically with the target write so a crashed job resumes cleanly.

### 2. Internal Working
```mermaid
flowchart TD
    ReadCP["1. Read last_id from checkpoint table"] --> Batch["2. Fetch batch: WHERE id > last_id ORDER BY id LIMIT 1000"]
    Batch --> Empty{"Rows == 0?"}
    Empty -->|Yes| Done["Complete"]
    Empty -->|No| Atomic["3. BEGIN TX: Upsert target rows + Update checkpoint(last_id)"]
    Atomic --> Commit["4. COMMIT"]
    Commit --> Batch
```

### 3. Interview + Exercise
<details>
<summary><b>Interview Q:</b> What is the Transactional Outbox Pattern, and why is it used?</summary>

If your service writes to Postgres AND publishes an event to Kafka, the DB commit could succeed while Kafka fails (or vice versa). With the **Outbox Pattern**, you insert the event into an `outbox` table **inside the same DB transaction**, and a separate relay/CDC worker (Debezium) reliably publishes it to Kafka.

</details>

Run the interactive **Connection Pool**, **Rollback**, and **Idempotent Checkpoint** simulations in [practice.ipynb](file:///d:/Akash-Data/DSA/NEW%20DSA/DSA/Practice/DSA-Practice/Python/03_Database_Engineering/practice.ipynb).
