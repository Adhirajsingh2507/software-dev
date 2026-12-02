# 01 — Requirements and Product Understanding

> **Prerequisites:** none. This is the root of everything else.
> **Connects to:** 02 (edge cases come *from* requirements), 04 (architecture serves requirements), 07 (security requirements), 10 (acceptance criteria become tests), 17 (enterprise NFRs).
>
> **Learning objectives** — after this topic you can:
> 1. Separate functional from non-functional requirements and write each so it is *testable*.
> 2. Extract business rules, roles, workflows, and constraints from a vague feature request.
> 3. Write acceptance criteria that a tester (or a test) can pass/fail without asking you.
> 4. Explain why business rules must live in the backend (and often the database), not only the UI.

---

## Goal

Learn to turn "build me X" into a precise, testable description of **what** the system must do, **how well** it must do it, and **what it must never do** — before writing any code.

## Why it matters (Motivation)

Most expensive bugs are not coding bugs. They are *understanding* bugs: the code does exactly what the developer thought, and the developer thought the wrong thing.

The cost curve is brutal. A misunderstanding caught in a conversation costs five minutes. The same misunderstanding caught after launch costs a migration, a data cleanup, an angry customer, and a week of work. Requirements work is the cheapest place to remove defects.

The problem it solves: **ambiguity**. Natural-language requests ("users can cancel orders") hide dozens of decisions (Which users? Which orders? Until when? What happens to the payment? Who gets notified? Is it reversible?). If you don't make those decisions explicitly, the code makes them implicitly — usually badly.

## Intuition

### Explain like I'm 12
Before you build a treehouse, you ask: how many kids will be in it at once? Does it need a roof? Who's allowed up? What happens if it rains? If you just start nailing boards, you might build something that falls down when five kids climb in — even though every nail is perfect.

### Analogy: the architect and the client
A client tells an architect "I want a house with a big kitchen." A junior architect draws a big kitchen. A senior architect asks: how many people cook at once? Do you entertain? Wheelchair access? Budget? Local building codes? Will you add a floor later? The drawing that comes out of the second conversation is a different house.

### Mental model: three layers
```
  ┌─────────────────────────────────────────────┐
  │ CONSTRAINTS   budget, law, deadlines, infra │  ← the box you must fit in
  │ ┌─────────────────────────────────────────┐ │
  │ │ NON-FUNCTIONAL  how fast/safe/available │ │  ← qualities of the behaviour
  │ │ ┌─────────────────────────────────────┐ │ │
  │ │ │ FUNCTIONAL   what it does           │ │ │  ← behaviour
  │ │ │  + business rules (allowed/forbidden)│ │ │
  │ │ └─────────────────────────────────────┘ │ │
  │ └─────────────────────────────────────────┘ │
  └─────────────────────────────────────────────┘
```

### One memorable example
"Users can transfer money to each other." Sounds complete. Now ask: *can a user transfer to themselves? Negative amounts? More than their balance? To a suspended account? What if the same request arrives twice?* Every one of those questions is a real production incident somewhere. A requirement that doesn't answer them isn't finished.

## Theory

### Core definitions

| Term | Definition | Test of a good one |
|---|---|---|
| **Functional requirement (FR)** | A behaviour the system must perform. | You can write a test that passes or fails. |
| **Non-functional requirement (NFR)** / quality attribute | A measurable quality of behaviour: performance, availability, security, usability, maintainability. | It has a number and a condition ("p95 < 300 ms at 200 RPS"). |
| **Business rule** | A policy of the business that constrains behaviour, independent of software ("refunds only within 30 days"). | It would still be true if the business ran on paper. |
| **Constraint** | A fixed limit on the solution space (must use Postgres; must comply with DPDP; ship by March). | Not negotiable by engineering. |
| **Actor / role** | Someone or something that interacts with the system, with a set of permissions. | Each action maps to ≥1 role. |
| **Workflow** | Ordered steps, including alternative and failure paths. | Has a happy path *and* named unhappy paths. |
| **Acceptance criterion** | Condition that must hold for a feature to be "done". | Binary — no "mostly". |

### The quality attributes (ISO/IEC 25010 vocabulary)
Functional suitability, performance efficiency, compatibility, usability (interaction capability), reliability, security, maintainability, portability (flexibility). You don't need to memorise the standard — you need the habit of asking about each one.

### Making NFRs testable
Bad: "The system should be fast."
Good: "Search returns results with p95 latency ≤ 400 ms for catalogues up to 1 M products at 100 concurrent users."

Bad: "Highly available."
Good: "99.9% monthly availability for checkout (≈ 43 min downtime/month); RPO 5 min; RTO 1 h."

The pattern: **metric + threshold + workload/condition + scope.**

### Writing acceptance criteria — Given/When/Then
```
Given an order in status PAID placed less than 30 days ago
When the customer requests cancellation
Then the order moves to CANCELLATION_REQUESTED
And a refund job is enqueued exactly once
And the customer receives a confirmation email
```
Each line is checkable. This format (from BDD) maps 1:1 onto an integration test.

### Where business rules must live
```
 Frontend   → UX convenience (instant feedback). Can be bypassed with curl.
 Backend    → enforcement. The source of truth for "allowed?".
 Database   → last line of defence for invariants (UNIQUE, CHECK, FK, NOT NULL).
```
Rule of thumb: if violating a rule corrupts data or loses money, enforce it in the backend **and** encode it as a DB constraint where possible. Frontend validation is a courtesy, never a guarantee.

### The per-feature questions (from the framework)
For every feature, write down: expected workflow · alternative workflows · invalid operations · permissions · failure conditions · recovery procedures · audit requirements.

## Example

Request from product: *"Let shop admins issue discount codes."*

Unpacked:

- **FRs:** create code (percentage or fixed), set expiry, set max uses, deactivate code, apply code at checkout.
- **Business rules:** a code can't make an order total negative; only one code per order; expired/deactivated codes rejected; max-uses is global, not per user (→ *ask!*).
- **Roles:** `ADMIN` creates/deactivates; `CUSTOMER` applies; `SUPPORT` views only.
- **Workflows:** happy path (apply valid code) · alternative (code already applied → replace?) · invalid (expired, exhausted, wrong tenant).
- **Failure conditions:** two customers use the last remaining use at the same instant (→ topic 08).
- **NFRs:** applying a code adds ≤ 50 ms to checkout; codes are case-insensitive.
- **Audit:** who created/deactivated each code and when.
- **Acceptance criterion example:** "Given a code with max_uses=1 and used=0, when two checkouts apply it concurrently, then exactly one succeeds."

Notice how many design decisions came out of one sentence — and that the last one is a concurrency requirement nobody said out loud.

## Implementation

Requirements aren't code, but they should produce **artifacts** that drive code. A lightweight, production-realistic template (one per feature, kept in the repo next to the code, e.g. `docs/features/discount-codes.md`):

```markdown
# Feature: Discount codes
## Problem / why
## Actors & permissions          (table: role × action → allowed?)
## Functional requirements       (FR-1, FR-2… numbered so tests can reference them)
## Business rules                (BR-1… each with "enforced in: backend / DB")
## Non-functional requirements   (metric + threshold + condition)
## Workflows                     (happy, alternative, invalid, failure, recovery)
## Acceptance criteria           (Given/When/Then)
## Out of scope                  (just as important — prevents creep)
## Open questions                (owner + date)
```

Then **trace** them into code:

```ts
// BR-2: a code may not make the total negative — enforced in domain logic…
export function applyDiscount(totalPaise: number, code: Discount): number {
  const discounted =
    code.kind === "PERCENT"
      ? totalPaise - Math.floor((totalPaise * code.value) / 100)
      : totalPaise - code.value;
  return Math.max(0, discounted);
}
```
```sql
-- …and as a DB invariant, so no code path can bypass it
ALTER TABLE orders ADD CONSTRAINT total_non_negative CHECK (total_paise >= 0);
ALTER TABLE discount_codes ADD CONSTRAINT uses_within_limit CHECK (used <= max_uses);
```
```ts
// Acceptance criterion → test name. The requirement ID is the link.
it("AC-3: concurrent use of a single-use code — exactly one succeeds", async () => { /* … */ });
```

## Common mistakes (where beginners get confused)

1. **Treating the request as the requirement.** "Add a cancel button" is a solution; the requirement is "customers can undo an order before it ships". Ask *why* until you hit a business goal.
2. **NFRs with no numbers.** "Fast", "secure", "scalable" can't be tested, so they're never met — or are over-engineered.
3. **Only the happy path.** Beginners describe what happens when everything works. Seniors spend most time on the alternative and failure paths.
4. **Rules only in the frontend.** A disabled button is not authorization. Anyone with devtools or curl bypasses it.
5. **Confusing business rules with implementation.** "Store a `cancelled` boolean" is an implementation; "orders can't be cancelled after shipping" is the rule. Rules survive rewrites; implementations don't.
6. **Not writing down "out of scope".** Unwritten scope boundaries are where projects bloat.
7. **Assuming roles are static.** Roles change mid-session (see topic 07); requirements should say what happens then.

## Performance considerations

Requirements *are* where performance is decided. Nearly every performance decision later (caching, indexes, async processing, scaling) is justified or refuted by an NFR. Without "p95 < 300 ms at 200 RPS", you can't tell whether you need a cache or are wasting time building one. Also capture **data volume growth** ("10k orders/day, retained 7 years") — that decides partitioning and archival (topic 05) years before it hurts.

## Real-world applications

- **Your projects:** TerraSight's *frozen API contract* (your TerraSight project notes) is a requirements artifact — it let frontend and backend build in parallel because the contract was decided first. Your brain-tumor-scan notes (your brain-tumor-scan project notes) found a *dataset mismatch* during planning — a requirements failure caught cheaply, before training.
- Payments companies write rules like "refund ≤ captured amount" as both code and DB constraints.
- Regulated domains (health, finance) require traceability: every requirement → design → test → release. Your FR/BR numbering is a light version.

## Interview insight

Interviewers in system-design rounds deliberately give vague prompts ("design a URL shortener"). The first 5 minutes are graded on **requirement gathering**: functional scope, scale estimates (reads/writes per second, data size), NFRs (latency, availability, consistency), and explicit out-of-scope. Candidates who jump to drawing boxes lose points even if their boxes are good.

Typical questions:
- "What questions would you ask before building feature X?"
- "How do you make 'the system should be reliable' testable?"
- "A PM and a security lead disagree on a requirement. What do you do?"

## Research insight

- **Brooks, "No Silver Bullet" (1987)** — argues the *essential* difficulty of software is specifying what to build, not building it. Read it; it's short.
- **Nuseibeh & Easterbrook, "Requirements Engineering: A Roadmap" (ICSE 2000)** — overview of the RE field and its open problems.
- **Parnas & Clements, "A Rational Design Process: How and Why to Fake It" (1986)** — why requirements documents are worth writing even though real processes are messy.
- **Open problems:** keeping requirements and code in sync over years (traceability decay); specifying behaviour of ML/LLM components whose output isn't deterministic (connects to your "models advise, code decides" pattern); eliciting NFRs from non-technical stakeholders.

## Summary

- Requirements = **what** (functional) + **how well** (non-functional, with numbers) + **what's forbidden** (business rules) + **the box** (constraints).
- Every feature needs: workflows (happy/alternative/invalid/failure/recovery), permissions, audit needs, acceptance criteria.
- Rules that protect data or money are enforced in the backend and, where possible, the database.
- A good requirement is *testable*. If you can't write the test, you don't understand the requirement yet.

## Quiz

Attempt each before opening the hint. Bring your answers to a session — I'll probe them before saying whether they're right.

1. Classify: (a) "Users can export invoices as PDF", (b) "Export completes within 10 s for 1,000 invoices", (c) "Invoices can't be edited after being sent", (d) "Must run on our existing AWS account".
   <details><summary>Hint</summary>Four items, four different categories from the Theory table.</details>
2. Rewrite "The app must be secure" as two testable NFRs.
   <details><summary>Hint</summary>Pick concrete threats (e.g. brute force, data in transit) and attach a measurable control.</details>
3. Why is a frontend-only check for "max 5 items per order" insufficient? What's the minimum fix, and what's the strongest?
   <details><summary>Hint</summary>Who else can call your API besides your frontend? Which layer can't be bypassed by any code path?</details>
4. Write Given/When/Then for: "a password reset link can only be used once".
   <details><summary>Hint</summary>Your Given needs a link that has *already* been used.</details>
5. What's the difference between a business rule and a constraint? Give one of each for a food-delivery app.
   <details><summary>Hint</summary>One comes from how the business operates; the other limits *how* you may build it.</details>

## Challenge

Pick **one feature from one of your own projects** (suggestion: Sajawat checkout, or aiagent order creation). Write the full feature template from the Implementation section — including at least 3 alternative/failure workflows, 2 numeric NFRs, a role × action table, and 5 Given/When/Then acceptance criteria. Then find **one acceptance criterion your current code would fail**. Bring the document for review.

## Explain it back (Feynman check)

In your own words, without looking: explain to a non-programmer why "add a cancel button" is not a requirement, and what the actual requirement might be. Then explain why the cancellation rule must be enforced on the server.

## Mastery checklist

- [ ] I can classify any statement as FR / NFR / business rule / constraint.
- [ ] I can turn a vague quality ("fast", "reliable") into a metric + threshold + condition.
- [ ] I write alternative and failure workflows by default, not on request.
- [ ] I can write Given/When/Then criteria that map directly to tests.
- [ ] I can explain where each rule is enforced (UI / backend / DB) and why.
- [ ] I've completed the challenge on a real feature of my own.
