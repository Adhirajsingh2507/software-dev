# 19.03 — Database Performance

> **Domain:** [19 — Performance Engineering](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 📘 **Full deep dive already written:** [T05 — Indexes & EXPLAIN](../../09-database-engineering/deep-dives/T05-database-engineering-and-data-integrity.md)

## Learning objectives
- Make the database stop being the bottleneck.

## Topic map

| Topic | What you must understand |
|---|---|
| **Query Plans** | `EXPLAIN ANALYZE`, estimates vs actuals. |
| **Index Optimization** | Composite order, covering and partial indexes, removing unused indexes. |
| **Query Analysis** | `pg_stat_statements`, slow logs, N+1 detection. |
| **Lock Contention** | Hot rows, long transactions, lock waits. |
| **Connection Pooling** | Pool sizing via Little's Law; PgBouncer. |
| **Cache Optimization** | Buffer hit ratio; application caching in front of the DB. |

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Query Plans** — I can explain it from first principles and apply it.
- [ ] **Index Optimization** — I can explain it from first principles and apply it.
- [ ] **Query Analysis** — I can explain it from first principles and apply it.
- [ ] **Lock Contention** — I can explain it from first principles and apply it.
- [ ] **Connection Pooling** — I can explain it from first principles and apply it.
- [ ] **Cache Optimization** — I can explain it from first principles and apply it.
