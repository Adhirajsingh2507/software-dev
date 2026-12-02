# 09.04 — Transaction Management

> **Domain:** [09 — Database Engineering](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 📘 **Full deep dive already written:** [T05 — ACID, isolation, locking](../deep-dives/T05-database-engineering-and-data-integrity.md)
>
> 📘 **Full deep dive already written:** [T08 — Race conditions & locking toolbox](../deep-dives/T08-concurrency-and-race-conditions.md)

## Learning objectives
- Choose isolation levels and locking strategies deliberately.

## Topic map

| Topic | What you must understand |
|---|---|
| **ACID Properties** | Atomicity, consistency, isolation, durability — and what each costs. |
| **Isolation Levels** | Read uncommitted → serializable; Postgres defaults to Read Committed. |
| **Dirty Reads** | Seeing uncommitted data. |
| **Non-Repeatable Reads** | Same row, different values within one transaction. |
| **Phantom Reads** | Same query, different row set. |
| **MVCC** | Snapshots via row versions; readers don't block writers. |
| **Optimistic Locking** | Version columns; conflict → retry or 409. |
| **Pessimistic Locking** | `SELECT … FOR UPDATE`; `SKIP LOCKED` for queues. |
| **Deadlocks** | Cycles of lock waits; consistent lock ordering; detection and retry. |
| **Distributed Transactions** | 2PC across resources; why sagas are usually preferred (see domain 12). |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. What is write skew, and which isolation level prevents it?
2. How does MVCC let a long report run without blocking writes?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **ACID Properties** — I can explain it from first principles and apply it.
- [ ] **Isolation Levels** — I can explain it from first principles and apply it.
- [ ] **Dirty Reads** — I can explain it from first principles and apply it.
- [ ] **Non-Repeatable Reads** — I can explain it from first principles and apply it.
- [ ] **Phantom Reads** — I can explain it from first principles and apply it.
- [ ] **MVCC** — I can explain it from first principles and apply it.
- [ ] **Optimistic Locking** — I can explain it from first principles and apply it.
- [ ] **Pessimistic Locking** — I can explain it from first principles and apply it.
- [ ] **Deadlocks** — I can explain it from first principles and apply it.
- [ ] **Distributed Transactions** — I can explain it from first principles and apply it.
