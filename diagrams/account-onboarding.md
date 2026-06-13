# Account onboarding

Onboarding a new Business Unit. Time-to-onboard target: <1 day end-to-end.

```mermaid
flowchart TB
  request(["New BU request<br/>name, owner, cost center"])
  pr1["PR against<br/>account-factory/aft/account-requests/bus/bu-x.tf<br/>declares 3 accounts + OU + tags"]
  review1{"Cloud governance<br/>+ platform team review"}
  merge1[Merge to main]
  aft[AFT pipeline runs in mgmt account]

  subgraph baseline [AFT customizations applied to each new account]
    direction TB
    ct[Control Tower vends account]
    base["Baseline:<br/>- OIDC provider<br/>- gha-deployer-* roles<br/>- gha-drift-scanner role<br/>- breakglass-emergency role<br/>- Terraform state S3 + DynamoDB<br/>- KMS CMK for state<br/>- CloudTrail + GuardDuty + Config + Security Hub<br/>- IAM Identity Center group bindings"]
    scp["OU SCPs attached<br/>region allow-list, deny-IAM-users, etc."]
  end

  scaffold["Scaffold tg-live/live/bu-x/<br/>via platform-templates<br/>generates dev/stg/prd skeletons"]
  pr2["PR against tg-live for<br/>baseline components<br/>vpc, iam-baseline, kms, logging"]
  review2{"BU lead<br/>+ platform team review"}
  merge2["Merge then tg-apply<br/>provisions baseline"]

  catalog["Backstage catalog updated<br/>BU registered, blueprints visible"]
  ready(["BU ready<br/>App teams can self-serve"])

  request --> pr1 --> review1 --> merge1 --> aft
  aft --> ct --> base --> scp
  scp --> scaffold --> pr2 --> review2 --> merge2 --> catalog --> ready
```

Notes:

- **Two PRs** total: one in `account-factory` to vend accounts, one in `tg-live` to apply the baseline. Both can be auto-generated; reviewers are the only humans on the critical path.
- **Everything is reversible** — closing a BU is the same flow in reverse, plus AFT account suspension.
- **The platform team approves both PRs** so we can spot-check the BU's IPAM CIDR, owner email, region selection, etc.
