# 03 — Error Handling and Exception Management

> **Prerequisites:** 02 (you can't handle errors you haven't imagined), basic HTTP.
> **Connects to:** 06 (API contracts include error contracts), 09 (retries depend on error *type*), 12 (errors must be observable), 05 (errors inside transactions).
>
> **Learning objectives** — after this topic you can:
> 1. Classify failures into expected domain outcomes vs. unexpected faults, and transient vs. permanent.
> 2. Map each class to the correct HTTP status code.
> 3. Design a single, consistent error-response contract and a central error handler.
> 4. Explain what to log, what to return, and what never to expose.

---

## Goal

Design errors as a **first-class part of the system's contract**: predictable for clients, actionable for operators, safe for security, and honest about what happened.

## Why it matters (Motivation)

Every request either succeeds or fails. You spend most of your design effort on success, but failure is where:
- clients need to decide *what to do next* (fix input? retry? give up?),
- operators need to find the cause at 3 a.m.,
- attackers look for leaked internals,
- and data gets corrupted if a half-done operation isn't rolled back.

Bad error handling causes silent data loss ("swallowed" exceptions), retry storms (clients retrying non-retryable errors), security leaks (stack traces with DB hostnames), and impossible debugging (no request ID).

## Intuition

### Explain like I'm 12
When a shop can't sell you something, a good shopkeeper tells you *why* in a way you can act on: "we're out of stock, come back Tuesday" or "you need ID for that". A bad one just says "no" — or worse, takes your money and says nothing.

### Analogy: hospital triage
Errors are patients. Triage sorts them: *walk-ins* (validation errors — tell the client what to fix), *wrong department* (404/403 — redirect), *the hospital is overwhelmed* (503 — come back later), and *genuine emergencies* (500 — page the doctor). Treating every patient the same is how people die in the waiting room.

### Mental model: two axes
```
                     EXPECTED (domain outcome)      UNEXPECTED (fault / bug)
                   ┌─────────────────────────────┬──────────────────────────────┐
  PERMANENT        │ 400/422 invalid input       │ 500 null deref, bad code     │
  (retry won't     │ 403 not allowed             │ → alert, fix the code        │
   help)           │ 404, 409 conflict           │                              │
                   ├─────────────────────────────┼──────────────────────────────┤
  TRANSIENT        │ 429 rate limited            │ 503 DB down, 504 timeout     │
  (retry may help) │ (retry after X)             │ → retry w/ backoff if safe   │
                   └─────────────────────────────┴──────────────────────────────┘
```
The left column is **business**, handled explicitly and returned as normal results. The right column is **infrastructure/bugs**, handled centrally. The top row says "don't retry"; the bottom row says "maybe retry".

### One memorable example
`except: pass` in personal-cfo's `_persist` (your personal-cfo project notes). The write fails, nothing is logged, the user sees success, and their data is gone. The system *looks* healthy while losing data — the worst possible failure mode: **a broken thing that looks healthy**.

## Theory

### 1. Error ≠ exception
- **Expected outcome:** "email already registered" is a normal answer to a normal question. Model it as a typed result or a specific domain error class — it's part of the business.
- **Exception:** something the code didn't anticipate (null pointer, DB connection refused). These go to the central handler.

Treating domain outcomes as generic exceptions loses information; treating bugs as domain outcomes hides them.

### 2. HTTP status mapping
| Category | Status | Retry? |
|---|---|---|
| Malformed request | 400 | No |
| Validation (well-formed but invalid) | 422 (or 400 — pick one, be consistent) | No |
| Not authenticated | 401 (+ `WWW-Authenticate`) | After re-auth |
| Authenticated but forbidden | 403 (or 404 to hide existence) | No |
| Not found | 404 | No |
| Conflict / duplicate / stale version | 409 | Maybe after re-reading |
| Payload too large | 413 | No |
| Rate limited | 429 + `Retry-After` | Yes, after delay |
| Unexpected server fault | 500 | Usually no (it's a bug) |
| Upstream bad response | 502 | Maybe |
| Dependency unavailable | 503 + `Retry-After` | Yes, with backoff |
| Upstream timeout | 504 | Only if idempotent |

Never return `200 { "error": ... }` — it breaks caches, monitoring, client libraries, and retry logic that all key on status codes.

### 3. A standard error envelope
The framework's shape:
```json
{ "success": false,
  "error": { "code": "USER_ALREADY_EXISTS",
             "message": "An account with this email already exists.",
             "details": [],
             "requestId": "req_82f1a93" } }
```
Industry standard alternative: **RFC 9457 "Problem Details for HTTP APIs"** (`application/problem+json` with `type`, `title`, `status`, `detail`, `instance`). Either is fine; **consistency across all endpoints** is what matters.

Fields and their jobs:
- `code` — **machine-readable, stable**. Clients branch on this, never on `message`.
- `message` — human-readable, safe to show.
- `details` — field-level validation errors (`[{field: "email", code: "EMAIL_INVALID"}]`).
- `requestId` — the bridge between a user's complaint and your logs (topic 12).

### 4. What never to expose
Stack traces, SQL text, DB/table names, internal hostnames, file paths, library versions, tokens, passwords, other users' data. Log them server-side (redacted); return a generic message + request ID.

### 5. Principles (from the framework)
1. Handle expected errors explicitly.
2. Centralise handling of unexpected ones.
3. Log with context (request ID, user/tenant ID, operation, error class) — not with secrets.
4. Never swallow exceptions silently.
5. Never return fake success.
6. Never leak sensitive info.
7. Preserve transaction integrity — roll back on failure.
8. Make errors actionable for both clients and operators.

### 6. Where to catch
Catch an exception **only where you can do something meaningful**: translate it (DB unique violation → `ConflictError`), recover (fallback), add context and rethrow, or finally respond. Catching just to log and rethrow at every layer produces duplicate log noise.

## Example

Flow of a duplicate registration through layers:

```
Controller ──► Service ──► Repository ──► Postgres
                                           │ unique_violation (23505)
                           ◄── translate ──┘ → ConflictError("EMAIL_TAKEN")
             ◄── propagates (service doesn't catch; nothing to add)
◄── propagates
Central handler: ConflictError → 409 + envelope + requestId; log at INFO (expected)
```

Contrast an unexpected `TypeError` in the service: no one catches it → central handler → 500, generic message, logged at ERROR with stack trace, alert fires if the rate exceeds a threshold.

## Implementation

```ts
// errors.ts — a small, closed hierarchy of *expected* errors.
export class AppError extends Error {
  constructor(
    public readonly code: string,
    public readonly status: number,
    message: string,
    public readonly details: unknown[] = [],
  ) { super(message); }
}
export class ValidationError extends AppError {
  constructor(details: unknown[]) { super("VALIDATION_FAILED", 422, "Some fields are invalid.", details); }
}
export class NotFoundError extends AppError {
  constructor(code = "NOT_FOUND") { super(code, 404, "Resource not found."); }
}
export class ConflictError extends AppError {
  constructor(code: string, message = "Conflict.") { super(code, 409, message); }
}
export class DependencyUnavailableError extends AppError {
  constructor(code = "SERVICE_UNAVAILABLE") { super(code, 503, "Temporarily unavailable. Please retry."); }
}
```

```ts
// error-handler.ts — the ONE place errors become HTTP responses (Express-style).
import type { ErrorRequestHandler } from "express";

export const errorHandler: ErrorRequestHandler = (err, req, res, _next) => {
  const requestId = req.id; // set by request-id middleware
  if (err instanceof AppError) {
    req.log.info({ err: { code: err.code }, requestId }, "expected error");
    if (err.status === 503) res.set("Retry-After", "5");
    return res.status(err.status).json({
      success: false,
      error: { code: err.code, message: err.message, details: err.details, requestId },
    });
  }
  // Unexpected: full detail to logs, nothing internal to the client.
  req.log.error({ err, requestId }, "unhandled error");
  res.status(500).json({
    success: false,
    error: { code: "INTERNAL_ERROR", message: "Something went wrong.", details: [], requestId },
  });
};
```

```ts
// Translating at the boundary where meaning is known (repository layer).
const PG_UNIQUE_VIOLATION = "23505";
export async function insertUser(u: NewUser) {
  try {
    return await db.insert(users).values(u).returning();
  } catch (e: any) {
    if (e.code === PG_UNIQUE_VIOLATION && e.constraint === "users_email_unique") {
      throw new ConflictError("EMAIL_TAKEN", "An account with this email already exists.");
    }
    throw e; // don't wrap what you don't understand
  }
}
```

Also wire process-level safety nets: `process.on("unhandledRejection")` and `uncaughtException` should **log and exit** (let the orchestrator restart a clean process), not continue in an unknown state.

## Common mistakes (where beginners get confused)

1. **`catch {}` / `except: pass`.** Silent data loss. If you truly mean to ignore an error, log it and write a comment explaining why it's safe.
2. **Branching on error messages** (`if (err.message.includes("duplicate"))`). Messages change; codes don't.
3. **Logging the same error at every layer** — five stack traces for one failure.
4. **Returning 500 for client mistakes** (pollutes alerts) or **400 for server bugs** (hides them).
5. **Leaking internals** — `res.json(err)` serialises the whole error, sometimes including SQL and connection strings.
6. **Continuing after a failed step in a multi-step operation** without rollback/compensation.
7. **Retrying every error.** 4xx errors won't succeed on retry; retrying them just adds load.
8. **401 vs 403 confusion:** 401 = "who are you?"; 403 = "I know who you are, and no."

## Performance considerations

- Exceptions are relatively expensive (stack capture). Don't use them for high-frequency control flow in hot loops; for expected outcomes in hot paths, typed results (`{ ok: false, code }`) are cheaper and clearer.
- Logging stack traces for *expected* errors (e.g. every 404 from bots) can dominate log volume and cost. Log expected errors at INFO without stacks; sample if needed.
- Fail fast: timeouts and early validation stop doomed requests from consuming DB connections.

## Real-world applications

- **Your projects:** your watch-list item #5 "swallowing failures silently" (personal-cfo `_persist`, TerraSight's silent mock-in-prod) is this topic exactly (your project-notes index). Sajawat's centralised Express error handling is the fix pattern (your Sajawat project notes).
- Stripe's API errors expose `type`, `code`, `decline_code`, and a request ID — a canonical example of machine-readable codes.
- AWS SDKs classify errors as retryable/throttling/non-retryable and decide automatically — possible only because status codes are honest.

## Interview insight

- "Design the error handling for this API." → talk about classification, status mapping, envelope, central handler, request IDs, redaction, and which errors are retryable.
- "What's the difference between 401 and 403? 400 and 422? 502, 503, 504?"
- "Where should you catch exceptions?" → only where you can add meaning, recover, or respond.
- Seniors get asked: "An error rate alert fires. Walk me through what you'd want the logs to contain."

## Research insight

- **Yuan et al., OSDI 2014** (see topic 02) — catastrophic failures from mishandled *detected* errors; includes the finding that many came from trivially wrong handlers (empty catch blocks, `TODO`s).
- **Cabral & Marques, "Exception Handling: A Field Study in Java and .NET" (ECOOP 2007)** — real codebases mostly log-and-continue or ignore; recovery is rare.
- **RFC 9457 (2023), Problem Details for HTTP APIs** — the IETF standard error format.
- **Open problems:** static analysis to detect "swallowed" errors and incorrect handlers; typed error systems (Rust's `Result`, effect systems) vs exceptions — which reduces production failures more?

## Summary

- Classify every failure: **expected vs unexpected**, **permanent vs transient**.
- Status codes must tell the truth; never 200-with-error.
- One consistent envelope: stable `code`, safe `message`, `details`, `requestId`.
- Translate low-level errors where meaning is known; centralise the rest.
- Never swallow, never fake success, never leak internals, always roll back.

## Quiz

1. Map each to a status: expired token; valid user requesting another tenant's invoice; `quantity: -3`; payment provider down; you dereferenced `undefined`.
   <details><summary>Hint</summary>One of them has two defensible answers — say which and why.</details>
2. Why should clients branch on `error.code` and not `error.message`?
   <details><summary>Hint</summary>What happens when a copywriter improves the wording, or you add Hindi translations?</details>
3. A colleague wraps every repository call in `try/catch(e) { logger.error(e); throw e; }`. What's wrong?
   <details><summary>Hint</summary>Count how many times one failure gets logged as it travels up.</details>
4. Is a duplicate email an exception? Defend your answer.
   <details><summary>Hint</summary>Was the condition anticipated by the requirements?</details>
5. Which of 409, 429, 500, 503 should a client automatically retry, and how?
   <details><summary>Hint</summary>Think "will the same request ever succeed later, and is there a header that tells me when?"</details>

## Challenge

Pick one of your FastAPI or Express projects. (a) Inventory every `try/except` or `try/catch` and classify each as translate / recover / add-context / swallow. (b) Design an error envelope + code catalogue (at least 10 codes) for it. (c) Implement a single central handler and remove all "swallow" cases. Bring the before/after diff and the code catalogue for review.

## Explain it back (Feynman check)

Explain, without notes, why "a broken thing that looks healthy is worse than one that errors" — using the `_persist` example — and what the user, the operator, and the database each experience in both cases.

## Mastery checklist

- [ ] I can classify any failure on both axes (expected/unexpected, permanent/transient).
- [ ] I can map failures to status codes and say which are retryable.
- [ ] I can design an error envelope and justify each field.
- [ ] I know where to catch and where not to.
- [ ] I never write a silent catch; I can explain why to a junior.
- [ ] I've completed the challenge on my own codebase.
