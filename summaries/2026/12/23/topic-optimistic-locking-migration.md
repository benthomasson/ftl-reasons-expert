---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Migration + backfill plan for adding a `version` column across SQLite and PostgreSQL

# Migration + Backfill Plan: Adding a `version` Column (SQLite + PostgreSQL)

## TL;DR

This is greenfield work. The codebase has **no schema-migration machinery** (zero hits for `ALTER TABLE`, `PRAGMA table_info`, `add_column`) and **no existing `version` column** (zero hits). What it *does* have is two command patterns we should mirror: a data-migration command (`migrate_retract_to_defeaters`) and a backfill command (`backfill-hashes`). The plan: add idempotent, transactional check-then-`ALTER` logic to both `reasons/storage.py` and `reasons/pg.py`, let the column default do the backfill (no separate backfill pass needed for a pure-SQL default), and wire it through `api.py` and `cli.py` following the established contracts.

## Two grep results to interpret carefully

1. **`version` → 0 matches.** This is a *lowercase* match count. `reasons/storage.py`'s imports show it pulls `SCHEMA_VERSION` and `build_meta` from the `metadata` module — so a schema-version **constant** exists; what doesn't exist is a per-row `version` **column**. The greps were likely case-sensitive.
2. **`migrate` → 0 matches, yet `api.migrate_retract_to_defeaters` clearly exists** (exercised throughout `tests/test_migrate_defeaters.py`). The migration-machinery grep was evidently scoped to the storage layers, not `api.py`/`tests/`. The correct reading: **no schema-migration machinery in the persistence layers, but a data-migration command precedent exists at the API layer.**

## Current state

| Concern | Status |
|---|---|
| `version` column | Doesn't exist anywhere |
| Schema migration framework | Doesn't exist — must be built |
| Schema version constant | `SCHEMA_VERSION` imported by `reasons/storage.py` from `metadata` |
| SQLite layer | `reasons/storage.py` (imports `sqlite3`, `json`, `Node`/`Justification`/`Nogood`, `Network`) |
| PostgreSQL layer | `reasons/pg.py` (contents **not captured** in observations) |
| Back-compat shims | `reasons_lib/storage.py` and `reasons_lib/pg.py` are 3-line star-import shims — new symbols auto-re-export, no edits needed |

## Patterns the repo already establishes

**Migration command contract** (from `tests/test_migrate_defeaters.py`):
- API function takes `dry_run`, `node_ids`, `db_path`; returns a dict with `"migrated"`, `"skipped"`, `"errors"` keys — it never raises; failures go in `errors` (`test_error_on_missing_node`).
- Dry run reports candidates without touching the DB (`test_dry_run`).
- Idempotent-ish behavior: nodes without the target condition are `skipped`, not errors (`test_skip_no_retract_reason`).

**Backfill command contract** (from `backfill-hashes`):
- Core logic in `reasons/merkle.py:130` (`def backfill_hashes(net):` — takes a *Network*), facaded by `reasons/api.py:2915` (`def backfill_hashes(db_path: str = DEFAULT_DB) -> dict:` loads the net and delegates at line 2919).
- CLI wiring trio: handler `cmd_backfill_hashes` (`cli.py:1277`), subparser registration (`cli.py:3895–3896`), dispatch-table entry (`cli.py:4423`).
- Reporting distinguishes backfilled vs. re-hashed with counts (`cli.py:1122–1129`), and sibling commands hint at it (`cli.py:1266`: *"run 'reasons backfill-hashes' to compute"*).
- **Critical constraint:** `cli.py:1278` calls `_require_sqlite(args, "backfill-hashes")` — the existing backfill command is **SQLite-only**. A cross-backend migration cannot reuse this guard.

**Cautious backfill semantics** (from `check_stale.py:599`): pinned-hash backfills are opt-in (flag-gated per `test_no_backfill_without_flag`, `test_check_stale_pinned_lines.py:220`) and conditional (`test_no_backfill_when_file_changed`, line 225). If `version` interacts with hash verification, respect this precedent: never silently bump versions.

## The plan

### Step 0 — Pin down what `version` means
The observations don't state the intended semantics (optimistic locking? content revision for Merkle mutation detection? row-format version?). This determines the default and the backfill rule. Assume "content revision counter, initial value 1" below.

### Step 1 — DDL for fresh databases
Add `version INTEGER NOT NULL DEFAULT 1` to the `CREATE TABLE` in **both** `reasons/storage.py` and `reasons/pg.py`, so `api.init_db()` produces the new schema from day one and the migration only serves pre-existing DBs. (Table names aren't in the observations — I'm assuming a `nodes` table; confirm against the actual DDL.)

### Step 2 — Idempotent migration for existing databases
Per-backend, check-then-ALTER, wrapped in a transaction (both engines support transactional DDL, which aligns with CLAUDE.md's ACID design decision):

```python
# reasons/storage.py (SQLite) — no IF NOT EXISTS for columns, so PRAGMA check:
cols = {row[1] for row in conn.execute("PRAGMA table_info(nodes)")}
if "version" not in cols:
    conn.execute("ALTER TABLE nodes ADD COLUMN version INTEGER NOT NULL DEFAULT 1")
```

```sql
-- reasons/pg.py (PostgreSQL) — one statement suffices (9.6+):
ALTER TABLE nodes ADD COLUMN IF NOT EXISTS version INTEGER NOT NULL DEFAULT 1;
```

Notes: SQLite requires a non-NULL default when adding a `NOT NULL` column (satisfied); SQLite doesn't physically rewrite pre-existing rows — they read back the default until touched. PG ≥11 uses a metadata-only "fast default" (no table rewrite); older PG rewrites the table — check your minimum version.

### Step 3 — Backfill
With `DEFAULT 1`, **the ALTER *is* the backfill** — existing rows read as version 1 in both engines, inside the same transaction. This differs from `backfill-hashes` for a reason worth internalizing: Merkle backfill needed a separate command because it requires Python-side computation over the network (`merkle.py:130` operates on a `Network` object). A version backfill is pure SQL. Only if version semantics require computation (e.g., "set version = 1 only for nodes whose hash verifies") do you need a separate `backfill-versions` command — in which case copy the `backfill-hashes` shape exactly, minus `_require_sqlite`.

### Step 4 — API + CLI wiring
- `api.py`: `migrate_add_version(db_path=DEFAULT_DB, dry_run=False) -> dict` returning `{"migrated", "skipped", "errors"}` per the `migrate_retract_to_defeaters` contract.
- `cli.py`: handler (do **not** use `_require_sqlite` — this must reach `reasons/pg.py` too), subparser registration near line 3895, dispatch entry near line 4423.
- Bump `SCHEMA_VERSION` in the `metadata` module and gate the migration on it if it's persisted anywhere (unknown — see gaps).

### Step 5 — Tests
Create `tests/test_migrate_version.py` mirroring `test_migrate_defeaters.py`: dry run mutates nothing, second run reports skipped (idempotency), fresh DBs already have the column, existing rows report `version == 1`. Use `tmp_path` + `api.*` calls only, matching house style. Run via `uv run --extra test pytest tests/ -v` (211 tests currently — keep the convention).

## Gaps in the observations

1. **`reasons/storage.py` DDL** — only imports were captured; we don't have `CREATE TABLE` statements, table names, or column types.
2. **`reasons/pg.py` contents** — entirely unknown. Does it mirror `storage.py`'s interface? How are connections managed? The plan assumes parity; verify.
3. **The `metadata` module** — `SCHEMA_VERSION`/`build_meta` are imported but their definition and whether the version is *persisted* (DB, exports) is unknown, which determines whether it can gate migrations.
4. **PG dispatch** — how `cli.py`/`api.py` route to PostgreSQL (the `_require_sqlite` guard implies `args` carries backend info, but the PG path isn't shown).
5. **PG test coverage** — CLAUDE.md's test list contains no PostgreSQL test file; the PG half of this migration may be untestable without new infrastructure.

## Topics to Explore

- [file] `reasons/storage.py` — Contains the SQLite `CREATE TABLE` DDL (not captured in observations); you need it to know the real table names and where to add `version`.
- [file] `reasons/pg.py` — The PostgreSQL layer, completely absent from the observations; its interface parity with `storage.py` determines whether the migration can be symmetric.
- [function] `reasons/api.py:migrate_retract_to_defeaters` — The migration-command precedent (dry_run, node_ids, migrated/skipped/errors contract) your new command should mirror.
- [file] `reasons/metadata.py` — Home of `SCHEMA_VERSION` and `build_meta` (imported by `storage.py`); the natural anchor for gating a schema bump, if the version is persisted.
- [general] `postgres-parity-testing` — CLAUDE.md lists no PG test file; determine how (or whether) PostgreSQL paths are tested before writing the PG half of the migration.

## Beliefs

- `repo-lacks-schema-migration-machinery` — No `ALTER TABLE`, `PRAGMA table_info`, or `add_column` calls exist in the storage layers; adding a column requires building the migration from scratch.
- `backfill-hashes-command-requires-sqlite` — The `backfill-hashes` CLI command is gated by `_require_sqlite` (cli.py:1278), so its entry point cannot serve PostgreSQL.
- `migrate-retract-to-defeaters-defines-result-contract` — `api.migrate_retract_to_defeaters` returns a dict with `migrated`/`skipped`/`errors` keys, supports `dry_run` and `node_ids`, and reports failures rather than raising (tests/test_migrate_defeaters.py).
- `storage-imports-schema-version-constant` — `reasons/storage.py` imports `SCHEMA_VERSION` and `build_meta` from the `metadata` module, the natural gate for a schema-version bump.
- `reasons-lib-shims-auto-re-export` — `reasons_lib/storage.py` and `reasons_lib/pg.py` are star-import shims, so new functions added to `reasons/storage.py` and `reasons/pg.py` are re-exported without editing the shims.
