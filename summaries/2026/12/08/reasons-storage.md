---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# File: reasons/storage.py

# `reasons/storage.py` — SQLite persistence adapter

## Purpose

`reasons/storage.py` owns durable persistence for a `Network`: it maps the in-memory dependency network to a SQLite database and back. It creates/migrates the schema, saves the entire network state, and loads it into a fresh `Network`.

The module is intentionally a persistence layer, not a business-logic layer. It does not validate graph semantics, compute dependents, or enforce truth propagation rules. The important business object is `Network` from `reasons/network.py`; `Storage` is the data-mapper around it.

It also creates auxiliary tables used elsewhere in the system:

- `node_embeddings` for vector storage
- `node_tags` for tag-based filtering
- `node_sources` for source metadata
- `nodes_fts` for full-text search
- `proposals` schema is defined in this file, but notably **not executed** by `_init_schema()`

## Key Components

### Constants and schema definitions

- `FTS_TOKENIZE = "porter unicode61"`
  - The expected FTS5 tokenizer.
  - Used by `FTS_CREATE` and by the migration check that rebuilds `nodes_fts` if an older tokenizer was used.

- `FTS_CREATE`
  - Creates the `nodes_fts` virtual table.
  - The same FTS table is also declared in `SCHEMA`, so `nodes_fts` can be created either by `SCHEMA` or by `FTS_CREATE`.

- `SCHEMA`
  - Main relational schema:
    - `nodes`: node ID, text, truth value, supporting justification, source fields, text hash, metadata JSON, timestamps.
    - `justifications`: rowid-based records with `node_id`, type, antecedents JSON, outlist JSON, label, content hash.
    - `nogoods`: nogood ID, nodes JSON, discovery/resolution fields.
    - `repos`: repo name/path mapping.
    - `propagation_log`: append-only-looking log of propagation actions.
    - `network_meta`: key/value metadata.
    - `nodes_fts`: FTS5 index of node ID and text.
    - `node_tags`: `(node_id, tag)` pairs with an index on `tag`.
    - `node_sources`: multiple source records per node.

- `EMBEDDINGS_SCHEMA`
  - Creates `node_embeddings(node_id, model, dim, vector BLOB, text_hash, embedded_at)`.
  - Deliberately has **no foreign key** to `nodes`, because `save()` rewrites the `nodes` table. Stale vectors are handled by readers and by `reasons embed`.

- `PROPOSALS_SCHEMA`
  - Defines a `proposals` table with status/action checks and indexes.
  - Important: in this file it is only a string constant. `Storage._init_schema()` executes `SCHEMA` and `EMBEDDINGS_SCHEMA`, but **does not execute `PROPOSALS_SCHEMA`**. Any actual creation of `proposals` must happen elsewhere, or this is dead/staged schema.

### `Storage`

#### `Storage.__init__(db_path, project_name="")`

- Captures `db_path` as a `Path`.
- Sets `_is_new` based on whether the file existed **before** connecting.
- Opens `sqlite3.connect(...)`.
- Enables:
  - `PRAGMA journal_mode=WAL`
  - `PRAGMA foreign_keys=ON`
- Calls `_init_schema()`.

`_is_new` is used only to decide whether to seed initial `network_meta` values (`schema_version`, `project_name`, `created_at`, `updated_at`).

#### `Storage._init_schema()`

This is both schema creation and migration logic.

Key steps:

1. Reads existing table names into `pre_tables` before `SCHEMA` runs.
2. Executes `SCHEMA` and `EMBEDDINGS_SCHEMA`.
3. Migrates `nodes` columns with `PRAGMA table_info(nodes)` and `ALTER TABLE` for:
   - `source_url`
   - `created_at`
   - `updated_at`
   - `reviewed_at`
   - `verified_at`
   - `retracted_at`
   - `supporting_justification`
   - `text_hash`
4. Rebuilds `nodes_fts` if the stored CREATE SQL does not contain `tokenize='porter unicode61'`.
   - It drops `nodes_fts`, recreates it with `FTS_CREATE`, and repopulates from `nodes`.
5. Migrates `justifications.content_hash` if missing.
6. If `node_tags` did not exist before schema creation, it backfills tags from `nodes.metadata_json["access_tags"]`.
   - Only `access_tags` are migrated here; it inserts them as `access:<tag>`.
7. If `node_sources` did not exist before schema creation, it backfills source rows from `nodes.source`, `nodes.source_url`, `nodes.source_hash`, and selected metadata fields.
8. If the database file was new, seeds `network_meta` with schema version, project name, creation time, and update time.

The migration style is incremental and idempotent, but it is not a versioned migration framework.

#### `Storage.save(network)`

Persists the entire `Network` state inside a transaction via `with self.conn:`.

The save strategy is **snapshot persistence**:

1. Snapshot externally maintained rows from `node_tags` and `node_sources`.
   - These are described as written directly by `add_tags()` / `add_source()`, bypassing the in-memory `Network`.
2. Clear persisted state:
   - delete `node_tags`
   - delete `node_sources`
   - delete `justifications`
   - drop/recreate `nodes_fts`
   - delete `nodes`
   - delete `nogoods`
   - delete `repos`
   - delete `propagation_log`
   - delete `network_meta`
3. Insert every `Node`:
   - all scalar node columns
   - one `nodes_fts` row per node
   - one `justifications` row per `node.justifications` entry
4. Rebuild `node_tags` and `node_sources` from node metadata:
   - `metadata["access_tags"]` → `access:<tag>`
   - `metadata["tags"]` → raw tag
   - `node.source` → one `node_sources` row with metadata-derived `source_type`, `pinned_sha`, `pinned_lines`
5. Restore externally added tags/sources for node IDs still present in `network.nodes`.
   - External sources are restored only if `(node_id, source_ref)` was not already written from `node.source`.
6. Insert `nogoods`, `network_meta`, `repos`, and `propagation_log` rows.
7. Metadata handling:
   - copies `network.meta`
   - defaults `schema_version`, `project_name` (from DB filename stem), and `created_at`
   - always overwrites `updated_at` with current UTC time
   - stores every value as `str(val)`

Notably, `save()` does **not** touch `node_embeddings` or `proposals`.

#### `Storage.load()`

Reconstructs a `Network` from SQLite.

Key steps:

1. Creates a new `Network()`.
2. Loads node rows using conditional SQL based on schema columns.
   - Handles older databases missing `source_url`, timestamps, `supporting_justification`, or `text_hash`.
3. Loads justifications separately and groups them by `node_id`.
   - Preserves insertion order via `ORDER BY rowid`.
4. Builds `Node` objects directly and assigns them into `network.nodes[nid]`.
   - It deliberately bypasses `Network.add_node()` to avoid recomputation/validation.
5. Calls `network._rebuild_dependents()` to restore the canonical dependent index from justifications.
6. Loads `nogoods` into `network.nogoods`.
7. Loads `network_meta` keys into `network.meta`, except `next_nogood_id`, which is skipped.
8. Loads `repos` and `propagation_log`.
9. Returns the `Network`.

`load()` does **not** load `node_tags` or `node_sources` into the in-memory `Network`. Those tables are auxiliary DB tables. External tags/sources are preserved across save but are not materialized into `Node.metadata` by `load()`.

#### `Storage.close()`

Closes the SQLite connection. There is no context-manager implementation in this class, so callers must close explicitly or rely on their own lifecycle management.

## Patterns

- **Repository/data-mapper pattern**: `Storage` maps the `Network` domain model to SQLite tables and back.
- **Whole-state snapshot save**: rather than incremental row updates, `save()` clears and rewrites the core tables. This is appropriate for small networks and avoids complex diffing.
- **ACID transaction for save**: `with self.conn:` wraps the destructive rewrite and repopulation.
- **Inline schema migration**: `_init_schema()` uses `PRAGMA table_info`, `ALTER TABLE`, table-existence checks, and FTS SQL inspection to upgrade older databases.
- **Denormalized JSON columns**: metadata, antecedents, outlists, and nogood node lists are stored as JSON text.
- **Auxiliary side tables with snapshot/restore**: `node_tags` and `node_sources` are preserved manually across `save()` because they can be mutated outside the in-memory `Network`.
- **FTS5 full-text index**: `nodes_fts` is dropped and rebuilt on every save rather than maintained by triggers.
- **Backward-compatible load SQL**: `load()` has multiple SELECT branches for older schemas.

## Dependencies

### Imports

- `json` — encode/decode JSON columns.
- `sqlite3` — database connection and execution.
- `datetime`, `timezone` — UTC timestamps for metadata.
- `Path` — database path handling.
- `Node`, `Justification`, `Nogood` from `.` — domain objects used during load/save.
- `SCHEMA_VERSION`, `build_meta` from `.metadata`.
  - `SCHEMA_VERSION` is used.
  - `build_meta` is imported but never referenced in this file, so it appears to be an unused/stale import.
- `Network` from `.network` — domain graph object.

### Imported by

- `reasons/api.py` — likely the main orchestration layer using `Storage` for load/save.
- `reasons/embeddings.py` — uses the embeddings schema/table, not necessarily `Storage.save()`.
- Tests covering roundtrip persistence, dependents integrity, nogoods, metadata, source types, outlists, dialectical behavior, etc.

## Flow

### Initialization flow

1. Caller creates `Storage(db_path, project_name)`.
2. `__init__` records whether the DB file already exists.
3. SQLite connection opens.
4. WAL and foreign-key pragmas are applied.
5. `_init_schema()` creates/migrates tables.
6. If this is a new file, initial `network_meta` is seeded.

### Save flow

1. Start transaction.
2. Snapshot `node_tags` and `node_sources`.
3. Delete all core persisted state.
4. Recreate `nodes_fts`.
5. Insert nodes and justifications.
6. Rebuild tags/sources from node metadata.
7. Restore external tags/sources for surviving nodes.
8. Insert nogoods, metadata, repos, log.
9. Commit on success.

### Load flow

1. Load node rows using schema-aware SQL.
2. Load and group justifications by node ID.
3. Construct `Node` objects directly.
4. Rebuild dependents.
5. Load nogoods.
6. Load metadata, repos, and log.
7. Return `Network`.

## Invariants

- `nodes.id` is the primary key for node identity.
- `justifications.node_id`, `node_tags.node_id`, and `node_sources.node_id` reference `nodes(id)`; `PRAGMA foreign_keys=ON` is enabled.
- `save()` must delete child tables (`justifications`, `node_tags`, `node_sources`) before deleting `nodes`, and must insert nodes before inserting child records.
- `nodes_fts` is expected to use `porter unicode61`; if the stored SQL does not match, migration rebuilds it.
- `save()` rewrites the in-memory network state but does not delete `node_embeddings`.
  - Embeddings are keyed by `(node_id, model)` and carry `text_hash`; readers are expected to ignore stale vectors.
- `save()` preserves externally added rows in `node_tags` and `node_sources` only for node IDs still present in `network.nodes`.
- Tags live in one table with two naming conventions:
  - access tags are stored as `access:<tag>`
  - general metadata tags are stored raw
- `node_sources` allows multiple source rows per node. During save, external sources are deduplicated against the node’s primary `source` by `(node_id, source_ref)`.
- `load()` bypasses `Network.add_node()` and assigns directly into `network.nodes`; therefore it must call `network._rebuild_dependents()`.
- `network_meta` values are persisted as strings by `save()`.
- `save()` always resets `updated_at`; `created_at` is preserved only if already present in `network.meta`.
- `load()` explicitly skips the `next_nogood_id` metadata key. Any nogood ID counter behavior must be handled by `Network` or callers.

## Error Handling

- SQLite errors generally propagate. There are no custom persistence exceptions.
- `save()` uses `with self.conn:`, so exceptions inside the save block should roll back the transaction.
- `_init_schema()` uses `executescript()` and explicit `commit()` calls. Schema migration is therefore not one single atomic transaction; `executescript()` may commit implicitly.
- `load()` swallows broad `Exception` only around `network_meta` and `repos` loading:
  - Comments indicate compatibility with old databases where those tables may not exist.
  - Because the catch is broad, it can also hide unrelated SQL/database errors.
- JSON decoding errors in `metadata_json`, `antecedents_json`, `outlist_json`, or `nodes_json` are not caught; they propagate.
- `save()` does not validate node truth values, metadata JSON serializability, or duplicate node IDs. Callers are expected to provide a valid `Network`.
- `build_meta` is imported but unused, which is harmless at runtime but likely stale code.

## Topics to Explore

- [file] `reasons/network.py` — Defines `Network`, `Node`, `Justification`, `Nogood`, and `_rebuild_dependents()`; this is the domain model that `Storage` persists.
- [function] `reasons/storage.py:Storage.save` — The snapshot-persistence and external tag/source preservation behavior is the most delicate part of this file.
- [file] `reasons/embeddings.py` — Explains how `node_embeddings` is populated and why `save()` intentionally leaves it untouched.
- [file] `reasons/api.py` — Shows the lifecycle around `Storage.load()`, mutation, and `Storage.save()`, including when `close()` is called.
- [general] `schema-migration-strategy` — Explore whether the inline `_init_schema()` migrations are the only migration mechanism or whether external scripts/tests handle `proposals` and other schema changes.

## Beliefs

- `storage-implements-snapshot-persistence` — `Storage.save()` clears and rewrites the core tables for nodes, justifications, nogoods, repos, propagation log, and network metadata rather than applying incremental diffs.
- `save-preserves-external-tags-and-sources` — Before clearing `node_tags` and `node_sources`, `save()` snapshots them and restores rows for node IDs still present in `network.nodes`.
- `save-leaves-embeddings-untouched` — `Storage.save()` does not delete or rewrite `node_embeddings`; stale vectors are handled through `text_hash` by readers.
- `load-bypasses-add-node-and-rebuilds-dependents` — `Storage.load()` assigns `Node` objects directly into `network.nodes` and then calls `network._rebuild_dependents()`.
- `proposals-schema-is-not-initialized-here` — `PROPOSALS_SCHEMA` is defined in this module, but `Storage._init_schema()` executes only `SCHEMA` and `EMBEDDINGS_SCHEMA`.
