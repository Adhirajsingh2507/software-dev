# 17 — Enterprise-Specific Engineering Considerations

> **Prerequisites:** 05, 06, 07 (especially authorization and tenant isolation), 09 (RPO/RTO), 12 (audit logs), 14 (retention, export).
> **Connects to:** everything — this topic is what organisations *buying* your software ask about.
>
> **Learning objectives** — after this topic you can:
> 1. Compare multi-tenancy models (shared schema, schema-per-tenant, database-per-tenant) and choose one.
> 2. Design RBAC/ABAC permissions, audit trails, and approval workflows.
> 3. Explain SSO (SAML/OIDC) and SCIM provisioning at an implementation level.
> 4. Handle tenant-specific configuration, localisation, accessibility, data export, and backward compatibility.
> 5. Translate business continuity needs into RPO/RTO targets and architecture.

---

## Goal

Understand the capabilities that turn a working product into one **large organisations can adopt, govern, and trust** — and design them in early enough that adding them isn't a rewrite.

## Why it matters (Motivation)

Enterprise buyers don't just evaluate features. Their security, IT, legal, and procurement teams ask:
- "Can our users log in with our identity provider?" (SSO)
- "When someone leaves, are they removed automatically?" (SCIM)
- "Who changed this record, and when?" (audit)
- "Can department A see department B's data?" (permissions, tenant isolation)
- "Where is our data stored, how long, and can we export it?" (residency, retention, export)
- "What happens if your region goes down?" (RPO/RTO)
- "Will your next release break our integration?" (backward compatibility)

Missing any of these can block a deal regardless of how good the product is. And several of them — tenancy model, permission model, audit — are **architectural** and painful to retrofit.

## Intuition

### Explain like I'm 12
Selling lemonade to a friend: hand them a cup. Selling lemonade to a whole school: now you need to know which class ordered what, who's allowed to order for the class, a record of every order, the ability for the school to use its own ID cards, and a promise about what happens if your stand closes for a day.

### Analogy: an office building
- **Multi-tenancy:** many companies in one building. Shared lifts and lobby (infrastructure), but locked floors (isolation). Some tenants want their own building (database-per-tenant).
- **SSO:** your company ID badge opens the building — no separate building key.
- **SCIM:** HR tells building security when someone joins or leaves, automatically.
- **RBAC/ABAC:** badges open specific floors (role), or doors open only during work hours for your department (attributes).
- **Audit trail:** the security desk's sign-in book and CCTV.
- **Disaster recovery:** the fire plan and the backup office across town.

### Mental model: the tenant context flows everywhere
```
 request ─► identify tenant (SSO/subdomain/token claim)
              │
              ▼  tenantCtx { tenantId, userId, roles, region, config, locale }
   authz ─► queries (scoped/RLS) ─► cache keys ─► jobs ─► logs/metrics ─► audit ─► exports
   Every layer receives the tenant context. A layer without it is a cross-tenant leak waiting to happen.
```

### One memorable example
A cache key `report:monthly-summary` (no tenant ID). Tenant A requests it first; tenant B gets tenant A's financial summary from cache. Every individual component worked; the tenant context just didn't reach the cache layer. Enterprise engineering is the discipline of making that context reach *everything*.

## Theory

### 1. Multi-tenancy models

| Model | Isolation | Cost/ops | Per-tenant customisation | Typical use |
|---|---|---|---|---|
| **Shared DB, shared schema** (`tenant_id` column + RLS) | Logical | Cheapest, simplest ops | Low | Most SaaS; default |
| **Schema-per-tenant** | Stronger logical | Migrations × N schemas | Medium | Mid-size B2B |
| **Database-per-tenant** | Physical | Highest; fleet management | High (version, region, backup per tenant) | Large/regulated customers, residency |
| **Hybrid** | Mixed | Medium | Per tier | Pool small tenants, silo enterprise ones |

Also: the **noisy-neighbour** problem — one tenant's heavy usage degrades others → per-tenant rate limits, quotas, queue fairness, bulkheads.

### 2. Authorization models (from topic 07, deeper)
- **RBAC:** roles → permissions. Tenants often need **custom roles**. Model as `roles`, `permissions`, `role_permissions`, `user_roles(tenant_id)`.
- **ABAC:** policies over attributes (user dept, resource owner, amount, time). Good for rules like "managers approve expenses < ₹50k in their department".
- **ReBAC:** relationships (owner/editor/viewer of folder → inherited by documents).
- Centralise decisions in a **policy layer** (`can(user, action, resource)`) — e.g. CASL, Oso, Cerbos, OpenFGA — rather than scattering `if (user.role === "admin")`.

### 3. Audit trails
Who (actor + on-behalf-of for impersonation), what (action + before/after or diff), which resource, when, from where (IP, user agent), outcome, request ID. Append-only, tamper-evident (hash chaining or WORM storage), tenant-scoped, exportable, retained per policy. Covers admin actions, permission changes, data exports, login events, and access to sensitive data.

### 4. Approval workflows
Multi-step authorisation (maker-checker): request → approve/reject by authorised user (≠ requester) → execute. Model as an explicit **state machine** with guarded transitions (topic 08), timeouts/escalation, delegation, and an audit record of every transition.

### 5. SSO
- **SAML 2.0:** XML assertions, common in older enterprise IdPs (Okta, Azure AD/Entra ID, ADFS). Validate signatures, audience, recipient, time window; beware XML signature wrapping attacks — use a mature library.
- **OIDC:** OAuth 2.0-based, JSON/JWT ID tokens; Authorization Code + PKCE. Simpler, modern default.
- **Domain-based routing:** user enters `@acme.com` → redirect to Acme's IdP. **JIT provisioning** creates users at first login.
- Enforce SSO per tenant (disable password login for SSO tenants).

### 6. SCIM (System for Cross-domain Identity Management)
RFC 7643/7644: a REST API *you expose* so the customer's IdP can create, update, deactivate users and groups automatically. Critical for **deprovisioning** — when an employee leaves, their access must end immediately (and active sessions revoked).

### 7. Data export & portability
Customers expect bulk export (CSV/JSON, API) of their data — for portability, compliance (topic 14), and exit. Export is async (topic 16), tenant-scoped, permission-checked, audit-logged, delivered via expiring signed URLs.

### 8. Retention & residency
Configurable retention per tenant (some must keep 7 years, some must delete after 90 days); legal holds. Residency: per-tenant region (often requires DB-per-tenant or regional cells).

### 9. Localisation (i18n/l10n)
Externalised strings; ICU message format (plurals, gender); locale-aware dates, numbers, currencies (`Intl.*`); time zones per user/tenant; right-to-left support; never concatenate translated strings. Store money as minor units + currency code.

### 10. Accessibility
WCAG 2.2 AA is the common contractual bar (and legally required in many public-sector contexts). Semantic HTML, keyboard navigation, focus management, labels, contrast, screen-reader testing. Enterprises run accessibility audits before purchase.

### 11. Tenant-specific configuration
Feature entitlements by plan, per-tenant feature flags, custom fields, branding, IP allow-lists, session timeouts, password policy. Store as validated, versioned config; cache with tenant-scoped keys; audit changes.

### 12. Backward compatibility
Enterprise integrations are built once and expected to work for years: versioned APIs, long deprecation windows, changelogs, sandbox environments, webhooks with stable schemas (topic 06).

### 13. Disaster recovery — RPO/RTO
- **RPO** (Recovery Point Objective): max acceptable data loss, in time. RPO 5 min ⇒ continuous WAL archiving/replication.
- **RTO** (Recovery Time Objective): max acceptable downtime. RTO 1 h ⇒ automated infrastructure (IaC), rehearsed runbooks, warm standby.
- Tighter targets cost more (multi-region active-active is expensive and complex). These must be **explicit business decisions**, written in contracts/SLAs, and **tested** in drills.

### 14. Administration
Admin consoles for tenant admins (users, roles, SSO config, audit viewer, exports) and for your internal support (impersonation with consent + audit, tenant health, feature toggles) — with strict least privilege.

## Example

Expense-approval feature for a 5,000-employee customer:
- **Tenancy:** shared schema + RLS; this enterprise is on the "dedicated DB" tier for residency in India.
- **AuthN:** OIDC SSO with their Entra ID; SCIM syncs users and the `Finance` group.
- **AuthZ (ABAC):** submit own expenses; managers approve reports of direct reports < ₹50k; finance approves ≥ ₹50k; approver ≠ submitter.
- **Workflow:** `DRAFT → SUBMITTED → MANAGER_APPROVED → FINANCE_APPROVED → PAID` (+ `REJECTED`, `ESCALATED` after 72 h).
- **Audit:** every transition, with actor and reason; exportable for their auditors.
- **Localisation:** amounts in INR with Indian digit grouping (₹1,23,456.00), dates in IST.
- **Config:** tenant sets approval thresholds; changes audited.
- **DR:** contract RPO 15 min / RTO 4 h; quarterly restore drill.

## Implementation

Policy layer (single place for decisions):

```ts
type Action = "expense:submit" | "expense:approve" | "expense:view";
interface Subject { userId: string; tenantId: string; roles: string[]; managerOf: Set<string>; }

export function can(s: Subject, action: Action, e: Expense, cfg: TenantConfig): boolean {
  if (e.tenantId !== s.tenantId) return false;                           // tenant isolation first, always
  switch (action) {
    case "expense:view":
      return e.submitterId === s.userId || s.managerOf.has(e.submitterId) || s.roles.includes("FINANCE");
    case "expense:approve":
      if (e.submitterId === s.userId) return false;                      // segregation of duties
      if (e.amountPaise >= cfg.financeThresholdPaise) return s.roles.includes("FINANCE");
      return s.managerOf.has(e.submitterId);
    case "expense:submit":
      return e.submitterId === s.userId;
  }
}
```

Guarded state transition + audit in one transaction:

```ts
export async function approve(ctx: TenantCtx, expenseId: string) {
  await db.tx(async tx => {
    const e = await expenses(tx, ctx).getForUpdate(expenseId);           // scoped + row lock
    if (!can(ctx.subject, "expense:approve", e, ctx.config)) throw new NotFoundError("EXPENSE_NOT_FOUND");
    const next = e.status === "SUBMITTED" && e.amountPaise < ctx.config.financeThresholdPaise ? "MANAGER_APPROVED"
               : e.status === "MANAGER_APPROVED" ? "FINANCE_APPROVED" : null;
    if (!next) throw new ConflictError("INVALID_TRANSITION");
    await tx.query("UPDATE expenses SET status=$2 WHERE id=$1 AND status=$3", [e.id, next, e.status]);
    await audit(tx, ctx, { action: "expense.approved", resource: `expense:${e.id}`, before: e.status, after: next });
  });
}
```

Append-only, tamper-evident audit table:

```sql
CREATE TABLE audit_log (
  id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  tenant_id   uuid NOT NULL,
  actor_id    uuid,
  on_behalf_of uuid,                               -- impersonation
  action      text NOT NULL,
  resource    text NOT NULL,
  before      jsonb,
  after       jsonb,
  ip          inet,
  request_id  text,
  occurred_at timestamptz NOT NULL DEFAULT now(),
  prev_hash   bytea,
  hash        bytea NOT NULL                       -- sha256(prev_hash || row content) → chain
);
REVOKE UPDATE, DELETE ON audit_log FROM app_user;  -- the app can only append
```

Tenant-scoped cache keys (never again the "monthly-summary" bug):

```ts
const key = (ctx: TenantCtx, ...parts: string[]) => ["t", ctx.tenantId, ...parts].join(":");
await cache.get(key(ctx, "report", "monthly-summary"));
```

Locale-aware formatting:

```ts
new Intl.NumberFormat("en-IN", { style: "currency", currency: "INR" }).format(12345600 / 100); // ₹1,23,456.00
new Intl.DateTimeFormat("en-IN", { dateStyle: "medium", timeStyle: "short", timeZone: "Asia/Kolkata" }).format(d);
```

## Common mistakes (where beginners get confused)

1. **Adding `tenant_id` later.** Retrofitting tenancy touches every table, query, cache key, job, and file path. Start multi-tenant if you might sell to organisations.
2. **Tenant context missing from caches, jobs, file storage, search indexes, or logs.**
3. **Hardcoded roles** (`if (role === "admin")`) when tenants need custom roles.
4. **Mutable audit logs**, or audit only for some actions.
5. **Approver = requester** allowed (no segregation of duties).
6. **SSO without SCIM** → departed employees keep access until someone notices.
7. **Hand-rolled SAML parsing** → signature-wrapping vulnerabilities.
8. **Concatenated translated strings, local-time storage, currency as floats.**
9. **RPO/RTO promised in a contract but never tested.**
10. **Internal support "god mode"** without audit or consent.

## Performance considerations

- Shared-schema tenancy: composite indexes **lead with `tenant_id`**; RLS policies must be index-friendly.
- Noisy neighbours: per-tenant rate limits, per-tenant queue fairness, and query timeouts.
- Very large tenants may need their own partition or database ("silo the whales").
- Policy checks per row on list endpoints can be expensive — push filters into SQL (RLS or generated WHERE clauses) rather than filtering in app memory.
- Audit writes on every action add write load — batch or stream them, but never drop them.

## Real-world applications

- **Your projects:** aiagent is explicitly **multi-tenant** (your aiagent project notes) — check that tenant context reaches every cache, job, and log. Sajawat's admin + CRM with RBAC (your Sajawat project notes) is the start of an enterprise admin surface; its next steps would be audit logs and approval flows (e.g. refunds above a threshold).
- Slack, Atlassian, GitHub all gate SSO/SCIM/audit-log features behind enterprise plans — evidence of how much buyers value them.
- Postgres RLS + `tenant_id` is the common shared-schema pattern (used by Supabase-based products).

## Interview insight

- "Design a multi-tenant SaaS" → tenancy model trade-offs, isolation enforcement, noisy neighbours, per-tenant config, migration strategy.
- "How would you implement audit logging?" → append-only, actor/before/after/request ID, tamper evidence, retention.
- "How does SSO work?" → walk through OIDC Authorization Code + PKCE, or SAML assertion validation.
- "What's SCIM and why do enterprises need it?" → deprovisioning.
- "What's the difference between RPO and RTO? How would you achieve RPO 1 min, RTO 15 min?"

## Research insight

- **Sandhu et al., "Role-Based Access Control Models" (IEEE Computer, 1996)** — the RBAC96 model.
- **NIST SP 800-162, "Guide to Attribute Based Access Control (ABAC)" (2014).**
- **Pang et al., "Zanzibar" (USENIX ATC 2019)** — ReBAC at Google scale; inspired OpenFGA, SpiceDB.
- **RFC 7643 / 7644 (SCIM 2.0)**; **OpenID Connect Core 1.0**; **OASIS SAML 2.0**.
- **Chong, Carraro & Wolter, "Multi-Tenant Data Architecture" (Microsoft, 2006)** — the classic comparison of tenancy models.
- **WCAG 2.2 (W3C, 2023).**
- **Open problems:** verifying authorization policy correctness; cell-based architectures for blast-radius isolation; per-tenant data residency without fleet explosion.

## Summary

- Enterprise readiness = tenancy, permissions, audit, SSO/SCIM, export, retention/residency, localisation, accessibility, configuration, compatibility, DR, administration.
- Tenant context must reach **every** layer: queries, caches, jobs, files, logs, exports.
- Centralise authorization in a policy layer; support custom roles and attribute rules; enforce segregation of duties.
- Audit logs are append-only, complete, tamper-evident, and exportable.
- SSO for login; SCIM for lifecycle — deprovisioning is the point.
- RPO/RTO are business decisions that must be engineered and tested.

## Quiz

1. Compare shared-schema vs database-per-tenant on isolation, cost, migrations, and residency.
   <details><summary>Hint</summary>Four rows, two columns. Where does "run migrations 3,000 times" appear?</details>
2. List five places tenant context must reach besides SQL queries.
   <details><summary>Hint</summary>The mental-model diagram.</details>
3. Why is SCIM more important for security than SSO alone?
   <details><summary>Hint</summary>What happens to a fired employee's existing sessions and accounts?</details>
4. Name two properties that make an audit log trustworthy to an external auditor.
   <details><summary>Hint</summary>Can the app change history? Can anyone detect if it did?</details>
5. A customer contract says RPO 15 min, RTO 4 h. What's the minimum you must have and prove?
   <details><summary>Hint</summary>Continuous backup/replication; automated restore; a drill with measured time.</details>

## Challenge

Design (document + partial implementation) **enterprise readiness for aiagent**: (1) choose and justify the tenancy model; (2) a permission model with ≥ 3 roles and one ABAC rule, implemented as a `can()` policy function with tests per role; (3) an append-only audit log with hash chaining; (4) a tenant-scoped cache-key helper and a test proving no cross-tenant cache hits; (5) a one-page SSO/SCIM integration plan (which flows, which libraries, deprovisioning behaviour); (6) proposed RPO/RTO with justification. Bring the doc, code and tests.

## Explain it back (Feynman check)

Explain the office-building analogy to a 12-year-old (floors, badges, HR telling security). Then explain to an interviewer the "cache key without tenant ID" bug and three architectural defences against that class of bug.

## Mastery checklist

- [ ] I can choose a multi-tenancy model and defend it.
- [ ] I carry tenant context through every layer by design.
- [ ] I can design RBAC with custom roles plus ABAC rules in a central policy layer.
- [ ] I can implement append-only, tamper-evident audit logs.
- [ ] I can explain SSO (OIDC/SAML) and SCIM flows.
- [ ] I handle i18n (money, dates, time zones) and know the accessibility bar.
- [ ] I can turn RPO/RTO into architecture and a test plan.
- [ ] I've completed the aiagent enterprise-readiness challenge.
