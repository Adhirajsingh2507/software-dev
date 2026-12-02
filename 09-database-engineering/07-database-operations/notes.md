# 09.07 — Database Operations

> **Domain:** [09 — Database Engineering](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 📘 **Full deep dive already written:** [T05 — Migrations, backups, PITR](../deep-dives/T05-database-engineering-and-data-integrity.md)

## Learning objectives
- Operate databases safely: change them without downtime and recover them under pressure.

## Topic map

| Topic | What you must understand |
|---|---|
| **Migrations** | Versioned, reviewed, expand → migrate → contract; locks taken by DDL. |
| **Backups** | Logical (`pg_dump`) vs physical (base backups); encryption; off-site copies. |
| **Point-in-Time Recovery** | Base backup + WAL archive → restore to any second. |
| **Restoration Testing** | Scheduled drills; measure the actual RTO. |
| **Data Archival** | Moving cold data to cheaper storage while keeping it queryable. |
| **Data Retention** | Policies per data class; legal holds; automated deletion. |
| **Database Monitoring** | Slow queries (`pg_stat_statements`), locks, connections, replication lag, bloat, disk. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why can `ALTER TABLE … ADD COLUMN … DEFAULT now()` be risky on older Postgres versions, and what about other DDL?
2. What's the difference between a backup and a tested restore?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Migrations** — I can explain it from first principles and apply it.
- [ ] **Backups** — I can explain it from first principles and apply it.
- [ ] **Point-in-Time Recovery** — I can explain it from first principles and apply it.
- [ ] **Restoration Testing** — I can explain it from first principles and apply it.
- [ ] **Data Archival** — I can explain it from first principles and apply it.
- [ ] **Data Retention** — I can explain it from first principles and apply it.
- [ ] **Database Monitoring** — I can explain it from first principles and apply it.
