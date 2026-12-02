# 17.06 — Resilience Testing

> **Domain:** [17 — Site Reliability Engineering (SRE)](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Prove — not assume — that the system survives failure and load.

## Topic map

| Topic | What you must understand |
|---|---|
| **Load Testing** | Expected peak load against SLOs. |
| **Stress Testing** | Beyond capacity — find the breaking point and how it breaks. |
| **Soak Testing** | Sustained load for hours to find leaks and degradation. |
| **Chaos Engineering** | Controlled experiments injecting real faults in production-like environments. |
| **Fault Injection** | Latency, errors, resource exhaustion, dependency outages. |
| **Disaster Recovery Exercises** | Region failover and restore drills; game days. |
| **Recovery Validation** | Measure actual RTO/RPO against targets. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. What can a soak test find that a load test can't?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Load Testing** — I can explain it from first principles and apply it.
- [ ] **Stress Testing** — I can explain it from first principles and apply it.
- [ ] **Soak Testing** — I can explain it from first principles and apply it.
- [ ] **Chaos Engineering** — I can explain it from first principles and apply it.
- [ ] **Fault Injection** — I can explain it from first principles and apply it.
- [ ] **Disaster Recovery Exercises** — I can explain it from first principles and apply it.
- [ ] **Recovery Validation** — I can explain it from first principles and apply it.
