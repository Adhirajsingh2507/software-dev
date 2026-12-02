# 14 — Data Privacy, Compliance, and Governance

> **Prerequisites:** 05 (data modelling, retention), 07 (access control, encryption), 12 (audit logs).
> **Connects to:** 17 (data retention, export, residency for enterprise customers), 21 (the "delete a user" case study).
>
> **Learning objectives** — after this topic you can:
> 1. Classify data by sensitivity and apply data minimisation.
> 2. Explain the core obligations common to modern privacy laws (purpose, consent, rights, security, breach notification), with India's DPDP framework as the primary example.
> 3. Design consent, retention, deletion, export, and access-control mechanisms into a system.
> 4. Identify privacy risks such as re-identification and data leaking through logs, backups, and third parties.

> ⚠️ **Not legal advice.** Laws change and details depend on your country, sector, and data. Use this to ask the right questions; confirm obligations with the current legal text or counsel.

---

## Goal

Treat personal data as a **liability you hold on someone else's behalf**: collect the minimum, use it only for stated purposes, protect it, honour people's rights over it, and be able to prove all of that.

## Why it matters (Motivation)

- **People:** leaked data harms real people — fraud, harassment, discrimination — and can't be un-leaked.
- **Law:** India's **Digital Personal Data Protection Act, 2023** (with the DPDP Rules notified in 2025 and phased implementation), the EU's GDPR, and sector rules (RBI for payments, health regulations) impose obligations and significant penalties.
- **Business:** enterprise customers will ask, in security questionnaires and contracts, where data lives, who can access it, how long it's kept, and how it's deleted (topic 17). "We don't know" loses deals.
- **Engineering:** privacy retrofitted later means migrating every table, log, backup, and third-party integration. Designed in, it's mostly schema and process.

## Intuition

### Explain like I'm 12
If a friend lends you their diary to read one page, you read that page, you don't photocopy the whole thing, you don't show it to others, and you give it back when you're done. If they say "I want it back now", you give it back. Personal data is someone else's diary.

### Analogy: a bank safe-deposit box
The bank holds your box but it's *yours*. They log who opens the vault, only let authorised staff in, keep it for as long as you rent it, and hand it over or destroy it when you ask. They can't open it to "improve their services" without asking you.

### Mental model: the data lifecycle
```
 COLLECT ──► USE ──► STORE ──► SHARE ──► RETAIN ──► DELETE
   │          │        │         │          │          │
 minimise   purpose  encrypt   processor   policy    everywhere:
 + notice   limited  + access  contracts   per data  DB, replicas,
 + consent           control   + transfer  class     caches, logs,
                     + audit   rules                 backups, vendors
```
At every arrow, ask: **why do we need this, who can see it, how long, and where else did it go?**

### One memorable example
A company "deletes" a user from the `users` table. But their email is still in: application logs (logged on every request), the analytics warehouse, the email provider's contact list, Redis session cache, error-tracker breadcrumbs, a CSV export someone emailed to sales, and last month's database backups. Deletion is a **distributed systems problem**, not a `DELETE` statement.

## Theory

### 1. Key concepts
- **Personal data / PII:** any data about an identifiable individual (name, email, phone, IP, device ID, location, and combinations that identify someone).
- **Sensitive categories:** financial, health, biometric, children's data, government IDs (Aadhaar, PAN), precise location — higher protection.
- **Data principal / data subject:** the person the data is about. **Data fiduciary / controller:** decides why and how data is processed. **Data processor:** processes on the fiduciary's behalf (your cloud, email provider).
- **Purpose limitation:** use data only for the purpose it was collected for.
- **Data minimisation:** collect and keep only what's necessary.
- **Storage limitation / retention:** delete when no longer needed (unless law requires keeping it).

### 2. Common obligations (DPDP-centred, broadly shared with GDPR)
- **Notice:** tell people what you collect and why, clearly.
- **Consent (or another lawful basis):** free, specific, informed, unambiguous; as easy to withdraw as to give. DPDP introduces **consent managers**.
- **Rights of the data principal:** access/summary of processing, correction, completion, **erasure**, grievance redressal, nominating someone to exercise rights.
- **Security safeguards:** reasonable measures to prevent breaches (topic 07).
- **Breach notification:** notify the regulator (Data Protection Board) and affected individuals.
- **Children's data:** verifiable parental consent; restrictions on tracking/targeted advertising.
- **Significant Data Fiduciaries** (designated by government): extra duties — DPO, audits, impact assessments.
- **Cross-border transfers:** permitted except to restricted countries (DPDP) — but sector regulators may impose localisation (e.g. RBI's payment-data storage requirements).
- **Retention:** erase when the purpose is served or consent is withdrawn, subject to legal retention obligations (tax, accounting, KYC laws may *require* keeping some records).

### 3. Engineering controls
- **Data inventory / classification:** a catalogue of every field, its class (public / internal / confidential / restricted-PII), purpose, owner, retention, where it flows.
- **Access control:** least privilege, just-in-time access for production data, all access audited.
- **Encryption:** in transit and at rest; field-level for the most sensitive; keys in KMS; **crypto-shredding** (destroy a per-user key to render their data unreadable everywhere, including backups).
- **Pseudonymisation:** replace identifiers with tokens; keep the mapping separate. Still personal data (reversible).
- **Anonymisation:** irreversible — much harder than it looks (see research).
- **Consent records:** what was consented to, when, which notice version, how withdrawn.
- **Data subject request (DSR) workflows:** export and erasure pipelines that cover all systems and vendors.
- **Retention jobs:** scheduled deletion/archival per data class; partitions make this cheap.
- **Logs:** redact PII by default (topic 12); shorter retention for logs than for business records.
- **Vendor management:** list of sub-processors, data processing agreements, what data each receives.
- **Privacy by design / DPIA:** assess privacy impact before building high-risk features.

### 4. Data residency
Where data is physically stored and processed. Enterprise and government customers may require in-country storage. Architecture implications: region-pinned databases, per-tenant region routing (topic 17), care with global CDNs/log pipelines/LLM APIs.

## Example

Feature: **"Upload ID document for KYC"**.

| Question | Decision |
|---|---|
| Purpose | Verify identity for payouts (legal KYC requirement) |
| Minimisation | Store verification *result* + document reference; don't extract/store full Aadhaar number if not required; mask where displayed |
| Classification | Restricted (government ID, sensitive) |
| Storage | Private bucket, encrypted with dedicated KMS key, no public URLs, short-lived signed URLs for reviewers only |
| Access | KYC reviewer role only; just-in-time; every view audit-logged |
| Retention | Per applicable KYC/AML rules (confirm the period with compliance), then automatic deletion |
| Third parties | KYC vendor listed as processor with DPA; only necessary fields sent |
| Logs | Never log document contents, numbers, or URLs |
| Erasure request | Erase what's not legally required; record legal-hold reason for what must be kept |
| Breach | Classified as high-impact in incident runbook |

## Implementation

Classify fields in the schema itself (lightweight data catalogue):

```sql
COMMENT ON COLUMN users.email        IS 'class=PII purpose=account,notifications retention=account_lifetime';
COMMENT ON COLUMN users.phone        IS 'class=PII purpose=otp retention=account_lifetime';
COMMENT ON COLUMN kyc_docs.object_key IS 'class=RESTRICTED purpose=kyc retention=legal_kyc_period';
-- A CI script can parse these and fail if a new column has no classification.
```

Consent ledger (append-only):

```sql
CREATE TABLE consent_events (
  id             bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  user_id        uuid NOT NULL,
  purpose        text NOT NULL,            -- 'marketing_email', 'analytics'
  notice_version text NOT NULL,
  action         text NOT NULL CHECK (action IN ('GRANTED','WITHDRAWN')),
  occurred_at    timestamptz NOT NULL DEFAULT now(),
  source         text NOT NULL             -- 'signup_form', 'settings_page', 'consent_manager'
);
-- Current consent = latest event per (user_id, purpose). Never UPDATE/DELETE rows: it's evidence.
```

Erasure as an orchestrated, idempotent, auditable job (preview of topic 21):

```ts
const ERASURE_STEPS = [
  "revokeSessions", "deleteOrAnonymiseProfile", "deleteUploads", "removeFromEmailProvider",
  "removeFromAnalytics", "purgeCaches", "scheduleCryptoShredForBackups", "recordCompletion",
] as const;

export async function processErasure(requestId: string) {
  const req = await erasureRepo.get(requestId);
  for (const step of ERASURE_STEPS) {
    if (req.completedSteps.includes(step)) continue;        // idempotent resume after crash
    await steps[step](req.userId);                           // each step itself idempotent
    await erasureRepo.markStep(requestId, step);
  }
  await audit.log({ action: "ERASURE_COMPLETED", subject: req.userId, requestId }); // keep a minimal record
}
```

Redaction helper for anything leaving the trust boundary (logs, analytics, LLM prompts):

```ts
const EMAIL = /[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}/gi;
const PHONE_IN = /(?:\+91[\s-]?)?[6-9]\d{9}\b/g;
export const redact = (s: string) => s.replace(EMAIL, "[email]").replace(PHONE_IN, "[phone]");
// ponytail: regex redaction is best-effort; structured redaction by field name (topic 12) is the primary control.
```

## Common mistakes (where beginners get confused)

1. **"We'll add privacy later."** Retrofitting means touching every table, log, and integration.
2. **Collecting "just in case."** Every field is liability; ask what purpose it serves.
3. **Deletion = `DELETE FROM users`.** Forgets logs, caches, analytics, vendors, backups, exports.
4. **Treating hashed emails/pseudonymised IDs as anonymous.** They're still personal data if re-linkable.
5. **PII in logs, URLs (query strings end up in logs and referrers), error trackers, and LLM prompts.**
6. **Production data copied to dev/staging** without masking.
7. **Consent as a pre-ticked box** or bundled with terms of service.
8. **No inventory** — you can't protect, export, or delete what you don't know you have.
9. **Ignoring legal retention requirements** — deleting invoices you must keep for tax purposes is also non-compliance.

## Performance considerations

- Field-level encryption prevents DB indexing/search on those fields → use blind indexes (keyed hash) for equality lookups.
- Erasure fan-out across systems should be async (queue/saga, topic 16), not in the request path.
- Partitioning by time makes retention cheap (`DROP PARTITION` vs massive `DELETE`).
- Region pinning can add latency for users far from their data's region — a deliberate trade-off.

## Real-world applications

- **Your projects:** Sajawat stores customer names, addresses, phones, and order history, and has a CRM (your Sajawat project notes) — a prime candidate for a data inventory and an erasure workflow. aiagent processes Instagram/WhatsApp messages and sends text to OpenAI (your aiagent project notes) — that's a third-party processor receiving personal data; consider redaction before prompts. brain-tumor-scan would handle health data — the most sensitive category (your brain-tumor-scan project notes).
- The Netflix Prize dataset was de-anonymised by linking with public IMDb ratings — the canonical lesson that "anonymised" is hard.
- Large GDPR fines have targeted unlawful processing, insufficient security, and failure to honour rights — not just breaches.

## Interview insight

Less common in pure coding rounds, increasingly common in senior/system-design and product-company rounds:
- "How would you implement 'delete my account'?" (topic 21) — expect fan-out, backups, legal holds, idempotency, verification.
- "How do you keep PII out of logs?"
- "How would you design for data residency for an EU/Indian enterprise customer?"
- "What's the difference between pseudonymisation and anonymisation?"
- "How do you give engineers production debugging access without exposing customer data?"

## Research insight

- **Sweeney, "k-Anonymity: A Model for Protecting Privacy" (2002)** — and her finding that ZIP code + birth date + sex identifies most Americans.
- **Narayanan & Shmatikov, "Robust De-anonymization of Large Sparse Datasets" (IEEE S&P 2008)** — the Netflix Prize attack.
- **Dwork, "Differential Privacy" (ICALP 2006)** — the mathematical framework for privacy-preserving statistics (used by Apple, Google, US Census).
- **Cavoukian, "Privacy by Design: The 7 Foundational Principles".**
- **Primary sources:** the DPDP Act, 2023 and DPDP Rules, 2025 (MeitY); GDPR text.
- **Open problems:** machine unlearning (removing a person's data from trained ML models — relevant to your ML goals); privacy in LLM training and prompts; verifiable deletion across distributed systems.

## Summary

- Personal data is a liability held in trust: minimise, purpose-limit, protect, retain only as needed.
- Know the core legal duties (notice, consent, rights, security, breach notice, children, transfers) — DPDP for India.
- Engineer it: inventory/classification, least-privilege access, encryption, consent ledger, DSR workflows, retention jobs, PII-free logs, vendor list.
- Deletion is distributed; anonymisation is hard; pseudonymised data is still personal data.

## Quiz

1. List 6 places a user's email might still exist after `DELETE FROM users WHERE id = …`.
   <details><summary>Hint</summary>Think: observability, third parties, copies.</details>
2. Why is a SHA-256 hash of an email not anonymous?
   <details><summary>Hint</summary>Can someone with a list of emails compute the same hash?</details>
3. A user asks for erasure, but you must keep their invoices for tax law. What do you do?
   <details><summary>Hint</summary>Erase what you can; minimise and restrict what you must keep; tell them.</details>
4. What is crypto-shredding and what problem does it solve?
   <details><summary>Hint</summary>Backups you can't edit.</details>
5. Your aiagent sends customer messages to an LLM API. Name three privacy questions to answer.
   <details><summary>Hint</summary>Purpose, processor terms/retention, minimisation/redaction, residency.</details>

## Challenge

Produce a **data inventory and erasure design for Sajawat**: (1) list every personal-data field across DB, logs, caches, analytics, file storage, and third parties, with class/purpose/retention; (2) design the "delete my account" workflow (steps, idempotency, legal holds for orders/invoices, vendor calls, backup strategy, verification, audit record); (3) find at least one place PII currently leaks (logs, URLs, error tracker) and fix it. Bring the inventory table, workflow diagram, and the fix.

## Explain it back (Feynman check)

Explain the borrowed-diary analogy to a 12-year-old. Then explain to an interviewer why "delete a user" is a distributed systems problem, naming at least five systems involved.

## Mastery checklist

- [ ] I can classify data and argue for minimisation.
- [ ] I can explain DPDP's core obligations and the data principal's rights (at a practical level).
- [ ] I can design consent records, retention jobs, and export/erasure workflows.
- [ ] I keep PII out of logs, URLs, and third-party calls by default.
- [ ] I can explain pseudonymisation vs anonymisation and re-identification risk.
- [ ] I've completed the Sajawat inventory and erasure design.
