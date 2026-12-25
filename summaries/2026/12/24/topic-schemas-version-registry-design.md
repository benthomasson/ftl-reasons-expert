---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: How to replace structural introspection in `_init_schema` with an ordered version → migration-function registry

# Replacing `_init_schema`'s Structural Introspection with a Version → Migration-Function Registry

## 1. What `_init_schema` does today

`Storage.__init__` (`reasons/storage.py`, ≈line 148) opens the SQLite file, sets `journal_mode=WAL` and `foreign_keys=ON`, and calls `self._init_schema()` at **line 156**. The method (defined at **line 158**, body ≈159–238) answers one question — *"what shape is this database in, and what does it need?"* — using **four structural probes** instead of a recorded version:

| Probe | Location (≈) | What it gates |
|---|---|---|
| `pre_tables` — snapshot of `sqlite_master` taken **before** `executescript(SCHEMA)` | 160–162 | Data backfills: `"node_tags" not in pre_tables` (≈191), `"node_sources" not in pre_tables` (≈202) as proxies for "this DB predates the feature" |
| `cols` — `PRAGMA table_info(nodes)` | 166 | `ALTER TABLE ADD COLUMN` for `source_url`, the five timestamps, `supporting_justification`, and (≈184) `text_hash` |
| `fts_sql` — reads the stored DDL of `nodes_fts` and substring-matches `tokenize='porter unicode61'` | 176–179 | Drop + rebuild + repopulate the FTS index (fixes releases up to 0.59.0) |
| `j_cols` — `PRAGMA table_info(justifications)` | 186 | `ALTER TABLE ADD COLUMN content_hash` |

Then the two backfills run, and finally `if self._is_new:` seeds `network_meta` with `schema_version` = `SCHEMA_VERSION` (imported from `reasons/metadata.py`) — note the irony: **a version record already exists in the schema and is never read**. Migration decisions come entirely from introspection.

## 2. Why this is worth replacing

- **Runs on every open.** `Storage()` construction triggers all four probes plus a pile of conditional DDL every time — there is no record of what has already been applied.
- **Implicit ordering, no atomicity.** `cols` is snapshotted once (≈166) before any ALTERs; `commit()` fires mid-method at ≈183, ≈201, ≈223. A crash leaves a half-migrated DB with no trace of what ran.
- **Heuristics, not facts.** Substring-matching stored DDL is a *guess* about history; a version number *is* the history.
- **Duplicated backend.** `reasons/pg.py:init_db` repeats the same disease against `information_schema.columns` (checking `source_url`, `updated_at`, `reviewed_at`, `verified_at`, `retracted_at` then `ALTER TABLE rms_nodes ADD COLUMN ...`), so two backends drift independently.

## 3. The target: ordered version → migration-function registry

The registry is a mapping from **version integers** to **functions**, applied in ascending order until the DB reaches the target version. Three pieces:

### 3.1 A version marker that owns the truth: `PRAGMA user_version`

Prefer SQLite's built-in `user_version` (a 32-bit int in the DB header) over a table row, because:

- It **survives `save()`** — `save()` (≈241) does `DELETE FROM network_meta` and drops/recreates `nodes_fts`, so a table-stored marker gets rewritten on every save; a header value does not.
- It's readable **before any table exists**.
- It's **transactional**: a `PRAGMA user_version = N` issued in the same transaction as the migration's DDL makes "structural change + version bump" atomic (SQLite DDL participates in transactions).

Keep writing `network_meta['schema_version']` for display/compat if other code reads it.

### 3.2 The registry — `reasons/migrations.py`

```python
"""Ordered schema migrations for the SQLite backend.

MIGRATIONS[i] = (version, fn) upgrades a database from version-1 to
version. Versions are strictly increasing, append-only, never renumbered.
"""

MigrationFn = Callable[[sqlite3.Connection], None]

def m_add_source_url(conn): 
    conn.execute("ALTER TABLE nodes ADD COLUMN source_url TEXT DEFAULT ''")

def m_add_node_timestamps(conn):
    for col in ("created_at", "updated_at", "reviewed_at", "verified_at", "retracted_at"):
        conn.execute(f"ALTER TABLE nodes ADD COLUMN {col} TEXT DEFAULT ''")

def m_rebuild_fts_tokenizer(conn):        # the 0.59.0 tokenizer fix
    conn.execute("DROP TABLE nodes_fts")
    conn.execute(FTS_CREATE)
    conn.execute("INSERT INTO nodes_fts (id, text) SELECT id, text FROM nodes")

def m_create_node_tags(conn):             # owns its CREATE TABLE *and* backfill
    conn.execute(CREATE_NODE_TAGS_SQL)
    conn.execute(CREATE_NODE_TAGS_INDEX_SQL)
    for nid, meta_json in conn.execute("SELECT id, metadata_json FROM nodes").fetchall():
        ...

MIGRATIONS: list[tuple[int, MigrationFn]] = [
    (2, m_add_source_url),
    (3, m_add_node_timestamps),
    (4, m_add_supporting_justification),
    (5, m_rebuild_fts_tokenizer),
    (6, m_add_text_hash),
    (7, m_add_justification_content_hash),
    (8, m_create_node_tags),
    (9, m_create_node_sources),
]
TARGET_VERSION = MIGRATIONS[-1][0]
```

Key conceptual win: **the guards disappear**. Today every ALTER is wrapped in a membership check; in the registry, version ordering *guarantees* each function runs exactly once, so the function body is unconditional. The guard moves from runtime structure inspection to compile-time list ordering.

### 3.3 The runner

```python
def run_migrations(conn: sqlite3.Connection) -> int:
    current = conn.execute("PRAGMA user_version").fetchone()[0]
    applied = 0
    for version, migrate in MIGRATIONS:
        if version <= current:
            continue
        conn.execute("BEGIN IMMEDIATE")
        try:
            migrate(conn)
            conn.execute(f"PRAGMA user_version = {int(version)}")  # PRAGMA can't be parameterized
        except Exception:
            conn.execute("ROLLBACK")
            raise
        else:
            conn.execute("COMMIT")
        applied += 1
    return applied
```

### 3.4 Rewritten `_init_schema`

```python
def _init_schema(self) -> None:
    if self._is_new:
        self.conn.executescript(BASELINE_SCHEMA)          # today's SCHEMA + EMBEDDINGS_SCHEMA
        self.conn.execute(f"PRAGMA user_version = {TARGET_VERSION}")
        self._seed_meta()                                  # the current `if self._is_new:` block
    else:
        self._bootstrap_legacy_version()                   # one-time sniff, §5
        run_migrations(self.conn)
    self.conn.commit()
```

New-DB fast path already exists (`self._is_new` at ≈150). Opening a current DB becomes two PRAGMA reads and zero probes.

## 4. Mapping current blocks → migrations

| Current block (≈line) | Registry entry |
|---|---|
| `pre_tables` snapshot (160) | **deleted** — replaced by `user_version` |
| `executescript(SCHEMA)` / `EMBEDDINGS_SCHEMA` (163–164) | baseline, new-DB fast path only |
| `source_url` guard + ALTER (166–168) | `m_add_source_url` |
| timestamps loop (169–171) | `m_add_node_timestamps` |
| `supporting_justification` (172–173) | `m_add_supporting_justification` |
| FTS DDL sniff + rebuild (174–183) | `m_rebuild_fts_tokenizer` |
| `text_hash` (184–185) | `m_add_text_hash` |
| `content_hash` (186–188) | `m_add_justification_content_hash` |
| `node_tags` gate + backfill (189–201) | `m_create_node_tags` — migration owns its DDL *and* backfill |
| `node_sources` gate + backfill (202–223) | `m_create_node_sources` |
| `if self._is_new:` meta seeding (225–237) | stays in `_init_schema` — it's initialization, not migration |

## 5. Legacy bootstrap: demote the introspection, don't delete it

A pre-registry DB has `user_version == 0` but real tables. Two options:

1. **Full decomposition** — the bootstrap sniffs each historical state (has `text_hash`? has `node_tags`?) to pick a starting version, then the clean chain runs. Preserves per-step history, more work.
2. **Strangler (recommended first step)** — migration #1 is `m_legacy_import` that runs today's entire guarded block *verbatim, once*, then stamps `user_version = TARGET_VERSION`. The existing guards are all no-ops on current DBs, so this is safe, and after it runs the DB is never introspected again.

Either way, introspection is demoted from "the mechanism, executed on every open" to "a one-time importer for pre-registry databases."

## 6. SQLite mechanics to get right

- `executescript()` **implicitly commits** any pending transaction — avoid it inside migrations; use individual `execute()` calls.
- Python's legacy `sqlite3` auto-begins transactions only for DML, not DDL — use explicit `BEGIN`/`COMMIT` as in the runner.
- `PRAGMA user_version = ?` cannot be parameterized; f-string an int you control.
- The backfill INSERTs into `node_tags`/`node_sources` reference `nodes(id)` — fine under `foreign_keys=ON` since they copy existing IDs.
- Note `save()` drops/recreates `nodes_fts` on every save, so the FTS migration only affects load paths of stale DBs.

## 7. The `pg.py` twin

`PgApi.init_db` needs the same treatment: a `schema_migrations(version, applied_at)` table replaces `user_version` (Postgres has no equivalent), with the same ordered registry and per-step transaction (Postgres DDL is also transactional). One real design question first: `rms_network_meta` is keyed `(key, domain_id)` — is schema version **per-database or per-domain** in multi-tenant deployment? Answer that before porting.

## 8. How to test it

Follow the house style in `tests/test_migrate_defeaters.py` (build via public `api`, mutate, migrate, assert):

- **Fresh == migrated**: compare `sqlite_master` and `PRAGMA table_info` dumps of a baseline-created DB vs. a fully migrated legacy DB.
- **Idempotence**: second `run_migrations` call applies 0.
- **Crash safety**: monkeypatch migration *k* to raise → assert `user_version == k-1` and structure rolled back.
- **Legacy fixtures**: hand-build DBs in each historical shape (no `source_url`; old-tokenizer FTS DDL; no `node_tags`) — the old heuristics' expectations become tests instead of runtime code.

## 9. Gaps in the observations

- `SCHEMA_VERSION`'s value/type in `reasons/metadata.py` is unknown — needed to map releases to integer versions.
- `reasons/storage.py` lines 300–516 weren't read: where `PROPOSALS_SCHEMA` (defined ≈117–142, never executed in visible `_init_schema`) is applied, how `save()` rebuilds `network_meta`, and who reads `schema_version`.
- Several search results contradict the file content: `[Mm]igrat` and `PRAGMA|ALTER TABLE|...` returned 0 matches despite obvious hits, and `locate_init_schema_definition` found 0 definitions though the def exists at line 158. Treat those as stale; `read_storage_module` is ground truth here.

## Topics to Explore

- [file] `reasons/metadata.py` — Defines `SCHEMA_VERSION` and `build_meta`; you need its type/value to map release versions to integer migration versions and to understand how `save()` rewrites `network_meta`.
- [file] `reasons/storage.py` (lines 300–516) — The unread remainder: where `PROPOSALS_SCHEMA` is executed, how `save()` restores tags/sources/meta, and any read paths that consume `schema_version`.
- [function] `reasons/pg.py:init_db` — The PostgreSQL twin of `_init_schema`; porting the registry requires deciding per-database vs. per-domain version storage given the `(key, domain_id)` meta key.
- [function] `reasons/api.py:migrate_retract_to_defeaters` — The project's existing migration-function ergonomics (dry_run, node_ids filters, migrated/skipped/errors result dicts) worth matching in registry function signatures.
- [general] `sqlite-user-version-mechanics` — Transactionality of `PRAGMA user_version`, `executescript`'s implicit commit, and Python `sqlite3` DDL/transaction quirks the migration runner must handle.

## Beliefs

- `storage-construction-runs-init-schema` — `Storage.__init__` calls `_init_schema()` (reasons/storage.py:156) on every construction, so all schema introspection and conditional migrations execute on every database open, not once per database lifetime.
- `schema-version-key-is-write-only` — `_init_schema` seeds `network_meta['schema_version']` from `reasons.metadata.SCHEMA_VERSION` only when `self._is_new` is true, and nothing in the observed code reads it to decide migrations; decisions rely entirely on `PRAGMA table_info`/`sqlite_master` inspection.
- `save-rewrites-network-meta` — `Storage.save()` deletes every `network_meta` row and drops/recreates `nodes_fts`, so a migration version stored in those tables is rewritten on save, while `PRAGMA user_version` would persist.
- `pg-init-db-duplicates-migration-introspection` — `reasons/pg.py:init_db` mirrors the SQLite pattern by probing `information_schema.columns` and issuing `ALTER TABLE rms_nodes ADD COLUMN` for `source_url` and the four timestamp columns.
- `defeater-migration-supports-dry-run` — `api.migrate_retract_to_defeaters` is an opt-in data migration supporting `dry_run` and `node_ids` filters, returning `migrated`/`skipped`/`errors` lists, per `tests/test_migrate_defeaters.py`.
