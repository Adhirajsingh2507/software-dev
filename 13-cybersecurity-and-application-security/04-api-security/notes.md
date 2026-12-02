# 13.04 — API Security

> **Domain:** [13 — Cybersecurity and Application Security](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Secure APIs against abuse as well as exploitation.

## Topic map

| Topic | What you must understand |
|---|---|
| **API Authentication** | Keys vs OAuth tokens vs mTLS; key scoping and rotation. |
| **API Authorization** | Per-object and per-function checks; scopes. |
| **Rate Limiting** | Per key, user, and IP; cost-based limits for expensive endpoints. |
| **Input Validation** | Strict schemas, size limits, type checks. |
| **Token Security** | Short lifetimes, audience restriction, secure storage, no tokens in URLs. |
| **Replay Protection** | Timestamps + nonces; idempotency keys. |
| **Request Signing** | HMAC signatures over canonical requests (AWS SigV4, webhooks). |
| **API Abuse Prevention** | Bot detection, anomaly detection, business-logic abuse (scraping, inventory hoarding). |

## Resources
- OWASP API Security Top 10 (2023).

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **API Authentication** — I can explain it from first principles and apply it.
- [ ] **API Authorization** — I can explain it from first principles and apply it.
- [ ] **Rate Limiting** — I can explain it from first principles and apply it.
- [ ] **Input Validation** — I can explain it from first principles and apply it.
- [ ] **Token Security** — I can explain it from first principles and apply it.
- [ ] **Replay Protection** — I can explain it from first principles and apply it.
- [ ] **Request Signing** — I can explain it from first principles and apply it.
- [ ] **API Abuse Prevention** — I can explain it from first principles and apply it.
