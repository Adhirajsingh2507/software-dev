# 12.04 — Distributed Data

> **Domain:** [12 — Distributed Systems and Event Processing](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Keep data consistent enough across nodes and services.

## Topic map

| Topic | What you must understand |
|---|---|
| **Replication** | Leader-follower, multi-leader, leaderless. |
| **Partitioning** | By key range or hash; hot spots. |
| **Data Consistency** | Choosing per use case. |
| **Eventual Consistency** | Convergence and conflict resolution. |
| **Distributed Transactions** | Atomic commit across resources. |
| **Two-Phase Commit** | Prepare/commit; a blocking coordinator is its weakness. |
| **Saga Transactions** | Local transactions + compensations. |
| **Data Reconciliation** | Periodic comparison and repair across systems. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. What happens in 2PC if the coordinator crashes after participants vote "yes"?
2. Why is reconciliation needed even in well-designed sagas?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Replication** — I can explain it from first principles and apply it.
- [ ] **Partitioning** — I can explain it from first principles and apply it.
- [ ] **Data Consistency** — I can explain it from first principles and apply it.
- [ ] **Eventual Consistency** — I can explain it from first principles and apply it.
- [ ] **Distributed Transactions** — I can explain it from first principles and apply it.
- [ ] **Two-Phase Commit** — I can explain it from first principles and apply it.
- [ ] **Saga Transactions** — I can explain it from first principles and apply it.
- [ ] **Data Reconciliation** — I can explain it from first principles and apply it.
