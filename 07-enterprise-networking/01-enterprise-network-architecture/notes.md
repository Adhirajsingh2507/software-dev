# 07.01 — Enterprise Network Architecture

> **Domain:** [07 — Enterprise Networking](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 🔗 Certification-track depth (Fundamentals → Network+ → CCNA → CCNP → CCIE, with CML/GNS3 labs): [ccnp enterprise networking](../../../ccnp%20enterprise%20networking/README.md)

## Learning objectives
- Design campus, branch, and data-centre networks with explicit failure domains.

## Topic map

| Topic | What you must understand |
|---|---|
| **Campus Networks** | Hierarchical design for buildings and sites; wired + wireless access. |
| **Branch Networks** | Small sites; WAN edge; local breakout; survivability when the WAN fails. |
| **Data Center Networks** | East-west traffic dominance; leaf-spine; overlay networks (VXLAN/EVPN). |
| **Core, Distribution and Access Layers** | Role of each layer; collapsed core for smaller sites. |
| **Spine-Leaf Architecture** | Every leaf connects to every spine; predictable latency; ECMP. |
| **High Availability** | First-hop redundancy (HSRP/VRRP), redundant supervisors, NSF/SSO. |
| **Redundant Network Design** | Dual links and devices, diverse paths, avoiding single points of failure. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why did data centres move from three-tier to leaf-spine?
2. What does HSRP/VRRP protect against?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Campus Networks** — I can explain it from first principles and apply it.
- [ ] **Branch Networks** — I can explain it from first principles and apply it.
- [ ] **Data Center Networks** — I can explain it from first principles and apply it.
- [ ] **Core, Distribution and Access Layers** — I can explain it from first principles and apply it.
- [ ] **Spine-Leaf Architecture** — I can explain it from first principles and apply it.
- [ ] **High Availability** — I can explain it from first principles and apply it.
- [ ] **Redundant Network Design** — I can explain it from first principles and apply it.
