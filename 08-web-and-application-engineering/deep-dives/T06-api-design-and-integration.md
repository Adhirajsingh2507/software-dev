# 06 — API Design and Integration

> **Prerequisites:** HTTP basics, 03 (error contract), 05 (where idempotency keys live).
> **Connects to:** 07 (API security), 09 (retries need idempotency), 16 (webhooks/async), 15 (backward compatibility), 17 (versioning for enterprise integrations).
>
> **Learning objectives** — after this topic you can:
> 1. Design resource-oriented REST endpoints with correct methods, status codes and contracts.
> 2. Implement pagination, filtering, sorting and versioning that won't break clients later.
> 3. Explain and implement idempotency for non-idempotent operations.
> 4. Consume and provide webhooks safely (signature verification, retries, dedup).
> 5. Classify changes as backward-compatible or breaking.

---

## Goal

Design APIs as **long-lived contracts** that are easy to use correctly, hard to misuse, safe to retry, and possible to evolve without breaking the people who depend on them.

## Why it matters (Motivation)

Once a client — your mobile app, a partner, another team — integrates with your API, **you no longer control its usage**. Mobile apps stay installed for years; partners deploy on their own schedule. A careless rename can break thousands of users you can't force to upgrade.

APIs also sit on the **unreliable network** (topic 02-D). Requests are duplicated, responses are lost, calls time out. An API that isn't designed for retries will eventually double-charge someone.

## Intuition

### Explain like I'm 12
An API is like a restaurant menu. Customers order using the menu; they don't walk into the kitchen. If you change the menu every week, or rename "burger" to "beef sandwich" without warning, regulars get confused and order the wrong thing. A good menu is clear, stable, and tells you what happens if something's sold out.

### Analogy: a lift button
Pressing the lift button five times doesn't call five lifts. That's **idempotency**: repeating the same intent has the same effect as doing it once. Payment buttons should behave like lift buttons, not like vending machines that dispense one snack per press.

### Mental model: the contract surface
```
         ┌───────────── CONTRACT (promise to clients) ─────────────┐
 request │ method + path · auth · headers (Idempotency-Key, If-Match)│
         │ body schema · query params (filter/sort/page)           │
response │ status code · body schema · error envelope · headers     │
         │ semantics: idempotent? retry-safe? side effects?         │
         └──────────────────────────────────────────────────────────┘
        Anything in this box is public. Changing it = versioning decision.
```

### One memorable example
A client sends `POST /payments` with `Idempotency-Key: 7f3c…`. The server charges, commits, and the response is lost. The client retries with the **same key**. The server finds the key, sees the stored result, and **returns the original response** — no second charge. Stripe built its reputation partly on making this standard.

## Theory

### 1. REST essentials
- **Resources are nouns**: `/orders`, `/orders/{id}`, `/orders/{id}/items`. Actions that don't fit CRUD become sub-resources or explicit commands: `POST /orders/{id}/cancellation`.
- **Methods have semantics:**

| Method | Use | Safe? | Idempotent? |
|---|---|---|---|
| GET | read | ✓ | ✓ |
| HEAD/OPTIONS | metadata | ✓ | ✓ |
| PUT | replace whole resource at known URI | ✗ | ✓ |
| DELETE | remove | ✗ | ✓ (second delete → 404 or 204, still no extra effect) |
| PATCH | partial update | ✗ | not necessarily |
| POST | create / command | ✗ | ✗ — **needs an idempotency key** |

*Safe* = no side effects. *Idempotent* = N identical calls ≡ 1 call (in effect on server state).

- **Status codes:** 200 OK, 201 Created (+ `Location`), 202 Accepted (async), 204 No Content, plus the error set from topic 03.

### 2. Contracts and validation
- Define schemas (OpenAPI; zod → OpenAPI generators). The schema is the documentation, the validator, and the test fixture generator.
- Validate **every** input at the boundary. Reject unknown fields (or explicitly ignore, per contract).
- Return only what the client needs — don't serialise ORM entities directly (leaks `password_hash`, internal flags).

### 3. Pagination, filtering, sorting
- **Offset** (`?page=3&limit=50`): simple; slow at deep pages; items shift when data changes.
- **Cursor/keyset** (`?after=eyJjcmVhdGVkX2F0Ijo…&limit=50`): stable and fast; opaque cursor encodes `(created_at, id)` of the last item. Default for feeds and large tables.
- Always enforce a **max limit**.
- Filtering: `?status=PAID&created_after=…` — whitelist filterable fields; never pass raw strings into SQL.
- Sorting: `?sort=-created_at` — whitelist sortable fields; always add a unique tiebreaker (`id`).

### 4. Versioning and compatibility
**Backward-compatible (safe):** add optional request field; add response field; add endpoint; add enum value *only if clients were told to tolerate unknowns*.
**Breaking:** remove/rename field; change type; make optional field required; change semantics or status codes; tighten validation.

Strategies: URI (`/v1/`), header (`Accept: application/vnd.x.v2+json`), or date-based (Stripe-style `API-Version: 2024-06-01`). Pick one; publish a deprecation policy (announce, `Deprecation`/`Sunset` headers, migration window, monitor usage before removal).

**Robustness principle for clients:** ignore unknown fields — this is what makes "add a field" non-breaking.

### 5. Idempotency (the critical concept)
Mechanism for `POST`:
1. Client generates a unique key per *intent* (UUID), sends `Idempotency-Key` header; reuses it on retries.
2. Server stores `(tenant/user, key) → {request hash, status, response}` with a **unique constraint**.
3. First request: insert key as `IN_PROGRESS`, perform operation, store response, mark `COMPLETED` — ideally in the same transaction as the business write.
4. Retry with same key: if `COMPLETED` → return stored response; if `IN_PROGRESS` → 409 (or wait); if the **request body differs** → 422 (key reuse for a different intent is a client bug).
5. Expire keys after a window (e.g. 24 h).

### 6. Webhooks
**Receiving:** verify signature (HMAC over raw body with shared secret, constant-time compare, check timestamp to block replays); respond 2xx **quickly** then process async; **dedup by event ID** (delivery is at-least-once); tolerate out-of-order delivery (fetch current state from the provider if needed).
**Sending:** sign payloads; retry with exponential backoff; include event ID and timestamp; let consumers replay; publish a schema.

### 7. Rate limiting
Token bucket / sliding window per API key/user/IP. Return 429 + `Retry-After`; expose `RateLimit-*` headers so clients can self-throttle.

### 8. Other styles (know when)
- **GraphQL:** clients choose fields; great for varied UIs; harder caching, authorization per field, query-cost limits needed.
- **gRPC:** binary, typed, streaming; great service-to-service; less browser-friendly.
- **Async/event APIs:** for long work, return 202 + a status resource (`/jobs/{id}`), or push via webhooks.

## Example

```
POST /v1/orders
Idempotency-Key: 4b2c1a9e-…
Authorization: Bearer …
{ "items": [{ "sku": "RING-22K-01", "qty": 1 }], "addressId": "addr_9f…" }

→ 201 Created
Location: /v1/orders/ord_71c…
{ "id": "ord_71c…", "status": "PENDING_PAYMENT", "totalPaise": 4599900, "createdAt": "2026-12-01T09:12:44Z" }

GET /v1/orders?status=PAID&sort=-createdAt&limit=20&after=eyJ…
→ 200 { "data": [ … ], "nextCursor": "eyJ…" | null }
```
Note: the client sends `sku` and `qty` — **never price**. The server computes the total.

## Implementation

Idempotency middleware backed by Postgres:

```sql
CREATE TABLE idempotency_keys (
  owner_id      uuid NOT NULL,
  key           text NOT NULL,
  request_hash  text NOT NULL,
  status        text NOT NULL CHECK (status IN ('IN_PROGRESS','COMPLETED')),
  response_code int,
  response_body jsonb,
  created_at    timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (owner_id, key)
);
```

```ts
import { createHash } from "node:crypto";

export async function withIdempotency<T>(
  ownerId: string, key: string | undefined, body: unknown,
  run: () => Promise<{ status: number; body: T }>,
) {
  if (!key) throw new ValidationError([{ field: "Idempotency-Key", code: "REQUIRED" }]);
  const hash = createHash("sha256").update(JSON.stringify(body)).digest("hex");

  const inserted = await db.query(
    `INSERT INTO idempotency_keys (owner_id, key, request_hash, status)
     VALUES ($1,$2,$3,'IN_PROGRESS') ON CONFLICT DO NOTHING RETURNING key`,
    [ownerId, key, hash]);

  if (inserted.rowCount === 0) {                       // seen before
    const { rows: [row] } = await db.query(
      "SELECT * FROM idempotency_keys WHERE owner_id=$1 AND key=$2", [ownerId, key]);
    if (row.request_hash !== hash) throw new AppError("IDEMPOTENCY_KEY_REUSED", 422, "Key reused with a different request.");
    if (row.status === "IN_PROGRESS") throw new ConflictError("REQUEST_IN_PROGRESS");
    return { status: row.response_code, body: row.response_body as T }; // replay
  }

  try {
    const result = await run();
    await db.query(
      `UPDATE idempotency_keys SET status='COMPLETED', response_code=$3, response_body=$4
       WHERE owner_id=$1 AND key=$2`, [ownerId, key, result.status, result.body]);
    return result;
  } catch (e) {
    // Failed before side effects committed → free the key so the client can retry.
    await db.query("DELETE FROM idempotency_keys WHERE owner_id=$1 AND key=$2", [ownerId, key]);
    throw e;
  }
}
```
*(Production refinement: do the business write and the `COMPLETED` update in the same DB transaction, so a crash between them can't leave the effect without the record — see Brandur Leach's "Implementing Stripe-like Idempotency Keys in Postgres". JSON key ordering also affects the hash; canonicalise the body first.)*

Webhook receiver signature check:

```ts
import { createHmac, timingSafeEqual } from "node:crypto";

export function verifyWebhook(rawBody: Buffer, sigHeader: string, tsHeader: string, secret: string) {
  const ts = Number(tsHeader);
  if (!Number.isFinite(ts) || Math.abs(Date.now() / 1000 - ts) > 300) return false; // replay window
  const expected = createHmac("sha256", secret).update(`${ts}.`).update(rawBody).digest();
  const given = Buffer.from(sigHeader, "hex");
  return given.length === expected.length && timingSafeEqual(given, expected);     // constant-time
}
```
Important: verify against the **raw** body bytes — parsing and re-serialising JSON changes them.

## Common mistakes (where beginners get confused)

1. **Verbs in URLs** (`/getOrders`, `/createUser`) — use methods on nouns.
2. **Trusting client-sent prices, totals, roles, or user IDs.**
3. **Returning DB entities directly** — leaks fields, couples the contract to the schema.
4. **No max page size** → `?limit=1000000` takes down the DB.
5. **Renaming a field "because it's cleaner"** in a live API.
6. **POST without idempotency** for money, orders, or messages.
7. **Webhook handlers doing slow work synchronously** → provider times out → retries → duplicates.
8. **Verifying signatures on parsed JSON** instead of raw body.
9. **Using `==` for signature comparison** → timing attack.
10. **200 OK for errors** (topic 03).

## Performance considerations

- Cursor pagination keeps deep pages `O(log n)`; offset is `O(offset)`.
- Avoid N+1 at the API level: let clients fetch related data in one call (`?include=items`) or use GraphQL dataloaders.
- Use HTTP caching for GETs (`ETag`, `Cache-Control`); conditional requests (`If-None-Match` → 304) save bandwidth.
- Compression (gzip/br) for large JSON; but don't compress tiny responses.
- Async (202 + status) for anything that might exceed a few seconds.

## Real-world applications

- **Your projects:** TerraSight's frozen API contract shared between frontend and backend (your TerraSight project notes); aiagent's webhook dedup and idempotent order creation for Instagram/WhatsApp (your aiagent project notes); Sajawat's payment provider integration (your Sajawat project notes) — check whether its payment webhook verifies signatures on the raw body.
- Stripe: idempotency keys, date-based versioning, signed webhooks with timestamp — the reference design.
- GitHub: cursor pagination via `Link` headers; webhook `X-Hub-Signature-256`.

## Interview insight

- "Which HTTP methods are idempotent? Why does it matter?" → retries.
- "Design the API for X" → resources, methods, status codes, pagination, auth, errors, idempotency, versioning. Say each word.
- "How do you prevent a double charge if the client retries?" → idempotency key + unique constraint + stored response.
- "How would you secure a webhook endpoint?" → HMAC on raw body, timestamp window, constant-time compare, dedup by event ID, async processing.
- "Is adding a field breaking?" → usually not, *if* clients ignore unknown fields; adding an enum value can be.

## Research insight

- **Fielding, "Architectural Styles and the Design of Network-based Software Architectures" (PhD thesis, 2000)** — chapter 5 defines REST. Most "REST" APIs aren't, by his definition; know the constraints (stateless, cacheable, uniform interface…).
- **RFC 9110 (HTTP Semantics, 2022)** — authoritative definitions of safe/idempotent methods and status codes.
- **IETF draft "The Idempotency-Key HTTP Header Field"** (httpapi WG) — standardisation of the pattern.
- **Open problems:** automated breaking-change detection in API diffs; contract testing at scale (topic 10); safe evolution of event schemas.

## Summary

- An API is a **contract**; anything in it is public and hard to change.
- Nouns + methods with correct semantics; honest status codes; consistent error envelope.
- Cursor pagination with max limits; whitelisted filters/sorts.
- **POST needs idempotency keys** for anything with real-world effects.
- Webhooks: verify raw-body HMAC + timestamp, ack fast, dedup, tolerate disorder.
- Additive changes are safe; renames/removals/tightening are breaking → version and deprecate.

## Quiz

1. Is `PATCH /users/1 {"loginCount": {"$inc": 1}}` idempotent? Is `PUT /users/1 {…full object…}`?
   <details><summary>Hint</summary>Apply each twice and compare the final state.</details>
2. Why must the idempotency record and the business write ideally commit in the same transaction?
   <details><summary>Hint</summary>Crash the process between the two writes. What does the retry see?</details>
3. Which of these are breaking: add optional request field; make it required; add response field; remove a response field; add a new enum value to `status`?
   <details><summary>Hint</summary>Think about an old client that switches on `status`.</details>
4. Why is offset pagination slow at page 10,000, and why can it show duplicates?
   <details><summary>Hint</summary>What does the DB do with the first 499,950 rows? What if a new row is inserted while the user pages?</details>
5. A webhook handler parses JSON then verifies `HMAC(JSON.stringify(body))`. What breaks?
   <details><summary>Hint</summary>Is serialisation guaranteed to reproduce the exact original bytes?</details>

## Challenge

Write an **OpenAPI spec** (YAML) for a small "orders" API: create (idempotent), get, list (cursor pagination, filter by status, sort by createdAt), cancel (as a sub-resource command), plus an `order.paid` webhook you *send*. Include error responses using your topic-03 envelope. Then implement just `POST /orders` with the idempotency middleware and write a test that sends the same key twice concurrently. Bring spec + code + test.

## Explain it back (Feynman check)

Explain the lift-button analogy to a friend, then explain exactly how the server knows a retried payment is a retry and not a new payment — and what happens if the client reuses the key with a different amount.

## Mastery checklist

- [ ] I can name the safe/idempotent HTTP methods and explain why it matters.
- [ ] I design resource-oriented endpoints with correct status codes.
- [ ] I can implement cursor pagination with whitelisted filters/sorts and a max limit.
- [ ] I can implement idempotency keys end to end and explain the crash cases.
- [ ] I can secure, ack, and dedup webhooks.
- [ ] I can classify any change as breaking or not.
- [ ] I've completed the OpenAPI challenge.
