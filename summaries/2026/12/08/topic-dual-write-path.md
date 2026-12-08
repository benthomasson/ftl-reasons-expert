---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Why tags/sources have both a metadata route (via `Network` nodes) and a direct SQLite route, and whether unifying them is a planned refactor.

## Short answer

They are two different access patterns over overlapping data:

- **The `Network`/metadata route** is the **graph-semantic** route. Tags live in `Node.metadata`, sources live in node fields like `source`, `source_url`, `source_hash`, and access tags participate in justification-based inheritance/propagation.
- **The direct SQLite route** is the **query/index** route. `node_tags` and `node_sources` are normalized SQLite tables used for efficient filtering, joining, and RBAC-style visibility checks without loading/rebuilding an in-memory `Network`.
- `Storage.save` is the current reconciliation point between them. It explicitly preserves direct SQLite writes that bypassed the in-memory network.
- **Based on the observations, unifying them is not documented or planned.** There are no relevant `TODO`, `unify`, `refactor`, or deprecation markers in the tag/source code paths. The code actively preserves both routes rather than deprecating one.

## Why the metadata/`Network` route exists

The `Network` route owns behavior that depends on the dependency graph.

In `reasons/network.py`:

- `Network.add_node` accepts `source`, `source_url`, `source_hash`, and `metadata`.
- `_inherit_access_tags` computes a derived node’s `access_tags` by merging tags from all justification antecedents:
  - a derived node inherits the union of its parents’ access tags.
- `_propagate_access_tags` pushes changed tags forward to dependents.
- `trace_access_tags` walks backward through justification chains to audit tag provenance.
- `_entrenchment` uses `node.source` and `node.source_hash` as trust signals when deciding which premises to retract.

This route is tested extensively in `tests/test_access_tags.py`:

- `test_derived_inherits_single_parent_tags`
- `test_derived_inherits_union_of_parents`
- `test_chain_inheritance`
- `test_diamond_inheritance`
- `test_add_justification_propagates_tags_to_dependents`

Those tests depend on `Node.metadata["access_tags"]` being computed by the in-memory graph. SQL tables alone cannot easily implement that inheritance/propagation without reimplementing the TMS traversal logic.

Also note that `reasons/metadata.py` is a separate concern: `build_meta` builds network-level export/storage metadata such as `schema_version`, `project_name`, `node_count`, and `generator`. It does **not** handle node tags or sources.

## Why the direct SQLite route exists

In `reasons/storage.py`, the SQLite schema defines normalized tag/source tables:

- `node_tags(node_id, tag)` with `PRIMARY KEY (node_id, tag)`
- `idx_node_tags_tag ON node_tags(tag)`
- `node_sources(...)` with `source_type`, `source_ref`, `source_url`, `source_hash`, `pinned_sha`, `pinned_lines`, `label`, and `added_at`

This is optimized for SQL-side queries, joins, filtering, and indexed lookup by tag. The visibility tests in `tests/test_access_tags.py` exercise behavior such as:

- `api.list_nodes(visible_to=["finance"], ...)`
- `api.search(..., visible_to=["public"], ...)`
- `api.export_network(visible_to=["public"], ...)`
- `api.compact(visible_to=["public"], ...)`

Those APIs need efficient filtering. Loading the whole dependency graph just to answer “which nodes have tag `finance`?” would be wasteful.

There is also migration logic in `Storage._init_schema` that backfills the normalized tables from the older metadata representation:

- If `node_tags` did not exist, it reads `nodes.metadata_json`, takes `metadata["access_tags"]`, and inserts them as `access:<tag>` rows.
- If `node_sources` did not exist, it reads `nodes.source`, `source_url`, `source_hash`, and related metadata and inserts `node_sources` rows.

That strongly suggests the SQLite tables were added later as an indexed/queryable representation while the `Network` metadata remained the graph-level representation.

## How the two routes are reconciled

The key code is `Storage.save` in `reasons/storage.py`.

The comment is explicit:

> `add_tags()/add_source() write directly to these tables, bypassing the in-memory Network, so we must preserve them.`

So `Storage.save` does this:

1. Snapshot existing `node_tags` and `node_sources` rows into `ext_tags` and `ext_sources`.
2. Delete and rewrite most SQLite state from the in-memory `Network`.
3. Reinsert tags/sources derived from `Network`:
   - `node.metadata["access_tags"]` become `access:<tag>` rows.
   - `node.metadata["tags"]` become raw tag rows.
   - `node.source` and related fields become `node_sources` rows.
4. Restore the snapshot rows for nodes that still exist in the network.

So the current design is not “one source of truth at all times.” It is closer to:

- **`Network` is authoritative for graph semantics and derived access tags.**
- **SQLite `node_tags` / `node_sources` are authoritative for direct SQL-side writes and query performance.**
- **`Storage.save` merges the two.**

That explains the apparent duplication, but it also creates synchronization rules that must be maintained. For example, direct SQLite writes are preserved only for nodes still present in `network.nodes`; if a node is removed from the network, its external tag/source rows are not restored during `save`.

Also, in the observed `Storage.load` path, nodes are rebuilt from the `nodes` table and `metadata_json`; the returned 500 lines do not show any read from `node_tags` or `node_sources` back into `Network`. The remaining tail of `storage.py` is small, but not shown. If direct SQLite tags are expected to participate in graph propagation immediately after load, that would be a gap; otherwise, those tables are primarily for API/query-layer filtering.

## Is unification a planned refactor?

**No evidence in the provided observations.**

The search for `unify|refactor|planned|TODO|FIXME|deprecated|legacy` found:

- unrelated deprecated CLI aliases at `reasons/cli.py:3402` and `reasons/cli.py:4300`
- legacy test fixtures in `tests/test_metadata_extended.py`
- legacy pinning tests in `tests/test_check_stale_pinned_lines.py`

There is no marker in `reasons/network.py`, `reasons/storage.py`, or `reasons/metadata.py` saying the dual route is temporary or scheduled for removal. In fact, `Storage.save` has deliberate snapshot/restore logic to keep the direct SQLite route working.

So the most accurate conclusion is:

> The dual route appears to be an intentional layered design or accumulated integration point, not a documented planned refactor. It may be technical debt, but the observations do not show a roadmap item to unify it.

## What is missing

To answer the “planned refactor” question definitively, you would need:

- the implementations of `add_tags()` and `add_source()` referenced by `Storage.save`
- the full tail of `Storage.load` after the returned 500 lines
- issue tracker entries or design docs discussing tag/source unification
- any future-facing notes in `CHANGELOG.md` or maintainer documentation

## Topics to Explore

- [function] `reasons/storage.py:Storage.save` — The central reconciliation point between in-memory metadata and direct SQLite tag/source writes.
- [function] `reasons/network.py:Network._inherit_access_tags` — Implements access-tag inheritance through justification antecedents.
- [file] `reasons/storage.py` — Check the full `Storage.load` path to see whether `node_tags` and `node_sources` are read back into `Network`.
- [general] `add-tags-add-source-direct-writers` — Locate the `add_tags()`/`add_source()` implementations referenced by `Storage.save` and see which API/CLI paths call them.
- [general] `tag-source-unification-roadmap` — Search issues, design docs, and changelog entries for any planned normalization or removal of one route.

## Beliefs

- `network-metadata-route-owns-access-tag-inheritance` — `Network._inherit_access_tags` merges `access_tags` from antecedents into derived nodes’ `metadata`.
- `sqlite-direct-route-uses-normalized-tables` — SQLite stores tags and sources in `node_tags` and `node_sources`, with an index on `node_tags(tag)`.
- `storage-save-reconciles-both-routes` — `Storage.save` snapshots direct SQLite rows, rewrites from the `Network`, then restores external rows for surviving nodes.
- `direct-tag-source-writes-bypass-network` — `Storage.save` explicitly documents that `add_tags()`/`add_source()` write directly to SQLite and bypass the in-memory `Network`.
- `no-unification-refactor-is-documented` — The provided search results contain no relevant unify/refactor/TODO markers in the tag/source code paths, only unrelated deprecated CLI aliases.
