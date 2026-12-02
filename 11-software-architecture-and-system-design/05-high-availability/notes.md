# 11.05 — High Availability

> **Domain:** [11 — Software Architecture and System Design](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 📘 **Full deep dive already written:** [T09 — Reliability & fault tolerance](../../17-site-reliability-engineering-sre/deep-dives/T09-reliability-and-fault-tolerance.md)

## Learning objectives
- Design systems without single points of failure, and quantify availability.

## Topic map

| Topic | What you must understand |
|---|---|
| **Redundancy** | N+1 and N+2; active-active vs active-passive. |
| **Replication** | Data copies for durability and read scale. |
| **Failover** | Automatic vs manual; split-brain risk; fencing. |
| **Load Balancing** | L4 vs L7; algorithms (round robin, least connections, consistent hashing); health checks. |
| **Fault Tolerance** | Continue despite component failure. |
| **Disaster Recovery** | RPO/RTO; backup/restore, pilot light, warm standby, multi-site. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Two components at 99.9% availability in series give what overall availability? In parallel (either suffices)?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Redundancy** — I can explain it from first principles and apply it.
- [ ] **Replication** — I can explain it from first principles and apply it.
- [ ] **Failover** — I can explain it from first principles and apply it.
- [ ] **Load Balancing** — I can explain it from first principles and apply it.
- [ ] **Fault Tolerance** — I can explain it from first principles and apply it.
- [ ] **Disaster Recovery** — I can explain it from first principles and apply it.
