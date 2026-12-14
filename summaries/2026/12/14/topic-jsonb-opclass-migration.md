---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Design the `DROP INDEX` + `CREATE INDEX CONCURRENTLY` rollout (and how it interacts with `init_db`'s transaction) before shipping a switch to `jsonb_path_ops`

## Explanation

### Current state

The PostgreSQL schema and indexes live in `reasons/pg.py`. The relevant GIN JSONB indexes are:

- `reasons/pg.py:85` — `idx_rms_justifications_antecedents ON rms_justifications USING gin(antecedents)`
- `reasons/pg.py:86` — `idx_rms_justifications_outlist ON rms_justifications USING gin(outlist)`

These are the likely targets for a `jsonb_path_ops` switch. The FTS index at `reasons/pg.py:84` is a `tsvector` GIN index and is unrelated.

The observations show:

- No `jsonb_path_ops` anywhere yet.
- No `DROP INDEX` anywhere.
- No `CONCURRENTLY` anywhere.
- The public `init_db` symbol is defined at `reasons/api.py:191`.
- The PostgreSQL `PgApi.init_db` method executes `SCHEMA`, then `INDEXES`, then several `ALTER TABLE` migration checks, then meta inserts, then `self.conn.commit()`.
- `PgApi.__init__` creates the connection with `autocommit=False`.

So `init_db` is currently one transaction. That is the central constraint.

### Why `init_db` cannot run the rollout directly

`CREATE INDEX CONCURRENTLY` and `DROP INDEX CONCURRENTLY` cannot run inside a transaction block. Because `PgApi.init_db` uses an `autocommit=False` connection and does not commit until the end, adding either statement to `INDEXES` or the `init_db` body will fail with PostgreSQL’s “cannot run inside a transaction block” error.

Committing first is not enough if you keep using the same connection: psycopg will start a new transaction for the next statement. The concurrent DDL must run with `autocommit=True` or on a separate autocommit connection.

Also, the current `INDEXES` string uses `CREATE INDEX IF NOT EXISTS` at `reasons/pg.py:79-86`. That will not change an existing index definition. If you edit line 85 to use `jsonb_path_ops` but keep the same index name, existing databases will keep the old `jsonb_ops` index. If you use a new index name, `init_db` on an existing large table will build it non-concurrently inside its transaction, blocking writes for the duration. That is not production-safe.

### Recommended rollout

Use an explicit, out-of-band migration. Do not put concurrent index DDL inside `init_db`.

1. **Preflight: verify query/operator compatibility**

   Before switching, inspect every JSONB query in `reasons/pg.py` and elsewhere. `jsonb_path_ops` supports containment/path operators such as `@>`, `@?`, and `@@`, but it does not support the full `jsonb_ops` operator set, notably `?`, `?|`, and `?&`. If the code uses those existence operators, a `jsonb_path_ops` index will not support those queries and dropping the old index may regress performance.

   The observations only include the first 500 lines of `reasons/pg.py`, so this is not fully verifiable from the provided data.

2. **Build new indexes concurrently, outside `init_db`**

   Use new names so old and new indexes can coexist:

   ```sql
   CREATE INDEX CONCURRENTLY IF NOT EXISTS
   idx_rms_justifications_antecedents_pathops
   ON rms_justifications USING gin (antecedents jsonb_path_ops);

   CREATE INDEX CONCURRENTLY IF NOT EXISTS
   idx_rms_justifications_outlist_pathops
   ON rms_justifications USING gin (outlist jsonb_path_ops);
   ```

   Run each statement on an autocommit connection, e.g. `psycopg.connect(conninfo, autocommit=True)`, or from `psql` outside an explicit transaction.

   Monitor with `pg_stat_progress_create_index`. Concurrent index builds can take longer than normal builds because they do two scans and wait for old transactions.

3. **Validate the new indexes**

   Check that the indexes are valid:

   ```sql
   SELECT c.relname, i.indisvalid, i.indisready
   FROM pg_index i
   JOIN pg_class c ON c.oid = i.indexrelid
   WHERE c.relname IN (
     'idx_rms_justifications_antecedents_pathops',
     'idx_rms_justifications_outlist_pathops'
   );
   ```

   Also run `EXPLAIN (ANALYZE, BUFFERS)` on representative query patterns to confirm the new indexes are actually used. A failed `CREATE INDEX CONCURRENTLY` can leave an invalid index behind; `IF NOT EXISTS` may then skip re-creation. Detect invalid indexes and drop/recreate them if needed.

4. **Deploy code / update bootstrap definitions after the new indexes exist**

   Update `reasons/pg.py:85-86` so fresh databases bootstrap the final state:

   ```sql
   CREATE INDEX IF NOT EXISTS idx_rms_justifications_antecedents_pathops
   ON rms_justifications USING gin(antecedents jsonb_path_ops);

   CREATE INDEX IF NOT EXISTS idx_rms_justifications_outlist_pathops
   ON rms_justifications USING gin(outlist jsonb_path_ops);
   ```

   But deploy this only after the production databases already have the concurrent indexes. Otherwise `init_db` may try to build them non-concurrently inside its transaction.

5. **Drop old indexes concurrently after validation**

   Once the application is healthy and query plans use the new indexes:

   ```sql
   DROP INDEX CONCURRENTLY IF EXISTS idx_rms_justifications_antecedents;
   DROP INDEX CONCURRENTLY IF EXISTS idx_rms_justifications_outlist;
   ```

   Run each outside a transaction block. Keep the old indexes until the new ones are proven in production.

6. **Rollback plan**

   If performance regresses, rebuild the old indexes concurrently:

   ```sql
   CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_rms_justifications_antecedents
   ON rms_justifications USING gin(antecedents);

   CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_rms_justifications_outlist
   ON rms_justifications USING gin(outlist);
   ```

   Then drop the `_pathops` indexes concurrently after the old ones are valid.

### How this interacts with `init_db`

`PgApi.init_db` is a bootstrap/migration path that currently assumes ordinary transactional DDL. That is fine for small local databases and fresh schemas, but it is the wrong place for online index changes on existing production tables.

Recommended interpretation:

- Keep `init_db` responsible for `SCHEMA`, simple indexes, and metadata initialization.
- Put the `jsonb_path_ops` rollout in a separate migration function or operational script using autocommit.
- Ensure app startup does not call the concurrent migration automatically unless you explicitly gate it.
- If `reasons/api.py:191`’s `init_db` is called on every deployment/startup, inspect its implementation and callers before shipping. It must not trigger the concurrent DDL inside an existing transaction.

### What is missing from the observations

- The actual JSONB query operators used by `reasons/pg.py`, especially beyond line 500.
- Whether `reasons/api.py:191:init_db` calls `PgApi.init_db` directly and whether it runs at app startup.
- The PostgreSQL version in production.
- Whether the old GIN indexes are heavily used and whether both `antecedents` and `outlist` need switching.
- Any existing PostgreSQL migration framework; the only migration mention in the observations is `reasons/storage.py:159`, which does not appear to be a PG migration runner.

## Topics to Explore

- [file] `reasons/pg.py` — Contains `SCHEMA`, `INDEXES`, and `PgApi.init_db`; lines 85-86 are the JSONB GIN indexes in scope.
- [function] `reasons/pg.py:PgApi.init_db` — Shows the transaction boundary that makes `CREATE INDEX CONCURRENTLY` unsafe inside `init_db`.
- [function] `reasons/api.py:init_db` — Public entry point at line 191; verify whether startup/deploy paths invoke it.
- [general] `jsonb-path-ops-operator-compatibility` — Confirm all JSONB query operators used by the code are supported by `jsonb_path_ops`.
- [general] `postgres-concurrent-index-migration` — Rollout, invalid-index detection, monitoring, and rollback procedure for concurrent index DDL.

## Beliefs

- `init-db-runs-indexes-in-single-transaction` — `PgApi.init_db` executes `SCHEMA` and `INDEXES` before a single `self.conn.commit()` on an `autocommit=False` connection.
- `concurrent-index-ddl-cannot-run-in-init-db` — Adding `CREATE INDEX CONCURRENTLY` or `DROP INDEX CONCURRENTLY` to the current `INDEXES` execution path will fail inside `init_db`’s transaction block.
- `existing-gin-indexes-use-jsonb-ops` — The GIN indexes at `reasons/pg.py:85-86` do not specify `jsonb_path_ops` and therefore use the default `jsonb_ops` operator class.
- `create-index-if-not-exists-does-not-change-definitions` — Changing the definition of an existing index name in `INDEXES` will not alter an already-created index on existing databases.
- `jsonb-path-ops-requires-operator-compatibility` — `jsonb_path_ops` supports a narrower JSONB operator set than `jsonb_ops`, so dropping the old indexes without checking query operators can cause index-usage regressions.
