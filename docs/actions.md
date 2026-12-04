# Third-Party GitHub Actions

Every external `uses:` is pinned to a 40-char commit SHA with an inline `# vX.Y.Z` comment (enforced by `jactionlint` and `zizmor`, updated by Renovate).

## Actions Used

| Action                                                                                | Role                               | Notes                                                                                                                                    |
| :------------------------------------------------------------------------------------ | :--------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------- |
| [actions/checkout](https://github.com/actions/checkout)                               | Repo checkout                      | Always `persist-credentials: false`                                                                                                      |
| [actions/cache](https://github.com/actions/cache)                                     | `~/.cache/uv` cache                | Auto-enabled when `uv.lock` exists; keyed on OS + arch + lockfile hash; pruned with `uv cache prune --ci`                                |
| [actions/create-github-app-token](https://github.com/actions/create-github-app-token) | Ephemeral read-only App token      | `apm-check` private catalogs; `permission-contents: read`, gated on non-empty `apm_app_repositories`                                     |
| [jdx/mise-action](https://github.com/jdx/mise-action)                                 | Install `mise` + `mise.toml` tools | Single toolchain source; `check` warms and saves cache before `apm-check` runs; exports `PATH` and `[env]` directly                      |
| [zizmorcore/zizmor-action](https://github.com/zizmorcore/zizmor-action)               | Online workflow security audit     | Gating annotations (`contents: read`) in `reusable-ci.yml` `check`; SARIF upload on `main` pushes in `ci.yml` (`security-events: write`) |
| [docker/setup-buildx-action](https://github.com/docker/setup-buildx-action)           | Docker Buildx setup                | Used in `reusable-ci.yml` `docker-build` (auto-enabled when `Dockerfile` exists)                                                         |
| [docker/build-push-action](https://github.com/docker/build-push-action)               | Cached image build verification    | `push: false`, GHA cache read on PRs and write on default-branch pushes (`ignore-error=true`)                                            |

## Per-Tool `setup-*` Policy

Repos with `mise.toml` use [`jdx/mise-action`](https://github.com/jdx/mise-action) ([mise CI docs](https://mise.jdx.dev/continuous-integration.html#github-actions)) rather than splitting tool pins across `go-task/setup-task`, `astral-sh/setup-uv`, `biomejs/setup-biome`, or `microsoft/apm-action` in `setup-only` mode. Dedicated vendor actions are adopted where they provide CI-native capabilities `mise` does not cover (online SARIF/annotations, Buildx caching, or secret-bearing sandboxing/publish pipelines).
