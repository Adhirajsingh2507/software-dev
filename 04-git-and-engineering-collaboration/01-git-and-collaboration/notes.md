# 04.01 — Git and Collaboration

> **Domain:** [04 — Git and Engineering Collaboration](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 📘 **Full deep dive already written:** [T15 — Maintainability (code review section)](../../03-software-engineering-principles/deep-dives/T15-maintainability-and-engineering-quality.md)

## Learning objectives
- Understand Git's object model well enough to recover from any mess.
- Run an effective pull-request and release workflow.

## Topic map

| Topic | What you must understand |
|---|---|
| **Git Fundamentals** | Blobs, trees, commits, refs; the DAG; working tree vs index vs repo; `reflog` as a safety net. |
| **Branching Strategies** | Trunk-based vs GitFlow vs GitHub Flow; short-lived branches + feature flags. |
| **Merge and Rebase** | Merge commits vs linear history; never rebase shared branches; interactive rebase to clean up locally. |
| **Conflict Resolution** | Understand both sides; `git mergetool`; rerere; resolving lockfile conflicts. |
| **Git Hooks** | pre-commit (lint, format, secret scan), commit-msg, pre-push; husky / lefthook. |
| **Pull Requests** | Small, focused PRs; descriptions that explain *why* and how it was tested. |
| **Code Reviews** | Correctness, design, tests, security before style; kind, specific, actionable comments. |
| **Commit Conventions** | Conventional Commits (`feat:`, `fix:`); atomic commits; meaningful messages. |
| **Release Tagging** | Annotated and signed tags; release notes. |
| **Semantic Versioning** | MAJOR.MINOR.PATCH; what counts as a breaking change. |
| **Monorepos and Polyrepos** | Trade-offs; tooling (Turborepo, Nx, pnpm workspaces) — Sajawat uses Turborepo. |
| **Repository Governance** | Branch protection, required checks, CODEOWNERS, signed commits. |
| **Supply Chain Security** | Lockfiles, dependency review, pinned CI actions, SBOM, provenance (SLSA), artifact signing (Sigstore). |

## Practice
- Break a repo on purpose (bad rebase, deleted branch, `reset --hard`) and recover each with `reflog`.
- Set up branch protection, CODEOWNERS, and a pre-commit hook that runs lint and gitleaks.
- Write a release flow using Conventional Commits → automatic changelog → signed tag.

## Interview questions
- Merge vs rebase — when do you use each?
- How would you recover a commit lost after `git reset --hard`?

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. What exactly is a Git branch, internally?
2. Why should you never rebase a branch others have pulled?
3. Is adding an optional field to a library function's options object a MAJOR, MINOR, or PATCH change?

## Resources
- *Pro Git* — Chacon & Straub (free); Google Engineering Practices (code review guide); semver.org.

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Git Fundamentals** — I can explain it from first principles and apply it.
- [ ] **Branching Strategies** — I can explain it from first principles and apply it.
- [ ] **Merge and Rebase** — I can explain it from first principles and apply it.
- [ ] **Conflict Resolution** — I can explain it from first principles and apply it.
- [ ] **Git Hooks** — I can explain it from first principles and apply it.
- [ ] **Pull Requests** — I can explain it from first principles and apply it.
- [ ] **Code Reviews** — I can explain it from first principles and apply it.
- [ ] **Commit Conventions** — I can explain it from first principles and apply it.
- [ ] **Release Tagging** — I can explain it from first principles and apply it.
- [ ] **Semantic Versioning** — I can explain it from first principles and apply it.
- [ ] **Monorepos and Polyrepos** — I can explain it from first principles and apply it.
- [ ] **Repository Governance** — I can explain it from first principles and apply it.
- [ ] **Supply Chain Security** — I can explain it from first principles and apply it.
