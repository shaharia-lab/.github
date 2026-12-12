# AGENTS.md

`shaharia-lab/.github` is the organization-wide community health, profile, and CI/CD template repository for the `shaharia-lab` GitHub organization.

## Directory Layout

- `profile/README.md` — public GitHub organization profile README
- `SECURITY.md` — default security policy inherited by all `shaharia-lab` repositories without their own `SECURITY.md`
- `workflow-templates/` — starter GitHub Actions workflow templates (`go-ci.yml` + `go-ci.properties.json`) surfaced in the Actions UI for org repos
- `.github/workflows/reusable-container-build.yml` — reusable `workflow_call` workflow for hardened container builds, keyless Cosign signing, and SLSA build provenance attestations
- `.github/dependabot.yml` — Dependabot configuration for this repository and copy-paste reference for org repositories
- `.github/FUNDING.yml` — default funding links for org repositories
- `.pre-commit-config.yaml` — local hygiene and workflow validation hooks

## Validation

This repository has no application build or unit test suite. Validate YAML, JSON, and GitHub Actions workflows locally before pushing:

```bash
pre-commit run --all-files
```

## Git Hooks

Git hooks are configured in `.pre-commit-config.yaml`:
- **Commit stage (`pre-commit`)**: merge/case conflict checks, large-file and private-key detection, YAML/JSON syntax validation, `.env` guard, `master` branch commit protection, and `actionlint` on `.github/workflows/`.

Install locally with:

```bash
pre-commit install --install-hooks
```

## Conventions & Gotchas

- The default branch is `master`.
- This repository is **public** — never reference private repositories, internal hosts, or internal issue trackers in files, comments, commit messages, or pull requests.
- Pin every GitHub Action in `.github/workflows/` and `workflow-templates/` to a full 40-character commit SHA with a version comment (e.g. `# v4.2.2`), and declare top-level `permissions: { contents: read }`.
- `workflow-templates/*.yml` uses GitHub's `$default-branch` placeholder and is not executed directly; `actionlint` is scoped to `.github/workflows/` accordingly.
