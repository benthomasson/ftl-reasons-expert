---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Function: soften_belief in reasons/repair.py

# `soften_belief` — `reasons/repair.py`

## Purpose

`soften_belief` implements the **soften** repair pattern from the module's docstring: it asks an LLM to rewrite an overstated derived belief so that it follows strictly from the antecedents (the evidence it claims to derive from). It is one of three patterns (search-and-link, soften, abandon) but is the *only* one whose LLM prompt actually converts the belief's text into a weaker replacement — the rest either wire new antecedents or retract the node.

It exists to isolate the prompt-construction + LLM-invocation + response-parsing for a single repair step, keeping the orchestration logic in `repair_beliefs` clean.

## Contract

**Preconditions (unenforced assumptions):**
- `belief_text` is a `str` and holds the original belief text (typically `node.get("text", "")`).
- `antecedents_text` is a `str` that is **already formatted** (e.g., `"- ant-id: text\n..."`). The function does no formatting itself — it is the caller's job (see `_format_antecedents` in the same module).
- `model` is a model identifier string understood by `.llm.invoke_model`.
- `timeout` is a numeric value accepted by `invoke_model`.

**Postconditions:**
- Always returns a `dict` (never `None`, never a bare string).
- If parsing succeeds, the dict contains a **truthy** `softened_text` and a `rationale` (possibly `""`).
- If the LLM response cannot be parsed into a dict with a truthy `softened_text`, returns `{"softened_text": "", "rationale": ""}`.
- No DB writes, no network calls beyond the single LLM invocation.

**Invariants:**
- The empty-string `softened_text` is the sentinel for "soften failed" — the caller checks it explicitly (`if not softened: result["status"] = "soften_failed"`).
- The prompt is formatted from the module constant `SOFTEN_PROMPT`; the template is not mutated.

## Parameters

| Param | Type | Meaning | Edge cases |
|---|---|---|---|
| `belief_text` | `str` | The belief claim that was flagged as overstating its evidence. | If `None` reaches `.format()`, the literal string `"None"` is substituted (silent bug). Callers pass `node.get("text", "")` so this is normally safe. |
| `antecedents_text` | `str` | Pre-formatted block of antecedent lines. | If empty, `.format()` produces a blank section — LLM may hallucinate evidence. `_format_antecedents` normally supplies `"(no antecedents)"` instead of `""`. |
| `model` | `str` | Model selector forwarded to `invoke_model`. Default `"claude"`. | Not validated here; an unknown model surfaces as whatever error `invoke_model` raises. |
| `timeout` | `int`/`float` | Seconds before the LLM call aborts. Default `300`. | Passed through unchanged; responsibility for validation is `invoke_model`'s. |

## Return Value

A `dict` with keys:
```python
{
    "softened_text": str,   # "" on failure, otherwise the rewritten claim
    "rationale":     str,   # may be "" even on success
}
```

- **Success:** `softened_text` is non-empty.
- **Parse failure:** both fields default to `""`, because `parse_soften_response` returned its fallback.
- The caller **must** distinguish these two cases (i.e., check for truthiness of `softened_text`) rather than assuming a dict means success.

Note the response can only contain these keys — no other fields.

## Algorithm

1. **Prompt construction.** `SOFTEN_PROMPT.format(belief_text=..., antecedents=...)` substitutes the belief and antecedents into the template. The template instructs the LLM to weaken absolutes, preserve core insight, and respond with `{"softened_text": ..., "rationale": ...}` only.
2. **LLM invocation.** `invoke_model(prompt, model=model, timeout=timeout)` sends the prompt and returns a raw string response.
3. **Parsing.** `parse_soften_response`:
   - Iterates over every character index `i` where `response[i] == "{"`.
   - Uses `json.JSONDecoder().raw_decode(response, i)` to attempt to decode a JSON value starting at that brace. Using `raw_decode` allows it to find a JSON object even when the LLM prepends noise.
   - Rejects anything that isn't a `dict`.
   - Reads `obj.get("softened_text", "")`; **if truthy**, returns the dict with that text and `obj.get("rationale", "")`.
   - If no `{` yields a valid dict-with-truthy-text, returns `{"softened_text": "", "rationale": ""}`.
4. Returns the parse result verbatim — no post-processing, no escaping, no length checks.

## Side Effects

- **External I/O:** Exactly one LLM call via `invoke_model`. This is network-bound and can be slow (`timeout` controls it).
- **No database writes.** The caller (`repair_beliefs`) is what calls `api.supersede_with_text` and sets metadata — `soften_belief` itself is a pure query to the model.
- **No module state mutated.** `SOFTEN_PROMPT` is only read.

## Error Handling

- **Swallowed:** Malformed JSON, non-dict JSON, or a dict missing `softened_text` all produce the empty-string fallback — **no exception raised** by `parse_soften_response`.
- **Propagated:** Any exception from `invoke_model` (timeout, transport error, invalid model, rate-limit) bubbles up to the caller. `repair_beliefs` wraps the whole per-belief body in `try/except Exception as exc` and stores `str(exc)` in `result["error"]`, so a raise here does **not** abort the batch — that belief is simply marked as an error and the loop continues.
- **Not handled here:** `belief_text`/`antecedents_text` of the wrong type (e.g., `None`) that cause `.format()` to render `"None"`, or an LLM response where `softened_text` is a non-string truthy value (e.g., a list) — `parse_soften_response` would return it as-is and downstream `api.supersede_with_text` could fail.

**Dangerous-but-silent case:** an LLM that returns `{"rationale": "..."}` with no `softened_text` produces `{"softened_text": "", "rationale": ""}` — the rationale is *lost* even though the LLM produced one. This is a real gotcha for observability.

## Usage Patterns

The only in-repo caller is the **soften** branch of `repair_beliefs`:

```python
ant_text = _format_antecedents(node, nodes)
soften_result = soften_belief(
    node.get("text", ""), ant_text,
    model=model, timeout=timeout,
)
softened = soften_result.get("softened_text", "")
if not softened:
    result["status"] = "soften_failed"
    results.append(result)
    continue
result["softened_text"] = softened
result["rationale"] = soften_result.get("rationale", "")
if not dry_run:
    sup = api.supersede_with_text(belief_id, softened, db_path=db_path)
    result["new_id"] = sup["new_id"]
    api.set_metadata(sup["new_id"], "repair_action", "softened", db_path=db_path)
result["status"] = "softened"
```

**Caller obligations:**
- Format antecedents before calling (the function trusts pre-formatted input).
- Check `softened_text` truthiness before treating it as a success.
- Only perform the DB mutation (`supersede_with_text`) after confirming `not dry_run`.
- Preserve `new_id` and set the `repair_action` metadata for audit trails.

Tests live in `tests/test_repair.py` and likely `tests/test_repair_premises.py`; the function is easy to test by monkeypatching `reasons.repair.invoke_model`.

## Dependencies

- `SOFTEN_PROMPT` — module-level constant in this file; defines the rewriting instructions and JSON response contract.
- `parse_soften_response` — same module; the resilient JSON finder.
- `.llm.invoke_model` — the actual model transport (network). Signature used here: `invoke_model(prompt, model=..., timeout=...) -> str`.

**Type-system gaps (assumptions not enforced):**
1. `belief_text` and `antecedents_text` are assumed real strings, not `None` — `.format()` would silently render `"None"`.
2. `invoke_model` is assumed to return a `str` — `parse_soften_response` iterates characters, so a `bytes` or `None` return would raise `TypeError`.
3. `softened_text` in the parsed JSON is assumed to be a string — nothing checks `isinstance(text, str)`.
4. The prompt template's `{}`-escaped literal braces (`{{"softened_text": ...}}`) must stay double-braced for `.format()`; that is enforced only by convention, not by a test at the call site.

---

## Topics to Explore

- [function] `reasons/repair.py:parse_soften_response` — The resilient `raw_decode`-based JSON extractor that determines whether an LLM response is accepted or dropped to empty strings.
- [function] `reasons/repair.py:_format_antecedents` — The unstated precondition for `soften_belief`: how antecedents get shaped into `"- id: text"` lines (and the `"(no antecedents)"` fallback).
- [function] `reasons/llm.py:invoke_model` — The actual model transport; where timeouts, retries, and prompt→completion behavior are defined.
- [function] `reasons/repair.py:repair_beliefs` — The orchestrator that consumes the return value, decides `dry_run`, and persists the softened text via `supersede_with_text`.
- [general] soften-prompt-design — How the `SOFTEN_PROMPT` wording ("weaken any absolute claims", "preserve the core insight") controls the LLM's output and where it can go wrong (e.g., over-softening into vagueness).

## Beliefs

- `soften-belief-produces-softened-text` — Returns a dict with `softened_text` and `rationale`; an empty `softened_text` is the sole in-band failure signal.
- `soften-belief-requires-invoke-model` — Depends on `reasons/llm.invoke_model` for the external LLM call; transport/timeout errors propagate to the caller.
- `parse-soften-response-prevents-json-exceptions` — `parse_soften_response` swallows malformed/absent JSON and returns `{"softened_text": "", "rationale": ""}`, so `soften_belief` never raises on bad LLM output.
- `soften-belief-assumes-preformatted-antecedents` — The function performs no antecedent formatting; callers must pass text produced by `_format_antecedents` (or equivalent).
- `soften-belief-no-side-effects-beyond-llm` — It only reads state and calls the model; persistence is entirely the caller's responsibility (`supersede_with_text` + `set_metadata`).
