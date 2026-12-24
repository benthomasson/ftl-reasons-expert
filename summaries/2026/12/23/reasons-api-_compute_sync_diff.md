---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Function: _compute_sync_diff in reasons/api.py

# `_compute_sync_diff`

A private (underscore-prefixed) helper for `sync_status`. It answers the question: *"Is my live `reasons.db` in sync with a `network.json` file on disk, and if not, exactly how do they differ?"* It takes two node mappings — one exported from the database, one parsed from a JSON file — and produces a structured, deterministic three-way diff.

## 1. Purpose

`sync_status` (its only caller) loads a `network.json` from disk, exports the current DB via `export_network`, and needs to categorize drift before reporting to the user. `_compute_sync_diff` is the pure comparison core, deliberately decoupled from all I/O and from RMS domain objects (`Network`, `Node`, `Storage`). Because it operates on plain dicts, it works identically whether `sync_status` got its DB side from SQLite or the PostgreSQL backend.

The three drift categories it produces map directly onto the sync report:
- nodes only in the DB → locally new ("new_in_db")
- nodes only in the file → deleted locally / added remotely ("only_in_file")
- nodes on both sides with differing content → "changed", labeled by the first field that differs

## 2. Contract

**Preconditions (none enforced by the type system):**
- Both arguments are mappings `str → dict`. Node values must support `.get()` and be JSON-serializable (the "other" branch calls `json.dumps` on whole node dicts).
- Both sides use the same node-record shape — the one `export_network` produces: `text`, `truth_value`, `metadata`, `justifications`, `source`, `tags`, `sources`, timestamps, hashes, etc.

**Postconditions:**
- Returns a 3-tuple of lists. Every ID in the symmetric difference of the key sets lands in exactly one of the first two lists. An ID present in both appears in `changed` **at most once**, and only if the node dicts differ.
- All three lists are in ascending node-ID order (iteration is over `sorted(all_ids)`), so output is deterministic and diff-friendly.

**Invariants:**
- Field priority is fixed: `text` → `truth_value` → `metadata` → `other`. Only the *first* differing field is reported per node.
- No field named "justifications" is checked explicitly — justification drift surfaces as `"other"`.

## 3. Parameters

- **`db_nodes`**: `dict[str, dict]` — nodes from the live database, i.e. `export_network(...)["nodes"]`. Produced by `sync_status`, which guards with `.get("nodes", {})`.
- **`disk_nodes`**: `dict[str, dict]` — nodes parsed from the `network.json` file (`json.loads(Path(...).read_text(...))["nodes"]`).

**Edge cases and implicit assumptions:**
- Empty dicts → all outputs empty; `in_sync` would be `True`.
- Missing keys on a node are treated as `None` by `.get`, so *missing on both sides* compares equal. A key missing on one side but present (with any non-`None` value) on the other counts as a difference.
- Passing a non-dict as either argument, or a non-dict node value, raises `AttributeError` on `.keys()`/`.get()` — there is no validation.
- Since `db_nodes` comes from `export_network` and `disk_nodes` from parsed JSON, JSON-serializability holds in practice; it is not checked.

## 4. Return Value

A 3-tuple:

| Element | Type | Meaning |
|---|---|---|
| `only_in_db` | `list[str]`, sorted | IDs present only in the database |
| `only_in_file` | `list[str]`, sorted | IDs present only in the file |
| `changed` | `list[tuple[str, str]]`, sorted | `(node_id, field)` where field ∈ `{"text", "truth_value", "metadata", "other"}` |

Callers must unpack the tuples before JSON serialization — `sync_status` does this, converting each to `{"id": ..., "field": ...}`. An empty triple means "fully in sync" (`in_sync: true` in `sync_status`'s response).

## 5. Algorithm

1. **Union**: `all_ids = set(disk_nodes) | set(db_nodes)` — every node either side knows about.
2. **Sorted iteration** over the union, classifying each ID by membership:
   - in DB only → `only_in_db`
   - in file only → `only_in_file`
   - in both → field-level comparison:
     1. `text` differs → `(nid, "text")`
     2. else `truth_value` differs → `(nid, "truth_value")`
     3. else `metadata` differs → `(nid, "metadata")` (plain dict equality — order-insensitive)
     4. else canonical JSON comparison: `json.dumps(node, sort_keys=True)` on both sides; if the strings differ → `(nid, "other")`
3. Return the three accumulated lists.

Two subtleties worth understanding:

- **The `elif` chain short-circuits.** `json.dumps` is only reached when `text`, `truth_value`, and `metadata` all match, and then runs twice (once per side). A node differing in *both* text and metadata is reported once, as `"text"` only.
- **Why `json.dumps` with `sort_keys=True` instead of `db_node != file_node`?** `sort_keys=True` makes the comparison insensitive to dict key insertion order. More subtly, JSON serialization is *stricter* than Python equality: `True` vs `1` and `1` vs `1.0` are equal under Python dict comparison but serialize to different strings. The catch-all branch therefore catches type-level drift that `!=` would silently accept. It does **not** normalize list order — reordered justifications are flagged as `"other"`.

## 6. Side Effects

None. Pure function: no I/O, no globals, no mutation of the inputs, no database access. The only work beyond comparisons is CPU spent in `json.dumps` (twice per intersection node whose first three fields match). All file/database I/O happens in the caller.

## 7. Error Handling

No explicit raising, catching, or validation. Implicit failure modes:

- `AttributeError` — args aren't dicts, or a node value isn't dict-like.
- `TypeError` — a node value contains non-JSON-serializable data (impossible with export/JSON-sourced inputs) or non-comparable mixed key types during `sorted()`.
- `json.JSONDecodeError` and file errors occur *before* this function, in `sync_status`.

Defensive defaults (`disk_data.get("nodes", {})`) are the caller's job. Garbage in → exception out.

## 8. Usage Patterns

Exactly one call site, in `sync_status`:

```python
disk_nodes = json.loads(Path(network_file).read_text(encoding="utf-8")).get("nodes", {})
db_nodes = export_network(db_path=db_path, ...).get("nodes", {})
only_in_db, only_in_file, changed = _compute_sync_diff(db_nodes, disk_nodes)
```

Caller obligations:
- Supply export-shaped dicts on both sides (a file produced by a different schema or a `visible_to`-filtered export will show spurious `only_in_db`/`only_in_file` entries).
- Interpret the labeling: `sync_status` presents DB-only nodes as `"new_in_db"`, treating the DB as the authoritative side.
- Convert tuples to dicts before returning JSON.

## 9. Dependencies

- **`json`** (stdlib, module-level import) — the only dependency, used in the "other" branch.
- No imports from the RMS package itself. This is the key design decision: the diff works on plain JSON-shaped dicts, so it's backend-agnostic and trivially testable.

## Topics to Explore

- [function] `reasons/api.py:sync_status` — The only caller; shows how the diff becomes the API response and how both sides are loaded (including the PostgreSQL dispatch path).
- [function] `reasons/api.py:merge_networks` — A richer diff that reports *all* differing fields per node (including a named `justifications` check) and supports resolution strategies; compare its conflict detection to this function's single-field labeling.
- [function] `reasons/api.py:export_network` — Defines the node-record shape both inputs must share; note the `_`-prefixed metadata filtering and tags/sources injection that affect what `"other"` comparisons see.
- [file] `tests/test_api.py` — Tests covering `sync_status` and the diff behavior.
- [general] `json-canonical-equality` — How `sort_keys=True` creates a canonical form, and where JSON-string equality diverges from Python equality (`True` vs `1`, `1` vs `1.0`).

## Beliefs

- `compute-sync-diff-is-a-pure-function` — It performs no I/O, mutates no inputs, touches no globals, and depends only on the stdlib `json` module.
- `compute-sync-diff-reports-first-differing-field-only` — The `elif` chain guarantees each changed node appears once, labeled with the highest-priority differing field (`text` > `truth_value` > `metadata` > `other`).
- `compute-sync-diff-requires-json-serializable-nodes` — The `"other"` fallback serializes entire node dicts with `json.dumps`, so non-serializable values would raise `TypeError`.
- `compute-sync-diff-produces-sorted-outputs` — Because iteration is over `sorted(all_ids)`, all three returned lists are in ascending node-ID order.
- `justification-drift-classified-as-other` — Differences in justifications, sources, tags, or timestamps have no named check and always surface under the `"other"` label, unlike `merge_networks` which detects `justifications` explicitly.
