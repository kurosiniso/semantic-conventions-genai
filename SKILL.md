---
name: ollama-fork-workflows
description: Fork maintenance workflows for kurosiniso/semantic-conventions-genai (Ollama PR #700)
---

# Ollama Fork Workflows

## Overview

This fork maintains PR #700 (Ollama semantic conventions) against upstream
`open-telemetry/semantic-conventions-genai`.

Read `STATE-2026-12-30.md` (same branch) for the verified pull request state,
the "Changes requested" analysis, and the open items.

## Workflows on `main` (consolidated 2026-12-28, commits 49cd8d68 + 9bd98c56)

### `ci.yml` — full CI suite

- Triggers: pull_request, push, and workflow_dispatch with a `ref` input
- All checkout steps use `ref: ${{ inputs.ref || github.ref }}`
- Run for the PR branch: `actions_run_trigger` method `run_workflow`,
  workflow_id `ci.yml`, ref `main`, inputs `{ref: feat/ollama-v3}`

### `ollama-sync.yml` — unified sync + regeneration

- Trigger: manual `workflow_dispatch` only
- Inputs (boolean): `merge`, `lock`, `docs`, `scenario`, `reports`
- Does: merges `upstream/main` into `feat/ollama-v3`, resolves the known
  conflicts, then runs only the selected steps (uv lock, make generate-all,
  run-scenario ollama, update-reports), commits and pushes
- Use this for: syncing after upstream advances

### `pr-watch.yml` — upstream watcher

- Every 6 hours; posts ONE rolling comment per thread on fork PR #1
  (PATCH-updated, no comment spam), with Ollama-relevant upstream PR detection

### `vibe-info-update.yml` — knowledge base maintenance

- Trigger: daily schedule + manual `workflow_dispatch`
- Appends to `knowledge.md` and regenerates the repo report on `vibe-info`

Removed on 2026-12-28: `ollama-regen.yml` (merged into ollama-sync.yml) and
`auto-sync.yml`.

## Systematic sync loop

1. Check state: compare feat/ollama-v3 with upstream/main
2. Report the delta and impact to the user
3. User approves the sync and options
4. Trigger ollama-sync.yml via the Copilot connector
5. Verify with ci.yml via workflow_dispatch (ref=main, inputs {ref: feat/ollama-v3})
6. Debug and re-trigger if CI rejects
7. Commits on the PR branch are made by the workflow
8. Append a wave entry to knowledge.md on vibe-info

## Local Regeneration

```bash
cd reference && uv run --locked run-scenario ollama
```

## Branches

| Branch | Purpose |
|--------|---------|
| `main` | Fork default; holds the four workflows above |
| `feat/ollama-v3` | PR #700 head branch |
| `alternate` | Backup with `base_url` + hardware knobs (pre-removal state) |
| `vibe-info` | Knowledge base (`knowledge.md`, `SKILL.md`, `CI.md`, `STATE-2026-12-30.md`, repo report) |
| `knowledge/update` | Older snapshot, stale since wave-43 (2026-12-19) |
| `vibe/conformance-split-42c904` | Approach 4 WIP, frozen (MIXED seeds 49/53/54) |
| `tools/ollama-tooldefs-fix`, `tools/ollama-lock-fix` | Legacy scratch branches, deletable |

## Connector Guide

### GitHub App (`connector_github_app`)

- Blocked on upstream repo: workflow dispatch, PR comments
- Works on fork: all git operations, PR reads

### Copilot GitHub Connector (`connector_githubcopilot_3241`)

- Works on upstream repo: PR comments (`add_issue_comment`), workflow dispatch
  (`actions_run_trigger`)
- Use this for: posting comments on upstream PRs, triggering workflows
- Cannot: request reviewers on the upstream org repo (use the PR UI button for a
  Copilot review), resolve the lmolkova "Changes requested" verdict (only she can
  re-review or dismiss her review 6426728842)

## Key Gotchas

- **Commit signing:** Use `git -c commit.gpgsign=false` for all commits.
- **Regen workflow auto-commits:** After pushing code changes, the sync workflow
  may auto-commit `data.json` changes. Fetch and rebase before pushing.
- **Weaver pin warning:** "weaver 0.30.0 on PATH but pin is v0.29.0" is benign.
  It comes from the conformance runner library's internal pin, exists upstream too.
- **"Changes requested" banner:** review 6426728842 by lmolkova (2026-12-19) is an
  empty verdict; all six items were addressed and reported (issuecomment-7951541601).
  Only her re-review or dismissal clears it. See `STATE-2026-12-30.md`.
- **Copilot reviews:** none submitted since 2026-12-22 despite further commits;
  re-request via the PR UI button when a fresh round is wanted.
