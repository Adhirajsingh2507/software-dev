# 10.05 — Error Management

> **Domain:** [10 — Advanced Backend Engineering](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 📘 **Full deep dive already written:** [T03 — Error handling & exception management](../deep-dives/T03-error-handling-and-exception-management.md)

## Learning objectives
- Build a consistent, safe, observable error system.

## Topic map

| Topic | What you must understand |
|---|---|
| **Error Classification** | Expected vs unexpected; permanent vs transient. |
| **Exception Handling** | Catch only where you can translate, recover, or add context. |
| **Global Exception Filters** | One place that maps errors to responses. |
| **Validation Errors** | Field-level details; 400/422. |
| **Domain Errors** | Business outcomes (`INSUFFICIENT_FUNDS`) as typed errors. |
| **Infrastructure Errors** | DB/network failures → 503/504; retryable. |
| **Error Codes** | Stable, machine-readable catalogue. |
| **Error Serialization** | Consistent envelope (or RFC 9457 Problem Details); no internals leaked. |
| **Error Logging** | Context and request IDs; redaction; appropriate levels. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why should clients branch on error codes, not messages?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Error Classification** — I can explain it from first principles and apply it.
- [ ] **Exception Handling** — I can explain it from first principles and apply it.
- [ ] **Global Exception Filters** — I can explain it from first principles and apply it.
- [ ] **Validation Errors** — I can explain it from first principles and apply it.
- [ ] **Domain Errors** — I can explain it from first principles and apply it.
- [ ] **Infrastructure Errors** — I can explain it from first principles and apply it.
- [ ] **Error Codes** — I can explain it from first principles and apply it.
- [ ] **Error Serialization** — I can explain it from first principles and apply it.
- [ ] **Error Logging** — I can explain it from first principles and apply it.
