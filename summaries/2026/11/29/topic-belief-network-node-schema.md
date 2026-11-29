---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: The actual shape of the `detail` dicts (`truth_value`, `justifications`, `dependents`, `supporting_justification`) as produced upstream.

# Shape of the `detail` dicts

## What the observations confirm

The `detail` dicts (`node_detail`, `node_data`, and plain `detail`) are **plain Python dicts** that flow through the report/derivation pipeline. Their shape can be pieced together from consumers:

### `truth_value`
- Type: **`str`**, one of `"IN"` or `"OUT"`.
- Evidence:
  - `reasons/report_belief.py:44` and `:191` — `node_detail.get("truth_value", "UNKNOWN")` (fallback is `"UNKNOWN"`).
  - `reasons/report_belief.py:74` and `:160` — marker is `"+"` when `tv == "IN"`, `"-"` otherwise.
  - Test fixtures in `tests/test_report_belief.py:29,48,81,101,118` construct `node_detail = {"text": ..., "truth_value": "IN" | "OUT"}`.
- Not a bool, not an enum — a literal string.

### `supporting_justification`
- Type: **`int | None`**. It is an **index into the `justifications` list**, not the justification itself.
- Evidence:
  - `reasons/__init__.py:37` — `supporting_justification: int | None = None  # index into justifications list`
  - `reasons/storage.py:22` — `supporting_justification INTEGER DEFAULT NULL` (persisted column)
  - `reasons/merkle.py:28-31` — guarded by `if not node.justifications or node.supporting_justification is None:` then indexed as `node.justifications[node.supporting_justification]`.
  - `reasons/network.py:971` sets it to an index `i`; `:973` sets it to `None`.
- Serialized into API dicts at `reasons/api.py:965`, `:1920`, `:3865`.
- Consumed via `.get("supporting_justification")` in `reasons/build_wiki.py:109,200` and `reasons/derive.py:126`, and via `.get()` at `reasons/api.py:4030,4096` during import.

### `justifications`
- Not directly shown in the observations, but strongly inferable:
  - `reasons/merkle.py:31` confirms it is **indexable** (`node.justifications[i]`).
  - `reasons/api.py:add_node` (around lines 200+) constructs the underlying objects with `Justification(type="SL"|"CP", antecedents=[...], outlist=[...], label=...)`.
  - So in the `detail` dict it is almost certainly a **list of dicts**, each with keys `type`, `antecedents` (list of str), `outlist` (list of str), and `label` (str).
- Not verifiable from the supplied snippets alone — no snippet shows the dict-serialization of the list.

### `dependents`
- **Cannot confirm from the observations.**
  - `find_dependents_construction` returned **0 matches**.
  - The only related field seen is `dependent_count` (an **int**) inside `blocker_details` and `retracted_premises` in `reasons/report_gated.py:62-63, 108`.
  - `reasons/api.py:retract_node` returns `went_out` / `went_in` (lists of node IDs) but no field literally called `dependents`.
- Most likely `dependents` is a list of node IDs, but the shape (list[`str`] vs list[`dict`]) cannot be established from the observations.

## Gotchas worth flagging to a colleague

1. **`supporting_justification` is not a justification object.** It is a positional index into `justifications`. If the `justifications` list is reordered or shrinks, this index must be re-validated (`reasons/network.py:685` explicitly nulls it when invalid).
2. **`truth_value` is a string, not a boolean or enum.** Any code comparing to `True`/`False` is a bug. Fallback `"UNKNOWN"` appears in reports (`reasons/report_belief.py`, `reasons/report_gated.py`) even though the storage column appears to only hold assigned values.
3. **Missing-node case:** `reasons/api.py:report_belief` raises `KeyError` for a nonexistent node (per `tests/test_report_belief.py:180-186`), so `detail` is only produced after a successful lookup.

## What is missing from the observations

- The **actual dict-construction site** (`find_detail_dict_construction` returned 0 matches). The three `"supporting_justification": ...` assignments in `reasons/api.py` (lines 965, 1920, 3865) are the nearest we have, but their enclosing function bodies and full key lists were not captured.
- The serialization of the `Justification` objects into the `justifications` list — we only see the in-memory class construction in `reasons/api.py:add_node`, not the dict serialization.
- Any code producing or consuming a field literally named `dependents`. `find_dependents_construction` returned 0 matches; the only proxy is `dependent_count`.

To close these gaps, inspect the full context around `reasons/api.py:965`, `:1920`, and `:3865`, plus the definition of `Justification` in `reasons/__init__.py` and any `.to_dict()` serialization on it.

## Topics to Explore

- [file] `reasons/api.py` — Inspect lines 940–990, 1900–1940, and 3840–3880 to see the full key set of the exported `detail` dict (including `justifications` and any `dependents` field).
- [function] `reasons/__init__.py:Justification` — Reveals the canonical fields (`type`, `antecedents`, `outlist`, `label`) and any `to_dict` used to serialize into `justifications`.
- [file] `reasons/merkle.py` — Shows the hash/merkle logic that consumes `justifications` and `supporting_justification`, clarifying the indexing contract.
- [function] `reasons/api.py:report_belief` — The consumer that turns `node_detail` into a report; useful to verify every dict key relied on at runtime.
- [general] `dependents-shape` — Search the codebase for any `"dependents"` key construction (the earlier pattern search was too narrow) to determine whether it is `list[str]` or `list[dict]`.

## Beliefs

- `supporting-justification-is-an-index` — `supporting_justification` is an `int | None` index into `justifications`, not a justification object (see `reasons/__init__.py:37`, `reasons/merkle.py:28-31`).
- `truth-value-is-a-string` — `truth_value` is the string `"IN"` or `"OUT"` (with consumer fallback `"UNKNOWN"`), never a bool.
- `supporting-justification-is-persisted-as-integer` — The storage layer persists `supporting_justification` as `INTEGER DEFAULT NULL` (`reasons/storage.py:22, 235, 417`).
- `detail-dicts-are-plain-python-dicts` — All consumers access `node_detail`, `node_data`, and `detail` via `.get(...)`, confirming they are ordinary `dict` objects.
- `dependents-field-shape-is-undetermined` — No construction or consumer of a `dependents` key appears in the observations; only `dependent_count` (an `int`) is confirmed.
