# Architecture

> Topics covered: **1 Repository strategy**, **2 Repository structure**, **8 State management**, **11 AWS authentication (overview)**, **12 Account provisioning**.
> Deliverables covered: **1 Architecture diagram**, **2 Repository structure**.

> **In plain English.** Think of AWS as a very large, secure office building. Each Business Unit (a product team or department) gets its own set of locked offices — one for experimenting (Dev), one for rehearsal (Staging), and one for real customers (Prod) — so a mistake by one team can never damage another's. This document explains how we lay out those offices, where we keep the master blueprints (our code repositories), how new offices are created automatically when a new team joins, and how the keys are kept safe. Unfamiliar terms are defined in the [Glossary](../README.md#9-glossary-plain-english).

---

## 1. Goals and constraints

The platform must satisfy these properties simultaneously:

- **Multi-account.** Every environment is its own AWS account. A BU has at minimum 3 accounts (Dev/Staging/Prod). Plus org-level shared accounts: `mgmt`, `audit`, `log-archive`, `network`, `shared-services`.
- **Shared-nothing isolation between BUs.** No cross-BU IAM trust by default. No shared VPCs except via explicit Transit Gateway attachments managed by the platform.
- **DRY.** A baseline change (e.g. tightening the default S3 bucket policy) is made once and rolls out to all BUs/envs through versioned modules and Terragrunt inheritance.
- **Self-service.** Application teams provision their own ECS services / Lambdas / S3 buckets without writing Terraform from scratch.
- **Auditable.** Every AWS API call traces back to a GitHub commit + GitHub identity, including emergency changes.
- **Scales to 50+ BUs.** No design step grows worse than O(BUs) in cost or operator effort.

---

## 2. Logical platform diagram

See [../diagrams/platform-architecture.md](../diagrams/platform-architecture.md) for the rendered Mermaid version. In words:

```
GitHub                                          AWS Organization (root: mgmt account)
─────────────────────                           ────────────────────────────────────────
platform-modules    ──┐                         OU: Security
tg-live             ──┼─→  GitHub Actions       ├── audit
platform-workflows  ──┤    Reusable workflows   └── log-archive
account-factory     ──┘    + OIDC provider      OU: Network
app-<svc> repos     ──→    in every account     └── network          (Transit Gateway, Route53, IPAM)
                                                OU: Shared-Services
                                                └── shared-services  (ECR, KMS, GitHub runners)
                                                OU: Workloads/<BU-A>
                                                ├── bu-a-dev
                                                ├── bu-a-stg
                                                └── bu-a-prd
                                                OU: Workloads/<BU-B>
                                                ├── ...
```

Key edges:

- **`tg-live` PR → GitHub Actions → AWS account**. Plan/apply happens via GitHub OIDC assuming `gha-deployer-<env>` in the target BU account.
- **`account-factory` → AWS Control Tower (mgmt account)**. New BUs / accounts are vended by Account Factory for Terraform (AFT).
- **`platform-modules` releases → consumed by `tg-live` and app `infra/` overlays via semver pin** in `source = "git::ssh://...//modules/vpc?ref=v1.4.0"`.

---

## 3. Repository strategy (Topic 1)

### Options considered

| Option | Description | Trade-off |
| --- | --- | --- |
| A — Single monorepo | Modules + live + workflows + app code in one repo | Atomic refactors, but explodes blast radius, owners can't move independently, CODEOWNERS becomes a battleground, CI gets slow at 50+ BUs. |
| B — Repo per BU per concern | Every BU has its own modules + live + workflows | Strong ownership, but module duplication is enormous, every cross-BU baseline change is N PRs, no shared release cadence. |
| C — **Hybrid (recommended)** | Few platform-owned monorepos + thin per-app overlays | Best of both: shared modules and workflows are versioned and reused; live config is one place; app teams have small surfaces they own. |

### Recommended: hybrid

Four platform-owned repos plus N application repos:

| Repo | Owner | Purpose |
| --- | --- | --- |
| `platform-modules` | Platform team | Versioned, semver-tagged Terraform wrapper modules. Source of truth for "how we build a VPC / RDS / ECS service". |
| `tg-live` | Platform team (CODEOWNERS by BU folder) | All concrete environments. The only place where account IDs, region lists, and component instances are defined. |
| `platform-workflows` | Platform team | Reusable GitHub Actions workflows (`tg-plan.yml`, `tg-apply.yml`, `tg-drift.yml`, `module-release.yml`). |
| `account-factory` | Platform team + cloud-governance | Account Factory for Terraform (AFT) configuration, OU/SCP definitions, baseline customizations. |
| `app-<service>` | Owning app team | Application code + a small `infra/` directory with a Terragrunt overlay that calls the golden-path blueprints. |

CODEOWNERS in `tg-live` is keyed by BU folder so that the BU's DevOps lead must approve PRs that touch their environments, while the platform team approves changes to `_envcommon/` or root config.

See [../examples/repository-layout.md](../examples/repository-layout.md) for full ASCII trees and [../diagrams/repository-structure.md](../diagrams/repository-structure.md) for the rendered diagram.

---

## 4. AWS account topology (Topic 12)

We adopt **AWS Control Tower** with **Account Factory for Terraform (AFT)** as the account vending mechanism. Reasons:

- Control Tower delivers a curated landing zone (multi-account baseline, mandatory guardrails, centralized logging) without us having to reinvent it.
- AFT layers Terraform-driven customizations on top, which fits our IaC-first philosophy. Onboarding a BU becomes a PR.
- Service Control Policies (SCPs) live at the OU level and are version-controlled.

### Account inventory

Per organization (one-time):

- `mgmt` — billing, Control Tower, IAM Identity Center, AFT control plane.
- `audit` — Security Hub aggregator, GuardDuty master, Config aggregator.
- `log-archive` — central CloudTrail/VPC Flow Logs/S3 access logs target.
- `network` — Transit Gateway, central Route53 resolver/PHZ, IPAM pool.
- `shared-services` — central ECR, central KMS keys, GitHub self-hosted runners (if used), Backstage host.

Per BU (vended on onboarding):

- `<bu>-dev`, `<bu>-stg`, `<bu>-prd` placed under `OU=Workloads/<bu>`.

Account IDs are stored in `tg-live/_global/accounts.hcl` and exposed to Terragrunt via `read_terragrunt_config`. They are never hardcoded in modules.

### BU onboarding flow

1. Submit a PR to `account-factory/buns/<bu>.tf` that registers the new BU's three accounts (name, email alias, OU placement, owner team email).
2. AFT pipeline creates the accounts via Control Tower, applies the baseline (CIS controls, GuardDuty enable, IAM Identity Center groups, OIDC provider, `gha-deployer-*` IAM roles, Terraform state S3 + DynamoDB lock table).
3. A second PR scaffolded automatically against `tg-live/live/<bu>/` populates the standard component skeleton (`vpc`, `iam-baseline`, `kms`, `logging`).
4. The platform team merges. The platform Terragrunt apply provisions the BU's networking + baseline.
5. The BU's DevOps lead is added to CODEOWNERS for `tg-live/live/<bu>/`.

The whole flow is < 1 hour of human time per BU. See [../diagrams/account-onboarding.md](../diagrams/account-onboarding.md).

---

## 5. State management (Topic 8)

### Backend choice

- **S3** for state storage; **DynamoDB** for state locking. This is the canonical Terraform pattern; no compelling reason to swap to Terraform Cloud or `tfstate`-as-a-service given we already have AWS as the trust anchor.
- Backend resources live **in the same AWS account whose state they hold**. We do not centralize state in the `mgmt` account because that re-creates a cross-BU blast-radius (one bad IAM change in `mgmt` would lock everyone out) and conflicts with shared-nothing.
- The state bucket and lock table are bootstrapped by AFT during account creation; Terraform never has to create its own backend (chicken-and-egg avoided).

### State isolation strategy

We choose **one state file per `<bu>/<env>/<region>/<component>`**, not one giant state per environment. Reasons:

- Plans stay small and fast. A change to the ECS service for `bu-a/prd/us-east-1` plans only that component, even when 200 other components exist.
- Blast radius of a corrupt/locked state is one component, not an entire environment.
- Run-all parallelism in Terragrunt works naturally per-component.
- Cross-component data flows through `dependency` blocks (which read other components' outputs), not through shared state.

### State key derivation

The Terragrunt `root.hcl` derives the state key from the file path so engineers can never collide:

```hcl
remote_state {
  backend = "s3"
  config = {
    bucket         = "tfstate-${local.account_id}-${local.region}"
    key            = "${path_relative_to_include()}/terraform.tfstate"
    region         = local.region
    dynamodb_table = "tfstate-lock-${local.account_id}"
    encrypt        = true
    kms_key_id     = local.tfstate_kms_key_arn
  }
}
```

That gives keys like `bu-a/prd/us-east-1/ecs-service-payments/terraform.tfstate`.

Full snippets are in [../examples/terragrunt-layout.md](../examples/terragrunt-layout.md).

### State promotion

There is **no state promotion** between environments. Each environment has its own state, populated by its own apply of the same module pinned at the same version. Promotion = re-running the same Terragrunt config against a different account, gated by GitHub Environment approvals.

---

## 6. AWS authentication (Topic 11 — overview)

GitHub Actions authenticates to AWS via **OIDC federation**. Each AWS account hosts a `token.actions.githubusercontent.com` OIDC provider (created by AFT baseline) and a small set of IAM roles:

- `gha-deployer-readonly` — `terraform plan` only. Assumed on PRs.
- `gha-deployer-apply` — `terraform apply`. Assumed only on push to `main` and only after GitHub Environment approval where required.
- `gha-drift-scanner` — read-only, assumed by the nightly drift workflow.
- `breakglass-emergency` — wide privileges, JIT, manual approval, ≤2h session, alarms on use.

The trust policy for each role pins on `repo`, `ref`, `job_workflow_ref`, and (for apply) `environment`. Full trust-policy JSON, rotation strategy, and the boundary-policy + permissions-set design are in [docs/security-model.md](security-model.md) and [../diagrams/oidc-trust.md](../diagrams/oidc-trust.md).

---

## 7. Module strategy (overview)

(Detailed in [../examples/module-example.md](../examples/module-example.md) and [operational-model.md](operational-model.md).)

- **Wrapper modules** in `platform-modules/modules/<name>/` wrap official `terraform-aws-modules/*` for commodity infra (VPC, RDS, ECS, ALB, S3, etc.). The wrapper bakes in our tagging policy, encryption defaults, IAM boundaries, log destinations, and minimum security controls — so calling `module "vpc"` is "secure by default".
- **Custom modules** are written from scratch only when no good upstream exists or when the abstraction is opinionated (e.g. `golden-path-ecs-service`, which composes ECS + ALB target group + Route53 record + log subscription + alarms).
- **Forked community modules** are a last resort — only when an upstream is dead or has critical missing features. Forks are tracked in `platform-modules/upstreams/` with a `BASE_VERSION` file.
- **No raw `terraform-aws-modules` references in `tg-live`**. Consumers always go through `platform-modules` so we have one upgrade lever.

---

## 8. Networking baseline

The `network` shared account hosts:

- **Transit Gateway** with route tables per traffic class (Dev, Stg, Prd, Shared, Egress).
- **Centralized egress** through inspection VPC (Network Firewall) — required for prod.
- **IPAM pool** so per-BU VPC CIDRs are vended without overlap.
- **Central Route53 private hosted zones** shared via RAM.

Per-BU `vpc` Terragrunt component requests a CIDR from IPAM (via the wrapper module) and attaches itself to the appropriate TGW route table. This makes "shared-nothing" hold at the routing layer (BU-A cannot reach BU-B except where TGW route tables explicitly allow).

---

## 9. How this scales to 50+ BUs

- **Onboarding cost is constant per BU** because of AFT + scaffolded `tg-live` skeleton.
- **Baseline change cost is O(1)**: bump module version → Renovate opens N PRs → CODEOWNERS routes them to BU leads.
- **CI cost grows linearly** with the number of components changed in a PR, not with the number of BUs (Terragrunt only plans what changed).
- **Blast radius is bounded** because state, IAM, and SCPs all isolate at the BU+env boundary.
- **Drift detection is parallel**: nightly workflow shards by BU and uses a matrix of `gha-drift-scanner` role assumptions.

---

## Cross-references

- Repo trees: [../examples/repository-layout.md](../examples/repository-layout.md)
- Terragrunt hierarchy: [../examples/terragrunt-layout.md](../examples/terragrunt-layout.md)
- Auth deep dive: [security-model.md](security-model.md)
- Account onboarding diagram: [../diagrams/account-onboarding.md](../diagrams/account-onboarding.md)
- Platform architecture diagram: [../diagrams/platform-architecture.md](../diagrams/platform-architecture.md)
