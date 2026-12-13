---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Whether the SQLite backend uses WAL + busy_timeout to tolerate concurrent MCP tool calls

# Does the SQLite backend use WAL + `busy_timeout` to tolerate concurrent MCP tool calls?

**Short answer: half yes, half no.** WAL is explicitly enabled on the main `reasons.db`. `busy_timeout` is **never set explicitly** — the backend silently inherits CPython's `sqlite3.connect()` default (5 s), and there is no retry/backoff if that window is exceeded.

## What the code actually does

### WAL: yes, explicitly

`reasons/storage.py` → `Storage.__init__`:

```python
self.conn = sqlite3.connect(str(self.db_path))
self.conn.execute("PRAGMA journal_mode=WAL")
self.conn.execute("PRAGMA foreign_keys=ON")
```

Every `Storage` instance that opens `reasons.db` switches the file into WAL mode before running `_init_schema()`. Because `journal_mode` is a *persistent* property of the database header, this is belt-and-braces: the first connection sets it, and later connections re-assert it.

Consequence for concurrency: with WAL, a long-running write in one MCP tool call (e.g. a `Storage.save()`) does **not** block readers in another tool call. Readers see the last committed snapshot.

### `busy_timeout`: no, not explicitly

The grep pattern `journal_mode|WAL|busy_timeout|PRAGMA|sqlite3\.connect|timeout` returned **zero** `busy_timeout` matches across the codebase. The only `sqlite3.connect` calls in the evidence are:

| Location | Call | Explicit timeout? | WAL pragma? |
|---|---|---|---|
| `reasons/storage.py` `Storage.__init__` | `sqlite3.connect(str(self.db_path))` | no | yes |
| `reasons/ask.py:234` | `conn = sqlite3.connect(sources_db)` | no | no |

So the *only* busy-wait behaviour comes from CPython: `sqlite3.connect(path)` defaults to `timeout=5.0`, which installs a 5 000 ms busy handler. That is a real, working busy_timeout — but it is an implicit library default, not a decision the codebase made, and it is not present on the `reasons/ask.py:234` connection's intent either.

Practically: two concurrent *writers* will contend. Loser waits up to 5 s, then raises `sqlite3.OperationalError: database is locked`. Nothing in the observed code catches that, retries, or backs off.

### The MCP layer adds no concurrency control of its own

`reasons/mcp_server.py` registers 27 `@mcp.tool()` handlers (`search`, `show`, `add`, `retract`, `nogood`, `propose_update`, …). The concurrency grep over that file matched **only** the decorator lines — no `threading`, no `asyncio`, no `Lock`, no `Semaphore`, no `run_in_executor`. Each tool body is a thin pass-through to `api.*(..., db_path=_get_db())`.

That means all serialization is delegated entirely to SQLite. If the tool layer (FastMCP, not visible in the observations) dispatches sync handlers on a thread pool, multiple `Storage` connections can be live simultaneously against the same file with nothing but WAL + the implicit 5 s busy handler protecting them.

### The write path is unusually heavy, which magnifies the risk

`Storage.save()` in `reasons/storage.py` does not do incremental updates. Inside a single `with self.conn:` transaction it:

- snapshots `node_tags` / `node_sources`,
- `DELETE`s from every table (including `network_meta`, `propagation_log`),
- `DROP TABLE IF EXISTS nodes_fts` and recreates the FTS5 virtual table,
- re-`INSERT`s every node, every FTS row, every justification.

That is a *long* exclusive write transaction. WAL means readers survive it; a second writer will queue behind it and can plausibly exceed 5 s on a larger network. This is the scenario the setup does **not** cover.

### Schema migration on open is a second race window

`Storage._init_schema()` runs on **every** open, not just on creation. It executes `SCHEMA` + `EMBEDDINGS_SCHEMA` scripts, then conditionally runs `ALTER TABLE ... ADD COLUMN` for `source_url`, `created_at`, `updated_at`, `reviewed_at`, `verified_at`, `retracted_at`, `supporting_justification`, `text_hash`, `content_hash`, and can `DROP TABLE nodes_fts` + rebuild + `commit()` if the tokenizer is stale. `CREATE TABLE IF NOT EXISTS` is safe under concurrency; `ALTER TABLE` and the FTS rebuild are not, and this path holds no lock beyond whatever SQLite provides implicitly.

## Verdict

| Claim | Supported? |
|---|---|
| Uses WAL | ✅ `PRAGMA journal_mode=WAL` in `Storage.__init__` |
| Uses explicit `busy_timeout` | ❌ no `busy_timeout` pragma anywhere; `connect()` called without a `timeout=` arg |
| Has an *implicit* 5 s busy timeout | ✅ via CPython's `sqlite3.connect` default |
| Tolerates concurrent **readers** during a write | ✅ WAL gives this |
| Tolerates concurrent **writers** | ⚠️ only up to 5 s, with no retry, and `Storage.save()` is a whole-DB rewrite that can exceed it |
| Has any test coverage for concurrency | ❌ `tests/test_storage.py` (154 lines) tests only round-trip correctness; the WAL/concurrent grep over `tests/` matched only *LLM* timeouts (`test_ask.py`, `test_llm.py`, `test_contradictions.py`) |

**So: the design intent is WAL-based concurrency tolerance, but it is incomplete.** There is no explicit `PRAGMA busy_timeout`, no `connect(timeout=...)`, no `OperationalError` retry, and no locking around `_init_schema`'s migration path.

## What's missing from these observations

To answer definitively you'd need:

1. **`reasons/api.py`** — does each `api.*` call open a *fresh* `Storage` (connection-per-request) or share a module-level one? Connection-per-request is what makes WAL meaningful across MCP calls.
2. **FastMCP's dispatch model** — whether sync `@mcp.tool()` handlers are executed on a thread pool (concurrent) or serially on the event loop (safe by accident).
3. **Any `except sqlite3.OperationalError`** handler — the grep didn't surface one, but the pattern wouldn't have matched it.

## Topics to Explore

- [file] `reasons/api.py` — Confirm whether each `api.*` call constructs a new `Storage` and `close()`s it, or reuses one connection; this determines whether WAL actually buys cross-call concurrency.
- [function] `reasons/storage.py:Storage.save` — Trace the full `with self.conn:` block to size how long the exclusive write lock is held during the FTS drop/rebuild.
- [file] `reasons/mcp_server.py` — Inspect the 27 tool bodies and the FastMCP bootstrap for any serialization, thread-pool dispatch, or per-request DB handle reuse.
- [general] `sqlite-busy-handler-defaults` — CPython's `sqlite3.connect(timeout=5.0)` → `sqlite3_busy_timeout(5000)`; the semantics of what happens when the handler expires.
- [file] `tests/test_storage.py` — Verify there is no multi-connection or multi-process test; the gap between tested behaviour and the concurrency claim.

## Beliefs

- `storage-enables-wal-on-open` — `Storage.__init__` executes `PRAGMA journal_mode=WAL` on every connection, making WAL the persistent mode for `reasons.db`.
- `sqlite-backend-has-no-explicit-busy-timeout` — No `PRAGMA busy_timeout` appears anywhere; the only busy-wait is the implicit 5 s default from `sqlite3.connect()` being called without a `timeout=` argument.
- `wal-enables-reads-during-writes` — WAL mode lets MCP read tools (`search`, `show`, `list_beliefs`) proceed against the last committed snapshot while a write tool holds the write lock.
- `storage-save-rewrites-entire-database` — `Storage.save()` drops and recreates `nodes_fts` and deletes/re-inserts every table inside one transaction, producing a long exclusive write lock.
- `mcp-server-has-no-concurrency-controls` — `reasons/mcp_server.py` registers 27 tools with zero locks, semaphores, or thread-pool limits; all serialization is delegated to SQLite.
- `schema-migration-causes-write-lock-on-open` — `_init_schema()` runs `ALTER TABLE` migrations and a conditional FTS rebuild on every open path without an application-level lock.
