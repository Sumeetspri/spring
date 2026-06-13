# Terragrunt layout, DRY, and state

> Topics covered: **3 Terraform vs Terragrunt**, **6 DRY across BUs**, **7 DRY across environments**, **8 State management (concrete config)**.

---

## 1. Why Terragrunt at all (Topic 3)

Plain Terraform forces you to choose between two bad options at scale:

- **Workspaces** — single config, multiple states, parameterized via variables. Works for two or three envs; it falls over with 50 BUs × 3 envs × multiple regions because there's no good way to vary backend config, provider config, or module versions per workspace.
- **Copy-and-paste folders** — one `main.tf` per (BU, env, region, component). Honest about isolation, dishonest about DRY. After the third BU you have hundreds of near-identical files and no easy way to roll a baseline change.

Terragrunt sits on top of Terraform and gives us:

- **Generated backend and provider blocks** — never copy-pasted. State key derived from filesystem path.
- **`include` + `read_terragrunt_config`** — true configuration inheritance, with override semantics that are explicit in the file.
- **`dependency`** — strongly-typed reads of another component's outputs without sharing state files.
- **`run-all`** — fan-out plan/apply across components with a real DAG.
- **Source pinning** — `source = "git::ssh://...//modules/vpc?ref=v1.4.0"` so each component pins its module version independently.

We use Terragrunt as a **configuration generator**, not as a logic layer. All Terraform logic still lives in `platform-modules`. `tg-live` contains zero `*.tf` files.

---

## 2. Hierarchy at a glance

```
tg-live/
├── root.hcl                                ← root config (remote state, common providers, locals)
├── _global/                                ← cross-BU shared lookups
│   ├── accounts.hcl
│   ├── regions.hcl
│   └── tags.hcl
├── _envcommon/                             ← per-component shared config (DRY across BUs)
│   ├── vpc.hcl
│   ├── ecs-service.hcl
│   ├── rds.hcl
│   └── ...
└── live/
    └── bu-a/
        ├── bu.hcl                          ← BU-level vars
        ├── dev/
        │   ├── account.hcl                 ← dev account id, role arn, KMS arn
        │   ├── env.hcl                     ← env-level vars (instance sizes, retention)
        │   └── us-east-1/
        │       ├── region.hcl              ← region-level vars (AZs, IPAM scope)
        │       ├── vpc/terragrunt.hcl
        │       ├── ecs-payments/terragrunt.hcl
        │       └── ...
        ├── stg/
        └── prd/
```

Inheritance precedence (lowest → highest):

```
root.hcl
  └── bu.hcl
       └── account.hcl
            └── env.hcl
                 └── region.hcl
                      └── _envcommon/<component>.hcl
                           └── component terragrunt.hcl  (last word)
```

Anything in a leaf can override anything inherited. Conflicts resolve in favor of the more specific scope.

---

## 3. `root.hcl` — backend, provider generation, common locals (Topic 8)

```hcl
locals {
  global    = read_terragrunt_config(find_in_parent_folders("_global/accounts.hcl"))
  bu        = try(read_terragrunt_config(find_in_parent_folders("bu.hcl")).locals, {})
  account   = try(read_terragrunt_config(find_in_parent_folders("account.hcl")).locals, {})
  env       = try(read_terragrunt_config(find_in_parent_folders("env.hcl")).locals, {})
  region    = try(read_terragrunt_config(find_in_parent_folders("region.hcl")).locals, {})
  tags      = read_terragrunt_config(find_in_parent_folders("_global/tags.hcl")).locals.defaults

  account_id   = local.account.account_id
  region_name  = local.region.name
  state_bucket = "tfstate-${local.account_id}-${local.region_name}"
  lock_table   = "tfstate-lock-${local.account_id}"
}

remote_state {
  backend = "s3"
  generate = {
    path      = "backend.tf"
    if_exists = "overwrite_terragrunt"
  }
  config = {
    bucket         = local.state_bucket
    key            = "${path_relative_to_include()}/terraform.tfstate"
    region         = local.region_name
    dynamodb_table = local.lock_table
    encrypt        = true
    kms_key_id     = local.account.tfstate_kms_arn
  }
}

generate "provider" {
  path      = "provider.tf"
  if_exists = "overwrite_terragrunt"
  contents  = <<EOF
provider "aws" {
  region = "${local.region_name}"
  assume_role {
    role_arn = "${local.account.deploy_role_arn}"
  }
  default_tags {
    tags = ${jsonencode(merge(
      local.tags,
      {
        bu          = local.bu.id
        env         = local.env.id
        owner       = local.bu.owner
        cost_center = local.bu.cost_center
      }
    ))}
  }
}

terraform {
  required_version = ">= 1.7.0"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.60" }
  }
}
EOF
}

inputs = {
  bu          = local.bu.id
  env         = local.env.id
  region      = local.region_name
  account_id  = local.account_id
  common_tags = local.tags
}
```

Three things to notice:

- **Backend bucket and lock table are derived from the account ID**, not hardcoded. Onboarding a new BU does not touch `root.hcl`.
- **State key is the directory path**, so the relationship between filesystem layout and state file layout is 1:1 and obvious.
- **The provider's `assume_role`** uses the account-level `deploy_role_arn`, which differs per environment. PR-time plans assume the readonly variant; merged applies assume the apply variant. This is implemented by the workflow setting an environment variable that `account.hcl` reads.

---

## 4. Inheritance files

### `_global/accounts.hcl`

```hcl
locals {
  bus = {
    bu-a = {
      dev = { account_id = "111111111111", owner = "bu-a-platform@example.com", cost_center = "CC-A1" }
      stg = { account_id = "222222222222", owner = "bu-a-platform@example.com", cost_center = "CC-A1" }
      prd = { account_id = "333333333333", owner = "bu-a-platform@example.com", cost_center = "CC-A1" }
    }
    bu-b = {
      dev = { account_id = "444444444444", owner = "bu-b-platform@example.com", cost_center = "CC-B1" }
      stg = { account_id = "555555555555", owner = "bu-b-platform@example.com", cost_center = "CC-B1" }
      prd = { account_id = "666666666666", owner = "bu-b-platform@example.com", cost_center = "CC-B1" }
    }
    # ...
  }
}
```

### `_global/tags.hcl`

```hcl
locals {
  defaults = {
    managed_by         = "terraform"
    repo               = "tg-live"
    data_classification = "internal"
  }
}
```

### `live/bu-a/bu.hcl`

```hcl
locals {
  id          = "bu-a"
  owner       = "bu-a-platform@example.com"
  cost_center = "CC-A1"
  ipam_scope  = "ipam-scope-bu-a"
  default_regions = ["us-east-1", "eu-west-1"]
}
```

### `live/bu-a/dev/account.hcl`

```hcl
locals {
  env_id     = "dev"
  account_id = "111111111111"

  deploy_role_arn        = "arn:aws:iam::111111111111:role/${get_env("TG_DEPLOY_ROLE_NAME", "gha-deployer-readonly")}"
  drift_role_arn         = "arn:aws:iam::111111111111:role/gha-drift-scanner"
  tfstate_kms_arn        = "arn:aws:kms:us-east-1:111111111111:alias/tfstate"
  log_destination_bucket = "log-archive-111111111111"
}
```

The `TG_DEPLOY_ROLE_NAME` env var is set by the workflow (`gha-deployer-readonly` for plan, `gha-deployer-apply` for apply). Same HCL, two roles, no branching.

### `live/bu-a/dev/env.hcl`

```hcl
locals {
  id              = "dev"
  is_prod         = false
  log_retention_days = 14
  rds_default     = { instance_class = "db.t4g.medium", multi_az = false, backup_retention = 1 }
  ecs_default     = { cpu = 256, memory = 512, desired_count = 1 }
  alarm_severity  = "low"
}
```

### `live/bu-a/prd/env.hcl`

```hcl
locals {
  id              = "prd"
  is_prod         = true
  log_retention_days = 365
  rds_default     = { instance_class = "db.r6g.xlarge", multi_az = true, backup_retention = 35 }
  ecs_default     = { cpu = 1024, memory = 2048, desired_count = 3 }
  alarm_severity  = "high"
}
```

This is **how DRY-across-environments is achieved (Topic 7)**: the *shape* of an environment lives in `_envcommon/<component>.hcl`, the *parameters that vary* live in `env.hcl`. Adding a new env or new BU is mostly copy-paste of these three small files.

### `live/bu-a/dev/us-east-1/region.hcl`

```hcl
locals {
  name = "us-east-1"
  azs  = ["us-east-1a", "us-east-1b", "us-east-1c"]
  vpc_cidr_request = "/20"
  ipam_pool_id     = "ipam-pool-bu-a-us-east-1"
}
```

---

## 5. `_envcommon` — DRY across BUs (Topic 6)

`_envcommon/<component>.hcl` is the single source of truth for "how we configure component X". Every BU's instance of X just `include`s it.

### `_envcommon/vpc.hcl`

```hcl
locals {
  bu      = read_terragrunt_config(find_in_parent_folders("bu.hcl")).locals
  env     = read_terragrunt_config(find_in_parent_folders("env.hcl")).locals
  region  = read_terragrunt_config(find_in_parent_folders("region.hcl")).locals
}

terraform {
  source = "git::ssh://git@github.com/org/platform-modules.git//modules/vpc?ref=v1.4.0"
}

inputs = {
  name             = "${local.bu.id}-${local.env.id}-${local.region.name}"
  ipam_pool_id     = local.region.ipam_pool_id
  cidr_block_size  = local.region.vpc_cidr_request
  azs              = local.region.azs
  enable_nat_gateway = !local.env.is_prod ? false : true
  single_nat_gateway = !local.env.is_prod
  attach_to_tgw    = true
  tgw_route_table  = local.env.is_prod ? "prd-rt" : "non-prd-rt"
}
```

### `_envcommon/ecs-service.hcl`

```hcl
locals {
  bu  = read_terragrunt_config(find_in_parent_folders("bu.hcl")).locals
  env = read_terragrunt_config(find_in_parent_folders("env.hcl")).locals
}

terraform {
  source = "git::ssh://git@github.com/org/platform-modules.git//modules/golden-path-ecs-service?ref=v2.1.0"
}

dependency "vpc" {
  config_path = "${get_terragrunt_dir()}/../vpc"
}

dependency "logging" {
  config_path = "${get_terragrunt_dir()}/../logging"
}

inputs = {
  cluster_name      = "${local.bu.id}-${local.env.id}"
  vpc_id            = dependency.vpc.outputs.vpc_id
  subnet_ids        = dependency.vpc.outputs.private_subnet_ids
  log_group_name    = dependency.logging.outputs.app_log_group_name
  cpu               = local.env.ecs_default.cpu
  memory            = local.env.ecs_default.memory
  desired_count     = local.env.ecs_default.desired_count
  alarm_severity    = local.env.alarm_severity
}
```

A leaf consumer is now trivially small.

### `live/bu-a/dev/us-east-1/vpc/terragrunt.hcl`

```hcl
include "root" {
  path = find_in_parent_folders("root.hcl")
}

include "envcommon" {
  path = find_in_parent_folders("_envcommon/vpc.hcl")
}
```

### `live/bu-a/dev/us-east-1/ecs-payments/terragrunt.hcl`

```hcl
include "root" {
  path = find_in_parent_folders("root.hcl")
}

include "envcommon" {
  path = find_in_parent_folders("_envcommon/ecs-service.hcl")
}

inputs = {
  service_name = "payments"
  port         = 8080
  image_repository = "111111111111.dkr.ecr.us-east-1.amazonaws.com/payments"
  image_tag    = "latest"
}
```

15 lines. The shape is in `_envcommon`, the size is in `env.hcl`, the BU identity is in `bu.hcl`, the account/region in their own files. This is the answer to "how do we avoid duplicating Terraform code across 50 BUs × 3 envs × multiple regions".

---

## 6. State management — concrete (Topic 8)

### One state file per component

Path → key:

```
live/bu-a/prd/us-east-1/ecs-payments/terragrunt.hcl
                                                  ↓ path_relative_to_include()
                bu-a/prd/us-east-1/ecs-payments/terraform.tfstate
                                                  ↓ stored in
                s3://tfstate-333333333333-us-east-1/bu-a/prd/us-east-1/ecs-payments/terraform.tfstate
```

### Per-account backend resources

The state bucket and lock table live **in the workload account itself** (created by AFT on account vending). The bucket has:

- Versioning enabled.
- KMS encryption with the per-account `tfstate` CMK.
- Block-public-access fully on.
- Lifecycle: noncurrent versions expire after 90 days.
- Bucket policy: only `gha-deployer-*` and `gha-drift-scanner` from the **same account** may read/write; deny everyone else including the org root.

The DynamoDB lock table has on-demand billing, point-in-time recovery, and a TTL-based cleanup of dead locks (matched to the workflow timeout).

### Why not centralize state in a single account

- A single bucket holding state for 50 BUs × 3 envs × N regions is a single juicy target.
- Cross-account IAM grants for it become a maintenance burden.
- A single accidental DynamoDB throttling event blocks everyone.
- It violates shared-nothing.

### Cross-component data flow

Components read each other's outputs via Terragrunt `dependency` blocks:

```hcl
dependency "vpc" {
  config_path = "../vpc"
  mock_outputs = {
    vpc_id             = "vpc-mock"
    private_subnet_ids = ["subnet-a", "subnet-b"]
  }
  mock_outputs_allowed_terraform_commands = ["validate", "plan"]
}
```

`mock_outputs` lets `terraform plan` succeed in a fresh checkout when the dependency hasn't applied yet (e.g. during initial bootstrap of a new BU). `mock_outputs_allowed_terraform_commands` ensures we never apply with mocks.

### Locking

DynamoDB table per account. Two simultaneous applies on the same component block on the same lock; CI is sequential per component anyway, so contention is rare. If a workflow dies mid-apply, the runbook (`runbooks/state-locked.md`) shows how to inspect the lock item, verify there's no live apply, and `force-unlock`.

---

## 7. State promotion (or why we don't promote state)

Each environment is its own state. Promotion in this design is **re-running the same Terragrunt include against a different account**, with `_envcommon` and the module version pinned identically. Compared to "promote state files between envs" or "share state with overrides", this gives:

- Independent lifecycle per env (you can rebuild dev without touching prod).
- No `terraform state mv` between envs.
- A clean audit story (each env's history of changes is its own state versioning).

The same is true for region pairs: `us-east-1` and `eu-west-1` are independent states, applied in sequence by the apply workflow.

---

## 8. Cross-references

- Strategic rationale: [../docs/architecture.md §5](../docs/architecture.md)
- How modules are versioned and consumed: [module-example.md](module-example.md)
- How state KMS keys and OIDC roles are bootstrapped: [../docs/architecture.md §4](../docs/architecture.md), [../docs/security-model.md §2](../docs/security-model.md)
- How `tg-plan` / `tg-apply` invoke this: [github-actions-workflows.md](github-actions-workflows.md)
