# AGENTS.md — `github-actions`

Public, secret-free personal GitHub Actions hub and Renovate preset (`t-silvers/github-actions`).

Do not consult archive/* tags unless explicitly asked.

## Commands

- `task check` — Run `biome ci .`, `check-jsonschema`, `jactionlint`, and `zizmor --offline .`.
- `task format` — Format Biome-tracked YAML, JSON, and Markdown files.

## Invariants

- **100% public & secret-free:** Never embed secrets, tokens, or private repository names.
- **SHA-pinned actions:** Every `uses:` must pin a 40-char commit SHA with an inline `# vX.Y.Z` comment (`jactionlint`).
- **Line budgets:** `Taskfile.yml <= 35L`, `.github/workflows/ci.yml <= 30L`, `biome.json <= 35L`, `AGENTS.md <= 80L`.
