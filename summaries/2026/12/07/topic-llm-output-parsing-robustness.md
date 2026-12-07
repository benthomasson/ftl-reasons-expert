---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Explores how tolerant the regex and line parser are to malformed, multiline, or extra-markdown LLM output.

# How tolerant is the LLM output parser?

## What parsing actually exists in the observed code

The grep for parsing terms (`re\\.(search|match|findall|compile|sub)`, `def .*parse`, backticks, `markdown`, `multiline`, `malformed`) returned **zero matches**, but that result is unreliable: `reasons/llm.py` visibly contains `def _parse_cli_json(...)`, which should match `def .*parse`. So either the grep scope excluded these files or the invocation failed silently. Treat the grep as inconclusive rather than as evidence that no parsing exists.

Looking directly at the returned code, the only "parser" that touches LLM output is `_parse_cli_json` in `reasons/llm.py`. There is **no regex extraction anywhere in this module** — the parser is JSON-first, string-fallback.

## `_parse_cli_json` behavior (reasons/llm.py)

The function is small and defensible:

```python
try:
    data = json.loads(output)
except (json.JSONDecodeError, ValueError):
    return output

if not isinstance(data, dict):
    return output
```

Key tolerance properties:

1. **Malformed JSON** → the original string is returned verbatim. Nothing is stripped, trimmed, or repaired.
2. **Non-dict JSON** (e.g. `[{"id": ...}]`) → returned verbatim as the raw JSON string.
3. **Missing expected keys** → falls through to `data.get("result", output)` / `data.get("response", output)`, so the *entire raw JSON blob* is returned as the "response text".
4. **Markdown code fences** → `json.loads("```json\n{...}\n```")` raises `JSONDecodeError`, so a fenced response is returned *with the fences intact*. There is no attempt to strip ``` or to extract a JSON island from prose.
5. **Multiline / prose-wrapped responses** → same story: if the model wraps JSON in "Here is the result:\n{...}", `json.loads` fails and the whole wrapper comes back as the text.
6. **CLI JSON envelope is trusted** — the function extracts `data["result"]` / `data["response"]` with no schema validation; a dict with arbitrary keys (e.g. `{"other": "data"}`) returns the serialized dict as text.

So "tolerant" here means **fail-open to raw text**, not "gracefully normalize". It never raises on bad output, but it also never actually recovers the intended payload from fenced or prose-wrapped output — that recovery is the caller's problem.

## Ollama thinking-marker stripping (reasons/llm.py, `invoke_model`)

The only other string-level "parsing" is:

```python
# Fragile: ollama thinking markers may change across versions
if model.startswith("ollama:") and "Thinking...\n" in output:
    parts = output.split("...done thinking.\n", 1)
    if len(parts) == 2:
        output = parts[1]
```

This is a plain substring/exact-marker split, explicitly flagged as fragile in a code comment. Behaviors:

- **Both markers present** → content after `...done thinking.\n` is returned.
- **Missing end marker** → `split(..., 1)` yields one element, the `len(parts) == 2` guard skips stripping, and the *raw output including the leading `Thinking...`* is returned.
- **Missing start marker** → the `in output` guard skips the block entirely.

Tests in `tests/test_llm.py` (`TestInvokeModel`) cover all three: `test_ollama_strips_thinking_output`, `test_ollama_incomplete_thinking_unchanged`, `test_ollama_no_thinking_markers_unchanged`. No test covers a variant marker spelling, multiple `...done thinking.` occurrences, or the marker appearing mid-response.

## What is *not* visible

- **The markdown line parser lives elsewhere.** `reasons/import_agent.py` imports `parse_beliefs` and `parse_nogoods` from `.import_beliefs`; that file is not in the observations. All the real "line parser" tolerance questions (partial `###` headers, missing `- Source:`, whitespace variance, extra markdown around beliefs, malformed `Depends on:` lists) are decided there and cannot be answered from what we have.
- **`_normalize_json` in `reasons/import_agent.py`** is defensive (`ndata.get("text", "")`, `j.get("type", "SL")`, `list(j.get("antecedents", []))`) but silently drops outlist entries that don't resolve to known node IDs — so extra/unknown markdown references degrade to "ignored", not "error".
- **No test in `tests/test_llm.py`** exercises fenced, prose-wrapped, or multiline-rounded JSON — the `TestParseCliJson` suite only tests `invalid → raw`, `missing result → raw JSON`, and `array → raw`. Multiline handling is therefore *unverified*, not *verified as broken*.

## Bottom line

`reasons/llm.py` does not attempt to be clever: it JSON-parses once, and on any failure returns the raw CLI stdout untouched. That means it will never crash on garbage output, but it also will not extract a JSON payload from the classic "Sure! Here's the JSON:\n```json\n{...}\n```" pattern — the caller gets the full string including fence and preamble. Any actual fenced/multiline tolerance must come from `reasons/import_beliefs.py` (not observed), and that file's behavior is the real unknown here.

## Topics to Explore

- [file] `reasons/import_beliefs.py` — Contains `parse_beliefs` and `parse_nogoods`, the actual line/regex parser for markdown belief files; this is where multiline/extra-markdown tolerance is really determined.
- [function] `reasons/import_beliefs.py:parse_beliefs` — How does it handle missing `###` headers, absent `- Source:` lines, unknown status tokens, and extra markdown between entries?
- [function] `reasons/llm.py:invoke_model` — Confirm whether any caller normalizes `_parse_cli_json` fallbacks before they reach downstream consumers.
- [general] `llm-output-fencing` — Verify empirically whether real Claude/Gemini CLI `--output-format json` output ever contains fenced payloads, or if the strict JSON assumption is safe in practice.
- [file] `tests/test_import_beliefs.py` — The tests for the markdown line parser will reveal which malformed-input cases are contractually handled vs. ignored.

## Beliefs

- `llm-parser-returns-raw-output-on-json-decode-failure` — `_parse_cli_json` returns the original string unchanged whenever `json.loads` raises `JSONDecodeError` or `ValueError`.
- `llm-parser-requires-dict-top-level` — Non-dict JSON (arrays, scalars) is returned verbatim rather than inspected.
- `llm-parser-does-not-strip-markdown-fences` — Fenced JSON passes through `json.loads` as invalid and is returned with fences intact.
- `llm-module-contains-no-regex-extraction` — No `re.*` usage appears in `reasons/llm.py`; parsing is JSON-strict with a raw-string fallback.
- `ollama-thinking-stripping-is-substring-split` — Thinking-marker removal is a literal `"Thinking...\n"` / `"...done thinking.\n"` split, flagged as fragile in a source comment.
- `markdown-line-parser-is-outside-observed-files` — `parse_beliefs` and `parse_nogoods` are imported from `reasons.import_beliefs`, whose source and tests are absent from the observations.
