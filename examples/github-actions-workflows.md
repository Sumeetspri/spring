# GitHub Actions workflow examples

> Topic covered: **10 GitHub Actions design** (concrete YAML pseudocode).

This file shows the four reusable workflows in `platform-workflows` and how a consumer repo (`tg-live`) calls them. The YAML is illustrative — production version would have additional polish (concurrency, timeouts, cache hits, error classification) but the shape is correct.

---

## 1. Reusable workflow — `tg-plan.yml`

`platform-workflows/.github/workflows/tg-plan.yml`

```yaml
name: tg-plan

on:
  workflow_call:
    inputs:
      working_directory:
        description: "Path within the consumer repo containing terragrunt configs"
        type: string
        default: "."
      terragrunt_version:
        type: string
        default: "0.66.0"
      terraform_version:
        type: string
        default: "1.9.0"
    secrets:
      slack_webhook:
        required: false

permissions:
  id-token: write       # OIDC
  contents: read
  pull-requests: write  # to post comments

jobs:
  changed-paths:
    runs-on: ubuntu-latest
    outputs:
      matrix: ${{ steps.detect.outputs.matrix }}
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - id: detect
        uses: org/platform-workflows/actions/tg-changed-paths@v3
        with:
          working_directory: ${{ inputs.working_directory }}
          max_components: 100

  plan:
    needs: changed-paths
    if: ${{ needs.changed-paths.outputs.matrix != '[]' }}
    strategy:
      fail-fast: false
      max-parallel: 20
      matrix:
        component: ${{ fromJson(needs.changed-paths.outputs.matrix) }}
    runs-on: ubuntu-latest
    env:
      TG_DEPLOY_ROLE_NAME: gha-deployer-readonly
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: ${{ inputs.terraform_version }}
      - uses: gruntwork-io/terragrunt-action@v2
        with:
          tg_version: ${{ inputs.terragrunt_version }}

      - name: Resolve target account role
        id: account
        run: |
          ./scripts/resolve-role.sh "${{ matrix.component.path }}" >> "$GITHUB_OUTPUT"
        # outputs: role_arn, region

      - name: Configure AWS credentials (OIDC)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ steps.account.outputs.role_arn }}
          aws-region: ${{ steps.account.outputs.region }}
          role-session-name: gha-plan-${{ github.run_id }}

      - name: terragrunt plan
        id: plan
        run: |
          cd "${{ matrix.component.path }}"
          terragrunt plan -no-color -out=plan.tfplan -lock-timeout=5m | tee plan.txt
          terragrunt show -json plan.tfplan > plan.json

      - name: OPA policies
        uses: org/platform-workflows/actions/opa-eval@v3
        with:
          plan_json: ${{ matrix.component.path }}/plan.json
          policies: org/platform-workflows/policies@v3

      - name: Static analysis
        run: |
          tflint --recursive
          tfsec ${{ matrix.component.path }}
          checkov -d ${{ matrix.component.path }} --quiet

      - name: Upload plan artifact
        uses: actions/upload-artifact@v4
        with:
          name: plan-${{ matrix.component.id }}-${{ github.sha }}
          path: |
            ${{ matrix.component.path }}/plan.tfplan
            ${{ matrix.component.path }}/plan.json
            ${{ matrix.component.path }}/plan.txt
          retention-days: 7

      - name: Sticky PR comment
        uses: org/platform-workflows/actions/tg-plan-comment@v3
        with:
          component_id: ${{ matrix.component.id }}
          plan_txt: ${{ matrix.component.path }}/plan.txt
          opa_results: opa-results.json
```

Key points:

- **OIDC** via `permissions: id-token: write` and `aws-actions/configure-aws-credentials`.
- **Per-component matrix** built from `changed-paths` output, parallelized but capped at 20 concurrent (configurable).
- **Plan artifact retained 7 days** so apply can reuse it without replanning.
- **OPA + tfsec + checkov** gate the plan; failures bubble up.
- **Sticky comment per component** keeps PR readable.

---

## 2. Reusable workflow — `tg-apply.yml`

`platform-workflows/.github/workflows/tg-apply.yml`

```yaml
name: tg-apply

on:
  workflow_call:
    inputs:
      bu:           { type: string, required: true }
      env:          { type: string, required: true }    # dev/stg/prd
      region:       { type: string, required: true }
      working_directory: { type: string, default: "." }
      plan_artifact: { type: string, required: false }   # optional
      terragrunt_version: { type: string, default: "0.66.0" }
      terraform_version:  { type: string, default: "1.9.0" }

permissions:
  id-token: write
  contents: read
  pull-requests: write
  issues: write

jobs:
  freeze-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: |
          if [[ -f "live/${{ inputs.bu }}/${{ inputs.env }}/_freeze.yaml" ]]; then
            echo "::error ::Change freeze active for ${{ inputs.bu }}/${{ inputs.env }}"; exit 1
          fi

  apply:
    needs: freeze-check
    runs-on: ubuntu-latest
    environment: ${{ inputs.env }}-${{ inputs.bu }}   # GitHub Environment gate
    env:
      TG_DEPLOY_ROLE_NAME: gha-deployer-apply
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
        with: { terraform_version: ${{ inputs.terraform_version }} }
      - uses: gruntwork-io/terragrunt-action@v2
        with: { tg_version: ${{ inputs.terragrunt_version }} }

      - name: Resolve target account role
        id: account
        run: ./scripts/resolve-role.sh "${{ inputs.working_directory }}" >> "$GITHUB_OUTPUT"

      - name: Configure AWS credentials (OIDC)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ steps.account.outputs.role_arn }}
          aws-region: ${{ inputs.region }}
          role-session-name: gha-apply-${{ github.run_id }}

      - name: Download plan (if available)
        if: ${{ inputs.plan_artifact != '' }}
        uses: actions/download-artifact@v4
        with: { name: ${{ inputs.plan_artifact }}, path: ${{ inputs.working_directory }} }

      - name: Re-plan if no artifact or stale
        id: replan
        run: |
          cd "${{ inputs.working_directory }}"
          if [[ ! -f plan.tfplan ]]; then
            terragrunt plan -no-color -out=plan.tfplan -lock-timeout=5m
          fi

      - name: terragrunt apply
        run: |
          cd "${{ inputs.working_directory }}"
          terragrunt apply -no-color -auto-approve -lock-timeout=5m plan.tfplan

      - name: Refresh drift baseline
        run: |
          cd "${{ inputs.working_directory }}"
          terragrunt plan -detailed-exitcode -no-color || \
            { code=$?; if [[ $code != 0 && $code != 2 ]]; then exit $code; fi; }

      - name: Comment on origin PR
        uses: org/platform-workflows/actions/tg-apply-comment@v3
        with:
          pr_number: ${{ github.event.workflow_run.pull_requests[0].number }}
          summary: ${{ inputs.bu }}/${{ inputs.env }}/${{ inputs.region }}
```

Key points:

- **`environment:`** is the only knob that gates prod. `prd-bu-a` requires reviewers; `dev-bu-a` does not. This is why we don't need a separate "approval" job.
- **Freeze file** check is a cheap, file-based change-management gate.
- **Refresh drift baseline** is implicit: any leftover drift after apply is logged.
- **Apply role differs from plan role** by `TG_DEPLOY_ROLE_NAME`. The trust policy on the apply role is also different (pinned to `environment:` claim).

---

## 3. Reusable workflow — `tg-drift.yml`

`platform-workflows/.github/workflows/tg-drift.yml`

```yaml
name: tg-drift

on:
  workflow_call:
    inputs:
      bu:    { type: string, required: true }
      env:   { type: string, required: true }
      working_directory: { type: string, default: "." }
      terragrunt_version: { type: string, default: "0.66.0" }
      terraform_version:  { type: string, default: "1.9.0" }

permissions:
  id-token: write
  contents: read
  issues: write   # auto-open drift issues

jobs:
  scan:
    runs-on: ubuntu-latest
    env:
      TG_DEPLOY_ROLE_NAME: gha-drift-scanner
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
        with: { terraform_version: ${{ inputs.terraform_version }} }
      - uses: gruntwork-io/terragrunt-action@v2
        with: { tg_version: ${{ inputs.terragrunt_version }} }

      - name: Resolve target role
        id: account
        run: ./scripts/resolve-role.sh "${{ inputs.working_directory }}" >> "$GITHUB_OUTPUT"

      - name: Configure AWS credentials (OIDC)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ steps.account.outputs.role_arn }}
          aws-region: ${{ steps.account.outputs.region }}
          role-session-name: gha-drift-${{ github.run_id }}

      - name: terragrunt run-all plan
        id: plan
        run: |
          cd "${{ inputs.working_directory }}/live/${{ inputs.bu }}/${{ inputs.env }}"
          set +e
          terragrunt run-all plan -detailed-exitcode -no-color \
            --terragrunt-non-interactive --terragrunt-out-dir "$RUNNER_TEMP/plans"
          echo "exit_code=$?" >> "$GITHUB_OUTPUT"

      - name: Upload drift artifacts to S3
        run: |
          aws s3 sync "$RUNNER_TEMP/plans" \
            "s3://platform-drift-${{ steps.account.outputs.region }}/bu-${{ inputs.bu }}/env-${{ inputs.env }}/$(date -u +%F)/"

      - name: Open drift issues
        if: ${{ steps.plan.outputs.exit_code == '2' }}
        uses: org/platform-workflows/actions/drift-issue@v3
        with:
          bu: ${{ inputs.bu }}
          env: ${{ inputs.env }}
          plans_dir: ${{ runner.temp }}/plans

      - name: Slack summary
        if: always()
        uses: org/platform-workflows/actions/drift-slack@v3
        with:
          channel: "#drift-alerts-${{ inputs.bu }}"
          exit_code: ${{ steps.plan.outputs.exit_code }}
```

Key points:

- **`gha-drift-scanner`** is read-only; this workflow cannot apply.
- **`-detailed-exitcode`** distinguishes "no diff" (0), "error" (1), "diff" (2).
- **Plan JSON archived to S3** for the drift dashboard / Athena.
- **GitHub issues opened** with the BU lead tag; remediation tracked there.

---

## 4. Reusable workflow — `module-release.yml`

`platform-workflows/.github/workflows/module-release.yml`

```yaml
name: module-release

on:
  workflow_call:
    inputs:
      module_path: { type: string, required: true }   # e.g. modules/vpc
      release_type: { type: string, required: true }  # patch/minor/major (from PR label)

permissions:
  contents: write   # to push tags
  pull-requests: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
      - run: |
          cd "${{ inputs.module_path }}"
          terraform fmt -check -recursive
          terraform init -backend=false
          terraform validate
          tflint
          tfsec .
      - name: terraform-docs check
        run: |
          terraform-docs markdown table --output-file README.md --output-mode inject .
          git diff --exit-code -- "${{ inputs.module_path }}/README.md"
      - name: terratest examples
        env:
          TG_DEPLOY_ROLE_NAME: module-ci
        run: |
          cd "${{ inputs.module_path }}/examples/basic"
          go test -v -timeout 30m ./...

  tag:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - id: ver
        run: ./scripts/next-version.sh "${{ inputs.module_path }}" "${{ inputs.release_type }}" >> "$GITHUB_OUTPUT"
      - name: Refuse to re-tag
        run: |
          if git rev-parse "${{ steps.ver.outputs.tag }}" >/dev/null 2>&1; then
            echo "Tag already exists"; exit 1
          fi
      - name: Update CHANGELOG
        run: ./scripts/update-changelog.sh "${{ inputs.module_path }}" "${{ steps.ver.outputs.semver }}"
      - name: Commit and tag
        run: |
          git config user.name "platform-bot"
          git config user.email "platform-bot@example.com"
          git commit -am "release: ${{ steps.ver.outputs.tag }}"
          git tag -a "${{ steps.ver.outputs.tag }}" -m "${{ steps.ver.outputs.tag }}"
          git tag -f "${{ steps.ver.outputs.major_tag }}" "${{ steps.ver.outputs.tag }}^{}"  # floating major
          git push origin HEAD --tags --force-with-lease
      - name: GitHub Release
        uses: softprops/action-gh-release@v2
        with:
          tag_name: ${{ steps.ver.outputs.tag }}
          generate_release_notes: true
```

---

## 5. Caller workflow in `tg-live`

`tg-live/.github/workflows/plan.yml`

```yaml
name: plan
on:
  pull_request:
    paths:
      - "live/**"
      - "_envcommon/**"
      - "_global/**"
      - "root.hcl"

jobs:
  plan:
    uses: org/platform-workflows/.github/workflows/tg-plan.yml@v3
    with:
      working_directory: "."
    secrets:
      slack_webhook: ${{ secrets.PLATFORM_SLACK_WEBHOOK }}
```

`tg-live/.github/workflows/apply.yml`

```yaml
name: apply
on:
  push:
    branches: [main]

jobs:
  detect-changed:
    runs-on: ubuntu-latest
    outputs:
      matrix: ${{ steps.x.outputs.matrix }}
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - id: x
        uses: org/platform-workflows/actions/tg-changed-paths@v3
        with: { working_directory: "." }

  apply-dev:
    needs: detect-changed
    if: ${{ needs.detect-changed.outputs.matrix != '[]' }}
    strategy:
      fail-fast: false
      matrix:
        component: ${{ fromJson(needs.detect-changed.outputs.matrix) }}
    uses: org/platform-workflows/.github/workflows/tg-apply.yml@v3
    with:
      bu: ${{ matrix.component.bu }}
      env: dev
      region: ${{ matrix.component.region }}
      working_directory: ${{ matrix.component.path }}
      plan_artifact: plan-${{ matrix.component.id }}-${{ github.sha }}

  apply-stg:
    needs: apply-dev
    strategy:
      fail-fast: false
      matrix:
        component: ${{ fromJson(needs.detect-changed.outputs.matrix) }}
    uses: org/platform-workflows/.github/workflows/tg-apply.yml@v3
    with:
      bu: ${{ matrix.component.bu }}
      env: stg
      region: ${{ matrix.component.region }}
      working_directory: ${{ matrix.component.path }}

  apply-prd:
    needs: apply-stg
    strategy:
      fail-fast: false
      matrix:
        component: ${{ fromJson(needs.detect-changed.outputs.matrix) }}
    uses: org/platform-workflows/.github/workflows/tg-apply.yml@v3
    with:
      bu: ${{ matrix.component.bu }}
      env: prd
      region: ${{ matrix.component.region }}
      working_directory: ${{ matrix.component.path }}
    # GitHub Environment "prd-<bu>" requires manual approval
```

`tg-live/.github/workflows/drift.yml`

```yaml
name: drift
on:
  schedule:
    - cron: "0 2 * * *"   # 02:00 UTC nightly; per-BU shifts handled in the action
  workflow_dispatch: {}

jobs:
  scan:
    strategy:
      fail-fast: false
      matrix:
        bu: [bu-a, bu-b, bu-c]
        env: [dev, stg, prd]
    uses: org/platform-workflows/.github/workflows/tg-drift.yml@v3
    with:
      bu: ${{ matrix.bu }}
      env: ${{ matrix.env }}
```

---

## 6. Why so few workflows

We deliberately resist the pull to add per-BU or per-env workflow files. Reasons:

- **Drift between consumers**. With 50 BUs, copy-pasted workflow YAML diverges; a fix to one is a fix to one.
- **Reviewability**. The whole CI surface fits in 4 files in `platform-workflows`. New hires read it in an afternoon.
- **Single place to introduce a control**. Adding a new policy gate is one PR.
- **Consistent observability**. Every plan/apply emits the same shape of logs and metrics.

Trade-offs we accepted:

- Reusable workflows can't be debugged by `act` locally as easily as inline workflows. We mitigate with thorough integration tests in a `module-ci` AWS account and a self-test workflow.
- Updating a reusable workflow in a backward-incompatible way means bumping `@v3` to `@v4` in every consumer; we prefer this over silent behavior drift.

---

## 7. Cross-references

- Sequence diagram of the flow: [../diagrams/deployment-workflow.md](../diagrams/deployment-workflow.md)
- OIDC trust mechanics referenced by `configure-aws-credentials`: [../docs/security-model.md §2](../docs/security-model.md)
- Drift remediation runbook: [../docs/operational-model.md §3](../docs/operational-model.md)
- Module release pipeline detail: [module-example.md §4](module-example.md)
