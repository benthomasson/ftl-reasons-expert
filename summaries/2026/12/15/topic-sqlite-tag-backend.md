---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Locate the SQLite-only tag operations to see what surface area actually diverges

## Locating the SQLite-only tag surface — what we can and cannot see

### Short answer

The observations **do not actually locate** any SQLite-only tag operations. Every search that would have done that came back empty:

- `sqlite_tag_ops.matches` — `[]` (`total_count: 0`)
- `postgres_tag_ops.matches` — `[]` (`total_count: 0`)
- `sqlite_tag_schema.matches` — `[]` (`total_count: 0`)
- `postgres_tag_schema.matches` — `[]` (`total_count: 0`)

So the divergence between the two dialects is **not identifiable from these results alone**. The rest of the observations tell us *where to look* and *what the contract is*, but not *what SQL actually diverges*.

### Why the zero matches are suspicious

The pattern used was `def .*tag|tag|TAG`. That pattern would trivially match `access_tags`, `visible_to`, `test_tags_persist_through_storage`, and `test_access_tags.py` — and yet `tests/test_access_tags.py` obviously contains many `access_tags` occurrences (e.g. `api.add_node("a", "Premise A", access_tags=["finance"], ...)`).

This strongly suggests the search scope was **not** the actual implementation files, or those files were never indexed. Concretely, the scans appear **not** to have covered:

- `reasons/storage.py` (the real SQLite implementation — see below)
- `reasons/pg.py` (the real Postgres implementation)
- `reasons/api.py` (the public API that plumb `access_tags` and `visible_to`)
- `tests/test_access_tags.py` itself

### What the observations *do* tell us

**1. `reasons_lib/storage.py` and `reasons_lib/pg.py` are pure shims.**

```python
# reasons_lib/storage.py
from reasons.storage import *
# reasons_lib/pg.py
from reasons.pg import *
```

So any *real* SQLite tag SQL lives in `reasons/storage.py`, and any *real* Postgres tag SQL lives in `reasons/pg.py`. Neither file is present in the observations, which is the central gap.

**2. The public tag surface is defined by `tests/test_access_tags.py` (351 lines; 0–260 shown).**

The test file names the exact operations that must exist on both backends. If those tests pass against `db_path` (SQLite) it means the SQLite backend already supports them; the "divergence surface" is therefore the set of operations these tests exercise:

| Operation (from `TestVisibleTo` / `TestInheritance`) | Behavior contract |
|---|---|
| `api.add_node(..., access_tags=[...])` | persists tags into node metadata (test at `test_tags_persist_through_storage`, also `test_premise_does_not_inherit`) |
| `api.show_node(..., visible_to=[...])` | returns node; raises `PermissionError` if tags are not a subset of `visible_to` (`test_show_node_raises_on_forbidden`, `test_show_node_allowed`) |
| `api.list_nodes(visible_to=[...])` | filters; **any-of** visibility input must be a **superset** of the node's tags (`test_list_nodes_multi_tag_requires_all`); untagged nodes are always visible (`test_list_nodes_untagged_always_visible`) |
| `api.lookup(q, visible_to=[...])` | filters matches (`test_lookup_respects_visible_to`) |
| `api.search(q, visible_to=[...])` | filters matches AND removes forbidden neighbors (`test_search_neighbors_filtered`) |
| `api.get_status(visible_to=[...])` | filtered list plus a `total` that matches the filtered count (`test_status_respects_visible_to`) |
| `api.explain_node(id, visible_to=[...])` | raises `PermissionError` when the derived node inherits restricted tags (`test_explain_inherits_restriction_from_antecedent`) |
| `api.trace_assumptions(id, visible_to=[...])` | raises `PermissionError`; filters premises (`test_trace_filters_premises`) |
| inheritance via `Network.add_justification` | union of parent tags; explicit + inherited merge (`test_derived_inherits_union_of_parents`, `test_add_justification_updates_tags`, `test_add_justification_propagates_tags_to_dependents`) |

**3. This is metadata-driven, not a dedicated tag table.**

The persistence assertion is on `node["metadata"]["access_tags"]` (`test_tags_persist_through_storage`), not on a separate `tags` table. So the SQLite vs Postgres divergence is almost certainly in **how the metadata JSON column is filtered**, e.g.:

- SQLite: `json_extract(metadata, '$.access_tags')` / `json_each(...)` / subquery with `EXISTS`.
- Postgres: `metadata->'access_tags'` / `?|` / `@>` / `jsonb_array_elements_text(...)`.

That is the surface area with a real chance to diverge. But the observations contain **no line numbers or code** from `reasons/storage.py` or `reasons/pg.py` to confirm.

### What is missing (needed to actually locate the SQLite-only ops)

1. **`reasons/storage.py`** — grep for `access_tags`, `json_extract`, `json_each`, `json_type`, `metadata`, `visible_to`, `PermissionError`. This is where SQLite-only SQL is.
2. **`reasons/pg.py`** — grep for `jsonb`, `?|`, `@>`, `jsonb_array_elements_text`, `->`, `visible_to`. This is the Postgres counterpart, so you can diff.
3. **`reasons/api.py`** — the entry points (`add_node`, `show_node`, `list_nodes`, `lookup`, `search`, `get_status`, `explain_node`, `trace_assumptions`) — to see where `visible_to` is converted into a storage call, which is the actual divergence boundary.
4. **The remaining ~91 lines of `tests/test_access_tags.py`** (from line 260 to 351), which are truncated in the observations and likely contain additional tag-related assertions.
5. **Exact search roots** for the four empty scans — to confirm which files were (not) scanned.

## Topics to Explore

- [file] `reasons/storage.py` — Real SQLite backend; search for `access_tags`, `json_extract`, `json_each`, and `visible_to` to find the dialect-specific tag-filter SQL and read the exact lines.
- [file] `reasons/pg.py` — Real Postgres backend; search for `jsonb`, `?|`, `@>`, `jsonb_array_elements_text` to see the counterpart operator set and diff against the SQLite path.
- [function] `reasons/api.py:list_nodes` — The choke point where `visible_to` is translated into a storage call; the divergence surface is the gap between this call and the two backends.
- [file] `tests/test_access_tags.py` — Lines 260–351 were not shown; they likely contain residual tag assertions that pin additional surface area (e.g. edge cases on `visible_to`).
- [general] `metadata-json-column-strategy` — How the `metadata` column is declared and queried per backend (TEXT/JSON in SQLite vs JSONB in Postgres) and whether an abstraction layer exists or the SQL is duplicated.

## Beliefs

- `tag-op-scans-returned-zero-matches` — All four dialect tag scans (ops and schema) returned `total_count: 0`, so the divergent SQL is not identifiable from the observations alone.
- `reasons-lib-storage-is-a-shim` — `reasons_lib/storage.py` contains only `from reasons.storage import *`; the tag logic must live in `reasons/storage.py`.
- `reasons-lib-pg-is-a-shim` — `reasons_lib/pg.py` contains only `from reasons.pg import *`; the tag logic must live in `reasons/pg.py`.
- `access-tags-are-stored-in-node-metadata` — `test_tags_persist_through_storage` asserts `node["metadata"]["access_tags"]` round-trips through `db_path`, so tags are a metadata field, not a dedicated table.
- `visible-to-requires-all-of-the-node-tags` — `test_list_nodes_multi_tag_requires_all` asserts a node tagged `["finance","hr"]` is hidden from `visible_to=["finance"]` and shown for `["finance","hr"]`.
- `untagged-nodes-are-always-visible` — `test_list_nodes_untagged_always_visible` asserts untagged nodes appear even under `visible_to=["anything"]`.
- `explain-and-trace-raise-permissionerror` — `test_explain_raises_on_forbidden` and `test_trace_raises_on_forbidden` assert `PermissionError` when `visible_to` does not cover the node's inherited tags.
