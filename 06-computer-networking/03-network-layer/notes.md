# 06.03 — Network Layer

> **Domain:** [06 — Computer Networking](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 🔗 Certification-track depth (Fundamentals → Network+ → CCNA → CCNP → CCIE, with CML/GNS3 labs): [ccnp enterprise networking](../../../ccnp%20enterprise%20networking/README.md)

## Learning objectives
- Subnet fluently in IPv4 and IPv6 and read any routing table.

## Topic map

| Topic | What you must understand |
|---|---|
| **IPv4** | Header fields, TTL, private ranges (RFC 1918), special addresses. |
| **IPv6** | 128-bit addresses, address types (GUA, ULA, link-local), SLAAC, NDP, no broadcast. |
| **Subnetting** | Masks, network/broadcast addresses, hosts per subnet, VLSM. |
| **CIDR** | Prefix notation, aggregation/summarisation. |
| **Routing Tables** | Longest-prefix match, administrative distance, metrics, default route. |
| **Static Routing** | Next hop vs exit interface; floating static routes. |
| **Dynamic Routing** | Distance-vector vs link-state vs path-vector; convergence. |
| **ICMP** | Echo, unreachable, time exceeded (traceroute), Packet Too Big (PMTUD). |
| **NAT and PAT** | Static, dynamic, overload; why NAT breaks end-to-end connectivity; CGNAT. |
| **MTU and Fragmentation** | Path MTU discovery, black-hole issues when ICMP is blocked, MSS clamping. |

## Practice
- Subnet 10.20.0.0/16 into departments of 500, 200, 60, and 2 hosts with VLSM.
- Run `ip route` on your machine and explain every line.

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. How many usable hosts are in a /27?
2. A router has routes 10.0.0.0/8 and 10.1.0.0/16. Which one carries traffic for 10.1.2.3, and why?
3. Why does blocking all ICMP break some TCP connections?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **IPv4** — I can explain it from first principles and apply it.
- [ ] **IPv6** — I can explain it from first principles and apply it.
- [ ] **Subnetting** — I can explain it from first principles and apply it.
- [ ] **CIDR** — I can explain it from first principles and apply it.
- [ ] **Routing Tables** — I can explain it from first principles and apply it.
- [ ] **Static Routing** — I can explain it from first principles and apply it.
- [ ] **Dynamic Routing** — I can explain it from first principles and apply it.
- [ ] **ICMP** — I can explain it from first principles and apply it.
- [ ] **NAT and PAT** — I can explain it from first principles and apply it.
- [ ] **MTU and Fragmentation** — I can explain it from first principles and apply it.
