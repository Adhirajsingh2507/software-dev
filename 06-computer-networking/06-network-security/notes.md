# 06.06 — Network Security

> **Domain:** [06 — Computer Networking](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 🔗 Certification-track depth (Fundamentals → Network+ → CCNA → CCNP → CCIE, with CML/GNS3 labs): [ccnp enterprise networking](../../../ccnp%20enterprise%20networking/README.md)

## Learning objectives
- Design layered network defences and know what each control does and doesn't stop.

## Topic map

| Topic | What you must understand |
|---|---|
| **Firewalls** | Packet filters, ACLs, default-deny policies, ingress and egress filtering. |
| **Stateful Inspection** | Connection tracking; return traffic allowed automatically. |
| **IDS / IPS** | Signature- vs anomaly-based detection; detect vs block; Snort/Suricata. |
| **VPN** | Site-to-site vs remote access; IPsec, SSL VPN, WireGuard. |
| **TLS** | Handshake, certificates and chains, cipher suites, TLS 1.3, mTLS. |
| **IPsec** | IKEv2, ESP vs AH, tunnel vs transport mode, security associations. |
| **Network Segmentation** | VLANs, subnets, and ACLs to limit blast radius. |
| **Zero Trust Networking** | Never trust based on network location; authenticate and authorise every flow. |
| **DDoS Protection** | Volumetric, protocol, and application-layer attacks; scrubbing, anycast, rate limiting. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. What does a stateful firewall remember that a stateless ACL doesn't?
2. Why isn't "inside the VPN" a sufficient security boundary under Zero Trust?
3. What's the difference between IDS and IPS in deployment position and risk?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Firewalls** — I can explain it from first principles and apply it.
- [ ] **Stateful Inspection** — I can explain it from first principles and apply it.
- [ ] **IDS / IPS** — I can explain it from first principles and apply it.
- [ ] **VPN** — I can explain it from first principles and apply it.
- [ ] **TLS** — I can explain it from first principles and apply it.
- [ ] **IPsec** — I can explain it from first principles and apply it.
- [ ] **Network Segmentation** — I can explain it from first principles and apply it.
- [ ] **Zero Trust Networking** — I can explain it from first principles and apply it.
- [ ] **DDoS Protection** — I can explain it from first principles and apply it.
