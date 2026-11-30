# Defensive Worktree Isolation & Release Hygiene

Lightweight workflow guidance for human contributors and coding agents working across repositories that consume reusable workflows and Renovate presets from `t-silvers/github-actions`.

## 1. Default: Work Directly in the Primary Checkout

Ordinary single-repo development belongs directly in the primary checkout on your current branch. **Do not** sequester routine single-repo work in an isolated `git worktree`, and never spin up a worktree just to route around uncommitted edits that belong to your current task.

Use an ephemeral `git worktree` **strictly defensively** — only when concrete evidence shows an **unrelated** concurrent task occupies the primary checkout (typically during cross-repo platform rollouts, CI/workflow maintenance, or parallel sessions). If it is ambiguous whether local changes belong to your current task, ask before creating a worktree.

## 2. Pre-Flight Check (Cross-Repo or Shared Checkouts)

Before editing, committing, or pushing during cross-repo maintenance, inspect both the working tree and divergence from `origin/main`:

```sh
git status -sb
git rev-list --left-right --count origin/main...HEAD
```

- Clean tree with `0 0` on `main`: work directly in the primary checkout (on a short-lived branch or `main`, respecting branch protection rulesets).
- Unrelated uncommitted/untracked changes, unpushed commits ahead of `origin/main`, or another task's active feature branch: **do not** modify, stash, reset, or push that checkout — isolate defensively in a temporary worktree instead.

## 3. Defensive Isolation with `git worktree`

When defensive isolation is required, create a detached worktree off `origin/main` in a dedicated sibling `.worktrees/<repo>/<slug>` directory under your trusted projects root (for example, `~/Developer/projects/.worktrees/<repo>/<slug>`, so `mise` trust rules under `~/Developer/projects` apply automatically and active checkouts never live inside disposable `$XDG_CACHE_HOME`):

```sh
git fetch origin
WT="$HOME/Developer/projects/.worktrees/<repo>/<slug>"
git worktree add --detach "$WT" origin/main
```

Perform all edits, tests, and commits inside `"$WT"` (`cd "$WT"` or `git -C "$WT"`).

### Push Safely from Detached Worktrees

Never run `git push origin main` from a detached worktree: if the primary checkout has unpushed commits on local `main`, that command pushes the primary checkout's `main` branch instead of your worktree `HEAD`.

Always push explicitly using `HEAD`:

```sh
# Direct push (when branch protection allows):
git -C "$WT" push origin HEAD:main

# Or via a dedicated pull-request branch (required on ruleset-protected repos):
git -C "$WT" checkout -b <branch-name>
git -C "$WT" push -u origin HEAD
```

### Clean Up Ephemeral Worktrees

Once your commit is pushed or merged, remove the worktree and prune metadata:

```sh
git worktree remove "$WT"
git worktree prune
```

## 4. Reusable Workflow & Tag Rollout Hygiene

- **Verify offline first:** Run `task check` (`biome ci .`, `check-jsonschema`, `jactionlint`, `zizmor --offline .`, `hygiene`) before pushing.
- **Keep this repository 100% public & secret-free:** Never embed tokens, secrets, local user paths, or private repository names in workflows, presets, or docs.
- **Self-repo action references:** Inside `.github/workflows/reusable-*.yml`, always reference local composite actions via `$/actions/...` (never `./actions/...`).
- **Lightweight version tags:** GitHub Actions has a known bug where cross-repo calls to annotated tags containing nested `$/` references can resolve with zero jobs. Use lightweight tags (`git tag -f vX.Y.Z` + `git push origin vX.Y.Z`) when publishing workflow tag updates, and leave existing tags untouched for docs-only commits.
