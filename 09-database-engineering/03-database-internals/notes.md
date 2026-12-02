# 09.03 — Database Internals

> **Domain:** [09 — Database Engineering](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Explain how a query becomes disk and memory operations.

## Topic map

| Topic | What you must understand |
|---|---|
| **Storage Engines** | Heap tables vs clustered indexes; row vs column stores; LSM trees (RocksDB) vs B-trees. |
| **B-Trees and B+ Trees** | High fan-out balanced trees; leaf-linked range scans; why depth stays around 3–4. |
| **Hash Indexes** | O(1) equality lookups, no range queries. |
| **Index Selection** | Composite column order, covering indexes, partial and expression indexes, GIN/GiST/BRIN. |
| **Query Planner** | Cost-based optimisation, statistics, join algorithms (nested loop, hash, merge). |
| **Buffer Pool** | Page caching, eviction, `shared_buffers` vs the OS page cache. |
| **Write-Ahead Logging** | Durability and crash recovery; replication from the WAL; `fsync` and group commit. |
| **Vacuuming and Compaction** | Postgres MVCC dead tuples, autovacuum, bloat, transaction ID wraparound; LSM compaction. |

## Practice
- Run `EXPLAIN (ANALYZE, BUFFERS)` before and after adding a composite index on a 5M-row table and explain the plan change.

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why are B+ trees preferred over binary trees for on-disk indexes?
2. What does the WAL let a database do after a crash?
3. Why does Postgres need VACUUM at all?

## Resources
- *Database Internals* — Alex Petrov; CMU 15-445 lectures (Andy Pavlo, free on YouTube).

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Storage Engines** — I can explain it from first principles and apply it.
- [ ] **B-Trees and B+ Trees** — I can explain it from first principles and apply it.
- [ ] **Hash Indexes** — I can explain it from first principles and apply it.
- [ ] **Index Selection** — I can explain it from first principles and apply it.
- [ ] **Query Planner** — I can explain it from first principles and apply it.
- [ ] **Buffer Pool** — I can explain it from first principles and apply it.
- [ ] **Write-Ahead Logging** — I can explain it from first principles and apply it.
- [ ] **Vacuuming and Compaction** — I can explain it from first principles and apply it.
