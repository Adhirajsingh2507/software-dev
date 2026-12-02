# 08.03 — Backend Engineering

> **Domain:** [08 — Web and Application Engineering](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 🔗 Deep dives: [T03 — Error handling](../../10-advanced-backend-engineering/deep-dives/T03-error-handling-and-exception-management.md) · [T16 — Background jobs](../../12-distributed-systems-and-event-processing/deep-dives/T16-background-jobs-and-async-processing.md)

## Learning objectives
- Structure a backend into clear layers with predictable behaviour.

## Topic map

| Topic | What you must understand |
|---|---|
| **Server Architecture** | Process model (Node event loop vs thread-per-request), app factory, lifecycle. |
| **Routing and Middleware** | Route matching; middleware chains for auth, logging, validation. |
| **Controllers** | HTTP adapters: parse input, call services, shape responses. No business logic. |
| **Services** | Business rules and orchestration; transaction boundaries. |
| **Repositories** | Data access behind an interface; tenant scoping. |
| **Dependency Injection** | Composition root wiring; testability (aiagent, Sajawat). |
| **Business Logic** | Pure domain functions; invariants; state machines. |
| **Validation** | Schema validation at trust boundaries (zod); strict unknown-field handling. |
| **Serialization** | DTOs, never raw ORM entities; date and money formats. |
| **Error Handling** | Typed domain errors and a central handler. |
| **File Processing** | Streaming, size limits, server-generated names, async processing. |
| **Background Jobs** | Offloading slow work to durable queues. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why shouldn't controllers contain business logic?
2. Why serialise through DTOs instead of returning ORM entities?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Server Architecture** — I can explain it from first principles and apply it.
- [ ] **Routing and Middleware** — I can explain it from first principles and apply it.
- [ ] **Controllers** — I can explain it from first principles and apply it.
- [ ] **Services** — I can explain it from first principles and apply it.
- [ ] **Repositories** — I can explain it from first principles and apply it.
- [ ] **Dependency Injection** — I can explain it from first principles and apply it.
- [ ] **Business Logic** — I can explain it from first principles and apply it.
- [ ] **Validation** — I can explain it from first principles and apply it.
- [ ] **Serialization** — I can explain it from first principles and apply it.
- [ ] **Error Handling** — I can explain it from first principles and apply it.
- [ ] **File Processing** — I can explain it from first principles and apply it.
- [ ] **Background Jobs** — I can explain it from first principles and apply it.
