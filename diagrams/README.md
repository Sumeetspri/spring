# Diagrams

All diagrams in this folder are written as **Mermaid** sources embedded in markdown files. GitHub renders them natively in the PR/file UI; no PNG checked into the repo.

## Why Mermaid

- Source-controlled and reviewable in PRs.
- Re-usable in TechDocs / Backstage and in IDE previews without extra tooling.
- No drift between "the diagram" and "the description" because they're both in the same file.

## How to render to PNG (if needed)

If a slide deck or print-out wants PNGs:

```
# install once
npm install -g @mermaid-js/mermaid-cli

# extract Mermaid blocks to .mmd files first (any small script will do)
# then render:
mmdc -i platform-architecture.mmd -o platform-architecture.png -w 1600
```

A small `Makefile` could automate this, but it's deliberately not committed because the canonical source is the markdown.

## Index

| File | Purpose | Referenced from |
| --- | --- | --- |
| [platform-architecture.md](platform-architecture.md) | Org → BUs → 3 accounts; GitHub repos + OIDC edges | [README](../README.md), [docs/architecture.md](../docs/architecture.md) |
| [repository-structure.md](repository-structure.md) | Repo boundaries and ownership | [examples/repository-layout.md](../examples/repository-layout.md) |
| [deployment-workflow.md](deployment-workflow.md) | End-to-end PR → prod sequence | [docs/deployment-workflow.md](../docs/deployment-workflow.md) |
| [oidc-trust.md](oidc-trust.md) | GitHub OIDC token claims → IAM trust policy → assume role | [docs/security-model.md](../docs/security-model.md) |
| [account-onboarding.md](account-onboarding.md) | AFT-driven account creation flow for a new BU | [docs/architecture.md](../docs/architecture.md) |
| [drift-detection.md](drift-detection.md) | Scheduled scan → dashboard → remediation | [docs/operational-model.md](../docs/operational-model.md) |
