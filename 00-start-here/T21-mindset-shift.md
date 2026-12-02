# 21 — The Most Important Mindset Shift

> **Prerequisites:** ideally 01–19 — this topic is the synthesis. It can also be read first as motivation.
> **Connects to:** everything. The worked example (deleting a user) touches topics 01, 03, 05, 06, 07, 09, 12, 14, 16, 17.
>
> **Learning objectives** — after this topic you can:
> 1. Articulate the difference between "does it work?" and "what can go wrong, how will we know, how will we recover?"
> 2. Analyse any operation across its **full lifecycle** — before, during, after, and on failure.
> 3. Apply that analysis to the canonical example — deleting a user — and design an enterprise-grade solution.
> 4. Use the framework as a lens repeatedly on real features rather than a list to memorise.

---

## Goal

Internalise the senior question — **"What can go wrong, how will the system behave when it happens, how will we detect it, and how will we recover without corrupting data or affecting other users?"** — until you ask it automatically about every line of code that changes state.

## Why it matters (Motivation)

Every topic in this folder is an answer to some part of that question. Techniques can be looked up; **the habit of asking** can't. It's the habit that separates someone who can make a feature work from someone who can be trusted with systems that hold other people's money, data, and livelihoods.

The framework's closing advice: *don't memorise the 21 sections — learn to apply them repeatedly to real features.*

## Intuition

### Explain like I'm 12
A beginner chess player thinks: "What's my best move?" A strong player thinks: "What will my opponent do after my move — and after that?" The board is the same; the thinking goes further into the future and considers what can go wrong.

### Analogy: a civil engineer vs a DIY builder
A DIY builder asks, "Will this shelf hold my books?" A civil engineer asks, "What load, for how long, under what conditions, what happens when it fails, how will we notice cracking early, and how do we repair it without closing the building?" Same shelf; different responsibility.

### Mental model: the lifecycle lens
```
  BEFORE                 DURING                      AFTER                    ON FAILURE
  ─ who may do this?     ─ is it atomic?             ─ what depends on it?    ─ partial state?
  ─ is it valid now?     ─ concurrent with what?     ─ who must be told?      ─ safe to retry?
  ─ what preconditions?  ─ what external systems?    ─ what's retained/why?   ─ how detected?
  ─ legal/business rules ─ how long can it take?     ─ how is it verified?    ─ how recovered/reversed?
                                                                              ─ who's affected?
```
Apply all four columns to any state-changing operation.

### One memorable example — deleting a user
The junior version:

```ts
await db.user.delete({ where: { id: userId } });
```

One line. It "works". It is also: unauthorised (who called it?), destructive without recovery, blind to active subscriptions and pending payouts, orphaning or cascading dependent data unpredictably, non-compliant (legal retention ignored, or data left in eight other systems), unaudited, and non-retryable when the third of five external deletions fails.

## Theory

### 1. The questions, applied to deleting a user (from the framework), mapped to topics

| Question | Topic | What a senior decides |
|---|---|---|
| Is the requester authorised? | 07, 17 | Self (re-authenticated) or tenant admin with permission; never another tenant |
| May this user delete their own account? | 01, 17 | Policy: e.g. last tenant owner must transfer ownership first |
| Active subscriptions or transactions? | 01, 05 | Block or auto-cancel subscriptions; wait for pending payouts/refunds to settle |
| What happens to dependent records? | 05 | Per relationship: delete (owned content), anonymise (orders: keep for accounting, strip PII), reassign (shared docs), restrict |
| Legal retention obligations? | 14 | Invoices/tax records, KYC records kept for the legally required period — minimised and access-restricted |
| Should deletion be delayed? | 01, 14 | Grace period (e.g. 14–30 days) — account disabled immediately, data purged later |
| Uploaded files? | 14, 16 | Object storage deletion job; CDN cache purge |
| Removal from external services? | 14, 16 | Email provider, analytics, CRM, payment customer object, search index, support desk |
| One external deletion succeeds, another fails? | 09, 16 | Saga with per-step state; idempotent steps; retries; DLQ + alert; never "all or nothing" across vendors |
| Audit records retained appropriately? | 12, 17 | Minimal audit record of the deletion itself (who, when, request ID) — no unnecessary PII |
| Safe to retry? | 06, 16 | Each step idempotent; whole workflow resumable from recorded progress |
| Reversible during grace period? | 01, 08 | State machine `ACTIVE → DELETION_SCHEDULED → (ACTIVE | PURGING) → DELETED` |
| How is completion verified? | 12, 14 | Verification step queries each system; completion record; confirmation to the user |

### 2. The generalisable pattern
For any state-changing operation, enumerate: **authority, preconditions, atomicity, concurrency, dependencies, external effects, failure/partial states, idempotency, reversibility, retention, observability, verification.** That twelve-word list *is* this folder.

### 3. "Make the safe path the easy path"
Seniors don't rely on remembering all of this every time. They build systems where:
- Tenant scoping is automatic (topic 07/17), so forgetting it is impossible.
- Constraints live in the DB (05), so bugs can't corrupt invariants.
- Side effects go through idempotent jobs (16), so retries are free.
- Errors are typed and central (03), instrumentation is default (12), checklists are in PR templates (18).
The mindset produces *architecture* that encodes the mindset.

### 4. The trap on the other side
The mindset is not "add every safeguard to everything". A senior also asks: **what's the cost of this failure, and is the safeguard worth it?** A typo in a draft blog post doesn't need a saga. Proportionality (topic 19) is part of the mindset.

## Example

The enterprise-grade deletion flow:

```
 DELETE /v1/me  (re-auth required; Idempotency-Key)
   │ authorise (self, recent re-auth) · check preconditions (no pending payouts; not last owner)
   ▼
 tx: user.status = DELETION_SCHEDULED, purge_after = now()+14d
     revoke all sessions & API tokens
     outbox: user.deletion_scheduled
     audit: account.deletion_requested
   → 202 Accepted {"status":"DELETION_SCHEDULED","purgeAfter":"…","cancelUrl":"…"}
   │
   │  (user may cancel within 14 days → status ACTIVE, audit, outbox: user.deletion_cancelled)
   ▼
 scheduler at purge_after → saga (each step idempotent, progress recorded):
   1 cancel subscriptions (provider idempotency key)
   2 anonymise orders/invoices (keep legally required fields, strip PII)
   3 delete owned content; reassign shared content
   4 delete files (object storage) + CDN purge
   5 remove from email provider, analytics, CRM, search, support desk
   6 crypto-shred per-user key (covers backups)
   7 delete/anonymise user row; keep minimal tombstone (id, deleted_at) for integrity
   8 verify each system → record completion → audit: account.deleted → notify user (to email captured before purge)
 any step fails → retry with backoff → DLQ + alert after N attempts → human resolves → resume
```

## Implementation

The state machine and scheduler entry point:

```ts
type UserStatus = "ACTIVE" | "DELETION_SCHEDULED" | "PURGING" | "DELETED";

export async function requestDeletion(ctx: AuthCtx, idemKey: string) {
  return withIdempotency(ctx.userId, idemKey, {}, async () => {
    if (!ctx.recentlyReauthenticated) throw new AppError("REAUTH_REQUIRED", 401, "Please confirm your password.");
    await db.tx(async tx => {
      const pre = await preconditions(tx, ctx.userId);              // pending payouts? last owner?
      if (!pre.ok) throw new ConflictError(pre.code, pre.message);
      const { rowCount } = await tx.query(
        `UPDATE users SET status='DELETION_SCHEDULED', purge_after = now() + interval '14 days'
         WHERE id=$1 AND status='ACTIVE'`, [ctx.userId]);           // state guard (topic 08)
      if (rowCount === 0) throw new ConflictError("ALREADY_SCHEDULED");
      await sessions.revokeAll(tx, ctx.userId);
      await outbox.add(tx, "user.deletion_scheduled", { userId: ctx.userId });
      await audit(tx, ctx, { action: "account.deletion_requested", resource: `user:${ctx.userId}` });
    });
    return { status: 202, body: { status: "DELETION_SCHEDULED" } };
  });
}

export async function cancelDeletion(ctx: AuthCtx) {
  const { rowCount } = await db.query(
    "UPDATE users SET status='ACTIVE', purge_after=NULL WHERE id=$1 AND status='DELETION_SCHEDULED'", [ctx.userId]);
  if (rowCount === 0) throw new ConflictError("NOT_CANCELLABLE");   // already purging or deleted
  await audit(db, ctx, { action: "account.deletion_cancelled", resource: `user:${ctx.userId}` });
}
```

The saga reuses topic 14's resumable `processErasure` pattern: an ordered list of idempotent steps, progress persisted after each, retries and DLQ from the topic 16 job system.

## Common mistakes (where beginners get confused)

1. **Thinking the mindset is about fear or gold-plating.** It's about *deciding* — including deciding a safeguard isn't worth it.
2. **Trying to memorise every question.** Internalise the four lifecycle columns; the details follow.
3. **Applying it only to "important" features in hindsight.** The cheapest time is design time (topic 19, steps 3 and 5).
4. **Relying on vigilance instead of architecture.** Build defaults that make the safe path automatic.
5. **Forgetting the user's experience of failure** — clear status, recoverability, honest messaging.

## Performance considerations

The mindset includes performance-as-failure: "What happens at 100× load? With a 10 M-row table? When the dependency takes 30 s?" Deleting a user with 2 M owned records can't be one transaction — it's a batched background job (topics 05, 11, 16).

## Real-world applications

- **Your projects:** your trajectory in your project notes (private) — from in-process state and silent failures to Sajawat's defense-in-depth — *is* this mindset forming. The next step is applying it before writing code, not after review.
- Account deletion is a real regulatory requirement (DPDP erasure rights, GDPR Article 17), and app stores require in-app account deletion for apps that support account creation — this example is not hypothetical.

## Interview insight

The strongest senior signal in any interview is **proactively raising failure modes** before being asked: "Before I design the happy path, let me note what can go wrong: duplicates, concurrency, partial failure across the payment provider, and tenant isolation…". "Design account deletion" is itself a known senior interview prompt — and you now have a complete answer.

## Research insight

- **Hamming, "You and Your Research" (1986 talk)** — on cultivating the habits that compound into excellence.
- **Cook, "How Complex Systems Fail" (1998)** — 18 short observations: complex systems run in degraded mode, catastrophe requires multiple failures, hindsight bias distorts post-accident analysis. Read it in 10 minutes; reread yearly.
- **Yuan et al. (OSDI 2014)** — the empirical case for this mindset.
- **Open problems:** encoding operational knowledge so it transfers across engineers and AI assistants; designing systems that remain safe when built partly by AI-generated code.

## Summary

- Juniors ask "does it work?"; seniors ask "what can go wrong, how will it behave, how will we detect it, how will we recover — without corrupting data or affecting others?"
- Apply the four-column lifecycle lens (before / during / after / on failure) to every state-changing operation.
- Deleting a user is a distributed workflow: authority, preconditions, dependents, retention, grace period, external systems, partial failure, idempotency, reversibility, audit, verification.
- Encode the mindset into architecture so the safe path is the easy path — and keep it proportional.

## Quiz

1. List the four lifecycle columns and two questions under each.
   <details><summary>Hint</summary>Before / during / after / on failure.</details>
2. Why is a grace period both a user-experience feature and a reliability feature?
   <details><summary>Hint</summary>Mistakes, account takeover, and the irreversibility of purge.</details>
3. Why must orders be *anonymised* rather than deleted when a user is deleted?
   <details><summary>Hint</summary>Topic 14 — and your accounting.</details>
4. Step 5 (email provider removal) fails permanently. What happens to the saga, and what does the user see?
   <details><summary>Hint</summary>DLQ, alert, human, resume; status and honesty.</details>
5. Give an example where applying the full mindset would be *wrong* (over-engineering).
   <details><summary>Hint</summary>Proportionality.</details>

## Challenge

**Implement account deletion end to end in Sajawat** (or aiagent): re-auth, preconditions, grace period with cancel, session revocation, the saga with ≥ 5 idempotent steps (at least two external systems faked), legal-retention handling for orders, audit, verification, and DLQ handling. Prove it with tests: retry mid-saga after `kill -9`; one vendor failing permanently; cancel during grace period; concurrent cancel and purge (state guard). Then write a one-page design doc using the topic 19 template. This is the **capstone of the whole folder** — bring it for a full senior-level review.

## Explain it back (Feynman check)

Explain the chess-player difference to a 12-year-old. Then, without notes, walk an interviewer from `await db.user.delete(...)` to the full deletion design, naming which topic each decision comes from.

## Mastery checklist

- [ ] I ask the four lifecycle questions automatically about state-changing code.
- [ ] I can design account deletion end to end from memory.
- [ ] I build defaults (scoping, constraints, idempotent jobs, central errors, instrumentation) that make safety automatic.
- [ ] I apply safeguards proportionally to risk.
- [ ] I've completed the deletion capstone.
