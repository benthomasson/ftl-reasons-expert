---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Alternatives worth considering: hashing the DB (as `reasons/check_stale.py:hash_file` already does for source files), reading `PRAGMA data_version` / `PRAGMA schema_version`, or listening to SQLite update hooks.

## Framing: two different questions

Before comparing the alternatives, it is worth being explicit about what `check_stale` actually detects. It answers *"has the source file that this belief was extracted from changed since we hashed it?"* — it compares `node.source_hash` (persisted in `nodes.source_hash`, see the `SCHEMA` constant in `reasons/storage.py`) against `hash_file(path)` at `reasons/check_stale.py:17`, which is `hashlib.sha256(path.read_bytes()).hexdigest()`.

The three alternatives below all answer a *different* question: *"has the SQLite database changed?"* That is useful for cache invalidation, reloading a long-lived in-memory `Network`, coordinating multiple processes editing the same DB, or invalidating derived artifacts. It is **not** a replacement for source-file staleness — a DB write hook fires when someone edits a belief, not when the markdown it was sourced from changes on disk. Keep those two concerns separate when evaluating them.

---

## Alternative A — Hashing the DB file with the existing `hash_file`

**What it would look like:** reuse `reasons/check_stale.py:17` verbatim, pointed at `Storage.db_path` instead of a markdown source.

**Strengths**
- Zero new API surface; the function already exists and is tested (`tests/test_check_stale.py::TestHashFile`).
- Content-addressed: robust against timestamp/mtime lies, and works across processes and containers as long as they see the same file.
- Simple to reason about: if the hash differs, *something* on disk differs.

**Weaknesses specific to this codebase**
- **WAL mode defeats a `.db`-only hash.** `Storage.__init__` runs `PRAGMA journal_mode=WAL` at `reasons/storage.py:131`. Commits are first written to the `-wal` sidecar and may not be checkpointed into the main `.db` file for a while, so hashing only `db_path` can miss recent commits. You would have to hash both `<db>` and `<db>-wal` (ignore `-shm`, which is just the shared-memory index). That is solvable, but it is the kind of detail that bites you later.
- **`Storage.save` is a full rewrite.** The comment in `reasons/storage.py:save` literally says *"Clear and rewrite (simple strategy for small networks)"*, followed by `DELETE FROM ...` on every table and re-INSERT of every row, plus a fresh `meta["updated_at"] = now`. This means the DB file bytes will change on *every* save even if the logical content did not. So `hash_file(db)` distinguishes "a save happened" from "no save happened", not "the data changed" from "the data is identical". For a change signal that is fine; for a "did the *content* change" signal it is misleading.
- **Cost is O(file size) per check.** Acceptable given the "small networks" assumption above, but not free.

**Verdict:** a decent way to take a one-shot "has this DB changed since I last ran?" snapshot, especially for external tooling that has no live connection. Not great as an in-process freshness signal.

---

## Alternative B — `PRAGMA data_version`

**What it is:** a per-connection integer that SQLite increments every time *another* connection commits a change to the same database file. It is specifically designed for exactly the cache-invalidation use case. Reading it is O(1), does no I/O on the data pages.

**Fit in this codebase**
- `Storage` opens one long-lived connection at `reasons/storage.py:130` and holds it (`self.conn`). That is exactly the pattern `data_version` was designed for: hold the connection, poll the PRAGMA, refresh your in-memory cache when it changes.
- It naturally ignores writes made through *this* connection, which is usually what you want when the same process is the one writing (no self-invalidated thrash).

**Caveats**
- **It is per-connection, not persisted.** A fresh `sqlite3.connect` (as done ~9 times in `reasons/api.py`, e.g. lines 51, 884, 984, 1015, 1039, 1066, 1086, 1898, 2335, and in `reasons/ask.py:234`) starts a new baseline. For short-lived CLI processes this is useless; only long-lived processes (MCP server, API server) benefit.
- **Does not exist in the file format** — you cannot read it without a live connection, so it does not help an external tournament/CI process.
- Does not tell you *what* changed, only *that* something changed.

**Verdict:** the right tool for the MCP/API server's in-process cache, wrong tool for the CLI.

---

## Alternative C — `PRAGMA schema_version`

**What it is:** an integer stored in the DB header that changes only on DDL (schema creation, alteration, drops). It is persistent, so it is comparable across processes and process restarts.

**Fit in this codebase is poor, for a specific reason:** `Storage.save` (see the `save` body in `reasons/storage.py`) unconditionally executes:

```python
self.conn.execute("DROP TABLE IF EXISTS nodes_fts")
self.conn.execute('CREATE VIRTUAL TABLE nodes_fts USING fts5(...)')
```

Dropping and re-creating `nodes_fts` is DDL and bumps `schema_version` on **every save**, not just when the schema actually changes. So in *this* schema, `schema_version` behaves like a save counter, not a schema-change indicator, and it certainly cannot distinguish a schema migration from a routine data save. If you want to use it, first change `save()` to `DELETE FROM nodes_fts` + re-populate (or use an external-content FTS table), which would make `schema_version` semantically honest again.

**Verdict:** do *not* use it as a change detector as the code stands. Its only current value is diagnosing migration state alongside `SCHEMA_VERSION`.

---

## Alternative D — SQLite update hooks

**What it is:** `sqlite3_update_hook` (C API) / `connection.set_update_hook` (APSW) hands you a callback on INSERT/UPDATE/DELETE for non-temp tables.

**Fit in this codebase is poor**
- **Not exposed by the stdlib `sqlite3` module.** You would need `apsw` (or ctypes against the C API), which is a significant dependency shift given every other SQLite call here uses the stdlib (`reasons/storage.py:130`, `reasons/ask.py:234`, `reasons/api.py:51`, etc.). The `grep_sqlite_version_and_hooks` results show zero existing use of hooks, so this would be new infrastructure.
- **Hooks fire only on the connection that performs the change.** With ~10 independent short-lived `sqlite3.connect` call sites in `reasons/api.py` and one in `reasons/ask.py`, a hook installed on the `Storage.conn` would not see writes made through the other connections. Update hooks only become viable if you first consolidate all writes behind a single long-lived `Storage` instance — a larger architectural change than the stale-check problem warrants.
- Cross-process detection (the thing `data_version` handles) is not provided by update hooks.

**Verdict:** only appropriate if/when the app funnels every write through one connection. Today it is the most invasive of the four options for the least benefit.

---

## Recommendation summary

| Goal | Best choice |
|---|---|
| Detect source-file staleness (existing purpose) | Keep `check_stale` / `hash_file` at `reasons/check_stale.py:17` — it answers a question SQLite know nothing about |
| Long-lived process wants to know another process wrote the DB | `PRAGMA data_version` on the persistent `Storage.conn` (`reasons/storage.py:130`) |
| External tool wants "has this DB file changed since last run?" | Reuse `hash_file` on `<db>` **and** `<db>-wal` (WAL caveat above), or store the hash next to the file |
| Know when rows changed on *this* connection | Update hooks — only after consolidating writers |
| Know the schema changed | `PRAGMA schema_version` — but only after removing the `DROP/CREATE nodes_fts` from `save()` |

## Topics to Explore

- [function] `reasons/storage.py:save` — Confirms the full DELETE/INSERT rewrite strategy and the unconditional `DROP TABLE nodes_fts` + `CREATE VIRTUAL TABLE`, which is what makes `schema_version` unusable as a data-change signal today.
- [file] `reasons/api.py` — Nine independent `sqlite3.connect` sites (lines 51, 884, 984, 1015, 1039, 1066, 1086, 1898, 2335); map their lifetimes to see whether `data_version` or a single hook could ever be authoritative.
- [file] `reasons/check_stale.py` — Where `hash_file`/`check_stale` live; a good place to see the current hash-comparison contract before proposing a DB-level analogue.
- [general] `wal-checkpointing` — Understand WAL checkpoint timing to see why hashing only the `.db` file misses recent commits and what including `-wal` buys you.
- [file] `reasons/pg.py` — The Postgres mirror of the stale check (`reasons/pg.py:801`, `:855`); a useful control experiment, since `data_version`/update hooks have no Postgres equivalent and the shared `hash_file` import shows how far a DB-agnostic primitive travels.

## Beliefs

- `check-stale-answers-source-file-not-db-changes` — `reasons/check_stale.py:check_stale` compares `node.source_hash` against `hash_file(source_path)`; it never reads the SQLite database.
- `storage-enables-wal-mode` — `reasons/storage.py:131` sets `PRAGMA journal_mode=WAL`, so the main `.db` file can lag behind commits buffered in `<db>-wal`.
- `save-drops-and-recreates-nodes-fts` — `Storage.save` executes `DROP TABLE IF EXISTS nodes_fts` followed by `CREATE VIRTUAL TABLE nodes_fts ...` on every save, which bumps `schema_version` for every save, not just schema migrations.
- `save-produces-new-bytes-on-every-call` — Because `save` rewrites every row and stamps `meta["updated_at"] = now`, hashing the DB file reports a change after any save, even when logical content is unchanged.
- `no-code-reads-data-version-or-update-hooks` — Grep results show only `PRAGMA journal_mode`, `PRAGMA foreign_keys`, and `PRAGMA table_info`; neither `PRAGMA data_version`, `PRAGMA schema_version`, nor any `set_update_hook` is present.
- `sqlite-connections-are-fragmented` — Writers are spread across `reasons/storage.py:130`, `reasons/ask.py:234`, and nine call sites in `reasons/api.py`, so a connection-scoped update hook cannot observe all writes.
