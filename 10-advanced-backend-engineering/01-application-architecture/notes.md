# 10.01 — Application Architecture

> **Domain:** [10 — Advanced Backend Engineering](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 📘 **Full deep dive already written:** [T04 — Architecture & system design](../../11-software-architecture-and-system-design/deep-dives/T04-architecture-and-system-design.md)

## Learning objectives
- Structure a service so business logic is isolated, testable, and changeable.

## Topic map

| Topic | What you must understand |
|---|---|
| **Layered Architecture** | Presentation → application → domain → infrastructure. |
| **MVC / MVVM** | Model-view-controller (server frameworks) and model-view-viewmodel (UI binding). |
| **Modular Monolith** | One deployable, strongly bounded modules — your default (Sajawat). |
| **Hexagonal Architecture** | Ports and adapters around a domain core. |
| **Clean Architecture** | Dependencies point inward; entities and use cases at the centre. |
| **Domain-Driven Design** | Ubiquitous language, bounded contexts, aggregates. |
| **CQRS** | Separate write and read models; when it's worth the complexity. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. What problem does hexagonal architecture solve that layering alone doesn't?
2. When is CQRS over-engineering?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Layered Architecture** — I can explain it from first principles and apply it.
- [ ] **MVC / MVVM** — I can explain it from first principles and apply it.
- [ ] **Modular Monolith** — I can explain it from first principles and apply it.
- [ ] **Hexagonal Architecture** — I can explain it from first principles and apply it.
- [ ] **Clean Architecture** — I can explain it from first principles and apply it.
- [ ] **Domain-Driven Design** — I can explain it from first principles and apply it.
- [ ] **CQRS** — I can explain it from first principles and apply it.
