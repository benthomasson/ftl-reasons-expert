---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Function: __init__ in reasons/storage.py

## `Storage.__init__`

### Purpose
Initializes a `Storage` instance for SQLite-backed `Network` persistence. It normalizes the database path, records whether the database file existed before opening, stores the optional project name, opens the SQLite connection, applies required connection-level PRAGMAs, and then calls `_init_schema()` to create/migrate the schema.

This constructor exists so every `Storage` method can assume it has an open SQLite connection with foreign keys enabled and a schema compatible with the current code.

### Contract
- **Preconditions**
  - `db_path` must be acceptable to `pathlib.Path`.
  - For file-backed databases, the parent directory must already exist. `sqlite3.connect()` creates the database file, but it does not create missing parent directories.
  - The process must have permission to open/create the database path.
  - If the file already exists, it should be a valid SQLite database or an empty file. `_init_schema()` attempts to migrate older schemas, but it does not handle arbitrary non-SQLite files.
  - `project_name` is expected to be a string. It is not validated at runtime.

- **Postconditions**
  - `self.db_path` is a `Path`.
  - `self._is_new` is a boolean indicating whether `self.db_path` did **not** exist immediately before `sqlite3.connect()`.
  - `self._project_name` stores the given project name.
  - `self.conn` is an open `sqlite3.Connection`.
  - `PRAGMA journal_mode=WAL` has been executed.
  - `PRAGMA foreign_keys=ON` has been executed for this connection.
  - `_init_schema()` has run, creating tables/indexes and applying migrations.
  - For a newly created file-backed database, `_init_schema()` inserts initial `network_meta` rows including `schema_version`, `project_name`, `created_at`, and `updated_at`.

- **Invariants**
  - Until `close()` is called, `self.conn` is expected to remain usable.
  - `PRAGMA foreign_keys=ON` applies only to this connection, not to future connections to the same database.
  - The caller owns the connection lifecycle and must call `Storage.close()`.

### Parameters
- `db_path: str | Path`
  - The SQLite database file path.
  - Converted to `Path(db_path)` before use.
  - Edge cases:
    - Relative paths are accepted.
    - A missing parent directory causes `sqlite3.connect()` or the subsequent PRAGMA/schema work to fail.
    - A directory path is not valid as a SQLite database path.
    - Special SQLite names/URIs such as `:memory:` are not explicitly modeled by the `Path.exists()` check, so `_is_new` may not reflect SQLite’s actual behavior for those names.
    - A pre-existing empty file has `self._is_new == False` even though the schema is new. In that case `_init_schema()` creates tables but does not run the `if self._is_new:` metadata initialization block.

- `project_name: str = ""`
  - Optional project name stored in `network_meta` when the database is first created.
  - If empty and `self._is_new` is true, `_init_schema()` falls back to `self.db_path.stem`.
  - Ignored for existing databases in the constructor’s `_init_schema()` call.
  - Note: `save()` does not consult `self._project_name`; it uses `network.meta` and falls back to `self.db_path.stem`. So `_project_name` only directly affects the initial metadata insertion for a new database.

### Return Value
`__init__` implicitly returns `None`, as required for Python constructors. The caller receives a constructed `Storage` instance.

If any exception occurs during path conversion, connection opening, PRAGMA execution, or schema initialization, the instance construction fails and the exception propagates. There is no explicit cleanup/close of a partially initialized connection.

### Algorithm
1. Convert `db_path` to a `Path` and store it as `self.db_path`.
2. Check whether `self.db_path` exists **before** SQLite is opened. This is important because `sqlite3.connect()` creates a missing database file. Store the negation in `self._is_new`.
3. Store `project_name` in `self._project_name`.
4. Open a SQLite connection using `sqlite3.connect(str(self.db_path))`.
5. Execute `PRAGMA journal_mode=WAL` to attempt to switch file-backed databases to WAL journaling. The returned result row is ignored.
6. Execute `PRAGMA foreign_keys=ON` so SQLite enforces foreign key constraints for this connection.
7. Call `self._init_schema()`.
   - `_init_schema()` records which tables existed before running `SCHEMA`.
   - Executes `SCHEMA` to create tables, indexes, and the FTS5 virtual table.
   - Applies column migrations to `nodes` and `justifications`.
   - Populates `node_tags` and `node_sources` when those tables appear to be newly added.
   - If `self._is_new` is true, inserts initial `network_meta` rows.
   - Commits at the end.

### Side Effects
- May create the SQLite database file if it does not exist and the parent directory exists.
- May create WAL sidecar files such as `-wal` and `-shm`, depending on SQLite activity and journaling mode.
- Changes persistent journal mode to WAL for file-backed databases, if possible.
- Enables foreign-key enforcement for the current connection.
- Creates tables, indexes, and an FTS5 virtual table.
- May alter existing tables to add missing columns.
- May populate `node_tags` and `node_sources` from existing node metadata during migration.
- May insert initial `network_meta` rows for a new database.
- Commits schema/migration changes inside `_init_schema()`.
- Leaves an open SQLite connection owned by the `Storage` instance.

### Error Handling
There is no `try/except` in `__init__`. Errors propagate directly to the caller.

Possible exceptions include:
- `TypeError` / `ValueError` from invalid `Path` conversion.
- `sqlite3.OperationalError` if the database cannot be opened, the parent directory is missing, permissions are insufficient, the path is a directory, the database is locked, WAL mode is unsupported, or the database is read-only.
- `sqlite3.DatabaseError` if an existing file is not a valid SQLite database.
- Exceptions from `_init_schema()`, including `sqlite3.OperationalError`, `sqlite3.DatabaseError`, and `json.JSONDecodeError` if existing `metadata_json` values are malformed during migration.
- No explicit rollback or connection close occurs on failure. A partially initialized connection may be left for garbage collection if an exception happens after `sqlite3.connect()`.

### Usage Patterns
Typical usage:

```python
storage = Storage("path/to/network.db", project_name="my-project")
try:
    network = storage.load()
    # mutate network
    storage.save(network)
finally:
    storage.close()
```

Caller obligations:
- Ensure the database parent directory exists.
- Call `close()` when done.
- Avoid sharing the `Storage` connection across threads unless SQLite thread settings are changed; `sqlite3.connect()` uses `check_same_thread=True` by default.
- Pass `project_name` when first creating a database if that metadata matters.
- Do not assume `_is_new` means “database has no schema”; it only means “the path did not exist before `connect()`.”
- If constructing a new `Storage` and later calling `save()` with a fresh `Network`, be aware that `save()` does not use `self._project_name`; it falls back to `self.db_path.stem` when `network.meta` lacks `project_name`.

### Dependencies
- `sqlite3` for the connection and PRAGMAs.
- `pathlib.Path` for path normalization and existence checks.
- `self._init_schema()` for schema creation and migration.
- Indirectly, `_init_schema()` depends on `SCHEMA`, `SCHEMA_VERSION`, `json`, and `datetime`.

### Assumptions Not Enforced by the Type System
- `db_path` points to a normal file path whose parent exists.
- An existing path is either a valid SQLite database or empty.
- `project_name` is a string, though no runtime validation occurs.
- WAL mode is supported by the filesystem.
- The database is used from a single thread by default.
- `_is_new` is a reliable proxy for “new database,” even though an existing zero-byte file produces `_is_new == False`.
- Existing `metadata_json` content is valid JSON during migration.

## Topics to Explore
- [function] `reasons/storage.py:_init_schema` — Shows exactly how schema creation, migrations, `_is_new`, and initial metadata insertion work.
- [function] `reasons/storage.py:save` — Explains how network state is rewritten and why external tags/sources are snapshotted and restored.
- [function] `reasons/storage.py:load` — Covers legacy-column handling and how SQLite rows are reconstructed into `Node`, `Justification`, and `Network` objects.
- [file] `tests/test_storage.py` — Demonstrates expected constructor, migration, save/load, and persistence behavior in tests.
- [general] `sqlite-wal-foreign-keys` — Explores the runtime implications of WAL journaling and per-connection foreign-key enforcement.

## Beliefs
- `new-db-detection-happens-before-connect` — `_is_new` is computed from `self.db_path.exists()` before `sqlite3.connect`, so it means “path absent before connection,” not “database has no schema.”
- `foreign-keys-pragma-is-per-connection` — `PRAGMA foreign_keys=ON` applies only to the current SQLite connection and is not persisted for future connections.
- `journal-mode-wal-is-a-persistent-file-db-setting` — `PRAGMA journal_mode=WAL` attempts to switch file-backed databases to WAL mode and may create `-wal`/`-shm` sidecar files.
- `constructor-triggers-schema-migration` — `__init__` calls `_init_schema`, which creates missing tables and applies column/table migrations to existing databases.
- `constructor-does-not-clean-up-on-failure` — There is no exception handling or explicit `close()` in `__init__`, so a failure after `sqlite3.connect()` can leave the connection unclosed until garbage collection.
