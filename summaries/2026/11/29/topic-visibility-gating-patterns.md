---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Catalog whether each public API either **raises** `PermissionError` (point lookups) or **filters silently** (bulk views/exports), since that behavioral distinction is a caller-facing contract.

# Permission handling: raise vs. filter

## The two-tier contract

The public API in `reasons/api.py` implements a deliberate split:

- **Point lookups raise `PermissionError`** — asking for a specific, forbidden node is an error.
- **Bulk views and exports filter silently** — asking for "everything I can see" simply omits forbidden items.

The shared predicate is `_is_visible(node, visible_to)` at `reasons/api.py` (top of the returned snippet, around line 27):

```python
def _is_visible(node, visible_to: list[str]) -> bool:
    tags = node.metadata.get("access_tags", [])
    if not tags:
        return True
    visible_set = set(visible_to)
    return all(t in visible_set for t in tags)
```

Two callers use the same predicate differently: point lookups raise when it returns `False`; bulk views skip the node.

## Point lookups — raise `PermissionError`

Four public helpers raise, documented via docstring + `raise` at:

| Function | Docstring | Raise |
|---|---|---|
| `show_node` | `api.py:947` | `api.py:958` |
| `explain_node` | `api.py:1109` | `api.py:1119` |
| (trace / assumptions helper) | `api.py:1131` | `api.py:1142` |
| `trace_access_tags` | `api.py:1157` | `api.py:1166` |

The docstring text is consistent: *"Raises PermissionError if node's access_tags are not a subset of visible_to."* — this is the caller-facing contract in prose.

Backend parity: `reasons/pg.py:697` raises `PermissionError(f"Access denied for node '{node_id}'")` and `reasons/pg.py:2158` raises another, so the PostgreSQL backend mirrors the SQLite behavior for point lookups.

Contract tests in `tests/test_access_tags.py` lock this in:
- `test_show_node_raises_on_forbidden` (line 169)
- `test_explain_raises_on_forbidden` (line 220)
- `test_explain_inherits_restriction_from_antecedent` (line 233) — proves derived nodes inherit parent tags, so `explain` on a derived node also raises when the parent is forbidden
- `test_trace_raises_on_forbidden` (line 246)
- `test_api_trace_access_tags_raises_on_forbidden` (line 349)

The CLI converts these into user-facing errors at `reasons/cli.py:538, 661, 763, 833, 851` (`except PermissionError as e:`), rather than letting the exception escape.

## Bulk views and exports — filter silently

These functions accept `visible_to` and simply omit forbidden nodes:

| Function | Test |
|---|---|
| `list_nodes` | `test_list_nodes_filters_by_access` |
| `search` | `test_search_respects_visible_to`, `test_search_neighbors_filtered` |
| `lookup` | `test_lookup_respects_visible_to` |
| `get_status` | `test_status_respects_visible_to` |
| `export_network` | `test_export_network_respects_visible_to` |
| `export_markdown` | `test_export_markdown_respects_visible_to` |
| `compact` | `test_compact_respects_visible_to` |

Notably, `export_network` filters **transitively**: `test_export_network_filters_nogoods` shows that a nogood referencing a forbidden node is dropped entirely, not just hidden from the node map.

The mechanism that turns "raise-y" point helpers into silent filters inside bulk operations appears to be four `except (KeyError, PermissionError):` blocks at `reasons/api.py:3668, 4144, 4193, 4264`. These are outside the 600-line snippet returned but fall in the range where `search`, `lookup`, and export helpers live (the file is 6316 lines). The pattern: bulk views walk neighbors and call per-node helpers inside a try/except, treating both "missing" and "forbidden" identically — skip.

## Semantics of `visible_to`

Three regimes are tested:

1. **`visible_to=None`** (default) — no filtering at all (`test_list_nodes_visible_to_none_shows_all`).
2. **`visible_to=[...]`** — filter to nodes whose `access_tags` are a subset of the list.
3. **Untagged nodes** are always visible regardless (`test_list_nodes_untagged_always_visible`, `_is_visible` early-returns `True`).

Subset semantics matter: a node tagged `["finance", "hr"]` is invisible to `visible_to=["finance"]` but visible to `visible_to=["finance", "hr"]` (`test_list_nodes_multi_tag_requires_all`).

## Orthogonal behavior: hiding `OUT` nodes

`tests/test_hide_out.py` shows a *second*, unrelated silent filter in the same bulk API surface:

- `search`, `lookup`, `compact` exclude retracted (`OUT`) nodes by default; `include_out=True` re-includes them.
- `search`'s depth-expansion routine also skips `OUT` neighbors (`test_out_neighbors_not_expanded`).

This means a bulk caller sees **two** silent filters stacked (access + truth-value); point lookups have no `include_out` analog because they should return the node with its actual `truth_value` field.

## What's missing

The returned `api.py` content stops at line 600 of 6316, so the actual bodies of `search`, `lookup`, `list_nodes`, `export_network`, `export_markdown`, `compact`, and `get_status` — and thus the exact filter loops — are not visible. The `matches: []` for the "access_filter_terms" pattern is a false negative (the grep evidently did not reach those regions or was applied to a different scope). Confirming exact line numbers of each `visible_to` filter loop would require the sections around lines 3600–4300.

## Topics to Explore

- [file] `reasons/api.py` — Full 6316 lines needed to catalog every public signature that accepts `visible_to` and confirm exact filter-loop lines
- [function] `reasons/api.py:list_nodes` — The canonical bulk-view filter; simplest example of silent-filter pattern
- [function] `reasons/pg.py:PgApi` — Backend parity: confirm PG point lookups raise and PG bulk views filter
- [file] `tests/test_access_tags.py` — The de facto behavioral contract; any signature change should keep this green
- [general] `visible-to-semantics` — None vs. `[]` vs. list behavior, subset semantics, untagged passthrough — underspecified in docstrings

## Beliefs

- `point-lookups-raise-permission-error` — `show_node`, `explain_node`, and `trace_access_tags` raise `PermissionError` when a node's `access_tags` are not a subset of `visible_to`
- `bulk-views-filter-silently` — `list_nodes`, `search`, `lookup`, `get_status`, `compact`, `export_network`, `export_markdown` omit forbidden nodes rather than raising
- `bulk-views-implement-silent-filter-via-permission-error-catch` — Bulk views use `except (KeyError, PermissionError)` at `api.py:3668, 4144, 4193, 4264` to convert per-node raises into skips
- `visible-to-none-disables-filtering` — `visible_to=None` (the default) disables access filtering entirely; filtering only engages when a list is provided
- `derived-nodes-inherit-access-tags` — Tag inheritance through justifications means `explain_node` on a derived node raises if any antecedent tag is missing from `visible_to` (tested at `test_access_tags.py:233`)
- `export-network-filters-transitively` — `export_network` drops nogoods and edges that reference filtered nodes, not just the nodes themselves
- `bulk-views-hide-out-nodes-by-default` — `search`, `lookup`, and `compact` exclude `OUT` nodes unless `include_out=True`; this filter is orthogonal to `visible_to`
