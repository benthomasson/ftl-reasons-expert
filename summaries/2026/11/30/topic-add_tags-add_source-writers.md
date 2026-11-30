---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Locate the `add_tags()` and `add_source()` functions named in the `save()` comment; their existence is why the external snapshot exists at all.

## What `add_tags()` and `add_source()` are

Both are public API functions in `reasons/api.py`, and both are backed by SQLite-only writes:

- `reasons/api.py:1010` — `def add_tags(node_id: str, tags: list[str], db_path: str = DEFAULT_DB, ...)`
- `reasons/api.py:1079` — `def add_source(node_id: str, source_ref: str, source_type: str = "", ...)`

Each takes a `db_path` and immediately rejects the PostgreSQL backend:

- `reasons/api.py:1014` — `raise NotImplementedError("add_tags is not supported with PostgreSQL yet")`
- `reasons/api.py:1085` — `raise NotImplementedError("add_source is not supported with PostgreSQL yet")`

They are user-facing: the CLI dispatches to them at `reasons/cli.py:607` (via `cmd_add_tags`) and `reasons/cli.py:638-640` (via `cmd_add_source`), with the subcommand registered at `reasons/cli.py:4116`. Storing tags and sources directly in SQLite is the whole point of these helpers — the storage comment at `reasons/storage.py:210` states this explicitly:

> `# add_tags()/add_source() write directly to these tables,`
> `# bypassing the in-memory Network, so we must preserve them.`

So the data these functions produce lives *only* in the `node_tags` and `node_sources` tables (schema at `reasons/storage.py`, `nodes_fts` / `node_tags` / `node_sources` definitions near the top of `SCHEMA`). It never flows back into `Network.nodes[...].metadata`.

## Why that forces the external snapshot in `save()`

`Storage.save(self, network: Network)` is defined at `reasons/storage.py:206`. Its strategy is documented in the code as "clear and rewrite (simple strategy for small networks)": every persisted table is wiped, then repopulated from `network.nodes.values()`.

The consequence for tags/sources is:

1. The normal sync step in `save()` (the comment `# Sync node_tags and node_sources` block) can only reconstruct tags and sources it can see on the in-memory nodes — `node.metadata.get("access_tags", [])`, `node.metadata.get("tags", [])`, and `node.source`. Anything written by `add_tags()` / `add_source()` is invisible to that loop.
2. Without intervention, the `DELETE FROM node_tags` and `DELETE FROM node_sources` calls near the top of `save()` would silently drop every externally-added row on every save.
3. `add_tags()` / `add_source()` are not first-class citizens of the write model (they don't mutate `Network` and they don't go through a unified write path), so `save()` has to compensate by manually round-tripping the rows it would otherwise lose.

That compensation is the "external snapshot" you asked about. The flow inside `save()` is:

1. **Snapshot before clearing** (`reasons/storage.py:210-220`): read every row of `node_tags` and `node_sources` into `ext_tags` and `ext_sources` via `SELECT node_id, tag FROM node_tags` and `SELECT node_id, source_type, source_ref, source_url, source_hash, pinned_sha, pinned_lines, label, added_at FROM node_sources`.
2. **Destructive rewrite** (shortly after): `DELETE FROM node_tags`, `DELETE FROM node_sources`, then clear justifications, FTS, nodes, nogoods, repos, propagation_log, network_meta.
3. **Rebuild from in-memory Network**: reinsert nodes, then run the `# Sync node_tags and node_sources` loop that writes `node.metadata["access_tags"]`, `node.metadata["tags"]`, and `node.source`-derived sources. A `written_sources` set tracks `(node_id, source_ref)` pairs so duplicates can be skipped next.
4. **Restore the external rows** (`# Restore externally-added tags/sources for nodes still in network` block): iterate `ext_tags` and `ext_sources` and reinsert any row whose `node_id` still exists in `network.nodes`, deduping sources via `written_sources`. Tags use `INSERT OR IGNORE`; sources use an explicit `(nid, src_ref) not in written_sources` guard.

The dedup guard at the restore step is important because a node may have gotten a source through both paths (e.g. via `node.source` metadata *and* via `add_source()`); the `written_sources` set prevents a double insert. Deleted nodes are also handled correctly: rows for nodes no longer in `network.nodes` are intentionally dropped.

## The design tradeoff this reveals

There are effectively **two writers to the same tables** that never coordinate in memory:

- `add_tags()` / `add_source()` → speak SQLite directly.
- `save()` → clears and rewrites from the in-memory `Network`.

The `save()` code works only because it re-reads the tables it is about to delete before wiping them and then re-applies the survivors. This is the tell that tags/sources lack a first-class in-memory representation (or a central write path) in the current design; the external snapshot is a workaround, not a feature.

## What's missing from the observations

- The **bodies** of `add_tags()` (after `reasons/api.py:1010`) and `add_source()` (after `reasons/api.py:1079`) are not shown — only signatures and the PostgreSQL guard lines. The storage comment at `reasons/storage.py:210` is our source of truth for the "writes directly to the tables" claim, but we don't see the exact `INSERT` statements (e.g., whether they use `INSERT OR IGNORE`, whether they update `nodes` rows, etc.).
- The rest of `save()` past `reasons/storage.py:320` (file is 482 lines) is truncated; the nogood/nogood-resolution tail is only partly visible.

## Topics to Explore

- [function] `reasons/api.py:add_tags` — Confirm the exact INSERT/commit behavior and whether it touches any in-memory `Network` state (the storage comment implies not, but the body is truncated here).
- [function] `reasons/api.py:add_source` — Same, plus how it interacts with `node_sources.source_type` / `pinned_sha` / `pinned_lines` defaults.
- [function] `reasons/storage.py:save` — Read the rest of the method (lines 320–482) for nogood and propagation_log restore paths that may share the snapshot/restore pattern.
- [general] `dual-write-path` — Why tags/sources have both a metadata route (via `Network` nodes) and a direct SQLite route, and whether unifying them is a planned refactor.
- [file] `tests/test_api.py` — `test_add_tags_idempotent` (line 2106) and the surrounding add/source tests document the expected contract that `save()` must not erase.

## Beliefs

- `add-tags-writes-directly-to-sqlite` — `add_tags()` persists tags to `node_tags` without mutating any in-memory `Network`, per the comment at `reasons/storage.py:210`.
- `add-source-writes-directly-to-sqlite` — `add_source()` persists sources to `node_sources` without mutating any in-memory `Network`, per the same comment.
- `save-requires-external-snapshot` — `save()` must snapshot `node_tags` and `node_sources` before its clear-and-rewrite step, otherwise rows from `add_tags`/`add_source` would be deleted.
- `save-restore-skips-nodes-not-in-network` — The restore step only reinserts external rows whose `node_id` is still a key in `network.nodes`, so deleting a node correctly drops its external tags/sources.
- `save-dedups-restored-sources-via-written_sources` — Externally-added sources are reinserted only when `(node_id, source_ref)` is not already in `written_sources`, preventing duplicate source rows for nodes that also expose `node.source`.
- `add-tags-add-source-are-sqlite-only` — Both functions raise `NotImplementedError` under PostgreSQL at `reasons/api.py:1014` and `reasons/api.py:1085`.
- `reasons_lib-storage-is-a-shim` — `reasons_lib/storage.py` re-exports `reasons.storage` via `from reasons.storage import *`, so the same `save()` logic is reachable under both import paths.
