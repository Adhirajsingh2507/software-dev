# 08.05 — Full-Stack Integration

> **Domain:** [08 — Web and Application Engineering](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Make frontend and backend behave as one reliable system.

## Topic map

| Topic | What you must understand |
|---|---|
| **Frontend-Backend Contracts** | Shared schemas/types (OpenAPI codegen, tRPC, zod); TerraSight's frozen contract. |
| **Authentication Flow** | Login, token or session issuance, refresh, logout, revocation across tabs and devices. |
| **Session Management** | Cookie sessions vs JWTs; expiry; CSRF considerations. |
| **File Uploads** | Direct-to-storage signed URLs, progress, resumable uploads, validation, virus scanning. |
| **Real-Time Updates** | Polling vs SSE vs WebSockets; reconnect and backfill. |
| **Error Propagation** | Backend error codes → user-friendly UI messages; request IDs shown to the user for support. |
| **End-to-End Workflows** | Checkout-like flows spanning UI, API, jobs, and webhooks; tested with Playwright. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why upload files directly to object storage with signed URLs instead of through your API?
2. How should the UI behave when a payment's status is "pending"?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Frontend-Backend Contracts** — I can explain it from first principles and apply it.
- [ ] **Authentication Flow** — I can explain it from first principles and apply it.
- [ ] **Session Management** — I can explain it from first principles and apply it.
- [ ] **File Uploads** — I can explain it from first principles and apply it.
- [ ] **Real-Time Updates** — I can explain it from first principles and apply it.
- [ ] **Error Propagation** — I can explain it from first principles and apply it.
- [ ] **End-to-End Workflows** — I can explain it from first principles and apply it.
