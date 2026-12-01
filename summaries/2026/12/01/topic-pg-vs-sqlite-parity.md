---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Several commands explicitly reject `--pg` at runtime; understanding which operations are SQLite-only clarifies why no retry/rollback uniform contract exists across backends.

# SQLite-Only Commands and the Missing Uniform Transaction Contract

## What the observations actually establish

### The rejection mechanism exists — `_require_sqlite`

The clearest signal is in `tests/test_pg_dispatch.py`, which imports `_require_sqlite` from `reasons.cli` (alongside `_backend_kwargs`). The `TestRequireSqlite` class exercises three cases:

- `test_no_pg_passes` — `argparse.Namespace(pg=None)` with `REASONS_PG_CONNINFO` scrubbed from the environment → passes silently.
- `test_pg_set_exits` — `argparse.Namespace(pg="postgresql://localhost/test")` → raises `SystemExit`.
- `test_env_pg_exits` — `args.pg=None` but `REASONS_PG_CONNINFO` set → raises `SystemExit`.

In each case the second argument is `"hash-sources"` — so at least one command (`hash-sources`) is **explicitly gated to SQLite**, and the gate is enforced both on the `--pg` flag and on the `REASONS_PG_CONNINFO` environment variable. Because it raises `SystemExit`, the rejection is a CLI-boundary decision made *before* any backend code executes.

### Backend selection happens per-command

`_backend_kwargs` at `reasons/cli.py:1305` is the per-command adapter that translates parsed args into either `{"db_path": ...}` or `{"pg_conninfo": ..., "domain_id": ...}`. `TestBackendKwargs` confirms:

- SQLite is the default when neither `--pg` nor the env vars are set.
- `--pg` without `--domain-id` is itself a hard error (`test_pg_missing_domain_id_exits`).
- Env var `REASONS_PG_CONNINFO`/`REASONS_PROJECT_ID` are honored when CLI flags are absent (`test_env_var_fallback`), and CLI flags override env (`test_cli_overrides_env`).

This means every subcommand has to *choose* a backend shape; there is no automatic "try SQLite, fall back to PG" — and there is no reverse fallback from PG to SQLite once a command has declared itself SQLite-only.

### Two separate backend implementations

The observation set shows two distinct storage engines with different class surfaces:

- `reasons/storage.py:123` — `class Storage` (the SQLite implementation, exercised widely by `test_access_tags.py`, `test_dependents_integrity.py`, etc.).
- `reasons/pg.py` — a `PgApi`-shaped backend, gated by `_require_psycopg` at line 90 (driver import check), with PG-specific operations such as `_cascade_depth_pg` at line 559 and `check_stale` at line 855.
- `reasons/api.py:184` — `_pg_dispatch(pg_conninfo, domain_id, method_name, **kwargs)` wraps the `PgApi` in a context manager (`reasons.pg.PgApi.__enter__`/`__exit__`, per `TestPgDispatch`) to route a call to the PG backend.

`export_markdown`, `import_json`, `import_beliefs`, `import_agent`, `hash_sources`, `check_stale`, `lookup`, `add_repo`, `list_repos`, `list_negative` all appear in `test_pg_dispatch.py`'s import list — meaning these functions take `pg_conninfo`/`domain_id` and forward to `_pg_dispatch`. `hash-sources` is the exception: it is imported but the tests only cover the *non-PG* path, consistent with it being rejected by `_require_sqlite`.

## Why no uniform retry/rollback contract exists

Three structural reasons fall out of the above:

1. **The rejection happens above the backend layer.** `_require_sqlite` raises `SystemExit` before `_backend_kwargs` or `_pg_dispatch` is ever called. A retry/rollback contract lives *inside* a backend transaction; if the command never reaches a backend, a shared contract has no attachment point. It's not that SQLite-only commands *opted out* of retries — they don't have a PG transaction to retry against at all.

2. **The two backends have asymmetric transaction semantics.** SQLite (`Storage`) writes to a local file; PG writes over a network where transient failures (serialization aborts, connection drops) are retryable in principle but *only* for PG. A truly uniform contract would need both backends to expose the same handle shape (e.g., an idempotent transaction object with `begin/commit/rollback/retryable`) — nothing in the inspected code shows that abstraction.

3. **The observations contain no transaction code to unify.** The `transaction_contract_usage` search for `(retry|rollback|transaction|autocommit|commit)` returned **0 matches**, and the `--pg` and `sqlite_only_language` searches also returned **0 matches**. That is suspicious for a codebase importing `argparse`, writing DBs, and dispatching to psycopg: the most likely explanation is that the scans did not actually inspect `reasons/cli.py`, `reasons/storage.py`, `reasons/pg.py`, or `reasons/api.py` in full (the only `reasons/cli.py` content shown is a 3-line re-export shim in `reasons_lib/cli.py`). So the snapshot supports the *shape* of the argument but not a full catalogue of which commands (beyond `hash-sources`) call `_require_sqlite`, nor proof that no retry logic exists.

## What's missing

- Full contents of `reasons/cli.py` — needed to enumerate every `_require_sqlite(args, "<command>")` call site.
- Full contents of `reasons/storage.py` and `reasons/pg.py` — needed to see commit/rollback/retry handling around `Storage` and `PgApi`.
- The `argparse` definition of the `--pg` flag — the pattern `--pg` matched zero times despite the tests constructing `Namespace(pg=...)` directly.

## Topics to Explore

- [file] `reasons/cli.py` — Locate every `_require_sqlite(args, ...)` call site to enumerate the SQLite-only command set beyond `hash-sources`.
- [function] `reasons/cli.py:_require_sqlite` — The guard that raises `SystemExit` when `args.pg` or `REASONS_PG_CONNINFO` is set; read its error message for the exact "not supported with PostgreSQL" wording.
- [function] `reasons/api.py:_pg_dispatch` — The single PG entry point that wraps `PgApi` in a context manager; any future uniform transaction contract would need to plug in here.
- [function] `reasons/storage.py:Storage` — SQLite transaction handling; compare its commit/rollback surface against `PgApi`'s context-manager semantics.
- [general] `pg-retry-semantics` — Whether any PG operation retries serialization failures or connection drops today; the search returned 0 matches, so this likely needs a manual read of `reasons/pg.py`.

## Beliefs

- `_require_sqlite-rejects-both-pg-flag-and-env` — `_require_sqlite` calls `sys.exit` (surfaced as `SystemExit`) when either `args.pg` is set or `REASONS_PG_CONNINFO` is present in the environment.
- `backend-selection-uses-_backend_kwargs` — CLI commands select a backend by calling `_backend_kwargs` at `reasons/cli.py:1305`, which returns `{"db_path": ...}` for SQLite or `{"pg_conninfo": ..., "domain_id": ...}` for PG.
- `pg-dispatch-requires-PgApi-context-manager` — `_pg_dispatch` at `reasons/api.py:184` invokes the PG backend by entering `PgApi` as a context manager (`__enter__`/`__exit__`).
- `pg-backend-requires-psycopg` — `reasons/pg.py:_require_psycopg` at line 90 gates the PG backend on availability of the `psycopg` driver.
- `sqlite-backend-is-Storage-class` — SQLite storage is implemented by `class Storage` at `reasons/storage.py:123`, distinct from `PgApi` in `reasons/pg.py`.
- `pg-env-fallback-enabled-by-REASONS-PG-CONNINFO` — When `--pg` is absent, `REASONS_PG_CONNINFO` and `REASONS_PROJECT_ID` supply `pg_conninfo` and `domain_id`, per `TestBackendKwargs.test_env_var_fallback`.
