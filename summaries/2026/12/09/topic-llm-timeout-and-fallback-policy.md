---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Whether callers should catch `invoke_model` errors and fall back to the deterministic report, and how that policy is currently enforced across the codebase.

## Explanation

Short answer: **callers that want an LLM failure to degrade to the deterministic report must catch the exception, because `report_belief` and `report_gated` do not do that for them.** The current policy is parameter-based, not exception-based: pass an empty `model` to get the structured/deterministic report; pass a non-empty `model` to opt into LLM synthesis. If the LLM path fails, the exception propagates.

Evidence:

- `invoke_model` has an explicit raising contract. Its definition is at `reasons/llm.py:275`, and its docstring says it raises `FileNotFoundError`, `ImportError`, `RuntimeError`, and `subprocess.TimeoutExpired`.
- `report_belief.generate_report` at `reasons/report_belief.py:171` simply calls `invoke_model` at line 176. There is no `try/except` there.
- `report_belief.report_belief` at `reasons/report_belief.py:179` branches on `if model:` and calls `generate_report`; otherwise it calls `_build_structured_report`. No exception fallback is implemented.
- `report_gated.generate_report` at `reasons/report_gated.py:153` similarly calls `invoke_model` at line 158 with no `try/except`.
- `report_gated.report_gated` at `reasons/report_gated.py:161` also chooses narrative vs structured based only on `if model:`.
- The exception-handling search shows catch blocks in `reasons/ask.py:457,510,540,558` and `reasons/contradictions.py:177,253`, but **no matches in `report_belief.py` or `report_gated.py`**. So the report modules do not enforce automatic fallback.
- The fallback-policy language search also has no matches in `report_belief.py` or `report_gated.py`, which reinforces that deterministic fallback is a design choice exposed via `model=""`, not an error-handling behavior.

So the current enforcement is:

1. **Deterministic by default**: callers omit `model` or pass `model=""`.
2. **LLM narrative when requested**: callers pass a model name.
3. **No automatic LLM→deterministic fallback inside the report modules**: if `invoke_model` raises, `report_belief` / `report_gated` raise too.
4. **Caller responsibility**: the API/CLI wrappers at `reasons/api.py:4487,4548` and `reasons/cli.py:2466,2508` may choose to catch and fallback, but the provided observations do not include their bodies, so we cannot verify whether they do.

My recommendation: if the product policy is “a report must always be produced,” do not scatter catches across every caller. Centralize the fallback inside `report_belief` / `report_gated` around `generate_report`, or centralize it in the API wrapper. Catch the expected LLM failures, return `_build_structured_report(...)`, and optionally surface a warning. As written, callers that pass `model` must either accept that `invoke_model` failures bubble up or catch them themselves.

What’s missing: the full bodies of `reasons/api.py:report_gated`, `reasons/api.py:report_belief`, `reasons/cli.py:cmd_report_gated`, and `reasons/cli.py:cmd_report_belief`. Those would confirm whether the public API/CLI already implements caller-level fallback.

## Topics to Explore

- [file] `reasons/api.py` — Inspect the `report_gated` and `report_belief` wrappers around lines 4487–4593 for any try/except fallback to deterministic output.
- [file] `reasons/cli.py` — Check `cmd_report_gated` and `cmd_report_belief` around lines 2466–2508 for user-facing error handling.
- [function] `reasons/report_belief.py:report_belief` — Confirm how the `model` flag selects narrative vs deterministic mode and where a central fallback would belong.
- [function] `reasons/llm.py:invoke_model` — Review the exact exception contract and decide whether callers should catch `TimeoutExpired`, `RuntimeError`, `ImportError`, and `FileNotFoundError` differently.
- [general] `llm-failure-fallback-policy` — Decide whether fallback should be caller-managed or report-function-managed; compare existing catch patterns in `reasons/ask.py` and `reasons/contradictions.py`.

## Beliefs

- `report-belief-deterministic-path-selected-by-model-flag` — `report_belief` and `report_gated` build deterministic markdown when `model` is empty and call the LLM only when `model` is non-empty.
- `report-generators-do-not-catch-invoke-model-errors` — `generate_report` in `reasons/report_belief.py` and `reasons/report_gated.py` returns `invoke_model` without a `try/except`, so LLM failures propagate through the report functions.
- `invoke-model-has-explicit-raising-contract` — `invoke_model` documents `FileNotFoundError`, `ImportError`, `RuntimeError`, and `subprocess.TimeoutExpired` as expected failure modes.
- `report-modules-lack-automatic-fallback` — The exception-handling and fallback-policy searches show no fallback logic in `reasons/report_belief.py` or `reasons/report_gated.py`.
- `api-and-cli-delegate-to-report-modules` — `reasons/api.py` and `reasons/cli.py` call `report_belief` / `report_gated`, but the observed snippets do not prove whether those wrappers catch errors.
