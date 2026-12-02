# 15.03 — Kubernetes Advanced

> **Domain:** [15 — Containers and Platform Engineering](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Secure, extend, and scale clusters.

## Topic map

| Topic | What you must understand |
|---|---|
| **RBAC** | Roles, ClusterRoles, bindings, service accounts; least privilege. |
| **Network Policies** | Default-deny pod traffic; allow rules by label (needs a CNI that enforces them). |
| **Admission Controllers** | Validating/mutating webhooks; Pod Security Admission; Kyverno/Gatekeeper. |
| **Operators** | Controllers that encode operational knowledge for an app. |
| **CRDs** | Custom resource definitions extend the API. |
| **Helm** | Charts, templating, releases; alternatives (Kustomize). |
| **Resource Limits** | Requests vs limits; QoS classes; LimitRanges; ResourceQuotas. |
| **Autoscaling** | HPA, VPA, cluster autoscaler/Karpenter, KEDA (event-driven). |
| **Node Affinity** | Placing pods on certain nodes. |
| **Taints and Tolerations** | Repelling pods from nodes unless tolerated. |
| **Cluster Upgrades** | Version skew policy, node drains, PodDisruptionBudgets. |

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **RBAC** — I can explain it from first principles and apply it.
- [ ] **Network Policies** — I can explain it from first principles and apply it.
- [ ] **Admission Controllers** — I can explain it from first principles and apply it.
- [ ] **Operators** — I can explain it from first principles and apply it.
- [ ] **CRDs** — I can explain it from first principles and apply it.
- [ ] **Helm** — I can explain it from first principles and apply it.
- [ ] **Resource Limits** — I can explain it from first principles and apply it.
- [ ] **Autoscaling** — I can explain it from first principles and apply it.
- [ ] **Node Affinity** — I can explain it from first principles and apply it.
- [ ] **Taints and Tolerations** — I can explain it from first principles and apply it.
- [ ] **Cluster Upgrades** — I can explain it from first principles and apply it.
