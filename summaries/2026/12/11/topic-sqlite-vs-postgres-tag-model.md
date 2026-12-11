---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Compare `node_tags`/`node_sources` (SQLite) to `metadata JSONB` (PG in `reasons/pg.py`) to see how tag/source ordering, prefixes, and dedup differ across backends.

# Comparing Tag/Source Storage: SQLite `node_tags`/`node_sources` vs PG `metadata JSONB`

## Big picture

The two backends model tags and sources very differently:

| Concern | SQLite (`reasons/storage.py`) | PostgreSQL (`reasons/pg.py`) |
|---|---|---|
| Tag storage | Dedicated `node_tags(node_id, tag)` table | `metadata JSONB` array key `access_tags` on `rms_nodes` |
| Source storage | Dedicated `node_sources(...)` table, many sources/node | Columns `source`, `source_url`, `source_hash` on `rms_nodes`, one source/node; `source_type`/`pinned_*` in JSONB |
| Source of truth at runtime | `metadata_json` **and** `nodes` row (mirrored to side tables in `save()`) | `metadata` JSONB + `source*` columns (only physical storage) |
| Deduplication | DB: `PRIMARY KEY (node_id, tag)`; code: `INSERT OR IGNORE` + `written_sources` set | Code: `sorted(access_tags)` and Python set-union in `_inherit_access_tags` |
| Prefix | `access:` prefix added to `access_tags`; raw `tags` stored unprefixed | No prefix — values stay exactly as supplied in `access_tags` |

## SQLite: two-table model

### Tags (`node_tags`)

Defined in `SCHEMA` (`reasons/storage.py` around lines 63–69):

```sql
CREATE TABLE IF NOT EXISTS node_tags (
    node_id TEXT NOT NULL REFERENCES nodes(id),
    tag TEXT NOT NULL,
    PRIMARY KEY (node_id, tag)
);
CREATE INDEX IF NOT EXISTS idx_node_tags_tag ON node_tags(tag);
```

- **Ordering**: no `ORDER BY` at write time. Rows are written in whatever order the caller iterates. Because `PRIMARY KEY (node_id, tag)` creates a composite index, `SELECT ... FROM node_tags` *without* an `ORDER BY` typically returns rows by tag within a node — but the code never depends on that. From the caller's perspective tags are unordered.
- **Prefix**: `access_tags` are stored **prefixed**:
  - Migration path in `_init_schema` (around line 180):
    ```python
    for t in meta.get("access_tags", []):
        self.conn.execute(
            "INSERT OR IGNORE INTO node_tags (node_id, tag) VALUES (?, ?)",
            (nid, f"access:{t}"),
        )
    ```
  - The live path in `save()` (around lines 268–280) has two loops:
    ```python
    for t in node.metadata.get("access_tags", []):
        ... f"access:{t}"
    for t in node.metadata.get("tags", []):
        ... t          # unprefixed
    ```
  So the same physical table mixes `access:finance` and bare `finance` (the latter from `metadata["tags"]`). A caller querying `node_tags` needs to know that `access:` prefixed entries are one namespace and unprefixed are another.
- **Dedup**: enforced by `INSERT OR IGNORE` against the composite primary key. If `metadata["tags"]` contains `"finance"` *and* `metadata["access_tags"]` contains `"finance"`, they become two different rows (`finance` and `access:finance`) — they do **not** collide.
- **');save()` wipe-and-rewrite**: the whole table is `DELETE`d each `save()` (line ~226) and rebuilt from the in-memory `Network`, then **external** rows captured before the delete are re-inserted (lines ~297–305). This means any tag hand-added directly to SQLite survives only if the corresponding node is still in the network.

### Sources (`node_sources`)

Defined in `SCHEMA` (around lines 71–82):

```sql
CREATE TABLE IF NOT EXISTS node_sources (
    rowid INTEGER PRIMARY KEY AUTOINCREMENT,
    node_id TEXT NOT NULL REFERENCES nodes(id),
    source_type TEXT NOT NULL DEFAULT '',
    source_ref TEXT NOT NULL DEFAULT '',
    source_url   TEXT DEFAULT '',
    source_hash  TEXT DEFAULT '',
    pinned_sha   TEXT DEFAULT '',
    pinned_lines TEXT DEFAULT '',
    label        TEXT DEFAULT '',
    added_at     TEXT DEFAULT ''
);
```

- **Ordering**: `rowid` is `AUTOINCREMENT`. Rows are returned in insertion order. Insertion order in `save()` follows `network.nodes.values()`, then `node.source`, then external sources restored at the end.
- **Dedup**: **not** enforced by the schema. `save()` tracks `written_sources` (a Python set of `(nid, source_ref)`) so a source written once for a node is not duplicated when the external snapshot is replayed (lines ~290–320). But two different `node_sources` rows with the same `(node_id, source_ref)` can be inserted by handwriting SQL — the table simply allows it.
- **Multiplicity**: **many rows per node** are allowed (that's the whole point — `add_source()` was designed to persist multiple sources per node without going through `Network`).
- **Prefix**: none. `source_ref` is stored verbatim (the value of `node.source`).

### Migration asymmetry (`_init_schema`, around lines 175–218)

For existing DBs, `_init_schema` backfills:
- `access_tags` from `metadata_json["access_tags"]` → `node_tags` with `access:` prefix.
- `source` from `nodes.source` → `node_sources` (only if `source` is non-empty), pulling `source_type`, `pinned_sha`, `pinned_lines` **out of `metadata_json`** into columns.

Note the direction: SQLite's migrations **destructure** the metadata JSON into the side tables. There is no reverse migration — the runtime still reads tags/sources from `metadata_json` on load (`Storage.load`), so the two representations must be kept in sync by `save()`.

## PostgreSQL: one `metadata JSONB` column

In `PgSchema` (`reasons/pg.py`, top of file), there are **no** `rms_node_tags` / `rms_node_sources` tables. All tag state lives in `rms_nodes.metadata` (JSONB). All primary-source state lives in dedicated columns (`source`, `source_url`, `source_hash`) — but only one source per node.

### Tags (`metadata->'access_tags'`)

Populated in `add_node` (around line 180):

```python
metadata = {}
if access_tags:
    metadata["access_tags"] = sorted(access_tags)
```

- **Ordering**: deterministic **sorted** order at insert time (`["aws", "billing"]` in `TestAddNode.test_add_with_access_tags`). This guarantees byte-identical metadata for the same input set, unlike SQLite's insertion-order behaviour.
- **Prefix**: **none**. `"access_tags": ["billing", "aws"]` — no `access:` namespace. This is a real API-level difference callers must be aware of: the same tag `"finance"` yields `access:finance` in SQLite's `node_tags` but `"finance"` in PG's JSONB.
- **Dedup**: JSONB arrays do **not** enforce uniqueness. `add_node` uses `sorted(access_tags)` which preserves duplicates if the caller passes them; the caller is responsible for passing a set (the CLI does). `_inherit_access_tags` (not shown — see gaps below) is what rebuilds the array for derived nodes from parent tags.
- **Visibility filter** uses JSONB containment in `list_nodes` (around line 700):

  ```python
  conditions.append(
      "(n.metadata->'access_tags' IS NULL "
      "OR n.metadata->'access_tags' = 'null'::jsonb "
      "OR jsonb_array_length(n.metadata->'access_tags') = 0 "
      "OR n.metadata->'access_tags' <@ %s::jsonb)"
  )
  ```

  `<@` is a subset test — the stored tags must all be contained in the caller's `visible_to` array. This matches the SQLite semantic tested in `tests/test_access_tags.py::TestVisibleTo.test_list_nodes_multi_tag_requires_all`, but the implementation is SQL-side and order-independent.

### Sources

- **No `rms_node_sources` table**. A node has at most one `source`, one `source_url`, one `source_hash` (see `_add_node_raw` around line 240 and `show_node` around line 490).
- **Metadata-embedded source fields**: `source_type`, `pinned_sha`, `pinned_lines` sit inside `metadata` JSONB. `add_node` (around line 180) does not take `source_type`/`pinned_sha` arguments — they are only reachable via the `metadata` dict built at line 180, but the visible signature only populates `access_tags` and `example`. In practice, source-type tests target **SQLite**, not PG.
- **Dedup**: moot at the DB level — you can't have two sources on one node. The CLI must call `UPDATE` to change a node's source.
- **Ordering**: moot for the same reason. Sources are ordinal (a single value), not a list.

The result is an **API asymmetry**: SQLite supports many sources per node; PG's `PgApi` code path only supports one. If a caller uses `add_source()` (SQLite-only) and then migrates to PG, the extra sources have nowhere to land.

## Summary of divergences

1. **Where truth lives**: SQLite treats `metadata_json` on `nodes` as canonical and mirrors it into side tables on `save()`; PG has no side tables — `metadata JSONB` and the `source*` columns *are* the store. This is the origin of the migration-asymmetry note in `_init_schema` ("populate data only on first upgrade").
2. **Prefixing**: `access:` namespace exists only in SQLite's `node_tags`. PG consumers reading `metadata->'access_tags'` see the raw tag. Any code that does `WHERE tag = 'access:finance'` will not work against PG.
3. **Ordering**: SQLite `node_tags` and `node_sources` preserve insertion order (rowid/composite-key structural order, no explicit `ORDER BY`); PG `access_tags` is explicitly `sorted()` at write time. If output ordering matters, they already agree on access_tags being sorted-or-present; on `node_sources` SQLite has a natural "added in call order" semantics PG simply lacks.
4. **Dedup**: SQLite dedups tags via composite PK (`INSERT OR IGNORE`) and dedups sources via the `written_sources` Python set; PG dedups access_tags via `sorted(set(...))` at the caller (implicit) and can produce duplicates if the caller doesn't dedupe.
5. **Multiplicity**: `node_sources` supports 0..N sources per node; PG supports 0..1.

## Gaps in the provided observations

The following would sharpen the comparison but are **not** in the excerpts:

- **`_inherit_access_tags`** (referenced from `pg.py:add_node` and `pg.py:add_justification`) — its exact union/sort algorithm determines PG's inherited ordering guarantee.
- **The read side of `node_tags`** — the searches returned zero `node_tags` reads, so we don't know whether any query path uses the SQLite tag index (e.g. `list_nodes(tag=...)`), or whether `node_tags` is a pure side-index with no consumer.
- **`reasons/api.py` visibility implementation** — the tests in `tests/test_access_tags.py` exercise it, but the list-comparison vs JSONB-`<@` equivalence isn't shown.
- **`add_source`** (the SQLite path that writes directly to `node_sources`) — referenced in a `save()` comment ("`add_tags()`/`add_source()` write directly to these tables") but its function body isn't included.
- **`save()` vs. PG `add_node`** for `metadata["tags"]` — SQLite writes bare tags from `metadata["tags"]` to `node_tags`, but PG's `add_node` has no corresponding field, so this format may be SQLite-only.

## Topics to Explore

- [function] `reasons/pg.py:_inherit_access_tags` — Confirm whether inherited tags are sorted (preserving determinism like `add_node`) or appended in antecedent traversal order; test `test_add_with_access_tags` and `test_access_tag_inheritance` hint at different guarantees.
- [function] `reasons/storage.py:save` — The external tag/source snapshot + restore dance (around lines 218–320) is the only thing keeping `add_tags()` / `add_source()` writes alive across a wipe-and-rewrite; trace all callers of `add_tags`/`add_source` to prove the invariant holds.
- [file] `reasons/api.py` — The `visible_to` list-vs-set comparison for SQLite tags lives here, not in `storage.py`; verify it agrees exactly with PG's `<@` JSONB containment for multi-tag nodes.
- [general] `node-tags-table-consumers` — Search the whole repo for reads of `node_tags` / `node_sources`. If nothing reads them, they are pure surrogate indexes whose ordering and prefix conventions are cosmetically important only for debugging / external reporting.
- [diff] `sqlite-vs-pg-source-multiplicity` — SQLite allows N sources per node (`node_sources` rowid table) but PG only has a single `source` column; any "multiple sources" feature must be re-designed for PG rather than ported.

## Beliefs

- `sqlite-node-tags-prefixes-access-tags` — In `reasons/storage.py`, every entry derived from `metadata["access_tags"]` is written to `node_tags` prefixed with `access:`, while entries from `metadata["tags"]` are written bare.
- `pg-access-tags-are-sorted-not-prefixed` — `PgApi.add_node` stores `metadata["access_tags"] = sorted(access_tags)` with no namespace prefix, so the same tag value appears as `finance` in PG and `access:finance` in SQLite's `node_tags`.
- `sqlite-tag-dedup-relies-on-composite-primary-key` — `node_tags PRIMARY KEY (node_id, tag)` plus `INSERT OR IGNORE` is the sole deduplication mechanism for tags in SQLite; no Python-side set is used.
- `pg-visibility-uses-jsonb-subset-operator` — `PgApi.list_nodes` filters by `n.metadata->'access_tags' <@ %s::jsonb`, i.e. stored tags must be a JSONB subset of `visible_to`, rather than any Python list comparison.
- `sqlite-node-sources-and-tags-are-mirrors` — On `Storage.save`, `node_tags` and `node_sources` are fully `DELETE`d and rebuilt from the in-memory `Network` plus a snapshot of externally-written rows; neither table is authoritative at runtime in the SQLite backend.
