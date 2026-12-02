# 10.08 — Backend Edge Cases

> **Domain:** [10 — Advanced Backend Engineering](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 📘 **Full deep dive already written:** [T02 — Edge cases & boundary conditions](../deep-dives/T02-edge-cases-and-boundary-conditions.md)
>
> 📘 **Full deep dive already written:** [T18 — Master edge-case checklist](../deep-dives/T18-master-edge-case-checklist.md)

## Learning objectives
- Handle the failure modes that appear only under real traffic.

## Topic map

| Topic | What you must understand |
|---|---|
| **Duplicate Requests** | Double clicks, client retries, duplicate webhooks. |
| **Race Conditions** | Check-then-act and read-modify-write gaps. |
| **Partial Transactions** | Multi-step operations interrupted midway; compensation. |
| **Timeout Handling** | Every call bounded; deadline propagation; ambiguous outcomes. |
| **Idempotency** | Keys, unique constraints, state guards. |
| **Request Cancellation** | Client disconnects; `AbortSignal` propagation to DB and HTTP calls. |
| **Data Validation** | Trust boundaries; strict schemas; size limits. |
| **Resource Exhaustion** | Pools, memory, file descriptors, queue depth; load shedding. |
| **Graceful Shutdown** | SIGTERM → stop accepting → drain → close pools. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. A client disconnects mid-request. Should the server keep working on it? When yes, when no?
2. Name three resources a Node service can exhaust besides memory.

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Duplicate Requests** — I can explain it from first principles and apply it.
- [ ] **Race Conditions** — I can explain it from first principles and apply it.
- [ ] **Partial Transactions** — I can explain it from first principles and apply it.
- [ ] **Timeout Handling** — I can explain it from first principles and apply it.
- [ ] **Idempotency** — I can explain it from first principles and apply it.
- [ ] **Request Cancellation** — I can explain it from first principles and apply it.
- [ ] **Data Validation** — I can explain it from first principles and apply it.
- [ ] **Resource Exhaustion** — I can explain it from first principles and apply it.
- [ ] **Graceful Shutdown** — I can explain it from first principles and apply it.
