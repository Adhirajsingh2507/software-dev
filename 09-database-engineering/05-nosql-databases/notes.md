# 09.05 — NoSQL Databases

> **Domain:** [09 — Database Engineering](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Choose a data store by access pattern, consistency needs, and operations cost.

## Topic map

| Topic | What you must understand |
|---|---|
| **Document Databases** | MongoDB/Firestore; flexible schema; embedding vs referencing; multi-document transactions (Sajawat uses Mongo). |
| **Key-Value Stores** | Redis, DynamoDB; O(1) access by key; single-table design. |
| **Wide-Column Stores** | Cassandra/ScyllaDB/Bigtable; partition keys; tunable consistency; write-heavy workloads. |
| **Graph Databases** | Neo4j; traversals over relationships; fraud and recommendations. |
| **Time-Series Databases** | TimescaleDB, InfluxDB, Prometheus TSDB; downsampling and retention. |
| **Search Engines** | Elasticsearch/OpenSearch; inverted indexes; relevance scoring; eventual consistency with the source of truth. |
| **Polyglot Persistence** | Several stores per system — and the sync and consistency costs that come with it. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. When would you choose Postgres with JSONB over MongoDB?
2. Why must a search index never be the source of truth?
3. What decides a good Cassandra partition key?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Document Databases** — I can explain it from first principles and apply it.
- [ ] **Key-Value Stores** — I can explain it from first principles and apply it.
- [ ] **Wide-Column Stores** — I can explain it from first principles and apply it.
- [ ] **Graph Databases** — I can explain it from first principles and apply it.
- [ ] **Time-Series Databases** — I can explain it from first principles and apply it.
- [ ] **Search Engines** — I can explain it from first principles and apply it.
- [ ] **Polyglot Persistence** — I can explain it from first principles and apply it.
