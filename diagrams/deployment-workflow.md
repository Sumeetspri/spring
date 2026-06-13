# Deployment workflow

Sequence from PR open through production apply, including the OIDC assume-role calls and the manual gate at prod.

```mermaid
sequenceDiagram
  autonumber
  actor Dev as Developer
  participant TGL as tg-live repo
  participant GHA as GitHub Actions
  participant OIDC as GitHub OIDC provider
  participant DEV as bu-a-dev AWS
  participant STG as bu-a-stg AWS
  participant PRD as bu-a-prd AWS
  actor Approver as Prod approver

  Dev->>TGL: Open PR modifying ecs-payments
  TGL->>GHA: trigger tg-plan workflow
  GHA->>OIDC: request token sub=pull_request
  OIDC-->>GHA: signed token
  GHA->>DEV: AssumeRoleWithWebIdentity gha-deployer-readonly
  DEV-->>GHA: short-lived creds
  GHA->>DEV: terragrunt plan
  GHA->>TGL: post sticky PR comment with plan diff + OPA report
  Note over TGL,GHA: tflint, tfsec, checkov, OPA all green

  Dev->>TGL: merge to main
  TGL->>GHA: trigger tg-apply env=dev
  GHA->>OIDC: request token sub=push env=dev-bu-a
  OIDC-->>GHA: signed token
  GHA->>DEV: AssumeRoleWithWebIdentity gha-deployer-apply
  DEV-->>GHA: short-lived creds
  GHA->>DEV: terragrunt apply

  GHA->>OIDC: request token env=stg-bu-a
  GHA->>STG: AssumeRoleWithWebIdentity gha-deployer-apply
  GHA->>STG: terragrunt apply

  GHA->>Approver: GitHub Environment prd-bu-a awaits approval
  Approver-->>GHA: approve after reviewing re-rendered prod plan
  GHA->>OIDC: request token env=prd-bu-a
  GHA->>PRD: AssumeRoleWithWebIdentity gha-deployer-apply
  GHA->>PRD: terragrunt apply
  GHA->>TGL: comment on PR with prod apply summary
```

Highlights:

- Plan and apply use **different IAM roles** with different trust conditions; a stolen plan token cannot apply.
- The `environment` claim in the OIDC token (e.g. `prd-bu-a`) is what makes the GitHub Environment approval gate a real security control, not just a UX gate.
- Approvers see the **prod re-plan** before approving — that's what they're approving, not the HCL diff.
