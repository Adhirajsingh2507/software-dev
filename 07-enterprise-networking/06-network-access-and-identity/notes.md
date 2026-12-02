# 07.06 — Network Access and Identity

> **Domain:** [07 — Enterprise Networking](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 🔗 Certification-track depth (Fundamentals → Network+ → CCNA → CCNP → CCIE, with CML/GNS3 labs): [ccnp enterprise networking](../../../ccnp%20enterprise%20networking/README.md)

## Learning objectives
- Tie network access to identity, not to which port someone plugged into.

## Topic map

| Topic | What you must understand |
|---|---|
| **RADIUS** | AAA for network access; UDP; encrypts only the password field. |
| **TACACS+** | AAA for device administration; TCP; encrypts the whole body; per-command authorisation. |
| **802.1X** | Supplicant, authenticator, authentication server; port-based access control. |
| **NAC** | Posture assessment, dynamic VLAN/ACL assignment (Cisco ISE). |
| **Certificate-Based Access** | EAP-TLS with device certificates; PKI lifecycle. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. When would you use TACACS+ instead of RADIUS?
2. Name the three 802.1X roles.

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **RADIUS** — I can explain it from first principles and apply it.
- [ ] **TACACS+** — I can explain it from first principles and apply it.
- [ ] **802.1X** — I can explain it from first principles and apply it.
- [ ] **NAC** — I can explain it from first principles and apply it.
- [ ] **Certificate-Based Access** — I can explain it from first principles and apply it.
