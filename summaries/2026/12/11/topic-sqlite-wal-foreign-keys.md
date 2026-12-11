---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Explores the runtime implications of WAL journaling and per-connection foreign-key enforcement.

## Runtime Implications of `PRAGMA journal_mode=WAL` and `PRAGMA foreign_keys=ON`

Both pragmas are issued from the same two places: the `Storage.__init__` constructor in `reasons/storage.py` (lines 154–155, immediately after `sqlite3.connect` on line 153) and a separate connection setup in `reasons/api.py` (lines 5994–5995). They look symmetric, but they behave very differently at runtime.

### 1. WAL is a persistent property of the database file

`PRAGMA journal_mode=WAL` is **stored in the SQLite file header**. Once `Storage.__init__` (or `api.py:5994`) sets it, the database stays in WAL mode for every future connection until something explicitly switches it back. Consequences:

- **Concurrency**: WAL allows multiple concurrent readers alongside one writer. Readers take a consistent snapshot of the WAL and do not block on `Storage.save()`'s writes; writers are still serialized. For a propagation-heavy workload where reads (`load()`, `_fts_search`, `table_info`) interleave with an occasional `save()`, this is the main benefit.
- **Side files**: WAL introduces `<db>-wal` and `<db>-shm` sibling files. WAL relies on shared memory (`-shm`), so it is **not safe on network filesystems** that don't support `mmap`/shared locking. The code does not check filesystem type.
- **The return value is ignored.** `PRAGMA journal_mode=WAL` returns a row with the *actual* resulting mode. If the switch is refused (e.g. another connection holds a lock during the switch, or the filesystem doesn't support it), SQLite falls back to `delete`, and the code silently never notices — there is no `fetchone()` or assertion at `storage.py:154` or `api.py:5994`.
- **WAL growth from `save()`**: `Storage.save` drops and recreates `nodes_fts` (FTS5) on every call (`storage.py`, inside the `with self.conn:` block). Rebuilding a full-text index on every save produces substantial WAL traffic before checkpointing. Combined with the `DELETE` of the whole `justifications`, `node_tags`, and `node_sources` tables, each `save()` is effectively a bulk rewrite, and that cost is amplified in WAL.
- **`save()` is atomic under WAL**: the `with self.conn:` block makes the drop-recreate-delete-insert sequence a single transaction. Readers see either the pre-save snapshot or the post-save state — never the half-deleted intermediate where `nodes` is empty but `nodes_fts` was rebuilt. This is the property the module docstring ("ACID transactions ensure propagation cascades are atomic") relies on.

### 2. `foreign_keys` is per-connection and non-persistent

Unlike `journal_mode`, `PRAGMA foreign_keys=ON` is **connection-scoped and defaults to OFF**. Every new `sqlite3.connect()` starts with enforcement disabled, so the pragma must be re-issued on every connection. This is exactly why the pattern appears **twice** — once for the `Storage` connection (`storage.py:155`) and once for the separate connection at `api.py:5995`. Consequences:

- **Any connection that omits the pragma silently accepts orphan rows.** `justifications.node_id`, `node_tags.node_id`, and `node_sources.node_id` are declared `REFERENCES nodes(id)`. If some other code path (not shown in these observations) opens a connection without `PRAGMA foreign_keys=ON`, inserts into those tables will not be constrained. Enforcement is not a schema invariant — it is a per-connection opt-in.
- **The `save()` order matters.** In `Storage.save`, deletes happen child-before-parent: `DELETE FROM node_tags`, then `node_sources`, then `justifications`, then `DELETE FROM nodes`. With `foreign_keys=ON`, reversing that order would trigger a `FOREIGN KEY constraint failed` because `nodes` has live dependents (there are no `ON DELETE CASCADE` clauses). This ordering is silently required by the pragma.
- **The pragma does not retroactively validate.** Rows written before a connection turned enforcement on are not checked. After any bulk import or if the pragma was ever missed, a `PRAGMA foreign_key_check` would be needed to find orphans — and no such check exists in `_init_schema`.
- **Proposals are unaffected.** The `PROPOSALS_SCHEMA` at `storage.py` declares `target_id TEXT NOT NULL` with no `REFERENCES` clause, so `foreign_keys=ON` has no effect on the `proposals` table itself. The pragma at `api.py:5995` only matters if that connection also touches `nodes`/`justifications` or another FK-bearing table.
- **`save()` would reject externally-orphaned rows.** Because `Storage.save` deletes `justifications` entirely before deleting `nodes`, a pre-existing orphan justification (`node_id` not in `nodes`) does *not* cause a failure — it is deleted along with everything else. The ordering neutralizes the practical effect of enforcement for this specific operation.

### 3. Interaction and ordering quirks

- `__init__` sets both pragmas **before** `_init_schema()` runs. Since `executescript(SCHEMA)` performs an implicit commit, there is no open transaction when the pragmas execute — satisfying the "cannot set `journal_mode` mid-transaction" rule.
- `foreign_keys=ON` is set *before* any `ALTER TABLE` migrations in `_init_schema` (e.g. `ALTER TABLE nodes ADD COLUMN source_url…`). `ALTER TABLE ADD COLUMN` is not a foreign-key-checking operation, so this is fine, but reordering would matter for other DDL.
- The tests in `tests/test_storage.py` exercise round-trip behavior (`test_save_overwrites`, `test_empty_network`, etc.) but **never assert WAL mode or FK enforcement**. `find_pragma_related_tests` returns zero matches — the runtime properties described here are entirely unverified by the test suite.

### What's missing

The `api.py` connection at line 5994 is not shown in context, so it's unclear whether it targets the same database as `Storage` or a separate proposals database. The `Storage.close()` implementation is also not shown (tests call `store.close()`), so it's unknown whether WAL checkpointing (`PRAGMA wal_checkpoint`) or `-wal`/`-shm` cleanup happens on close.

## Topics to Explore

- [file] `reasons/api.py` — Context around lines 5994–5997; identify which database the connection targets and whether it overlaps with `Storage`.
- [function] `reasons/storage.py:Storage.save` — Verify the exact transaction boundaries of the FTS drop/recreate and how WAL usage scales with network size.
- [function] `reasons/storage.py:Storage.close` — Whether WAL is checkpointed or `-wal`/`-shm` files are cleaned up on shutdown.
- [general] sqlite-wal-filesystem-compatibility — WAL's requirement for shared memory and its failure modes on NFS/overlay filesystems.
- [general] foreign-key-migration-audit — Run `PRAGMA foreign_key_check` against an existing database to confirm no orphan rows predate enforcement.

## Beliefs

- `wal-journal-mode-is-persistent` — `PRAGMA journal_mode=WAL` is stored in the database file and persists across connections, so setting it in `Storage.__init__` once suffices for later openers.
- `foreign-keys-requires-per-connection-enable` — `PRAGMA foreign_keys=ON` must be issued for every connection; the duplicate at `reasons/api.py:5995` exists because the `Storage` setup at `storage.py:155` does not cover it.
- `save-deletes-children-before-parent` — `Storage.save` deletes `node_tags`/`node_sources`/`justifications` before `nodes`, which is required to avoid `FOREIGN KEY constraint failed` with enforcement on.
- `save-rebuilds-fts-index-each-call` — Each `Storage.save` drops and recreates the `nodes_fts` virtual table, causing bulk WAL writes per save.
- `pragmas-are-untested` — No test in `tests/test_storage.py` asserts `journal_mode`, `foreign_keys`, or foreign-key rejection behavior.
- `journal-mode-return-value-is-ignored` — Neither call site fetches the pragma result, so a silent fallback to `delete` mode cannot be detected.
