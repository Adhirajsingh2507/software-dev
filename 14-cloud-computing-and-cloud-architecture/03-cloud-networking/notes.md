# 14.03 — Cloud Networking

> **Domain:** [14 — Cloud Computing and Cloud Architecture](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 🔗 Routing/BGP/IPsec depth: [ccnp enterprise networking](../../../ccnp%20enterprise%20networking/README.md)

## Learning objectives
- Design VPCs with private-by-default access and controlled egress.

## Topic map

| Topic | What you must understand |
|---|---|
| **VPC / VNet** | A private network in the cloud; regional scope (AWS) vs global (GCP). |
| **Subnets** | Public vs private; AZ placement. |
| **Route Tables** | Where traffic goes; most-specific route wins. |
| **Internet Gateways** | Public internet access for public subnets. |
| **NAT Gateways** | Outbound-only internet for private subnets; cost trap. |
| **Security Groups** | Stateful instance-level firewalls. |
| **Network ACLs** | Stateless subnet-level filters. |
| **VPC Peering** | Direct non-transitive VPC connections. |
| **Transit Gateway** | Hub-and-spoke routing for many VPCs and on-prem. |
| **Private Endpoints** | Reach managed services without the internet. |
| **PrivateLink** | Expose a service privately to other VPCs/accounts. |
| **Cloud VPN** | IPsec to on-prem. |
| **Dedicated Connectivity** | Direct Connect / ExpressRoute / Interconnect. |
| **Hybrid Cloud Networking** | BGP over VPN or dedicated links; overlapping CIDRs; DNS resolution across environments. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Security group vs network ACL: which is stateful?
2. Why is VPC peering non-transitive, and what fixes that?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **VPC / VNet** — I can explain it from first principles and apply it.
- [ ] **Subnets** — I can explain it from first principles and apply it.
- [ ] **Route Tables** — I can explain it from first principles and apply it.
- [ ] **Internet Gateways** — I can explain it from first principles and apply it.
- [ ] **NAT Gateways** — I can explain it from first principles and apply it.
- [ ] **Security Groups** — I can explain it from first principles and apply it.
- [ ] **Network ACLs** — I can explain it from first principles and apply it.
- [ ] **VPC Peering** — I can explain it from first principles and apply it.
- [ ] **Transit Gateway** — I can explain it from first principles and apply it.
- [ ] **Private Endpoints** — I can explain it from first principles and apply it.
- [ ] **PrivateLink** — I can explain it from first principles and apply it.
- [ ] **Cloud VPN** — I can explain it from first principles and apply it.
- [ ] **Dedicated Connectivity** — I can explain it from first principles and apply it.
- [ ] **Hybrid Cloud Networking** — I can explain it from first principles and apply it.
