# 16.06 — DevSecOps

> **Domain:** [16 — DevOps and CI/CD Engineering](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Automate security checks into every pipeline stage.

## Topic map

| Topic | What you must understand |
|---|---|
| **Secret Scanning** | gitleaks/trufflehog; GitHub push protection. |
| **SAST** | Semgrep/CodeQL on every PR. |
| **DAST** | ZAP against staging. |
| **Container Scanning** | Trivy/Grype on images. |
| **Dependency Scanning** | Dependabot/Renovate + audit. |
| **IaC Scanning** | Checkov/tfsec/KICS. |
| **Signed Artifacts** | cosign/Sigstore; verify at deploy time. |
| **Software Supply Chain Security** | SLSA levels, provenance, pinned actions, SBOMs. |

## Practice
- Add gitleaks, Semgrep, Trivy, and `npm audit` to one of your repos' CI and fix what they find.

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Secret Scanning** — I can explain it from first principles and apply it.
- [ ] **SAST** — I can explain it from first principles and apply it.
- [ ] **DAST** — I can explain it from first principles and apply it.
- [ ] **Container Scanning** — I can explain it from first principles and apply it.
- [ ] **Dependency Scanning** — I can explain it from first principles and apply it.
- [ ] **IaC Scanning** — I can explain it from first principles and apply it.
- [ ] **Signed Artifacts** — I can explain it from first principles and apply it.
- [ ] **Software Supply Chain Security** — I can explain it from first principles and apply it.
