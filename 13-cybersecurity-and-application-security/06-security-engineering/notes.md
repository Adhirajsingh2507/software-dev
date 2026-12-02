# 13.06 — Security Engineering

> **Domain:** [13 — Cybersecurity and Application Security](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 📘 **Full deep dive already written:** [T07 — STRIDE & threat modelling](../deep-dives/T07-security-engineering.md)

## Learning objectives
- Build security into the development lifecycle.

## Topic map

| Topic | What you must understand |
|---|---|
| **Threat Modeling** | What are we building, what can go wrong, what will we do, did we do it well? |
| **STRIDE** | Spoofing, tampering, repudiation, information disclosure, denial of service, elevation of privilege. |
| **Attack Surface Analysis** | Enumerate entry points; reduce them. |
| **Vulnerability Management** | Intake, triage (CVSS + context), SLAs, patching. |
| **Penetration Testing** | Authorised simulated attacks; scoping; rules of engagement. |
| **Security Code Review** | Reviewing for trust boundaries, authz, injection, secrets. |
| **Dependency Scanning** | Known CVEs in dependencies; reachability analysis. |
| **SAST** | Static analysis of source (Semgrep, CodeQL). |
| **DAST** | Dynamic testing of running apps (OWASP ZAP). |
| **SCA** | Software composition analysis: dependencies and licences. |
| **SBOM** | Software bill of materials (CycloneDX, SPDX). |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. What's the difference between SAST, DAST, and SCA?
2. Why does a CVSS score alone not tell you how urgent a fix is?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Threat Modeling** — I can explain it from first principles and apply it.
- [ ] **STRIDE** — I can explain it from first principles and apply it.
- [ ] **Attack Surface Analysis** — I can explain it from first principles and apply it.
- [ ] **Vulnerability Management** — I can explain it from first principles and apply it.
- [ ] **Penetration Testing** — I can explain it from first principles and apply it.
- [ ] **Security Code Review** — I can explain it from first principles and apply it.
- [ ] **Dependency Scanning** — I can explain it from first principles and apply it.
- [ ] **SAST** — I can explain it from first principles and apply it.
- [ ] **DAST** — I can explain it from first principles and apply it.
- [ ] **SCA** — I can explain it from first principles and apply it.
- [ ] **SBOM** — I can explain it from first principles and apply it.
