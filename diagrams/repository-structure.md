# Repository structure

Boundaries, ownership, and consumption edges between the platform-owned repos and application repos.

```mermaid
flowchart LR
  subgraph platform [Platform-owned]
    direction TB
    PM["platform-modules<br/>wrapper + golden-path modules<br/>semver tags"]
    PW["platform-workflows<br/>reusable workflows<br/>OPA policies, runbooks"]
    AF["account-factory<br/>AFT, OUs, SCPs, Identity Center"]
    TGL["tg-live<br/>all concrete envs<br/>per-BU CODEOWNERS"]
  end

  subgraph apps [App-owned]
    direction TB
    A1["app-payments<br/>infra/dev|stg|prd/*.hcl"]
    A2["app-orders<br/>infra/dev|stg|prd/*.hcl"]
    A3["app-checkout<br/>infra/dev|stg|prd/*.hcl"]
  end

  subgraph templates [Templates]
    direction TB
    BS[Backstage scaffolder]
    PT[platform-templates]
  end

  PM -->|"source = ...//modules/X?ref=vX.Y.Z"| TGL
  PM -->|same| A1
  PM -->|same| A2
  PM -->|same| A3

  PW -->|"uses: org/platform-workflows/.github/workflows/...@v3"| TGL
  PW -->|same| A1
  PW -->|same| A2
  PW -->|same| A3
  PW -->|same| AF

  AF -->|provisions accounts referenced in| TGL

  PT -->|scaffold| A1
  PT -->|scaffold| A2
  PT -->|scaffold| A3
  BS --> PT
```

Ownership summary:

- `platform-modules`, `platform-workflows`, `account-factory`, `tg-live` (root + `_envcommon` + `_global`) → `@org/platform-team`.
- `tg-live/live/<bu>/` → `@org/<bu>-platform-leads` + `@org/platform-team` (both required on PR).
- `app-<service>/infra/` → `@org/<service-team>` + `@org/<bu>-platform-leads`.

This puts platform leverage in 4 small repos and gives every application team a tight, well-scoped surface they own.
