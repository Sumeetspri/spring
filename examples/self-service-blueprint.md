# Self-service blueprint walkthrough

> Topic covered: **16 Developer self-service** (worked example).

This file walks through what an application engineer actually does to get an ECS service into production using the platform's golden-path catalog. The goal is to make concrete the claims in [../docs/self-service-model.md](../docs/self-service-model.md): "≤10 lines of input, <30 minutes end-to-end, no Terraform expertise required".

---

## 1. The scenario

> Maria is a backend engineer on the `payments` team in `bu-a`. She wants to ship a new HTTP service that accepts incoming card-tokenization requests. She needs an ECS Fargate service in `bu-a` across `dev`, `stg`, `prd` in `us-east-1`.

Maria has never written Terraform.

---

## 2. Step 1 — Maria opens Backstage

She goes to `https://backstage.example.com/create`, picks the template **"ECS HTTP Service"**, and fills the form:

```
Service name:        payments
Owning team:         @org/payments
Business unit:       bu-a
Environments:        [x] dev   [x] stg   [x] prd
Region:              us-east-1
Container image:     ecr/bu-a/payments    (autocompleted from team's catalog)
Listening port:      8080
Public:              [ ] yes  (default no — internal-only via ALB in private subnets)
Memory hint:         small (256/512)
```

That's the entire form. Defaults handle the rest.

---

## 3. Step 2 — The scaffolder generates a PR

Backstage's scaffolder runs a small generator that:

1. Validates the input against the blueprint's JSON schema.
2. Creates an `inputs.yaml` snapshot in the PR description for traceability.
3. Renders one Terragrunt overlay file per environment in the team's app repo, plus a `tg-live` PR if the team has chosen the centrally-managed deployment model.

Maria gets two PRs (or one, depending on the model).

### The app-repo PR

`app-payments/infra/dev/ecs-payments.hcl`

```hcl
include "root" {
  path = find_in_parent_folders("root.hcl")
}

include "envcommon" {
  path = "git::ssh://git@github.com/org/tg-live.git//_envcommon/ecs-service.hcl?ref=v3.2.0"
}

inputs = {
  service_name     = "payments"
  port             = 8080
  image_repository = "111111111111.dkr.ecr.us-east-1.amazonaws.com/bu-a/payments"
  image_tag        = get_env("IMAGE_TAG", "latest")
}
```

`app-payments/infra/stg/ecs-payments.hcl` and `app-payments/infra/prd/ecs-payments.hcl` are identical. Differences (CPU, memory, replica counts, alarm thresholds) come from `env.hcl` inheritance — Maria does not see them.

The PR description:

```
Service: payments
BU: bu-a   Environments: dev, stg, prd   Region: us-east-1

Generated from blueprint: golden-path-ecs-service @ v2.1.0
Inputs:
  service_name: payments
  port: 8080
  ...

This PR provisions:
  - ECS Fargate service in bu-a-{dev,stg,prd}
  - ALB target group on the BU's shared ALB
  - Route53 record payments.bu-a.example.com (env-suffixed)
  - CloudWatch log group /ecs/bu-a/<env>/payments
  - Alarms: 5xx rate, target health, CPU, memory  (severity: low/medium/high by env)
  - IAM task role with permissions boundary "golden-path-ecs-service-boundary"
```

---

## 4. Step 3 — CI runs against the PR

The `tg-plan` reusable workflow runs (see [github-actions-workflows.md](github-actions-workflows.md)). Maria sees three sticky comments on her PR — one per env:

```
bu-a / dev / us-east-1 / ecs-payments — 14 to add, 0 to change, 0 to destroy

▶ Plan summary
  + aws_ecs_service.this
  + aws_ecs_task_definition.this
  + aws_iam_role.task
  + aws_iam_role_policy_attachment.task_boundary
  + aws_lb_target_group.this
  + aws_lb_listener_rule.this
  + aws_route53_record.this
  + aws_cloudwatch_log_group.this
  + 6 alarms

✓ tflint   ✓ tfsec   ✓ checkov   ✓ opa-policies
```

OPA policies on the plan validated, e.g.:

- Tagging: every resource has `bu`, `env`, `owner`, `cost-center`, `data-classification`. Pass.
- IAM: task role has permissions boundary. Pass.
- Networking: target group is in private subnets. Pass.

No platform engineer involvement up to this point.

---

## 5. Step 4 — Approval

CODEOWNERS for `app-payments/infra/` is `@org/payments` (the team itself) plus `@org/bu-a-platform-leads` (one approver required). The BU lead skims the diff, confirms the inputs are sensible, and approves.

Because the change uses an existing blueprint with no escape-hatch IAM, the platform team does **not** need to be in the loop. (If Maria added entries to `extra_iam_policy_statements`, the CODEOWNERS rule would also require `@org/platform-team` review of that field.)

---

## 6. Step 5 — Promotion

Maria merges. The `apply` workflow runs:

1. **dev apply** — succeeds in ~3 minutes. Slack notification to `#payments-deploys`. Maria smoke-tests against `payments.dev.bu-a.example.com`.
2. **stg apply** — runs automatically; succeeds in ~3 minutes. Integration tests against staging pass.
3. **prd apply** — workflow pauses on the `prd-bu-a` GitHub Environment. Two reviewers from `@org/bu-a-platform-leads` approve. Apply runs, succeeds.

Total wall-clock for Maria: ~25 minutes from "open Backstage" to "service is live in prod".

---

## 7. Step 6 — Day-2

Maria continues to ship images by pushing tags to ECR; CI in `app-payments` updates `IMAGE_TAG` and runs `tg-plan` + `tg-apply` per environment. The infra HCL stays unchanged for the lifetime of the service.

When her workload outgrows the defaults:

| Need | What changes |
| --- | --- |
| Higher CPU/memory | Override `cpu` / `memory` in the `inputs` block of the per-env HCL. |
| Custom autoscaling thresholds | Same — override `autoscaling_*` inputs. |
| Read from a specific S3 bucket | Add `extra_iam_policy_statements` with a tightly-scoped `s3:GetObject` on that bucket ARN. CODEOWNERS triggers platform-team review. |
| New environment (e.g. `qa`) | Open a PR adding `infra/qa/ecs-payments.hcl`; the BU lead approves. Account onboarding is reused. |
| Outgrow the blueprint (e.g. need EKS) | Open an RFC for the platform team to extend or add a blueprint. Don't bypass. |

---

## 8. What this delivers vs raw Terraform

| Property | Raw Terraform on the team | Golden-path blueprint |
| --- | --- | --- |
| Time-to-first-deploy | days | <30 min |
| Tagging compliance | manual, easy to forget | enforced by module + OPA |
| IAM least-privilege | depends on engineer | enforced by permissions boundary |
| Alarms / log groups | usually skipped initially | always present |
| Drift visibility | none | nightly drift scan + dashboard |
| Onboarding next engineer | "read main.tf for 2 hours" | "read 30 lines of HCL" |
| Cross-team consistency | low | high |

---

## 9. The same blueprint as a YAML request (no Backstage)

Teams that prefer text submit `inputs.yaml` directly via PR against `app-payments/infra/<env>/`:

```yaml
# app-payments/infra/dev/ecs-payments.input.yaml
blueprint: golden-path-ecs-service
version: v2.1.0
inputs:
  service_name: payments
  port: 8080
  image_repository: 111111111111.dkr.ecr.us-east-1.amazonaws.com/bu-a/payments
```

A pre-merge GitHub Action in `app-payments` runs `scaffold.yml` from `platform-templates`, which renders the corresponding `.hcl` next to the YAML. The two stay in sync; humans edit the YAML, the HCL is generated.

This is useful when a team wants to programmatically create many similar services (e.g. one queue worker per partition).

---

## 10. Cross-references

- Self-service philosophy: [../docs/self-service-model.md](../docs/self-service-model.md)
- The blueprint module: [module-example.md §3](module-example.md)
- The Terragrunt overlay structure: [terragrunt-layout.md §5](terragrunt-layout.md)
- IAM permissions boundary: [../docs/security-model.md §2](../docs/security-model.md)
- The CI flow that runs on Maria's PR: [github-actions-workflows.md](github-actions-workflows.md)
