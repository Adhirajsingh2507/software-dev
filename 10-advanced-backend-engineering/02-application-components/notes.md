# 10.02 — Application Components

> **Domain:** [10 — Advanced Backend Engineering](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Know the job of each component in frameworks like Express, Fastify, and NestJS.

## Topic map

| Topic | What you must understand |
|---|---|
| **Controllers** | HTTP in and out, nothing more. |
| **Services** | Business operations and transaction boundaries. |
| **Repositories** | Persistence behind an interface; scoped queries. |
| **Middleware** | Cross-cutting request processing (auth, logging, body limits). |
| **Interceptors** | Wrap handler execution (timing, response mapping, caching) — NestJS. |
| **Guards** | Allow/deny decisions before the handler runs (authz) — NestJS. |
| **Filters** | Exception → response mapping (global exception filters) — NestJS. |
| **Dependency Injection** | Containers vs manual composition roots. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Middleware vs guard vs interceptor: which one does authorisation belong in, and why?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Controllers** — I can explain it from first principles and apply it.
- [ ] **Services** — I can explain it from first principles and apply it.
- [ ] **Repositories** — I can explain it from first principles and apply it.
- [ ] **Middleware** — I can explain it from first principles and apply it.
- [ ] **Interceptors** — I can explain it from first principles and apply it.
- [ ] **Guards** — I can explain it from first principles and apply it.
- [ ] **Filters** — I can explain it from first principles and apply it.
- [ ] **Dependency Injection** — I can explain it from first principles and apply it.
