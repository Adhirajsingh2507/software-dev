# 19 — What a Senior Developer Does Before Shipping a Feature

> **Prerequisites:** a working grasp of 01–18 — this topic sequences them into one workflow.
> **Connects to:** 18 (the checklist used in step 5–6), 13 (step 8), 12 (steps 7 and 9).
>
> **Learning objectives** — after this topic you can:
> 1. Execute the nine-step feature lifecycle end to end, knowing the output of each step.
> 2. Scale the process to the feature's risk (not every change needs every artefact).
> 3. Write a lightweight design doc, threat model, rollout plan, and rollback plan.
> 4. Run a blameless postmortem and feed its findings back into steps 1–8.

---

## Goal

Turn the 18 topics into **one repeatable workflow** that takes a feature from vague request to safely operating in production — and improves the next feature through what you learn.

## Why it matters (Motivation)

Knowing about idempotency, threat modelling, and canary deploys is not enough; seniors **apply them at the right moment, automatically**. Most production incidents aren't caused by unknown techniques — they're caused by skipping a step: no threat model, no failure design, no alert, no rollback plan. A workflow makes the right thing the default.

## Intuition

### Explain like I'm 12
Building a feature is like cooking a big dinner for guests. You find out who's coming and what they can't eat (requirements), plan the menu (design), check for allergies (threat model), cook (implement), plan what to do if something burns (failure design), taste everything (test), keep an eye on the oven (instrument), serve one dish first to see if people like it (canary), and afterwards note what to do better next time (operate and improve).

### Analogy: an airline's flight lifecycle
Flight planning (route, fuel, weather) → pre-flight checks → takeoff in stages → continuous instrument monitoring → landing → post-flight maintenance log feeding the next flight's checks. No step is optional for a commercial flight; a paper plane skips most of them. Your job is knowing which one you're flying.

### Mental model: the loop
```
  1 Understand ─► 2 Design ─► 3 Threat-model ─► 4 Implement ─► 5 Design failure
        ▲                                                         │
        │                                                         ▼
  9 Operate & improve ◄── 8 Review & deploy safely ◄── 7 Instrument ◄── 6 Test normal + abnormal
        │
        └── incidents, metrics, user feedback flow back into step 1 of the next feature
```
Steps 3 and 5 are what most juniors skip. Step 9 is what makes the loop *learn*.

### One memorable example
A team ships "bulk discount import" (CSV upload). They skipped step 3 and step 5. A customer uploaded a 400 MB file with 2 M rows. The request ran inside one transaction for 9 minutes, held locks on `products`, exhausted the connection pool, and took down the storefront. A 15-minute threat-model/failure-design session would have produced: size limit, async job (topic 16), batched commits, per-tenant concurrency limit — all cheap at design time.

## Theory

### The nine steps — inputs, activities, outputs

| # | Step | Key activities | Output artefact | Topics |
|---|---|---|---|---|
| 1 | **Understand the requirement** | Business rules, roles, workflows (incl. failure/alternative), NFRs with numbers, acceptance criteria, out-of-scope | Feature brief (topic 01 template) | 01 |
| 2 | **Design the system** | Data model + constraints, API contract, module boundaries, sync vs async, integrations | Design doc / OpenAPI / DDL; ADR for significant decisions | 04, 05, 06, 16, 17 |
| 3 | **Threat-model** | Sensitive data, trust boundaries, STRIDE, abuse cases (scraping, enumeration, fraud), authz matrix | Threat table + authz matrix | 07, 14 |
| 4 | **Implement business logic** | Keep validation, domain rules, persistence, integrations separated; pure domain functions | Code with clear layers | 04, 15 |
| 5 | **Design failure behaviour** | Error codes/statuses, timeouts, retries, idempotency, transaction boundaries, compensation, degradation | Error catalogue; filled checklist (topic 18) | 03, 08, 09, 18 |
| 6 | **Test normal + abnormal paths** | Unit, integration, concurrency, authz per role, failure injection, boundary values, regression | Test suite tied to acceptance criteria | 02, 10 |
| 7 | **Instrument** | Logs with context, RED metrics, business metric, traces/spans, alerts + runbook | Dashboard + alert + runbook | 12 |
| 8 | **Review & deploy safely** | Code review, migration review (expand/contract), staging validation, flag/canary, rollback plan | Approved PR; rollout & rollback plan | 13, 15 |
| 9 | **Operate & improve** | Watch metrics post-release, close the flag, handle incidents, blameless postmortems, update checklists | Postmortem; checklist/test updates | 12, 18 |

### Proportionality — scale by risk
| Change | Steps emphasised |
|---|---|
| Copy/UI tweak | 4, 6 (light), 8 |
| New CRUD screen, internal | 1, 2, 4, 6, 8 |
| Anything touching money, auth, PII, migrations, external integrations, or irreversible actions | **All nine, fully** |

### Design doc (lightweight, 1–3 pages)
Context & goals · non-goals · proposed design (data, API, flow diagram) · alternatives considered · failure modes & mitigations · security & privacy · observability · rollout & rollback · open questions.

### Rollout & rollback plan
- How does it reach users? (flag → internal → % → all)
- What signals say "stop"? (specific metrics + thresholds)
- How to roll back? (flag off / previous image) — and what *can't* be rolled back (data migrations, emails sent, money moved) and how you'll handle those (roll forward, compensation).

### Blameless postmortems
Focus on **how the system allowed** the failure, not who made the mistake. Timeline, impact, root causes (usually several contributing factors), what went well, action items with owners. Blame causes people to hide information; blamelessness surfaces it.

## Example

Feature: **"Gift cards"** for Sajawat — compressed walkthrough.

1. **Understand:** buy, send by email, redeem at checkout, partial redemption, balance, expiry (check consumer-protection rules), non-refundable; NFR: redeem adds ≤ 50 ms; AC: "Concurrent redemptions never exceed balance".
2. **Design:** `gift_cards(id, code_hash, tenant_id, balance_paise CHECK ≥ 0, expires_at)`, `gift_card_ledger` (append-only transactions); `POST /gift-cards/redeem` with idempotency key; email via outbox job.
3. **Threat-model:** code guessing (→ long random codes, store hash, rate-limit redemption attempts per account/IP); enumeration via error messages (→ generic error); ACIDRain-style parallel redemption (→ atomic conditional update); insider issuing free cards (→ audit log, approval above threshold).
4. **Implement:** pure `computeRedemption(balance, orderTotal)`; repository does `UPDATE … SET balance = balance - $x WHERE id=$1 AND balance >= $x`.
5. **Failure design:** payment fails after gift-card portion applied → compensation re-credits via ledger; email provider down → retried job; ambiguous checkout → idempotent replay.
6. **Test:** boundary balances; 50 parallel redemptions; expired card; wrong tenant; brute-force rate limit; compensation path.
7. **Instrument:** `giftcard_redemptions_total{result}`, failed-attempt rate alert (fraud signal), ledger-vs-balance reconciliation job with alert on mismatch.
8. **Deploy:** expand migration; flag `gift-cards` → staff → 10% → all; rollback = flag off (issued cards stay valid — documented).
9. **Operate:** week-1 review of fraud metrics; postmortem template ready; add "brute-forceable codes" to the checklist under 1.5 if it caught something.

## Implementation

Commit this as `docs/templates/` in your projects:

**`feature-brief.md`** → topic 01 template.
**`design-doc.md`:**
```markdown
# <Feature> — Design
## Context & goals          ## Non-goals
## Design: data model / API / flow (diagram)
## Alternatives considered (and why rejected)
## Failure modes & mitigations   (link filled feature-review-checklist)
## Security & privacy             (threat table, authz matrix, PII touched)
## Observability                  (metrics, logs, alerts, dashboard link)
## Rollout & rollback             (flag, stages, stop signals, irreversible parts)
## Open questions
```
**`postmortem.md`:**
```markdown
# Incident <date> — <title>     Severity: __   Duration: __   Impact: __
## Summary (3 sentences)
## Timeline (UTC)                 detection → mitigation → resolution
## Contributing factors           (systems & conditions, not people)
## What went well / what was lucky
## Action items                   (owner, due date, ticket) — incl. checklist & test updates
```

## Common mistakes (where beginners get confused)

1. **Jumping to step 4.** Code first, think later → rework.
2. **Skipping steps 3 and 5** — the highest-leverage, cheapest steps.
3. **Treating "merged" as "done".** Done = operating correctly in production with monitoring (steps 7–9).
4. **Same heavyweight process for every change** → process fatigue and shortcuts on the changes that matter.
5. **Rollback plans that ignore irreversible effects** (sent emails, moved money, destructive migrations).
6. **Postmortems that assign blame** or produce no action items — or action items nobody tracks.
7. **Design docs nobody reviews** — the doc's value is the discussion it forces.

## Performance considerations

Of the *process*: steps 1–3 and 5 typically take a small fraction of the time of implementation, yet prevent the most expensive rework and incidents. Optimise for **lead time to safe production**, not time-to-merge. Templates and checklists shrink the process overhead; proportionality keeps it from slowing low-risk work.

## Real-world applications

- **Your projects:** TerraSight's contract-first approach is step 2 done well (your TerraSight project notes); Sajawat's unrun CD pipeline is a step-8 gap (your Sajawat project notes); brain-tumor-scan caught its dataset mismatch at step 1, the cheapest possible place (your brain-tumor-scan project notes).
- Google's design-doc culture and Production Readiness Reviews; Amazon's "working backwards" press-release/FAQ docs (step 1); blameless postmortems from SRE practice.

## Interview insight

Behavioural and senior rounds: "Walk me through how you take a feature from idea to production", "Tell me about an incident you handled", "How do you decide how much process a change needs?", "How do you roll back a release that included a migration?". Answer with the nine steps and a concrete story — ideally one of your own projects — including what you'd do differently.

## Research insight

- **Google SRE book**, chapters on postmortem culture and launch coordination engineering (Production Readiness Reviews).
- **Allspaw, "Blameless PostMortems and a Just Culture" (Etsy, 2012)**; **Dekker, *The Field Guide to Understanding 'Human Error'*** — why blame impedes learning.
- **Forsgren et al., *Accelerate*** — evidence that small batches and fast feedback improve stability.
- **Open problems:** measuring the ROI of design reviews and threat modelling; automating parts of production readiness (generated checklists, policy-as-code gates).

## Summary

- Nine steps: understand → design → threat-model → implement → design failure → test → instrument → deploy safely → operate & improve.
- Each step has an artefact; the artefacts are lightweight templates.
- Scale by risk; money/auth/PII/migrations/integrations get the full loop.
- "Done" means operating well in production, observed, with a rollback plan.
- Blameless postmortems close the loop into checklists and tests.

## Quiz

1. Which two steps are most commonly skipped, and why are they the highest leverage?
   <details><summary>Hint</summary>Both are *thinking* steps before/around code.</details>
2. In the bulk-CSV-import incident, which step would have prevented it, and with which specific mitigations?
   <details><summary>Hint</summary>Steps 3 and 5; topics 09, 11, 16.</details>
3. Name three effects of a release that a rollback can't undo, and how you'd plan for each.
   <details><summary>Hint</summary>Emails, money, schema.</details>
4. What makes a postmortem "blameless", and why does it produce better outcomes?
   <details><summary>Hint</summary>What do people do when they expect to be blamed?</details>
5. Which steps would you do for a button colour change? For a change to how refunds are calculated?
   <details><summary>Hint</summary>Proportionality table.</details>

## Challenge

Run the **full nine-step workflow on one real feature** in a project of yours (suggestion: "order cancellation with refund" in Sajawat). Produce every artefact: feature brief, design doc, threat table, filled checklist (topic 18), tests, dashboard/alert/runbook, rollout & rollback plan. Ship it behind a flag (even if only to a staging environment). After one week, write a short "post-launch review" in postmortem format even if nothing went wrong. Bring the whole bundle — this is the capstone for topics 01–18.

## Explain it back (Feynman check)

Explain the dinner-party version of the nine steps to a 12-year-old. Then, for an interviewer, describe a feature you built and map what you actually did onto the nine steps — honestly naming which steps you skipped and what it cost (or could have).

## Mastery checklist

- [ ] I can list the nine steps and each one's output from memory.
- [ ] I scale process depth by risk.
- [ ] I write lightweight design docs with failure modes, security, observability, rollout and rollback.
- [ ] I plan for irreversible effects before release.
- [ ] I can run a blameless postmortem with tracked action items.
- [ ] I've completed the capstone challenge on a real feature.
