# AWS Infrastructure Provisioning Platform — Design Submission

> Platform Engineering Design Exercise — design-only submission.
> Pseudocode, diagrams, examples, and design rationale only. No production code.

This repository describes the design of an enterprise-scale Infrastructure-as-Code platform that lets DevOps and application teams provision and manage AWS infrastructure consistently across 50+ Business Units (BUs), using **Terraform**, **Terragrunt**, and **GitHub Actions** on top of an existing **AWS Organization**.

---

## 1. Executive summary

We propose a **hybrid repository model** combining a small number of platform-owned monorepos with thin per-app overlays, layered on top of a **Control Tower-managed AWS Organization** in which every BU owns its own Dev/Staging/Prod accounts (shared-nothing).

The core ideas are:

1. **Wrapper modules** (`platform-modules`) over official `terraform-aws-modules` give teams a small, opinionated, semver-versioned API surface for VPC, RDS, ECS, Lambda, S3, etc.
2. **One Terragrunt live monorepo** (`tg-live`) holds every concrete environment as `live/<bu>/<env>/<region>/<component>/terragrunt.hcl`. Inheritance via `_envcommon/`, `bu.hcl`, `account.hcl`, `env.hcl`, `region.hcl` keeps the configuration DRY across BUs **and** environments.
3. **Reusable GitHub Actions workflows** (`platform-workflows`) implement plan/apply/drift/release once and are called from every consumer repo. Authentication is **GitHub OIDC → per-account, per-env IAM roles** — no long-lived AWS keys anywhere.
4. **Self-service** is delivered as a Backstage-style catalog of **golden-path blueprints**. Application engineers describe what they need in a 10-line YAML; a scaffolder generates the Terragrunt overlay PR for them; the platform team reviews.
5. **Day-2 operations** — drift detection, emergency change, module upgrades — are codified as scheduled GitHub Actions and operational runbooks rather than tribal knowledge.

The platform scales linearly: onboarding a new BU is a single PR against `account-factory` + `tg-live` that spins up 3 accounts, applies the baseline, and pre-creates the BU's Terragrunt skeleton.

---

## 2. Recommendation snapshot

| Decision | Recommendation |
| --- | --- |
| Repository strategy | **Hybrid** — `platform-modules`, `tg-live`, `platform-workflows`, `account-factory` + thin app `infra/` overlays |
| Module strategy | **Wrapper modules** over official `terraform-aws-modules/*`; custom modules only where opinionated controls are required |
| Module versioning | **Semver tags** (`vMAJOR.MINOR.PATCH`), immutable releases, Renovate-driven upgrade PRs |
| Terragrunt hierarchy | `live/<bu>/<env>/<region>/<component>/` with `_envcommon/` + layered `bu.hcl` / `account.hcl` / `env.hcl` / `region.hcl` |
| State management | **S3 + DynamoDB lock per AWS account**, key derived from path → one state file per component |
| Secrets | **AWS Secrets Manager / SSM Parameter Store** per account; GitHub Secrets only for non-AWS integrations |
| Auth | **GitHub OIDC → IAM role per account + per role-purpose** (plan vs apply), trust policy scoped on `repo`, `ref`, `job_workflow_ref`, `environment` |
| Account provisioning | **AWS Control Tower Account Factory for Terraform (AFT)** driven from `account-factory` repo |
| CI/CD | **Reusable workflows** (`tg-plan.yml`, `tg-apply.yml`, `tg-drift.yml`, `module-release.yml`) + GitHub Environments for promotion gates |
| Emergency change | **Break-glass IAM role**, JIT-issued via SSO + approval, ≤2h TTL, mandatory reconciliation PR within 24h |
| Drift detection | **Nightly `terragrunt run-all plan`** per account → drift dashboard → auto-issue with owner team tag |
| Self-service | **Backstage catalog of golden paths** rendering Terragrunt overlay PRs from a YAML request |

---

## 3. Repository layout

```
platform-engineering-exercise/
├── README.md                          ← this file (start here)
├── docs/
│   ├── architecture.md                ← platform-wide architecture, multi-account, state, account provisioning
│   ├── deployment-workflow.md         ← PR flow, reusable workflows, approvals, promotion
│   ├── security-model.md              ← OIDC, IAM scoping, secrets, governance
│   ├── operational-model.md           ← module lifecycle, versioning, emergency change, drift
│   └── self-service-model.md          ← personas, golden paths, blueprint catalog
├── diagrams/
│   ├── README.md                      ← how to render / export Mermaid diagrams
│   ├── platform-architecture.md       ← Org → BUs → 3 accounts + GitHub repos + OIDC
│   ├── repository-structure.md        ← repo boundaries and ownership
│   ├── deployment-workflow.md         ← end-to-end PR → prod sequence
│   ├── oidc-trust.md                  ← GitHub OIDC token claims → IAM trust
│   ├── account-onboarding.md          ← AFT-driven account creation flow
│   └── drift-detection.md             ← scheduled scan → dashboard → remediation
└── examples/
    ├── repository-layout.md           ← ASCII trees for each repo
    ├── terragrunt-layout.md           ← root.hcl / bu.hcl / account.hcl / env.hcl / region.hcl + _envcommon
    ├── module-example.md              ← wrapper module example, semver, breaking-change flow
    ├── github-actions-workflows.md    ← reusable workflow + caller pseudocode
    └── self-service-blueprint.md      ← YAML request → generated Terragrunt PR
```

---

## 4. Topic → file coverage map

The PDF lists 16 design topics and 7 deliverables. Every one is addressed:

| # | Topic | Primary file(s) |
| --- | --- | --- |
| 1 | Repository strategy | [docs/architecture.md](docs/architecture.md), [examples/repository-layout.md](examples/repository-layout.md) |
| 2 | Repository structure | [examples/repository-layout.md](examples/repository-layout.md), [diagrams/repository-structure.md](diagrams/repository-structure.md) |
| 3 | Terraform vs Terragrunt | [examples/terragrunt-layout.md](examples/terragrunt-layout.md) |
| 4 | Reusable module strategy | [examples/module-example.md](examples/module-example.md), [docs/operational-model.md](docs/operational-model.md) |
| 5 | Module versioning | [docs/operational-model.md](docs/operational-model.md), [examples/module-example.md](examples/module-example.md) |
| 6 | DRY across BUs | [examples/terragrunt-layout.md](examples/terragrunt-layout.md) |
| 7 | DRY across environments | [examples/terragrunt-layout.md](examples/terragrunt-layout.md) |
| 8 | State management | [docs/architecture.md](docs/architecture.md), [examples/terragrunt-layout.md](examples/terragrunt-layout.md) |
| 9 | Secret management | [docs/security-model.md](docs/security-model.md) |
| 10 | GitHub Actions design | [docs/deployment-workflow.md](docs/deployment-workflow.md), [examples/github-actions-workflows.md](examples/github-actions-workflows.md) |
| 11 | AWS authentication (OIDC) | [docs/security-model.md](docs/security-model.md), [diagrams/oidc-trust.md](diagrams/oidc-trust.md) |
| 12 | Account provisioning | [docs/architecture.md](docs/architecture.md), [diagrams/account-onboarding.md](diagrams/account-onboarding.md) |
| 13 | Deployment strategy | [docs/deployment-workflow.md](docs/deployment-workflow.md) |
| 14 | Emergency changes | [docs/operational-model.md](docs/operational-model.md) |
| 15 | Drift detection | [docs/operational-model.md](docs/operational-model.md), [diagrams/drift-detection.md](diagrams/drift-detection.md) |
| 16 | Developer self-service | [docs/self-service-model.md](docs/self-service-model.md), [examples/self-service-blueprint.md](examples/self-service-blueprint.md) |

| Deliverable | Where |
| --- | --- |
| 1. Architecture diagram | [diagrams/platform-architecture.md](diagrams/platform-architecture.md), [docs/architecture.md](docs/architecture.md) |
| 2. Repository structure | [examples/repository-layout.md](examples/repository-layout.md), [diagrams/repository-structure.md](diagrams/repository-structure.md) |
| 3. Terraform & Terragrunt design | [examples/terragrunt-layout.md](examples/terragrunt-layout.md), [examples/module-example.md](examples/module-example.md) |
| 4. Deployment workflow | [docs/deployment-workflow.md](docs/deployment-workflow.md), [diagrams/deployment-workflow.md](diagrams/deployment-workflow.md) |
| 5. Security model | [docs/security-model.md](docs/security-model.md), [diagrams/oidc-trust.md](diagrams/oidc-trust.md) |
| 6. Operational model | [docs/operational-model.md](docs/operational-model.md) |
| 7. Self-service model | [docs/self-service-model.md](docs/self-service-model.md), [examples/self-service-blueprint.md](examples/self-service-blueprint.md) |

---

## 5. Suggested 30-minute walkthrough

A reviewer can follow the docs in this order:

1. **Minutes 0–5 — Big picture.** [docs/architecture.md](docs/architecture.md) + [diagrams/platform-architecture.md](diagrams/platform-architecture.md). Establish the Org / BU / 3-account model, the four platform repos, and the data flow.
2. **Minutes 5–10 — Repos & Terragrunt design.** [examples/repository-layout.md](examples/repository-layout.md) and [examples/terragrunt-layout.md](examples/terragrunt-layout.md). Show how DRY-across-BUs and DRY-across-envs is achieved.
3. **Minutes 10–15 — Modules & versioning.** [examples/module-example.md](examples/module-example.md) and the *Module lifecycle* section of [docs/operational-model.md](docs/operational-model.md).
4. **Minutes 15–20 — Deployment & CI/CD.** [docs/deployment-workflow.md](docs/deployment-workflow.md) + [examples/github-actions-workflows.md](examples/github-actions-workflows.md) + [diagrams/deployment-workflow.md](diagrams/deployment-workflow.md).
5. **Minutes 20–25 — Security model.** [docs/security-model.md](docs/security-model.md) + [diagrams/oidc-trust.md](diagrams/oidc-trust.md).
6. **Minutes 25–28 — Day-2 ops.** Drift, emergency change, account onboarding from [docs/operational-model.md](docs/operational-model.md) and [diagrams/account-onboarding.md](diagrams/account-onboarding.md).
7. **Minutes 28–30 — Developer experience.** [docs/self-service-model.md](docs/self-service-model.md) + [examples/self-service-blueprint.md](examples/self-service-blueprint.md).

---

## 6. Assumptions inherited from the brief

- One environment = one AWS account. Three accounts per BU (Dev / Staging / Prod).
- Shared-nothing isolation between BUs.
- Infrastructure pattern is largely identical across environments within a BU.
- Platform must scale to 50+ BUs.
- BUs may layer additional application-specific infrastructure on top of the platform baseline.

---

## 7. Out of scope (and why)

- **Production-quality Terraform**. The brief explicitly accepts pseudocode and design docs; runnable code adds noise without changing the architecture story.
- **PNG diagram exports**. GitHub renders Mermaid natively; [diagrams/README.md](diagrams/README.md) describes how to export to PNG for slide decks.
- **FinOps / cost allocation tagging**. Mentioned at a high level under governance; full tagging policy is a separate workstream.
- **Disaster recovery topology**. Region pair design and RTO/RPO targets are referenced but not deeply specified.
