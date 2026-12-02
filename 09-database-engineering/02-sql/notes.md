# 09.02 — SQL

> **Domain:** [09 — Database Engineering](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Write correct, readable, efficient SQL for real reporting and transactional workloads.

## Topic map

| Topic | What you must understand |
|---|---|
| **DDL, DML, DCL and TCL** | Define (CREATE/ALTER), manipulate (SELECT/INSERT…), control access (GRANT), transactions (COMMIT/ROLLBACK). |
| **SELECT, INSERT, UPDATE, DELETE** | Including `RETURNING`, `ON CONFLICT` (upsert), and conditional updates. |
| **Joins** | Inner, left, right, full, cross, self, semi/anti joins (`EXISTS`/`NOT EXISTS`). |
| **Subqueries** | Scalar, correlated, `IN` vs `EXISTS`. |
| **CTEs** | `WITH` for readability; recursive CTEs for hierarchies. |
| **Window Functions** | `ROW_NUMBER`, `RANK`, `LAG`/`LEAD`, running totals, `PARTITION BY`. |
| **Aggregations** | `GROUP BY`, `HAVING`, `FILTER`, grouping sets. |
| **Transactions** | BEGIN/COMMIT/ROLLBACK, savepoints. |
| **Query Optimization** | `EXPLAIN ANALYZE`, sargable predicates, index use, avoiding `SELECT *`. |

## Practice
- Solve 30 problems on a realistic schema (e-commerce: users, orders, products), including "top 3 products per category per month" with window functions.

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. What's the difference between `WHERE` and `HAVING`?
2. Rewrite a `NOT IN` subquery as `NOT EXISTS`, and explain the NULL trap it avoids.
3. Why might `WHERE lower(email) = $1` skip a normal index on `email`?

## Resources
- *SQL Performance Explained* / use-the-index-luke.com — Markus Winand; PostgreSQL docs.

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **DDL, DML, DCL and TCL** — I can explain it from first principles and apply it.
- [ ] **SELECT, INSERT, UPDATE, DELETE** — I can explain it from first principles and apply it.
- [ ] **Joins** — I can explain it from first principles and apply it.
- [ ] **Subqueries** — I can explain it from first principles and apply it.
- [ ] **CTEs** — I can explain it from first principles and apply it.
- [ ] **Window Functions** — I can explain it from first principles and apply it.
- [ ] **Aggregations** — I can explain it from first principles and apply it.
- [ ] **Transactions** — I can explain it from first principles and apply it.
- [ ] **Query Optimization** — I can explain it from first principles and apply it.
