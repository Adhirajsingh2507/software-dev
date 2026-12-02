# 02.03 — Functional Programming

> **Domain:** [02 — Programming Languages and Paradigms](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Write side-effect-free core logic and push effects to the edges.
- Compose small functions into pipelines.

## Topic map

| Topic | What you must understand |
|---|---|
| **Pure Functions** | Same input → same output, no side effects; trivially testable and cacheable. |
| **Immutability** | Never mutate; create new values; structural sharing; eliminates whole classes of shared-state bugs. |
| **Higher-Order Functions** | Functions that take or return functions; callbacks, middleware, decorators. |
| **Recursion** | Replacing loops; tail calls (and the lack of TCO in most JS engines). |
| **Function Composition** | `pipe`/`compose`; building behaviour from small parts. |
| **Map, Filter and Reduce** | Declarative data transformation; reduce as the general fold. |
| **Monads and Functional Effects** | `Option`/`Result`/`Promise` as containers that sequence computations; errors as values; effect systems (Effect-TS). |

## Practice
- Rewrite an imperative order-total calculation as a pure pipeline with map/filter/reduce.
- Implement a `Result<T, E>` type and use it instead of exceptions for domain errors.

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why are pure functions easier to test and parallelise?
2. Is a `Promise` a monad? What makes it behave like one?
3. What problem does immutability solve in concurrent code?

## Resources
- *Functional-Light JavaScript* — Kyle Simpson (free); *Structure and Interpretation of Computer Programs* (SICP).

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Pure Functions** — I can explain it from first principles and apply it.
- [ ] **Immutability** — I can explain it from first principles and apply it.
- [ ] **Higher-Order Functions** — I can explain it from first principles and apply it.
- [ ] **Recursion** — I can explain it from first principles and apply it.
- [ ] **Function Composition** — I can explain it from first principles and apply it.
- [ ] **Map, Filter and Reduce** — I can explain it from first principles and apply it.
- [ ] **Monads and Functional Effects** — I can explain it from first principles and apply it.
