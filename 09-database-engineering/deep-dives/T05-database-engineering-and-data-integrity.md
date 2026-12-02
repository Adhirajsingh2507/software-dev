# 05 — Database Engineering and Data Integrity

> **Prerequisites:** basic SQL (SELECT/INSERT/JOIN), 01, 02.
> **Connects to:** 08 (concurrency — isolation and locking live here), 06 (idempotency keys are stored here), 11 (indexes, query plans), 13 (migrations in deployment), 14 (retention/deletion).
>
> **Learning objectives** — after this topic you can:
> 1. Model entities and relationships with keys and constraints that make invalid states unrepresentable.
> 2. Explain ACID, isolation levels and the anomalies each prevents.
> 3. Choose between optimistic and pessimistic locking.
> 4. Design indexes from query patterns and read a basic `EXPLAIN`.
> 5. Plan safe migrations, backups, and restores.

---

## Goal

Treat the database as **the guardian of correctness**, not a bag of JSON: encode invariants as constraints, use transactions deliberately, and make data survive bugs, concurrency, and disasters.

## Why it matters (Motivation)

Application code is replaced every few years; **data lives for decades** and outlives every bug that touched it. A bug in code is fixed by deploying; a bug in data — duplicate payments, orphaned rows, a lost update — must be found, reconciled, and explained to customers.

The database is the one component that sees **every** write from **every** code path (API, workers, scripts, admin tools). That makes it the only place an invariant can be truly guaranteed.

## Intuition

### Explain like I'm 12
A database is like a school's official record book. Teachers (your code) write in it. If the book itself has rules — "every student must have a class", "no two students can have the same roll number" — then even a careless teacher can't make a mess. If the rules only live in the teachers' heads, eventually someone forgets.

### Analogy: a bank vault with procedures
- **Constraints** are the vault's physical locks — they work even if a guard is asleep.
- **Transactions** are the rule "a transfer is either fully done or not done at all" — no money vanishes mid-transfer.
- **Isolation** is the rule about what one clerk sees while another clerk is mid-transfer.
- **Backups** are the copy of the ledger in another city.

### Mental model: layers of defence for one invariant
```
  "Each email is unique"
     ├─ UI hint ............ convenience
     ├─ validator .......... nice error message
     ├─ service check ...... business context
     └─ UNIQUE INDEX ....... ★ the only one that holds under concurrency, scripts, and bugs
```

### One memorable example
**The double payment.** Customer clicks Pay twice. Two requests, two `INSERT INTO payments`. Fix stack: an **idempotency key** (topic 06) stored with a **unique constraint**, the insert and the order state change in **one transaction**, provider-side idempotency, and a nightly **reconciliation** job comparing your payments table to the provider's settlement report. Each layer catches what the previous misses.

## Theory

### 1. Data modelling
- **Primary key:** stable identity. Prefer surrogate keys (`uuid`/`bigint identity`); keep natural keys (email) as `UNIQUE`.
- **Foreign key:** referential integrity. Decide `ON DELETE` deliberately: `RESTRICT` (default-safe), `CASCADE` (owned children), `SET NULL` (optional link).
- **Relationships:** 1–1 (FK + UNIQUE), 1–N (FK on the N side), N–M (join table with composite PK).
- **Normalisation** (≈ 3NF): each fact stored once → no update anomalies. **Denormalise** deliberately for read performance, and own the job of keeping copies in sync.
- **Constraints:** `NOT NULL`, `UNIQUE`, `CHECK`, `FOREIGN KEY`, `EXCLUDE` (Postgres; e.g. no overlapping bookings).
- **Soft vs hard delete:** soft (`deleted_at`) keeps history but every query must filter it and uniqueness must become partial (`UNIQUE … WHERE deleted_at IS NULL`). Hard delete is simpler and better for privacy (topic 14).

### 2. ACID
- **Atomicity:** all or nothing.
- **Consistency:** constraints hold before and after.
- **Isolation:** concurrent transactions don't see each other's partial work (to a configurable degree).
- **Durability:** committed = survives a crash (WAL, fsync).

### 3. Isolation anomalies and levels
| Anomaly | What happens |
|---|---|
| Dirty read | See another tx's uncommitted data |
| Non-repeatable read | Same row read twice, different values |
| Phantom read | Same query twice, different *set* of rows |
| Lost update | Two read-modify-writes; one overwrites the other |
| Write skew | Two txs read overlapping data, write disjoint rows, jointly violate an invariant (two doctors both go off-call) |

| Level (Postgres) | Prevents |
|---|---|
| Read Committed (default) | dirty reads |
| Repeatable Read (snapshot) | + non-repeatable, phantoms; detects some lost updates (serialization error) |
| Serializable (SSI) | all of the above incl. write skew — but you **must retry** on serialization failure (`40001`) |

### 4. Locking strategies
- **Atomic update** (best when possible): `UPDATE stock SET qty = qty - 1 WHERE id=$1 AND qty > 0` — check and write in one statement.
- **Pessimistic:** `SELECT … FOR UPDATE` locks the row until commit. Simple; serialises contention; watch for deadlocks.
- **Optimistic:** `version` column; `UPDATE … SET …, version = version+1 WHERE id=$1 AND version=$2`; 0 rows → conflict → 409 or retry. Great for low contention, human-edited records.
- **Deadlock:** tx A locks 1 then wants 2; tx B locks 2 then wants 1. Prevent by **locking in a consistent order**; DB detects and aborts one — retry it.

### 5. Indexes
- B-tree index = sorted structure → `O(log n)` lookup instead of full scan.
- Design from queries: equality columns first, then range/sort columns. `(tenant_id, created_at DESC)` serves "latest orders for tenant".
- Costs: slower writes, storage, and planner choices. Unused indexes are pure cost.
- Read plans with `EXPLAIN (ANALYZE, BUFFERS)`: look for `Seq Scan` on big tables, row-estimate mismatches, sorts spilling to disk.

### 6. Operations
- **Migrations:** versioned, forward-only, reviewed. Use **expand → migrate → contract** for zero downtime (add nullable column → backfill → deploy code using it → add constraint → drop old).
- **Connection pooling:** Postgres connections are processes (MBs each). Pool in-app (`pg.Pool`) and/or PgBouncer. Pool size ≈ small (tens), not thousands.
- **Read replicas:** scale reads; replicas lag → read-your-writes issues.
- **Partitioning:** split a big table by range (month) or hash; easier retention (drop old partition).
- **Sharding:** split data across servers; last resort — cross-shard queries/transactions get hard.
- **Backups:** full + WAL archiving → point-in-time recovery (PITR). **Test restores regularly.** An untested backup is a hope, not a plan.
- **Reconciliation:** periodic jobs that compare sources of truth and flag drift.

## Example

Seat booking (preview of topic 08):

```sql
CREATE TABLE seats (
  id         bigint PRIMARY KEY,
  show_id    bigint NOT NULL REFERENCES shows(id),
  booked_by  uuid REFERENCES users(id),
  version    int NOT NULL DEFAULT 0
);

-- Atomic conditional update: correct under any concurrency, no explicit lock.
UPDATE seats SET booked_by = $user, version = version + 1
WHERE id = $seat AND booked_by IS NULL
RETURNING id;
-- 1 row → you got it.  0 rows → someone else did → 409 SEAT_TAKEN.
```

## Implementation

A transfer with a transaction, consistent lock ordering, and constraints:

```sql
CREATE TABLE accounts (
  id            uuid PRIMARY KEY,
  tenant_id     uuid NOT NULL,
  balance_paise bigint NOT NULL CHECK (balance_paise >= 0)   -- invariant in the DB
);
CREATE TABLE transfers (
  id               uuid PRIMARY KEY,
  idempotency_key  text NOT NULL,
  tenant_id        uuid NOT NULL,
  from_id uuid NOT NULL REFERENCES accounts(id),
  to_id   uuid NOT NULL REFERENCES accounts(id),
  amount_paise bigint NOT NULL CHECK (amount_paise > 0),
  created_at timestamptz NOT NULL DEFAULT now(),
  CHECK (from_id <> to_id),
  UNIQUE (tenant_id, idempotency_key)                        -- double-submit defence
);
```

```ts
import { Pool } from "pg";
const pool = new Pool({ max: 20, idleTimeoutMillis: 30_000, statement_timeout: 5_000 } as any);

export async function transfer(t: { key: string; tenantId: string; from: string; to: string; amount: number }) {
  const client = await pool.connect();
  try {
    await client.query("BEGIN");
    // Lock both rows in a deterministic order → no deadlock between A→B and B→A.
    const [first, second] = [t.from, t.to].sort();
    await client.query("SELECT id FROM accounts WHERE id IN ($1,$2) ORDER BY id FOR UPDATE", [first, second]);

    await client.query(
      "UPDATE accounts SET balance_paise = balance_paise - $1 WHERE id = $2 AND tenant_id = $3",
      [t.amount, t.from, t.tenantId]); // CHECK constraint rejects overdraft
    await client.query(
      "UPDATE accounts SET balance_paise = balance_paise + $1 WHERE id = $2 AND tenant_id = $3",
      [t.amount, t.to, t.tenantId]);
    await client.query(
      `INSERT INTO transfers (id, idempotency_key, tenant_id, from_id, to_id, amount_paise)
       VALUES (gen_random_uuid(), $1, $2, $3, $4, $5)`,
      [t.key, t.tenantId, t.from, t.to, t.amount]);

    await client.query("COMMIT");
  } catch (e) {
    await client.query("ROLLBACK");
    throw e; // repository/handler translates 23505 → idempotent replay, 23514 → INSUFFICIENT_FUNDS
  } finally {
    client.release(); // ALWAYS — leaked connections exhaust the pool
  }
}
```

Zero-downtime migration (renaming `fullname` → `display_name`):
1. **Expand:** `ALTER TABLE users ADD COLUMN display_name text;` (nullable, instant)
2. Deploy code that **writes both**, reads old.
3. **Backfill** in batches: `UPDATE users SET display_name = fullname WHERE id IN (…batch…)`.
4. Deploy code that **reads new**.
5. **Contract:** add `NOT NULL` (via `CHECK … NOT VALID` then `VALIDATE`), stop writing old, later drop `fullname`.

## Common mistakes (where beginners get confused)

1. **Invariants only in app code.** Scripts, workers and future code bypass them.
2. **Read-modify-write in app code** (`row = select; row.qty--; save(row)`) → lost updates.
3. **Forgetting `client.release()`** or a `ROLLBACK` path → pool exhaustion, then total outage.
4. **Long transactions** that include network calls (calling the payment API inside `BEGIN…COMMIT`) — locks held for seconds, pool starved.
5. **Indexing every column** or none. Index for actual queries; check with `EXPLAIN`.
6. **`SELECT *` with no `LIMIT`** — fine at 100 rows, outage at 10 M.
7. **Floats for money.** Use integer minor units or `numeric`.
8. **`timestamp` without time zone.** Use `timestamptz`.
9. **Never testing a restore.**
10. **Destructive migrations in one step** (`DROP COLUMN` while old code still reads it).

## Performance considerations

- Most backend performance problems are database problems: missing indexes, N+1 queries, over-fetching, lock contention, too many connections.
- An index turns `O(n)` into `O(log n)` — at 10 M rows, ~10 M row checks vs ~24 tree levels.
- Watch: slow-query log (`log_min_duration_statement`), `pg_stat_statements`, lock waits, connection count vs `max_connections`, replication lag.
- Batch writes; paginate with **keyset** (`WHERE (created_at, id) < ($1,$2) ORDER BY … LIMIT 50`) rather than large `OFFSET`, which scans and discards rows.

## Real-world applications

- **Your projects:** TerraSight's idempotent persistence and its unpaginated `select("*")` truncation (your TerraSight project notes); aiagent's SQLite-backed dedup (your aiagent project notes); Sajawat on MongoDB (your Sajawat project notes) — a good exercise is listing which Mongo features give you which guarantees (unique indexes, multi-document transactions on replica sets) and where invariants live.
- GitHub, Shopify, Instagram ran huge relational databases for years with sharding added late.
- Payment companies run **daily reconciliation** against bank/provider settlement files as standard practice.

## Interview insight

- "Explain isolation levels and give an anomaly each prevents." Know **write skew** — it separates seniors.
- "Two users buy the last item at once. Fix it." → atomic conditional update or `FOR UPDATE`, plus a constraint; mention optimistic locking for low contention.
- "How would you add a NOT NULL column to a 500 M-row table with no downtime?" → expand/contract, batched backfill, `NOT VALID` + `VALIDATE`.
- "Why is my query slow?" → `EXPLAIN ANALYZE`, index on filter+sort columns, N+1, pagination.
- "Optimistic vs pessimistic locking — when?"

## Research insight

- **Codd, "A Relational Model of Data for Large Shared Data Banks" (CACM 1970)** — the origin.
- **Berenson et al., "A Critique of ANSI SQL Isolation Levels" (SIGMOD 1995)** — why the standard's definitions are insufficient; introduces snapshot isolation anomalies.
- **Ports & Grittner, "Serializable Snapshot Isolation in PostgreSQL" (VLDB 2012)** — how Postgres makes SERIALIZABLE practical.
- **Bailis et al., "Feral Concurrency Control" (SIGMOD 2015)** — Rails apps enforcing uniqueness/validations in app code; shows how often they break under concurrency.
- **Warszawski & Bailis, "ACIDRain" (SIGMOD 2017)** — concurrency attacks on e-commerce apps (e.g. spending a gift card twice).
- **Kleppmann, *Designing Data-Intensive Applications*** — chapters 2, 3, 5, 7 are core.
- **Open problems:** automatically detecting isolation bugs in application code; schema evolution without downtime at scale; consistency across microservice databases.

## Summary

- Data outlives code; the DB is the only place invariants hold for *all* writers.
- Model with keys and constraints so invalid states can't be stored.
- Transactions give atomicity; isolation level decides which anomalies remain.
- Prefer atomic conditional updates; then optimistic or pessimistic locks as fits contention.
- Index from query patterns; read `EXPLAIN`.
- Migrations are expand/contract; backups are only real once a restore has been tested.

## Quiz

1. Give a concrete example of a lost update and two different fixes.
   <details><summary>Hint</summary>Stock counter decremented by two requests. One fix uses a single statement; one uses a version column.</details>
2. What is write skew, and which Postgres isolation level prevents it?
   <details><summary>Hint</summary>Two on-call doctors, each checking "is someone else on call?"</details>
3. Why is calling a payment API *inside* a DB transaction dangerous?
   <details><summary>Hint</summary>Think about lock duration, pool size, and what "rollback" means for the provider's side.</details>
4. Index `(tenant_id, created_at)` exists. Does it help `WHERE created_at > now() - interval '1 day'` alone? Why?
   <details><summary>Hint</summary>Phone book sorted by surname, then first name — can you quickly find everyone named "Amit"?</details>
5. Soft-deleted users can't re-register with the same email. Why, and how do you fix it?
   <details><summary>Hint</summary>Look at the unique index — what rows does it cover?</details>

## Challenge

Design the schema for a **multi-tenant event-ticketing system**: tenants, events, seat maps, bookings, payments, refunds. Requirements: no double-booked seats, no refund exceeding payment, every row tenant-scoped, payment double-submit safe. Deliver: (a) DDL with all constraints; (b) the booking transaction in TS; (c) the indexes for "my bookings" and "seats available for event X"; (d) a zero-downtime migration plan to add seat categories later. Bring it for review — expect concurrency probing.

## Explain it back (Feynman check)

Explain to a 12-year-old why the record book should have rules written *in the book itself* — and then explain to an interviewer why `UNIQUE INDEX` is stronger than `if (!exists) insert`.

## Mastery checklist

- [ ] I can model a domain with PK/FK/UNIQUE/CHECK and justify each `ON DELETE`.
- [ ] I can explain ACID and every anomaly/isolation level, including write skew.
- [ ] I choose atomic update / optimistic / pessimistic locking with reasons.
- [ ] I can design indexes from queries and read an `EXPLAIN ANALYZE`.
- [ ] I can write an expand/contract migration plan.
- [ ] I know the difference between a backup and a tested restore.
- [ ] I've completed the ticketing challenge.
