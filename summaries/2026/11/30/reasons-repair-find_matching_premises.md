---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Function: find_matching_premises in reasons/repair.py

## `find_matching_premises` — Explanation

### 1. Purpose

This is the **second LLM call** in the "search-and-link" repair pattern. Once `extract_smuggled_claim` has identified the missing factual assertion in an invalid belief (say, *"the cache is invalidated on write"*), this function asks an LLM: *"of the candidate premises we already have, which ones directly establish that fact?"* It exists so that the repair pipeline can pick specific existing IN premises to graft onto a broken justification without ever inventing new content.

The two-stage split (extract → match) exists because the extract prompt is focused on *diagnosing* the gap, while the match prompt is focused on *retrieval* from a bulk candidate list. Separating them lets each prompt stay small and task-specific.

### 2. Contract

- **Preconditions**
  - `smuggled_claim` is a string (may be empty or low-quality; no validation is done here — the caller is expected to have checked it via `extract_smuggled_claim`).
  - `candidates` is a list of dicts, each expected to contain `"id"` (str) and `"text"` (str) keys.
- **Postconditions**
  - Returns a dict with exactly the keys `matched_ids` (list) and `rationale` (str).
  - **Every id in `matched_ids` is guaranteed to appear in `{c["id"] for c in candidates}`** — enforced by `parse_match_response` filtering, regardless of what the LLM emits.
  - `matched_ids` may be empty and `rationale` may be `""` if the LLM output could not be parsed or contained no valid ids.
- **Invariants**
  - Function is pure w.r.t. its inputs — never mutates `smuggled_claim` or `candidates`.
  - If `candidates == []`, the function does **not** call the LLM (short-circuit).

### 3. Parameters

| Param | Type | Default | Notes |
|-------|------|---------|-------|
| `smuggled_claim` | `str` | — | Raw claim string from `parse_extract_response`. Interpolated verbatim into `MATCH_PROMPT`. |
| `candidates` | `list[dict]` | — | Each dict must have `"id"` and `"text"`. In practice these are IN premises with no justifications (leaf nodes), already filtered by the caller. Empty list is a supported edge case. |
| `model` | `str` | `"claude"` | Forwarded to `invoke_model`. Opaque to this function. |
| `timeout` | `int` (seconds) | `300` | Forwarded to `invoke_model`. Opaque to this function. |

**Edge cases / unenforced assumptions**
- A candidate dict missing `"id"` or `"text"` will raise a `KeyError` inside the f-string format. The type hint (none) does not enforce this.
- Duplicate ids in `candidates` will appear twice in `candidate_lines` but collapse in `valid_ids`.
- Non-string ids (e.g., ints) will work with `in valid_ids` only if the LLM echoes homomorphic types — no coercion is done.

### 4. Return Value

Always a `dict` shaped:

```python
{"matched_ids": [<str>, ...], "rationale": <str>}
```

Returned by three distinct paths:

1. **`candidates` empty** → `{"matched_ids": [], "rationale": "no candidates found"}`. Distinguishable from a real LLM "no match".
2. **Successful parse** → filtered `matched_ids` from the LLM JSON + `rationale` from the JSON (default `""` if absent).
3. **Unparseable LLM response** → `{"matched_ids": [], "rationale": ""}` from `parse_match_response`'s fallthrough.

Callers must treat `matched_ids == []` as "no repair possible" (the orchestrator maps this to status `"no_match"`).

### 5. Algorithm

1. **Empty-candidates short circuit.** If `candidates` is falsy, return immediately — saves an LLM round-trip.
2. **Serialize candidates.** Build a markdown bullet list:
   ```
   - `premise-123`: The cache is invalidated on write.
   - `premise-456`: ...
   ```
   Note backticks around the id are inserted for prompt readability; the LLM is expected to echo the raw id inside the JSON (which `valid_ids` filtering will accept only if it matches exactly — a small trap since a sloppy LLM may return `` `premise-123` `` with backticks and get filtered out).
3. **Render the prompt.** `MATCH_PROMPT.format(smuggled_claim=..., candidates=...)`.
4. **Call the model.** `invoke_model(prompt, model=model, timeout=timeout)` returns a raw string.
5. **Build the valid-id set.** `{c["id"] for c in candidates}` — this is the whitelist used for filtering.
6. **Parse and filter.** Delegate to `parse_match_response(response, valid_ids)`:
   - Scans the response for `{`, tries `json.JSONDecoder().raw_decode` from each offset.
   - Returns the first dict with a `matched_ids` list.
   - Filters each id against `valid_ids` (hallucinated ids silently dropped).
   - Extracts `rationale` (default `""`).
   - Returns `{"matched_ids": [], "rationale": ""}` if nothing parses.

### 6. Side Effects

- **One external network call** via `invoke_model` — this is an LLM HTTP request. Everything else is local.
- **No I/O to disk, no mutations, no global state changes.**
- Inherits whatever logging / telemetry `invoke_model` performs.
- Prints nothing (contrast with the orchestrator, which writes progress to `sys.stderr`).

### 7. Error Handling

| Failure | Behavior |
|---------|----------|
| `candidates == []` | Handled; returns cleanly. |
| Malformed LLM response (non-JSON, preamble prose, empty) | Swallowed by `parse_match_response`; returns `{"matched_ids": [], "rationale": ""}`. |
| LLM returns valid JSON but `matched_ids` is not a list | Coerced to `[]` by `parse_match_response`. |
| LLM returns valid JSON with unknown ids | Silently filtered out by `valid_ids`. |
| `invoke_model` raises (network, auth, timeout, rate-limit) | **Propagates.** Not caught here. Callers (`_do_search_and_link`, `repair_smuggled_beliefs`) wrap the call in `try/except Exception` and record the message in `result["error"]`. |
| Malformed candidate dict (missing key) | **Propagates as `KeyError`** from prompt formatting. Callers' broad `except` catches it. |

### 8. Usage Patterns

Typical call site (from `_do_search_and_link`):

```python
claim = extract_smuggled_claim(belief_context, comment, ...)   # LLM 1
... filter search results into candidates ...
match = find_matching_premises(claim, candidates, ...)         # LLM 2
if not match["matched_ids"]:
    return "no_match", claim, [], match.get("rationale", "")
# otherwise: api.add_justification(belief_id, sl=..., ...)
```

**Caller obligations**
- Perform the `candidates == []` check yourself if you want the "no_candidates" status distinct from "no_match" — otherwise both look like empty `matched_ids` (though the `rationale` string disambiguates).
- Pre-filter candidates to only IN, leaf-node premises if you want the repair to be admissible — this function does no truth-value or justification filtering.
- Wrap the call for network errors.
- Expect **only** candidate ids back; no trust is placed in arbitrary LLM-supplied ids.

An older sibling, `repair_smuggled_beliefs`, calls it identically but with slightly different downstream status names (`"repaired"` vs `"linked"`).

### 9. Dependencies

- `invoke_model` — from `reasons/llm.py`, an abstraction over the underlying LLM client.
- `MATCH_PROMPT` — constant defined at module top of `reasons/repair.py`.
- `parse_match_response` — defined in the same module; the robustness layer between the LLM and the caller.
- Indirect: `json.JSONDecoder` via `parse_match_response`.
- Nothing from `api`, `nodes`, or the network DB is touched — this function is deliberately isolated from persistence.

---

## Topics to Explore

- [function] `reasons/repair.py:parse_match_response` — The JSON extraction and id-whitelisting logic that makes this function tolerant of hallucinated ids and preamble prose.
- [file] `reasons/repair.py` — The surrounding search-and-link pipeline (`extract_smuggled_claim` → `find_matching_premises` → `api.add_justification`) and the prompt constants that shape LLM behavior.
- [function] `reasons/llm.py:invoke_model` — The transport layer; determines what exceptions this function propagates and how `model`/`timeout` are honored.
- [function] `reasons/repair.py:_do_search_and_link` — The main caller; shows how candidates are constructed (IN-only, leaf nodes, deduped against existing antecedents) and how results are applied to the database.
- [file] `tests/test_repair_premises.py` — Expected behaviors around empty candidates, malformed JSON, id filtering, and LLM hallucination scenarios.

## Beliefs

- `find-matching-premises-filters-ids` — Every returned `matched_ids` entry is guaranteed to be a member of the input candidates' id set, filtering any LLM-invented ids.
- `find-matching-premises-requires-id-and-text-keys` — Candidate dicts must contain both `"id"` and `"text"` keys; missing keys raise `KeyError` during prompt formatting (caught only by caller-level `try/except`).
- `find-matching-premises-skips-llm-on-empty-candidates` — The function returns `{"matched_ids": [], "rationale": "no candidates found"}` without calling `invoke_model` when `candidates` is empty.
- `find-matching-premises-propagates-invoke-model-errors` — Exceptions from `invoke_model` (network, timeout, auth) are not caught within the function and must be handled by the caller.
- `find-matching-premises-has-no-persistence-side-effects` — The function performs no database mutations, file I/O, or global state changes; its only side effect is the `invoke_model` network call.
