# 13.03 — Web Application Security

> **Domain:** [13 — Cybersecurity and Application Security](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 📘 **Full deep dive already written:** [T07 — OWASP vulnerability table](../deep-dives/T07-security-engineering.md)

## Learning objectives
- Find and fix the OWASP-class vulnerabilities in your own code.

## Topic map

| Topic | What you must understand |
|---|---|
| **SQL Injection** | Parameterised queries; ORMs with raw-query escape hatches. |
| **NoSQL Injection** | Operator injection (`{"$ne": null}`); strict type validation. |
| **XSS** | Reflected, stored, DOM-based; output encoding; CSP. |
| **CSRF** | Cross-site forged requests with cookies; SameSite, tokens, Origin checks. |
| **SSRF** | Server fetching attacker URLs; metadata endpoints; egress allow-lists. |
| **IDOR / BOLA** | Missing object-level authorisation — the top API vulnerability. |
| **Broken Authentication** | Weak sessions, credential stuffing, missing MFA, insecure reset flows. |
| **Broken Access Control** | Missing function-level checks, privilege escalation, mass assignment. |
| **Path Traversal** | `../` in file paths; server-generated names (track_project bug). |
| **Command Injection** | Shelling out with user input; use `execFile` with argument arrays. |
| **Insecure Deserialization** | Untrusted data into deserialisers that execute code (Java, Python `pickle`). |

## Practice
- Complete PortSwigger Web Security Academy labs for SQLi, XSS, CSRF, SSRF, and access control.
- Fix track_project's path traversal and hardcoded JWT secret (see the T07 challenge).

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why doesn't HTTPS prevent XSS?
2. Why is `pickle.loads` on user input remote code execution?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **SQL Injection** — I can explain it from first principles and apply it.
- [ ] **NoSQL Injection** — I can explain it from first principles and apply it.
- [ ] **XSS** — I can explain it from first principles and apply it.
- [ ] **CSRF** — I can explain it from first principles and apply it.
- [ ] **SSRF** — I can explain it from first principles and apply it.
- [ ] **IDOR / BOLA** — I can explain it from first principles and apply it.
- [ ] **Broken Authentication** — I can explain it from first principles and apply it.
- [ ] **Broken Access Control** — I can explain it from first principles and apply it.
- [ ] **Path Traversal** — I can explain it from first principles and apply it.
- [ ] **Command Injection** — I can explain it from first principles and apply it.
- [ ] **Insecure Deserialization** — I can explain it from first principles and apply it.
