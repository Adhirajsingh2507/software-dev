# 08.04 — API Engineering

> **Domain:** [08 — Web and Application Engineering](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 📘 **Full deep dive already written:** [T06 — API design & integration](../deep-dives/T06-api-design-and-integration.md)

## Learning objectives
- Design, document, secure, and evolve APIs as long-lived contracts.

## Topic map

| Topic | What you must understand |
|---|---|
| **REST** | Resources, methods, statelessness, status codes. |
| **GraphQL** | Client-selected fields, resolvers, N+1 (DataLoader), query-cost limits, per-field auth. |
| **gRPC** | Protobuf contracts, streaming, deadlines; great for service-to-service. |
| **WebSockets** | Real-time bidirectional channels; auth on connect; horizontal scaling with pub/sub. |
| **API Versioning** | URI, header, or date-based versions; deprecation policy. |
| **Pagination** | Offset vs cursor/keyset; max limits. |
| **Filtering and Sorting** | Whitelisted fields; stable tiebreakers. |
| **Idempotency** | Idempotency keys for POST; stored responses. |
| **Rate Limiting** | Token bucket, sliding window; 429 + `Retry-After`. |
| **API Gateway** | Routing, auth, rate limiting, request transformation at the edge. |
| **OpenAPI / Swagger** | Contract-first specs, codegen, schema validation in CI. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. When would you pick gRPC over REST? GraphQL over REST?
2. How does an idempotency key prevent a double charge?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **REST** — I can explain it from first principles and apply it.
- [ ] **GraphQL** — I can explain it from first principles and apply it.
- [ ] **gRPC** — I can explain it from first principles and apply it.
- [ ] **WebSockets** — I can explain it from first principles and apply it.
- [ ] **API Versioning** — I can explain it from first principles and apply it.
- [ ] **Pagination** — I can explain it from first principles and apply it.
- [ ] **Filtering and Sorting** — I can explain it from first principles and apply it.
- [ ] **Idempotency** — I can explain it from first principles and apply it.
- [ ] **Rate Limiting** — I can explain it from first principles and apply it.
- [ ] **API Gateway** — I can explain it from first principles and apply it.
- [ ] **OpenAPI / Swagger** — I can explain it from first principles and apply it.
