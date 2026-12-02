# 07 — Security Engineering

> **Prerequisites:** 03 (no leaks in errors), 05 (data access), 06 (API surface), basic HTTP/cookies.
> **Connects to:** 14 (privacy), 17 (multi-tenancy, SSO, RBAC/ABAC), 13 (secrets in deployment, supply chain), 12 (security audit logs).
>
> **Learning objectives** — after this topic you can:
> 1. Distinguish authentication from authorization and implement both correctly.
> 2. Explain and prevent injection, XSS, CSRF, SSRF, and broken object-level authorization (IDOR/BOLA).
> 3. Store passwords and secrets correctly.
> 4. Threat-model a feature with STRIDE.
> 5. Enforce tenant isolation at the data-access boundary.

---

## Goal

Build systems where security is a **property of the architecture** — enforced at boundaries, defaulting to deny, and robust to developer mistakes — not a checklist bolted on before launch.

## Why it matters (Motivation)

A single authorization bug can expose every customer's data. Security failures are uniquely bad because they're **adversarial**: bugs that would happen once a year by accident get triggered deliberately, at scale, by someone searching for them. And unlike outages, breaches can't be "rolled back" — leaked data stays leaked, and in India the DPDP framework (topic 14) attaches legal consequences.

## Intuition

### Explain like I'm 12
A school has a front gate (who are you? — *authentication*) and classroom doors (are you allowed in *this* room? — *authorization*). A great front gate is useless if every classroom is unlocked. And the doors have to be checked by the school, not by the kids — "I promise I'm allowed" isn't proof.

### Analogy: a hotel
- Your key card proves you're a guest (**authN**).
- It opens *your* room only (**authZ, object-level**).
- The pool is open to guests, the kitchen to staff (**RBAC**).
- The card stops working at checkout (**session expiry/revocation**).
- A guest who writes a different room number on their card still can't get in — because the *door* checks, not the card's text (**server-side enforcement**).

### Mental model: trust boundaries
```
  UNTRUSTED                │ TRUST BOUNDARY │            TRUSTED (but still least privilege)
  browser, mobile app,     │  validate      │  services ── DB (least-priv role)
  partner, webhook,        │  authenticate  │      │
  uploaded file, URL       │  authorize     │      └── secrets from vault/env, never code
  in a request             │  rate-limit    │
```
Everything crossing the boundary is hostile until proven otherwise — including data *from your own DB* if a user wrote it (stored XSS).

### One memorable example
`GET /api/invoices/1043` returns your invoice. Change it to `/1044` — and you see another company's invoice. That's **BOLA/IDOR**, the #1 item on the OWASP API Security Top 10. The login worked perfectly; the server just never asked "does *this* invoice belong to *this* caller's tenant?"

## Theory

### 1. Authentication (who are you?)
- **Passwords:** hash with a slow, salted, memory-hard function — **Argon2id** (preferred), scrypt, or bcrypt. Never MD5/SHA-x alone. Follow NIST SP 800-63B: length over complexity rules, check against breached-password lists, no forced periodic rotation.
- **MFA:** TOTP or WebAuthn/passkeys (phishing-resistant).
- **Sessions:** server-side session ID in a cookie (`HttpOnly; Secure; SameSite=Lax/Strict`) — easy to revoke. **JWTs:** stateless, short-lived access token + rotating refresh token; revocation needs a denylist or short expiry. Validate `alg` (never `none`), signature, `exp`, `iss`, `aud`.
- **OAuth 2.0** = delegated *authorization*; **OpenID Connect** = authentication layer on top (ID token). Use Authorization Code + PKCE for browser/mobile.
- **Account events:** after password change / role change / suspension → invalidate other sessions.
- **Brute force:** rate-limit per account *and* per IP; progressive delays; generic "invalid credentials" messages.

### 2. Authorization (may you do this?)
- **RBAC:** permissions via roles (`ADMIN`, `SUPPORT`).
- **ABAC:** rules over attributes (`user.dept == doc.dept && time in business hours`).
- **ReBAC:** relationships ("editor of the folder containing the doc") — Google Zanzibar style.
- **Object-level checks on every access** — the one most often missed.
- **Deny by default.** A route without an explicit policy should be inaccessible.
- **Enforce at the data-access boundary** — scope queries by tenant/owner, so forgetting a check returns *nothing* rather than *everything*.

### 3. OWASP-class vulnerabilities

| Vuln | What it is | Defence |
|---|---|---|
| **Injection** (SQL, NoSQL, command, LDAP) | Untrusted data interpreted as code | Parameterised queries; never string-concat SQL; avoid shell; validate types (Mongo: reject objects where strings expected — `{"$ne": null}`) |
| **XSS** | Untrusted data rendered as HTML/JS in a browser | Output encoding (React escapes by default — beware `dangerouslySetInnerHTML`), sanitise rich HTML (DOMPurify), Content-Security-Policy |
| **CSRF** | Browser sends cookies with a forged cross-site request | `SameSite` cookies, CSRF tokens, check `Origin`; not needed for pure bearer-token APIs |
| **SSRF** | Server fetches an attacker-chosen URL (e.g. cloud metadata `169.254.169.254`) | Allow-list destinations, resolve and block private IP ranges, no redirects, separate egress |
| **Broken access control / BOLA** | Missing object/tenant checks | Scoped queries, policy layer, tests per role |
| **Mass assignment** | Client sets fields it shouldn't (`role: "admin"`) | Strict input schemas, explicit field mapping |
| **Path traversal** | `../../` in file names | Generate server-side file names; resolve and verify path stays inside base dir |
| **Security misconfiguration** | Debug on, default creds, `CORS *` with credentials | Secure defaults, config review |
| **Vulnerable dependencies** | Known CVEs in libs | Lockfiles, `npm audit`/Dependabot/Renovate, SBOM, pin & review |

### 4. Data protection
- **In transit:** TLS everywhere (incl. internal), HSTS.
- **At rest:** disk/DB encryption (usually managed); application-level encryption for especially sensitive fields; keys in a KMS.
- **Hashing ≠ encryption:** hash what you only need to verify (passwords); encrypt what you need to read back.

### 5. Secrets management
Never in source code or images. Inject via env/secret manager (AWS Secrets Manager, GCP Secret Manager, Vault). Rotate; scope per environment; never log; scan repos (gitleaks, GitHub secret scanning).

### 6. Least privilege & infrastructure
DB user for the app can't `DROP`; services get only the IAM permissions they need; private networks for DBs; admin interfaces behind SSO/VPN.

### 7. Threat modelling — STRIDE
For each component/data flow ask: **S**poofing (identity), **T**ampering (integrity), **R**epudiation (audit), **I**nformation disclosure, **D**enial of service, **E**levation of privilege. Four questions (Shostack): *What are we building? What can go wrong? What are we going to do about it? Did we do a good job?*

### 8. Supply chain
Lockfiles, verified registries, minimal dependencies, provenance (SLSA, Sigstore signatures), review install scripts, pin CI actions by SHA.

## Example

Threat-model "upload a profile photo":

| STRIDE | Threat | Mitigation |
|---|---|---|
| S | Upload as another user | Auth required; owner = session user, not request field |
| T | Overwrite someone else's file via path `../` | Server-generated UUID filename; storage key never from client |
| R | User denies uploading offensive image | Audit log (user, time, object key, hash) |
| I | Image EXIF leaks GPS location | Strip metadata on processing |
| D | 2 GB upload, decompression bomb | Size limit at proxy + app; image dimension limits; process async |
| E | Upload `.html`/`.svg` with script, served from your domain → XSS | Validate magic bytes, re-encode image, serve from separate domain with `Content-Disposition` and correct `Content-Type` |

## Implementation

Tenant-scoped data access — make the safe path the only path:

```ts
// Every repository is constructed WITH the caller's context. No unscoped query exists.
export function invoiceRepo(ctx: { tenantId: string; userId: string }) {
  return {
    async get(id: string) {
      const { rows } = await db.query(
        "SELECT * FROM invoices WHERE id = $1 AND tenant_id = $2",   // parameterised + scoped
        [id, ctx.tenantId]);
      if (!rows[0]) throw new NotFoundError("INVOICE_NOT_FOUND");    // 404, not 403: don't confirm existence
      return rows[0];
    },
  };
}
```

Defence in depth with Postgres **Row-Level Security**:

```sql
ALTER TABLE invoices ENABLE ROW LEVEL SECURITY;
ALTER TABLE invoices FORCE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON invoices
  USING (tenant_id = current_setting('app.tenant_id')::uuid);
-- per request/transaction:  SELECT set_config('app.tenant_id', $1, true);
-- app connects as a role WITHOUT BYPASSRLS. Forgetting a WHERE now returns 0 rows, not all rows.
```

Password hashing and constant-time verify:

```ts
import argon2 from "argon2";
export const hashPassword = (pw: string) => argon2.hash(pw, { type: argon2.argon2id });
export const verifyPassword = (hash: string, pw: string) => argon2.verify(hash, pw);
```

Secure cookie:

```ts
res.cookie("sid", sessionId, { httpOnly: true, secure: true, sameSite: "lax", path: "/", maxAge: 8 * 3600_000 });
```

Path-traversal-safe file access:

```ts
import path from "node:path";
const BASE = path.resolve("/srv/uploads");
export function safeResolve(name: string) {
  const p = path.resolve(BASE, name);
  if (!p.startsWith(BASE + path.sep)) throw new AppError("INVALID_PATH", 400, "Invalid file name.");
  return p;
}
// Better still: never accept a name — generate `${randomUUID()}.jpg` yourself.
```

## Common mistakes (where beginners get confused)

1. **Authentication ≠ authorization.** A valid token proves identity, not permission for *this* object.
2. **Authorization only in the UI** (hidden buttons).
3. **Hardcoded secrets** — e.g. track_project's JWT secret in `auth.py:17` (your track_project project notes). Anyone with the repo can mint tokens for any user.
4. **`CORS: *`** combined with credentials, or reflecting any Origin — your watch-list item #1.
5. **Rolling your own crypto** or using fast hashes for passwords.
6. **Long-lived JWTs with no revocation** — a stolen token works for weeks.
7. **Detailed login errors** ("no such user" vs "wrong password") → account enumeration.
8. **Logging tokens, passwords, or full request bodies.**
9. **Trusting `X-Forwarded-For`** without configuring trusted proxies — rate limits become bypassable.
10. **Thinking HTTPS makes the app secure.** TLS protects the pipe, not the logic.

## Performance considerations

- Password hashing is **deliberately slow** (~50–250 ms); size the cost so login stays acceptable but brute force is expensive. Rate-limit login so attackers can't use it as a CPU DoS.
- Authorization checks on hot paths: cache *policies* (not decisions about data that changes) or use RLS so the DB does it in the same query.
- JWT verification is cheap (no DB call) — that's its advantage, traded against revocation difficulty.
- WAF/rate limiting at the edge protects origin capacity.

## Real-world applications

- **Your projects:** track_project's two security bugs (hardcoded JWT secret; upload path traversal at `main.py:86`) are your hands-on exercises (your track_project project notes). Sajawat's Argon2id, RBAC, pinned CORS allow-list and secret guards (your Sajawat project notes) are your reference implementation. TerraSight's service-role key isolation (your TerraSight project notes).
- Many major breaches were BOLA (change an ID in the URL), exposed cloud metadata via SSRF, or leaked credentials in public repos — not exotic exploits.
- Supabase/Postgres RLS is widely used for exactly the tenant-isolation pattern above.

## Interview insight

- "Session cookies vs JWT?" → revocation, storage, CSRF vs XSS exposure, statelessness.
- "How do you store passwords?" → Argon2id/bcrypt, salt, cost, never encrypt, breached-password check.
- "How do you ensure tenant A never sees tenant B's data?" → scoped repositories + RLS + tests + 404 on miss.
- "Explain CSRF and why SameSite cookies help." / "What is SSRF?"
- "Threat-model this feature" — use STRIDE out loud.

## Research insight

- **Saltzer & Schroeder, "The Protection of Information in Computer Systems" (1975)** — least privilege, fail-safe defaults, complete mediation, economy of mechanism. Still the best principles list.
- **OWASP Top 10, OWASP API Security Top 10 (2023), OWASP ASVS** — practical verification standards.
- **NIST SP 800-63B** — digital identity/password guidance.
- **Pang et al., "Zanzibar: Google's Consistent, Global Authorization System" (USENIX ATC 2019)** — relationship-based authorization at scale.
- **Shostack, *Threat Modeling: Designing for Security*.**
- **Open problems:** authorization correctness verification (proving no BOLA exists); supply-chain integrity; securing LLM-integrated apps (prompt injection is an injection class with no complete fix yet — relevant to your aiagent and personal-cfo work).

## Summary

- AuthN = identity; AuthZ = permission, **per object, every time**.
- Deny by default; enforce at the data boundary (scoped queries, RLS).
- Parameterise queries, encode output, use SameSite cookies, block SSRF, strict schemas.
- Argon2id for passwords; secrets from a manager, never code; TLS everywhere.
- Threat-model with STRIDE; manage dependencies as attack surface.

## Quiz

1. Explain why `GET /invoices/:id` with a valid JWT can still be a critical vulnerability.
   <details><summary>Hint</summary>The token answers "who". What question did nobody ask?</details>
2. When should a forbidden object return 404 rather than 403?
   <details><summary>Hint</summary>What does a 403 confirm to an attacker enumerating IDs?</details>
3. Why does `SameSite=Lax` mitigate most CSRF? Which requests does it still allow cross-site?
   <details><summary>Hint</summary>Top-level navigations with "safe" methods.</details>
4. A user changes their password. What must happen to their other sessions, and how do you implement that with JWTs?
   <details><summary>Hint</summary>Token version / issued-at check against a per-user value.</details>
5. Your app fetches a user-supplied image URL to create a thumbnail. What's the attack, and list three defences.
   <details><summary>Hint</summary>What lives at `169.254.169.254` on most clouds?</details>

## Challenge

**Fix track_project's security bugs yourself.** (1) Move the JWT secret to environment config, fail startup if missing, and rotate it. (2) Fix the upload path traversal: server-generated names, size limit, content-type verification by magic bytes. (3) Write a STRIDE table for the upload + auth flow. (4) Write one test per bug that would have caught it (an exploit test). Bring the diff, STRIDE table and tests.

## Explain it back (Feynman check)

Using the hotel analogy, explain to a 12-year-old the difference between the key card working and the key card opening the right room. Then explain to an interviewer exactly where in your code the "right room" check lives and why putting it in the repository layer is safer than in each controller.

## Mastery checklist

- [ ] I can explain and implement authN and authZ separately.
- [ ] I can explain and defend against injection, XSS, CSRF, SSRF, BOLA, mass assignment, path traversal.
- [ ] I hash passwords with Argon2id/bcrypt and know why.
- [ ] I never put secrets in code; I can describe a rotation process.
- [ ] I can threat-model a feature with STRIDE.
- [ ] I enforce tenant isolation in the data layer (scoped repos and/or RLS).
- [ ] I've fixed track_project's two vulnerabilities with exploit tests.
