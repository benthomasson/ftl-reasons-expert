---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Wherever `add_tags`/`add_source` write directly to the DB, so you can reason about what `ext_tags`/`ext_sources` actually contain.

# Where `add_tags`/`add_source` write to the DB, and what `ext_tags`/`ext_sources` actually hold

## TL;DR

`ext_tags` and `ext_sources` are **not** tables, fields, or a dedicated store. They are **local variables inside `Storage.save()`** in `reasons/storage.py`, populated immediately before the destructive rewrite of the SQLite database. They contain **whatever is currently in `node_tags`/`node_sources` at the moment `save()` begins** — which is a superset of "things written by `add_tags`/`add_source`," because everything the previous `save()` wrote also lives there.

The comment in `Storage.save` is the only direct evidence in these observations of *where* the direct writes are:

> `# Snapshot externally-added tags/sources before clearing.`
> `# add_tags()/add_source() write directly to these tables,`
> `# bypassing the in-memory Network, so we must preserve them.`

## The two definitions

- `reasons/api.py:1010` → `def add_tags(node_id: str, tags: list[str], db_path: str = DEFAULT_DB, ...)`
- `reasons/api.py:1079` → `def add_source(node_id: str, source_ref: str, source_type: str = "", ...)`

Per the `Storage.save` comment, both of these **write to `node_tags` and/or `node_sources` directly** (i.e., via their own SQLite connection/SQL, or a `Storage` helper), so they do **not** update `Network.nodes[...].metadata["tags"|"access_tags"]` nor `Node.source`.

Important honesty note: the actual `INSERT`/`UPDATE` statements inside these two functions were **not captured** by `find_db_writes_related_to_tags_and_sources` (that grep returned 0 matches). The evidence for their behavior is the docstring/comment in `storage.py`, not the function bodies. See "What's missing" below.

## What `ext_tags` / `ext_sources` contain

They are built in `Storage.save` (class `Storage`, method `save`, `reasons/storage.py`) as:

```python
ext_tags = self.conn.execute(
    "SELECT node_id, tag FROM node_tags"
).fetchall()

ext_sources = self.conn.execute(
    "SELECT node_id, source_type, source_ref, source_url, "
    "source_hash, pinned_sha, pinned_lines, label, added_at "
    "FROM node_sources"
).fetchall()
```

So each row in `ext_tags`/`ext_sources` came from one of these writers, layered over one another since the DB was created:

1. **`add_tags` / `add_source`** — the "external" writes the comment is about. Those rows survive here because they bypass `Network`.
2. **The previous `Storage.save()` call** — `save()` itself writes tags (from `node.metadata["access_tags"]` with an `access:` prefix, and from `node.metadata["tags"]` without prefix) and sources (from `node.source`). Those rows are present in the tables when the *next* save snapshots them.
3. **`Storage._init_schema` migration** (`reasons/storage.py`) — on first upgrade of a legacy DB, `_init_schema` populates `node_tags` from `metadata_json["access_tags"]` (prefixed `access:`) and `node_sources` from `nodes.source` + `metadata` (`source_type`, `pinned_sha`, `pinned_lines`). Those rows also show up in `ext_*` on the next save.
4. **Anything else that touched the tables** — the snapshot has no filter; it's a straight `SELECT *` from the tables.

Two consequences worth stating clearly:

- `ext_*` are **full table snapshots**, not a diff of "external" writes. The name is a misnomer.
- They are **transient per-call** variables, not persistent state. "What they contain" depends on the DB state immediately before that specific `save()`.
- `ext_sources` has 9 columns (`label`, `added_at` included), but the network-rewrite path in `save()` only inserts 7 columns — so the extra fields survive **only** through the `ext_sources` restore path.

## How the round-trip preserves them

Inside the `with self.conn:` transaction in `Storage.save`:

1. Snapshot `ext_tags`, `ext_sources` (queries above).
2. `DELETE FROM node_tags` / `DELETE FROM node_sources` (plus every other table).
3. Re-insert from `network.nodes`: FTS rows, justifications, then
   - tags from `metadata["access_tags"]` (as `access:<t>`),
   - tags from `metadata["tags"]` (as-is),
   - sources from `node.source` (7 columns, `written_sources.add((node.id, node.source))` is recorded).
4. Restore loop begins:
   ```python
   node_ids = set(network.nodes.keys())
   for nid, tag in ext_tags:
       if nid in node_ids:
           ...
   ```
   The observation's read of `reasons/storage.py` truncates at line 300 right after `if nid in node_ids:`, so the exact INSERT (`INSERT OR IGNORE` is implied by the network-rewrite loop) and the parallel loop for `ext_sources` (which is what `written_sources` is almost certainly guarding against) are **not visible**.

The invariants we can infer:

- A tag/source is restored **only if its node is still in `network`** (`if nid in node_ids`). Removing the node drops its external tags/sources.
- Since the network rewrite uses `INSERT OR IGNORE` for tags, an external tag that duplicates one just re-derived from `metadata["tags"]` is a no-op.
- Because the network rewrite happens **before** the restore, and because `ext_*` include network-originated rows from the previous save, a tag that was removed from `metadata["tags"]` between saves can be **resurrected** by the restore path (ext snapshot still has it, `nid` still in `node_ids`, no explicit dedup shown). This is a real behavioral subtlety, though the truncated restore body means we can't fully confirm no dedup logic exists.

## What's missing from the observations

To fully answer "what `ext_*` actually contain," you need:

- The bodies of `reasons/api.py:add_tags` (line 1010) and `reasons/api.py:add_source` (line 1079). These will show whether they `INSERT OR IGNORE` vs `INSERT`, and whether they read from / write to `metadata` at all.
- The restore loops in `Storage.save` **after** the line-300 cutoff in `reasons/storage.py` — especially:
  - how `ext_tags` disambiguates `access:`-prefixed tags from raw tags,
  - how `ext_sources` handles the 7-vs-9-column mismatch (`label`, `added_at`),
  - whether `written_sources` is used as a dedup filter.
- Whether the PostgreSQL backend (`reasons/pg.py`) exposes an equivalent — its `SCHEMA` has **no** `node_tags`/`node_sources` tables; tags are packed inside `rms_nodes.metadata` (JSONB). So `ext_*` is a SQLite-only concept. `PgApi.get_api` docs say operations are per-transaction with "no full-network load/save," so the whole `ext_*` mechanism does not appear in the PG path.

## Topics to Explore

- [file] `reasons/api.py` — Read lines ~1000–1160 to see the actual `add_tags` / `add_source` implementations, the SQL they run, and whether they touch `network.metadata` as well.
- [function] `reasons/storage.py:Storage.save` — Read past line 300 to see how `ext_tags` and `ext_sources` are actually re-inserted and whether `written_sources` deduplicates against the network-amplified sources.
- [function] `reasons/storage.py:Storage._init_schema` — Confirm the exact migration semantics that populate `node_tags`/`node_sources` from `metadata_json["access_tags"]` and `source`, since those rows feed into future `ext_*`.
- [general] `sqlite-vs-postgres-tag-model` — Compare `node_tags`/`node_sources` (SQLite) to `metadata JSONB` (PG in `reasons/pg.py`) to see how tag/source ordering, prefixes, and dedup differ across backends.
- [general] `callers-of-add-tags-add-source` — Search for callers of `add_tags`/`add_source` to understand the intended lifecycle (e.g., do they run *between* `save()` calls, and does anything force a reload of `Network` afterwards?).

## Beliefs

- `ext-tags-is-a-pre-save-snapshot` — `ext_tags` is populated by `SELECT node_id, tag FROM node_tags` at the top of `Storage.save`, so it equals the full current table contents, not a diff of external writes.
- `ext-sources-preserves-nine-columns` — `ext_sources` snapshots 9 columns including `label` and `added_at`; the network-rewrite path only inserts 7, so the extra fields survive only through the restore path.
- `add-tags-bypasses-in-memory-network` — Per the `Storage.save` comment, `add_tags` (`reasons/api.py:1010`) and `add_source` (`reasons/api.py:1079`) write directly to `node_tags`/`node_sources` without updating the in-memory `Network`.
- `save-restores-external-rows-only-for-surviving-nodes` — The restore loop opens with `for nid, tag in ext_tags: if nid in node_ids:`, so external tags/sources for nodes removed from the network are discarded on `save()`.
- `init-schema-migrates-legacy-fields-into-node-tags` — On first upgrade, `Storage._init_schema` copies `metadata_json["access_tags"]` (prefixed `access:`) into `node_tags` and node `source`/`metadata` fields into `node_sources`, meaning migrated rows also appear in later `ext_*` snapshots.
- `pg-backend-has-no-node-tags-table` — `reasons/pg.py` `SCHEMA` defines no `node_tags`/`node_sources` tables, so the `ext_*` preservation mechanism exists only in the SQLite path (`reasons/storage.py`).
