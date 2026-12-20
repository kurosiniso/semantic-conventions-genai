# Approach 4: Split Conformance into Success/Failure Scenarios

## Goal

Replace the single `reference` scenario with `expected_violations` with two separate
scenarios: `success` and `failure`. This eliminates the need for `expected_violations`
by using conditional matching on `error.type`.

## Current State (PR #700, feat/ollama-v3)

- Single `reference` scenario in conformance.yaml
- 12 `expected_violations` (4 API limitations + 8 failure-path gaps)
- scenario.py runs both success and failure paths in a single `main()`
- All CI checks pass, all review threads resolved

## Proposed State (this branch)

### scenario.py changes

Add `OLLAMA_SCENARIO_MODE` environment variable:

```python
def main():
    mode = os.environ.get("OLLAMA_SCENARIO_MODE", "both")
    
    if mode in ("success", "both"):
        # 15 success-path scenarios (run_chat, run_embed, etc.)
        # Load_duration metric assertions
    
    if mode in ("failure", "both"):
        # 3 failure-path operations (unreachable server)
    
    flush_and_shutdown(tp, lp, mp)
```

### conformance.yaml changes

Split into two scenarios:

```yaml
scenarios:
  success:
    run: env OLLAMA_SCENARIO_MODE=success uv run ... python scenario.py
    expected_violations:  # Only 3 API-limitation violations
      - chat: gen_ai.response.id
      - embeddings: gen_ai.request.encoding_formats
      - text_completion: gen_ai.response.id
    spans: ...  # Success path expectations
    
  failure:
    run: env OLLAMA_SCENARIO_MODE=failure uv run ... python scenario.py
    expected_violations:  # 8 failure-path violations
      - chat: gen_ai.response.model, gen_ai.usage.input_tokens, gen_ai.usage.output_tokens
      - embeddings: gen_ai.embeddings.dimension.count, gen_ai.response.model, gen_ai.usage.input_tokens
      - text_completion: gen_ai.response.model, gen_ai.usage.input_tokens, gen_ai.usage.output_tokens
    spans: ...  # Failure path expectations (minimal)
```

## Match Block Analysis

The conformance.yaml has 20 match blocks:

| Class | Count | Blocks | Description |
|-------|-------|--------|-------------|
| SUCCESS | 4 | 1, 13, 16, 19 | response.model + finish_reasons, no error.type |
| FAILURE | 3 | 17, 18, 20 | error.type + server.port=1 |
| MIXED | 3 | 10, 11, 12 | response.model + finish_reasons + error.type |
| UNCLEAR | 10 | 2-9, 14, 15 | Seed-specific, no clear success/failure |

### MIXED blocks (seeds 49, 53, 54)

These test "partial success" scenarios where:
- The operation started successfully (response.model is set)
- But then failed (error.type is set)

Examples: mid-stream failure, premature close, HTTP error after partial response.

These belong in the **failure** scenario, not success.

### UNCLEAR blocks

Seed-specific expectations (seeds 43-48, 51-52, 56) that test specific features:
- Tool definitions
- Content capture modes
- Streaming attributes
- Format mappings

These are all **success path** tests — they should go in the success scenario.

## Implementation Status

- [x] scenario.py: OLLAMA_SCENARIO_MODE env var added
- [x] scenario.py: main() split into conditional blocks
- [ ] conformance.yaml: success scenario created
- [ ] conformance.yaml: failure scenario created
- [ ] MIXED blocks moved to failure scenario
- [ ] Testing: success mode
- [ ] Testing: failure mode
- [ ] Testing: full conformance
- [ ] Regeneration: data.json, reports, docs
