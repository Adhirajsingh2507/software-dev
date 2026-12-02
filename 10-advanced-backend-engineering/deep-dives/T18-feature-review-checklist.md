# Feature Review Checklist — copy this file per feature

**Feature:** ______________________  **Reviewer(s):** ____________  **Date:** __________
**Risk level:** ☐ Low (skim) ☐ Medium ☐ High (money / auth / PII / migration / external integration / irreversible)

For each item: does it apply? If **No**, write one line why. If **Yes**, record the decided behaviour, where it's enforced (UI / API validator / service / DB constraint / job / infra), and the test or operational control that proves it.

---

## 1. Input and validation
| # | Item | Applies? | Decided behaviour | Enforced where | Test / control |
|---|---|---|---|---|---|
| 1.1 | Missing, null, empty, whitespace-only values | | | | |
| 1.2 | Incorrect types, formats, unexpected fields | | | | |
| 1.3 | Minimum, maximum, boundary values (incl. page size, file size) | | | | |
| 1.4 | Unicode, special characters, very large payloads | | | | |
| 1.5 | Malicious input, malformed requests (injection, path traversal, SSRF URLs) | | | | |

## 2. Identity and permissions
| # | Item | Applies? | Decided behaviour | Enforced where | Test / control |
|---|---|---|---|---|---|
| 2.1 | Unauthenticated user | | | | |
| 2.2 | Expired, revoked, or invalid session/token | | | | |
| 2.3 | Insufficient role or resource-level permission | | | | |
| 2.4 | User or tenant disabled during the operation | | | | |
| 2.5 | Cross-tenant or cross-user access attempt (ID tampering) | | | | |

## 3. Data and transactions
| # | Item | Applies? | Decided behaviour | Enforced where | Test / control |
|---|---|---|---|---|---|
| 3.1 | Record missing or duplicated | | | | |
| 3.2 | Null, stale, or inconsistent data | | | | |
| 3.3 | Concurrent create / update / delete | | | | |
| 3.4 | Transaction failure, rollback, deadlock | | | | |
| 3.5 | Migration, backup, restoration failure | | | | |

## 4. Network and dependencies
| # | Item | Applies? | Decided behaviour | Enforced where | Test / control |
|---|---|---|---|---|---|
| 4.1 | Connection timeout or reset | | | | |
| 4.2 | Third-party service unavailable | | | | |
| 4.3 | Slow, malformed, or unexpected response | | | | |
| 4.4 | Duplicate, delayed, or out-of-order event/webhook | | | | |
| 4.5 | Partial success and ambiguous outcome | | | | |

## 5. Reliability and operations
| # | Item | Applies? | Decided behaviour | Enforced where | Test / control |
|---|---|---|---|---|---|
| 5.1 | Retry exhaustion and retry storms | | | | |
| 5.2 | Queue backlog and failed worker | | | | |
| 5.3 | Rate limit and resource exhaustion | | | | |
| 5.4 | Application restart/deploy during processing | | | | |
| 5.5 | Monitoring, alerting, and recovery validated | | | | |

## 6. Business and user workflows
| # | Item | Applies? | Decided behaviour | Enforced where | Test / control |
|---|---|---|---|---|---|
| 6.1 | Invalid state transition | | | | |
| 6.2 | Double submission or repeated click | | | | |
| 6.3 | Cancellation and reversal | | | | |
| 6.4 | Approval or rejection by another user (incl. self-approval) | | | | |
| 6.5 | Timezone, currency, locale, DST differences | | | | |

---

## Summary
- **Top 3 risks found:**
  1.
  2.
  3.
- **Tests added:**
- **Operational controls added (alerts, runbooks, dashboards):**
- **Open questions (owner, due):**
- **Items to add to the master checklist (from this review or a past incident):**
