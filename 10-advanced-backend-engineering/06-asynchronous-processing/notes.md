# 10.06 — Asynchronous Processing

> **Domain:** [10 — Advanced Backend Engineering](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 📘 **Full deep dive already written:** [T16 — Background jobs & async processing](../../12-distributed-systems-and-event-processing/deep-dives/T16-background-jobs-and-async-processing.md)

## Learning objectives
- Use async primitives correctly inside a service and know when to leave the process.

## Topic map

| Topic | What you must understand |
|---|---|
| **Promises and Futures** | Placeholders for future values; states; error propagation. |
| **Async / Await** | Sequential-looking async code; `Promise.all`/`allSettled`/`race`; floating-promise bugs. |
| **Event Loops** | libuv phases; microtasks; blocking dangers. |
| **Worker Threads** | CPU-bound work off the main thread; message passing. |
| **Task Queues** | In-process vs durable queues. |
| **Background Jobs** | Durable, retried, idempotent jobs (see domain 12). |
| **Scheduled Jobs** | Cron with locks so only one instance runs each tick. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. What's a "floating promise", and why is it dangerous?
2. Why can't an in-memory queue guarantee that a job runs?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Promises and Futures** — I can explain it from first principles and apply it.
- [ ] **Async / Await** — I can explain it from first principles and apply it.
- [ ] **Event Loops** — I can explain it from first principles and apply it.
- [ ] **Worker Threads** — I can explain it from first principles and apply it.
- [ ] **Task Queues** — I can explain it from first principles and apply it.
- [ ] **Background Jobs** — I can explain it from first principles and apply it.
- [ ] **Scheduled Jobs** — I can explain it from first principles and apply it.
