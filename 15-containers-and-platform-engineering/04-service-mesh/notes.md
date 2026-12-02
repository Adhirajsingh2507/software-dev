# 15.04 — Service Mesh

> **Domain:** [15 — Containers and Platform Engineering](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Know what a mesh provides and when it isn't worth it.

## Topic map

| Topic | What you must understand |
|---|---|
| **Istio** | Full-featured mesh; Envoy sidecars or ambient mode. |
| **Linkerd** | Lightweight mesh with a Rust proxy. |
| **Envoy** | The L7 proxy behind many meshes and gateways. |
| **Traffic Management** | Retries, timeouts, canary splits, mirroring. |
| **Mutual TLS** | Automatic service-to-service encryption and identity. |
| **Service-to-Service Security** | Authorisation policies by service identity (SPIFFE). |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Name two things a service mesh gives you without code changes, and one cost it adds.

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Istio** — I can explain it from first principles and apply it.
- [ ] **Linkerd** — I can explain it from first principles and apply it.
- [ ] **Envoy** — I can explain it from first principles and apply it.
- [ ] **Traffic Management** — I can explain it from first principles and apply it.
- [ ] **Mutual TLS** — I can explain it from first principles and apply it.
- [ ] **Service-to-Service Security** — I can explain it from first principles and apply it.
