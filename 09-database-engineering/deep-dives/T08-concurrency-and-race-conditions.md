# 08 — Concurrency and Race Conditions

> **Prerequisites:** 05 (transactions, isolation, locking), basic async JavaScript (event loop, `await`).
> **Connects to:** 06 (idempotency), 09 (retries create concurrency), 16 (concurrent workers), 10 (testing concurrency).
>
> **Learning objectives** — after this topic you can:
> 1. Define a race condition and spot "check-then-act" and "read-modify-write" patterns.
> 2. Explain why single-threaded Node.js still has races.
> 3. Choose among atomic updates, unique constraints, row locks, optimistic locking, advisory locks, and distributed locks.
> 4. Write a test that reliably reproduces a race.

---

## Goal

Guarantee correct outcomes **regardless of timing** — when two requests, two workers, or two servers touch the same data at the same moment.

## Why it matters (Motivation)

Your laptop sends one request at a time. Production sends thousands, across multiple instances, with retries and background jobs. Races are invisible in development, intermittent in staging, and **guaranteed** at scale: if something can interleave badly with probability 0.01%, at 1 M operations/day it happens ~100 times a day.

Race bugs are expensive: oversold inventory, double bookings, negative balances, gift cards spent twice — and they're hard to reproduce, so they're hard to fix.

## Intuition

### Explain like I'm 12
Two kids see one cookie left in the jar. Both think "it's there, I'll take it". Both reach in. Only one cookie exists — so one kid grabs air, or worse, they break it in half and both think they got a whole cookie. The problem isn't greed; it's that *looking* and *taking* were two separate moments.

### Analogy: a shared whiteboard counter
Two people each read "Visitors: 41", each add one in their head, each write "42". Two visitors arrived; the board says one. This is a **lost update**. The fix: one person holds the marker at a time (lock), or the board itself has a "+1" button (atomic operation).

### Mental model: the gap
```
 Request A:  READ (1 seat) ─────────── gap ──────────── WRITE (book) ✓
 Request B:        READ (1 seat) ──── gap ──── WRITE (book) ✓      ← both succeed ✗
                                ▲
               Any decision made from a READ is stale the moment it's made.
               Correctness = close the gap: make check+act ONE indivisible step.
```

### One memorable example
"Last seat": A reads 1 available, B reads 1 available, both insert bookings. Result: two people, one seat. The fix isn't "check more carefully" — it's making the database decide atomically (`UPDATE … WHERE booked_by IS NULL` returns 1 row for exactly one of them).

## Theory

### 1. Definitions
- **Race condition:** correctness depends on the relative timing of operations.
- **Critical section:** code that must not be executed concurrently on the same data.
- **Atomic operation:** indivisible — observed as all-or-nothing.
- **Check-then-act:** `if (cond) act()` — cond may change between check and act.
- **Read-modify-write:** `x = read(); write(x + 1)` — another writer may interleave.

### 2. "But Node.js is single-threaded!"
JavaScript runs one callback at a time, but **every `await` is a yield point**. Between `await db.findSeat()` and `await db.book()`, other requests run. Plus: you run multiple processes/pods, and the DB serves them all. Node removes *data races on memory*; it does nothing for *races on shared state* (DB, cache, files, external APIs).

### 3. The toolbox (prefer earlier items)

| Tool | How | Best for | Watch out |
|---|---|---|---|
| **Atomic conditional update** | `UPDATE … SET qty=qty-1 WHERE id=$1 AND qty>0` | Counters, claims, state transitions | Check affected-row count |
| **Unique constraint** | DB rejects the second insert | "At most one" rules (one booking per seat, one vote per user) | Translate violation to 409 |
| **State-machine guard** | `UPDATE orders SET status='SHIPPED' WHERE id=$1 AND status='PAID'` | Workflows; prevents invalid transitions | 0 rows = invalid/raced |
| **Pessimistic row lock** | `SELECT … FOR UPDATE` in a tx | Multi-step logic over a few rows with high contention | Deadlocks (lock in consistent order), long holds |
| **`SKIP LOCKED`** | `FOR UPDATE SKIP LOCKED` | Job queues — workers grab different rows | — |
| **Optimistic locking** | `version` column; update `WHERE version=$v` | Low contention, user edits (two admins editing a product) | Need retry/409 UX |
| **Serializable isolation** | DB detects conflicts | Complex invariants (write skew) | Must retry on `40001` |
| **Advisory lock** | `pg_advisory_xact_lock(key)` | Serialise an operation not tied to a single row (e.g. "monthly invoice run for tenant X") | Key design |
| **Distributed lock** (Redis, etc.) | Lease with TTL across systems | Coordinating non-DB resources | Leases expire while the holder still runs → need **fencing tokens** |

### 4. Distributed locks are subtle
A process acquires a lock with a 10 s TTL, then pauses (GC, network) for 15 s. The lock expires; another process takes it; the first wakes up and writes. Both believe they hold the lock. Fix: **fencing token** — monotonically increasing number issued with the lock; the storage rejects writes with an older token. If your storage is Postgres anyway, a DB lock or constraint is usually simpler and safer.

### 5. Concurrency beyond the DB
- **Caches:** cache stampede (many requests miss simultaneously and all recompute) → request coalescing / lock / stale-while-revalidate.
- **Files:** two writers to the same path → write temp then atomic `rename`.
- **External APIs:** two workers call the provider for the same order → idempotency keys on the provider call.
- **In-memory state across instances** (your watch-list item #2) — per-process state silently diverges when you run N workers.

### 6. Reproducing races
Races need **parallel** execution in tests: fire N requests with `Promise.all` against a real DB (not mocks), and assert the invariant (exactly one success). Use barriers or injected delays to widen the window deterministically.

## Example

Coupon with `max_uses = 100`. Naive:

```ts
const c = await db.coupon.find(code);           // used = 99
if (c.used < c.max_uses) {                       // two requests both pass
  await db.coupon.update(code, { used: c.used + 1 }); // both write 100 → 101 redemptions, counter says 100
  await createRedemption(order, code);
}
```
Two bugs at once: check-then-act **and** read-modify-write (lost update).

Fixed:

```sql
UPDATE coupons SET used = used + 1
WHERE code = $1 AND used < max_uses AND (expires_at IS NULL OR expires_at > now())
RETURNING id;
-- 1 row: redeemed. 0 rows: exhausted/expired. Plus CHECK (used <= max_uses) as a backstop.
```

## Implementation

Optimistic locking for a product editor:

```ts
export async function updateProduct(id: string, expectedVersion: number, patch: ProductPatch) {
  const { rowCount, rows } = await db.query(
    `UPDATE products SET name=$3, price_paise=$4, version = version + 1, updated_at = now()
     WHERE id=$1 AND version=$2 RETURNING *`,
    [id, expectedVersion, patch.name, patch.pricePaise]);
  if (rowCount === 0) throw new ConflictError("STALE_VERSION", "This product was changed by someone else. Reload and retry.");
  return rows[0];
}
// HTTP mapping: client sends If-Match: "<version>" (ETag); server returns 412 or 409 on mismatch.
```

Job claiming with `SKIP LOCKED` (multiple workers, no double processing):

```sql
WITH next AS (
  SELECT id FROM jobs
  WHERE status = 'QUEUED' AND run_at <= now()
  ORDER BY run_at
  FOR UPDATE SKIP LOCKED
  LIMIT 10
)
UPDATE jobs SET status='RUNNING', locked_at=now(), attempts = attempts + 1
FROM next WHERE jobs.id = next.id
RETURNING jobs.*;
```

Advisory lock for "only one invoice run per tenant at a time":

```ts
await client.query("BEGIN");
const { rows: [r] } = await client.query(
  "SELECT pg_try_advisory_xact_lock(hashtext('invoice-run:' || $1)) AS got", [tenantId]);
if (!r.got) { await client.query("ROLLBACK"); return "ALREADY_RUNNING"; }
/* …do the run… lock auto-releases at COMMIT/ROLLBACK */
await client.query("COMMIT");
```

A race test that actually races:

```ts
it("only one of 20 concurrent bookings for the last seat succeeds", async () => {
  const seat = await seedSeat();
  const results = await Promise.allSettled(
    Array.from({ length: 20 }, (_, i) => bookSeat(seat.id, `user-${i}`)));
  const ok = results.filter(r => r.status === "fulfilled");
  expect(ok).toHaveLength(1);
  expect(await countBookings(seat.id)).toBe(1); // the invariant, checked in the DB
});
```

## Common mistakes (where beginners get confused)

1. **"Node is single-threaded, so no races."** Every `await` yields; you run many processes.
2. **Check-then-insert for uniqueness** instead of a unique constraint.
3. **ORM `save()` of a loaded entity** → silent lost updates (it writes back *all* fields you read earlier).
4. **Ignoring affected-row counts** — the atomic update "succeeded" with 0 rows.
5. **In-memory locks (`mutex` in a Map)** — protect one process only.
6. **Redis lock without fencing** for correctness-critical work.
7. **Testing concurrency with sequential calls or mocked DBs** — proves nothing.
8. **Locking in inconsistent order** → deadlocks.
9. **Holding locks across network calls.**

## Performance considerations

- Locks serialise work; contention turns parallelism into a queue. Measure lock wait time (`pg_stat_activity`, `pg_locks`).
- Atomic updates are the fastest correct option — one round trip, short lock.
- Optimistic locking costs nothing without conflicts, but retries under high contention waste work — switch to pessimistic or redesign (e.g. shard the hot counter, or append events and aggregate).
- Hot rows (a global counter) are a scalability ceiling; split into N sub-counters and sum on read.
- `SKIP LOCKED` lets many workers proceed without waiting on each other.

## Real-world applications

- **Your projects:** track_project's threading and bounded drop-old queue (your track_project project notes) — concurrency in-process; personal-cfo and track_project's in-process state (`_state`, `_sessions`) that breaks with `--workers > 1` (your project-notes index); aiagent's dedup is a race defence against concurrent duplicate webhooks (your aiagent project notes).
- Ticketing sites (concerts, trains) rely on atomic seat claims with short-lived holds.
- "ACIDRain" (Warszawski & Bailis) showed real e-commerce platforms vulnerable to concurrent-request attacks: redeeming one voucher many times by firing parallel requests.

## Interview insight

- "Two users book the last seat. Walk me through what happens and fix it" — the classic. Give the naive version, the gap, and at least two fixes with trade-offs.
- "Optimistic vs pessimistic locking?"
- "How would you implement a distributed lock? What can go wrong?" — expiry while holding; fencing tokens.
- "Is Node.js immune to race conditions?" — no; explain `await` interleaving and multiple instances.
- "How would you test for race conditions?"

## Research insight

- **Lamport, "Time, Clocks, and the Ordering of Events in a Distributed System" (CACM 1978)** — foundations of ordering.
- **Kung & Robinson, "On Optimistic Methods for Concurrency Control" (TODS 1981)** — origin of optimistic concurrency.
- **Bailis et al., "Feral Concurrency Control" (SIGMOD 2015)** and **Warszawski & Bailis, "ACIDRain" (SIGMOD 2017)** — empirical evidence of app-level race bugs.
- **Kleppmann, "How to do distributed locking" (2016 blog)** — the fencing-token argument.
- **Open problems:** automatic race detection for database-backed apps; deterministic simulation testing (FoundationDB-style) for ordinary web services.

## Summary

- Races come from the **gap between read and write**; correctness = make check+act one atomic step.
- Node's single thread doesn't protect shared state: `await` yields and you run many instances.
- Prefer: atomic conditional update → unique constraint/state guard → row lock / optimistic version → serializable → advisory → distributed lock (with fencing).
- Always check affected rows. Always test with real parallelism against a real DB.

## Quiz

1. Identify both race patterns in the coupon example and explain each.
   <details><summary>Hint</summary>One is about the `if`, one is about the `+ 1`.</details>
2. Why does `SELECT … FOR UPDATE` outside a transaction not help?
   <details><summary>Hint</summary>When is the lock released?</details>
3. Two admins edit the same product at 10:00 and save at 10:05 and 10:06. With optimistic locking, what does each see?
   <details><summary>Hint</summary>Both loaded version 7.</details>
4. A Redis lock has TTL 10 s. Describe a sequence where two workers both write.
   <details><summary>Hint</summary>Stop-the-world GC pause.</details>
5. A global "total orders" counter row is updated on every order and becomes a bottleneck. Propose two fixes.
   <details><summary>Hint</summary>Split the counter; or don't store it at all.</details>

## Challenge

Build a tiny **flash-sale** service: 100 units of a product, 2,000 concurrent buyers. Implement three versions — naive read-modify-write, `FOR UPDATE`, and atomic conditional update. Write a load test (`Promise.all` or `autocannon`/`k6`) and record: units sold (must be exactly 100), oversells, p95 latency, and throughput for each. Bring the numbers and explain the differences.

## Explain it back (Feynman check)

Explain the cookie-jar story to a 12-year-old, then explain to an interviewer why "check more carefully" never fixes a race and what does.

## Mastery checklist

- [ ] I can spot check-then-act and read-modify-write in any code review.
- [ ] I can explain why Node.js still has races.
- [ ] I can pick the right tool from the toolbox and justify it.
- [ ] I understand fencing tokens and why distributed locks are risky.
- [ ] I write race tests with real parallelism and a real DB.
- [ ] I've completed the flash-sale challenge with measurements.
