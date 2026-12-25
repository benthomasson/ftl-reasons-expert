---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Compare this lightweight string parser with the JSON-based parsers `parse_match_response`, `parse_triage_response`, and `parse_soften_response`.

# Comparing the Lightweight String Parser with the Repair.py JSON Parsers

## Two gaps in the observations, stated up front

1. **The bodies of the three JSON parsers were never read.** The observations locate `parse_match_response` (`reasons/repair.py:143`), `parse_triage_response` (`reasons/repair.py:204`), and `parse_soften_response` (`reasons/repair.py:226`), but no tool call returned the source of `reasons/repair.py`. Everything below about their internals is inferred from signatures, line spacing, and the shared LLM plumbing — not from reading the code.
2. **"This lightweight string parser" is not identified.** A repo-wide search for "lightweight" returns **zero matches**. No function self-describes that way, so the phrase must refer to one of the plain-text parsers in the inventory (candidates below). The question's referent comes from context the observations didn't capture.

With that caveat, here's what the observations *do* establish.

## The JSON-based parsers form one contiguous block in repair.py

Four parsers sit together: `parse_extract_response` (line 130), `parse_match_response` (line 143), `parse_triage_response` (line 204), and `parse_soften_response` (line 226). The names read as stages of a repair pipeline — extract candidate statements, match them to existing node IDs, triage the mismatches, soften what can't be firmly matched. That fits `CLAUDE.md`'s design note that "staleness triggers retraction": `reasons/repair.py` is plausibly the LLM-assisted path that tries to repair beliefs before retracting them (inference, not confirmed).

**Size inference from line spacing:** `parse_match_response` spans lines 143→204 (~60 lines) — roughly 3× `parse_triage_response` (204→226, ~22 lines) and far larger than `parse_extract_response` (130→143, ~13 lines). The bulk sits exactly where whitelist validation would live.

## `parse_match_response` is the only one of the three that takes ground truth

Signature: `parse_match_response(response, valid_ids)` versus `parse_triage_response(response)` / `parse_soften_response(response)`. This is the defining contrast with any lightweight parser: **the parser cannot trust the model's output, so the caller supplies the set of legitimate node IDs.** This is a repo-wide convention, not a one-off — `parse_contradiction_response` (`reasons/contradictions.py:70`) follows the same pattern with `valid_ids=None`.

## The upstream contract explains the defensiveness

From `tests/test_llm.py`, the plumbing is: `invoke_model` shells out to claude/gemini/ollama (or dispatches to `api:`/`vertex:` via `_invoke_api` and langchain) and returns **a plain string**. `_parse_cli_json` unwraps the CLI's JSON envelope (`{"result": ..., "usage": ...}`) but — critically — **falls back to returning raw stdout** when the payload isn't JSON or lacks `result` (see `test_invalid_json_returns_raw`, `test_json_missing_result_returns_raw`, and `test_json_array_returns_raw`, which passes a bare `[{"id": "a", "valid": true}]` through untouched — a shape suspiciously like match data). So whatever the model emitted — prose-wrapped JSON, a bare array, garbage — arrives verbatim at these parsers' doors. JSON-based LLM parsers must therefore (a) *find* JSON in noise and (b) *validate* it semantically.

## The lightweight side: deterministic producers, typed signatures

The repo's plain-text parsers, whichever "this" refers to, share a contrasting style:

- `parse_repos(text: str) -> dict[str, str]` (`reasons/import_beliefs.py:48`), `parse_beliefs(text: str) -> list[dict]` (line 68), `parse_nogoods(text: str) -> list[dict]` (line 135) — parse beliefs.md, a format the repo itself defines and round-trips via `export_markdown.py`, so the grammar is closed under the repo's control.
- `parse_line_range(value: str | None) -> tuple[int, int] | None` (`reasons/check_quotes.py:157`) and `parse_pinned_lines` (`reasons/check_stale.py:74`) — parse `"N-M"` strings from flags/config.
- `parse_diff_hunks(diff_output: str) -> list[tuple[int, int]]` (`reasons/check_stale.py:448`) and `parse_diff_hunks_full` (line 463) — parse `git diff` hunk headers. Git doesn't hallucinate IDs.
- **Most likely referent:** `parse_contradiction_plan(plan_text: str) -> list[dict]` (`reasons/api.py:5685`) and `parse_dedup_plan(plan_text: str) -> list[dict]` (line 5925) — these *do* parse LLM output but annotate it as `plan_text`, suggesting a deliberately line-based (non-JSON) plan format the model is asked to emit.

## Axis-by-axis comparison

| Axis | Lightweight string parsers | JSON-based repair parsers |
|---|---|---|
| Producer | Deterministic (own export format, git, CLI flags) or a deliberately simple line protocol | Arbitrary LLM selected at runtime (claude/gemini/ollama/api/vertex) |
| Trust model | Grammar is a contract; malformed input is a producer bug | Output may be non-JSON, prose-wrapped, or contain hallucinated node IDs |
| Validation | Syntax only | Syntax **plus semantics** — `valid_ids` whitelisting |
| Signature style | Fully annotated: `text: str -> dict[str, str]`, `value: str | None -> tuple[int, int] \| None` | Unannotated `response` (repo-wide convention for LLM parsers — also `contradictions.py:70`, `derive.py:377`, `verify.py:90`, `review.py:180`) |
| Size | Range parsers are a few lines | `parse_match_response` ~60 lines by spacing inference |
| Failure posture | Raise or return `None` on malformed input | Must degrade gracefully; pipeline continues |

## What's missing to finish the comparison

- The source of `reasons/repair.py` lines ~100–280 — we cannot confirm `json.loads` usage, fence-stripping, error return shapes, or shared helpers.
- The identity of "this lightweight string parser."
- The callers and prompts: what asks the model for JSON, and with what schema.
- Test coverage: `CLAUDE.md`'s test list has no `test_repair.py` (though it also omits the existing `test_llm.py`, so the list is stale).

## Topics to Explore

- [file] `reasons/repair.py` — Read lines ~100–280 to see the actual bodies of all four parsers, any shared JSON-extraction helper, and the repair pipeline that invokes them; this is the single biggest gap in the current picture.
- [function] `reasons/repair.py:parse_match_response` — Examine how `valid_ids` filtering handles hallucinated node IDs and what the parser returns on total parse failure.
- [file] `reasons/import_beliefs.py` — The deterministic trio (`parse_repos`/`parse_beliefs`/`parse_nogoods` at lines 48/68/135) is the best contrast case: typed string inputs, a stable line-based grammar, and no whitelist validation.
- [function] `reasons/api.py:parse_contradiction_plan` — A strong candidate for the "lightweight" referent: parses LLM output from a `plan_text` string, possibly using a line-based format instead of JSON; compare against its sibling `parse_dedup_plan` at line 5925.
- [general] `llm-response-parsing-conventions` — Survey the ~14 `parse_*_response` functions across `contradictions.py`, `derive.py`, `propose_update.py`, `repair_premises.py`, `review*.py`, and `verify.py` to identify the shared defensive pattern for untrusted model output.

## Beliefs

- `repair-parsers-are-colocated-in-repair-py` — `reasons/repair.py` defines `parse_extract_response` (line 130), `parse_match_response` (line 143), `parse_triage_response` (line 204), and `parse_soften_response` (line 226) as one contiguous block of LLM-response parsers.
- `parse-match-response-requires-valid-ids` — `parse_match_response` is the only one of the three repair parsers taking a second argument (`valid_ids`), and `parse_contradiction_response` (`reasons/contradictions.py:70`) uses the same `valid_ids` pattern — ID whitelisting is a shared convention for LLM parsers that reference node IDs.
- `invoke-model-produces-unvalidated-text` — `invoke_model` returns a plain string, and when CLI output isn't JSON with a `result` key, `_parse_cli_json` returns the raw text, so every `parse_*_response` function must tolerate non-JSON input.
- `llm-parsers-use-untyped-response-parameter` — LLM-response parsers (e.g., `reasons/derive.py:377`, `reasons/verify.py:90`) leave `response` unannotated, while deterministic parsers (e.g., `reasons/import_beliefs.py:48`, `reasons/check_stale.py:448`) use full `str` annotations with concrete return types.
- `no-lightweight-identifier-exists` — A repo-wide search for "lightweight" returns zero matches, so "lightweight string parser" describes a parsing style, not any named function in the code.
