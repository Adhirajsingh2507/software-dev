# 11.02 — Component Design

> **Domain:** [11 — Software Architecture and System Design](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 📘 **Full deep dive already written:** [T04 — Coupling, cohesion, boundaries](../deep-dives/T04-architecture-and-system-design.md)

## Learning objectives
- Draw module boundaries that minimise coupling and maximise cohesion.

## Topic map

| Topic | What you must understand |
|---|---|
| **Coupling and Cohesion** | The two lenses for judging any structure. |
| **Module Boundaries** | Owned data, public interfaces, no reaching into internals. |
| **Interfaces and Contracts** | Explicit, versioned, testable. |
| **Dependency Management** | Direction of dependencies; no cycles; enforce with lint rules. |
| **Abstraction** | Deep modules; hide volatile decisions (Parnas). |
| **Bounded Contexts** | Where a term has one meaning; context maps between them. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why should each module own its tables?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Coupling and Cohesion** — I can explain it from first principles and apply it.
- [ ] **Module Boundaries** — I can explain it from first principles and apply it.
- [ ] **Interfaces and Contracts** — I can explain it from first principles and apply it.
- [ ] **Dependency Management** — I can explain it from first principles and apply it.
- [ ] **Abstraction** — I can explain it from first principles and apply it.
- [ ] **Bounded Contexts** — I can explain it from first principles and apply it.
