# 09.01 — Relational Databases

> **Domain:** [09 — Database Engineering](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 📘 **Full deep dive already written:** [T05 — Data modelling & constraints](../deep-dives/T05-database-engineering-and-data-integrity.md)

## Learning objectives
- Model a domain so invalid states can't be stored.

## Topic map

| Topic | What you must understand |
|---|---|
| **Database Fundamentals** | The relational model; DBMS responsibilities (storage, querying, concurrency, recovery). |
| **Tables, Rows and Columns** | Relations, tuples, attributes; column types; NULL semantics (three-valued logic). |
| **Primary and Foreign Keys** | Surrogate vs natural keys; referential integrity; `ON DELETE` choices. |
| **Relationships** | 1–1, 1–N, N–M via join tables. |
| **Constraints** | NOT NULL, UNIQUE, CHECK, FK, EXCLUDE; invariants enforced by the DB. |
| **Normalization (1NF, 2NF, 3NF, BCNF)** | Eliminating update anomalies; functional dependencies. |
| **Denormalization** | Deliberate redundancy for read performance — and owning the sync. |
| **Views and Materialized Views** | Saved queries vs stored results; refresh strategies. |
| **Stored Procedures** | Logic in the DB; pros (round trips, atomicity) and cons (versioning, testing). |
| **Triggers** | Automatic actions on change; audit uses; hidden-logic risks. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why does `NULL = NULL` not return true in SQL?
2. Which normal form does a table violate if `order_lines` stores the customer's email?
3. When is a trigger a good idea, and when is it a trap?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Database Fundamentals** — I can explain it from first principles and apply it.
- [ ] **Tables, Rows and Columns** — I can explain it from first principles and apply it.
- [ ] **Primary and Foreign Keys** — I can explain it from first principles and apply it.
- [ ] **Relationships** — I can explain it from first principles and apply it.
- [ ] **Constraints** — I can explain it from first principles and apply it.
- [ ] **Normalization (1NF, 2NF, 3NF, BCNF)** — I can explain it from first principles and apply it.
- [ ] **Denormalization** — I can explain it from first principles and apply it.
- [ ] **Views and Materialized Views** — I can explain it from first principles and apply it.
- [ ] **Stored Procedures** — I can explain it from first principles and apply it.
- [ ] **Triggers** — I can explain it from first principles and apply it.
