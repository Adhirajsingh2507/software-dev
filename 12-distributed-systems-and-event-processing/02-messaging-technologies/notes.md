# 12.02 — Messaging Technologies

> **Domain:** [12 — Distributed Systems and Event Processing](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Know each technology's model, guarantees, and operational cost.

## Topic map

| Topic | What you must understand |
|---|---|
| **Apache Kafka** | Distributed log, partitions, replication, retention, transactions, KRaft (no ZooKeeper). |
| **RabbitMQ** | AMQP broker, exchanges (direct/topic/fanout), acks, quorum queues. |
| **Redis Streams** | Lightweight log with consumer groups; persistence trade-offs. |
| **Apache Pulsar** | Segmented storage (BookKeeper), multi-tenancy, geo-replication. |
| **AWS SQS / SNS** | Managed queue (visibility timeout, FIFO queues) + managed pub/sub. |
| **Google Pub/Sub** | Managed global pub/sub; ack deadlines; ordering keys. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. What is an SQS visibility timeout, and what happens if processing exceeds it?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Apache Kafka** — I can explain it from first principles and apply it.
- [ ] **RabbitMQ** — I can explain it from first principles and apply it.
- [ ] **Redis Streams** — I can explain it from first principles and apply it.
- [ ] **Apache Pulsar** — I can explain it from first principles and apply it.
- [ ] **AWS SQS / SNS** — I can explain it from first principles and apply it.
- [ ] **Google Pub/Sub** — I can explain it from first principles and apply it.
