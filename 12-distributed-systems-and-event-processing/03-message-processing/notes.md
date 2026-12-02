# 12.03 — Message Processing

> **Domain:** [12 — Distributed Systems and Event Processing](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 📘 **Full deep dive already written:** [T16 — Delivery semantics, DLQs, idempotent consumers](../deep-dives/T16-background-jobs-and-async-processing.md)

## Learning objectives
- Build consumers that are correct under at-least-once delivery.

## Topic map

| Topic | What you must understand |
|---|---|
| **At-Most-Once Delivery** | May lose messages; never duplicates. |
| **At-Least-Once Delivery** | Never loses (once acked by the broker); may duplicate. The practical default. |
| **Exactly-Once Semantics** | Possible within some systems (Kafka transactions); end to end it means at-least-once + idempotent processing. |
| **Deduplication** | Message-ID tables, natural idempotency. |
| **Ordering Guarantees** | Per-key ordering; sequence numbers; order-insensitive consumers. |
| **Retry Queues** | Delayed retries without blocking the main queue. |
| **Dead-Letter Queues** | Parking failed messages for inspection and replay. |
| **Backpressure** | Slowing producers when consumers can't keep up. |
| **Poison Messages** | Messages that always fail; isolate after N attempts. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why is "exactly-once delivery" to an external email API impossible to guarantee?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **At-Most-Once Delivery** — I can explain it from first principles and apply it.
- [ ] **At-Least-Once Delivery** — I can explain it from first principles and apply it.
- [ ] **Exactly-Once Semantics** — I can explain it from first principles and apply it.
- [ ] **Deduplication** — I can explain it from first principles and apply it.
- [ ] **Ordering Guarantees** — I can explain it from first principles and apply it.
- [ ] **Retry Queues** — I can explain it from first principles and apply it.
- [ ] **Dead-Letter Queues** — I can explain it from first principles and apply it.
- [ ] **Backpressure** — I can explain it from first principles and apply it.
- [ ] **Poison Messages** — I can explain it from first principles and apply it.
