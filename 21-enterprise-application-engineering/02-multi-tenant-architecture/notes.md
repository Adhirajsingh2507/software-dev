# 21.02 — Multi-Tenant Architecture

> **Domain:** [21 — Enterprise Application Engineering](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 📘 **Full deep dive already written:** [T17 — Tenancy models](../deep-dives/T17-enterprise-engineering-considerations.md)

## Learning objectives
- Choose and enforce a tenancy model.

## Topic map

| Topic | What you must understand |
|---|---|
| **Database-per-Tenant** | Strongest isolation; fleet operations cost. |
| **Schema-per-Tenant** | Middle ground; migrations × N. |
| **Shared Database** | `tenant_id` + RLS; cheapest; isolation by discipline and policy. |
| **Tenant Isolation** | Tenant context through queries, caches, jobs, files, logs. |
| **Tenant Routing** | Subdomain/header/token → tenant → database or cell. |
| **Tenant Configuration** | Validated, versioned, audited per-tenant settings. |
| **Tenant-Level Quotas** | Rate limits and resource caps; noisy-neighbour control. |

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Database-per-Tenant** — I can explain it from first principles and apply it.
- [ ] **Schema-per-Tenant** — I can explain it from first principles and apply it.
- [ ] **Shared Database** — I can explain it from first principles and apply it.
- [ ] **Tenant Isolation** — I can explain it from first principles and apply it.
- [ ] **Tenant Routing** — I can explain it from first principles and apply it.
- [ ] **Tenant Configuration** — I can explain it from first principles and apply it.
- [ ] **Tenant-Level Quotas** — I can explain it from first principles and apply it.
