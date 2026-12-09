---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# File: reasons/storage.py

# `reasons/storage.py`

## Purpose

`storage.py` is the SQLite persistence layer for the `Network` domain model. It owns:

- Schema creation and lightweight in-place migration.
- Full-state serialization of a `Network` into SQLite.
- Full-state hydration from SQLite back into a `Network`.
- Maintenance of the FTS index for node text search.
- Persistence of supporting tables: `node_tags`, `node_sources`, `node_embeddings`, `network_meta`, `repos`, and `propagation_log`.

It is a repository-style adapter around `sqlite3`, not an ORM. The code intentionally uses a simple “delete and rewrite the whole network” strategy for persistence, with transactions providing atomicity.

There is also a mirrored `reasons_lib/storage.py`; changes here likely need to be reflected there as well.

---

## Key Components

### Constants

- `FTS_TOKENIZE = "porter unicode61"`  
  The tokenizer used by the FTS5 index. The module comment notes that hyphenated/underscored terms are split, and `api._fts_search` queries them as phrases of their parts.

- `FTS_CREATE`  
  SQL that creates the `nodes_fts` FTS5 virtual table.

- `SCHEMA`  
  Main relational schema:
  - `nodes`
  - `justifications`
  - `nogoods`
  - `repos`
  - `propagation_log`
  - `network_meta`
  - `nodes_fts`
  - `node_tags`
  - `node_sources`

- `EMBEDDINGS_SCHEMA`  
  Defines `node_embeddings(node_id, model, dim, vector, text_hash, embedded_at)`.  
  It intentionally has no foreign key to `nodes`, because `save()` rewrites the `nodes` table and stale vectors are tolerated until cleanup.

- `PROPOSALS_SCHEMA`  
  Defines the `proposals` table and indexes.  
  Important: this constant is defined but **not executed** by `Storage._init_schema()` in this file. Unless another module imports and applies it, the proposals table is not created by this class.

### `Storage.__init__(db_path, project_name="")`

Opens the SQLite connection, enables:

- `PRAGMA journal_mode=WAL`
- `PRAGMA foreign_keys=ON`

Then calls `_init_schema()`.

`project_name` is only used when the database file is brand new (`self._is_new`), to seed `network_meta`. Later saves use `network.meta` and/or the database filename stem.

### `Storage._init_schema()`

Runs on every `Storage` construction. Responsibilities:

1. Capture which tables existed before `SCHEMA` runs, for migration decisions.
2. Execute `SCHEMA` and `EMBEDDINGS_SCHEMA`.
3. Add missing `nodes` columns via `ALTER TABLE`:
   - `source_url`
   - `created_at`, `updated_at`, `reviewed_at`, `verified_at`, `retracted_at`
   - `supporting_justification`
   - `text_hash`
4. Add missing `justifications.content_hash`.
5. Detect an old FTS table with the wrong tokenizer and rebuild it:
   - Drop `nodes_fts`
   - Recreate with `FTS_CREATE`
   - Repopulate from `nodes`
6. Backfill `node_tags` and `node_sources` for existing databases:
   - Access tags become `access:{tag}` rows.
   - Node source data is copied from legacy `nodes.source*` columns and metadata.
7. If the DB file is new, insert default `network_meta` rows:
   - `schema_version`
   - `project_name`
   - `created_at`
   - `updated_at`

This is a migration-on-open pattern using `PRAGMA table_info(...)` and `sqlite_master` inspection.

### `Storage.save(network)`

Persists the complete network in one transaction using `with self.conn:`.

Flow:

1. Snapshot existing `node_tags` and `node_sources` rows.
2. Delete all persisted state:
   - `node_tags`
   - `node_sources`
   - `justifications`
   - `nodes_fts`
   - `nodes`
   - `nogoods`
   - `repos`
   - `propagation_log`
   - `network_meta`
3. Recreate `nodes_fts`.
4. Insert every `Node` and its `Justification` rows.
5. Repopulate `nodes_fts` from `Node.text`.
6. Rebuild `node_tags` from:
   - `node.metadata["access_tags"]` as `access:{tag}`
   - `node.metadata["tags"]` as raw tags
7. Rebuild `node_sources` from `node.source`, `node.source_url`, `node.source_hash`, and metadata fields.
8. Restore previously existing external tag/source rows for nodes still present in `network.nodes`.
9. Write `nogoods`, `network_meta`, `repos`, and `propagation_log`.

Because the connection context manager commits on success and rolls back on exception, the rewrite is atomic from SQLite’s perspective.

### `Storage.load() -> Network`

Reconstructs a `Network` from SQLite.

Flow:

1. Create an empty `Network`.
2. Read `nodes` using schema-compatible `SELECT` variants depending on which columns exist.
3. Read all `justifications` ordered by `rowid`, parse JSON fields, and group them by `node_id`.
4. Construct `Node` objects directly, bypassing `Network.add_node()`, to preserve exact persisted state such as truth value, timestamps, hashes, and supporting justification.
5. Call `network._rebuild_dependents()` to restore derived dependent indexes.
6. Load `nogoods`.
7. Load `network_meta`, explicitly skipping `next_nogood_id`.
8. Load `repos`, swallowing errors if the table is absent.
9. Load `propagation_log` ordered by `rowid`.

Notably, `load()` does **not** hydrate `node_tags` or `node_sources` into `Node.metadata`. Those tables are maintained for direct DB queries and are preserved across `save()` via the snapshot/restore logic.

### `Storage.close()`

Closes the SQLite connection. `Storage` is not a context manager and does not define `__enter__`/`__exit__`, so callers must close it explicitly.

---

## Patterns

- **Repository/DAO**: `Storage` encapsulates all SQL for persisting the domain `Network`.
- **Snapshot replacement**: `save()` does not diff; it clears and rewrites the persisted network. This is simple and safe for small networks.
- **Transaction boundary**: `with self.conn:` provides commit/rollback around the full save.
- **Migration-on-open**: `_init_schema()` inspects existing schema and performs `ALTER TABLE`, FTS rebuilds, and data backfills.
- **Dual representation of tags/sources**:
  - `Node.metadata` is the in-memory source for normal save data.
  - `node_tags` / `node_sources` are also written directly by external APIs.
  - `save()` snapshots existing rows and restores them to avoid losing direct DB writes.
- **Manual FTS maintenance**: `nodes_fts` is dropped and recreated on every save rather than being maintained with triggers.
- **JSON serialization**: list/dict fields such as antecedents, outlists, metadata, and nogood nodes are stored as JSON text.
- **Compatibility shims**: `load()` has multiple `SELECT` shapes for older databases.

---

## Dependencies

### Imports

- `sqlite3`, `json`, `pathlib.Path`, `datetime`.
- Domain classes:
  - `Node`
  - `Justification`
  - `Nogood`
- `Network` from `.network`
- `SCHEMA_VERSION` from `.metadata`
- `build_meta` is imported but unused in this file.

### Imported by

`storage.py` is imported by `reasons/api.py`, `reasons/embeddings.py`, tests, and the mirrored `reasons_lib` package. It is a central dependency for anything that needs to instantiate, load, save, or close a persisted `Network`.

`Storage` depends on `Network` internals such as:

- `network.nodes`
- `network.nogoods`
- `network.meta`
- `network.repos`
- `network.log`
- `network._rebuild_dependents()`

---

## Flow Summary

### Construction

`Storage(path)` → connect → enable WAL and foreign keys → `_init_schema()` → migrate existing schema or initialize new metadata.

### Save

`Storage.save(network)` → begin transaction → snapshot existing tag/source rows → clear tables → insert nodes, justifications, FTS entries, tags, sources, nogoods, metadata, repos, log → restore external tag/source rows → commit or rollback.

### Load

`Storage.load()` → create empty `Network` → load nodes with schema fallback → load/group justifications → construct `Node`s directly → rebuild dependents → load nogoods, metadata, repos, log → return `Network`.

---

## Invariants

- Foreign keys are enabled per connection. `justifications`, `node_tags`, and `node_sources` reference `nodes(id)`. `save()` must delete dependent rows before deleting `nodes`.
- `save()` is atomic: an exception inside `with self.conn:` should roll back the rewrite.
- `nodes_fts` is always rebuilt from `nodes.text` on save. It is not incrementally maintained.
- `node_tags` contains both:
  - access-control tags prefixed with `access:`
  - ordinary metadata tags unprefixed
- `node_sources` is populated from `node.source` and restored external source rows.
- `save()` snapshots **all** existing `node_tags` and `node_sources` rows, not only rows known to be externally added. Therefore, removing a tag or source only from `Node.metadata` may not delete it: the old row can be reinserted as an “external” row.
- `load()` bypasses `Network.add_node()` to preserve exact persisted state; after doing so it must call `_rebuild_dependents()`.
- `node_embeddings` has no foreign key and is not cleared by `save()`. Stale embedding vectors may remain after node changes or deletions and are expected to be cleaned separately by `reasons embed`.
- `network_meta` values are stored as strings.
- Default metadata for a new database is only inserted when `db_path` did not exist before construction. An existing empty database is not treated as new.
- `load()` explicitly skips the `next_nogood_id` metadata key.
- `PROPOSALS_SCHEMA` is not applied by `Storage._init_schema()` in this file.

---

## Error Handling

- SQLite errors, JSON decoding errors, and foreign-key violations propagate to the caller; the module does not wrap most exceptions.
- `save()` relies on `with self.conn:` for transaction rollback on failure.
- `_init_schema()` migrations are mostly unguarded. A migration failure propagates and can leave a partially migrated database because there is no single explicit migration transaction around the whole method.
- `load()` wraps only `network_meta` and `repos` queries in broad `except Exception: pass`, silently ignoring missing tables or query errors for those two areas.
- `load()` assumes `nodes`, `justifications`, `nogoods`, and `propagation_log` are present or compatible because `_init_schema()` creates them on construction.
- `Storage` has no context manager or automatic close; callers are responsible for calling `close()`.

---

## Topics to Explore

- [file] `reasons/api.py` — See where `Storage` is instantiated, when `load()`/`save()` are called, and how `project_name` and `network_meta` are used.
- [file] `reasons/embeddings.py` — Understand how `node_embeddings` rows and `text_hash` are written and cleaned up, since `save()` intentionally leaves them untouched.
- [function] `reasons/network.py:_rebuild_dependents` — Confirm exactly which derived indexes must be rebuilt after `Storage.load()` bypasses `add_node()`.
- [general] `node-tags-and-sources-external-writes` — Trace `add_tags`/`add_source` and verify whether `save()`’s snapshot-and-restore behavior matches the intended delete semantics.
- [general] `schema-migration-strategy` — Audit the `ALTER TABLE`, FTS tokenizer rebuild, and legacy backfills for old database compatibility and partial-failure risk.

## Beliefs

- `storage-implements-full-network-snapshot-save` — `Storage.save()` clears and rewrites nodes, justifications, nogoods, metadata, repos, and propagation log inside one connection transaction.
- `save-requires-foreign-key-safe-delete-order` — `justifications`, `node_tags`, and `node_sources` are deleted before `nodes` because foreign keys are enabled and reference `nodes(id)`.
- `load-bypasses-add-node` — `Storage.load()` constructs `Node` objects directly and then calls `network._rebuild_dependents()` to restore derived state.
- `node-embeddings-survive-save-without-fk` — `node_embeddings` has no foreign key to `nodes` and is not deleted by `Storage.save()`.
- `proposals-schema-is-not-initialized-here` — `PROPOSALS_SCHEMA` is defined in this module, but `_init_schema()` only executes `SCHEMA` and `EMBEDDINGS_SCHEMA`.
