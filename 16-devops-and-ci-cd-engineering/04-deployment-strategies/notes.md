# 16.04 — Deployment Strategies

> **Domain:** [16 — DevOps and CI/CD Engineering](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 📘 **Full deep dive already written:** [T13 — Deployment strategies table](../deep-dives/T13-devops-infrastructure-and-deployment.md)

## Learning objectives
- Choose rollout strategies by risk, and always have a rollback path.

## Topic map

| Topic | What you must understand |
|---|---|
| **Rolling Deployment** | Replace instances gradually. |
| **Blue-Green Deployment** | Switch traffic between two environments. |
| **Canary Deployment** | A small percentage first, then expand on healthy metrics. |
| **Shadow Deployment** | Mirror real traffic to the new version without serving its responses. |
| **Feature Flags** | Decouple deploy from release; kill switches. |
| **Progressive Delivery** | Automated canary analysis (Argo Rollouts, Flagger). |
| **Rollbacks** | Fast for code; hard for data — design migrations for it. |

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Rolling Deployment** — I can explain it from first principles and apply it.
- [ ] **Blue-Green Deployment** — I can explain it from first principles and apply it.
- [ ] **Canary Deployment** — I can explain it from first principles and apply it.
- [ ] **Shadow Deployment** — I can explain it from first principles and apply it.
- [ ] **Feature Flags** — I can explain it from first principles and apply it.
- [ ] **Progressive Delivery** — I can explain it from first principles and apply it.
- [ ] **Rollbacks** — I can explain it from first principles and apply it.
