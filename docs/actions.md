# Third-Party GitHub Actions

Every external `uses:` is pinned to a 40-char commit SHA with an inline `# vX.Y.Z` comment (enforced by `arbitre` and `zizmor`, updated by Renovate).

## Actions Used

| Action                                                                      | Role                               | Notes                                                                                                                                      |
| :-------------------------------------------------------------------------- | :--------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------- |
| [actions/checkout](https://github.com/actions/checkout)                     | Repo checkout                      | Always `persist-credentials: false`                                                                                                        |
| [actions/cache](https://github.com/actions/cache)                           | `~/.cache/uv` & Cargo cache        | Auto-enabled when `uv.lock` or `Cargo.lock` exists; keyed on OS + arch + lockfile hash; `uv` pruned with `uv cache prune --ci`             |
| [jdx/arbitre](https://github.com/jdx/arbitre)                               | Workflow & Dependabot linter       | Gating annotations (`contents: read`) in `reusable-workflow-security.yml` and `reusable-ci.yml`; respects `.github/arbitre.yaml`           |
| [jdx/mise-action](https://github.com/jdx/mise-action)                       | Install `mise` + `mise.toml` tools | Single toolchain source; exports `PATH` and `[env]` directly                                                                               |
| [nolabs-ai/runseal](https://github.com/nolabs-ai/runseal)                   | `nono`/Landlock + L7 proxy sandbox | Used exclusively in `reusable-runseal.yml` for secret-bearing delivery jobs (`policy.access` credential injection) or repo `profile:`      |
| [zizmorcore/zizmor-action](https://github.com/zizmorcore/zizmor-action)     | Online workflow security audit     | Gating annotations (`contents: read`) in `reusable-workflow-security.yml` and `reusable-ci.yml`; SARIF upload on `main` pushes in `ci.yml` |
| [docker/setup-buildx-action](https://github.com/docker/setup-buildx-action) | Docker Buildx setup                | Used in `reusable-ci.yml` `docker-build` (auto-enabled when `Dockerfile` exists)                                                           |
| [docker/build-push-action](https://github.com/docker/build-push-action)     | Cached image build verification    | `push: false`, GHA cache read on PRs and write on default-branch pushes (`ignore-error=true`)                                              |

## Security Boundary Policy

- Both **`reusable-workflow-security.yml`** and **`reusable-ci.yml`** stay strictly zero-secret (`permissions: contents: read`, no `runseal`), keeping PR verification fast, unauthenticated, and uniform across Python, shell, container, notebook, and manuscript repositories.
- Local `task check` (or an explicit `command:` input for consumer-only mirrors) is the verification contract: `reusable-ci.yml` handles GitHub-Actions-only security checks (`zizmor`, `arbitre`) and runner/toolchain setup, then runs `inputs.command` if provided or `task check` otherwise.
- **`reusable-runseal.yml`** isolates secret-bearing publish/release/API jobs or repo-scoped air-gapped commands (`profile: runseal.json`). `setup_mise` defaults to `false` (callers opting in must grant `mise` read paths under `policy.fs.read` or `profile`). Passing `secrets.sealed_secret` fails closed unless `policy.access` explicitly binds `secret: SEALED_SECRET` so `runseal` withholds the token from the sandboxed child process and injects it only on allowlisted upstream endpoints.

## Per-Tool `setup-*` Policy

Repos with `mise.toml` use [`jdx/mise-action`](https://github.com/jdx/mise-action) ([mise CI docs](https://mise.jdx.dev/continuous-integration.html#github-actions)) rather than splitting tool pins across `go-task/setup-task`, `astral-sh/setup-uv`, or `biomejs/setup-biome`. Dedicated vendor actions are adopted only where they provide CI-native capabilities `mise` does not cover (online SARIF/annotations, Buildx caching, or `runseal` sandboxing/credential proxying).
