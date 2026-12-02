# 11.03 — Distributed System Design

> **Domain:** [11 — Software Architecture and System Design](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Reason precisely about consistency, availability, and agreement in distributed systems.

## Topic map

| Topic | What you must understand |
|---|---|
| **CAP Theorem** | During a network partition, choose consistency or availability. |
| **PACELC** | Else (no partition): trade latency vs consistency. |
| **Consistency Models** | Linearizable, sequential, causal, read-your-writes, eventual. |
| **Strong Consistency** | All reads see the latest write; costs latency and availability. |
| **Eventual Consistency** | Replicas converge; conflict resolution (LWW, CRDTs). |
| **Distributed Locks** | Leases, fencing tokens, why they're subtle. |
| **Leader Election** | One node coordinates; via consensus or lease. |
| **Consensus Algorithms** | Raft and Paxos; agreeing on a log despite failures. |
| **Quorum** | R + W > N for overlapping reads and writes. |
| **Failure Detection** | Heartbeats, timeouts, phi-accrual; you can't tell slow from dead. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Is a single-node Postgres "CP" or "AP" under CAP? Is that even the right question?
2. With N=3, what R and W values give strong reads?
3. Why do distributed locks need fencing tokens?

## Resources
- *Designing Data-Intensive Applications* — Kleppmann, chapters 5, 8, 9; the Raft paper (Ongaro & Ousterhout, 2014).

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **CAP Theorem** — I can explain it from first principles and apply it.
- [ ] **PACELC** — I can explain it from first principles and apply it.
- [ ] **Consistency Models** — I can explain it from first principles and apply it.
- [ ] **Strong Consistency** — I can explain it from first principles and apply it.
- [ ] **Eventual Consistency** — I can explain it from first principles and apply it.
- [ ] **Distributed Locks** — I can explain it from first principles and apply it.
- [ ] **Leader Election** — I can explain it from first principles and apply it.
- [ ] **Consensus Algorithms** — I can explain it from first principles and apply it.
- [ ] **Quorum** — I can explain it from first principles and apply it.
- [ ] **Failure Detection** — I can explain it from first principles and apply it.
