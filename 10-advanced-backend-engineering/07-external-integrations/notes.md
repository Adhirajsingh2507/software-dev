# 10.07 — External Integrations

> **Domain:** [10 — Advanced Backend Engineering](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 📘 **Full deep dive already written:** [T09 — Reliability & fault tolerance](../../17-site-reliability-engineering-sre/deep-dives/T09-reliability-and-fault-tolerance.md)

## Learning objectives
- Integrate third parties so their failures don't become your outages or your data corruption.

## Topic map

| Topic | What you must understand |
|---|---|
| **Third-Party APIs** | Contracts you don't control; versioning; quotas. |
| **Payment Gateways** | Orders → payment intents → webhooks → reconciliation; idempotency everywhere. |
| **Email Services** | Transactional vs marketing; deliverability (SPF/DKIM/DMARC); bounce handling. |
| **SMS Services** | OTP flows, delivery receipts, cost and fraud (SMS pumping). |
| **Webhooks** | Verify signatures, ack fast, dedup, tolerate disorder. |
| **API Authentication** | API keys, OAuth client credentials, mTLS, key rotation. |
| **Circuit Breakers** | Fail fast when a dependency is unhealthy. |
| **Retry Policies** | Transient errors only, idempotent operations only, backoff + jitter. |
| **Integration Failure Recovery** | Reconciliation jobs, DLQs, manual replay tools. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why do payment integrations need a reconciliation job even with webhooks?
2. What is SMS pumping fraud, and how do you defend against it?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Third-Party APIs** — I can explain it from first principles and apply it.
- [ ] **Payment Gateways** — I can explain it from first principles and apply it.
- [ ] **Email Services** — I can explain it from first principles and apply it.
- [ ] **SMS Services** — I can explain it from first principles and apply it.
- [ ] **Webhooks** — I can explain it from first principles and apply it.
- [ ] **API Authentication** — I can explain it from first principles and apply it.
- [ ] **Circuit Breakers** — I can explain it from first principles and apply it.
- [ ] **Retry Policies** — I can explain it from first principles and apply it.
- [ ] **Integration Failure Recovery** — I can explain it from first principles and apply it.
