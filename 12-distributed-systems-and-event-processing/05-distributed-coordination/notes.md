# 12.05 — Distributed Coordination

> **Domain:** [12 — Distributed Systems and Event Processing](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Explain how distributed nodes agree on time, order, and leadership.

## Topic map

| Topic | What you must understand |
|---|---|
| **Leader Election** | Bully, ring, consensus-based, lease-based. |
| **Distributed Locks** | Leases + fencing tokens; etcd/ZooKeeper. |
| **Clock Synchronization** | NTP/PTP; clock skew and drift; why wall-clock time is unreliable for ordering. |
| **Logical Clocks** | Lamport timestamps; happened-before ordering. |
| **Vector Clocks** | Detecting concurrent updates. |
| **Raft** | Leader-based consensus; terms, log replication, safety. |
| **Paxos** | The original consensus algorithm; Multi-Paxos. |
| **Split-Brain Handling** | Quorums, fencing, STONITH. |

## Practice
- Implement Lamport clocks across three simulated processes; then work through the Raft visualisation (thesecretlivesofdata.com/raft).

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why can't you order events across machines with `Date.now()`?
2. How does a quorum prevent split-brain?

## Resources
- Lamport (1978), *Time, Clocks, and the Ordering of Events*; Ongaro & Ousterhout (2014), *In Search of an Understandable Consensus Algorithm* (Raft).

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Leader Election** — I can explain it from first principles and apply it.
- [ ] **Distributed Locks** — I can explain it from first principles and apply it.
- [ ] **Clock Synchronization** — I can explain it from first principles and apply it.
- [ ] **Logical Clocks** — I can explain it from first principles and apply it.
- [ ] **Vector Clocks** — I can explain it from first principles and apply it.
- [ ] **Raft** — I can explain it from first principles and apply it.
- [ ] **Paxos** — I can explain it from first principles and apply it.
- [ ] **Split-Brain Handling** — I can explain it from first principles and apply it.
