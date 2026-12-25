---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Determine how the broader system handles invalid LLM output: retry, repair, skip, or hard error.

# How the System Handles Invalid LLM Output

**Short answer:** At the LLM-invocation layer (`reasons/llm.py`, exercised by `tests/test_llm.py`), the strategy is unambiguously **hard error / fail fast** — every failure mode tested raises an exception, with no retry and no fallback. The only thing resembling "repair" is a conservative, model-specific normalization step. What the *broader* system does with those errors is **not determinable from these observations**, because the actual consumers were never read — only their 3-line compatibility shims.

*(Line numbers below are 0-indexed approximations derived from the observed 400-line window of `tests/test_llm.py`.)*

## 1. The invocation layer fails fast, with a normalized exception contract

`invoke_model` is the single choke point, with two backends: CLI subprocess (`claude`/`gemini`/`ollama` via `resolve_model_cmd`) and direct API (`api:`/`vertex:` prefixes via `_invoke_api`). Every tested failure mode raises:

| Failure mode | Exception | Evidence (test, ≈ lines) |
|---|---|---|
| Binary not in PATH | `FileNotFoundError` | `test_missing_binary_raises`, 60–63 |
| Nonzero CLI exit | `RuntimeError` ("claude failed") | `test_nonzero_exit_raises`, 78–83 |
| API timeout | `subprocess.TimeoutExpired` | `test_timeout_reraises_as_timeout_expired`, 249–258 |
| Other API error | `RuntimeError` ("\<model\> failed") | `test_api_error_reraises_as_runtime_error`, 260–269 |
| Unknown model spec | `ValueError` | `test_resolve_unknown_raises`, 53–55 |
| Unknown API prefix | `ValueError` | `test_unknown_prefix_raises`, 271–273 |
| Missing optional dep | `ImportError` | `test_api_missing_dep_raises`, 233–236 |
| Missing `GOOGLE_CLOUD_PROJECT` | `RuntimeError` | `test_vertex_missing_project_raises`, 243–247 |

Note the deliberate **exception normalization** in `_invoke_api`: a generic LangChain exception whose message mentions "timeout" is re-raised as `subprocess.TimeoutExpired`; everything else becomes `RuntimeError` with the same "\<model\> failed" shape as the CLI path. The API backend is being forced to honor the subprocess exception contract, so callers only need one `try/except` strategy. Also note `test_api_prefix_dispatches` (~156–160) shows a **single** call with a 300s default timeout — one-shot invocation, no retry loop anywhere in the tests.

## 2. The only "repair" is conservative normalization of *valid* output

Three tests (~94–125) pin down the thinking-block stripping behavior:

- Ollama output with a **complete** `Thinking...`/`...done thinking.` marker pair is stripped to the final answer (`test_ollama_strips_thinking_output`).
- Incomplete markers pass through untouched (`test_ollama_incomplete_thinking_unchanged`) — no aggressive salvage attempts.
- Claude output is never stripped (`test_claude_does_not_strip_thinking`).

This is noise removal for well-formed output, keyed to model family — not recovery from *invalid* output. Similarly, `test_strips_claudecode_env` (~127–134) scrubs the `CLAUDECODE` env var from the subprocess environment: hygiene, not output handling.

## 3. The JSON parse layer is where the answer gets murky

`_parse_cli_json` converts CLI stdout into text plus cost data (`TestParseCliJson`, ~333 onward):

- Claude schema: `result` / `usage` / `total_cost_usd`
- Gemini schema: `response` + nested `stats.models.<model>.tokens`
- Both feed a process-wide cost tracker (`_record_cost`, `get_cost_summary`, `reset_cost_tracker`)

**Critical gap:** every observed test feeds it *well-formed* JSON. There is no test for malformed JSON, a missing `result` key, or an empty payload — so we cannot tell whether a bad payload falls back to raw text, returns `None`, or raises. Related inference: cost recording happens inside successful parsing, so failed/malformed calls likely never appear in `get_cost_summary` (worth verifying). Also, the observation window cut off at line 400 of 470 — the unseen tail of `TestParseCliJson` might contain exactly the malformed-JSON tests we're missing.

## 4. Retry / skip / fallback searches: no evidence — but distrust the evidence

All three pattern searches returned zero matches (`retry|attempt|max_retr`; `JSONDecodeError|json\.loads|parse_raw|invalid`; `fallback|skip|continue_on|ignore_error|raise_for_status`). However, these results are **internally inconsistent**: `tests/test_llm.py` contains `--skip-trust` three times, which should have matched the `skip` pattern, and `_parse_cli_json` must parse JSON somehow, which should have matched `json\.loads` if `reasons/llm.py` was in scope. The most likely explanation is that the searches were scoped narrowly (perhaps only the `reasons_lib/` shims) and prove nothing about the rest of the repo. Treat "no retry/fallback exists" as a strong hypothesis, not an established fact.

## 5. The "broader system" is a black box in these observations

`reasons_lib/llm.py`, `reasons_lib/verify.py`, and `reasons_lib/derive.py` are all identical 3-line re-export shims (e.g., `from reasons.verify import *`). The real consumers — `reasons/verify.py` and `reasons/derive.py` — were never read. So whether a pipeline run skips failed items, retries them, accumulates them in an error list, or dies on first exception is unknown.

## Verdict

- **Retry:** No evidence of any, anywhere in scope.
- **Repair:** Only Ollama thinking-block stripping (conservative, complete-markers-only).
- **Skip:** No evidence at any observed layer.
- **Hard error:** The clear contract at the `invoke_model`/`_invoke_api` layer — it raises typed, backend-normalized exceptions and lets callers decide policy.

The design intent appears to be: *"the LLM module raises; policy lives in the callers."* To finish answering the question, you need the real `reasons/verify.py`, `reasons/derive.py`, and `reasons/llm.py` implementations, plus the unread tail of the test file.

## Topics to Explore

- [file] `reasons/llm.py` — The actual implementation behind the `reasons_lib/llm.py` shim; `_parse_cli_json`'s malformed-JSON branch (fallback vs. raise) is the single biggest unknown.
- [file] `reasons/verify.py` — The real consumer behind the `reasons_lib/verify.py` shim; reveals whether verification failures are caught and skipped or fatal to the pipeline.
- [file] `reasons/derive.py` — Same question for the derive pipeline: does it catch `RuntimeError`/`TimeoutExpired` from `invoke_model`, or propagate?
- [file] `tests/test_llm.py` (lines 400–470) — The unread tail of `TestParseCliJson` may contain malformed-JSON and cost-edge-case tests that pin down the parse-failure policy.
- [general] `caller-error-contract` — Grep all call sites of `invoke_model` for `try`/`except RuntimeError`/`except TimeoutExpired` patterns to determine whether invalid output is skipped, logged, or fatal at the pipeline level.

## Beliefs

- `invoke-model-hard-errors-on-cli-failure` — `invoke_model` converts a nonzero CLI exit code into `RuntimeError` (matching "claude failed") and a missing binary into `FileNotFoundError`; it never retries or returns partial output.
- `api-errors-normalized-to-subprocess-contract` — `_invoke_api` re-raises timeout-flavored exceptions as `subprocess.TimeoutExpired` and all other invocation errors as `RuntimeError`, so CLI and API backends share one exception contract.
- `thinking-strip-is-ollama-only-and-conservative` — Thinking-block stripping applies only to Ollama models and only when both start and end markers are present; incomplete blocks and Claude output pass through unchanged.
- `cli-json-schemas-map-to-unified-cost-tracker` — `_parse_cli_json` extracts Claude text from `result` and Gemini text from `response` with tokens under `stats.models`, recording both into a single process-wide cost tracker (`get_cost_summary`).
- `reasons-lib-is-backcompat-shim-only` — The `reasons_lib/*.py` files contain no logic; they re-export `reasons.*`, so all error-handling behavior lives in the `reasons` package, which was not directly observed.
