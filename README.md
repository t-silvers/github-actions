# `github-actions`

Reusable `workflow_call` workflows and shareable Renovate preset (`t-silvers/github-actions`).

## Index

| File                                                             | Desc                                                                                                                                                                                                                                                                |
| :--------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [`reusable-ci.yml`](.github/workflows/reusable-ci.yml)           | Unified secret-free CI: `check` ([`zizmorcore/zizmor-action`](https://github.com/zizmorcore/zizmor-action) + [`jdx/jactionlint`](https://github.com/jdx/jactionlint) + `mise` + auto `uv` + `task check`) → `apm-check` (`apm.yml`) & `docker-build` (`Dockerfile`) |
| [`reusable-runseal.yml`](.github/workflows/reusable-runseal.yml) | Sandboxed command/delivery runner via [`nolabs-ai/runseal`](https://github.com/nolabs-ai/runseal) (`nono`/Landlock + L7 credential proxy for secret-bearing publish/release jobs or repo-scoped `runseal.json`)                                                     |
| [`renovate/base.json5`](renovate/base.json5)                     | Shareable Renovate preset (`github>t-silvers/github-actions//renovate/base.json5`)                                                                                                                                                                                  |
| [`docs/actions.md`](docs/actions.md)                             | Catalog of pinned third-party GitHub Actions and adoption policy                                                                                                                                                                                                    |

## Usage

Standard CI (`.github/workflows/ci.yml`, pin the release commit SHA):

```yaml
name: CI

'on':
  push:
    branches: [main]
  pull_request: {}

concurrency:
  group: '${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}'
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

permissions:
  contents: read

jobs:
  ci:
    uses: t-silvers/github-actions/.github/workflows/reusable-ci.yml@<v0.3.0-sha> # v0.3.0
```

`apm-check` (when `apm.yml` exists; caller's `mise.toml` must declare `apm`) and `docker-build` (when `Dockerfile` exists) run automatically after `check` passes. Pass private APM catalog auth via inputs/secrets when needed:

```yaml
jobs:
  ci:
    uses: t-silvers/github-actions/.github/workflows/reusable-ci.yml@<v0.3.0-sha> # v0.3.0
    with:
      apm_app_repositories: <skills-catalog-repo>
    secrets:
      apm_app_client_id: ${{ secrets.APM_APP_CLIENT_ID }}
      apm_app_private_key: ${{ secrets.APM_APP_PRIVATE_KEY }}
```

> [!NOTE]
> Repositories with required status checks should require `ci / check` plus `ci / apm-check` or `ci / docker-build` when present. `ci / check` has no upstream `needs:` and can never be skipped.

Secret-bearing delivery or custom sandboxed command via `reusable-runseal.yml` (bind `secrets.sealed_secret` under `policy.access.<name>.secret: SEALED_SECRET`, or use a workspace-relative `profile: runseal.json` for non-secret sandboxing; if enabling `setup_mise: true`, grant read access to `/home/runner/.local/share/mise` and `/home/runner/.local/state/mise` in `policy.fs.read` or `$HOME/.local/share/mise` in `profile`):

```yaml
jobs:
  notify-release:
    uses: t-silvers/github-actions/.github/workflows/reusable-runseal.yml@<v0.3.0-sha> # v0.3.0
    with:
      run: 'curl -fsS -X POST https://api.example.com/v1/releases -H "Authorization: Bearer $SEALED_SECRET"'
      policy: |
        fs:
          read: [.]
        network:
          mode: filtered
        access:
          release_api:
            secret: SEALED_SECRET
            url: https://api.example.com
            allow:
              - POST /v1/releases
    secrets:
      sealed_secret: ${{ secrets.RELEASE_API_TOKEN }}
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
