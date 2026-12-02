# 07.03 — Enterprise Routing

> **Domain:** [07 — Enterprise Networking](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 🔗 Certification-track depth (Fundamentals → Network+ → CCNA → CCNP → CCIE, with CML/GNS3 labs): [ccnp enterprise networking](../../../ccnp%20enterprise%20networking/README.md)

## Learning objectives
- Choose and tune routing protocols for enterprise scale.

## Topic map

| Topic | What you must understand |
|---|---|
| **OSPF** | Link-state, areas, LSA types, DR/BDR, cost, stub areas, summarisation. |
| **EIGRP** | Cisco advanced distance-vector; DUAL, successors and feasible successors, named mode. |
| **BGP** | Path-vector; iBGP vs eBGP; attributes (weight, local preference, AS path, MED); internet edge and policy. |
| **Route Redistribution** | Moving routes between protocols; metrics; loops and tagging. |
| **Policy-Based Routing** | Routing by policy (source, application) instead of destination only. |
| **VRF** | Multiple routing tables on one device; segmentation; VRF-lite. |
| **ECMP** | Equal-cost multipath load sharing; per-flow hashing. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why does OSPF need areas?
2. Which BGP attribute do you change to influence *outbound* traffic from your AS?
3. What risk does mutual redistribution between two protocols create?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **OSPF** — I can explain it from first principles and apply it.
- [ ] **EIGRP** — I can explain it from first principles and apply it.
- [ ] **BGP** — I can explain it from first principles and apply it.
- [ ] **Route Redistribution** — I can explain it from first principles and apply it.
- [ ] **Policy-Based Routing** — I can explain it from first principles and apply it.
- [ ] **VRF** — I can explain it from first principles and apply it.
- [ ] **ECMP** — I can explain it from first principles and apply it.
