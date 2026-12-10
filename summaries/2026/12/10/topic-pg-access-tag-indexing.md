---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Whether to add a GIN index on `(metadata->'access_tags')` or introduce a derived `rms_node_tags` table.

# GIN Index on `(metadata->'access_tags')` vs. derived `rms_node_tags` table

## Verdict up front

**Add the GIN index first.** The access-tag feature is used almost exclusively as a single, uniform visibility predicate, and the current schema already keeps that predicate in a single query location. A GIN index on the JSONB expression is a one-line, zero-query-change, zero-write-change optimization that directly accelerates the exact operator the code already uses. A normalized `rms_node_tags` table buys you very little **for this predicate**, at the cost of dual-writing across two storage backends and the in-memory `Network`.

The derived table becomes worth it only when you need *per-tag joins, tag enumeration/admin, uniqueness constraints, or FK integrity* — not just filtering.

---

## Why the current shape works for a GIN index

### 1. There is exactly one DB-level visibility predicate

The Postgres read path filters on access tags in `reasons/pg.py` lines **1202–1205**:

```sql
(n.metadata->'access_tags' IS NULL
 OR n.metadata->'access_tags' = 'null'::jsonb
 OR jsonb_array_length(n.metadata->'access_tags') = 0
 OR n.metadata->'access_tags' <@ %s::jsonb)
```

The only indexable clause is the last one — `node_tags <@ visible_to` (subset test). That operator is supported by the **default `jsonb_ops` GIN opclass** (as are `@>`, `?`, `?|`, `?&`). Note: `jsonb_path_ops` does *not* support `<@`, so if you add the index you must use the default opclass:

```sql
CREATE INDEX IF NOT EXISTS idx_rms_nodes_access_tags
  ON rms_nodes USING gin ((metadata->'access_tags'));
```

No query text changes are needed — the existing `<@` in `pg.py:1205` will start using it.

### 2. Tag inheritance collapses the check into a per-row subset test

`_inherit_access_tags` (`reasons/network.py:204–216`) and its PG counterpart merge **all** ancestor tags into each node's own `metadata["access_tags"]`. That is the whole design trick: because a node's own tag set already contains its ancestors', a plain `node_tags <@ visible_to` per row is sufficient — **you do not need to walk the justification graph at read time**.

This is why a GIN index is viable. If access tags were not pre-inherited, the query would need a recursive walk and the index would be far less useful. The test `test_explain_inherits_restriction_from_antecedent` (`tests/test_access_tags.py`) is the invariant that pins this behavior down — `explain` can reject a derived node without loading its ancestors, *because* the derived node inherited the tag.

### 3. Cautions on this specific predicate

- **Untagged nodes are always visible** (`api.py:39–42`: "Nodes with no `access_tags` are always visible"). The `IS NULL` / `'null'::jsonb` / `jsonb_array_length = 0` branches are **not** indexable by a plain expression GIN index, so those rows will be recovered by a bitmap/seq path. If untagged nodes are a *majority*, the planner may still pick a seq scan and the index won't pay off. **Measure with `EXPLAIN ANALYZE` before committing.**
- The 4-way `OR` can be collapsed — `coalesce(metadata->'access_tags','[]'::jsonb) <@ visible_to` is semantically equivalent (empty array is a subset of everything) and can itself be indexed. This simplifies the planner's job but does **not** make untagged rows index-recoverable (empty sets aren't in the GIN index).
- **Multi-tenancy**: every read also filters on `domain_id`. GIN and B-tree opclasses can't be combined in one GIN index cleanly, so rely on bitmap-AND of `idx_rms_nodes_domain` (already exists) with the new GIN index. Fine in practice.

### 4. What the index costs you on writes

`_propagate_access_tags` (`network.py:218–231`; PG analogue in `pg.py`) already rewrites the `metadata` blob of every downstream dependent when a premise's tags change. A GIN index adds a small per-row cost to those updates, but it's the same rows you're already touching — **no new write amplification**.

---

## Why the derived table is a bigger lift than it looks

### 1. `metadata["access_tags"]` is not only a Postgres concept

The observations show tags are read/recomputed from `node.metadata.get("access_tags")` in:

- `reasons/network.py:208, 213, 229, 253` (in-memory `Network`)
- `reasons/api.py:42` (Python-side `_is_visible` filter)
- `reasons/pg.py` (the SQL predicate)

The `db_path`-based API and tests (e.g., `test_tags_persist_through_storage` in `tests/test_access_tags.py`, and the `db_path` fixture) show this metadata shape is **shared across SQLite and Postgres** (per the `reasons/metadata.py` docstring: "Single source of truth for field names"). A normalized `rms_node_tags` table would therefore be a **Postgres-only** representation and you'd have to:

- dual-write it from `_inherit_access_tags` / `_propagate_access_tags`,
- keep it in sync when the metadata blob is edited directly (`api.py:690–691` restores `old_tags` from metadata on a re-add),
- migrate existing rows from the JSONB column.

That's a lot more surface area than one `CREATE INDEX`.

### 2. Read-path churn

Every Postgres read method that currently reuses the `pg.py:1202–1205` predicate (`list_nodes`, `show_node`, `lookup`, `search`, `get_status`, `explain`, `trace`, `export_network`, `export_markdown`, `compact` — all exercised in `TestVisibleTo`) would have to swap a single-column predicate for an `EXISTS` join or a `WITH tags AS (...)` aggregation. If the predicate is currently duplicated rather than centralized in a single helper, that's a broad, easy-to-miss change. (See "What's missing" below.)

### 3. What actually justifies the table

Introduce `rms_node_tags(node_id, domain_id, tag)` only if you need:

- **Tag admin**: `SELECT DISTINCT tag` / node counts per tag (impossible to do efficiently from a GIN expression index — you'd need `jsonb_array_elements` scans).
- **Uniqueness / FK integrity**: e.g., a `rms_tags(tag)` catalog, `ON DELETE CASCADE`, or preventing tags that don't exist in a controlled vocabulary.
- **Cross-tag joins**: `GROUP BY tag`, per-tag audit reports, `WHERE tag = ANY(...)` with tag-level indexes.
- **Tag removal / renaming** as a first-class operation (rewriting JSONB arrays on every row is clumsy).

None of those are present in the observations. Filtering is the only demonstrated use.

---

## Decision rule

| Need | GIN index | `rms_node_tags` |
|---|---|---|
| Filter nodes by `visible_to` (current behavior) | ✅ solves it | ⚠️ overkill |
| Untagged = always visible (current) | ✅ predicate unchanged | ❌ extra logic |
| Tag inheritance during writes (current) | ✅ no change | ❌ dual-write |
| Enumerate tags / counts per tag | ❌ | ✅ |
| FK integrity / tag catalog | ❌ | ✅ |
| Cross-backend consistency (SQLite + PG) | ✅ metadata is shared | ❌ PG-only |

**Default to the GIN index** (`CREATE INDEX ... USING gin ((metadata->'access_tags'))` with default `jsonb_ops`), validate with `EXPLAIN ANALYZE` on the real `list_nodes`/`search` queries, and revisit normalization only when a tag-admin, reporting, or integrity requirement appears.

---

## What's missing from these observations

- **Row counts and tag cardinality/skew** — determines whether the GIN index is selective enough to beat a seq scan, especially given the always-visible-untagged branch.
- **Whether the `pg.py:1202–1205` predicate is centralized in one helper** (used by all read methods) or copy-pasted — this is the single biggest factor in the cost of the derived-table change.
- **Whether there's a SQLite `rms_node_tags` analog** — none is mentioned, reinforcing that normalization would fragment backends.

---

## Topics to Explore

- [function] `reasons/pg.py` — Locate the helper that contains lines 1202–1205 and confirm whether all read paths (`list_nodes`, `search`, `explain_node`, `export_network`) reuse it; this decides how cheap or expensive a normalized table would be.
- [file] `reasons/network.py` — Read `_inherit_access_tags` (204–216) and `_propagate_access_tags` (218–231) end to end to understand how much metadata the write path already rewrites per propagation.
- [file] `tests/test_access_tags.py` — `TestVisibleTo` and `TestTraceAccessTags` pin the current subset/inheritance contract; any schema change must keep these green.
- [general] `pg-explain-analyze` — Run `EXPLAIN (ANALYZE, BUFFERS)` on the real visibility query with and without the GIN index to verify it beats a seq scan for your tag distribution.
- [file] `reasons/metadata.py` — Confirms `metadata` is the cross-backend "single source of truth," which is the main argument against a Postgres-only normalized table.

---

## Beliefs

- `metadata-access-tags-is-source-of-truth` — `access_tags` lives in `rms_nodes.metadata` JSONB and is read directly by `network.py`, `api.py`, and `pg.py`; no other representation exists today.
- `visibility-check-is-subset-predicate` — Postgres visibility filtering uses the `<@` operator on `metadata->'access_tags'` at `reasons/pg.py:1202–1205`, so a default-`jsonb_ops` GIN index on that expression is directly usable.
- `tag-inheritance-makes-per-node-subset-check-sufficient` — Because `_inherit_access_tags` merges ancestors into each node's own tags, restricted derivations are rejected by a per-row subset test without walking the justification graph.
- `propagation-causes-metadata-rewrites` — `_propagate_access_tags` rewrites downstream nodes' metadata when a premise's tags change, so a derived table would multiply the write path rather than add a new one.
- `sqlite-and-pg-share-metadata-shape` — The `db_path` API and `reasons/metadata.py` docstring confirm both storage backends use the same `metadata` structure, so a Postgres-only `rms_node_tags` table would fragment it.
