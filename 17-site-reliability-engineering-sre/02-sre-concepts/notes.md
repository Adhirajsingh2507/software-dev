# 17.02 — SRE Concepts

> **Domain:** [17 — Site Reliability Engineering (SRE)](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 📘 **Full deep dive already written:** [T12 — SLIs, SLOs, burn-rate alerts](../deep-dives/T12-logging-monitoring-and-observability.md)

## Learning objectives
- Run a service against explicit reliability targets.

## Topic map

| Topic | What you must understand |
|---|---|
| **SLIs** | Good events / valid events, measured from the user's view. |
| **SLOs** | Targets over a window (e.g. 99.5% over 28 days). |
| **SLAs** | Contracts with penalties; set looser than SLOs. |
| **Error Budgets** | Allowed unreliability; a policy for when it's spent. |
| **Toil Reduction** | Manual, repetitive, automatable work; cap it (~50%) and automate. |
| **Capacity Planning** | Forecast demand; provision with headroom. |
| **Reliability Reviews** | Production readiness reviews before launch. |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why should an SLA be looser than the internal SLO?
2. What happens to feature work when the error budget is exhausted?

## Resources
- *Site Reliability Engineering* and *The Site Reliability Workbook* (Google, free online).

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **SLIs** — I can explain it from first principles and apply it.
- [ ] **SLOs** — I can explain it from first principles and apply it.
- [ ] **SLAs** — I can explain it from first principles and apply it.
- [ ] **Error Budgets** — I can explain it from first principles and apply it.
- [ ] **Toil Reduction** — I can explain it from first principles and apply it.
- [ ] **Capacity Planning** — I can explain it from first principles and apply it.
- [ ] **Reliability Reviews** — I can explain it from first principles and apply it.
