# Deployment workflow

> Topics covered: **10 GitHub Actions design**, **13 Deployment strategy**.
> Deliverable covered: **4 Deployment workflow**.

This document describes how a change moves from a developer's laptop to production, the GitHub Actions wiring that makes it work, and the controls applied at each gate.

> **In plain English.** This is the "how a change safely reaches customers" story. Nobody edits the live system by hand. An engineer proposes a change; an automated robot shows exactly what would change and checks it against safety rules; a colleague reviews and approves it; then the same change is rolled out automatically to the test area, then the rehearsal area, and finally — only after a human gives explicit approval — to the live (production) area. Unfamiliar terms are defined in the [Glossary](../README.md#9-glossary-plain-english).

---

## 1. Design principles

1. **The PR is the change interface.** No human types `terraform apply` against a real account. Every state-changing operation is the result of a merged PR.
2. **One workflow definition, many callers.** Reusable workflows live in `platform-workflows`. Every consumer repo (`tg-live`, app `infra/` overlays) calls them by `uses: org/platform-workflows/.github/workflows/tg-plan.yml@v3`.
3. **Plans are reviewed; applies are mechanical.** Reviewers approve a plan diff, not the diff of HCL — because the same HCL can produce different plans against different accounts.
4. **Promotion = re-running the same code with different inheritance.** No artifact promotion, no `terraform state mv` between envs, no env-specific branches. Dev/Staging/Prod inherit from the same module versions and the same `_envcommon/` overlay.
5. **Production gates exist where the brief requires them and nowhere else.** Over-gating slows recovery. The only mandatory manual gate is `prd` apply.

---

## 2. End-to-end flow

The full sequence is rendered in [../diagrams/deployment-workflow.md](../diagrams/deployment-workflow.md). Narrative version:

1. **Developer opens PR** against `tg-live` (or against an app `infra/` overlay).
2. **CI matrix figures out the diff.** A small "changed-paths" job inspects `git diff` and emits a JSON list of `(bu, env, region, component)` tuples affected.
3. **Plan job runs in parallel per tuple.** Each plan assumes the `gha-deployer-readonly` role in the target account via OIDC, runs `terragrunt plan -out=plan.tfplan -no-color`, uploads the plan as an artifact, and posts a sticky PR comment summarizing it (resource counts + first 200 lines of the diff).
4. **Static checks run in parallel.** `terraform fmt -check`, `terraform validate`, `tflint`, `tfsec`, `checkov`, `terragrunt hclfmt --check`, OPA/conftest against the plan JSON.
5. **Reviewers (CODEOWNERS) approve.** Branch protection requires at least one CODEOWNER approval and all required checks green.
6. **Merge to `main` triggers apply against `dev`.** The apply job downloads the plan artifact (or replans if expired) and runs `terragrunt apply plan.tfplan` against the dev account.
7. **`stg` apply runs after `dev`** with no manual gate (because Staging is meant to look like Prod, including the deploy mechanics — failing in stg should block prod automatically).
8. **`prd` apply requires manual approval.** GitHub Environment `prd-<bu>` requires N reviewers from a defined team. The plan re-runs against prod and is shown to approvers; on approval, apply proceeds.
9. **Post-apply.** A summary comment is added to the original PR with the prod plan diff, resource changes, and a link to the CloudTrail event range. Drift baseline for affected components is refreshed.

---

## 3. Workflow inventory (Topic 10 — how many?)

We deliberately keep the catalog small. There are **four** reusable workflows in `platform-workflows`:

| Workflow | Purpose | Inputs | Caller |
| --- | --- | --- | --- |
| `tg-plan.yml` | Detect changed paths, plan each, comment PR, run static analysis. | repo ref, working-dir filter | every consumer on `pull_request` |
| `tg-apply.yml` | Apply a previously-uploaded plan (or re-plan + apply) to a single env per BU. | env, bu, region, role-arn, plan-artifact-name | every consumer on `push: main` |
| `tg-drift.yml` | Run `terragrunt run-all plan -detailed-exitcode`, publish results to drift dashboard, open issues for non-zero exits. | bu, env (matrixable) | scheduled in `tg-live`, also ad-hoc |
| `module-release.yml` | Lint + test + tag + GitHub Release for `platform-modules`. | module path, semver bump | `platform-modules` on `push: main` |

A 5th, `bootstrap-account.yml`, lives inside `account-factory` because it's specialized — it only ever runs in the management account context.

Why not more (one per BU, one per env, etc.)? The reusable workflows already accept env/BU as inputs; duplicating per-BU adds ~50 YAML files with no functional difference and forks the change-management surface.

---

## 4. PR flow detail (Topic 13)

### Diff detection

The `tg-plan` workflow uses `tj-actions/changed-files` to enumerate changed files, then a small Python script reduces the list to the affected `live/<bu>/<env>/<region>/<component>` directories. Changes to `_envcommon/`, `bu.hcl`, `account.hcl`, etc. trigger plans for all consumers under that scope (which is exactly what we want).

```
Changed paths               →  Components to plan
live/bu-a/prd/us-east-1/ecs-payments/...   →  bu-a/prd/us-east-1/ecs-payments
live/_envcommon/ecs-service.hcl            →  every component including _envcommon/ecs-service.hcl
live/bu-a/prd/account.hcl                  →  every component under live/bu-a/prd/
```

A safety cap (e.g. "no PR may touch > 100 components") prevents accidental fan-out PRs that would block the runner pool.

### Plan caching and artifacts

- Each plan is uploaded as a GitHub artifact named `plan-<bu>-<env>-<region>-<component>-<sha>.tfplan`.
- On apply, the workflow tries to download the matching artifact. If it has expired (artifacts default to 90 days, ours are pinned to 7) or the SHA has changed, the workflow re-plans before applying. This avoids the "stale plan" footgun.
- Plans are encrypted with the per-account state KMS key before upload, because plans can contain sensitive references.

### PR comments

A single sticky comment per `(bu, env, component)` is maintained using a comment-update action (`marocchino/sticky-pull-request-comment`). The comment contains:

- A short header: `bu-a / prd / us-east-1 / ecs-payments — 2 to add, 1 to change, 0 to destroy`.
- A collapsible `<details>` block with the trimmed plan diff.
- Links to the static-check results and OPA policy report.
- A "what this means" footer that points to [docs/security-model.md](security-model.md) for any high-risk operations the plan contains (e.g. IAM changes, public S3 ACLs).

### Required checks (branch protection)

`tg-live` `main` branch requires:

- All `tg-plan / *` matrix jobs green.
- `tflint`, `tfsec`, `checkov`, `opa-policy` green.
- At least one CODEOWNER approval.
- "No stale review after force-push".
- Linear history (rebase merges only) so the apply commit SHA is reproducible.

---

## 5. Promotion model

### Why no per-env branches

Per-env branches (`dev`, `stg`, `prd`) sound natural but cause two pathologies:

- They drift. A hotfix lands in `prd` only and never makes it back to `dev`.
- They obscure history. "What's in stg right now?" requires looking at the branch tip of `stg`, which is divergent from `main`.

We use a **single `main` branch** with **environment-staged applies**:

```
PR merges to main
   │
   ▼
apply to <bu>-dev          (auto, on every merge)
   │
   ▼
apply to <bu>-stg          (auto, on green dev apply)
   │
   ▼  (manual approval, GitHub Environment "prd-<bu>")
apply to <bu>-prd
```

A per-component "freeze" file (`live/<bu>/prd/_freeze.yaml`) can pause prod applies during change-management windows; the workflow checks it and parks the run instead of failing.

### Approval model

GitHub Environments are used as the gate, not a separate approval app:

- `dev-<bu>` — no required reviewers; protected by branch protection alone.
- `stg-<bu>` — no required reviewers; same.
- `prd-<bu>` — required reviewers = `@org/<bu>-platform-leads` (min 1) + `@org/platform-team` (min 1). 30-minute wait timer to allow last-minute objections. Locked to `main` only.
- `breakglass-<bu>-prd` — separate environment used by the emergency change runbook (see [operational-model.md](operational-model.md)).

Approvers see the prod re-plan output before they approve; this is the artifact they actually review. HCL approval happened at PR time.

### Multi-region promotion

Within a single environment, a multi-region rollout (e.g. `us-east-1` then `eu-west-1`) is sequenced by ordering the matrix entries in the apply workflow. The second region only runs if the first applies cleanly. We do **not** run regions in parallel for prod, to keep blast radius small.

---

## 6. App-team `infra/` overlay flow

App teams own their app repo and a small `infra/` directory containing Terragrunt overlays for the golden-path blueprints (e.g. `infra/<env>/ecs-service.hcl` referencing `golden-path-ecs-service` from `platform-modules`).

Their CI calls the same reusable workflows. Authentication uses an app-team-scoped IAM role (`gha-app-<service>-deployer`) whose trust policy is locked to that app's repo and whose permissions are bounded by an IAM permissions boundary that allows only the resources their golden-path module is permitted to touch.

This means an app team **cannot** deploy a VPC or change IAM, even if they wanted to — the boundary policy denies those actions. They can only operate on the resource shapes their blueprint creates.

---

## 7. Failure handling

| Failure | Behavior |
| --- | --- |
| Plan fails on PR | PR check red. Developer iterates. |
| Apply fails on dev | `stg` and `prd` are not attempted. PR author is notified. Failed plan is preserved for inspection. |
| Apply fails on prd | Slack alert to platform on-call + BU on-call. Runbook in [operational-model.md](operational-model.md) section "rollback or roll-forward". |
| Drift detected | Issue auto-opened tagged with BU lead; not a blocker for current PRs. |
| OIDC token assume fails | Workflow halts with a clear error pointing at the `gha-deployer-*` trust policy doc. |

We deliberately do not auto-rollback on apply failure: Terraform state may already reflect partial changes, and the right action depends on the resource type. The runbook decides between roll-forward (most common — fix the bad input) and `terraform state rm` + manual remediation.

---

## 8. Cross-references

- Reusable workflow YAML pseudocode: [../examples/github-actions-workflows.md](../examples/github-actions-workflows.md)
- Sequence diagram: [../diagrams/deployment-workflow.md](../diagrams/deployment-workflow.md)
- OIDC trust mechanics: [security-model.md](security-model.md)
- Emergency change runbook: [operational-model.md](operational-model.md)
- Self-service request → PR: [../examples/self-service-blueprint.md](../examples/self-service-blueprint.md)
