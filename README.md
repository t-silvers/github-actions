# `github-actions`

Reusable `workflow_call` check workflow and Renovate preset (`t-silvers/github-actions`).

## Index

| File                                                         | Desc                                                                                                             |
| :----------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------- |
| [`reusable-check.yml`](.github/workflows/reusable-check.yml) | Single-path `task check` (with `jdx/mise-action` + optional `uv sync --locked`) + optional APM check + `ci-gate` |
| [`renovate/base.json5`](renovate/base.json5)                 | Shareable Renovate preset (`github>t-silvers/github-actions//renovate/base.json5`)                               |

## Usage

Standard CI (`.github/workflows/ci.yml`, pin the `v1.0.0` commit SHA):

```yaml
name: 'CI'

'on':
  push:
    branches: ['main']
  pull_request: {}

permissions:
  contents: read

jobs:
  ci:
    uses: t-silvers/github-actions/.github/workflows/reusable-check.yml@<v1.0.0-sha> # v1.0.0
```

Optional `uv` cache and private APM skill catalog check:

```yaml
jobs:
  ci:
    uses: t-silvers/github-actions/.github/workflows/reusable-check.yml@<v1.0.0-sha> # v1.0.0
    with:
      enable_uv_cache: true
      run_apm_check: true
      apm_app_repositories: '<skills-catalog-repo>'
    secrets:
      apm_app_client_id: ${{ secrets.APM_APP_CLIENT_ID }}
      apm_app_private_key: ${{ secrets.APM_APP_PRIVATE_KEY }}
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
