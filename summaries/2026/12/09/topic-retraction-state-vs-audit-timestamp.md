---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Useful concept to apply across `network.py`, `storage.py`, and import paths when deciding which field to trust.

# Concept: canonical source of truth vs derived/compatibility mirrors

The reusable concept across `network.py`, `storage.py`, and the import paths is:

> **Do not trust a field just because it exists. Trust the field that owns the write path, or the field from which the other can be rebuilt. Treat the rest as derived caches, denormalized projections, legacy fallbacks, or compatibility aliases.**

Concretely, classify each duplicated representation as one of:

1. **Canonical/source of truth** — written by the main mutation API, or the thing that cannot be reconstructed from the other.
2. **Derived/index/cache** — can be rebuilt from canonical data; never primary.
3. **Legacy/denormalized projection** — kept for compatibility or migration; prefer normalized/side-table data when populated.
4. **Compatibility alias** — re-export or shim; prefer the real package/module.

---

## 1. `network.py`: justifications are canonical; `dependents` is derived

`Network._rebuild_dependents()` explicitly calls itself the **“single canonical implementation”** and rebuilds every node’s `dependents` set from justifications:

- It clears all `node.dependents`.
- It walks each node’s justifications.
- It adds dependents for both `j.antecedents` and `j.outlist`.

That means the dependency graph’s source of truth is the **justification lists**, not the live `dependents` sets.

`Network.verify_dependents()` reinforces this: it recomputes what dependents *should* be from justifications and compares that against the live index. If there is a mismatch, the correct interpretation is:

- **Trust `justifications`**
- **Repair/rebuild `dependents`**
- Do not patch `dependents` ad hoc and assume it is authoritative.

The same pattern appears in tag propagation. `_inherit_access_tags()` merges tags from justification antecedents into `node.metadata["access_tags"]`, and `trace_access_tags()` walks justification chains to collect tags. The graph metadata is the in-memory model; any SQLite tag table is a persistence projection unless it was written directly by a storage API.

Also note `reasons/__init__.py:39-41` defines `source`, `source_url`, and `source_hash` as node fields, while `reasons/network.py:14` imports `Node`, `Justification`, and `Nogood` from the package. So the in-memory `Node` object is the mutation target inside `Network`; storage must reconcile with it.

**Rule:** for `network.py`, trust the justification graph and node metadata as the model being propagated. Treat `dependents` as a rebuildable reverse index.

---

## 2. `storage.py`: side tables and FTS are projections or external-write surfaces

`storage.py` has multiple overlapping representations:

### `nodes.source/source_url/source_hash` vs `node_sources`

`SCHEMA` defines legacy-looking columns on `nodes`:

```sql
source TEXT DEFAULT '',
source_url TEXT DEFAULT '',
source_hash TEXT DEFAULT '',
```

It also defines the more expressive `node_sources` table with:

```sql
source_type, source_ref, source_url, source_hash,
pinned_sha, pinned_lines, label, added_at
```

`Storage._init_schema()` migrates existing databases by populating `node_sources` from `nodes.source`, `nodes.source_url`, `nodes.source_hash`, and metadata such as `source_type`, `pinned_sha`, and `pinned_lines`. That strongly indicates:

- `node_sources` is the newer/normalized source representation.
- `nodes.source*` columns are legacy/denormalized fields kept for compatibility and migration.
- For databases that have been migrated, prefer `node_sources` when present.
- Fall back to `nodes.source*` only for old/unmigrated data or when no side-table row exists.

But there is an important nuance: `Storage.save()` snapshots `node_tags` and `node_sources` before clearing them. The comment says:

> `add_tags()/add_source()` write directly to these tables, bypassing the in-memory `Network`, so we must preserve them.

So `node_sources` is not merely a derived projection. It is also a **direct-write surface** used by storage APIs. If a source was added through `add_source()`, the side table is the authoritative record for that write. If the data came from `Network.add_node(...)`, then the in-memory `Node` fields are the input and storage must persist/reconcile them.

**Rule:** trust the writer. For data written through `add_source()`/`add_tags()`, the side tables are authoritative. For data created through `Network`, the in-memory node model is authoritative until saved. The legacy `nodes.source*` columns are fallback/migration data, not the preferred read path.

### `metadata_json.access_tags` vs `node_tags`

`node_tags` is populated during migration from `metadata_json["access_tags"]`:

```python
for t in meta.get("access_tags", []):
    INSERT OR IGNORE INTO node_tags ...
```

But `Storage.save()` also preserves `node_tags` because `add_tags()` writes directly to it.

So again:

- For tags added through `Storage.add_tags()`, `node_tags` is the direct-write source.
- For tags inherited or manipulated in the in-memory `Network`, `metadata["access_tags"]` is the model.
- During persistence, these must be reconciled/union-preserved; neither side can be blindly discarded.

This is the central “trust” problem: **the same logical field has two writers.** The correct precedence is not global by column name; it is by API path.

### `nodes_fts` vs `nodes.text`

`nodes_fts` is clearly derived. `_init_schema()` checks the FTS tokenizer SQL and, if it does not match `FTS_TOKENIZE`, drops `nodes_fts`, recreates it, and repopulates it from `nodes`:

```python
self.conn.execute("DROP TABLE nodes_fts")
self.conn.execute(FTS_CREATE)
self.conn.execute("INSERT INTO nodes_fts (id, text) SELECT id, text FROM nodes")
```

**Rule:** trust `nodes.text`; treat `nodes_fts` as a rebuildable search index.

---

## 3. Import paths: `reasons` is canonical; `reasons_lib` is a compatibility shim

The observations show:

- `reasons_lib/network.py` is:

```python
from reasons.network import *  # noqa: F401,F403
```

- `reasons_lib/storage.py` is:

```python
from reasons.storage import *  # noqa: F401,F403
```

That makes `reasons_lib` a wildcard re-export facade over `reasons`.

Internal code mostly imports through the real package:

- `reasons/network.py:14` — `from . import Node, Justification, Nogood`
- `reasons/storage.py` — `from .network import Network`
- `reasons/mcp_server.py:23` — `from reasons import api`

So when deciding which module identity to trust:

- **Canonical:** `reasons.network`, `reasons.storage`, `reasons.*`
- **Compatibility alias:** `reasons_lib.network`, `reasons_lib.storage`

New code should import from `reasons.*`. `reasons_lib.*` should be treated as a compatibility path for old callers, not as an independent implementation. This avoids split-brain debugging where the same class appears under two module names.

---

## Precedence checklist

When you find two fields/functions/modules representing the same concept, apply this order:

1. **Identify the mutation API.** Whichever API writes the value is the authoritative owner for that write.
2. **Prefer canonical over derived.** If A can be rebuilt from B, B is authoritative; A is a cache/index.
3. **Prefer normalized side tables over legacy denormalized columns** when the side table is populated by migration or a direct storage API. Use legacy columns as fallback.
4. **Never treat a compatibility shim as independent.** `reasons_lib` delegates to `reasons`; trust the delegate.
5. **Add verification/rebuild hooks.** `verify_dependents()` is the model: compare derived data against canonical data and rebuild if inconsistent.

One caveat: the observations include only the first 260 lines of `storage.py`, so the full `save()` merge order and the implementations of `add_tags()` / `add_source()` are not visible. Those functions are the missing piece needed to prove the exact reconciliation precedence between `node_sources`/`node_tags` and the in-memory `Network`.

## Topics to Explore

- [function] `reasons/storage.py:save` — Inspect the full save path to confirm how `node_tags` and `node_sources` are merged back after being snapshotted.
- [function] `reasons/storage.py:add_source` — Determines whether `node_sources` is a direct-write source of truth for externally added sources.
- [function] `reasons/network.py:_rebuild_dependents` — Canonical rebuild logic for the derived `dependents` index.
- [file] `reasons_lib/network.py` — Compatibility shim showing that `reasons_lib` re-exports `reasons.network`.
- [general] `source-of-truth-reconciliation` — How direct SQLite writes, in-memory `Network` state, and legacy columns are reconciled during load/save.

## Beliefs

- `network-dependents-are-derived-from-justifications` — `Network.dependents` is rebuilt from justifications by `_rebuild_dependents()` and validated against them by `verify_dependents()`.
- `storage-node-sources-backfills-from-legacy-node-columns` — `Storage._init_schema()` populates `node_sources` from `nodes.source`, `nodes.source_url`, `nodes.source_hash`, and metadata when the side table is first introduced.
- `storage-preserves-direct-side-table-writes` — `Storage.save()` snapshots `node_tags` and `node_sources` before clearing them because `add_tags()` and `add_source()` bypass the in-memory `Network`.
- `reasons-lib-is-a-compatibility-shim-for-reasons` — `reasons_lib/network.py` and `reasons_lib/storage.py` are wildcard re-exports from `reasons.network` and `reasons.storage`.
- `nodes-fts-is-rebuildable-from-nodes-text` — `_init_schema()` drops and repopulates `nodes_fts` from `nodes.text` when the tokenizer definition does not match.
