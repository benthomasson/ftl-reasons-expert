---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Line 229 in reasons/storage.py

# `reasons/storage.py:229` — `("schema_version", SCHEMA_VERSION),`

Line 229 is a tuple literal inside `_init_schema()`. It is the first entry of a four-element list that seeds the `network_meta` key-value table when `Storage` is constructed against a database file that did not previously exist. Everything below explains that line, its enclosing block (lines 225–238), and its downstream consequences.

## 1. Purpose

The block stamps a **freshly created** SQLite database with four metadata rows: `schema_version`, `project_name`, `created_at`, and `updated_at`. Line 229 specifically records `SCHEMA_VERSION` — a constant imported from `reasons/metadata.py` — into the database itself.

Two reasons this exists:

- **Provenance**: the database carries a record of which schema revision created it. Any consumer (`load()`, CLI tooling, a human inspecting the DB) can query `network_meta` to learn this.
- **Round-trip fidelity**: `load()` copies all `network_meta` rows into `network.meta`, and `save()` uses `meta.setdefault("schema_version", SCHEMA_VERSION)` — so the value loaded from disk survives subsequent saves.

An important nuance: **nothing in this file branches on `schema_version` to choose migrations**. The migration logic is *structural* — `PRAGMA table_info` for missing columns, `pre_tables` for missing tables. The stamp is bookkeeping, not an active migration gate.

## 2. Contract

**Preconditions:**
- `network_meta` exists — guaranteed because `executescript(SCHEMA)` ran earlier in `_init_schema` with `CREATE TABLE IF NOT EXISTS network_meta`.
- `self._is_new` was computed in `__init__` as `not self.db_path.exists()` **before** `sqlite3.connect(...)` — connect creates the file, so the ordering is load-bearing.
- `self.conn` is a live connection (WAL journaling, `foreign_keys=ON`).

**Postconditions:**
- If `_is_new`: `network_meta` contains the four rows; `created_at == updated_at` (same `now` value).
- If not `_is_new`: this block leaves `network_meta` completely untouched.

**Invariants:**
- `network_meta.key` is the PRIMARY KEY; `OR IGNORE` means the seeding never overwrites an existing key.
- The `schema_version` row equals the code's `SCHEMA_VERSION` at DB-creation time.

**Type-system-unenforced assumptions:**
- `SCHEMA_VERSION` must be SQLite-bindable and TEXT-coercible (str or int). A non-adaptable object would raise at parameter binding.
- Each list element must be exactly a 2-tuple — the `for key, val in [...]` unpack would raise `ValueError` otherwise.

## 3. Parameters

The line is a tuple, so the "inputs" are the loop variables and the attributes the block reads:

- **`SCHEMA_VERSION`** — from `reasons/metadata.py` (not shown here; treat as a version scalar, likely a string or int). The column is `TEXT`, so SQLite's TEXT affinity converts numerics to text on storage. Note the asymmetry: `_init_schema` binds it raw, while `save()` applies `str(val)` before inserting.
- **`project_name`** — `self._project_name or self.db_path.stem`. The constructor parameter defaults to `""`; any falsy value falls back to the filename without its suffix. Two DBs named `net.db` in different directories both get project_name `"net"`.
- **`now`** — `datetime.now(timezone.utc).isoformat(timespec="seconds")`, e.g. `"2026-01-20T14:33:07+00:00"`. Second precision means two DBs created in the same second share `created_at`; consumers must not assume uniqueness.
- **`self._is_new`** — the gate. Edge case: a pre-existing *empty* file (even 0 bytes) flips `_is_new` to `False`, so seeding is skipped and `network_meta` stays empty until the first `save()`.

## 4. Return Value

The tuple evaluates to `("schema_version", <SCHEMA_VERSION>)` and is destructured by the loop. `_init_schema()` returns `None` implicitly; the observable output is one inserted row. The caller (`__init__`) handles nothing — there is nothing to handle.

## 5. Algorithm

Step-by-step for the enclosing block:

1. Earlier in `_init_schema`: snapshot `pre_tables`, run `executescript(SCHEMA)` (creates `network_meta` among everything else) and `EMBEDDINGS_SCHEMA`, then structural migrations (ALTER TABLE, FTS tokenizer rebuild, `node_tags`/`node_sources` backfill). On a new DB, every migration is a no-op.
2. Line 225: `if self._is_new:` — restricts seeding to first creation.
3. Line 226: compute `now` (UTC, second precision).
4. Line 227: resolve `project_name` with the stem fallback.
5. Lines 228–233: build the literal list; **line 229 is element 0**, the `schema_version` pair.
6. Lines 234–237: for each pair, one parameterized `INSERT OR IGNORE INTO network_meta (key, value)`.
7. Line 238: unconditional `self.conn.commit()` — commits the seeding and any pending migration writes.

The `OR IGNORE` is defensive: on a genuinely new DB the table is provably empty, so it always inserts. Contrast with `save()`, which uses `INSERT OR REPLACE` after `DELETE FROM network_meta` because it is the authoritative rewrite; init-time seeding encodes "never clobber existing meta."

## 6. Side Effects

- One row inserted per list element (four total), committed at line 238.
- This lives inside `_init_schema`, which as a whole creates tables, indexes, and an FTS5 virtual table, enables WAL (creating potential `.db-wal`/`.db-shm` siblings), and may rebuild the FTS index on upgraded databases.
- No external I/O; all effects are local to the SQLite file.

## 7. Error Handling

- **No try/except here** — exceptions propagate through `_init_schema` → `__init__` → caller.
- `sqlite3.IntegrityError` on duplicate key is suppressed by `OR IGNORE` (unreachable on a new DB).
- A missing `network_meta` would raise `sqlite3.OperationalError`; prevented only by the earlier `executescript(SCHEMA)`, not by this block.
- A non-bindable `SCHEMA_VERSION` raises `sqlite3.InterfaceError` at binding time.
- Contrast: `load()` wraps its `network_meta` read in `try/except Exception: pass` for legacy DBs; the write path has no such tolerance.

## 8. Usage Patterns

Never invoked directly — it runs from `Storage.__init__`. Typical flow: `Storage(path, project_name)` then `save(network)` or `load()`.

Caller obligations and subtleties:

- **Don't pre-create an empty file** at `db_path` if you want the seeding to run.
- A **legacy upgraded DB** (file exists, pre-dating `network_meta`) gets an empty table; its first `save()` stamps the *current* `SCHEMA_VERSION` via `setdefault` — not the version that originally created it. The stamp means "version at creation, or version at first save for legacy DBs."
- `save()`'s fallback for `project_name` is always `self.db_path.stem` — it **ignores** `self._project_name`, which only influences this seeding block. That's an inconsistency worth knowing about.

## 9. Dependencies

- `reasons.metadata.SCHEMA_VERSION` — the stamped value's source. (`build_meta` is imported alongside but never used in this file — likely a re-export or vestige.)
- stdlib: `sqlite3`, `datetime`/`timezone`, `pathlib.Path`.
- The `network_meta` DDL inside the module-level `SCHEMA` string (`key TEXT PRIMARY KEY, value TEXT NOT NULL`).

---

## Topics to Explore

- [file] `reasons/metadata.py` — Defines `SCHEMA_VERSION` and `build_meta`; the authoritative source of the value being stamped here
- [function] `reasons/storage.py:save` — Rewrites `network_meta` with `INSERT OR REPLACE` and `setdefault` semantics that preserve the loaded `schema_version` across saves
- [function] `reasons/storage.py:load` — Reads `network_meta` back into `Network.meta` (skipping `next_nogood_id`), completing the round-trip this line begins
- [function] `reasons/storage.py:_init_schema` — The enclosing method: structural, column-existence-driven migrations that never consult the `schema_version` row
- [general] `schema-versioning-strategy` — Why this codebase gates migrations on structure rather than version numbers, and what breaks if the stamp and reality diverge

## Beliefs

- `schema-version-seeded-only-when-file-absent` — The four `network_meta` rows are written only if `db_path` did not exist at `Storage` construction time.
- `is-new-computed-before-connect` — `_is_new` is captured before `sqlite3.connect`, which would otherwise create the file and make the check always false.
- `created-at-equals-updated-at-at-creation` — On a new DB, `created_at` and `updated_at` are identical because both bind the same `now` value.
- `save-preserves-loaded-schema-version` — `save()` uses `meta.setdefault("schema_version", SCHEMA_VERSION)`, so a value loaded from disk takes precedence over the code's current constant.
- `migrations-ignore-schema-version` — `_init_schema` decides migrations from `PRAGMA table_info` and `pre_tables`, never from the `schema_version` row this line writes.
