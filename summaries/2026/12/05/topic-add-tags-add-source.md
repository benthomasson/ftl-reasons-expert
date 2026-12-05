---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: The referenced external writer functions that bypass `Network` and likely create the DB-only rows.

## What the codebase actually shows

The phrase "external writer functions that bypass `Network`" does **not** come from any symbol names in the code — the search for that terminology returned zero matches (`search_bypass_and_db_only_terms.total_count = 0`). The concept is only visible through a **comment in `Storage.save()`** in `reasons/storage.py`, where the persistence layer explicitly preserves data written by writers that never touch the in-memory `Network` object.

### The evidence (indirect but decisive)

Inside `reasons/storage.py`, in `Storage.save()` (the whole file is 499 lines; this block is roughly the upper-middle of the file), the implementation snapshots and restores data around its destructive full rewrite:

```python
# Snapshot externally-added tags/sources before clearing.
# add_tags()/add_source() write directly to these tables,
# bypassing the in-memory Network, so we must preserve them.
ext_tags = self.conn.execute(
    "SELECT node_id, tag FROM node_tags"
).fetchall()
ext_sources = self.conn.execute(
    "SELECT node_id, source_type, source_ref, source_url, "
    "source_hash, pinned_sha, pinned_lines, label, added_at "
    "FROM node_sources"
).fetchall()
```

And later, after rewriting the network-derived rows:

```python
# Restore externally-added tags/sources for nodes still in network
node_ids = set(network.nodes.keys())
for nid, tag in ext_tags:
    if nid in node_ids:
        ...
for row in ext_sources:
    nid, src_ref = row[0], row[2]
    if nid in node_ids and (nid, src_ref) not in written_sources:
        ...
```

So the picture is:

1. `Storage.save()` is a **full destructive rewrite**: it `DELETE`s `node_tags`, `node_sources`, `nodes`, `justifications`, `nogoods`, `repos`, `propagation_log`, and `network_meta`, then re-inserts everything it can derive from the in-memory `Network`.
2. Normal node/source/tag data lives in memory and gets rewritten from `network.nodes` (see the `INSERT INTO nodes`, `INSERT INTO justifications`, and the subsequent `node_tags`/`node_sources` repopulation loops in `save()`).
3. But `add_tags()` and `add_source()` are **referenced only as writers** — they write directly into `node_tags` and `node_sources`, bypassing `Network`, so `save()`'s destructive rewrite would otherwise wipe their output.
4. `save()` compensates by **snapshotting before the wipe** and **restoring after**, guarding each restored row with `if nid in node_ids` so orphaned DB-only rows for nodes no longer in memory are dropped.

### What these writers are (and what we can infer)

- `add_tags(node_id, tags)` — writes to `node_tags (node_id, tag)`. The schema (see `SCHEMA` in `reasons/storage.py`) defines `node_tags` with `PRIMARY KEY (node_id, tag)` and `REFERENCES nodes(id)`, and `save()` writes `access:` prefixed tags for `access_tags` and unprefixed tags for `metadata["tags"]`. So `add_tags()` likely writes ad-hoc/caller-supplied tags that are NOT derivable from `network.nodes[...].metadata["access_tags"]`/`["tags"]`.
- `add_source(...)` — writes to `node_sources` (schema confirms `source_type`, `source_ref`, `source_url`, `source_hash`, `pinned_sha`, `pinned_lines`, `label`, `added_at`). `save()` only writes a single source per node from `node.source` + `metadata["source_type"]`, `pinned_sha`, `pinned_lines` — so `add_source()` almost certainly lets callers append **additional** sources beyond the single in-memory one.

Both are invoked from the API/CLI layer that sits beside `Storage`, not from `Network` — that is what "external writer" means here. Their existence is directly proven by the comment; their **definitions are not in the observations**.

### Things that look similar but are NOT the answer

- **`PgApi` in `reasons/pg.py`** does do raw `INSERT`/`UPDATE` (`_add_node_raw`, `add_node`, `add_justification`, `retract_node`, `assert_node`, `what_if_*`, etc.) and explicitly states "No in-memory Network object." But this is a **whole alternative PostgreSQL backend** (`SCHEMA`, `INDEXES`, per-domain rows), not "external writer functions that bypass `Network` for the SQLite backend." It also cannot produce rows that `Storage.save()` would clobber, because it never runs through `Storage`.
- **Migration blocks in `Storage._init_schema`** repopulate `node_tags`/`node_sources` from legacy `metadata_json`/columns. That's a one-time migration path, not a runtime external writer.
- **`Network.add_node`, `Network.retract`, `Network.assert_node`, `Network.add_nogood`, `Network.supersede`, `Network.add_justification`** (all in `reasons/network.py`) are the in-memory path — they never write SQL and therefore cannot generate the DB-only rows in question.

### What the observations are missing

To fully answer "which functions create the DB-only rows," we'd need:

- The source file defining `add_tags` and `add_source` (likely `reasons/api.py` or `reasons/cli.py`) — line numbers, signatures, and whether they are standalone functions or `Storage` methods.
- Any other callers that `INSERT INTO node_tags` / `node_sources` directly (e.g., via `self.conn.execute`). The `find_sql_writes_in_pg` and `find_writer_function_definitions` patterns both returned `total_count: 0`, which is clearly a false negative given `reasons/pg.py` visibly contains `INSERT INTO` statements — so a re-run of the search with a wider file glob (or against `reasons/storage.py` and `reasons/api.py`) is required.
- Confirmation of whether these writers run in the **same DB file** as `Storage.save()` (they appear to, given the schema) and whether there's a lock/transaction story — currently `add_tags()`/`add_source()` would race a concurrent `save()`.

## Topics to Explore

- [file] `reasons/api.py` — Likely home of `add_tags()` and `add_source()`; verify they are the direct SQL writers referenced by the `Storage.save()` comment.
- [function] `reasons/storage.py:Storage.save` — The destructive-rewrite + snapshot/restore logic is the only code path that manages DB-only rows; trace it end-to-end to see exactly what is lost vs. preserved.
- [general] `Save-clobber-race — add_tags/add_source vs save()` — Understand whether a partially-completed `save()` can drop rows added by these external writers between the `ext_*` snapshot and the delete/insert cycle.
- [file] `reasons/pg.py` — Compare the PostgreSQL `PgApi` (which bypasses `Network` by design via per-domain SQL tables) against the SQLite `add_tags`/`add_source` bypass, since these are structurally different “bypass Network” strategies.
- [general] `reasons/storage.py:migration — node_tags/node_sources legacy population` — The migration blocks in `_init_schema` show how these tables were backfilled historically; useful for understanding which columns are expected to be populated vs. left null by the external writers.

## Beliefs

- `storage-save-preserves-external-rows` — `Storage.save()` snapshots `node_tags` and `node_sources` before its destructive rewrite and restores rows whose `node_id` survives in `network.nodes`.
- `external-writers-bypass-network-by-design` — `add_tags()` and `add_source()` write directly to `node_tags`/`node_sources` without mutating the in-memory `Network`, as documented in the `save()` comment.
- `storage-save-is-destructive` — `Storage.save()` deletes every row from `nodes`, `justifications`, `node_tags`, `node_sources`, `nogoods`, `repos`, `propagation_log`, and `network_meta` before re-inserting from the `Network` object.
- `network-methods-produce-no-sql` — Methods on `Network` (e.g. `add_node`, `retract`, `assert_node`, `add_nogood`, `supersede`) only mutate in-memory state and never emit `INSERT`/`UPDATE`.
- `pg-api-is-an-alternative-backend` — `PgApi` writes raw SQL with no in-memory `Network`, but functions as a replacement backend rather than an add-on writer that `Storage.save()` must preserve.
