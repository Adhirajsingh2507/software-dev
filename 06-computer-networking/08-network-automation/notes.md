# 06.08 — Network Automation

> **Domain:** [06 — Computer Networking](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 🔗 Certification-track depth (Fundamentals → Network+ → CCNA → CCNP → CCIE, with CML/GNS3 labs): [ccnp enterprise networking](../../../ccnp%20enterprise%20networking/README.md)

## Learning objectives
- Manage network devices as code rather than by hand-typed CLI.

## Topic map

| Topic | What you must understand |
|---|---|
| **Python Networking** | `socket`, Netmiko, NAPALM, Nornir; parsing CLI output (TextFSM, Genie). |
| **Ansible** | Agentless, idempotent playbooks; network modules (`cisco.ios`); inventories. |
| **NETCONF** | XML/YANG-based configuration over SSH; candidate vs running datastores, transactions. |
| **RESTCONF** | HTTP + JSON/XML access to YANG models. |
| **APIs for Network Devices** | Controller APIs (Catalyst Center, Meraki), gNMI/streaming telemetry. |
| **Infrastructure as Code** | Versioned network configs, CI validation, Terraform providers for network gear. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why is NETCONF safer than screen-scraping CLI output?
2. What does YANG define?
3. What makes an Ansible task idempotent?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Python Networking** — I can explain it from first principles and apply it.
- [ ] **Ansible** — I can explain it from first principles and apply it.
- [ ] **NETCONF** — I can explain it from first principles and apply it.
- [ ] **RESTCONF** — I can explain it from first principles and apply it.
- [ ] **APIs for Network Devices** — I can explain it from first principles and apply it.
- [ ] **Infrastructure as Code** — I can explain it from first principles and apply it.
