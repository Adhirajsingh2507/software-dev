# 20.02 — Data Pipelines

> **Domain:** [20 — Data Engineering and Analytics](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Build reliable, idempotent, observable pipelines.

## Topic map

| Topic | What you must understand |
|---|---|
| **ETL** | Transform before loading; traditional warehouses. |
| **ELT** | Load raw, transform in the warehouse (dbt). |
| **Batch Processing** | Scheduled bulk jobs; partitioned, idempotent re-runs. |
| **Stream Processing** | Continuous processing; windows, watermarks, late data. |
| **Data Validation** | Great Expectations / dbt tests; schema checks at ingestion. |
| **Data Orchestration** | Airflow, Dagster, Prefect; DAGs, retries, backfills. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why must a batch pipeline be safe to re-run for the same date?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **ETL** — I can explain it from first principles and apply it.
- [ ] **ELT** — I can explain it from first principles and apply it.
- [ ] **Batch Processing** — I can explain it from first principles and apply it.
- [ ] **Stream Processing** — I can explain it from first principles and apply it.
- [ ] **Data Validation** — I can explain it from first principles and apply it.
- [ ] **Data Orchestration** — I can explain it from first principles and apply it.
