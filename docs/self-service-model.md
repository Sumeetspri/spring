# Self-service model

> Topic covered: **16 Developer self-service**.
> Deliverable covered: **7 Self-service model**.

This document describes how application teams provision and manage infrastructure on top of the platform without being Terraform experts.

> **In plain English.** This is about making cloud infrastructure as easy as ordering from a menu instead of cooking from scratch. An app developer who is not a cloud expert fills in a short form — "I need a web service called payments" — and the platform generates all the correct, secure setup for them behind the scenes. Experts can still customise things when they need to, but the common cases are fast, safe, and consistent by default. Unfamiliar terms are defined in the [Glossary](../README.md#9-glossary-plain-english).

---

## 1. Principles

1. **Defaults are good.** A developer should be able to ship a working ECS service / Lambda / S3 bucket with ≤ 10 lines of input.
2. **Power users are first-class.** Anything the blueprint can express, an advanced user can override; anything it can't express is escalated to the platform team to widen the blueprint, not patched ad-hoc.
3. **The platform team owns the abstraction, not the resources.** App teams own their workloads; the platform owns the *kind* of workload.
4. **One catalog, two consumption modes.** Blueprints are usable both as a Backstage form (for non-Terraform users) and as a YAML/HCL stanza (for users who prefer text).

---

## 2. Personas

| Persona | What they do | Knowledge assumed |
| --- | --- | --- |
| **Platform Engineer** | Owns `platform-modules`, `platform-workflows`, `account-factory`. Designs blueprints. | Deep Terraform, AWS, Terragrunt, GH Actions. |
| **DevOps Engineer (BU)** | Owns `tg-live/live/<bu>/`. Reviews blueprint usage, handles BU-specific overlays. | Strong Terraform, light Terragrunt. |
| **Software Engineer (App)** | Builds and ships an application. Wants infra to "just work". | Knows their app; ideally zero Terraform. |
| **Engineering Manager** | Asks "what does my team's infra cost / look like?". | Reads dashboards. |
| **Security/Compliance** | Reviews policies, audits drift. | Reads OPA policies, SCPs. |

The self-service surface is shaped for the **Software Engineer (App)** persona; everyone else uses the underlying primitives.

---

## 3. Golden paths

A golden path is *one well-documented, supported way* to build a class of workload. It is intentionally narrower than what AWS technically allows.

| Golden path | What it provisions | Typical consumer |
| --- | --- | --- |
| `golden-path-ecs-service` | ECS Fargate service + ALB target group + Route53 record + CloudWatch log group + alarms + autoscaling + IAM task role with least-privilege boundary. | Most synchronous services. |
| `golden-path-lambda` | Lambda fn + IAM role + log group + alarms + optional API Gateway / EventBridge / SQS trigger + DLQ. | Event-driven workloads, glue, batch. |
| `golden-path-static-site` | S3 bucket + CloudFront + ACM cert + Route53. | Static frontends. |
| `golden-path-bucket` | S3 bucket with encryption / public-access-block / lifecycle / replication / access logging defaults. | Plain object storage. |
| `golden-path-queue` | SQS queue + DLQ + alarm + IAM access policy template. | Async. |
| `golden-path-rds` | RDS instance with encryption + automated backups + Secrets Manager rotation + parameter group + subnet group from BU VPC. | Per-app databases. |
| `golden-path-dynamodb` | DynamoDB table + autoscaling / on-demand + PITR + alarms. | Per-app KV/document stores. |

Each golden path lives in `platform-modules/modules/golden-path-<name>/` and:

- Has a single, opinionated input schema documented with `terraform-docs` and replicated as a JSON Schema for Backstage forms.
- Has a `BLUEPRINT.md` describing intent, suitability, anti-patterns ("don't use this if you need ___; use ___ instead"), and a "next step" pointer when the blueprint runs out.
- Has a permissions boundary that the consumer's `gha-app-<service>-deployer` role inherits, so the app team's CI cannot do anything outside the blueprint's scope.
- Carries semver. Consumers pin a tag.

---

## 4. The catalog

A Backstage instance running in the `shared-services` account hosts:

- A **Software Catalog** of every service and its owning team.
- A **Templates** view fed from `platform-templates/` repo, where each blueprint is a Backstage software template that:
  1. Renders a form (collected as `inputs.yaml`).
  2. Scaffolds a PR against either `tg-live/live/<bu>/<env>/<region>/<component>/terragrunt.hcl` (for centrally-managed components) or `app-<service>/infra/<env>/<component>.hcl` (for app-owned components).
  3. Optionally creates a starter `app-<service>` repo if the team is brand-new.
- A **TechDocs** rendering of platform docs (this directory) and per-blueprint `BLUEPRINT.md`.
- A **Drift dashboard** plugin showing open drift issues per service.

Consumers without Backstage access (or who prefer text) submit the same `inputs.yaml` via a templated PR; a GitHub Actions workflow `scaffold.yml` in `platform-templates` renders the same Terragrunt overlay.

---

## 5. End-to-end developer flow

A worked example is in [../examples/self-service-blueprint.md](../examples/self-service-blueprint.md). The high-level flow:

```
Developer in Backstage
        │
        ▼  fills out form (or commits inputs.yaml)
"I want an ECS service named 'payments' in bu-a/dev/us-east-1"
        │
        ▼  Backstage scaffolder
PR opened in app-payments/infra/dev/ecs-payments.hcl
+ optionally PR in tg-live/live/bu-a/dev/us-east-1/ecs-payments/
        │
        ▼  PR triggers tg-plan workflow
Static checks + plan diff posted as PR comment
        │
        ▼  CODEOWNERS approve (BU lead + platform team for new blueprint usage)
        │
        ▼  Merge → tg-apply runs against dev → stg
        │
        ▼  Manual approval → tg-apply runs against prd
Service is live; alarms and dashboards auto-attached to team's Slack
```

Time-to-first-deploy for a vanilla ECS service: **<30 minutes** of human time, end-to-end.

---

## 6. Abstraction levels

We deliberately offer three layers, in increasing power and decreasing safety. App teams pick the highest layer that works for them.

| Layer | Surface | Typical user | Example |
| --- | --- | --- | --- |
| **L1 — Backstage form** | YAML inputs only. No HCL. | App developer with no Terraform background. | "Pick service name, instance count, container image, port. Submit." |
| **L2 — `infra/` overlay** | A handful of Terragrunt `inputs = { ... }` overrides referencing the blueprint. | App DevOps engineer. | Override autoscaling thresholds, add a custom security group reference. |
| **L3 — Custom Terragrunt component in `tg-live`** | Anything Terraform can express, but pinned to `platform-modules` modules. | BU DevOps lead. | Compose multiple blueprints, attach unusual networking, integrate a 3rd-party service. |

Anything below L3 (raw resources, custom IAM, public access) is rejected by OPA in CI. To go below L3, the proposal becomes "extend the blueprint" rather than "bypass it".

---

## 7. Examples of how a developer requests infrastructure

### A. ECS service (L1 — Backstage form)

The developer fills:

```
Service name:        payments
BU:                  bu-a
Environments:        dev, stg, prd
Container image tag: from-build-pipeline   (auto-wired)
Port:                8080
CPU / memory:        256 / 512 (default)
Public:              no (default)
```

Backstage opens the PR. Developer never sees Terraform.

### B. Lambda + SQS (L2 — `infra/` overlay)

```hcl
include "envcommon" {
  path = find_in_parent_folders("_envcommon/lambda.hcl")
}

inputs = {
  function_name = "billing-aggregator"
  runtime       = "python3.12"
  trigger = {
    sqs = {
      queue_arn          = dependency.queue.outputs.arn
      batch_size         = 10
      maximum_batching_window_seconds = 5
    }
  }
}

dependency "queue" {
  config_path = "../sqs-billing-events"
}
```

Two files in `app-billing/infra/dev/` (`lambda-aggregator.hcl` + `sqs-billing-events.hcl`) and the team owns its own infra.

### C. RDS (L3 — `tg-live` component)

Some workloads (e.g. a shared transactional DB used by several services in the BU) live in `tg-live` so the BU DevOps team owns the change surface. The app team raises a request via PR; the BU lead reviews.

```hcl
# tg-live/live/bu-a/prd/us-east-1/rds-orders/terragrunt.hcl
include "envcommon" {
  path = find_in_parent_folders("_envcommon/rds.hcl")
}

inputs = {
  identifier      = "orders"
  engine          = "postgres"
  engine_version  = "16.4"
  instance_class  = "db.r6g.xlarge"
  allocated_storage = 200
  multi_az        = true
}
```

---

## 8. Documentation and discoverability

- **TechDocs** in Backstage renders this repository's `docs/` for every engineer.
- **Per-blueprint `BLUEPRINT.md`** is rendered alongside the catalog template.
- **Cookbook** in `platform-workflows/cookbook/` for cross-cutting tasks ("how do I expose my service externally?", "how do I add a custom domain?").
- **Office hours** held weekly by the platform team.
- **`#platform-help` Slack** with a rotation of platform engineers.

---

## 9. What we deliberately don't do

- **No "managed Terraform" black boxes**. Every PR is reviewable HCL; we don't hide infra behind a CRUD API.
- **No bespoke per-service IAM ad-hoc**. Permissions live in the blueprint or are added to the blueprint.
- **No platform-side auto-merge**. Humans review production changes.
- **No "Backstage is mandatory"**. Power users can stay in their editor; Backstage is an accelerator, not a gate.

---

## 10. Cross-references

- Worked example: [../examples/self-service-blueprint.md](../examples/self-service-blueprint.md)
- Wrapper / blueprint module shape: [../examples/module-example.md](../examples/module-example.md)
- Repository ownership: [../examples/repository-layout.md](../examples/repository-layout.md)
- Permissions boundary that constrains app-team CI: [security-model.md](security-model.md)
