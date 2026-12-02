# 12.01 — Messaging Systems

> **Domain:** [12 — Distributed Systems and Event Processing](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Choose between queues, pub/sub, and logs for a given workload.

## Topic map

| Topic | What you must understand |
|---|---|
| **Message Queues** | Point-to-point work distribution; each message consumed once. |
| **Publish / Subscribe** | Fan-out to many subscribers. |
| **Event Streaming** | An append-only, replayable log (Kafka); consumers track offsets. |
| **Message Brokers** | Middleware that stores and routes messages. |
| **Routing Keys** | Rules that route messages to queues (RabbitMQ exchanges). |
| **Topics and Partitions** | Units of parallelism and ordering in Kafka. |
| **Consumer Groups** | Partitions shared among consumers; rebalancing. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why does Kafka guarantee order only within a partition?
2. Queue vs log: which lets you replay last week's events?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Message Queues** — I can explain it from first principles and apply it.
- [ ] **Publish / Subscribe** — I can explain it from first principles and apply it.
- [ ] **Event Streaming** — I can explain it from first principles and apply it.
- [ ] **Message Brokers** — I can explain it from first principles and apply it.
- [ ] **Routing Keys** — I can explain it from first principles and apply it.
- [ ] **Topics and Partitions** — I can explain it from first principles and apply it.
- [ ] **Consumer Groups** — I can explain it from first principles and apply it.
