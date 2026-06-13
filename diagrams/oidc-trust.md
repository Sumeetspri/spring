# OIDC trust

How a GitHub Actions job authenticates to AWS with no static credentials.

```mermaid
sequenceDiagram
  autonumber
  participant Job as GitHub Actions job
  participant OIDC as GitHub OIDC issuer
  participant STS as AWS STS
  participant ROLE as IAM Role gha-deployer-apply
  participant ACCT as AWS target account

  Job->>OIDC: request id_token aud=sts.amazonaws.com
  OIDC-->>Job: signed JWT with claims repo, ref, sub, environment, job_workflow_ref
  Job->>STS: AssumeRoleWithWebIdentity RoleArn=ROLE WebIdentityToken=JWT
  STS->>STS: validate signature against OIDC provider in target account
  STS->>ROLE: evaluate trust policy
  Note over ROLE: Trust requires ALL of <br/> aud=sts.amazonaws.com <br/> sub=repo:org/tg-live:environment:prd-bu-a <br/> job_workflow_ref=org/platform-workflows/.github/workflows/tg-apply.yml@refs/tags/v3.*
  ROLE-->>STS: allow or deny
  STS-->>Job: temporary credentials 15 to 60 min TTL
  Job->>ACCT: AWS API calls bounded by role policy + permissions boundary + SCP
```

Why each pin matters:

- **`aud`** — standard, prevents token reuse against a different audience.
- **`sub`** — pins the calling repo and (for apply) the GitHub Environment, which itself requires manual approval for prod.
- **`job_workflow_ref`** — pins the *reusable workflow* so an attacker who lands a malicious inline workflow in a PR cannot assume the apply role; only `tg-apply.yml@v3.*` from the platform-owned `platform-workflows` repo can.

The trust policy lives in `account-factory/aft/global-customizations/oidc-roles/`. Updating it is a PR — the trust evolves alongside our workflow tags (e.g. `v3.*` → `v4.*` when we cut a major bump in the reusable workflows).
