# 20.03 — Data Architecture

> **Domain:** [20 — Data Engineering and Analytics](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Choose storage architectures for analytics workloads.

## Topic map

| Topic | What you must understand |
|---|---|
| **Data Warehouse** | Structured analytics store (BigQuery, Snowflake, Redshift). |
| **Data Lake** | Cheap object storage of raw data in open formats. |
| **Lakehouse** | Lake + table formats (Iceberg, Delta, Hudi) with ACID and schema. |
| **Data Marts** | Subject-specific subsets for teams. |
| **OLTP** | Transactional, row-oriented, many small writes. |
| **OLAP** | Analytical, columnar, large scans and aggregations. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why are columnar formats faster for `SUM(revenue) GROUP BY month`?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Data Warehouse** — I can explain it from first principles and apply it.
- [ ] **Data Lake** — I can explain it from first principles and apply it.
- [ ] **Lakehouse** — I can explain it from first principles and apply it.
- [ ] **Data Marts** — I can explain it from first principles and apply it.
- [ ] **OLTP** — I can explain it from first principles and apply it.
- [ ] **OLAP** — I can explain it from first principles and apply it.
