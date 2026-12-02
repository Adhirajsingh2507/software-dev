# 06.04 — Transport Layer

> **Domain:** [06 — Computer Networking](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 🔗 Certification-track depth (Fundamentals → Network+ → CCNA → CCNP → CCIE, with CML/GNS3 labs): [ccnp enterprise networking](../../../ccnp%20enterprise%20networking/README.md)

## Learning objectives
- Explain TCP's reliability and congestion behaviour well enough to tune and debug it.

## Topic map

| Topic | What you must understand |
|---|---|
| **TCP** | Reliable, ordered byte stream; sequence/ack numbers; header flags. |
| **UDP** | Datagrams, no handshake, no reliability; DNS, QUIC, streaming, games. |
| **TCP Handshake** | SYN, SYN-ACK, ACK; ISN randomisation; SYN floods and SYN cookies; FIN/RST teardown; TIME_WAIT. |
| **Flow Control** | Receiver window; window scaling; zero-window probes. |
| **Congestion Control** | Slow start, congestion avoidance, fast retransmit/recovery, CUBIC, BBR. |
| **Ports and Sockets** | The 5-tuple, ephemeral ports, port exhaustion. |
| **Retransmissions** | RTO calculation, duplicate ACKs, SACK. |
| **Connection Management** | Keep-alive, connection pooling, half-open connections, Nagle's algorithm and delayed ACK. |

## Practice
- Capture a TCP handshake, transfer, and teardown with tcpdump and annotate every packet.
- Use `tc netem` to add 100 ms latency and 2% loss, then measure the effect on throughput.

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why does TCP need a three-way handshake rather than two?
2. What is TIME_WAIT for, and why can it exhaust ports on a busy client?
3. What's the difference between flow control and congestion control?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **TCP** — I can explain it from first principles and apply it.
- [ ] **UDP** — I can explain it from first principles and apply it.
- [ ] **TCP Handshake** — I can explain it from first principles and apply it.
- [ ] **Flow Control** — I can explain it from first principles and apply it.
- [ ] **Congestion Control** — I can explain it from first principles and apply it.
- [ ] **Ports and Sockets** — I can explain it from first principles and apply it.
- [ ] **Retransmissions** — I can explain it from first principles and apply it.
- [ ] **Connection Management** — I can explain it from first principles and apply it.
