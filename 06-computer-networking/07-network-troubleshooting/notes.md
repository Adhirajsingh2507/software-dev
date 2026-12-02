# 06.07 — Network Troubleshooting

> **Domain:** [06 — Computer Networking](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 🔗 Certification-track depth (Fundamentals → Network+ → CCNA → CCNP → CCIE, with CML/GNS3 labs): [ccnp enterprise networking](../../../ccnp%20enterprise%20networking/README.md)

## Learning objectives
- Diagnose network problems systematically, bottom-up or top-down, with evidence.

## Topic map

| Topic | What you must understand |
|---|---|
| **ping** | Reachability and RTT; what a lack of reply does and doesn't prove. |
| **traceroute** | TTL expiry hop by hop; UDP vs ICMP vs TCP modes; mtr. |
| **nslookup / dig** | Querying resolvers directly; `+trace`, `+short`, checking specific record types. |
| **netstat / ss** | Listening sockets, connection states, owning processes (`ss -tulpn`). |
| **tcpdump** | Capture filters (BPF), writing pcaps, reading flags. |
| **Wireshark** | Display filters, following TCP streams, expert info, TLS decryption with key logs. |
| **Packet Analysis** | Spotting retransmissions, resets, zero windows, and MTU problems in captures. |
| **Network Performance Analysis** | iperf3, latency vs throughput testing, loss measurement, bufferbloat. |

## Practice
- Break things on purpose in a lab (wrong gateway, DNS down, MTU mismatch, firewall drop) and diagnose each with only these tools.

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. `ping` works but `curl https://…` hangs after the TLS ClientHello. What's a likely cause?
2. What does a burst of TCP RST packets in a capture tell you?
3. How do you find which process is listening on port 5432?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **ping** — I can explain it from first principles and apply it.
- [ ] **traceroute** — I can explain it from first principles and apply it.
- [ ] **nslookup / dig** — I can explain it from first principles and apply it.
- [ ] **netstat / ss** — I can explain it from first principles and apply it.
- [ ] **tcpdump** — I can explain it from first principles and apply it.
- [ ] **Wireshark** — I can explain it from first principles and apply it.
- [ ] **Packet Analysis** — I can explain it from first principles and apply it.
- [ ] **Network Performance Analysis** — I can explain it from first principles and apply it.
