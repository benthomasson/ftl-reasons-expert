---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Check the deployed database for external triggers or functions that might issue `NOTIFY`.

# Checking the deployed DB for `NOTIFY`-issuing triggers/functions

## What this question is really asking

`NOTIFY` is a PostgreSQL server-side primitive: a trigger or stored function can execute `NOTIFY channel, 'payload'` on row changes, and any client holding `LISTEN channel` on a live connection receives it asynchronously. The underlying concern is, **"Is there database-side logic emitting events that we don't know about?"** — something that could feed, duplicate, or confuse the application's own pubsub system.

## What the evidence says

Short version: **nothing in this repo can be the source of such objects, and nothing in the app consumes them.**

**1. Zero `NOTIFY`/`LISTEN` usage.** Both repo-wide searches came back empty (`notify_usages.total_count: 0`, `listen_usages.total_count: 0`). No client code opens a listener connection either.

**2. Zero database-side DDL or catalog access.** The search for `CREATE (OR REPLACE )?(TRIGGER|FUNCTION)|pg_trigger|pg_proc|information_schema` also returned zero matches. There are no migrations or SQL scripts creating triggers/functions, and no code querying Postgres catalogs. **Consequence: any triggers or functions on a deployed database were created out-of-band (by an operator or another tool), not by anything checked in here.**

**3. The "pubsub" is an in-process Python callback registry, not a message bus.** `reasons_lib/pubsub.py` is a 3-line backwards-compat shim whose only real statement is `from reasons.pubsub import *`. The real module, `reasons/pubsub.py`, imports exactly three things — `logging`, `dataclasses.dataclass`, `typing.Callable` — **no database driver at all** (no psycopg/asyncpg/pg8000), no sockets, no polling threads. The tests in `tests/test_pubsub.py` confirm the shape:

- `compute_changes(before, after, db_path)` diffs two `{node_id: truth_value}` snapshots and produces `ChangeEvent(type, node_id, old_truth_value, new_truth_value, db_path)` records with `type == "node_changed"` (`TestComputeChanges.test_truth_value_change`, ≈ line 29).
- `subscribe(callback, db_path=...)` registers a plain Python callable; `publish(events, db_path)` fans out to global and db-scoped subscribers (`TestSubscriberRegistry.test_db_scoped_subscriber`, ≈ line 95). Note `db_path` is **app-level routing**, not a database channel.
- The autouse `cleanup_subscribers` fixture (≈ line 16) calls `clear()` after every test — the registry is global mutable state within one process.
- `test_subscriber_exception_logged` (≈ line 132) shows a subscriber raising `RuntimeError("boom")` doesn't block other subscribers — `publish` isolates and logs callback failures (hence the `logging` import).

**4. Events originate in the API layer, not the database.** In `TestApiIntegration` (≈ line 150): `api.add_node` emits a `None → IN` event, `api.retract_node("a")` emits cascade events for `a`, `b`, `c` (all `IN → OUT`), and `api.assert_node("a")` flips them back `OUT → IN`. Events are computed by snapshot-diffing around application-level mutations — the DB is just persistence.

**5. The documented database is SQLite, where the question is structurally moot.** CLAUDE.md's design decisions state "SQLite (not markdown) for ACID transactions during propagation cascades"; `storage.py` is "SQLite persistence"; the CLI creates `reasons.db` (`uv run reasons init`); and every test uses a filesystem path like `tmp_path / "test.db"` — which is what `ChangeEvent.db_path` carries. **SQLite has no `NOTIFY`/`LISTEN` command at all.** It supports triggers, but they're restricted to SQL DML and cannot emit notifications. A deployed `reasons.db` *cannot* issue `NOTIFY` even if someone tried.

## How to verify on the actual deployed database

**If it's the SQLite `reasons.db`** (the documented case):

```bash
sqlite3 reasons.db "SELECT type, name, sql FROM sqlite_master WHERE type IN ('trigger','view');"
```

Given finding #2, this should be empty unless someone hand-edited the DB — and even a hand-made trigger can't `NOTIFY`.

**If there's a PostgreSQL deployment** — and there's a hint one might exist: the `reasons_lib/pg.py` shim (line 1: `from reasons.pg import *`) implies a `reasons.pg` module, even though CLAUDE.md's structure listing omits it (it also omits `pubsub.py`, so the docs are stale). Since the repo can't have created any DB-side objects, check the live catalog directly:

```sql
-- All user triggers (tgisinternal filters system ones)
SELECT n.nspname AS schema, c.relname AS table, t.tgname AS trigger
FROM pg_trigger t
JOIN pg_class c ON c.oid = t.tgrelid
JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE NOT t.tgisinternal;

-- Any function whose body issues NOTIFY or pg_notify()
SELECT n.nspname, p.proname, pg_get_functiondef(p.oid) AS definition
FROM pg_proc p
JOIN pg_namespace n ON n.oid = p.pronamespace
WHERE pg_get_functiondef(p.oid) ILIKE '%notify%';

-- Belt and braces via information_schema
SELECT trigger_schema, trigger_name, event_object_table, action_statement
FROM information_schema.triggers;
```

Two corollaries worth internalizing:

- **Even if you find a `NOTIFY`, it's inert w.r.t. this app** — nothing here opens a `LISTEN` connection and `reasons/pubsub.py` imports no Postgres driver.
- **Conversely, the app's events cannot cross process boundaries.** Two processes sharing `reasons.db` won't see each other's events, because fan-out is in-memory callbacks only. If someone was hoping DB-level notifications would provide cross-process delivery, that mechanism doesn't exist here.

## Gaps in the observations

- **`reasons/pg.py` was never retrieved** — only the shim pointing at it. If a Postgres backend exists, that's where it lives. (The literal `NOTIFY` search returning 0 means it contains no uppercase `NOTIFY`, but a case-sensitive pattern would miss `pg_notify()` or a driver's `add_notify_listener` — worth re-running case-insensitively.)
- **`reasons/storage.py` and the body of `reasons/pubsub.py` weren't retrieved either** — only shims/import lists. They'd confirm the SQLite-only assumption and the registry implementation.
- **The deployed database is a runtime artifact.** The codebase tells us what the app would or wouldn't have created; it can't tell us what an operator did by hand.

## Bottom line

Repo-side, the answer is definitive: no triggers, no functions, no `NOTIFY`/`LISTEN`, no Postgres driver in the event path, and the documented persistence is SQLite — an engine without `NOTIFY`. The event pipeline is fully accounted for in application code (`compute_changes` + `publish` around `api.add_node`/`retract_node`/`assert_node`). The only residual unknown is an out-of-band PostgreSQL deployment hinted at by `reasons_lib/pg.py`, and that must be checked against the live server's catalogs using the queries above.

## Topics to Explore

- [file] `reasons/pg.py` — The existence of a Postgres layer is only implied by the `reasons_lib/pg.py` shim; reading it is the fastest way to confirm or kill the NOTIFY hypothesis.
- [file] `reasons/storage.py` — Determines whether persistence is SQLite-only or pluggable, which decides whether the NOTIFY question is moot or live.
- [function] `reasons/pubsub.py:publish` — The real fan-out implementation behind the shim; shows the registry structure, `db_path` scoping, and per-subscriber error isolation that the tests only imply.
- [function] `reasons/api.py:retract_node` — Where before/after truth-value snapshots are captured and passed to `compute_changes`; the true origin of cascade events.
- [general] `cross-process-event-delivery` — Because subscribers are in-memory callables, investigate how multiple CLI invocations or services sharing `reasons.db` stay coherent; a DB-level channel is the standard remedy and is currently absent.

## Beliefs

- `pubsub-implements-in-process-callback-registry` — `reasons/pubsub.py` delivers events via in-memory Python callables (`subscribe`/`publish`/`clear`) and imports no database driver, so it neither sends nor receives database-level notifications.
- `repo-contains-no-db-side-notify-sources` — The codebase has zero occurrences of `NOTIFY`, `LISTEN`, `CREATE TRIGGER`/`FUNCTION`, `pg_trigger`, `pg_proc`, and `information_schema`, so nothing under source control can have installed triggers or functions on the deployed database.
- `sqlite-persistence-prevents-db-side-notify` — The documented persistence layer is SQLite (`reasons.db`), an engine with no `NOTIFY`/`LISTEN` command, so the deployed database cannot issue notifications even via hand-created triggers.
- `api-layer-produces-change-events-via-snapshot-diffing` — `ChangeEvent`s are produced by `compute_changes` diffing truth-value snapshots around `api.add_node`/`retract_node`/`assert_node`, making the API layer — not the database — the sole event origin.
- `in-process-registry-prevents-cross-process-event-delivery` — Because subscribers are in-memory callables with no listener channel, events do not propagate across processes sharing the same database file.
