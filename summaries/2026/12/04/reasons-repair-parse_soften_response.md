---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Function: parse_soften_response in reasons/repair.py

# `parse_soften_response` — Explanation

## Purpose

Converts a raw LLM text response into a structured `{"softened_text": ..., "rationale": ...}` dict. It exists because `SOFTEN_PROMPT` asks the model for "ONLY a JSON object", but LLMs routinely wrap that JSON in prose, code fences, or preamble. This parser is tolerant: it scans the response greedily and *finds* the first decodable JSON object that actually contains a non-empty `softened_text`, instead of relying on the response being exactly one balanced JSON document.

It's the softening counterpart to `parse_match_response` and `parse_triage_response`, which solve the same problem with nearly identical code.

## Contract

**Preconditions**
- `response` is a `str` (per docstring, unconsumed assumption — nothing enforces it).
- `response` may contain arbitrary prefix/suffix text.

**Postconditions**
- Always returns a `dict` with exactly the keys `softened_text` and `rationale`.
- Never raises under normal string input — malformed input yields the empty fallback.
- If a returned `softened_text` is non-empty, it was obtained from a JSON object appearing in `response` at some `{` position.
- The invariants are **not** type-enforced. `softened_text` and `rationale` are typed only by convention (they should be `str` in the caller's mind); a truthy non-string JSON value (list, dict, `int`) placed under `softened_text` would be passed through unchanged. A JSON `null` for `rationale` yields `None` for that key (because `.get("rationale", "")` only substitutes when the key is *absent*, not when it's present but `None`).

## Parameters

| Name | Type | Notes |
|---|---|---|
| `response` | `str` | Raw text from `invoke_model`. May be empty, prefixed with prose, markdown-fenced, or contain multiple JSON-like segments. |

Edge cases observed:
- Empty string → returns fallback.
- `bytes` input → `ch` is `int`, `!= "{"` is always true, loop terminates, returns fallback (silently rather than raising).
- `None` input → `enumerate(None)` raises `TypeError` (uncaught).
- Multiple candidate objects → first one whose `softened_text` is truthy wins.
- `{"softened_text": ""}` present in response → rejected (falsy text) and skipped; may return fallback even though valid JSON matched the schema.

## Return Value

Two shapes only:

```python
# success
{"softened_text": <truthy value from JSON>, "rationale": <value or "">}

# failure
{"softened_text": "", "rationale": ""}
```

Callers must treat "empty `softened_text`" as "no valid softening produced" — the code does not distinguish "model said empty" from "no JSON found".

## Algorithm

1. Construct a reusable `json.JSONDecoder`.
2. Iterate `enumerate(response)` character-by-character, tracking index `i`.
3. Skip any character that isn't `{`.
4. At each `{`, call `decoder.raw_decode(response, i)`, which attempts to decode a complete JSON value *starting exactly at index `i`* and returns `(obj, end_idx)`. Trailing content after `end_idx` is ignored (the `_` discard).
5. On `json.JSONDecodeError`, continue scanning (so a `{` inside a string, or an unclosed object, is silently retried at later positions).
6. If the decoded value isn't a `dict`, continue scanning (e.g., an array or scalar — though the `{` gate makes this mostly defensive).
7. Extract `softened_text` via `.get(..., "")`. If falsy (missing, `""`, `None`, `0`, `[]`), continue scanning — a nested `{` inside the same object may later satisfy the check, though this only matters when the *outer* object's `softened_text` was empty.
8. Return immediately on the first dict with a truthy `softened_text`, copying `rationale` (default `""`).
9. If the loop ends with no match, return the empty result dict.

Note that `raw_decode` requires the JSON value to begin at `i`. The character-by-character scan is what lets the function tolerate leading prose and markdown fences — the parser just keeps advancing until it finds a position where a full JSON value parses.

## Side Effects

None. No I/O, no mutation of arguments, no global state. The only allocation is a `JSONDecoder` instance and local variables.

## Error Handling

- `json.JSONDecodeError` → swallowed; the scan continues at the next `{`.
- `TypeError` from `raw_decode` — not expected once `ch == "{"` is verified, but if `response` were a `bytes`, the gate would fail first and the loop would return the fallback.
- `TypeError` from `enumerate(response)` on `None` — **not** caught; propagates.
- Does **not** validate that `softened_text` / `rationale` are strings; type errors surface later in callers (e.g., `api.supersede_with_text` expects a string, `set_metadata` writes the rationale).

## Usage Patterns

Single external caller inside `reasons/repair.py`:

```python
soften_belief(...) -> parse_soften_response(invoke_model(prompt, ...))
```

Then in `repair_beliefs`:

```python
softened = soften_result.get("softened_text", "")
if not softened:
    result["status"] = "soften_failed"
    continue
result["softened_text"] = softened
result["rationale"] = soften_result.get("rationale", "")
if not dry_run:
    sup = api.supersede_with_text(belief_id, softened, db_path=db_path)
```

Caller obligations:
- Check truthiness of `softened_text` to decide between success and the `soften_failed` path.
- Do not assume `softened_text` is a `str` — the parser doesn't guarantee it.
- `dry_run` short-circuits the DB write but still records the parsed values in the result dict.

## Dependencies

- `json.JSONDecoder` (stdlib) — specifically `raw_decode` semantics: "decode one JSON value starting at `idx`, return `(value, end_idx)`, do not skip whitespace, do not consume trailing bytes."
- `invoke_model` in `reasons/llm.py` (indirect) — determines whether `response` is a string.
- `SOFTEN_PROMPT` (indirect) — describes the expected schema `{"softened_text": ..., "rationale": ...}` that this parser looks for.

## Topics to Explore

- [function] `reasons/repair.py:parse_match_response` — Sibling parser with the same scan-first-`{` pattern but different validation (`matched_ids` list filtering against `valid_ids`); compare what each considers "a valid result".
- [function] `reasons/repair.py:parse_triage_response` — Same pattern again, but rejects objects whose `pattern` is not in `VALID_PATTERNS`; useful for seeing how "schema validity" is enforced inconsistently across parsers.
- [function] `reasons/llm.py:invoke_model` — The upstream producer of `response`; determine return type guarantees (always `str`?), timeout behavior, and whether it can ever raise or return `None` (which would crash `enumerate`).
- [function] `reasons/api.py:supersede_with_text` — Downstream consumer that receives `softened_text` directly; verify what types/values it expects, since the parser does not enforce `str`.
- [file] `tests/test_repair.py` — See exactly which malformed-response shapes are covered (markdown fences? multiple objects? empty text? non-string values?) to confirm which edge cases are contractually required vs. accidental.

## Beliefs

- `parse-soften-response-never-raises-on-string-input` — For any `str` argument, the function returns a dict; malformed JSON is swallowed and yields the empty fallback rather than an exception.
- `parse-soften-response-requires-truthy-softened-text` — A JSON object whose `softened_text` is `""`, `None`, or otherwise falsy is rejected and scanning continues, so the parser can return the empty fallback even when a schema-shaped object was found.
- `parse-soften-response-does-not-enforce-string-values` — The parser returns `softened_text` and `rationale` without type checks; non-string truthy values pass through unchanged, and `null` for `rationale` produces `None` rather than the `""` default.
- `parse-soften-response-uses-raw-decode-to-find-embedded-json` — It relies on `json.JSONDecoder.raw_decode` at every `{` position to locate a JSON object embedded in arbitrary surrounding text (prose, fences, etc.).
- `parse-soften-response-shares-scan-pattern-with-siblings` — The same iterate-every-`{`-and-`raw_decode` loop is implemented by `parse_match_response` and `parse_triage_response`, making them structural siblings with different acceptance predicates.
- `soften-belief-depends-on-non-empty-softened-text` — The caller `soften_belief`/`repair_beliefs` treats an empty `softened_text` as `soften_failed`, so the parser's falsy-rejection rule directly gates the repair pipeline.
