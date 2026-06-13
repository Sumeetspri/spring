# Drift detection

Nightly drift scans, dashboard, and remediation workflow.

```mermaid
flowchart LR
  subgraph schedule [Schedule]
    cron["Cron 02:00 UTC nightly<br/>+ on-demand workflow_dispatch"]
  end

  subgraph workflow [tg-drift workflow]
    matrix["Matrix: BU x env"]
    plan["terragrunt run-all plan<br/>-detailed-exitcode<br/>(role: gha-drift-scanner, read-only)"]
    upload["Upload plan JSONs to<br/>s3://platform-drift-...<br/>partitioned by bu/env/date"]
  end

  subgraph reporting [Reporting]
    dashboard["Drift dashboard<br/>Athena over S3"]
    slack["Slack #drift-alerts-&lt;bu&gt;"]
    issues["Auto-open GitHub issues<br/>tagged with BU lead"]
  end

  subgraph remediation [Remediation paths]
    direction TB
    pathA["A. IaC was right<br/>tg-apply re-applies<br/>closes issue"]
    pathB["B. World was intentionally changed<br/>reconciliation PR with<br/>terraform import + config update"]
    pathC["C. IaC was wrong<br/>PR to update<br/>tg-live or wrapper module"]
  end

  cron --> matrix --> plan --> upload --> dashboard
  plan --> slack
  plan --> issues
  issues --> pathA
  issues --> pathB
  issues --> pathC
  pathA --> closed(["Drift closed"])
  pathB --> closed
  pathC --> closed
```

SLA bands:

- **Critical drift** (IAM, security groups, public S3, CloudTrail) — reconciled within 4 hours; pages on-call.
- **Standard drift** — reconciled within 5 business days.
- **Drift open >30 days** — escalates to platform engineering manager and surfaces in monthly platform health review.

The drift workflow itself **never auto-applies**. We considered auto-revert and rejected it: drift may represent an intentional in-flight change that just hasn't been committed yet — auto-revert during a partial migration is a footgun.
