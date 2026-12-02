# 02 — Edge Cases and Boundary Conditions

> **Prerequisites:** 01 (requirements — edge cases are the unhappy workflows you elicited).
> **Connects to:** 03 (how to *respond* to each edge case), 05 & 08 (data/concurrency edge cases), 09 (network failure), 10 (tests that prove you handled them), 18 (the master checklist).
>
> **Learning objectives** — after this topic you can:
> 1. Systematically enumerate edge cases across five categories: input, data, identity, network/distribution, and time/business workflow.
> 2. Apply boundary-value analysis and equivalence partitioning.
> 3. Decide the *expected behaviour* for each edge case (reject, normalise, retry, compensate…), not just list it.
> 4. Explain why "partial success" and "ambiguous outcome" are the most dangerous edge cases.

---

## Goal

Build the reflex of asking **"what unusual condition breaks this?"** — and having a deliberate answer for each one — before the condition happens in production.

## Why it matters (Motivation)

The happy path is usually ~20% of the code and ~5% of the incidents. Production failures cluster in the paths nobody thought about.

A well-known study of real-world distributed systems (Yuan et al., OSDI 2014) found that **the large majority of catastrophic failures came from incorrect handling of non-fatal errors that the code had explicitly signalled** — the error was *detected*, then handled badly (ignored, logged-and-continued, or `TODO`). In other words: the edge case was visible, and nobody decided what should happen.

## Intuition

### Explain like I'm 12
A vending machine works great when you put in a coin and press a button. But what if you put in a foreign coin? Press two buttons at once? The power cuts out after it takes your money but before the snack drops? A good vending machine designer thinks about all of those — because thousands of people will use it, and *someone* will do every weird thing.

### Analogy: a bridge engineer
A bridge isn't designed for the average car. It's designed for the heaviest truck, the strongest wind, the coldest night, and the earthquake. Edge cases are your software's trucks, winds and earthquakes.

### Mental model: the five sources of weirdness
```
            ┌────────────── your feature ──────────────┐
  INPUT ───►│  (what callers send you)                 │
  IDENTITY ►│  (who is calling, and are they allowed?) │
  DATA ────►│  (what's in the DB right now)            │◄── TIME / ORDER
  NETWORK ─►│  (what dependencies do, and when)        │   (concurrency, retries,
            └──────────────────────────────────────────┘    timezones, state)
```
Every edge case comes from one of these. Walk all five for every feature.

### One memorable example
The **lost response**: a client sends "pay ₹500", the server charges the card and commits, then the network drops before the response arrives. The client sees a timeout. Did it work? The client doesn't know — so it retries. Without idempotency (topic 06), the customer pays ₹1000. Nothing was "invalid". Every component worked. The edge case lives *between* them.

## Theory

### 1. Equivalence partitioning
Group inputs that the code should treat identically, and test one representative of each group. For an `age` field allowing 18–120: partitions are `< 18`, `18–120`, `> 120`, non-integer, missing.

### 2. Boundary-value analysis (BVA)
Bugs cluster at **edges of partitions** (off-by-one, `<` vs `<=`). Test: min−1, min, min+1, max−1, max, max+1. For 18–120: 17, 18, 19, 119, 120, 121.

### 3. The categories (from the framework, extended)

**A. Input** — missing / null / empty / whitespace-only; wrong type/format; unknown extra fields; boundary lengths; Unicode (combining characters, emoji, right-to-left text, homoglyphs like Cyrillic "а" vs Latin "a"); injection payloads; oversized bodies.

**B. Data** — record missing / duplicated; null where not expected; stale reads; foreign-key violations; migration half-applied; inconsistent state across tables.

**C. Identity** — expired/tampered/revoked tokens; account suspended mid-session; role changed mid-session; accessing another user's or tenant's resource (IDOR/BOLA); password reset link reused; brute force.

**D. Network & distributed** — request processed but response lost; duplicate requests; downstream timeout *then late success*; upload dropped midway; at-least-once queue delivery; worker crash mid-job; out-of-order events; temporary disagreement between systems.

**E. Time & workflow** — invalid state transition (ship a cancelled order); double click; cancellation racing completion; approval by a different user than expected; timezones, DST gaps/overlaps (02:30 may not exist, or exist twice), leap years, month-end ("one month after Jan 31"), currency rounding.

### 4. Normalisation must be *consistent*
Email `Alice@Example.com` vs `alice@example.com`: decide once (lowercase + trim), apply at the boundary, and enforce in the DB (`citext` or a unique index on `lower(email)`). Inconsistent normalisation is how duplicate accounts are born.

### 5. The two hardest edge cases
- **Partial success:** step 1 of 3 committed, step 2 failed. Now what? (→ transactions, sagas, compensation — topics 05, 16)
- **Ambiguous outcome:** you don't know whether the operation happened (timeout). You can't safely retry *or* give up without idempotency and reconciliation.

### 6. Every edge case needs a decided behaviour
Listing is half the job. For each: **reject** (4xx), **normalise** (trim, lowercase), **retry** (bounded, only if idempotent), **compensate** (undo), **queue for later**, or **escalate** (alert a human). "Unspecified" is not an option — unspecified means "whatever the code accidentally does".

## Example

Feature: **user registration** (`POST /users {name, email, password}`).

| Category | Edge case | Decided behaviour |
|---|---|---|
| Input | `name = "   "` | Trim → empty → 422 `NAME_REQUIRED` |
| Input | `name` 10,000 chars | 422 `NAME_TOO_LONG` (limit 100, enforced in validator *and* `VARCHAR(100)`) |
| Input | `email = "A@X.COM"` | Normalise to `a@x.com` before uniqueness check |
| Input | extra field `isAdmin: true` | Reject (strict schema) — prevents mass-assignment |
| Input | 5 MB body | 413 from body-size limit before parsing |
| Data | email exists | 409 `EMAIL_TAKEN` (or a generic message, to avoid account enumeration — a *product* decision; see topic 07) |
| Data | two simultaneous registrations, same email | DB unique index → one 201, one 409 |
| Network | DB down | 503 `SERVICE_UNAVAILABLE`, no partial user |
| Network | welcome-email provider down | User still created; email job retried from queue |
| Time | client double-clicks Submit | Second request → 409 (natural idempotency via unique email) |

## Implementation

```ts
import { z } from "zod";

// Strict schema: unknown keys rejected (mass-assignment defence),
// trimming and normalisation happen at the trust boundary.
export const RegisterInput = z
  .object({
    name: z.string().trim().min(1, "NAME_REQUIRED").max(100, "NAME_TOO_LONG"),
    email: z.string().trim().toLowerCase().email("EMAIL_INVALID").max(254),
    password: z.string().min(12, "PASSWORD_TOO_SHORT").max(128), // cap: hashing cost DoS
  })
  .strict();
```

```sql
-- The DB enforces what the validator assumes. Race-proof uniqueness.
CREATE TABLE users (
  id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  name       varchar(100) NOT NULL CHECK (length(trim(name)) > 0),
  email      text NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now()
);
CREATE UNIQUE INDEX users_email_unique ON users (lower(email));
```

```ts
// Map the DB's verdict to a controlled response (topic 03).
try {
  await db.insert(users).values(input);
} catch (e) {
  if (isUniqueViolation(e, "users_email_unique")) throw new ConflictError("EMAIL_TAKEN");
  throw e; // unexpected → central handler → 500
}
```

Note the **belt and braces**: validator for nice errors, DB constraint for correctness under concurrency. Only the DB can stop two simultaneous inserts.

## Common mistakes (where beginners get confused)

1. **"Check then act" for uniqueness.** `if (!(await exists(email))) insert(...)` is a race (topic 08). Two requests both see "not exists". Let the unique index decide.
2. **Thinking edge cases = invalid input.** Most production pain is timing, duplication, and partial failure, not bad strings.
3. **Normalising in one place but not another** (lowercase on signup, not on login → user can't log in).
4. **No upper bounds.** No max length, no max page size, no max file size → memory exhaustion and DoS.
5. **Trusting client time, client prices, client IDs.** The client is untrusted; recompute or look up server-side.
6. **Dates as local strings.** Store `timestamptz` (UTC), convert at display. Never do arithmetic on local wall-clock time across DST.
7. **Floats for money.** `0.1 + 0.2 !== 0.3`. Use integer minor units (paise) or `numeric`.

## Performance considerations

- Size limits are performance features: they bound memory and CPU per request.
- Expensive validation (e.g. checking a password against a breach list) can be an attack vector — cap input length *before* expensive work. Unbounded password length + slow hash = cheap DoS.
- Regexes on untrusted input can be catastrophically slow (ReDoS). Prefer simple validators or linear-time regex engines; bound input length first.

## Real-world applications

- **Your projects:** aiagent's webhook dedup (your aiagent project notes) handles the *duplicate delivery* edge case. TerraSight's unpaginated `select("*")` silently truncating at the row cap (your TerraSight project notes) is a missed *data volume* edge case. track_project's upload path traversal (your track_project project notes) is a missed *malicious input* edge case (`../../etc/passwd` as a filename).
- Stripe, Razorpay and others require idempotency keys precisely because of the lost-response case.
- Airline systems handle DST explicitly: flights "arrive before they depart" in local time.

## Interview insight

"Here's a function — what tests would you write?" is really "enumerate the edge cases". Strong answers are **organised** (by partition and boundary, then by category), not a random list. In design rounds, interviewers probe: "What if the request is retried?", "What if two users do this at once?", "What if the downstream call times out after succeeding?" Have the five-category walk memorised.

## Research insight

- **Yuan et al., "Simple Testing Can Prevent Most Critical Failures" (OSDI 2014)** — empirical study of failures in Cassandra, HBase, HDFS, MapReduce, Redis; shows error-handling code is where catastrophes hide. Essential reading.
- **Miller, Fredriksen & So, "An Empirical Study of the Reliability of UNIX Utilities" (CACM 1990)** — the original fuzzing paper: random input crashed a large fraction of standard tools.
- **Claessen & Hughes, "QuickCheck" (ICFP 2000)** — property-based testing: let the machine generate edge cases.
- **Open problems:** automatically inferring which edge cases matter for a given business domain; fuzzing stateful, multi-step APIs (sequences, not single requests).

## Summary

- Edge cases come from five sources: input, identity, data, network, time/workflow.
- Use equivalence partitions + boundary values for inputs; use the category walk for everything else.
- Every edge case needs a **decided** behaviour: reject, normalise, retry, compensate, queue, or escalate.
- Validators give good errors; **database constraints give correctness** under concurrency.
- The most dangerous cases are partial success and ambiguous outcomes.

## Quiz

1. For a `quantity` field allowed 1–99, list the boundary values to test and the equivalence partitions.
   <details><summary>Hint</summary>Six boundary values; at least four partitions including "not a number".</details>
2. Why can't a validator alone guarantee unique emails? What does?
   <details><summary>Hint</summary>Picture two requests arriving within the same millisecond.</details>
3. A client times out on `POST /transfers`. List the three possible states of the server and why a blind retry is dangerous.
   <details><summary>Hint</summary>Not received / received-but-failed / …?</details>
4. A meeting is scheduled daily at 02:30 Asia/Kolkata. Is there any DST risk? What if the user is in America/New_York?
   <details><summary>Hint</summary>Does India observe DST? Does the US?</details>
5. Why should a password field have a *maximum* length?
   <details><summary>Hint</summary>What does the server do with the password, and how expensive is that by design?</details>

## Challenge

Take **track_project's upload endpoint** (or any upload endpoint you've written). Produce an edge-case table like the Example — at least 15 rows covering all five categories — with a decided behaviour for each. Then write the 3 most important ones as failing tests *before* fixing the code. Bring the table and tests.

## Explain it back (Feynman check)

Explain to a friend who's never coded why "the request worked but the response got lost" is harder than "the request failed". Then explain how the bank knows not to charge them twice.

## Mastery checklist

- [ ] I can apply partitions + boundaries to any input field from memory.
- [ ] I walk all five categories for every feature without prompting.
- [ ] For every edge case I list, I state a decided behaviour.
- [ ] I can explain why DB constraints beat "check then insert".
- [ ] I can explain partial success and ambiguous outcomes, with an example of each.
- [ ] I've completed the challenge on my own code.
