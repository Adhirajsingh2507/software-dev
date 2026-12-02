# 11.01 — Architecture Fundamentals

> **Domain:** [11 — Software Architecture and System Design](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 📘 **Full deep dive already written:** [T04 — Architecture styles table](../deep-dives/T04-architecture-and-system-design.md)

## Learning objectives
- Compare architecture styles and choose one for a given organisation and workload.

## Topic map

| Topic | What you must understand |
|---|---|
| **Monolithic Architecture** | One codebase and deployable; simple; risk of a big ball of mud. |
| **Modular Monolith** | Bounded modules in one deployable; the usual best starting point. |
| **Microservices** | Independent deployables; team autonomy; distributed-systems costs. |
| **Service-Oriented Architecture** | Enterprise service buses, shared contracts; microservices' ancestor. |
| **Event-Driven Architecture** | Producers and consumers decoupled by events; eventual consistency. |
| **Serverless Architecture** | FaaS + managed services; scale to zero; cold starts and limits. |
| **Distributed Architecture** | Any multi-node system; partial failure is the defining property. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. What signals would justify splitting a modular monolith into services?
2. What is Conway's law and how does it relate to microservices?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Monolithic Architecture** — I can explain it from first principles and apply it.
- [ ] **Modular Monolith** — I can explain it from first principles and apply it.
- [ ] **Microservices** — I can explain it from first principles and apply it.
- [ ] **Service-Oriented Architecture** — I can explain it from first principles and apply it.
- [ ] **Event-Driven Architecture** — I can explain it from first principles and apply it.
- [ ] **Serverless Architecture** — I can explain it from first principles and apply it.
- [ ] **Distributed Architecture** — I can explain it from first principles and apply it.
