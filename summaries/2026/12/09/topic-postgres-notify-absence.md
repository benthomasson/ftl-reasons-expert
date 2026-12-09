---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Confirm whether `PgApi` emits any `LISTEN`/`NOTIFY` events at all, or only synchronous request/response

## Confirmation

**No — `PgApi` does not emit PostgreSQL `LISTEN`/`NOTIFY` events in the observed code. It is synchronous request/response only.**

Evidence:

1. **Codebase-wide search found zero matches** for `LISTEN|NOTIFY|notify|listen`:
   - `search_listen_notify_usage.total_count == 0`

2. **`PgApi` is defined in `reasons/pg.py:98`** as a normal psycopg-backed class:
   - It connects with `psycopg.connect(conninfo, autocommit=False)`.
   - Its methods use `with self.conn.cursor() as cur:`, execute SQL, and explicitly call `self.conn.commit()`.
   - No `LISTEN`, `NOTIFY`, `conn.notifies`, background listener, or async notification loop appears in the observed implementation.

3. **The PostgreSQL dispatch path is synchronous** in `reasons/api.py:186-187`:
   ```python
   from .pg import PgApi
   with PgApi(pg_conninfo, domain_id) as pg:
       return getattr(pg, method_name)(**kwargs)
   ```
   `_pg_dispatch` opens `PgApi`, calls exactly one method, returns its result, and closes the context. There is no subscription or event delivery.

4. **`reasons/pubsub.py` is not PostgreSQL pub/sub.**
   It implements an in-process Python subscriber registry:
   - `subscribe(...)`
   - `publish(...)`
   - `compute_changes(...)`

   These callbacks are triggered by `_with_network.__exit__` in `reasons/api.py` for the non-PostgreSQL path. The PostgreSQL path uses `_pg_dispatch` instead, so it bypasses that pubsub mechanism.

5. **The observed schema in `reasons/pg.py` has no triggers.**
   The first 500 lines show `CREATE TABLE` and `CREATE INDEX` statements only. There is no `CREATE TRIGGER`, `NOTIFY`, or `LISTEN`.

Caveat: the primary `reasons/pg.py` file is 3738 lines and only the first 500 lines were returned in the observation. However, the codebase-wide search returning zero matches for `LISTEN|NOTIFY|notify|listen` makes it very likely there are no database-level notifications anywhere in the code. A deployed PostgreSQL database could still have external triggers that emit `NOTIFY`, but that would not be implemented by `PgApi` itself.

## Topics to Explore

- [file] `reasons/pg.py` — Read the remaining lines beyond the first 500 to verify no later method introduces PostgreSQL listener/notification behavior.
- [function] `reasons/api.py:_pg_dispatch` — Confirms the PostgreSQL path opens `PgApi`, calls one method, and returns without using `_with_network` pubsub.
- [file] `reasons/pubsub.py` — Shows the in-process callback pubsub mechanism, which is separate from PostgreSQL `LISTEN`/`NOTIFY`.
- [general] `postgres-trigger-audit` — Check the deployed database for external triggers or functions that might issue `NOTIFY`.
- [function] `reasons/pg.py:PgApi.init_db` — Inspect schema creation logic for any trigger definitions; the observed portion only creates tables and indexes.

## Beliefs

- `pgapi-has-no-listen-notify` — `PgApi` contains no `LISTEN`/`NOTIFY` usage; the codebase search returned zero matches.
- `pgapi-is-synchronous-request-response` — `_pg_dispatch` opens a `PgApi` context, calls one method, and returns its result without event subscription.
- `pgapi-path-bypasses-in-process-pubsub` — API calls with `pg_conninfo` dispatch to `PgApi` before `_with_network`, so `reasons/pubsub.py` callbacks are not used for PostgreSQL.
- `pubsub-is-python-callback-registry` — `reasons/pubsub.py` implements in-process subscriber callbacks, not PostgreSQL `LISTEN`/`NOTIFY`.
- `pgapi-commits-per-method` — Observed `PgApi` write methods execute SQL and call `self.conn.commit()` synchronously rather than publishing asynchronous database events.
