# Platform architecture

High-level view of the AWS Organization, the platform repos, and the data flow between GitHub Actions and AWS via OIDC.

```mermaid
flowchart LR
  subgraph github [GitHub]
    direction TB
    PM[platform-modules]
    TGL[tg-live]
    PW[platform-workflows]
    AF[account-factory]
    APP["app-&lt;service&gt; repos"]
  end

  subgraph org [AWS Organization]
    direction TB
    MGMT["mgmt account<br/>Control Tower + AFT"]
    subgraph security [Security OU]
      AUDIT[audit]
      LOG[log-archive]
    end
    subgraph network [Network OU]
      NET["network<br/>TGW + IPAM + Route53"]
    end
    subgraph shared [Shared-Services OU]
      SS["shared-services<br/>ECR, KMS, Backstage"]
    end
    subgraph buA [Workloads OU - bu-a]
      BAD[bu-a-dev]
      BAS[bu-a-stg]
      BAP[bu-a-prd]
    end
    subgraph buB [Workloads OU - bu-b]
      BBD[bu-b-dev]
      BBS[bu-b-stg]
      BBP[bu-b-prd]
    end
  end

  PM -->|consumed via semver tag| TGL
  PM -->|consumed via semver tag| APP
  PW -->|reusable workflows| TGL
  PW -->|reusable workflows| APP
  PW -->|reusable workflows| AF
  AF -->|provisions accounts via AFT| MGMT
  MGMT -->|baseline + SCPs| buA
  MGMT -->|baseline + SCPs| buB
  MGMT -->|baseline + SCPs| security
  MGMT -->|baseline + SCPs| network
  MGMT -->|baseline + SCPs| shared

  TGL -.->|OIDC assume gha-deployer-*| BAD
  TGL -.->|OIDC assume gha-deployer-*| BAS
  TGL -.->|OIDC assume gha-deployer-*| BAP
  TGL -.->|OIDC assume gha-deployer-*| BBD
  TGL -.->|OIDC assume gha-deployer-*| BBS
  TGL -.->|OIDC assume gha-deployer-*| BBP

  APP -.->|OIDC assume gha-app-*-deployer| BAD
  APP -.->|OIDC assume gha-app-*-deployer| BAS
  APP -.->|OIDC assume gha-app-*-deployer| BAP

  BAP -->|CloudTrail| LOG
  BAS -->|CloudTrail| LOG
  BAD -->|CloudTrail| LOG
  BBP -->|CloudTrail| LOG
  AUDIT -->|aggregated findings| SS
```

Key edges:

- Solid arrows = build-time/dependency edges (module consumption, workflow reuse, account vending).
- Dashed arrows = runtime AWS API calls authenticated via OIDC.
- Each BU's three accounts are isolated (shared-nothing); cross-BU traffic flows only via Transit Gateway in `network` with explicit route-table allow-listing.
