# 06.05 — Application Layer Protocols

> **Domain:** [06 — Computer Networking](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 🔗 Certification-track depth (Fundamentals → Network+ → CCNA → CCNP → CCIE, with CML/GNS3 labs): [ccnp enterprise networking](../../../ccnp%20enterprise%20networking/README.md)

## Learning objectives
- Know what each protocol is for, how it works on the wire, and its security posture.

## Topic map

| Topic | What you must understand |
|---|---|
| **HTTP / HTTPS** | Request/response, methods, status codes, HTTP/1.1 vs /2 (multiplexing) vs /3 (QUIC). |
| **DNS** | Recursive vs authoritative, record types (A, AAAA, CNAME, MX, TXT, NS), TTLs, caching, DNSSEC, DoH/DoT. |
| **DHCP** | DORA, leases, relay agents, options; rogue DHCP. |
| **FTP / SFTP** | Active vs passive FTP and why it's insecure; SFTP runs over SSH. |
| **SSH** | Key exchange, host keys, user auth, tunnels and port forwarding. |
| **SMTP / IMAP** | Mail transfer vs retrieval; SPF, DKIM, DMARC. |
| **SNMP** | Polling and traps, MIBs/OIDs; v2c community strings vs v3 authentication and encryption. |
| **NTP** | Clock synchronisation, strata; why logs, TLS, and Kerberos depend on accurate time. |
| **WebSocket** | HTTP upgrade, full-duplex messaging, scaling challenges. |
| **MQTT** | Lightweight pub/sub for IoT, QoS levels, brokers. |
| **gRPC** | HTTP/2 + Protocol Buffers, streaming, deadlines. |

## Practice
- Trace a full DNS resolution with `dig +trace` and explain each step.
- Send an email by hand over `openssl s_client` to an SMTP server you control.

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why can a DNS change take hours to reach everyone?
2. What problem does HTTP/2 multiplexing solve, and what problem does it leave that HTTP/3 fixes?
3. Why should SNMPv2c never be exposed to an untrusted network?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **HTTP / HTTPS** — I can explain it from first principles and apply it.
- [ ] **DNS** — I can explain it from first principles and apply it.
- [ ] **DHCP** — I can explain it from first principles and apply it.
- [ ] **FTP / SFTP** — I can explain it from first principles and apply it.
- [ ] **SSH** — I can explain it from first principles and apply it.
- [ ] **SMTP / IMAP** — I can explain it from first principles and apply it.
- [ ] **SNMP** — I can explain it from first principles and apply it.
- [ ] **NTP** — I can explain it from first principles and apply it.
- [ ] **WebSocket** — I can explain it from first principles and apply it.
- [ ] **MQTT** — I can explain it from first principles and apply it.
- [ ] **gRPC** — I can explain it from first principles and apply it.
