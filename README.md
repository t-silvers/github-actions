# `github-actions`

github actions, `workflow_call` workflows, and Renovate preset

## Index

| File                                                                                 | Desc                                                                                              |
| :----------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------ |
| [`actions/setup-mise`](actions/setup-mise/action.yml)                                | Composite action: `jdx/mise-action` + optional `~/.cache/uv` + optional `uv sync`                 |
| [`reusable-check.yml`](.github/workflows/reusable-check.yml)                         | Single-tier `task check` + optional OpenSpec, APM check, `ci-gate`                                |
| [`reusable-apm-check.yml`](.github/workflows/reusable-apm-check.yml)                 | Isolated `apm install --frozen`, `apm audit --ci`, and read-only `apm update --dry-run`           |
| [`reusable-tiered-python.yml`](.github/workflows/reusable-tiered-python.yml)         | Path-filtered `fast-checks` -> `integration` + optional OpenSpec/APM + `ci-gate`                  |
| [`reusable-release-artifacts.yml`](.github/workflows/reusable-release-artifacts.yml) | Opt-in `v*.*.*` tag artifact build (`contents: read`), release upload, optional OIDC PyPI publish |
| [`reusable-workflow-security.yml`](.github/workflows/reusable-workflow-security.yml) | Offline `zizmor`, `actionlint` (`shellcheck`), and `gitleaks` check (public or private repos)     |
| [`renovate/base.json5`](renovate/base.json5)                                         | Shareable Renovate preset (`github>t-silvers/github-actions//renovate/base.json5`)                |
| [`docs/multi-agent-worktrees.md`](docs/multi-agent-worktrees.md)                     | Multi-agent Git worktree isolation and reusable workflow tag rollout hygiene                      |

## Usage

Single-tier CI (`.github/workflows/ci.yml`):

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request: {}
permissions:
  contents: read
jobs:
  ci:
    uses: t-silvers/github-actions/.github/workflows/reusable-check.yml@v0.2.0
    with:
      verify_cmd: 'task check'
```

Optional private APM skill catalog authentication (prefer a dedicated read-only GitHub App with `Contents: Read-only` installed only on your catalog repo; `apm_token` remains supported as a fallback):

```yaml
jobs:
  ci:
    uses: t-silvers/github-actions/.github/workflows/reusable-check.yml@v0.2.0
    with:
      verify_cmd: 'task check'
      run_apm_check: true
      apm_app_repositories: '<skills-catalog-repo>'
    secrets:
      apm_app_client_id: ${{ secrets.APM_APP_CLIENT_ID }}
      apm_app_private_key: ${{ secrets.APM_APP_PRIVATE_KEY }}
```

Tiered Python CI (requires `pull-requests: read` for `dorny/paths-filter`):

```yaml
permissions:
  contents: read
  pull-requests: read
jobs:
  ci:
    uses: t-silvers/github-actions/.github/workflows/reusable-tiered-python.yml@v0.2.0
```

Release artifacts (opt-in on `v*.*.*` tag pushes; requires `contents: write`, plus `id-token: write` for OIDC PyPI):

```yaml
permissions:
  contents: write
  id-token: write
jobs:
  artifacts:
    uses: t-silvers/github-actions/.github/workflows/reusable-release-artifacts.yml@v0.2.0
    with:
      publish_pypi: false
```

Workflow & secret security audit (public or private repos; no Advanced Security needed):

```yaml
permissions:
  contents: read
jobs:
  security:
    uses: t-silvers/github-actions/.github/workflows/reusable-workflow-security.yml@v0.2.0
```

Composite action step:

```yaml
- uses: t-silvers/github-actions/actions/setup-mise@v0.2.0
  with:
    enable_uv_cache: 'true'
    uv_sync_args: '--locked'
```

Renovate preset (`renovate.json`):

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>t-silvers/github-actions//renovate/base.json5"]
}
```

## Verification

```sh
task check
```
