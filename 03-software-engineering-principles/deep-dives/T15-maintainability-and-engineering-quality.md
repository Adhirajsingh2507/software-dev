# 15 — Maintainability and Engineering Quality

> **Prerequisites:** 04 (architecture principles), 10 (tests enable change).
> **Connects to:** 06 (backward compatibility), 13 (CI enforces quality), 20 (engineering leadership — code review culture).
>
> **Learning objectives** — after this topic you can:
> 1. Explain maintainability in terms of *cost of change* and *cognitive load*.
> 2. Apply naming, organisation, and abstraction guidelines — and recognise over-abstraction.
> 3. Refactor safely in small steps under test.
> 4. Manage technical debt deliberately rather than accidentally.
> 5. Give and receive code reviews that improve both the code and the team.

---

## Goal

Write code that **the next person — including you in six months — can understand, change, and trust**, quickly and safely.

## Why it matters (Motivation)

Code is read far more than it is written. Most of a system's lifetime cost is **maintenance**: fixing bugs, adding features, upgrading dependencies, onboarding people. A system that "works perfectly today" can become nearly impossible to modify within months if every change requires understanding everything.

Lehman's laws of software evolution: a system in use must continually change or become less useful, and as it changes its complexity increases **unless work is done to reduce it**. Maintainability is that work.

## Intuition

### Explain like I'm 12
Imagine a LEGO city where every piece is glued to every other piece. It looks fine, but you can't change the fire station without breaking the school. Good code is LEGO that's *clicked*, not glued — and the pieces are sorted into labelled boxes.

### Analogy: a kitchen
A professional kitchen is organised so any chef can walk in and cook: labelled containers, everything in its place ("mise en place"), knives cleaned after use, recipes written down. A home kitchen where only one person knows where things are works fine — until that person is sick.

### Mental model: complexity = dependencies + obscurity
```
 Cost of a change ≈ (how many places must change)        ← change amplification
                   × (how much must I understand first)   ← cognitive load
                   × (how likely I miss something)        ← unknown unknowns
 Good design reduces all three. (Ousterhout, A Philosophy of Software Design)
```

### One memorable example
`function process(d, f, x)` versus `function applyRefund(order: PaidOrder, amount: Paise, reason: RefundReason)`. The second needs no comments, can't be called with a cancelled order (types), can't mix rupees and paise, and tells a reviewer exactly what's at stake. Names and types are the cheapest documentation that never goes stale.

## Theory

### 1. Naming
- Names reveal **intent**, not implementation: `activeSubscribers` not `list2`; `isEligibleForRefund` not `check`.
- Use the **domain language** (topic 04 — ubiquitous language).
- Units in names or types: `timeoutMs`, `amountPaise`.
- Booleans read as questions: `isActive`, `hasPaid`, `canCancel`.
- Consistency beats cleverness: if it's `fetch` in one module, don't make it `retrieve`/`get`/`load` elsewhere.

### 2. Functions and modules
- Do one thing at one level of abstraction. Long is OK if it reads top-to-bottom as a story; *mixed levels* is the problem.
- **Deep modules** (Ousterhout): small interface hiding lots of complexity (e.g. `fs.readFile`). Avoid **shallow** modules whose interface is as complex as their implementation (pass-through layers).
- Make illegal states unrepresentable with types (discriminated unions).
- Pure functions for business rules → easy to test and reason about.
- Prefer composition over inheritance.

### 3. Abstractions — when they pay
**Good abstraction:** reduces what callers must know; has ≥ 2 real uses or hides a volatile decision (external API, storage).
**Bad abstraction:** premature, speculative ("we might need multiple DBs"), or merges things that merely look alike. *"Duplication is far cheaper than the wrong abstraction"* (Sandi Metz). Rule of three: abstract on the third occurrence, when you see the real pattern.

### 4. Design patterns
Vocabulary, not goals. Useful in TS backends: Strategy (swap algorithms — pricing rules), Adapter (wrap third-party APIs), Factory/composition root (wire dependencies), Repository (data access), Decorator/middleware (cross-cutting concerns), State machine (order lifecycle), Outbox (topic 16). Use a pattern when you have the problem it solves.

### 5. Static typing
TypeScript `strict: true`, `noUncheckedIndexedAccess`, no `any` at boundaries (use `unknown` + validation). Types are machine-checked documentation and make refactors safe.

### 6. Dependency management
Fewer dependencies = less supply-chain risk and upgrade work. Evaluate: maintenance activity, size, transitive deps, license, security history. Keep up to date continuously (Renovate/Dependabot) — small frequent upgrades beat a terrifying yearly one.

### 7. Technical debt
- A **metaphor** (Cunningham, 1992): shipping imperfect code is like borrowing — fine if you pay it back; interest is paid on every future change.
- Fowler's **debt quadrant:** deliberate/inadvertent × prudent/reckless. "We must ship now and deal with consequences" (deliberate-prudent) is fine; "What's layering?" (inadvertent-reckless) is not.
- Manage it: record it (issues, `TODO(owner, ticket)`), pay it down when you touch the area (Boy Scout rule), budget time explicitly, prioritise debt with high interest (code changed often).

### 8. Refactoring
Changing structure **without changing behaviour**, in small verified steps, under tests. Common moves: rename, extract function/module, inline, introduce parameter object, replace conditional with polymorphism/lookup table, split phase. Separate refactor commits from behaviour-change commits — reviewers can verify each.

### 9. Documentation
- **Code** says *how*; **comments** say *why* (constraints, trade-offs, surprising decisions); **docs** say *how to use / how it fits*.
- **README:** what it is, how to run, test, deploy.
- **ADRs** (Architecture Decision Records): context, decision, consequences — the institutional memory of *why*.
- **Runbooks** for operations (topic 12).

### 10. Code review
Purpose: catch defects, share knowledge, keep consistency. Review for correctness, design, tests, security, readability — not personal style (automate style with Prettier/ESLint). Keep PRs small (< ~400 lines changed). Comments: specific, explain *why*, distinguish blocking from nits. Authors: describe the *why*, how it was tested, and risks.

### 11. Backward compatibility
Public interfaces (APIs, events, library exports, DB schemas others read) change via additive changes and deprecation cycles (topic 06), not breaking edits.

## Example

Before:

```ts
export async function handle(req: any) {
  const o = await db.query(`SELECT * FROM orders WHERE id='${req.params.id}'`);
  if (o.rows[0].s == 2 || o.rows[0].s == 3) {
    if (Date.now() - new Date(o.rows[0].c).getTime() < 2592000000) {
      // refund
      await fetch("https://api.razorpay.com/v1/payments/" + o.rows[0].p + "/refund", { method: "POST" });
      await db.query(`UPDATE orders SET s=5 WHERE id='${req.params.id}'`);
      return { ok: true };
    }
  }
  return { ok: false };
}
```
Problems: SQL injection, magic numbers, cryptic names, mixed levels (HTTP, SQL, business rule, vendor API), no idempotency, no tenant check, no error handling, untestable.

After (same behaviour, intent visible):

```ts
const REFUND_WINDOW_MS = 30 * 24 * 60 * 60 * 1000;
const REFUNDABLE = new Set<OrderStatus>(["PAID", "SHIPPED"]);

export function isRefundable(order: Order, now: Date): boolean {          // pure business rule
  return REFUNDABLE.has(order.status) && now.getTime() - order.createdAt.getTime() < REFUND_WINDOW_MS;
}

export function makeRefundService(deps: { orders: OrderRepo; payments: PaymentProvider; clock: Clock }) {
  return {
    async refund(ctx: RequestContext, orderId: string) {
      const order = await deps.orders.getForTenant(ctx.tenantId, orderId);  // scoped, parameterised
      if (!isRefundable(order, deps.clock.now())) throw new ConflictError("ORDER_NOT_REFUNDABLE");
      await deps.payments.refund({ paymentRef: order.paymentRef, idempotencyKey: `refund:${order.id}` });
      await deps.orders.transition(order.id, { from: order.status, to: "REFUNDED" });
    },
  };
}
```

## Implementation

Tooling that enforces quality automatically (so reviews focus on design):

```jsonc
// tsconfig.json (excerpt)
{ "compilerOptions": {
    "strict": true, "noUncheckedIndexedAccess": true, "noImplicitOverride": true,
    "noFallthroughCasesInSwitch": true, "exactOptionalPropertyTypes": true } }
```

```js
// eslint.config.js (excerpt)
export default [
  { rules: {
      "@typescript-eslint/no-explicit-any": "error",
      "@typescript-eslint/no-floating-promises": "error",     // un-awaited promises = silent failures
      "no-restricted-imports": ["error", { patterns: ["**/modules/*/!(index)"] }], // module boundaries
      "complexity": ["warn", 12],
  } },
];
```

ADR template (`docs/adr/0007-use-outbox-for-events.md`):

```markdown
# 7. Use transactional outbox for domain events
Status: Accepted (2026-12-01)
## Context      — what forces are at play; what problem
## Decision     — what we chose
## Alternatives — what we rejected and why
## Consequences — trade-offs we accept; follow-ups
```

PR description template:

```markdown
## Why
## What changed
## How I tested it (incl. failure paths)
## Risks / rollout / rollback
## Screenshots / logs (if relevant)
```

## Common mistakes (where beginners get confused)

1. **Clever code** — one-liners nobody can debug at 3 a.m.
2. **Abstractions for imagined futures** — interfaces, factories, generics with one use.
3. **Wrong-abstraction DRY** — merging coincidentally similar code, then adding flags (`if (isBilling)`) to the shared function.
4. **Comments that restate code** (`i++ // increment i`) while the *why* goes unexplained.
5. **Giant PRs** mixing refactors, features and formatting — unreviewable.
6. **Refactoring without tests** — that's just "changing code and hoping".
7. **`any` everywhere** — turning off the type checker you chose.
8. **Letting dependencies rot** until an upgrade is a multi-week project.
9. **Debt with no record** — invisible debt never gets paid.
10. **Review as gatekeeping/style policing** rather than design discussion and knowledge sharing.

## Performance considerations

- Readable code is rarely the bottleneck; database and network are (topic 11). Don't sacrifice clarity for imaginary micro-optimisations.
- When you *do* optimise for performance, isolate the tricky code behind a clear interface, document why, and keep a benchmark/test that justifies it.
- Developer performance matters too: fast type-checks, fast tests, and fast CI are maintainability features.

## Real-world applications

- **Your projects:** aiagent's 30+ design docs and Sajawat's living architecture doc (your project-notes index, strength #5) — you already document *why*. aiagent's DI and seams make change cheap (your aiagent project notes). Watch: ensure abstractions in your projects each have ≥ 2 real implementations or a test fake (they mostly do: echo/demo/transformers backends, Supabase-or-mock).
- Google's code review guidelines (public: "Google Engineering Practices") — small CLs, reviewer speed, what to look for.
- Large refactors at scale use automated codemods (jscodeshift, ts-morph) in small, reviewable batches.

## Interview insight

- "What makes code maintainable?" → cost of change, cognitive load, deep modules, naming, tests, docs.
- "Tell me about a time you refactored something" — show small steps, tests, measured benefit.
- "How do you handle technical debt?" → record, prioritise by interest, pay when touching, explicit budget.
- "What do you look for in code review?" → correctness, design, tests, security, readability; automate style.
- Code-review rounds: you'll be given a snippet like the "Before" above — find issues in priority order (security → correctness → design → style).

## Research insight

- **Lehman, "Programs, Life Cycles, and Laws of Software Evolution" (Proc. IEEE 1980).**
- **Cunningham, "The WyCash Portfolio Management System" (OOPSLA 1992 experience report)** — origin of the technical debt metaphor.
- **Sculley et al., "Hidden Technical Debt in Machine Learning Systems" (NeurIPS 2015)** — debt specific to ML systems; directly relevant to your AI/ML path.
- **Ousterhout, *A Philosophy of Software Design*; Fowler, *Refactoring* (2nd ed.).**
- **Bacchelli & Bird, "Expectations, Outcomes, and Challenges of Modern Code Review" (ICSE 2013)** — at Microsoft, review's main outcome was knowledge transfer and understanding, more than defect finding.
- **Open problems:** measuring maintainability objectively; AI-assisted refactoring correctness; maintaining AI-generated code at scale.

## Summary

- Maintainability = low cost of change + low cognitive load.
- Intent-revealing names, consistent domain language, types that forbid illegal states.
- Deep modules; abstractions only when they reduce what callers must know.
- Refactor in small steps under tests; separate from behaviour changes.
- Track debt deliberately; keep dependencies current; document *why* (comments, ADRs).
- Code review shares knowledge; automate style so humans review design.

## Quiz

1. List every problem in the "Before" code, ordered by severity.
   <details><summary>Hint</summary>At least 8. Start with what an attacker would do.</details>
2. When is duplication better than abstraction?
   <details><summary>Hint</summary>Do the two copies change for the same reason?</details>
3. What's a "shallow module" and why is it a smell?
   <details><summary>Hint</summary>Interface cost vs. functionality hidden.</details>
4. Classify in Fowler's quadrant: "We skipped tests to demo to the investor tomorrow; we have a ticket to add them Monday."
   <details><summary>Hint</summary>Deliberate? Prudent?</details>
5. Why separate refactoring commits from behaviour-changing commits?
   <details><summary>Hint</summary>What does the reviewer need to verify in each?</details>

## Challenge

Pick the **messiest file** in one of your older projects (track_project or personal-cfo are good candidates). (1) Write characterisation tests that pin its current behaviour. (2) Refactor in ≥ 5 small commits (rename, extract, introduce types, separate pure logic from I/O…) with tests green after each. (3) Write one ADR for a design decision you made in the process. (4) Write the PR description using the template. Bring the commit series for review — I'll review it like a senior reviewer would.

## Explain it back (Feynman check)

Explain glued-vs-clicked LEGO to a 12-year-old. Then explain to an interviewer why "duplication is cheaper than the wrong abstraction", with a concrete example of how a wrong abstraction grows flags over time.

## Mastery checklist

- [ ] I name things by intent using domain language, with units/types.
- [ ] I can tell a deep module from a shallow one and a useful abstraction from a speculative one.
- [ ] I refactor in small, tested, behaviour-preserving steps.
- [ ] I record and prioritise technical debt.
- [ ] I write ADRs and PR descriptions that explain *why*.
- [ ] I can review code in priority order (security → correctness → design → style).
- [ ] I've completed the refactoring challenge.
