---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Read the enclosing functions around each listed `invoke_model()` call to check for `try/except`, retry loops, or default returns.

# Checking error handling around each `invoke_model()` call site

## What this check is asking

`invoke_model()` is the single gateway to every LLM in this codebase — defined once at `reasons/llm.py:281` (with only a back-compat star-import shim in `reasons_lib/llm.py`). The check asks: at each of the call sites, does the *enclosing function* catch the call's exceptions, retry it, or substitute a default value? This matters because the callee is **fail-fast** (see below), so whether a pipeline crashes or degrades gracefully is decided entirely at these call sites.

## What the observations establish: the callee is fail-fast

The module read of `reasons/llm.py` stopped at line 200 of 333, so `invoke_model`'s own body (line 281) was **not** captured — but `tests/test_llm.py` pins down its contract:

- **`FileNotFoundError`** when the CLI binary is missing from PATH (`TestInvokeModel::test_missing_binary_raises`).
- **`RuntimeError`** ("claude failed") on nonzero subprocess exit (`test_nonzero_exit_raises`).
- **`ValueError`** ("Unknown model") from `resolve_model_cmd` for unrecognized model names (`test_resolve_unknown_raises`); note that `openai:<model>` explicitly raises here too.
- **Timeout** is forwarded verbatim to `subprocess.run` (`test_invokes_subprocess` asserts `timeout=60` passes through). No timeout-failure test appears in the visible 200 of 470 test lines.
- **`api:` / `vertex:` models bypass the subprocess entirely**: `invoke_model` dispatches to `_invoke_api(prompt, model, timeout)` (`TestInvokeModelApiDispatch`), which builds LangChain clients with a float timeout (`ChatAnthropic(..., timeout=120.0)` per `TestInvokeApi`). The API path's failure behavior is unknown from the visible material.

Nothing visible evidences retry logic *inside* `invoke_model` — the failure tests raise on the first failure. Caveat: a bounded retry loop would still pass these tests, so confirm against lines 281–333.

## The one default-return visible: `_parse_cli_json`

The only graceful-degradation point in the captured module is `_parse_cli_json` in `reasons/llm.py`: it wraps `json.loads` in `try/except (json.JSONDecodeError, ValueError)` and **falls back to returning raw stdout**. Two consequences:

1. Callers can receive non-JSON text from a *nominally successful* call — which is likely why most callers capture `response`/`result` for post-call parsing, and exactly why their enclosing functions may need `try/except`.
2. The fallback returns **before** `_record_cost` runs, so unparseable output contributes nothing to the cost tracker.

## What the single-line matches show at each call site

The grep gives one line per match (indentation isn't even preserved, so nesting depth inside `try` blocks or loops can't be inferred), but call form and line spacing support a provisional classification of the 17 visible call sites:

| Call site(s) | Form | Provisional read |
|---|---|---|
| `report_belief.py:176`, `report_gated.py:158`, `build_wiki.py:342` | `return invoke_model(...)` | Tail calls with lazy imports 3–4 lines above (`:173`, `:155`, `:338`) — almost certainly thin pass-through wrappers. The call's outcome isn't examined locally, so no local default or retry is possible; handling must come from an enclosing construct or the caller. |
| `contradictions.py:171, 247`; `propose_update.py:323`; `repair_premises.py:118`; `review.py:125, 263`; `review_justifications.py:104`; `review_premises.py:124`; `verify.py:136` | `response = invoke_model(...)` | Result is captured for post-call processing (almost certainly parsing a structured verdict). Whether the call or the parsing sits in `try/except`, and whether a default verdict exists, is **unread**. These files use top-level imports (lines 11–16), unlike the lazy-import sites. |
| `repair.py:177, 199` and `repair.py:256, 266` | two clusters of `response = ...` | Two calls 22 and 10 lines apart respectively. The tight 256/266 pairing is a candidate fallback/second-attempt pattern (e.g., retry with a simpler prompt after a failed or unparseable first response). Needs the function bodies. |
| `cli.py:1758` | `response = invoke_model(..., timeout=args.timeout)` | CLI command boundary with user-configurable timeout; unknown whether the handler catches or lets exceptions reach the shell. |
| `pg.py:1129` | import only | No call site captured at all. |

**Coverage gap:** the match listing shows only 30 of a reported 124 occurrences. `reasons/pg.py`'s actual calls — and possibly other call sites — are missing from this inventory.

## What's missing to complete the check

1. **Enclosing function bodies for all 17 visible call sites** — the grep lines show the callee's syntax, not the caller's control flow. Reading ±40 lines around each call would resolve `try/except`, retries, and defaults.
2. **`reasons/llm.py` lines 200–333** — the bodies of `_invoke_api` and `invoke_model` itself.
3. **`reasons/pg.py` beyond line 1129** — where the persistence layer invokes the model and whether it swallows or re-raises LLM failures.
4. **The remaining ~270 lines of `tests/test_llm.py`** — error-path tests for `_invoke_api`, if any, would document expected API-failure handling.

## Bottom line

The callee is confirmed fail-fast with exactly one internal fallback (`_parse_cli_json`'s raw-output default). Three call sites (`report_belief.py:176`, `report_gated.py:158`, `build_wiki.py:342`) are near-certainly pass-through wrappers that defer all failure handling upward. The other fourteen visible sites — including the promising `repair.py:256/266` pairing — are **indeterminate** without reading their enclosing functions, and `pg.py`'s call sites are entirely uncaptured.

## Topics to Explore

- [function] `reasons/llm.py:invoke_model` — Its body (lines 281–333) was never captured; read it to confirm the exception order, the ollama thinking-strip, and to definitively rule out internal retries.
- [file] `reasons/repair.py` — Four call sites in two clusters (177/199 and 256/266); determine whether each cluster is sequential staging or a try/fallback retry pattern.
- [file] `reasons/pg.py` — Only the lazy import at line 1129 was captured; find the actual call sites and whether DB-adjacent code swallows or re-raises LLM failures.
- [function] `reasons/llm.py:_invoke_api` — The `api:`/`vertex:` path's failure behavior (LangChain client errors, missing credentials, Langfuse handler issues) is undocumented in the visible tests.
- [general] `error-propagation-policy` — Whether review/verify pipelines degrade to default verdicts on LLM failure or crash the run; this decision determines where `try/except` and retries belong.

## Beliefs

- `invoke-model-raises-on-cli-failure` — `invoke_model` is fail-fast for CLI models: a missing binary raises `FileNotFoundError` and a nonzero subprocess exit raises `RuntimeError`; it never returns error strings (`tests/test_llm.py::TestInvokeModel`).
- `invoke-model-forwards-timeout-to-subprocess-run` — The `timeout` parameter is passed straight through to `subprocess.run` (asserted by `test_invokes_subprocess`), and no timeout-failure test appears in the visible portion of the test suite.
- `parse-cli-json-falls-back-to-raw-output` — `_parse_cli_json` catches `(json.JSONDecodeError, ValueError)` and returns raw stdout unchanged, and that fallback path returns before `_record_cost` runs, so unparseable output is excluded from cost stats.
- `invoke-model-dispatches-api-prefixes-to-invoke-api` — Model names prefixed `api:` or `vertex:` bypass the subprocess path entirely: `invoke_model` forwards `(prompt, model, timeout)` to `_invoke_api`, which passes a float timeout to LangChain clients (120 → 120.0).
- `report-wrappers-tail-call-invoke-model` — `report_belief.py:176`, `report_gated.py:158`, and `build_wiki.py:342` return `invoke_model(...)` directly with lazy imports a few lines above, so the call's outcome is never examined locally; any retry or default must come from an enclosing construct or their callers.
