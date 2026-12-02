---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Covers the normalized fields created by `parse_update_proposals`, especially `action`, `failure_mode`, and `basis`.

# Normalized fields produced by `parse_update_proposals`

## Where it lives

`parse_update_proposals` is defined at `reasons/propose_update.py:164`. It is called from `propose_updates` (`reasons/propose_update.py:324`) and directly from the tests in `tests/test_propose_update.py`. Its job is to take a raw LLM string (which may contain prose, fenced code, or trailing chatter) and return a list of **uniformly-shaped proposal dicts**.

## The output shape

For each accepted item, the function returns a dict with exactly seven keys (see `reasons/propose_update.py` around lines 196–202):

```python
{
    "id":            item["id"],                       # passed through
    "action":        "update" | "retract",             # normalized
    "proposed_text": <anything or None>,               # raw passthrough
    "failure_mode":  <one of FAILURE_MODES> or "",     # normalized
    "basis":         <one of BASES> or "prior-knowledge",  # normalized
    "evidence":      <str>,                            # default ""
    "comment":       <str>,                            # default ""
}
```

Nothing else from the model's JSON survives — extra keys are silently dropped, and downstream code (e.g. `format_proposal_markdown`, `reasons/api.py`) can rely on these keys always being present.

## Field-by-field normalization

### `action`

```python
action = item.get("action", "update")
if action not in ("update", "retract"):
    action = "update"
```

- Valid values: exactly `"update"` or `"retract"`.
- Missing value → `"update"`.
- Anything else (e.g. `"invalid"`, `"delete"`, `"UPDATE"` with wrong casing) → coerced to `"update"`.
- Test pin: `TestParseUpdateProposals.test_invalid_action_defaults` (`tests/test_propose_update.py`, around line ~209–215) asserts `results[0]["action"] == "update"` for input `"action": "invalid"`.

The fallback direction is deliberate: an unrecognized action is treated as an in-place edit rather than a delete, because retractions are destructive. Note this means an item with `"action": "invalid"` and `"proposed_text": None` will end up with `action == "update"` but a `None` proposed text — the parser does not repair that inconsistency (see `format_proposal_markdown` at line ~215, which only renders proposed text when `action == "UPDATE" and proposal.get("proposed_text")`).

### `failure_mode`

```python
failure_mode = item.get("failure_mode", "")
if failure_mode not in FAILURE_MODES:
    failure_mode = ""
```

- Taxonomy is defined at the top of `reasons/propose_update.py`:
  ```python
  FAILURE_MODES = {
      "smuggled-premise",
      "unsupported-superlative",
      "false-causal-link",
      "domain-conflation",
      "contradicted-by-source",
      "stale",
  }
  ```
- Missing value → `""`.
- Any value outside the set (including typos, cased variants, or an entirely fabricated mode like `"made-up-mode"`) → `""`.
- Test pin: `test_invalid_failure_mode_defaults` asserts `results[0]["failure_mode"] == ""`.

This is the only normalized field whose fallback is the empty string rather than a meaningful default. That makes sense semantically: `"update"` and `"prior-knowledge"` are real answers, but there is no generic "failure mode" that can be assumed when the model didn't pick a valid one. The empty string also mirrors the storage schema default (`reasons/storage.py:103`, `failure_mode TEXT DEFAULT ''`), so parsed proposals and persisted rows agree.

### `basis`

```python
basis = item.get("basis", "prior-knowledge")
if basis not in BASES:
    basis = "prior-knowledge"
```

- Taxonomy is defined just below `FAILURE_MODES`:
  ```python
  BASES = {
      "source-divergence",
      "detected-contradiction",
      "prior-knowledge",
  }
  ```
- Missing value → `"prior-knowledge"` (from `.get`).
- Any value outside the set → `"prior-knowledge"`.
- Test pin: `test_invalid_basis_defaults` asserts `"invalid-basis"` becomes `"prior-knowledge"`.

The default matches both the taxonomy's "own assessment / needs scrutiny" category and the storage default (`reasons/storage.py:104`, `basis TEXT DEFAULT 'prior-knowledge'`). Unlike `failure_mode`, an invalid basis is not dropped — it is downgraded to the most conservative, most scrutinized basis. `reasons/api.py` also uses `basis = p.get("basis", "prior-knowledge")` (line 4991), so parser and persistence layers are consistent.

## Other fields (and what is *not* normalized)

- `id` — the **only required field**. Any item that is not a dict, or that lacks an `"id"` key, is dropped entirely (`if not isinstance(item, dict) or "id" not in item: continue`). Test pin: `test_skips_items_without_id`. The `id` value itself is passed through unvalidated (an int or None would survive parsing).
- `proposed_text` — retrieved with `item.get("proposed_text")` with **no default**, so missing gives `None`. This is what retract proposals rely on: `test_retract_proposal` asserts `results[0]["proposed_text"] is None`.
- `evidence` and `comment` — default to `""` via `.get(key, "")`.
- Extra keys — discarded. The model cannot smuggle through additional fields.

## Parsing strategy (context for normalization)

The docstring says: *"Uses `json.JSONDecoder.raw_decode` at each `'['` position to handle prose around the JSON array."* Consequences:

- Prose before/after the JSON works (`test_prose_around_json`).
- An empty array `[]` produces `results == []`, but the loop does **not** return early — it keeps scanning subsequent `[` positions. Eventually returns `[]` (`test_empty_array`).
- If a `[` decodes to something whose items are all filtered out (e.g. non-dicts), the function keeps looking for another `[` rather than returning.
- Malformed JSON with no valid array returns `[]` (`test_malformed_json`).
- The first successful decode that yields at least one normalized proposal wins — later candidate arrays are ignored.

## Downstream consumers that depend on this normalization

- `format_proposal_markdown` (`reasons/propose_update.py:~200`) reads `proposal["action"]`, `proposal.get("failure_mode", "unknown")` (line 222), and `proposal.get("basis", "unknown")` (line 223) to render the markdown review, and uses `failure_mode` when constructing the suggested `reasons retract ...` command (line 259).
- `reasons/api.py:4990–5019` reads `failure_mode` and `basis` off each proposal dict before persisting it.
- `reasons/api.py:5691–5696` and `reasons/api.py:5776–5781` write `action`, `failure_mode`, `basis`, etc. into the proposal table, whose DDL defaults (`reasons/storage.py:103–104`) match the parser fallbacks.

## Edge cases worth calling out

1. **Asymmetric fallbacks.** `action` defaults to `"update"`, `basis` defaults to `"prior-knowledge"` (meaningful), but `failure_mode` defaults to `""` (unknown). Only the silent-empty case for `failure_mode` signals "the model didn't classify this"; the other two just get the most likely value.
2. **Coercion can create inconsistency.** `"action": "invalid"` with `"proposed_text": null` becomes a valid update proposal with `None` text. The parser does not attempt a second-pass repair.
3. **`id` uniqueness is not enforced.** Two items with the same `id` both survive; downstream (`propose_updates` at line 324) just concatenates across batches, so duplicates can only be caught elsewhere.

## Topics to Explore

- [function] `reasons/propose_update.py:format_proposal_markdown` — Shows how `action`, `failure_mode`, and `basis` are rendered and how `failure_mode` is embedded in the suggested `reasons retract` command (lines 222–223, 259).
- [file] `reasons/api.py` — Reads normalized fields at lines 4990–5019 and writes them to the proposals table at 5691–5781.
- [file] `reasons/storage.py` — DDL defaults for `failure_mode` (`''`) and `basis` (`'prior-knowledge'`) that mirror the parser's fallbacks.
- [function] `reasons/propose_update.py:propose_updates` — Batching loop calling `parse_update_proposals` at line 324; shows how per-batch results are concatenated.
- [file] `tests/test_propose_update.py` — `TestParseUpdateProposals` is the executable spec for every normalization rule described above.

## Beliefs

- `parse-update-proposals-produces-normalized-dicts` — Every accepted item is returned with exactly the seven keys `id`, `action`, `proposed_text`, `failure_mode`, `basis`, `evidence`, `comment`; extra model-supplied keys are dropped.
- `parse-update-proposals-requires-id` — Non-dict items and dicts without an `"id"` key are skipped entirely, making `id` the only required field.
- `invalid-action-coerces-to-update` — Any `action` value outside `{"update", "retract"}` (including missing) is normalized to `"update"`, never `"retract"`.
- `invalid-failure-mode-normalizes-to-empty-string` — Any `failure_mode` outside the six-value `FAILURE_MODES` set is replaced with `""`, consistent with the `TEXT DEFAULT ''` column in `reasons/storage.py`.
- `invalid-basis-normalizes-to-prior-knowledge` — Any `basis` outside the three-value `BASES` set is replaced with `"prior-knowledge"`, matching both the storage default and `reasons/api.py:4991`.
