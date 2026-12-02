# Software Engineering — Master Curriculum

A 23-domain map of software engineering, from CS fundamentals to engineering leadership.

- **Domains** have a `README.md`: why it matters, prerequisites, group study order, and a mastery checklist.
- **Groups** (e.g. *Data Structures*, *Enterprise Routing*) have a `notes.md` **outline**: learning objectives, a topic map (one line per topic on what you must understand), practice, interview questions, quiz, resources, and a per-topic mastery checklist.
- **Deep dives** (`<domain>/deep-dives/T01–T21`) are the 21 full mentor-template lessons written earlier. They're filed under the domain they belong to and linked from the relevant group outlines.

**Status legend:** 📝 Outline = the full lesson (Goal → Intuition → Theory → Implementation → … → Challenge) is written when you start that group · 📘 Deep dive = full lesson already written.

> Networking cert track (Fundamentals → Network+ → CCNA → CCNP Enterprise → CCIE) lives in [`../ccnp enterprise networking/`](../ccnp%20enterprise%20networking/README.md). Domains 06 and 07 here link to it.

---

## The 23 domains

| # | Domain | Groups | Deep dives |
|---|---|---|---|
| 00 | [Start here](./00-start-here/README.md) | — | T20, T21 |
| 01 | [Computer Science Fundamentals](./01-computer-science-fundamentals/README.md) | Mathematics · Data Structures · Algorithms · Algorithm Analysis · CS Theory | — |
| 02 | [Programming Languages and Paradigms](./02-programming-languages-and-paradigms/README.md) | Fundamentals · OOP · FP · Other Paradigms · Advanced Concepts · Languages | — |
| 03 | [Software Engineering Principles](./03-software-engineering-principles/README.md) | SDLC · Methodologies · Principles · Design Patterns · Code Quality · Documentation | T01, T15, T19 |
| 04 | [Git and Engineering Collaboration](./04-git-and-engineering-collaboration/README.md) | Git and Collaboration | — |
| 05 | [Operating Systems and System Programming](./05-operating-systems-and-system-programming/README.md) | OS Fundamentals · Linux Administration · System Programming · Virtualization | — |
| 06 | [Computer Networking](./06-computer-networking/README.md) | Fundamentals · L1/L2 · L3 · L4 · Application Protocols · Security · Troubleshooting · Automation | — |
| 07 | [Enterprise Networking](./07-enterprise-networking/README.md) | Architecture · Switching · Routing · WAN · Wireless · Access & Identity · Security · Operations | — |
| 08 | [Web and Application Engineering](./08-web-and-application-engineering/README.md) | HTTP Internals · Frontend · Backend · API Engineering · Full-Stack Integration | T06 |
| 09 | [Database Engineering](./09-database-engineering/README.md) | Relational · SQL · Internals · Transactions · NoSQL · Scaling · Operations | T05, T08 |
| 10 | [Advanced Backend Engineering](./10-advanced-backend-engineering/README.md) | Architecture · Components · AuthN · AuthZ · Errors · Async · Integrations · Edge Cases | T02, T03, T18 |
| 11 | [Software Architecture and System Design](./11-software-architecture-and-system-design/README.md) | Fundamentals · Component Design · Distributed Design · Patterns · HA · Documentation | T04 |
| 12 | [Distributed Systems and Event Processing](./12-distributed-systems-and-event-processing/README.md) | Messaging Systems · Technologies · Processing · Distributed Data · Coordination | T16 |
| 13 | [Cybersecurity and Application Security](./13-cybersecurity-and-application-security/README.md) | Fundamentals · Crypto · Web · API · Infra · Security Eng · IAM · SecOps | T07 |
| 14 | [Cloud Computing and Cloud Architecture](./14-cloud-computing-and-cloud-architecture/README.md) | Fundamentals · Infrastructure · Networking · Architecture · Identity & Security · Providers | — |
| 15 | [Containers and Platform Engineering](./15-containers-and-platform-engineering/README.md) | Containers · Orchestration · K8s Advanced · Service Mesh · Platform Eng | — |
| 16 | [DevOps and CI/CD Engineering](./16-devops-and-ci-cd-engineering/README.md) | Fundamentals · Tools · IaC · Deployment · Release Eng · DevSecOps | T13 |
| 17 | [Site Reliability Engineering](./17-site-reliability-engineering-sre/README.md) | Reliability · SRE Concepts · Observability · Tools · Incidents · Resilience Testing | T09, T12 |
| 18 | [Software Testing and Quality Engineering](./18-software-testing-and-quality-engineering/README.md) | Fundamentals · Levels · Specialised · Frameworks · Advanced | T10 |
| 19 | [Performance Engineering](./19-performance-engineering/README.md) | Application · Network · Database · Caching · Capacity | T11 |
| 20 | [Data Engineering and Analytics](./20-data-engineering-and-analytics/README.md) | Fundamentals · Pipelines · Architecture · Big Data · Governance | — |
| 21 | [Enterprise Application Engineering](./21-enterprise-application-engineering/README.md) | Identity · Multi-Tenancy · Authorization · Workflows · Integrations · Audit · Product Reqs | T17 |
| 22 | [Enterprise Architecture and IT Governance](./22-enterprise-architecture-and-it-governance/README.md) | EA · Frameworks · IT Governance · Risk · Compliance | T14 |
| 23 | [Engineering Management and Leadership](./23-engineering-management-and-leadership/README.md) | Technical Leadership · Projects · Team Ops · Communication · Strategy | — |

About 1,100 topics in 132 groups.

---

## Where the original 21 topics live now

Deep dives still say "topic 05", "topic 16" and so on. Use this table to find them.

| T# | Deep dive | Location |
|---|---|---|
| T01 | Requirements & product understanding | [03/deep-dives](./03-software-engineering-principles/deep-dives/T01-requirements-and-product-understanding.md) |
| T02 | Edge cases & boundary conditions | [10/deep-dives](./10-advanced-backend-engineering/deep-dives/T02-edge-cases-and-boundary-conditions.md) |
| T03 | Error handling & exceptions | [10/deep-dives](./10-advanced-backend-engineering/deep-dives/T03-error-handling-and-exception-management.md) |
| T04 | Architecture & system design | [11/deep-dives](./11-software-architecture-and-system-design/deep-dives/T04-architecture-and-system-design.md) |
| T05 | Database engineering & data integrity | [09/deep-dives](./09-database-engineering/deep-dives/T05-database-engineering-and-data-integrity.md) |
| T06 | API design & integration | [08/deep-dives](./08-web-and-application-engineering/deep-dives/T06-api-design-and-integration.md) |
| T07 | Security engineering | [13/deep-dives](./13-cybersecurity-and-application-security/deep-dives/T07-security-engineering.md) |
| T08 | Concurrency & race conditions | [09/deep-dives](./09-database-engineering/deep-dives/T08-concurrency-and-race-conditions.md) |
| T09 | Reliability & fault tolerance | [17/deep-dives](./17-site-reliability-engineering-sre/deep-dives/T09-reliability-and-fault-tolerance.md) |
| T10 | Testing strategy | [18/deep-dives](./18-software-testing-and-quality-engineering/deep-dives/T10-testing-strategy.md) |
| T11 | Performance & scalability | [19/deep-dives](./19-performance-engineering/deep-dives/T11-performance-and-scalability.md) |
| T12 | Logging, monitoring & observability | [17/deep-dives](./17-site-reliability-engineering-sre/deep-dives/T12-logging-monitoring-and-observability.md) |
| T13 | DevOps, infrastructure & deployment | [16/deep-dives](./16-devops-and-ci-cd-engineering/deep-dives/T13-devops-infrastructure-and-deployment.md) |
| T14 | Data privacy, compliance & governance | [22/deep-dives](./22-enterprise-architecture-and-it-governance/deep-dives/T14-data-privacy-compliance-and-governance.md) |
| T15 | Maintainability & engineering quality | [03/deep-dives](./03-software-engineering-principles/deep-dives/T15-maintainability-and-engineering-quality.md) |
| T16 | Background jobs & async processing | [12/deep-dives](./12-distributed-systems-and-event-processing/deep-dives/T16-background-jobs-and-async-processing.md) |
| T17 | Enterprise engineering considerations | [21/deep-dives](./21-enterprise-application-engineering/deep-dives/T17-enterprise-engineering-considerations.md) |
| T18 | Master edge-case checklist · [template](./10-advanced-backend-engineering/deep-dives/T18-feature-review-checklist.md) | [10/deep-dives](./10-advanced-backend-engineering/deep-dives/T18-master-edge-case-checklist.md) |
| T19 | Pre-ship workflow | [03/deep-dives](./03-software-engineering-principles/deep-dives/T19-pre-ship-workflow.md) |
| T20 | Knowledge map | [00-start-here](./00-start-here/T20-knowledge-map.md) |
| T21 | Mindset shift | [00-start-here](./00-start-here/T21-mindset-shift.md) |

---

## Suggested study order

Domain numbers follow your tree. This learning order respects prerequisites and runs two tracks in parallel: **foundations** (slow, continuous) and **applied** (one domain at a time).

```
 Phase 0  Orientation       00 (T21, T20 self-assessment)
 Phase 1  Foundations       01 Mathematics + Data Structures + Algorithms   ← continue through all phases (≈ 1 hr/day)
                            02 → 04 → 05
 Phase 2  How systems talk  06 (+ cert track Network+/CCNA in parallel if you're pursuing it)
 Phase 3  Building apps     03 → 08 → 09 → 10
 Phase 4  Quality           18 → 19
 Phase 5  Systems at scale  11 → 12 → 13
 Phase 6  Running it        15 → 14 → 16 → 17
 Phase 7  Enterprise        07 → 21 → 20 → 22
 Phase 8  Leadership        23, then T19 and T21 capstones
```

## How to use a group outline

1. Answer the outline's **Quiz before studying** (pretesting improves retention), and keep your answers.
2. Tell me "start group 09.04", for example. I'll write the full mentor lesson for that group in place of the outline and teach it Socratically.
3. Do the **Practice** items on real code or labs.
4. Re-answer the quiz and compare with your pretest.
5. Tick the **Mastery checklist** only with evidence. Re-quiz after 1 day, 1 week, and 1 month.

Changes from your original tree: the two blank entries under *08 → Frontend Engineering* were dropped, as you asked.
