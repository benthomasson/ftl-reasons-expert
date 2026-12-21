---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Whether empty-string or `None` returns from the model should be treated as fallback triggers (currently they are not)

# Should empty-string or `None` model returns trigger fallback?

**Short answer: Yes — they should be treated as failure signals, and today they are not.** `reasons/llm.py` signals failure *exclusively* through exceptions. An exit-0 subprocess or a "successful" API call that yields `""` (or a `None` `.content`) is returned to the caller as a legitimate result. Since any caller-side fallback logic has to be built on `try/except`, the most common soft-failure mode silently bypasses it.

## The current contract: exceptions or bust

`reasons/llm.py` (327 lines; `reasons_lib/llm.py` is a 3-line re-export shim) is the single entry point for model calls. Its contract, pinned down by the test suite in `tests/test_llm.py`, has exactly two outcomes:

1. **Raise** — `FileNotFoundError` (missing binary, `test_missing_binary_raises`), `RuntimeError` (nonzero exit, `test_nonzero_exit_raises`; API errors, `test_api_error_reraises_as_runtime_error`), `subprocess.TimeoutExpired` (`test_timeout_reraises_as_timeout_expired`), `ImportError` (missing deps), `ValueError` (unknown model, `test_resolve_unknown_raises`).
2. **Return the model text verbatim** — with no payload validation whatsoever.

There are three return paths, and none of them inspect the result:

- **CLI + JSON (claude/gemini):** `_parse_cli_json` extracts the `result` field (Claude, `test_claude_json`) or `response` field (Gemini, `test_gemini_json`) and returns it as-is. A `{"result": ""}` payload with exit code 0 comes back as `""`.
- **CLI raw (ollama):** stdout is returned after stripping complete `Thinking… / …done thinking.` blocks (`test_ollama_strips_thinking_output`). Note the edge case: if the model's *entire* output is a thinking block, stripping yields `""` from a "successful" call. (Incomplete blocks are deliberately left intact — `test_ollama_incomplete_thinking_unchanged` — so only the fully-wrapped case produces empty output.)
- **API (`api:`/`vertex:`):** `_invoke_api` returns the LangChain message's `.content` attribute untouched (`test_api_invokes_chat_anthropic` asserts the return *is* `mock_response.content`). LangChain messages can legitimately carry `.content = None` (tool-call-only responses) or `""`, and both propagate.

Confirming the absence: the greps for `empty` and `is None` returned **zero matches** in the LLM module — and they were evidently file-scoped, since a repo-wide `empty` search would have hit `tests/test_build_wiki.py:83` (`def test_empty_fallback`). No test in `tests/test_llm.py` exercises an empty or `None` return.

## Why they should be fallback triggers

1. **The contract has a hole callers can't plug.** Because failure is exception-only, any caller implementing "try model X, fall back to Y" must wrap calls in `try/except`. An empty string doesn't raise, so it sails past that logic into downstream string processing — wiki building, DB writes, concatenation — corrupting output far from the cause.
2. **The codebase already has the pattern — just not here.** `reasons/check_stale.py:419` documents *"Returns True on git errors to force fallback to content hashing"* (echoed at line 565): a deliberate conversion of a soft failure into a fallback trigger. `tests/test_build_wiki.py:83` (`test_empty_fallback`) suggests the wiki builder already treats empty output as a fallback condition. Degenerate-condition fallbacks also appear in search (`tests/test_search_sources.py:87`) and config dispatch (`tests/test_pg_dispatch.py:65`). The LLM invocation layer is the inconsistent outlier — it *produces* the degenerate values other modules have to defend against.
3. **Empty responses are overwhelmingly transient failures.** Rate limits, truncation, refusals, and ollama OOMs all manifest as exit-0-with-empty-output. These are exactly what retry/fallback exists for, and exactly what the current contract classifies as success.
4. **No model-level fallback compensates.** `resolve_model_cmd` raises `ValueError("Unknown model")` for unrecognized names rather than falling back to a default (`test_resolve_unknown_raises`, `test_error_message_lists_api_models`). Nothing downstream of the raw return catches the problem.

## Recommended mechanism

Put the guard at the `invoke_model` chokepoint — both CLI and API paths flow through it, so one check covers all three return paths:

```python
if not text or not text.strip():
    raise RuntimeError(f"{model} returned an empty response")
```

- **Raising** (rather than returning a sentinel) fits the existing exception-based contract: callers that already have `try/except` fallback logic start catching empty responses for free, with zero caller changes.
- **Whitespace-only should count as empty** — the ollama thinking-strip can leave residue, and `"\n"` corrupts downstream output just as effectively as `""`.
- `_invoke_api` additionally needs to normalize `.content` before the check, since this module does plain text-in/text-out `invoke`; `None` content is anomalous here.

## Caveats before changing it

- **Verify no caller depends on `""` as a legitimate answer.** The most important unexamined module is `reasons/ask.py` — only its shim `reasons_lib/ask.py` was observed. If any prompt legitimately expects empty output ("return nothing if no match"), an unconditional raise breaks it; an `allow_empty=True` escape hatch would handle that.
- **Lines 100–327 of `reasons/llm.py` weren't read.** The conclusion rests on the test suite's contract plus the zero-match greps; the bodies of `invoke_model`, `_invoke_api`, and `_parse_cli_json` should be confirmed. No test pins empty-handling behavior, which strongly suggests none exists.
- **Fallback design has bitten this codebase before:** `reasons/import_agent.py:10` records that an *always-valid* fallback was deliberately removed because it defeated per-belief retraction. A fallback triggered by empty output is well-scoped; a fallback that always succeeds is not. Keep the trigger narrow.
- `reasons/build_wiki.py`'s empty-fallback semantics are inferred only from its test name; the source would tell you whether the fallback target is a template or another model — the latter would argue for moving fallback *inside* the LLM layer instead.

## Topics to Explore

- [function] `reasons/llm.py:invoke_model` — Lines 100–327 weren't observed; read the actual CLI/API dispatch to confirm there's no falsy check and to locate the single chokepoint where an empty-response guard belongs.
- [file] `reasons/ask.py` — The real module behind the `reasons_lib/ask.py` shim; the most likely caller of `invoke_model` and the natural home of any existing retry/fallback logic — determines whether raising on empty breaks or fixes callers.
- [file] `reasons/build_wiki.py` — Subject of `test_empty_fallback` (tests/test_build_wiki.py:83); the codebase's only observed precedent for treating empty output as a fallback condition.
- [file] `reasons/check_stale.py` — Lines 419/565 implement the "return True on git errors to force fallback" pattern — a working model for converting soft failures into fallback triggers that the LLM layer lacks.
- [general] `model-output-contract` — Decide the failure semantics for `invoke_model` (exception-on-empty vs. sentinel return, whitespace handling, an `allow_empty` escape hatch); this choice ripples through every caller's fallback behavior.

## Beliefs

- `invoke-model-signals-failure-only-by-raising` — `reasons/llm.py:invoke_model` reports failures exclusively via exceptions (`FileNotFoundError`, `RuntimeError`, `subprocess.TimeoutExpired`, `ImportError`, `ValueError`); it never returns a sentinel error value.
- `parse-cli-json-returns-model-field-verbatim` — `_parse_cli_json` returns the Claude `result` / Gemini `response` JSON field without emptiness validation, so an exit-0 run with an empty field yields `""` from a nominally successful call.
- `invoke-api-forwards-content-attribute-unvalidated` — `_invoke_api` returns the LangChain response's `.content` attribute untouched, so `None` or `""` content propagates to callers as a success.
- `llm-layer-has-no-model-fallback-chain` — `resolve_model_cmd` raises `ValueError` for unknown model names rather than falling back to a default; `reasons/llm.py` contains no model-level retry/fallback logic.
- `check-stale-converts-errors-into-fallback-triggers` — `reasons/check_stale.py:419` deliberately returns True on git errors to force the content-hash fallback, establishing a soft-failure→fallback convention that the LLM invocation layer does not follow.
