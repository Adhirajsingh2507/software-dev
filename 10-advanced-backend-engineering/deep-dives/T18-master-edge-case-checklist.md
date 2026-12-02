# 18 — The Master Edge-Case Checklist

> **Prerequisites:** 02 (edge cases) — and ideally 03, 05–09, 16, which supply the *answers* to each checklist item.
> **Companion file:** [`feature-review-checklist.md`](./T18-feature-review-checklist.md) — copy it per feature.
>
> **Learning objectives** — after this topic you can:
> 1. Run a structured 30-item failure-mode review on any feature.
> 2. Explain *why* checklists work and how to keep them from becoming box-ticking.
> 3. For each item, name which topic provides the technique to handle it.
> 4. Turn checklist findings into tests, constraints, and runbooks.

---

## Goal

Make thorough failure-mode thinking **repeatable and cheap**: a short, structured review you run on every feature, which reliably surfaces the edge cases that cause production incidents.

## Why it matters (Motivation)

Experts forget things — not from ignorance but from load, time pressure, and familiarity. Aviation and surgery adopted checklists because experienced professionals kept missing simple, known steps. Software is the same: every senior engineer *knows* about duplicate requests and cross-tenant access, yet incidents keep coming from exactly those.

A checklist turns "I hope I thought of everything" into "I systematically considered the categories where failures come from".

## Intuition

### Explain like I'm 12
Before a long trip, you use a packing list. You're not bad at packing — but without a list, you *always* forget the toothbrush. The list doesn't pack for you; it makes you think about each thing once.

### Analogy: a pilot's pre-flight checklist
Pilots with 20,000 hours still read the checklist aloud: flaps, fuel, trim. Not because they don't know — because a confident expert in a hurry is exactly who skips a step. The checklist targets **known, recurring, catastrophic-if-missed** items, and it's short enough to actually use.

### Mental model: categories × decided behaviour
```
 For each of 6 categories ──► for each item ──► ask: "Can this happen here?"
                                                    ├─ No  → write why (1 line)
                                                    └─ Yes → decided behaviour + where enforced
                                                               + test that proves it
```
The output of the review is not ticks — it's **decisions, enforcement points, and tests**.

### One memorable example
Reviewing "apply referral credit": item 6.2 *"double submission or repeated click"* → "Can this happen?" Yes. "Decided behaviour?" Credit applied once. "Where enforced?" `UNIQUE (referrer_id, referee_id)` + idempotency key. "Test?" Two parallel requests → one credit. Ten minutes of review; one fraud vector closed.

## Theory

### 1. The six categories (from the framework)

**1. Input and validation** → topic 02, 03, 07
- Missing, null, empty, whitespace-only values
- Incorrect types, formats, unexpected fields
- Minimum, maximum, boundary values
- Unicode, special characters, very large payloads
- Malicious input and malformed requests

**2. Identity and permissions** → topic 07, 17
- Unauthenticated user
- Expired, revoked, or invalid session
- Insufficient role or resource permission
- User or tenant disabled during an operation
- Cross-tenant or cross-user access attempts

**3. Data and transactions** → topic 05, 08
- Record missing or duplicated
- Null, stale, or inconsistent data
- Concurrent create, update, and delete
- Transaction failure, rollback, deadlock
- Migration, backup, and restoration failure

**4. Network and dependencies** → topic 06, 09, 16
- Connection timeout or reset
- Third-party service unavailable
- Slow, malformed, or unexpected response
- Duplicate, delayed, or out-of-order event
- Partial success and ambiguous outcome

**5. Reliability and operations** → topic 09, 12, 13, 16
- Retry exhaustion and retry storms
- Queue backlog and failed worker
- Rate limit and resource exhaustion
- Application restart during processing
- Monitoring, alerting, and recovery validation

**6. Business and user workflows** → topic 01, 08, 17
- Invalid state transition
- Double submission or repeated click
- Cancellation and reversal
- Approval or rejection by another user
- Timezone, currency, locale, and DST differences

### 2. Why checklists work (and fail)
**Work:** they externalise memory, create a shared vocabulary for review, and force explicit "not applicable" decisions.
**Fail:** when they're too long (people skim), too vague ("is it secure?"), disconnected from action (ticks with no tests), or never updated.

Two styles (Gawande): **DO-CONFIRM** (do the work from experience, then pause and confirm with the list) — best for design reviews; **READ-DO** (follow step by step) — best for operational procedures like deploys or restores.

### 3. Keep it alive
After every incident, ask: *"Would a checklist item have caught this?"* If yes and it wasn't on the list → add it. If it was on the list → the review was shallow; examine why. Remove items that never catch anything.

### 4. Proportionality
Not every feature needs a 2-hour review. Scale depth by risk: money, permissions, personal data, irreversible actions, and external integrations get full reviews; a copy change on a settings page gets a 2-minute skim.

## Example

Feature: **"Cancel subscription"** — abbreviated review output:

| Item | Applies? | Decided behaviour | Enforced where | Test |
|---|---|---|---|---|
| 2.4 Tenant disabled mid-operation | Yes | Cancel still allowed (reduces liability) | Policy layer | ✓ |
| 2.5 Cross-user access | Yes | 404 for others' subscriptions | Scoped repo + RLS | ✓ |
| 3.3 Concurrent update (cancel during renewal job) | Yes | State guard: renewal job only acts on `ACTIVE` | `UPDATE … WHERE status='ACTIVE'` | race test ✓ |
| 4.5 Ambiguous outcome (provider cancel timed out) | Yes | Mark `CANCELLATION_PENDING`, reconcile via webhook/poll | Job + webhook | fault-injection ✓ |
| 5.4 Restart during processing | Yes | Provider call is idempotent (key `cancel:{subId}`); job resumable | Job system | kill -9 test ✓ |
| 6.3 Cancellation & reversal | Yes | "Undo" allowed until period end | State machine `CANCEL_SCHEDULED → ACTIVE` | ✓ |
| 6.5 Timezone | Yes | Period end computed in UTC; displayed in user TZ | Domain fn | DST-boundary test ✓ |
| 1.4 Unicode / large payload | N/A | No free-text input (reason dropdown only) | Schema enum | — |

## Implementation

Make the checklist part of the workflow rather than a document nobody opens:

1. **PR template** includes a "Risk review" section linking the checklist for high-risk labels:
   ```markdown
   ## Risk review (required if label: money | auth | pii | migration | integration)
   - [ ] Ran feature-review-checklist.md — link to filled copy:
   - Highest-risk items and their tests:
   ```
2. **Filled checklists live with the feature doc** (`docs/features/<feature>/review.md`) — searchable history of decisions.
3. **Every "Yes" row produces a test** (topic 10) or a documented operational control (alert, runbook).
4. **Post-incident** step in your postmortem template: "Checklist item that would have caught this: ___ (add if missing)".

See the companion [`feature-review-checklist.md`](./T18-feature-review-checklist.md) for the copyable template.

## Common mistakes (where beginners get confused)

1. **Ticking boxes without decisions.** A tick means nothing; the decided behaviour and test are the output.
2. **Marking items N/A without a reason.** Force one line of justification.
3. **Running it after implementation** only — it's most valuable at design time, cheaper to fix then.
4. **One person doing it alone.** A second reviewer catches different things.
5. **Never updating the list** from incidents.
6. **Same depth for every change** — burnout, then nobody uses it.
7. **Confusing the checklist with the solution** — it tells you *what* to think about; topics 02–17 tell you *how* to handle it.

## Performance considerations

The "performance" of a checklist is reviewer time vs incidents prevented. Keep the core list ≤ ~30 items, grouped, scannable in 10–20 minutes for a medium feature. Add domain-specific mini-checklists (payments, file uploads, migrations) rather than growing the master list indefinitely.

## Real-world applications

- **Your projects:** run it retroactively on one feature per project and you'll rediscover your watch-list findings — CORS (2.x), in-process state (5.4), silent failures (5.5), path traversal (1.5), unpaginated queries (1.3/5.3) (your project-notes index).
- WHO's Surgical Safety Checklist reduced complications and deaths in a multi-country study (Haynes et al., NEJM 2009).
- Google's Launch Coordination Engineering and Production Readiness Reviews are checklist-driven (SRE book).

## Interview insight

Interviewers won't ask "recite your checklist", but in design and debugging rounds they probe exactly these categories: "What if it's retried? Two users at once? The dependency is down? The user's role changes mid-session? Different time zone?" Having the six categories internalised lets you **proactively** raise them — a strong senior signal: you surface failure modes before the interviewer has to.

## Research insight

- **Gawande, *The Checklist Manifesto* (2009)** — why experts need checklists; DO-CONFIRM vs READ-DO.
- **Haynes et al., "A Surgical Safety Checklist to Reduce Morbidity and Mortality in a Global Population" (NEJM 2009).**
- **Failure Mode and Effects Analysis (FMEA)** — engineering's formal version: severity × occurrence × detectability.
- **Yuan et al. (OSDI 2014)** — empirical basis for prioritising error-handling and partial-failure items.
- **Open problems:** generating feature-specific checklists automatically (e.g. from code diffs and data models); measuring checklist effectiveness in software teams.

## Summary

- 30 items in 6 categories: input, identity, data, network, operations, workflows.
- Output = decided behaviour + enforcement point + test, not ticks.
- Use DO-CONFIRM at design time; scale depth by risk.
- Embed in PR templates and postmortems; update from incidents.

## Quiz

1. For each of the six categories, name one technique (from topics 02–17) that handles an item in it.
   <details><summary>Hint</summary>e.g. category 4 → idempotency keys (06), timeouts (09)…</details>
2. Why is "N/A" without a reason dangerous?
   <details><summary>Hint</summary>What does a reviewer learn from it?</details>
3. What's the difference between DO-CONFIRM and READ-DO? Which fits a database restore?
   <details><summary>Hint</summary>Procedural, high-stakes, rarely performed.</details>
4. Which items in category 5 would have caught TerraSight's silent mock-in-prod?
   <details><summary>Hint</summary>Monitoring/alerting/recovery validation.</details>
5. How do you prevent the checklist from growing to 200 items?
   <details><summary>Hint</summary>Domain mini-checklists; prune items that never catch anything.</details>

## Challenge

Fill out [`feature-review-checklist.md`](./T18-feature-review-checklist.md) for **Sajawat checkout** (or aiagent order creation) — all 30 items, each with applies/decision/enforcement/test. Identify the **three highest-risk gaps** in the current code, write failing tests for them, then fix one. Bring the filled checklist, tests, and fix.

## Explain it back (Feynman check)

Explain to a 12-year-old why pilots with 20,000 hours still use checklists. Then explain to an interviewer what the *output* of a good checklist review is, and why ticks alone are worthless.

## Mastery checklist

- [ ] I can recall the 6 categories and most of the 30 items from memory.
- [ ] My reviews produce decisions, enforcement points, and tests.
- [ ] I scale review depth by risk.
- [ ] I update the checklist after incidents.
- [ ] I've completed a full review of a real feature.
