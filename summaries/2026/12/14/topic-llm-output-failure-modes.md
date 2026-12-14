---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Tests only assert empty-list/dict returns on unparseable input; an audit of what happens when the wrong-shape-but-valid JSON is returned would clarify whether silent drops are a real risk.

# Audit Gap: Wrong-Shape-but-Valid JSON Handling

## Where the claim is directionally right — and where it drifts

The premise assumes the failure mode is "tests assert empty-list/dict returns on unparseable input." Looking at the actual code, that's not quite what the tests assert. There are **two** parsers with different fallback semantics, and the tests only cover one of them:

| Parser | Unparseable input | Wrong-shape-but-valid JSON | Test coverage |
|---|---|---|---|
| `reasons/llm.py:_parse_cli_json` (~L122–L152) | `return output` (raw string, not `[]`/`{}`) | `return output` for top-level non-dict; **no guard** for nested wrong types | 3 shape tests in `tests/test_llm.py:TestParseCliJson` |
| `reasons/derive.py:parse_proposals` (~L430–L510) | regex miss → returns `proposals = []` | strict regex → silently skips malformed proposals | **no test visible in observations** |

So the "empty-list return on unparseable input" pattern actually applies to `parse_proposals` in `derive.py`, not to the JSON parser in `llm.py`. The JSON parser's fallback is a raw-string pass-through, which is a different (and arguably worse) silent-failure shape.

## What the existing tests actually cover

`tests/test_llm.py:TestParseCliJson` has three shape-relevant cases:

- `test_invalid_json_returns_raw` — `"not json at all"` → returns raw string, `calls == 0`
- `test_json_missing_result_returns_raw` — `{"other": "data"}` → returns raw JSON string
- `test_json_array_returns_raw` — top-level `[{...}]` → returns raw JSON string, `calls == 0`

What's **not** covered:

1. **`{"result": null}` / `{"response": null}`** — `data.get("result", output)` at L146 returns `None` because the key exists. The "fall back to raw output" default is bypassed. `invoke_model` (~L305) would then return `None` as a "response string," and any downstream formatting would either `TypeError` on `len(None)` or silently inject `None` into a prompt. This is the real silent drop.
2. **Non-str `result`** — `{"result": 42}` returns `42` (an int), not a string. Same downstream-mismatch risk.
3. **Nested wrong shapes** — none of these are tested:
   - `{"result": "x", "usage": null}` → `usage.get(...)` at L148 raises `AttributeError`
   - `{"result": "x", "usage": "string"}` → same `AttributeError`
   - `{"result": "x", "usage": {"input_tokens": "100"}}` → `"100" + 0` at L148 raises `TypeError`
   - Gemini: `{"response": "x", "stats": {"models": null}}` → `.values()` at L139 raises `AttributeError`
   - Gemini: `{"response": "x", "stats": {"models": {"m": {"tokens": null}}}}` → `tokens.get(...)` at L141 raises
   - `{"total_cost_usd": "0.01"}` → `_record_cost` at L108 does `0.0 + "0.01"` → `TypeError`
4. **Refusal-shaped responses** — some CLIs return `{"is_error": true, "result": "…"}`, `{"type":"error","error":{…}}`, or `{"subtype":"error_max_turns"}`. None of these trigger the `isinstance(data, dict)` guard (they are dicts), the `result` key may be missing (falls back to raw string — OK) or may be present with an error message (silently passed as the "answer").

So the concrete finding is: **`_parse_cli_json` protects the top-level shape but not nested shapes, and its `dict.get(key, fallback)` pattern treats explicit `null` differently from a missing key** — exactly the "wrong shape but valid JSON" case the audit is asking about.

## What the audit would reveal for `parse_proposals`

`reasons/derive.py:parse_proposals` returns `[]` on unparseable/format-mismatched input **without raising or logging**. The `new_pattern` regex is strict:

- `- Mode: (ALL|ANY)` is optional — but if the model emits `- Mode: SOMETIMES`, the optional group fails and the whole match fails, so the proposal is **silently skipped** (not even appended to `[]`).
- Missing `- Label:` line → silent skip.
- Empty `- Antecedents:` → `(.+?)` requires ≥1 char → silent skip.
- Old-format fallback only runs if `proposals` is empty after the new-format pass, so a partially-matching response can produce a partial result with no signal.

This is a genuine silent-drop path. There's no visible test for it in the observations.

## A critical observation about the observation itself

The pattern searches reported `json.loads|JSONDecodeError` = **0 matches** and `empty_return_fallbacks` = **0 matches**, yet both visibly exist in `reasons/llm.py`:

- `json.loads(output)` at ~L127
- `except (json.JSONDecodeError, ValueError)` at ~L128
- `return output` at ~L129 and ~L132

This means the automated grep was broken or scoped to the wrong working directory, and any audit that trusted the summary counts would have concluded "there is no JSON parsing in this repo." The manual file dump is the only reliable source here. Flag this before relying on pattern-based audits.

## Bottom line

- **Silent drops are a real risk**, primarily via two mechanisms: (a) `_parse_cli_json` returning `None`/non-string/garbage-shaped values when `result`/`response` exists but is not a usable string, and (b) `parse_proposals` silently returning `[]` or a truncated list when the LLM's format drifts.
- **The tests only assert the raw-string fallback for two top-level wrong shapes** (array, missing key) and the `JSONDecodeError` case. Nested wrong shapes and `null` values are untested.
- **The `_parse_cli_json` docstring explicitly documents the fallback** ("Falls back to returning raw output if JSON parsing fails"), which suggests the raw-string pass-through is intentional — but that intent does not extend to `null` values or nested type mismatches, which is where a genuine bug would sit.

## Missing information

- No visible test file for `reasons/derive.py` (so `parse_proposals` coverage is unknown, not just absent).
- No callers of `invoke_model` / `_parse_cli_json` are shown — the downstream impact (does the raw string get fed back into another prompt as if it were an answer?) cannot be verified from these observations alone.
- No logs or metrics emitted on fallback — so "silent" is confirmed only at the return-value level, not at the observability level.

## Topics to Explore

- [function] `reasons/llm.py:_parse_cli_json` — Confirm the exact behavior for `{"result": null}`, `{"usage": null}`, and non-str `usage` fields; these are the untested wrong-shape branches.
- [function] `reasons/derive.py:parse_proposals` — Check whether the strict regex silently skips proposals with valid headers but off-spec bodies (`- Mode: SOMETIMES`, missing `- Label:`).
- [file] `tests/test_llm.py` — Read `TestParseCliJson` in full to confirm only three wrong-shape cases are exercised, and identify where new tests should be added.
- [general] `invoke-model-downstream-consumers` — Track callers of `invoke_model` to see whether a raw-string or `None` fallback gets injected into subsequent prompts (turning a parse failure into a reasoning error).
- [general] `grep-audit-reliability` — The pattern search returned 0 matches for `json.loads` despite it existing in the file; validate the audit tooling before trusting any other pattern-based finding.

## Beliefs

- `_parse_cli_json-returns-raw-string-on-jsondecodeerror` — `_parse_cli_json` returns the raw `output` string (not `[]` or `{}`) when `json.loads` raises `JSONDecodeError` or `ValueError`.
- `_parse_cli_json-guards-only-top-level-shape` — The only shape guard is `isinstance(data, dict)`; nested fields (`usage`, `stats.models`, `tokens`, `total_cost_usd`) are consumed without type checks and will raise `AttributeError`/`TypeError` on wrong-type values.
- `null-result-bypasses-raw-string-fallback` — `{"result": null}` yields `None` because `dict.get("result", output)` returns the existing `None` value, so the raw-string fallback is not triggered.
- `parse-proposals-returns-empty-list-on-format-drift` — `reasons/derive.py:parse_proposals` returns `[]` (or a silently truncated list) when the LLM response does not match either regex, with no error or log emitted.
- `grep-observation-misses-existing-json-parsing` — The automated pattern search reported 0 matches for `json\.loads|JSONDecodeError` despite both appearing in `reasons/llm.py`, so the pattern-summary counts in these observations are unreliable for `_parse_cli_json`.
