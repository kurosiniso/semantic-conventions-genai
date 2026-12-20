---
name: ollama-fork-workflows
description: Fork maintenance workflows for kurosiniso/semantic-conventions-genai (Ollama PR #700)
---

# Ollama Fork Workflows

## Overview

This fork maintains PR #700 (Ollama semantic conventions) against upstream
`open-telemetry/semantic-conventions-genai`. Two workflows handle sync and regeneration.

## Workflows on `main`

### `auto-sync.yml` — Merge upstream into fork branches

- **Trigger:** Daily at 03:00 UTC + manual `workflow_dispatch`
- **Does:** Merges `upstream/main` into fork `main` and `feat/ollama-v3`
- **Does NOT:** Regenerate outputs (use `ollama-regen.yml` for that)

### `ollama-regen.yml` — Regenerate outputs

- **Trigger:** Manual `workflow_dispatch` only
- **Inputs:** `lock`, `scenario`, `reports`, `docs` (boolean checkboxes)
- **Does:** Runs `uv lock`, `run-scenario ollama`, `update-reports`, `make generate-all`
- **Commits:** Auto-commits changes to `feat/ollama-v3`

### `vibe-info-update.yml` — Update knowledge base

- **Trigger:** Manual `workflow_dispatch` + daily schedule
- **Does:** Appends to `knowledge.md`, generates `repo-report.md` on `vibe-info` branch

## Sync Pattern (Two Separate Workflows)

The old single `ollama-sync.yml` (merge + regen in one) has been replaced by
two separate workflows on `main`:

1. **`auto-sync.yml`** — merges upstream (runs daily or manually)
2. **`ollama-regen.yml`** — regenerates outputs (run manually after sync)

**To sync after upstream advances:**
1. Trigger `auto-sync.yml` (or wait for daily run)
2. Trigger `ollama-regen.yml` with all checkboxes enabled

## Local Regeneration

To regenerate `data.json` locally (bypasses workflow dispatch permissions):

```bash
cd reference && uv run --locked run-scenario ollama
```

Then commit and push the regenerated `data.json`.

## Branches

| Branch | Purpose |
|--------|---------|
| `main` | Fork default, synced with upstream |
| `feat/ollama-v3` | PR #700 head branch |
| `alternate` | Backup with `base_url` + hardware knobs (pre-removal state) |
| `vibe-info` | Knowledge base (`knowledge.md`, `repo-report.md`) |
| `tools/ollama-tooldefs-fix` | Scratch branch with old inert workflows (can be deleted) |

## Key Gotchas

- **GitHub App permissions:** Cannot dispatch workflows or comment on upstream PRs.
  Use the Copilot GitHub connector (`connector_githubcopilot_3241`) for PR comments.
- **Commit signing:** Use `git -c commit.gpgsign=false` for all commits.
- **Regen workflow auto-commits:** After pushing code changes, the regen workflow
  may auto-commit `data.json` changes. Fetch and rebase before pushing.
- **Weaver pin warning:** "weaver 0.30.0 on PATH but pin is v0.29.0" is benign.
