# 15.01 — Container Fundamentals

> **Domain:** [15 — Containers and Platform Engineering](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 📘 **Full deep dive already written:** [T13 — DevOps (production Dockerfile walkthrough)](../../16-devops-and-ci-cd-engineering/deep-dives/T13-devops-infrastructure-and-deployment.md)

## Learning objectives
- Build small, secure, reproducible images and run them correctly.

## Topic map

| Topic | What you must understand |
|---|---|
| **Docker** | Engine, CLI, containerd/runc under the hood. |
| **Container Images** | OCI image format; layers + config; content-addressed digests. |
| **Dockerfile** | Multi-stage builds, layer caching order, exec-form CMD, `.dockerignore`. |
| **Image Layers** | Union filesystems; why order matters for caching and size. |
| **Container Networking** | Bridge, host, and none networks; port publishing; DNS between containers. |
| **Volumes** | Bind mounts vs named volumes; persistence. |
| **Registries** | Docker Hub, GHCR, ECR/GAR; tags vs digests; retention. |
| **Image Security** | Minimal/distroless bases, non-root users, scanning (Trivy), signing (cosign). |

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Docker** — I can explain it from first principles and apply it.
- [ ] **Container Images** — I can explain it from first principles and apply it.
- [ ] **Dockerfile** — I can explain it from first principles and apply it.
- [ ] **Image Layers** — I can explain it from first principles and apply it.
- [ ] **Container Networking** — I can explain it from first principles and apply it.
- [ ] **Volumes** — I can explain it from first principles and apply it.
- [ ] **Registries** — I can explain it from first principles and apply it.
- [ ] **Image Security** — I can explain it from first principles and apply it.
