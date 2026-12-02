# 16.03 — Infrastructure as Code

> **Domain:** [16 — DevOps and CI/CD Engineering](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Manage infrastructure declaratively with reviews, plans, and state.

## Topic map

| Topic | What you must understand |
|---|---|
| **Terraform** | HCL, providers, state, plan/apply, modules, drift. |
| **OpenTofu** | Open-source Terraform fork, largely compatible. |
| **AWS CloudFormation** | AWS-native templates, stacks, change sets. |
| **Azure Bicep** | Azure-native DSL compiling to ARM templates. |
| **Ansible** | Agentless configuration and orchestration; also network automation. |
| **Pulumi** | IaC in general-purpose languages (TypeScript). |

## Practice
- Provision a VPC + Cloud Run/ECS service + managed Postgres with Terraform; store state remotely with locking; run `plan` in CI on PRs.

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why must Terraform state be locked and stored remotely for a team?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Terraform** — I can explain it from first principles and apply it.
- [ ] **OpenTofu** — I can explain it from first principles and apply it.
- [ ] **AWS CloudFormation** — I can explain it from first principles and apply it.
- [ ] **Azure Bicep** — I can explain it from first principles and apply it.
- [ ] **Ansible** — I can explain it from first principles and apply it.
- [ ] **Pulumi** — I can explain it from first principles and apply it.
