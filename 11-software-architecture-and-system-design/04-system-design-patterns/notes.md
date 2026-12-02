# 11.04 — System Design Patterns

> **Domain:** [11 — Software Architecture and System Design](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 📘 **Full deep dive already written:** [T16 — Outbox, sagas, idempotent consumers](../../12-distributed-systems-and-event-processing/deep-dives/T16-background-jobs-and-async-processing.md)

## Learning objectives
- Apply the standard patterns and know each one's cost.

## Topic map

| Topic | What you must understand |
|---|---|
| **API Gateway** | A single entry point: routing, auth, rate limiting. |
| **Backend for Frontend** | One tailored backend per client type (web, mobile). |
| **Strangler Fig** | Incrementally replace a legacy system behind a facade. |
| **Saga Pattern** | Multi-step transactions with compensating actions. |
| **Outbox Pattern** | Atomic DB write + event publish via an outbox table. |
| **Inbox / Deduplication Pattern** | Consumer-side dedup table for at-least-once delivery. |
| **CQRS** | Separate read and write models. |
| **Event Sourcing** | State as an append-only event log; rebuild projections; powerful but complex. |
| **Sidecar Pattern** | Helper process alongside the app (proxies, log shippers). |
| **Ambassador Pattern** | An out-of-process proxy for outbound calls (retries, TLS). |
| **Bulkhead Pattern** | Isolated resource pools contain failure. |
| **Circuit Breaker Pattern** | Stop calling unhealthy dependencies. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Outbox vs inbox: which side of the queue does each protect?
2. When is event sourcing worth its complexity?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **API Gateway** — I can explain it from first principles and apply it.
- [ ] **Backend for Frontend** — I can explain it from first principles and apply it.
- [ ] **Strangler Fig** — I can explain it from first principles and apply it.
- [ ] **Saga Pattern** — I can explain it from first principles and apply it.
- [ ] **Outbox Pattern** — I can explain it from first principles and apply it.
- [ ] **Inbox / Deduplication Pattern** — I can explain it from first principles and apply it.
- [ ] **CQRS** — I can explain it from first principles and apply it.
- [ ] **Event Sourcing** — I can explain it from first principles and apply it.
- [ ] **Sidecar Pattern** — I can explain it from first principles and apply it.
- [ ] **Ambassador Pattern** — I can explain it from first principles and apply it.
- [ ] **Bulkhead Pattern** — I can explain it from first principles and apply it.
- [ ] **Circuit Breaker Pattern** — I can explain it from first principles and apply it.
