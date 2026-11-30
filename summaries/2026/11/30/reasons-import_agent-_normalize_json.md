---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Function: _normalize_json in reasons/import_agent.py

## Purpose

`_normalize_json` is one of two **format normalizers** in `reasons/import_agent.py` (the sibling is `_normalize_markdown`). Its job is to translate an *exported JSON snapshot* of another agent's belief network into a **uniform "claim" representation** — a list of plain dicts with a fixed schema — so the shared import/sync machinery (`_import_claims`, `_sync_claims`, `_topo_sort_claims`, `_build_justifications`) can process markdown and JSON sources identically.

It exists specifically to support `import_agent_json` and `sync_agent_json`. Unlike markdown, JSON exports preserve full non-monotonic structure (justifications, antecedents, outlists), so the normalizer must faithfully carry that structure across, only doing the minimal filtering (outlist members that fall outside the selected node set) needed before the shared logic prefixes everything with the agent namespace.

## Contract

### Preconditions

- `data` is a dict-like object. If it is `None` or another non-dict type, `.get` will raise `AttributeError`.
- `data.get("nodes", {})` is expected to be a **dict** mapping node ID → node dict. A list or other type will raise `AttributeError` at `.items()`.
- Each node value is a dict-like supporting `.get`. Keys that may be present:
  - `truth_value` (any string; only `"OUT"` / `"IN"` are meaningful here), `text`, `source`, `source_url`, `source_hash`, `date`
  - `metadata` — must be a dict or absent. `metadata: null` will raise `TypeError` via `dict(None)`.
  - `justifications` — must be a list (or absent). `null` will raise `TypeError` when iterated.
- Each justification is a dict-like; `antecedents` and `outlist` must be lists (or absent). `null` for either will raise `TypeError`.

None of these are enforced by the type system — they are runtime assumptions of the code.

### Postconditions

Returns a list of claim dicts, each having exactly these keys:

```
id, text, is_out, source, source_url, source_hash, date, metadata, raw_justifications
```

- All string fields default to `""` when absent.
- `is_out` is `True` **iff** the source node's `truth_value == "OUT"` (no handling of `STALE`).
- `raw_justifications` is a list of `{type, antecedents, outlist, label}` dicts. It is preserved even for `OUT` nodes — this differs from `_normalize_markdown`, which empties it for `OUT` nodes.
- `outlist` entries are guaranteed to reference IDs present in the returned claim set (post-filter).
- `antecedents` are **not** filtered — they can reference IDs absent from the returned claim set.
- IDs are returned **unprefixed**; namespacing happens later in `_build_justifications` / `_import_claims`.

### Invariants

- Pure function: no mutation of `data`. Copies are shallow but sufficient (`list(...)` for lists, `dict(...)` for metadata — nested objects are shared).
- Deterministic given the same input.
- Does not perform I/O, logging, or state changes.

## Parameters

| Param | Type | Meaning | Edge cases |
|---|---|---|---|
| `data` | dict-like | Full JSON export. Only the `"nodes"` key is consumed by this function. | Absent `"nodes"` → empty list returned. `None` → `AttributeError`. Non-dict `"nodes"` → `AttributeError` at `.items()`. |
| `only_in` | bool, default `False` | If `True`, drop any node whose `truth_value` is not exactly `"IN"`. | Nodes with missing / `None` / `STALE` truth values are **excluded** when `only_in=True`. |

## Return Value

Always a `list` of claim dicts. Empty list when:
- `data` has no `"nodes"` key, or
- `"nodes"` is empty, or
- `only_in=True` and no node has `truth_value == "IN"`.

The caller must tolerate:
- `source_url` being present (JSON path) or absent (markdown path). All downstream consumers use `.get("source_url", "")`, so the required shape is a *superset*.
- `raw_justifications` being empty even for an `OUT` node (source node simply had no justifications).

## Algorithm

1. `nodes = data.get("nodes", {})` — pull the node map, defaulting to empty.
2. If `only_in`: rebuild `nodes` to keep only entries where `v.get("truth_value") == "IN"`.
3. `node_ids = set(nodes.keys())` — the *filtered* ID set, used only to gate `outlist` entries.
4. For each `(nid, ndata)`:
   a. `is_out = ndata.get("truth_value") == "OUT"`.
   b. `meta = dict(ndata.get("metadata", {}))` — shallow copy so callers can mutate metadata without mutating `data`.
   c. Iterate `ndata.get("justifications", [])`, appending for each:
      - `type` defaulting to `"SL"`
      - `antecedents` as a fresh list copy (**unfiltered**)
      - `outlist` filtered to consistent IDs (`[o for o in ... if o in node_ids]`)
      - `label` passed through (may be `None`)
   d. Append a claim dict with defaults for `text`, `source`, `source_url`, `source_hash`, `date`.
5. Return the list.

Note the **asymmetry**: `outlist` is filtered by `node_ids`, but `antecedents` are not. Consequences:
- With `only_in=True`, an IN node that depended on an OUT node retains the OUT node's ID in `antecedents`. `_build_justifications` will later prefix it to `agent:out-id`, which may be a dangling reference if that node was not previously imported.
- This differs from `_normalize_markdown`, which filters both antecedents and outlist against `claim_ids`.

Also note that JSON `OUT` nodes retain `raw_justifications`. Two downstream effects:
- In `_import_claims` / `_sync_claims`, the `elif claim["is_out"]:` branch is taken (uses `_retracted` metadata + truth_value="OUT") rather than the `retract_after` branch. This is what enables resurrection on a later `IN` sync — a behavior the module docstring explicitly calls out for JSON imports.
- Bare `OUT` nodes (no justifications in source) fall through to the `retract_after` path, same as markdown.

## Side Effects

None. Pure transformation. No mutation of `data`, no I/O, no imports needed beyond builtins (the surrounding module imports `Path`, `Justification`, `Nogood`, `parse_beliefs`, `parse_nogoods`, `Network`, but none are used by this function).

## Error Handling

No explicit error handling — it propagates:

- `AttributeError` if `data` is not dict-like, if `"nodes"` is not dict-like, or if a node is not dict-like.
- `TypeError` if `metadata` is `None` (`dict(None)`), or if `justifications` / `antecedents` / `outlist` are `None` instead of lists.
- `TypeError` if any `antecedents`/`outlist` element is unhashable when checked against `node_ids` (e.g., a list). These are latent bugs — the function assumes JSON was produced by a well-behaved exporter.

There is no validation of node IDs, `truth_value` values, or required fields. Malformed-but-typed input silently yields empty-default claims.

## Usage Patterns

Only called from two public functions in the same module:

```python
# import_agent_json
claims = _normalize_json(data, only_in)
nogoods = _normalize_nogoods_json(data)
return _import_claims(network, agent_name, claims, source_path, nogoods)

# sync_agent_json
claims = _normalize_json(data, only_in)
nogoods = _normalize_nogoods_json(data)
return _sync_claims(network, agent_name, claims, source_path, nogoods)
```

Caller obligations:
- The `data` dict must actually be a JSON export (with `nodes` and optionally `nogoods`) — no help from this function.
- Downstream code assumes all returned claims have the keys listed above; `source_url` is optional (use `.get`).
- When `only_in=True`, the caller accepts that `OUT` nodes are dropped and that some retained antecedents may reference dropped nodes. If the network previously imported those OUT nodes, the prefixed antecedent still resolves; otherwise it dangles.

## Dependencies

- **Builtins only** — `dict`, `list`, `set`, `.get`, comprehension.
- Relies on the surrounding contract of `_build_justifications`, `_topo_sort_claims`, `_import_claims`, and `_sync_claims` for downstream semantics.
- Implicitly parallel to `_normalize_markdown`; any change to claim-schema keys here must stay compatible with that sibling.
- Implicitly paired with `_normalize_nogoods_json` for a full JSON import.

## Topics to Explore

- [function] `reasons/import_agent.py:_normalize_markdown` — Compare the OUT-node justification stripping and antecedent filtering to see why JSON and markdown imports reach different downstream branches.
- [function] `reasons/import_agent.py:_build_justifications` — Shows how unprefixed IDs from `raw_justifications` become namespaced `Justification` objects, including behavior with dangling antecedents.
- [function] `reasons/import_agent.py:_import_claims` — The consumer of these claims; the `is_out and not raw_justifications` vs `is_out and raw_justifications` split is where the JSON/markdown distinction actually matters.
- [function] `reasons/network.py:recompute_all` — How `_retracted`, truth values, and outlists are propagated, which explains why preserving justifications on OUT nodes enables resurrection.
- [file] `tests/test_import_agent.py` — Confirms intended behaviors (e.g., whether antecedent non-filtering is a tested invariant or an untested assumption).

## Beliefs

- `normalize-json-preserves-out-justifications` — `_normalize_json` copies `raw_justifications` for `OUT` nodes, whereas `_normalize_markdown` produces empty `raw_justifications` for any non-IN node.
- `normalize-json-outlist-is-filtered-by-node-ids` — `outlist` entries are filtered against the (possibly `only_in`-filtered) `node_ids` set; `antecedents` are not filtered.
- `normalize-json-is-out-is-out-only` — `is_out` is `True` only when `truth_value == "OUT"`; values like `STALE` or a missing field are treated as `IN` for this flag.
- `normalize-json-is-pure` — The function has no side effects and does not mutate its `data` argument; `metadata`, `antecedents`, and `outlist` are shallow-copied.
- `normalize-json-requires-dict-metadata` — A source node with `metadata: null` causes a `TypeError` at `dict(None)`; the function does not guard against non-dict `metadata` or non-list `justifications`.
