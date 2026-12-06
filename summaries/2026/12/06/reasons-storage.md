---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# File: reasons/storage.py

# `reasons/storage.py`

## 1. Purpose

`reasons/storage.py` owns SQLite persistence for the belief/dependency network. It is the translation layer between the in-memory `Network` object graph (`Network`, `Node`, `Justification`, `Nogood`) and a SQLite database.

Its responsibilities are:

- Create and migrate the SQLite schema.
- Persist a complete `Network` via `Storage.save()`.
- Reconstruct a `Network` via `Storage.load()`.
- Maintain a full-text index (`nodes_fts`) over node IDs and text.
- Preserve normalized side tables (`node_tags`, `node_sources`) that may be written directly by other code.
- Keep schema evolution backward-compatible through `_init_schema()`.

The docstring calls out the core design choice: “Stores nodes, justifications, nogoods, and propagation log in a single SQLite database. ACID transactions ensure propagation cascades are atomic.”

---

## 2. Key Components

### Constants

#### `FTS_TOKENIZE`
```python
FTS_TOKENIZE = "porter unicode61"
```
The FTS5 tokenizer used for `nodes_fts`. The comment explains that it splits hyphenated and underscored words into parts, while `api._fts_search` queries such words as phrases so they still match as whole terms.

#### `FTS_CREATE`
```python
FTS_CREATE = f"CREATE VIRTUAL TABLE nodes_fts USING fts5(id, text, tokenize='{FTS_TOKENIZE}')"
```
Reusable SQL for creating the FTS table. It is used both in migration and in `save()` when rebuilding the index.

#### `SCHEMA`
Defines the main persistent schema:

- `nodes`: one row per `Node`, including `truth_value`, `supporting_justification`, source fields, hashes, timestamps, and `metadata_json`.
- `justifications`: one row per justification, linked to `nodes.id`, with JSON-encoded `antecedents` and `outlist`.
- `nogoods`: one row per `Nogood`, with JSON-encoded node IDs.
- `repos`: named repository paths.
- `propagation_log`: append-style log entries with timestamp, action, target, value.
- `network_meta`: key/value metadata.
- `nodes_fts`: FTS5 virtual table for `id` and `text`.
- `node_tags`: normalized node-to-tag table, with an index on `tag`.
- `node_sources`: normalized source rows, with an index on `node_id`.

#### `PROPOSALS_SCHEMA`
Defines a `proposals` table and indexes. Important nuance: within this module, `Storage._init_schema()` only executes `SCHEMA`. `PROPOSALS_SCHEMA` is defined but not applied by `Storage` itself. If proposals are supported elsewhere, another module must execute this SQL.

### `Storage` class

#### `Storage.__init__(db_path, project_name="")`
- Converts `db_path` to `Path`.
- Records `self._is_new = not self.db_path.exists()` before connecting.
- Opens a `sqlite3` connection.
- Enables WAL mode and foreign keys:
  ```python
  self.conn.execute("PRAGMA journal_mode=WAL")
  self.conn.execute("PRAGMA foreign_keys=ON")
  ```
- Calls `_init_schema()`.

#### `Storage._init_schema()`
This is the schema creation and migration entry point. It:

1. Snapshots existing table names into `pre_tables` before running `SCHEMA`.
2. Executes `SCHEMA`.
3. Adds missing `nodes` columns with `ALTER TABLE`:
   - `source_url`
   - `created_at`, `updated_at`, `reviewed_at`, `verified_at`, `retracted_at`
   - `supporting_justification`
   - `text_hash`
4. Detects an old `nodes_fts` tokenizer and rebuilds the FTS table if needed:
   - Drops `nodes_fts`
   - Recreates it with `FTS_CREATE`
   - Repopulates from `nodes`
5. Adds `justifications.content_hash` if missing.
6. Backfills normalized side tables for first-time upgrades:
   - If `node_tags` did not previously exist, reads `nodes.metadata_json` and inserts `access_tags` as `access:<tag>`.
   - If `node_sources` did not previously exist, reads nodes with a non-empty `source` and inserts a source row using metadata fields such as `source_type`, `pinned_sha`, and `pinned_lines`.
7. For new databases, seeds `network_meta` with:
   - `schema_version`
   - `project_name` from argument or DB filename stem
   - `created_at`
   - `updated_at`

#### `Storage.save(network: Network) -> None`
Persists the entire in-memory network. It is a full rewrite, not a diff.

Key behavior:

- Runs inside `with self.conn:`, so the whole operation is transactional.
- First snapshots `node_tags` and `node_sources` rows because `add_tags()` / `add_source()` may write directly to those tables, bypassing the in-memory `Network`.
- Clears:
  - `node_tags`
  - `node_sources`
  - `justifications`
  - `nodes_fts`
  - `nodes`
  - `nogoods`
  - `repos`
  - `propagation_log`
  - `network_meta`
- Inserts all nodes, FTS rows, and justifications.
- Rebuilds `node_tags` from node metadata:
  - `metadata["access_tags"]` becomes `access:<tag>`
  - `metadata["tags"]` becomes the raw tag
- Rebuilds `node_sources` for each node with a non-empty `source`.
- Restores externally-added tags/sources for nodes that still exist in the network.
- Writes nogoods, metadata, repos, and propagation log.
- Forces `network.meta["updated_at"] = now`.
- Sets defaults for `schema_version`, `project_name`, and `created_at` if missing.

It does not clear or rewrite `proposals`; if that table exists, it is left untouched.

#### `Storage.load() -> Network`
Reconstructs a `Network` from SQLite.

Flow:

1. Inspects `nodes` columns to build a backward-compatible `SELECT`.
2. Loads all node rows.
3. Loads justifications ordered by `rowid`, groups them by `node_id`, and constructs `Justification` objects.
4. Builds `Node` objects directly and inserts them into `network.nodes`.
5. Calls `network._rebuild_dependents()` to rebuild reverse dependency indexes.
6. Loads nogoods into `network.nogoods`.
7. Loads `network_meta` into `network.meta`, but explicitly skips the `next_nogood_id` key.
8. Loads `repos` and `propagation_log`.
9. Returns the reconstructed `Network`.

Important nuance: `load()` does **not** read `node_tags` or `node_sources`. Those normalized side tables are preserved by `save()` but are not hydrated into the in-memory `Network`.

#### `Storage.close()`
Closes the SQLite connection. There is no context-manager protocol (`__enter__` / `__exit__`) defined.

---

## 3. Patterns

- **Full-snapshot persistence**: `save()` clears and rewrites the network tables rather than diffing. This is simple and appropriate for small networks.
- **Transactional persistence**: `with self.conn:` wraps the rewrite so a failure rolls back the whole save.
- **Schema versioning via migration**: `_init_schema()` uses `PRAGMA table_info`, `ALTER TABLE`, and `sqlite_master` inspection to upgrade old databases in place.
- **Normalized side tables + JSON metadata**: Core node data is stored in columns, while flexible metadata remains in `metadata_json`. Tags and sources are also mirrored into `node_tags` / `node_sources` for indexed queries.
- **Snapshot/restore of externally-written side tables**: Because `add_tags()` and `add_source()` bypass the in-memory `Network`, `save()` snapshots and restores those rows.
- **Direct object reconstruction**: `load()` bypasses `Network.add_node()` and similar mutation APIs to preserve exact stored state, including truth values, timestamps, and hashes.
- **FTS index rebuild on save**: `save()` drops and recreates `nodes_fts` instead of incrementally updating it.
- **Defensive schema-compatible reads**: `load()` checks column presence and substitutes `NULL` / `''` for missing legacy columns.

---

## 4. Dependencies

### Imports

- `json`: serializes/deserializes metadata, justifications, nogoods, and metadata values.
- `sqlite3`: database connection and execution.
- `datetime`, `timezone`: generates ISO timestamps for metadata.
- `Path`: database path handling.
- `Node`, `Justification`, `Nogood`: domain objects reconstructed during `load()`.
- `SCHEMA_VERSION`: default schema version stored in `network_meta`.
- `build_meta`: imported from `.metadata`, but currently unused in this file.
- `Network`: the in-memory graph that `save()` writes and `load()` reconstructs.

### Imported by

Notable dependents include:

- `reasons/api.py`
- `tests/test_storage.py`
- `tests/test_roundtrip.py`
- `tests/test_dependents_integrity.py`
- `tests/test_dialectical.py`
- `tests/test_nogood_id.py`
- `tests/test_source_type.py`
- `tests/test_merkle.py`
- `tests/test_metadata_extended.py`

The API layer likely owns higher-level operations and may query `node_tags` / `node_sources` directly.

---

## 5. Flow

### Initialization

```text
Storage(db_path)
  -> connect to SQLite
  -> enable WAL + foreign keys
  -> _init_schema()
       -> snapshot existing tables
       -> execute SCHEMA
       -> migrate missing columns
       -> rebuild FTS index if tokenizer changed
       -> backfill node_tags / node_sources on first upgrade
       -> seed network_meta for new databases
```

### Save

```text
network
  -> snapshot external node_tags / node_sources
  -> clear network tables
  -> insert nodes
  -> insert FTS rows
  -> insert justifications
  -> rebuild node_tags from metadata
  -> rebuild node_sources from node.source
  -> restore external tags/sources for surviving nodes
  -> insert nogoods
  -> write network_meta with updated_at
  -> write repos
  -> write propagation_log
  -> commit
```

### Load

```text
SQLite
  -> read nodes
  -> read justifications, group by node_id
  -> construct Node objects
  -> network._rebuild_dependents()
  -> read nogoods
  -> read network_meta (skip next_nogood_id)
  -> read repos
  -> read propagation_log
  -> return Network
```

---

## 6. Invariants

- `justifications.node_id` must reference an existing `nodes.id`; foreign keys are enabled.
- `node_tags.node_id` and `node_sources.node_id` must reference existing nodes.
- `save()` inserts nodes before justifications, tags, and sources to satisfy foreign keys.
- `save()` clears dependent tables before deleting `nodes`.
- `nodes_fts` must use `FTS_TOKENIZE = "porter unicode61"`; `_init_schema()` rebuilds it if the stored SQL uses a different tokenizer.
- `save()` treats `network.meta` as authoritative for `network_meta`; it deletes all meta rows and reinserts from memory.
- `save()` sets `updated_at` on every save.
- `save()` preserves external `node_tags` and `node_sources` entries only for nodes still present in `network.nodes`.
- `load()` does not load `node_tags` or `node_sources` into the `Network`.
- `load()` skips the persisted `next_nogood_id` meta key; the `Network` must derive or manage that counter elsewhere.
- `_is_new` is based on file existence, not whether the database has tables. An existing empty SQLite file will not trigger the “new database” metadata seed during `__init__`.
- `PROPOSALS_SCHEMA` is not executed by `Storage._init_schema()`.

---

## 7. Error Handling

- Most SQLite errors propagate to the caller. There is no broad wrapping of `sqlite3` exceptions.
- `save()` relies on `with self.conn:` for rollback on failure.
- JSON decoding errors propagate. For example, malformed `metadata_json`, `antecedents_json`, or `outlist_json` will raise during `load()`.
- `load()` wraps reads of `network_meta` and `repos` in `try/except Exception: pass`, so missing legacy tables do not fail the load. Other table reads are not similarly guarded.
- `_init_schema()` assumes migrations succeed; `ALTER TABLE` and FTS rebuild errors are not caught.
- `close()` simply closes the connection and does not commit or roll back explicitly.

---

## Topics to Explore

- [file] `reasons/network.py` — Defines `Network`, `Node`, `Justification`, `Nogood`, and `_rebuild_dependents()`, which `Storage.load()` relies on.
- [file] `reasons/api.py` — Likely the main consumer of `Storage` and may query `node_tags` / `node_sources` directly, explaining why `load()` does not hydrate them.
- [function] `reasons/api.py:_fts_search` — Shows how the `nodes_fts` table is queried and why the “porter unicode61” tokenizer matters.
- [file] `reasons/metadata.py` — Defines `SCHEMA_VERSION` and `build_meta`; `build_meta` is imported by `storage.py` but currently unused.
- [general] `database-migration-strategy` — Explore how `_init_schema()` backfills normalized tables from `metadata_json` and rebuilds FTS indexes across releases.

---

## Beliefs

- `save-rewrites-network-tables` — `Storage.save` clears and rewrites `nodes`, `justifications`, `nogoods`, `repos`, `propagation_log`, and `network_meta` inside one transaction.
- `save-preserves-external-tags-and-sources` — `Storage.save` snapshots and restores `node_tags` and `node_sources` rows for nodes that remain in the network.
- `load-does-not-read-node-tags-or-sources` — `Storage.load` reconstructs `Network` from nodes, justifications, nogoods, metadata, repos, and log, but not from `node_tags` or `node_sources`.
- `fts-index-requires-porter-unicode61` — `_init_schema` rebuilds `nodes_fts` when its SQL does not contain `tokenize='porter unicode61'`.
- `next-nogood-id-is-not-loaded` — `Storage.load` skips the `next_nogood_id` key when reading `network_meta`.
- `proposals-schema-is-not-applied-by-storage` — `PROPOSALS_SCHEMA` is defined in this file but is not executed by `Storage._init_schema()`.
