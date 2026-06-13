# Repository layout examples

> Topics covered: **1 Repository strategy**, **2 Repository structure**.

This file gives concrete ASCII trees for each of the four platform-owned repositories and a representative app repo. The strategic rationale is in [../docs/architecture.md §3](../docs/architecture.md).

---

## 1. `platform-modules`

Versioned wrapper modules. Each module is independently semver-tagged as `<module>/vX.Y.Z`.

```
platform-modules/
├── README.md                        ← module catalog + how to consume + bump policy
├── CODEOWNERS                       ← @org/platform-team owns everything by default
├── .github/
│   └── workflows/
│       └── ci.yml                   ← calls platform-workflows/.github/workflows/module-release.yml
├── modules/
│   ├── vpc/                         ← wrapper over terraform-aws-modules/vpc/aws
│   │   ├── README.md
│   │   ├── BLUEPRINT.md             ← intent, when to use, anti-patterns
│   │   ├── CHANGELOG.md
│   │   ├── main.tf                  ← calls upstream + applies our defaults
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   ├── versions.tf
│   │   └── examples/
│   │       └── basic/
│   │           └── main.tf          ← runnable example, used by terratest
│   ├── transit-gateway-attachment/
│   ├── route53-zone/
│   ├── kms-key/
│   ├── s3-bucket/
│   ├── cloudwatch-log-group/
│   ├── rds/
│   ├── dynamodb-table/
│   ├── sqs-queue/
│   ├── sns-topic/
│   ├── api-gateway-http/
│   ├── lambda-function/
│   ├── iam-baseline/                ← custom (no good upstream)
│   ├── guardduty-org/
│   ├── securityhub-org/
│   ├── tagging-defaults/
│   ├── secrets-manager-secret/
│   ├── secret-rotation-rds/
│   ├── golden-path-ecs-service/     ← custom composition
│   ├── golden-path-lambda/
│   ├── golden-path-static-site/
│   └── _deprecated/                 ← retired modules awaiting removal
│       └── old-vpc/
├── upstreams/                       ← forks of community modules, rebased by a scheduled job
│   └── README.md
├── tests/
│   ├── terratest/                   ← integration tests against module-ci AWS account
│   └── opa/                         ← unit tests for our policies (run on plan JSON)
└── policies/
    └── permissions-boundary/        ← reusable IAM permissions boundary docs
```

**Ownership:** `@org/platform-team` for the whole repo. Per-module sub-owners can be added in CODEOWNERS for big modules (e.g. `@org/platform-network` for `vpc/`).

**Release:** push to `main` triggers `module-release.yml`, which lints, tests, tags `<module>/vX.Y.Z`, publishes a GitHub Release, and notifies Renovate.

---

## 2. `tg-live`

The Terragrunt live monorepo: every concrete environment in the org. CODEOWNERS is keyed per-BU folder so changes route to the right people.

```
tg-live/
├── README.md
├── CODEOWNERS                       ← per-folder; see below
├── .github/
│   └── workflows/
│       ├── plan.yml                 ← calls platform-workflows/tg-plan.yml
│       ├── apply.yml                ← calls platform-workflows/tg-apply.yml
│       └── drift.yml                ← calls platform-workflows/tg-drift.yml on schedule
├── _global/
│   ├── accounts.hcl                 ← BU → account-id mapping
│   ├── regions.hcl                  ← allow-listed regions per env
│   └── tags.hcl                     ← global tag defaults
├── _envcommon/                      ← shared per-component config (DRY across BUs)
│   ├── vpc.hcl
│   ├── transit-gateway-attachment.hcl
│   ├── iam-baseline.hcl
│   ├── kms.hcl
│   ├── logging.hcl
│   ├── ecs-service.hcl              ← used by every consumer of golden-path-ecs-service
│   ├── lambda.hcl
│   ├── rds.hcl
│   └── ...
├── root.hcl                         ← remote_state, generate provider, common locals
└── live/
    ├── bu-a/
    │   ├── bu.hcl                   ← BU-level vars (owner team, tags, IPAM scope)
    │   ├── dev/
    │   │   ├── account.hcl          ← dev account id, role arn, KMS arn
    │   │   ├── env.hcl              ← env-level vars (instance sizes, retention)
    │   │   └── us-east-1/
    │   │       ├── region.hcl
    │   │       ├── vpc/terragrunt.hcl
    │   │       ├── iam-baseline/terragrunt.hcl
    │   │       ├── kms/terragrunt.hcl
    │   │       ├── logging/terragrunt.hcl
    │   │       ├── transit-gateway-attachment/terragrunt.hcl
    │   │       ├── ecs-payments/terragrunt.hcl       ← golden-path consumer
    │   │       ├── sqs-billing-events/terragrunt.hcl
    │   │       └── rds-orders/terragrunt.hcl
    │   ├── stg/
    │   │   ├── account.hcl
    │   │   ├── env.hcl
    │   │   └── us-east-1/
    │   │       └── ...
    │   └── prd/
    │       ├── account.hcl
    │       ├── env.hcl
    │       ├── _freeze.yaml         ← optional change-freeze flag
    │       ├── us-east-1/
    │       │   └── ...
    │       └── eu-west-1/
    │           └── ...
    ├── bu-b/
    │   └── ...                       ← identical structure
    └── bu-c/
        └── ...
```

`CODEOWNERS` excerpt:

```
# defaults
*                                       @org/platform-team
# per-BU: BU lead + platform team
/live/bu-a/                             @org/bu-a-platform-leads @org/platform-team
/live/bu-b/                             @org/bu-b-platform-leads @org/platform-team
# global / shared config: platform team only
/_envcommon/                            @org/platform-team
/_global/                               @org/platform-team
/root.hcl                               @org/platform-team
```

Single concrete `terragrunt.hcl` is typically <30 lines (see [terragrunt-layout.md](terragrunt-layout.md)) because everything else is inherited.

---

## 3. `platform-workflows`

Reusable GitHub Actions workflows + shared OPA policies + runbooks.

```
platform-workflows/
├── README.md                        ← consumer integration guide
├── CODEOWNERS                       ← @org/platform-team
├── .github/
│   └── workflows/
│       ├── tg-plan.yml              ← reusable: workflow_call
│       ├── tg-apply.yml             ← reusable
│       ├── tg-drift.yml             ← reusable
│       ├── module-release.yml       ← reusable for platform-modules
│       └── self-test.yml            ← lints this repo's own actions
├── actions/                         ← composite actions used by the workflows
│   ├── tg-changed-paths/
│   │   ├── action.yml
│   │   └── changed-paths.py
│   ├── tg-plan-comment/
│   │   └── action.yml
│   └── opa-eval/
│       └── action.yml
├── policies/
│   ├── tagging.rego
│   ├── iam.rego
│   ├── s3-public.rego
│   └── network.rego
├── runbooks/
│   ├── apply-failed.md
│   ├── state-locked.md
│   ├── breakglass.md
│   ├── drift-triage.md
│   ├── module-rollback.md
│   └── oidc-trust-failure.md
└── cookbook/
    ├── expose-service-publicly.md
    ├── add-custom-domain.md
    └── connect-cross-account.md
```

Consumers always pin `uses: org/platform-workflows/.github/workflows/<name>@v3` to a major-version tag (a moving pointer that we re-tag for non-breaking releases).

---

## 4. `account-factory`

AFT configuration + OU/SCP definitions + identity-center permission sets + breakglass grants.

```
account-factory/
├── README.md
├── CODEOWNERS                       ← @org/platform-team @org/cloud-governance
├── .github/
│   └── workflows/
│       ├── plan.yml
│       └── apply.yml                ← runs in mgmt account context
├── aft/
│   ├── account-customizations/      ← per-account post-creation Terraform
│   ├── account-provisioning-customizations/
│   ├── global-customizations/       ← runs on every account
│   └── account-requests/
│       └── bus/
│           ├── bu-a.tf              ← creates 3 accounts for BU-A
│           ├── bu-b.tf
│           └── ...
├── ous/
│   ├── workloads.tf
│   ├── security.tf
│   ├── network.tf
│   └── shared-services.tf
├── scps/
│   ├── deny-iam-users.tf
│   ├── deny-disable-logging.tf
│   ├── deny-public-s3.tf
│   ├── deny-cross-bu-access.tf
│   └── region-allow-list.tf
├── identity-center/
│   ├── permission-sets/
│   │   ├── platform-admin.tf
│   │   ├── bu-lead.tf
│   │   ├── bu-developer.tf
│   │   ├── auditor.tf
│   │   └── breakglass.tf
│   └── assignments/
│       └── bu-a.tf
└── breakglass-grants/
    └── README.md                    ← incident TTL grants live here as PRs
```

---

## 5. `app-<service>` (representative)

App teams keep app code and a thin `infra/` overlay. They own only what they need to.

```
app-payments/
├── README.md
├── src/                             ← application source
├── Dockerfile
├── .github/
│   └── workflows/
│       ├── ci.yml                   ← build + test app
│       ├── infra-plan.yml           ← uses platform-workflows/tg-plan.yml on infra/
│       └── infra-apply.yml          ← uses platform-workflows/tg-apply.yml on infra/
└── infra/
    ├── _envcommon/                  ← optional team-local overlay above platform's
    ├── dev/
    │   ├── env.hcl
    │   └── ecs-payments.hcl
    ├── stg/
    │   ├── env.hcl
    │   └── ecs-payments.hcl
    └── prd/
        ├── env.hcl
        └── ecs-payments.hcl
```

Each `ecs-payments.hcl`:

```hcl
include "envcommon" {
  path = "git::ssh://git@github.com/org/tg-live.git//_envcommon/ecs-service.hcl?ref=v3.2.0"
}

inputs = {
  service_name = "payments"
  port         = 8080
  desired_count = 3
  image_tag    = get_env("IMAGE_TAG")
}
```

This pattern keeps the app-team surface tiny (<30 lines per env) while the actual blueprint, IAM, and policies remain owned by the platform team.

---

## 6. Why hybrid (vs the alternatives)

| Property | Single monorepo | Repo per BU per concern | Hybrid (chosen) |
| --- | --- | --- | --- |
| Atomic refactor across modules + live | Easy | Hard | Possible (two PRs across `platform-modules` + `tg-live`, coordinated by Renovate) |
| Independent ownership / blast radius | Bad | Good | Good (per-folder CODEOWNERS in `tg-live`; separate repos for the platform "kernel") |
| CI runtime at scale | Bad (monorepo CI explodes) | Good | Good (only changed paths plan) |
| Module reuse | Trivial | Painful | Trivial (semver tags, Renovate) |
| Onboarding new BU | One PR (huge surface) | Spinning up many repos | One PR + scaffold (small surface) |
| Workflow consistency | Easy | Hard (drift) | Easy (reusable workflows) |
| Per-app autonomy | Bad | Bad (BU-coupled) | Good (per-app `infra/`) |

The hybrid model concentrates platform leverage in 4 small repos and gives application teams a tight, well-scoped infra surface.

---

## Cross-references

- Diagram of repo boundaries: [../diagrams/repository-structure.md](../diagrams/repository-structure.md)
- Strategic rationale: [../docs/architecture.md §3](../docs/architecture.md)
- Terragrunt hierarchy in `tg-live`: [terragrunt-layout.md](terragrunt-layout.md)
- Module shape: [module-example.md](module-example.md)
- App-team flow: [self-service-blueprint.md](self-service-blueprint.md)
