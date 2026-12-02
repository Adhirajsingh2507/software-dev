# 15.02 — Container Orchestration

> **Domain:** [15 — Containers and Platform Engineering](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Deploy and operate stateless and stateful apps on Kubernetes.

## Topic map

| Topic | What you must understand |
|---|---|
| **Kubernetes Architecture** | Declarative desired state; reconciliation loops. |
| **Control Plane** | API server, etcd, scheduler, controller manager. |
| **Worker Nodes** | kubelet, container runtime, kube-proxy. |
| **Pods** | The smallest unit; shared network namespace; init and sidecar containers. |
| **Deployments** | ReplicaSets, rolling updates, rollbacks. |
| **StatefulSets** | Stable identities and storage for stateful apps. |
| **DaemonSets** | One pod per node (log shippers, agents). |
| **Services** | ClusterIP, NodePort, LoadBalancer; label selectors. |
| **Ingress** | HTTP routing into the cluster. |
| **Gateway API** | The successor to Ingress with richer routing and role separation. |
| **ConfigMaps** | Non-secret configuration. |
| **Secrets** | Base64 is not encryption; enable encryption at rest; external secret stores. |
| **Persistent Volumes** | PV/PVC, storage classes, dynamic provisioning. |
| **Scheduling** | Requests/limits, affinity, spreading, priorities. |

## Practice
- Deploy one of your apps to kind/k3d with a Deployment, Service, Ingress, ConfigMap, Secret, liveness/readiness probes, and resource limits.

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. What happens when a container exceeds its memory limit? Its CPU limit?
2. Why isn't a Kubernetes Secret secure by default?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Kubernetes Architecture** — I can explain it from first principles and apply it.
- [ ] **Control Plane** — I can explain it from first principles and apply it.
- [ ] **Worker Nodes** — I can explain it from first principles and apply it.
- [ ] **Pods** — I can explain it from first principles and apply it.
- [ ] **Deployments** — I can explain it from first principles and apply it.
- [ ] **StatefulSets** — I can explain it from first principles and apply it.
- [ ] **DaemonSets** — I can explain it from first principles and apply it.
- [ ] **Services** — I can explain it from first principles and apply it.
- [ ] **Ingress** — I can explain it from first principles and apply it.
- [ ] **Gateway API** — I can explain it from first principles and apply it.
- [ ] **ConfigMaps** — I can explain it from first principles and apply it.
- [ ] **Secrets** — I can explain it from first principles and apply it.
- [ ] **Persistent Volumes** — I can explain it from first principles and apply it.
- [ ] **Scheduling** — I can explain it from first principles and apply it.
