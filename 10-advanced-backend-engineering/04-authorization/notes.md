# 10.04 — Authorization

> **Domain:** [10 — Advanced Backend Engineering](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 📘 **Full deep dive already written:** [T17 — Enterprise engineering (policy layer, RBAC/ABAC)](../../21-enterprise-application-engineering/deep-dives/T17-enterprise-engineering-considerations.md)

## Learning objectives
- Design authorization that is correct per object, per tenant, every time.

## Topic map

| Topic | What you must understand |
|---|---|
| **RBAC** | Roles → permissions; custom roles per tenant. |
| **ABAC** | Policies over attributes of user, resource, and environment. |
| **PBAC** | Policy-based access control; policies as code (OPA/Rego, Cedar). |
| **Resource-Level Authorization** | Object ownership checks on every access (stops IDOR/BOLA). |
| **Permission Inheritance** | Folders → documents; org → team → project; ReBAC (Zanzibar, OpenFGA). |
| **Policy Engines** | OPA, Cedar, Cerbos, Oso; decoupling decisions from code. |
| **Multi-Tenant Authorization** | Tenant check first, always; RLS as defence in depth. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Where should the tenant check happen so that forgetting it fails safe?
2. RBAC vs ReBAC: which fits Google-Docs-style sharing?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **RBAC** — I can explain it from first principles and apply it.
- [ ] **ABAC** — I can explain it from first principles and apply it.
- [ ] **PBAC** — I can explain it from first principles and apply it.
- [ ] **Resource-Level Authorization** — I can explain it from first principles and apply it.
- [ ] **Permission Inheritance** — I can explain it from first principles and apply it.
- [ ] **Policy Engines** — I can explain it from first principles and apply it.
- [ ] **Multi-Tenant Authorization** — I can explain it from first principles and apply it.
