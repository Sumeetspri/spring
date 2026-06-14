# Security model

> Topics covered: **9 Secret management**, **11 AWS authentication (deep dive)**.
> Deliverable covered: **5 Security model**.

> **In plain English.** This document is about locks, keys, and the security camera log. We never leave a permanent master key lying around. Instead, every automated job and every person is handed a temporary key that stops working after a short time, only opens the specific doors they are allowed through, and is recorded on camera so we can always answer "who did what, where, and when." It also explains where we store sensitive values (like database passwords) and how we keep the whole estate within the rules. Unfamiliar terms are defined in the [Glossary](../README.md#9-glossary-plain-english).

The security posture is built on three principles:

1. **No long-lived AWS credentials anywhere.** GitHub Actions assumes IAM roles via OIDC. Humans assume IAM Identity Center permission sets via SSO.
2. **Authority is granular along three axes**: *who* (repo + branch + workflow), *where* (account + region), *what* (IAM permission boundary + SCP).
3. **Every privileged action is auditable from CloudTrail back to a GitHub commit + GitHub identity** (or, for break-glass, a ticket ID).

---

## 1. Identity model

| Identity type | Examples | How it authenticates |
| --- | --- | --- |
| Platform engineers (humans) | `@org/platform-team` | AWS IAM Identity Center → permission set → assume role in target account. MFA enforced. |
| BU DevOps engineers (humans) | `@org/bu-a-devops` | Same, but their permission set is scoped to their BU's accounts only. |
| App developers (humans) | `@org/payments` | Read-only permission set in dev/stg only. No prod human read by default. |
| GitHub Actions (machine) | `tg-live` workflows, `app-payments` workflows | OIDC → assume `gha-deployer-*` role in target account. |
| Drift scanner (machine) | scheduled `tg-drift.yml` | OIDC → assume `gha-drift-scanner` role (read-only). |
| Break-glass (human, exceptional) | on-call SRE during incident | Approved JIT request → assumes `breakglass-emergency` role for ≤2h. |

There is no IAM user with static keys anywhere in the organization. An SCP at the org root denies `iam:CreateAccessKey` and `iam:CreateUser` outside a tightly-scoped exception list.

---

## 2. GitHub Actions OIDC (Topic 11)

### Why OIDC

Static AWS keys stored as GitHub Secrets cannot be revoked granularly, leak through forks, never expire on their own, and cross-contaminate environments. OIDC tokens are short-lived (≤1h), are minted per job, are signed by GitHub, and let us pin trust to specific repositories, branches, workflows, and even specific job names.

### Trust topology

Every AWS account has:

- An OIDC provider for `https://token.actions.githubusercontent.com` (created by AFT baseline).
- A small set of IAM roles that workflows can assume:
  - `gha-deployer-readonly` — `*:Describe*`, `*:Get*`, `*:List*`. Used for plan.
  - `gha-deployer-apply` — full set scoped by permissions boundary. Used for apply.
  - `gha-drift-scanner` — same permissions as readonly, separate role for audit clarity.
  - `gha-app-<service>-deployer` (in dev/stg/prd of the BU that owns the service) — bounded by an IAM permissions boundary derived from the golden-path module.

### Trust policy template

The trust policy on `gha-deployer-apply` in `bu-a-prd` looks like:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::111122223333:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:org/tg-live:environment:prd-bu-a"
        },
        "StringLike": {
          "token.actions.githubusercontent.com:job_workflow_ref":
            "org/platform-workflows/.github/workflows/tg-apply.yml@refs/tags/v3.*"
        }
      }
    }
  ]
}
```

Three things are pinned:

1. **`sub` = `repo:org/tg-live:environment:prd-bu-a`**. Only jobs running in the GitHub Environment `prd-bu-a` (which has its own approvers) can assume this role. A workflow in any other repo, branch, or environment cannot.
2. **`job_workflow_ref`**. Only the reusable workflow `tg-apply.yml` from the platform-owned `platform-workflows` repo at a `v3.*` tag can be the calling workflow. A malicious PR adding a new inline workflow cannot assume this role.
3. **`aud`**. Standard AWS audience.

The plan role's policy is similar but `sub = "repo:org/tg-live:pull_request"` so it can be assumed from PR jobs.

See [../diagrams/oidc-trust.md](../diagrams/oidc-trust.md) for the rendered flow.

### Permissions

Permissions are layered:

- **Identity-based policy** on `gha-deployer-apply` is broad (Terraform needs to do many things) but always attached to a **permissions boundary** that caps it. The boundary is identical across all accounts so an app team can't smuggle privilege via a custom IAM policy.
- **An SCP** at the OU level enforces the absolute outer limit: e.g. `Deny iam:* if aws:PrincipalTag/role-purpose != "platform"`, `Deny *:DeleteCloudTrail`, `Deny ec2:*RegionDisable`, `Deny *:DisableGuardDuty`, etc.
- **A resource-based policy** on the state S3 bucket and KMS key ensures only the role from the matching account can read/write that account's state.

### Plan vs apply separation

The two roles have different ARNs and different trust policies, so even a stolen plan token cannot apply:

- **Plan** runs on the `pull_request` event using `gha-deployer-readonly`. This is a read-only role, so the blast radius of a leaked plan-time token is limited to information disclosure, not change.
- **Apply** runs only on `push` to `main`, inside a GitHub Environment (`<env>-<bu>`) whose trust policy requires the `environment` OIDC claim — and prod environments require human approval before the job can even start.

**A note on forks.** This is an internal enterprise monorepo: contributors push branches within `org/tg-live`, they do not open PRs from personal forks. That matters for OIDC, because GitHub deliberately does **not** issue an OIDC token (`id-token`) to a workflow triggered by a `pull_request` from a fork, and never exposes repo/environment secrets to it. So even if a fork-based PR were opened, it could not assume *any* AWS role — not even the read-only plan role. We do not use `pull_request_target` (the event that would re-introduce this risk) anywhere. Net effect: fork PRs are inert from an AWS-access standpoint by design.

### App-team scoping

`gha-app-payments-deployer` in `bu-a-prd` has:

- Trust policy pinned to `repo:org/app-payments:environment:prd-bu-a`.
- Identity policy granted by the `golden-path-ecs-service` module: only ECS, ECR pull, log group create within `/payments/*`, target group register within `payments-tg`, Route53 record under `payments.bu-a.example.com`.
- Permissions boundary identical to the platform deployer's, ensuring the app team can never grant itself wider access.

If the app outgrows the golden path, the request goes to the platform team to widen the blueprint, not to add ad-hoc IAM in the app repo.

---

## 3. Human access

### IAM Identity Center

All human access is via SSO. Permission sets:

- `Platform-Admin` — assigned to platform team. Wide, but logged.
- `BU-Lead` — assigned per BU; can read all envs, write dev/stg, request prod.
- `BU-Developer` — read all envs of their BU, no write.
- `Auditor` — read-only across all accounts; assigned to security team.
- `Breakglass` — assignable JIT (see [operational-model.md](operational-model.md)).

Permission sets are defined in `account-factory/identity-center/`, version-controlled, and applied by AFT.

### MFA

Hardware-token MFA enforced via Identity Center policy. SCP denies any action without MFA for permission sets above `Read*`.

---

## 4. Secret management (Topic 9)

### Where secrets live

| Type | Storage | Rationale |
| --- | --- | --- |
| AWS API access | **Nowhere.** OIDC tokens are minted per job. | Eliminates the entire class. |
| App runtime secrets (DB password, API keys) | **AWS Secrets Manager** in the same account as the consuming workload, KMS-encrypted with a per-BU CMK. | Per-account isolation, automatic rotation hooks, fine-grained IAM. |
| Static config (feature flags, non-secret URLs) | **SSM Parameter Store** (`String`/`StringList`). | Cheaper than Secrets Manager, fine for non-sensitive values. |
| Cross-account/long-lived secrets (TLS root CA, signing keys) | **HashiCorp Vault** in the `shared-services` account, accessed via AppRole + workload identity. | Secrets Manager is per-account; Vault gives a single revocation surface for high-value secrets shared across BUs. We treat Vault as an optional add-on; small orgs may skip it and rely on Secrets Manager replication. |
| Non-AWS CI integrations (Slack webhook, Snyk token) | **GitHub Secrets** at the org level, scoped to specific environments. | Required because the consumer is GitHub itself. |

### What does *not* go in GitHub Secrets

- AWS access keys (we don't use them).
- Anything an application reads at runtime (apps fetch from Secrets Manager / Parameter Store directly, not via env vars baked at deploy time).
- Anything cross-BU.

### Injection patterns

- **Terraform-managed secrets**: a wrapper module `secrets-manager-secret` accepts a placeholder value (`"PLACEHOLDER_SET_VIA_ROTATION"`) and a rotation Lambda ARN. The actual value is set out-of-band by the rotation function, never by Terraform. Terraform manages the *resource*, not the *value*.
- **App runtime injection**: ECS task definitions reference `secrets:` ARNs; the ECS agent fetches them at task start. Lambdas use `aws-sdk` calls cached for the cold-start lifetime. K8s (if introduced later) uses the External Secrets Operator.
- **Workflow secrets**: GitHub Secrets are passed as `secrets:` to reusable workflows, never echoed.

### Rotation

- **AWS-managed rotation** for RDS, Redshift, DocumentDB, and similar (built-in Secrets Manager rotation Lambdas).
- **Custom rotation Lambdas** in `platform-modules/modules/secret-rotation-<type>` for IAM access keys (vendored applications), 3rd-party SaaS API keys (Snyk, Datadog), and Vault root tokens.
- **Rotation cadence** enforced by an AWS Config rule (`secrets-manager-rotation-enabled-check`) and a custom rule that flags secrets last rotated > 90 days ago.

---

## 5. Governance controls

### SCPs (preventive)

Mandatory SCPs at the `Workloads` OU level (cannot be bypassed even by account admins):

- Deny `iam:CreateAccessKey`, `iam:CreateUser` outside the `breakglass-bootstrap-*` exception path.
- Deny `*:DeleteCloudTrail`, `*:StopLogging`, `cloudtrail:UpdateTrail`.
- Deny `guardduty:Disable*`, `securityhub:Disable*`, `config:Delete*`.
- Deny `s3:PutBucketPublicAccessBlock` with `BlockPublicAcls=false`.
- Deny `kms:Disable*`, `kms:ScheduleKeyDeletion` on customer master keys tagged `tier=critical`.
- Deny use of unapproved regions (allow-list: e.g. `us-east-1`, `us-west-2`, `eu-west-1`, `ap-south-1`).
- Deny `ec2:*` on instances tagged `bu != aws:PrincipalTag/bu` (cross-BU isolation guardrail).

### AWS Config + Security Hub (detective)

- Config conformance pack from CIS AWS Foundations + AWS Foundational Security Best Practices, deployed by AFT to every account.
- Findings aggregated in `audit` account; high/critical findings auto-Slack the BU owner team and the platform on-call.
- A "Config-rule-as-code" repo lets us add custom rules through PR.

### Policy-as-code in the PR pipeline

`tg-plan.yml` runs (in addition to standard linters) an OPA/conftest pass over the JSON plan output. Policies live in `platform-workflows/policies/` and cover, e.g.:

- No public S3 bucket unless tagged `expose=true` and approved by `@org/security-team`.
- All RDS instances must have `storage_encrypted = true` and a KMS CMK arn (not the default).
- All IAM policies must use a permissions boundary.
- All security groups must not allow `0.0.0.0/0` on ports other than 80/443.
- Tagging policy compliance: every resource carries `bu`, `env`, `owner`, `cost-center`, `data-classification`.

OPA findings are gating. A narrow exception process exists but is deliberately high-friction and fully audited:

- An exception requires the `opa-exception-approved` label **and** an explicit approving review comment from `@org/security-team` on that PR — engineers cannot self-approve.
- Each exception names the specific policy waived, the reason, and an expiry date; the granting comment and label are preserved in the PR history (immutable audit trail).
- A weekly job enumerates all merged PRs that carried the label and posts the list to the security channel for review, and flags any exception that was meant to be temporary but whose underlying finding still exists past its expiry.
- Exceptions are tracked as a KPI (see [operational-model.md §6](operational-model.md)); a rising count is treated as a signal that a policy or a golden path needs to change, not that the gate should be loosened.

### Tagging and cost allocation

A platform-level tagging policy (enforced both via SCP `aws:RequestTag` conditions and via OPA in CI) requires every taggable resource to carry:

- `bu` (e.g. `bu-a`)
- `env` (`dev`/`stg`/`prd`)
- `owner` (team email)
- `cost-center` (chargeback code)
- `data-classification` (`public`/`internal`/`confidential`/`restricted`)
- `managed-by = terraform`

The wrapper modules in `platform-modules` set these from inputs and merge user-supplied tags on top, so app teams cannot accidentally omit them.

### Audit trail

- CloudTrail org trail → centralized S3 in `log-archive`, immutable via Object Lock.
- VPC Flow Logs + Route53 Resolver query logs → same bucket, partitioned by account+region+date, queryable via Athena.
- A read-only Athena workbook for security incidents pre-installed in `audit`.

---

## 6. Threat model snapshot

| Threat | Mitigation |
| --- | --- |
| Stolen GitHub PAT | We don't use PATs for AWS. OIDC tokens are short-lived and signed. |
| Malicious PR adding inline workflow that assumes apply role | `job_workflow_ref` condition pins the calling workflow to platform-owned ref; inline workflow assume-role fails. |
| Forked repo PR exfiltrating prod role | Plan role only runs on PRs; apply role's `sub` requires GitHub Environment, which forks cannot trigger. GitHub also withholds OIDC tokens from fork PRs, and we never use `pull_request_target`. |
| Compromised third-party GitHub Action | All third-party actions pinned to a commit SHA (not a movable tag); Renovate updates them via reviewed PRs. Privileged `id-token: write` granted only to jobs that need it. |
| Leaked Terraform plan artifact | Plans are envelope-encrypted with the account's tfstate KMS CMK before upload; the artifact is useless without `kms:Decrypt` in that account. |
| Compromised app-team CI exfiltrating BU's prod | App-team role's permissions boundary restricts to its blueprint resources only; cannot read other workloads. |
| Insider with platform admin keys | Org SCP denies key creation; CloudTrail org trail is immutable. Platform admin actions outside business hours alert. |
| State file leak | Encrypted with per-account KMS CMK; bucket policy denies any principal outside the account. |
| Drift / out-of-band change | Detected by nightly drift scan, alerted, reconciled (see [operational-model.md](operational-model.md)). |

---

## 7. Cross-references

- High-level overview of authentication: [architecture.md §6](architecture.md)
- OIDC sequence diagram: [../diagrams/oidc-trust.md](../diagrams/oidc-trust.md)
- Break-glass operational flow: [operational-model.md](operational-model.md)
- Permissions boundary rationale: [../examples/module-example.md](../examples/module-example.md)
- Self-service blueprint and how it constrains app-team IAM: [../examples/self-service-blueprint.md](../examples/self-service-blueprint.md)
