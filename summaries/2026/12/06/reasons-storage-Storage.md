---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Function: Storage in reasons/storage.py

## Overview

`Storage` is the SQLite persistence layer for the `Network` object graph. It opens (or creates) a SQLite database file, runs idempotent schema creation plus legacy migrations, and exposes three operations — `save`, `load`, and `close` — that round-trip a `Network` including nodes, justifications, nogoods, propagation log, repos, and free-form metadata. It also maintains two side tables (`node_tags`, `node_sources`) that can be written directly outside the in-memory `Network`.

---

## Purpose

- Provide durable, ACID-safe storage for a dependency network so that propagation cascades plus the resulting graph state either persist together or not at all.
- Support schema evolution: databases created by older releases must be upgraded transparently on open.
- Support a "cache-invalidating" pattern where tags and sources can be added to the DB by other code paths (`add_tags`, `add_source`) that bypass the in-memory model, while still surviving subsequent full rewrites.
- Keep the FTS5 full-text index (`nodes_fts`) in sync with the `nodes` table and migrate it when the tokenizer changes between releases.

---

## Contract

**Postconditions after `__init__`:**
- `self.conn` is an open `sqlite3.Connection` to `db_path`.
- `PRAGMA foreign_keys=ON` is in effect for this connection (it is per-connection, not persisted).
- `journal_mode` is set to WAL if the underlying filesystem permits it (`WAL` is a soft request; on network mounts SQLite may return the previous mode without raising).
- All tables in `SCHEMA` exist.
- All migration columns have been added to `nodes` and `justifications`.
- `nodes_fts` uses `porter unicode61`.
- If the file did not exist prior to the call, `network_meta` is seeded with `schema_version`, `project_name`, `created_at`, `updated_at`.

**Postconditions after `save(network)`:**
- `nodes`, `justifications`, `nodes_fts`, `nogoods`, `repos`, `propagation_log`, `node_tags`, `node_sources`, `network_meta` mirror `network` plus any externally-added tags/sources previously present in the DB.
- `updated_at` in `network_meta` is set to "now".
- Whole operation is atomic — either all rows are rewritten or nothing changes.

**Postconditions after `load()`:**
- Returns a new `Network` with all rows from `nodes`, `justifications`, `nogoods`, `repos`, `propagation_log`, `network_meta` (except `next_nogood_id`).
- `network._dependents` is rebuilt from justifications.
- Meta values are strings (even if they look numeric); the caller is responsible for casting.

**Invariants:**
- Ordering of `DELETE`/`INSERT` respects FK constraints: child tables (`justifications`, `node_tags`, `node_sources`) are cleared before `nodes`, and `nodes` is cleared before re-population.
- `_is_new` must be captured **before** `sqlite3.connect`; otherwise the act of connecting creates an empty file and the flag would always be `False`.
- The FTS table is always recreated from `nodes` during `save`, so its content cannot be stale relative to `nodes` after a save.

---

## Parameters

**`db_path: str | Path`**
- Path to the SQLite file. Parent directory must already exist — `sqlite3.connect` will not `mkdir -p`. Nonexistent *file* is OK and creates it; nonexistent *directory* raises `sqlite3.OperationalError: unable to open database file`.
- `Path(db_path)` is stored for later use (`self.db_path.stem` provides a default project name; the string form is passed to `connect`).

**`project_name: str = ""`**
- Only used in `_init_schema` when `_is_new` is `True` to seed `network_meta.project_name`. If empty, falls back to `db_path.stem` (the filename without extension).
- Subtlety: `save()` also seeds `project_name` if absent, but with `self.db_path.stem`, not `self._project_name`. So constructing a storage with `project_name="foo"` and then saving a fresh `Network` that was registered under another name may not reflect `_project_name` if the DB was loaded from an existing file (the loaded `network.meta` would already contain the DB's stored value). In practice `_project_name` matters only for brand-new DBs.

Edge cases: `db_path` pointing to a directory (raises at connect), special chars (fine), `:memory:` would need special handling since a `Path(":memory:")` and `sqlite3.connect(":memory:")` won't create a real file — but the class doesn't special-case this, so every `Storage(":memory:")` opens a fresh, isolated DB and `_is_new` is `False` (Path(":memory:").exists() is False, so `_is_new` is True — actually True for `:memory:`). Note `close` would drop the DB.

**`save(network: Network)`**
- Must be a `Network` instance with `nodes` (dict), `nogoods` (list), `repos` (dict), `log` (list of dicts with `timestamp`/`action`/`target`/`value`), `meta` (mapping), `_dependents` etc.
- `network.meta` values are stringified with `str()` — this means dict/list values become Python `repr`, not JSON, so callers should not put structured values in `meta` unless they expect round-trip via `str()` (they won't round-trip cleanly).

**`load()`** — no parameters.

---

## Return Value

- `__init__`, `save`, `close`: return `None`.
- `load`: returns a freshly-constructed `Network` populated from the DB — not the same object that was passed to a previous `save`. Caller must reassign. Rows that belong to tables missing from very old DBs (`network_meta`, `repos`) are silently skipped.

---

## Algorithm

### `__init__`
1. Coerce `db_path` to `Path`, record `_is_new = not path.exists()` — must happen before connect.
2. Save `_project_name`.
3. `sqlite3.connect(str(db_path))` — creates the file if absent.
4. `PRAGMA journal_mode=WAL` (soft request; failure is silent).
5. `PRAGMA foreign_keys=ON` (per-connection; must be reissued on each open).
6. `_init_schema()`.

### `_init_schema()`
1. Snapshot pre-existing table names (`pre_tables`) from `sqlite_master`.
2. `executescript(SCHEMA)` — all `CREATE TABLE IF NOT EXISTS`, all `CREATE INDEX IF NOT EXISTS`, plus `CREATE VIRTUAL TABLE IF NOT EXISTS nodes_fts`. This is what makes the schema creation idempotent.
3. Read `PRAGMA table_info(nodes)` and add missing columns via `ALTER TABLE ADD COLUMN`: `source_url`, five timestamps (`created_at`, `updated_at`, `reviewed_at`, `verified_at`, `retracted_at`), `supporting_justification`.
4. FTS tokenizer migration: read `sql` for `nodes_fts`; if it does not contain `tokenize='porter unicode61'`, drop, recreate with `FTS_CREATE`, and backfill from `nodes`.
5. Add `text_hash` to `nodes` and `content_hash` to `justifications` if missing.
6. If `node_tags` did not exist before `SCHEMA` ran, backfill from `nodes.metadata_json["access_tags"]` as `access:<tag>`. Same for `node_sources` from `nodes.source`/`source_url`/`source_hash`/metadata pinned fields.
7. If `_is_new`, seed `network_meta` with `schema_version`, `project_name`, `created_at`, `updated_at` using `INSERT OR IGNORE`.
8. `commit()`.

Key trick: `pre_tables` distinguishes "just created by `SCHEMA` in this call" from "already existed". Because `SCHEMA` is idempotent, "was missing before this call" is effectively "we just created it via `CREATE TABLE IF NOT EXISTS`", which means "the DB is upgrading from a version that didn't have the table". Backfilling only in that case avoids re-running on every open.

### `save(network)`
1. `with self.conn:` opens an implicit transaction (`BEGIN` on first write, `COMMIT` on success, `ROLLBACK` on exception).
2. Snapshot `node_tags` and `node_sources` into `ext_tags` and `ext_sources` — the comment explains these may have been written by `add_tags()`/`add_source()` without touching the in-memory `Network`.
3. Delete child tables in FK-safe order: `node_tags`, `node_sources`, `justifications`. Drop and recreate `nodes_fts`. Delete `nodes`, then `nogoods`, `repos`, `propagation_log`, `network_meta`.
4. For each node: `INSERT INTO nodes`, `INSERT INTO nodes_fts`, then one `INSERT INTO justifications` per justification.
5. Sync `node_tags` from `metadata.access_tags` (prefixed `access:`) and `metadata.tags` (raw). Sync `node_sources` from `node.source` where truthy; record `(node.id, node.source)` in `written_sources`.
6. Restore external tags/sources for nodes still present, but skip external sources whose `(node_id, source_ref)` is already in `written_sources` — this avoids re-inserting a row that the in-memory node already produced.
7. Insert `nogoods`, `network_meta` (via `INSERT OR REPLACE`), `repos`, `propagation_log`.
8. On exit from `with`, the transaction commits.

### `load()`
1. `network = Network()`.
2. `PRAGMA table_info(nodes)` determines which columns exist. Note: after `_init_schema` all four legacy columns (`source_url`, `created_at`, `supporting_justification`, `text_hash`) are always present, so the older branches are effectively dead unless someone subclasses `Storage` and bypasses `_init_schema`. They exist as belt-and-braces for corrupted or hand-edited DBs.
3. Select node rows; select justification rows separately and group by `node_id` in `justifications_by_node`, preserving `rowid` order (matters for justification ordering semantics — e.g., `outlist`).
4. Construct each `Node` directly and store in `network.nodes[nid] = node`. This bypasses `Network.add_node`, avoiding re-computation of truth values, dependent edges, hashing, etc. Then `network._rebuild_dependents()` reconstructs the derived reverse indexes.
5. Load `nogoods`, `network_meta` (skipping `next_nogood_id`), `repos`, `propagation_log` in rowid order.
6. Update/repos/nogoods append (rather than assigning) so the freshly constructed `Network` accumulates them.
7. Return.

The `skip next_nogood_id` behavior means the persisted counter is not loaded back into `network.meta`; callers handling nogood IDs must derive it from existing nogoods or another source (there's a test named `test_nogood_id.py` for this).

### `close()`
1. `self.conn.close()`.

---

## Side Effects

- **Filesystem**: creates the DB file, plus `-wal` and `-shm` sidecars when WAL is active.
- **Schema**: `_init_schema` mutates the schema (adds columns/tables, may drop and rebuild `nodes_fts`) on every open — always idempotent but non-trivial work.
- **Transaction**: `save` holds a single transaction over the entire rewrite; large networks mean long write-lock periods.
- **Global state**: `PRAGMA foreign_keys=ON` is scoped to the connection, not the file — other connections opened elsewhere are unaffected.
- **Object identity**: `save` never mutates `network`, but `load` bypasses `add_node`, so any capability that would have run through that path (event hooks, duplicate detection, etc.) is skipped.

---

## Error Handling

- **`__init__`**: `sqlite3.OperationalError` for unwritable paths, missing parent directories, or locked databases. `PRAGMA journal_mode=WAL` may silently fall back on network filesystems.
- **`_init_schema`**: `json.loads` on corrupted `metadata_json` would raise `json.JSONDecodeError` (not caught). A failed `ALTER TABLE` (e.g., on a read-only DB) propagates. FTS rebuild failure likewise propagates.
- **`save`**: any exception inside the `with self.conn:` block triggers a full rollback. `sqlite3.IntegrityError` is unlikely but possible if a node's justification references an id not present in `network.nodes` (FK is `REFERENCES nodes(id)`). `str(val)` on a meta value with a custom `__str__` could raise.
- **`load`**: node/justification/log reads propagate errors. `network_meta` and `repos` reads are wrapped in `except Exception: pass` — this swallows everything, including programming errors, on the assumption that the table may legitimately not exist in old DBs. In practice after `_init_schema` they always exist, so the `try/except` is defensive.
- **`close`**: standard `sqlite3` close semantics; no-op if already closed? Actually `sqlite3.Connection.close()` is idempotent — calling twice is safe in modern Python.
- **Not enforced by the type system**:
  - Parent directory must exist.
  - `network.meta` values must stringify sensibly.
  - `network.nodes` keys must equal `node.id` (the code iterates `.values()` and uses `node.id` for the insert, so a mismatch between dict key and `node.id` would be silently reconciled to `node.id` — except `add_tags`/`add_source` restore uses `network.nodes.keys()`, so a mismatch would drop externally-added tags for that id).
  - `PRAGMA foreign_keys` must remain `ON`; if the connection is swapped or PRAGMA is disabled externally, the delete order no longer protects you.
  - Threads: `sqlite3.Connection` defaults to `check_same_thread=True`; `Storage` is therefore not safe to share across threads without `check_same_thread=False` plus serialization.
  - `PROPOSALS_SCHEMA` is defined in the module but never executed by `Storage`, so any caller using `Storage` alone will not have a `proposals` table.

---

## Usage Patterns

Typical usage:

```python
storage = Storage(db_path, project_name="my-network")
net = storage.load()          # or start with Network() for a new DB
# ... mutate net, call net.add_tags(...), net.add_source(...), etc. ...
storage.save(net)             # atomic rewrite
storage.close()               # or reuse for more saves
```

Caller obligations:

- Reassign the result of `load()`; don't assume `save` followed by inspection of the original `network` reflects DB reads.
- If you open a raw `sqlite3` connection to the same file for reads, remember that WAL means readers see a consistent snapshot without blocking the writer, but the `PRAGMA foreign_keys` and WAL mode are per-connection.
- When interpreting `network.meta`, remember values were stringified by `save` — cast `next_nogood_id` style counters back to `int` in the caller.
- External tags/sources added via `add_tags()`/`add_source()` are **not** merged into `Node.metadata` by `load`; they persist only in `node_tags`/`node_sources` and are preserved across `save` by the snapshot/restore step. If you need them in memory, you must query the tables separately.

---

## Dependencies

- `json` — serialization of metadata, justifications, nogoods.
- `sqlite3` — connection, cursors, FTS5 virtual tables (requires SQLite ≥3.9 with FTS5 compiled in).
- `datetime` / `timezone` — UTC `updated_at`/`created_at`.
- `pathlib.Path` — path handling and `stem` for default project name.
- `.Node`, `.Justification`, `.Nogood` — construction of in-memory objects from rows.
- `.metadata.SCHEMA_VERSION`, `.metadata.build_meta` — meta seeding/versioning.
- `.network.Network` — the object being persisted; specifically relies on `_rebuild_dependents`, `nodes`, `nogoods`, `repos`, `log`, `meta` attributes.

---

## Topics to Explore

- [function] `reasons/network.py:Network._rebuild_dependents` — The reverse-index rebuild called by `load`; understand what invariants it restores that `add_node` would otherwise maintain.
- [function] `reasons/network.py:Network.add_tags` — The write path that bypasses in-memory state and forces `Storage.save` to snapshot/restore `node_tags`; clarifies the two-writer design.
- [file] `reasons/api.py` — Contains `_fts_search`, which the comment claims relies on the `porter unicode61` tokenizer's hyphen/underscore handling.
- [general] `schema-migration-strategy` — The `pre_tables` + `ALTER TABLE ADD COLUMN` pattern used across `_init_schema`; consider how it would handle a rollback or a required-column rename.
- [file] `tests/test_storage.py` — Shows the round-trip and migration scenarios this class is expected to satisfy, and case-specific behavior like `next_nogood_id` handling.

---

## Beliefs

- `save-is-atomic` — `save` performs every write inside `with self.conn:`, so any raised exception rolls back the entire clear-and-rewrite.
- `is-new-is-checked-before-connect` — `_is_new` is computed before `sqlite3.connect` because connecting would otherwise create the file and flip the value to `False`.
- `init-schema-migrates-legacy-databases` — `_init_schema` adds missing `nodes`/`justifications` columns and rebuilds `nodes_fts` when its tokenizer differs from `porter unicode61`.
- `save-preserves-external-tags-and-sources` — `save` snapshots `node_tags`/`node_sources` before clearing and re-inserts rows for nodes still in `network.nodes`, so `add_tags`/`add_source` writes survive the rewrite.
- `load-bypasses-add-node` — `load` writes directly into `network.nodes` and then calls `_rebuild_dependents`, deliberately avoiding the side effects of `Network.add_node`.
- `proposals-schema-is-not-initialized-by-storage` — `PROPOSALS_SCHEMA` is declared in the module but `Storage._init_schema` only executes `SCHEMA`, so `Storage` alone does not create the `proposals` table.
