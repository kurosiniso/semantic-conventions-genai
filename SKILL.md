---
name: ollama-fork-workflows
description: Fork maintenance workflows for kurosiniso/semantic-conventions-genai (Ollama PR #700)
---

# Ollama Fork Workflows

## Overview

This fork maintains PR #700 (Ollama semantic conventions) against upstream
`open-telemetry/semantic-conventions-genai`.

## Workflows on `main`

### `ollama-sync.yml` — Merge + regen in one step

- **Trigger:** Manual `workflow_dispatch` only
- **Does:** Merges `upstream/main` into `feat/ollama-v3`, resolves conflicts,
  regenerates docs, runs scenario, regenerates reports, commits and pushes
- **Use this for:** Syncing after upstream advances

### `auto-sync.yml` — Merge only (daily)

- **Trigger:** Daily at 03:00 UTC + manual `workflow_dispatch`
- **Does:** Merges `upstream/main` into fork `main` and `feat/ollama-v3`
- **Does NOT:** Regenerate outputs

### `ollama-regen.yml` — Regenerate only

- **Trigger:** Manual `workflow_dispatch` only
- **Inputs:** `lock`, `scenario`, `reports`, `docs` (boolean checkboxes)
- **Does:** Runs `uv lock`, `run-scenario ollama`, `update-reports`, `make generate-all`

### `vibe-info-update.yml` — Update knowledge base

- **Trigger:** Manual `workflow_dispatch` + daily schedule
- **Does:** Appends to `knowledge.md`, generates `repo-report.md` on `vibe-info` branch

## Local Regeneration

```bash
cd reference && uv run --locked run-scenario ollama
```

## Branches

| Branch | Purpose |
|--------|---------|
| `main` | Fork default, synced with upstream |
| `feat/ollama-v3` | PR #700 head branch |
| `alternate` | Backup with `base_url` + hardware knobs (pre-removal state) |
| `vibe-info` | Knowledge base (`knowledge.md`, `repo-report.md`, `SKILL.md`) |
| `tools/ollama-tooldefs-fix` | Scratch branch with old inert workflows (can be deleted) |

## Connector Guide

### GitHub App (`connector_github_app`)

- **Blocked on upstream repo:** workflow dispatch, PR comments
- **Works on fork:** all git operations, PR reads

### Copilot GitHub Connector (`connector_githubcopilot_3241`)

- **Works on upstream repo:** PR comments (`add_issue_comment`), workflow dispatch (`actions_run_trigger`)
- **Use this for:** Posting comments on upstream PRs, triggering workflows

## Key Gotchas

- **Commit signing:** Use `git -c commit.gpgsign=false` for all commits.
- **Regen workflow auto-commits:** After pushing code changes, the regen workflow
  may auto-commit `data.json` changes. Fetch and rebase before pushing.
- **Weaver pin warning:** "weaver 0.30.0 on PATH but pin is v0.29.0" is benign.
  It comes from the conformance runner library's internal pin, exists upstream too.
- **uv.lock:** Already up to date, no regeneration needed.
