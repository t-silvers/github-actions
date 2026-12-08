# `github-actions`

Reusable `workflow_call` workflows and shareable Renovate preset (`t-silvers/github-actions`).

## Index

| File                                                                                 | Desc                                                                                                                                                                                                            |
| :----------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`reusable-workflow-security.yml`](.github/workflows/reusable-workflow-security.yml) | Standalone workflow security gate ([`zizmorcore/zizmor-action`](https://github.com/zizmorcore/zizmor-action) + [`jdx/jactionlint`](https://github.com/jdx/jactionlint)) for custom-CI or non-standard repos     |
| [`reusable-ci.yml`](.github/workflows/reusable-ci.yml)                               | Zero-secret standard CI: `check` (`zizmor` + `jactionlint` + `mise` + conditional `uv` when `uv.lock` exists + `task check`) → optional `docker-build` (`Dockerfile`)                                           |
| [`reusable-runseal.yml`](.github/workflows/reusable-runseal.yml)                     | Sandboxed command/delivery runner via [`nolabs-ai/runseal`](https://github.com/nolabs-ai/runseal) (`nono`/Landlock + L7 credential proxy for secret-bearing publish/release jobs or repo-scoped `runseal.json`) |
| [`renovate/base.json5`](renovate/base.json5)                                         | Shareable Renovate preset (`github>t-silvers/github-actions//renovate/base.json5`) for `mise`, `pep621`/`uv`, and `github-actions`                                                                              |
| [`docs/actions.md`](docs/actions.md)                                                 | Catalog of pinned third-party GitHub Actions and adoption policy                                                                                                                                                |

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
    uses: t-silvers/github-actions/.github/workflows/reusable-ci.yml@<v0.4.0-sha> # v0.4.0
```

`uv` caching and `uv sync --locked` run automatically only when `uv.lock` exists, so `reusable-ci.yml` works uniformly across Python, shell, SQL, notebook, and LaTeX repositories. Python repositories adopting `reusable-ci.yml` must commit `uv.lock` (do not gitignore it). Because `reusable-ci.yml` executes `task check` on stock `ubuntu-latest` without custom system runtimes, repositories that wrap external toolchains (e.g., `conda`/`mamba`, `Rscript`, Wolfram, Apptainer) should keep `task test` strictly offline (such as `pytest -m 'not integration'`) and isolate runtime-dependent checks under `task test:integration`. Repositories whose root `Taskfile.yml` is a consumer entrypoint can pass `with: { taskfile: Taskfile.dev.yml }` to run `task -t Taskfile.dev.yml check`. `docker-build` runs automatically after `check` passes when a root `Dockerfile` exists.

Custom-CI repositories (e.g., matrix builds or path-gated integration workflows) can adopt workflow linting and security auditing in two lines:

```yaml
jobs:
  workflow-security:
    uses: t-silvers/github-actions/.github/workflows/reusable-workflow-security.yml@<v0.4.0-sha> # v0.4.0
```

> [!NOTE]
> Repositories with required status checks should require `ci / check` plus `ci / docker-build` when present. `ci / check` has no upstream `needs:` and can never be skipped.

Secret-bearing delivery or custom sandboxed command via `reusable-runseal.yml` (bind `secrets.sealed_secret` under `policy.access.<name>.secret: SEALED_SECRET`, or use a workspace-relative `profile: runseal.json` for non-secret sandboxing; if enabling `setup_mise: true`, grant read access to `/home/runner/.local/share/mise` and `/home/runner/.local/state/mise` in `policy.fs.read` or `$HOME/.local/share/mise` in `profile`):

```yaml
jobs:
  notify-release:
    uses: t-silvers/github-actions/.github/workflows/reusable-runseal.yml@<v0.4.0-sha> # v0.4.0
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
