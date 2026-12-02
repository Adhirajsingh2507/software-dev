# 09.06 — Database Scaling

> **Domain:** [09 — Database Engineering](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Scale databases in the right order, cheapest step first.

## Topic map

| Topic | What you must understand |
|---|---|
| **Connection Pooling** | In-app pools and PgBouncer (transaction mode caveats); Little's Law sizing. |
| **Read Replicas** | Scaling reads; replication lag; read-your-writes problems. |
| **Replication** | Synchronous vs asynchronous; physical vs logical; failover. |
| **Partitioning** | Range, list, and hash partitions within one server; cheap retention by dropping partitions. |
| **Sharding** | Splitting across servers; shard keys; cross-shard queries; resharding pain (Citus, Vitess). |
| **Horizontal Scaling** | Adding nodes; requires partition-friendly data models. |
| **Vertical Scaling** | A bigger box — simple, with a ceiling. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. List the database scaling steps in the order you'd try them.
2. A user updates their profile, then sees the old value on refresh. What's happening?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Connection Pooling** — I can explain it from first principles and apply it.
- [ ] **Read Replicas** — I can explain it from first principles and apply it.
- [ ] **Replication** — I can explain it from first principles and apply it.
- [ ] **Partitioning** — I can explain it from first principles and apply it.
- [ ] **Sharding** — I can explain it from first principles and apply it.
- [ ] **Horizontal Scaling** — I can explain it from first principles and apply it.
- [ ] **Vertical Scaling** — I can explain it from first principles and apply it.
