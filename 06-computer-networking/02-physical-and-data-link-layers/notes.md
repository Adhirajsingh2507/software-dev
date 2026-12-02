# 06.02 — Physical and Data Link Layers

> **Domain:** [06 — Computer Networking](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 🔗 Certification-track depth (Fundamentals → Network+ → CCNA → CCNP → CCIE, with CML/GNS3 labs): [ccnp enterprise networking](../../../ccnp%20enterprise%20networking/README.md)

## Learning objectives
- Explain how frames move inside a LAN and how loops are prevented.

## Topic map

| Topic | What you must understand |
|---|---|
| **Ethernet** | Frame format, MTU 1500, full duplex, autonegotiation. |
| **MAC Addresses** | 48-bit, OUI, unicast/multicast/broadcast, MAC randomisation. |
| **ARP** | IP→MAC resolution, ARP cache, gratuitous ARP, ARP spoofing. |
| **Switching** | MAC learning, forwarding vs flooding, CAM table. |
| **VLAN** | Broadcast-domain segmentation, 802.1Q tags, native VLAN. |
| **Trunking** | Carrying multiple VLANs on one link; allowed-VLAN lists; DTP risks. |
| **STP** | Loop prevention, root bridge election, port roles and states, RSTP convergence. |
| **Link Aggregation** | LACP/EtherChannel; bandwidth and redundancy; hashing per flow. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why does a Layer-2 loop melt a network while a Layer-3 loop doesn't?
2. What happens when a switch receives a frame for an unknown destination MAC?
3. Why do aggregated links not let a single flow exceed one member link's speed?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Ethernet** — I can explain it from first principles and apply it.
- [ ] **MAC Addresses** — I can explain it from first principles and apply it.
- [ ] **ARP** — I can explain it from first principles and apply it.
- [ ] **Switching** — I can explain it from first principles and apply it.
- [ ] **VLAN** — I can explain it from first principles and apply it.
- [ ] **Trunking** — I can explain it from first principles and apply it.
- [ ] **STP** — I can explain it from first principles and apply it.
- [ ] **Link Aggregation** — I can explain it from first principles and apply it.
