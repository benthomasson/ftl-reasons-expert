---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Whether callers above `report_belief` catch LLM exceptions and fall back to the structured report, or surface errors to the user.

## Short Answer

**There is no fallback.** If the LLM path fails, the exception propagates uncaught through every layer above `report_belief` and surfaces to the user as an unhandled traceback. Crucially, the structured report is a **default**, not a **fallback** — `report_belief` commits to one path or the other based on the `model` argument *before* any LLM call is made, and no layer ever catches an LLM failure and degrades to `_build_structured_report`.

## The Path an LLM Exception Takes

**Layer 1 — `reasons/report_belief.py:179` (core function).** The branching is:

```python
if model:
    data_text = _format_data_for_prompt(...)
    content = generate_report(data_text, model, timeout)  # -> llm.invoke_model
    ...
    return "\n".join(lines)

return _build_structured_report(...)
```

The full 205-line module was read and contains **zero** `try`/`except` blocks. Once `model` is truthy, the only way to reach `_build_structured_report` is a *successful* LLM call. `generate_report` lazily imports `from .llm import invoke_model` and calls it bare. Note the design point: `_build_structured_report` is pure string formatting over already-gathered data and essentially cannot fail, while every realistic failure mode (network, subprocess, timeout, missing deps) lives on the unprotected LLM branch. A fallback would require a `try: ... except: return _build_structured_report(...)` that simply doesn't exist in this module.

**Layer 2 — `reasons/llm.py` (exception sources).** The LLM layer raises only stdlib/builtin types — no custom exception class:
- `ValueError` — unknown model names (`resolve_model_cmd`) and unknown API prefixes
- `ImportError` — missing `langchain-anthropic` / `langchain-google-vertexai` for `api:`/`vertex:` models
- `RuntimeError` — missing `GOOGLE_CLOUD_PROJECT`, plus the generic wrapper `RuntimeError(f"{model} failed: {exc}")`
- `subprocess.TimeoutExpired` — re-raised when a timeout is detected

Notably, `_invoke_api` *catches* `Exception` around `llm.invoke` only to normalize and **re-raise** — the LLM layer's own convention is "fail loudly, never return degraded output."

**Layer 3 — `reasons/api.py:4550` (wrapper).** It imports the core as `_report_belief` (line 4562) and calls it at line 4595. The observations include only three lines of this wrapper's body, so a `try` around line 4595 can't be literally ruled out — but two signals say it isn't there: (a) `tests/test_report_belief.py:188` (`test_missing_node_raises`) asserts `api.report_belief("nonexistent")` raises `KeyError`, establishing that the wrapper's contract is *propagate*; (b) greps for `except` and for `fallback|structured` across the caller layer returned zero matches.

**Layer 4 — `reasons/cli.py:2508` (entry point).** `result = api.report_belief(...)` sits in a file with **zero `except` clauses** (per the grep observation). We can deduce that grep was scoped to `cli.py` rather than repo-wide, because `reasons/llm.py` visibly contains `except` clauses (optional-import guards, `_parse_cli_json`, `_invoke_api`) and would have matched. With no exception handling in the CLI, an LLM failure escapes `main()` entirely and Python prints a raw traceback (exit code 1). The legacy shim `reasons_lib/report_belief.py:2` re-exports `reasons.report_belief` wholesale, so old import paths inherit identical behavior.

## What the Tests Confirm — and What They Don't

- All tests (`tests/test_report_belief.py`) exercise the **no-model** path. Nothing patches `invoke_model` or `generate_report` to raise, so LLM failure behavior is entirely unspecified by the test suite.
- `test_missing_node_raises` proves propagation only for *data-gathering* errors (which occur before api.py:4595), not strictly for the `_report_belief` call itself.

## Gaps in the Observations

1. **Full body of `api.py:4550–4600`** — cannot literally confirm absence of a `try` around line 4595 (high confidence given the contract and greps, but unverified).
2. **`reasons/llm.py` lines 250–333** — the CLI subprocess branch of `invoke_model` (claude/gemini/ollama) is unread; its failure modes (e.g., `FileNotFoundError` for a missing binary) are unobserved.
3. **`reasons/cli.py` around line 2508** — the command body and `main()`'s top level weren't read directly; the zero-`except` grep is the only (strong) signal.
4. **Grep scopes aren't recorded explicitly** — inferred from observation names plus the impossibility of a repo-wide zero match for `except`.

**Bottom line:** opting into `--model` means opting into hard failure. The structured report is only produced when no model is requested; there is no degradation path in between.

## Topics to Explore

- [function] `reasons/api.py:report_belief` — Read the full wrapper body (lines 4550–4600) to confirm there's no `try`/`except` around the `_report_belief` call at line 4595 and to see how `model`/`timeout` flow from CLI args.
- [function] `reasons/llm.py:invoke_model` — The unread tail (lines 250–333) contains the CLI subprocess path; determine which exceptions (FileNotFoundError, CalledProcessError, TimeoutExpired) can escape from local model invocations.
- [file] `reasons/cli.py` — Inspect the `report` command around line 2508 and `main()`'s top level to see exactly how an escaped exception presents to a user (traceback vs. a friendly `sys.exit` message).
- [general] `llm-failure-conventions` — Check whether other LLM-consuming commands (e.g., `reasons/verify.py`, which explicitly defers synthesis to `report_belief.py`) catch LLM failures or also propagate — establishes whether no-fallback is a codebase-wide convention.
- [general] `llm-failure-test-coverage` — Write a test that patches `reasons.report_belief.generate_report` to raise and asserts whether api/cli propagate or degrade; this would pin down the currently implicit contract.

## Beliefs

- `report-belief-has-no-llm-fallback` — In `reasons/report_belief.py:report_belief` (line 179), an exception from `generate_report` on the model-set path propagates uncaught; `_build_structured_report` is never attempted as recovery.
- `structured-report-is-default-not-fallback` — `_build_structured_report` executes only when `model` is empty; it is the pre-selected default output path, not an error handler for LLM failures.
- `api-report-belief-propagates-exceptions` — `api.report_belief` propagates exceptions to its callers, as asserted by `tests/test_report_belief.py:188` expecting `KeyError` for a missing node.
- `cli-has-no-exception-handling` — `reasons/cli.py` contains no try/except blocks, so LLM failures under the `report` command (call site at line 2508) escape `main()` and surface to the user as an unhandled traceback.
- `llm-errors-are-builtin-exceptions` — `reasons/llm.py` signals failures via stdlib types (`subprocess.TimeoutExpired`, `RuntimeError`, `ImportError`, `ValueError`) with no custom exception class, and `_invoke_api` re-raises rather than returning degraded output.
