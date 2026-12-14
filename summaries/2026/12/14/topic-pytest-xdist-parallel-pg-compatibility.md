---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: How per-test UUID domains behave under parallel workers; whether `init_db()` DDL causes lock contention

# How per-test UUID domains behave under parallel workers

## The fixture mechanics

`tests/conftest.py` defines `pg_api` as a plain (function-scoped) fixture:

- `pg_api` (`tests/conftest.py`) skips if `DATABASE_URL` is unset (`pg_available`/`skip_no_pg`).
- It generates a fresh `uuid.uuid4()` as `domain_id`, constructs `PgApi(conninfo, domain_id)`, and calls `api.init_db()`. Because the fixture has no `scope=`, a **new UUID and a new DB connection are created for every test function**.
- On teardown it rolls back any failed transaction, then issues `DELETE FROM <table> WHERE domain_id = %s` over `rms_propagation_log`, `rms_justifications`, `rms_nogoods`, `rms_network_meta`, `rms_nodes` (child tables before parent), commits, and closes the connection.

## Isolation guarantees under parallel workers

The design depends **entirely on the UUID** for cross-test isolation. The `find_parallel_uuid_test_handling` probe returned **0 matches**, so there is *no* explicit worker-aware logic (`gw0`, `PYTEST_XDIST`, worker index, per-worker DB, etc.).

Isolation is sound because:

- **Every domain-scoped row carries `domain_id`** (`reasons/pg.py` `SCHEMA`, lines 23–74): `rms_nodes`, `rms_justifications`, `rms_nogoods`, `rms_propagation_log`, `rms_network_meta` all have `domain_id UUID NOT NULL`.
- **Composite primary keys** — `rms_nodes` `PRIMARY KEY (id, domain_id)`, `rms_nogoods` `PRIMARY KEY (id, domain_id)`, `rms_network_meta` `PRIMARY KEY (key, domain_id)`. Two workers using the same node `id` (e.g. `"A"`) in different tests still cannot collide because their `domain_id` differs.
- **FK cascade is domain-scoped** — `rms_justifications` references `rms_nodes(id, domain_id) ON DELETE CASCADE`, so a per-test delete of nodes only cascades that domain's justifications.
- **Cleanup uses the same UUID** — `DELETE … WHERE domain_id = %s`, never a table-wide truncate.
- UUIDv4 collision probability is effectively zero.

So, if xdist runs with `-n auto` against a shared `DATABASE_URL`, tests do not logically interfere: each test owns a private namespace inside a shared PostgreSQL schema.

Two caveats:

- The `pytest_sessionstart` / `pytest_sessionfinish` root-entry check in `tests/conftest.py` stores state on `session.config._root_entries_before`, which is **per-worker** (each xdist worker is its own pytest session with its own `session.config`). If multiple workers run concurrently and any creates a file in the repo root, only the worker that did so will fail — but cross-worker file leakage is invisible to this check.
- There is no per-worker `DATABASE_URL`. Every worker shares the same database. Theoretically anything that is *not* domain-scoped would still race (e.g. `pg_class`, advisory locks, sequences like `rms_justifications.id SERIAL` — but SERIAL sequences are transactional-safe).

---

# Does `init_db()` DDL cause lock contention?

`init_db` is `reasons/pg.py:128`, dispatched through `PgApi`/`api.init_db` (`reasons/api.py:191,204`). The `pg_api` fixture calls it **once per test**, so DDL runs `N_tests` times.

## What `init_db` executes (per test)

1. `cur.execute(SCHEMA)` — many `CREATE TABLE IF NOT EXISTS …` (`reasons/pg.py:23–74`).
2. `cur.execute(INDEXES)` — eight `CREATE INDEX IF NOT EXISTS …` (`reasons/pg.py:79–86`).
3. Four `information_schema.columns` lookups; if missing column → `ALTER TABLE rms_nodes ADD COLUMN …` (`reasons/pg.py:139–147`).
4. Four `INSERT INTO rms_network_meta … ON CONFLICT (key, domain_id) DO NOTHING`.
5. `self.conn.commit()`.

The connection was opened `autocommit=False` (`PgApi.__init__`, `reasons/pg.py:96–107`), so **all of steps 1–4 run in one transaction, and any lock taken is held until the final `commit()`**.

## The real contention: `CREATE INDEX IF NOT EXISTS` takes `ShareLock`

`CREATE INDEX` (non-`CONCURRENTLY`) opens the heap with `ShareLock` before checking whether the index already exists. `IF NOT EXISTS` short-circuits the actual index build, but **not** the initial relation lock:

- `ShareLock` **conflicts with `RowExclusiveLock`** (what plain `INSERT`/`UPDATE`/`DELETE` take).
- It does **not** conflict with another `ShareLock`, so two concurrent `init_db` calls do not block each other.
- It **is held to the end of `init_db`'s transaction**, not released at statement end.

Net effect with N workers on a shared `DATABASE_URL`:

- Worker A is inside `init_db` for test 5. It holds `ShareLock` on `rms_nodes`, `rms_justifications`, `rms_nogoods`, `rms_propagation_log`, `rms_network_meta`.
- Worker B finished its own `init_db` and is now doing test 6 data writes. Its `INSERT INTO rms_nodes …` acquires `RowExclusiveLock`, which is **blocked** until A's `init_db` commits.
- Every DML statement in every test is thus serialised behind every concurrently-running `init_db` DDL window.

The magnitude is bounded by how long `init_db` runs (eight index-existence checks + four catalog lookups), but it happens **on every test on every worker**. It is a fixed per-test cost, and it scales with worker count because write throughput is gated by DDL windows rather than by work.

## The migration path: `ALTER TABLE` is worse and unsafe

The migration block (`reasons/pg.py:133–148`) is guarded by an `information_schema` check, but the `ALTER TABLE ... ADD COLUMN` itself takes an **`AccessExclusiveLock`** — the strongest lock, which blocks *reads and writes* on `rms_nodes` for the duration of the transaction. If the fallback ever fires, every other worker's `rms_nodes` access (including SELECTs) stalls until commit.

That block is also **not race-safe**:

- Two workers can both see `column_name = 'source_url'` as absent (both `information_schema` queries succeed before either commits the ALTER).
- The second to reach `cur.execute("ALTER TABLE rms_nodes ADD COLUMN source_url …")` gets `duplicate column name`, aborting `init_db` and failing that test.

The same applies to the `for col in ("updated_at", "reviewed_at", "verified_at", "retracted_at")` loop. In CI this is fine on a pristine database (the columns are already in `SCHEMA`), but any pre-existing database from an earlier schema version will expose the race on first concurrent run.

## `CREATE TABLE IF NOT EXISTS` — cheap on existing schema, risky on first run

On a database already containing the tables, `CREATE TABLE IF NOT EXISTS` does a catalog lookup and returns without touching the heap. It is not the main source of lock contention.

On the very first run against an empty database, multiple workers may all attempt to create the same tables. `IF NOT EXISTS` serialises them behind `pg_class` tuple locks, so most calls see the table and no-op — but this is exactly the class of scenario (concurrent `CREATE TABLE IF NOT EXISTS` inside explicit transactions) that can yield "tuple concurrently updated" / "duplicate key on `pg_type_typname_nsp_index`" depending on the PG version. It is not defended against in this code, since `init_db` never uses advisory locks.

## `INSERT INTO rms_network_meta … ON CONFLICT DO NOTHING`

This is DML, so it takes `RowExclusiveLock` on `rms_network_meta` (blocked by any concurrent `init_db` ShareLock on that table), and uses row-level conflict handling — no contention between distinct `domain_id`s because keys differ. It is harmless on its own; its cost is subsumed by the DDL waiting above.

## The SQLite path is different

`reasons/storage.py` (`Storage._init_schema`, lines 152–200) uses the same "run DDL on every instantiation" pattern. Because each test uses its own SQLite file (via `tmp_path`), the only "contention" is filesystem-level: two workers never share a file, so there are no SQL-level locks. The WAL-mode `PRAGMA journal_mode=WAL` set in `Storage.__init__` helps only when multiple processes share a file, which is not the case here. So the lock-contention analysis above is PG-only.

---

## What the observations do not establish

The analysis above is sound *given* the observed code, but three properties that materially affect real-world behaviour are not visible in the data:

1. Whether `pytest-xdist` is configured (`addopts = -n auto` in `pytest.ini` / `pyproject.toml`) and whether each worker gets its own `DATABASE_URL`. If workers share, the DDL/`ShareLock` analysis applies; if each worker gets a distinct database, `init_db` races disappear.
2. The transaction isolation level (`psycopg.connect(conninfo, autocommit=False)` uses the default `READ COMMITTED`). This doesn't change lock compatibility, but it does affect the migration race window.
3. Whether `api.init_db()` is ever called outside the fixture with `force=True` (`reasons/api.py:191` exposes `force`), which would drop and recreate the schema — clearly a per-test DDL storm if invoked in tests.

---

## Topics to Explore

- [file] `reasons/pg.py` — Full `PgApi` implementation: confirm the transaction boundary per method (every method is effectively its own transaction, so a `ShareLock` from `init_db` releases at its `commit()` and does not carry into subsequent test data writes on the same connection).
- [function] `tests/conftest.py:pg_api` — The exact fixture lifecycle: UUID creation, `init_db()`, cleanup order (child tables before `rms_nodes`), and whether `scope` should be changed to `session` or `worker` to amortise DDL.
- [general] `pytest-xdist-configuration` — Is `-n auto` used, is `DATABASE_URL` per-worker, and does the CI orchestrator provision a fresh schema or reuse one? This determines whether the lock-contention described above is exercising in practice.
- [general] `database-migration-strategy` — Whether `ALTER TABLE … ADD COLUMN` should move to a `CONCURRENTLY`/advisory-lock-guarded migration step instead of running lazily inside `init_db`.
- [file] `reasons/storage.py` — The SQLite counterpart: same re-run-DDL-per-instantiation pattern but with per-test file isolation, so it illustrates the "isolated DB per test" alternative to the shared-PG-plus-UUID design.

---

## Beliefs

- `per-test-uuid-enables-parallel-isolation` — A fresh `uuid.uuid4()` per test namespaces every row, so parallel workers sharing one PostgreSQL database cannot collide.
- `pgapi-composite-keys-prevent-cross-domain-collisions` — `rms_nodes`, `rms_nogoods`, and `rms_network_meta` use `(id_or_key, domain_id)` primary keys, which is what makes the UUID namespace sufficient.
- `init-db-runs-per-test` — The `pg_api` fixture is function-scoped and calls `api.init_db()` for every test, so the DDL in `reasons/pg.py:128` is executed once per test per worker.
- `create-index-if-not-exists-holds-share-lock` — Each `init_db` call executes eight `CREATE INDEX IF NOT EXISTS` statements which acquire `ShareLock` on their tables and hold it until `init_db`'s `commit()`.
- `share-lock-blocks-writes` — Because `ShareLock` conflicts with `RowExclusiveLock`, a concurrent `init_db` blocks other workers' `INSERT`/`UPDATE`/`DELETE` on the same tables.
- `alter-table-migration-races-under-concurrency` — The `information_schema` guard around `ALTER TABLE rms_nodes ADD COLUMN` in `reasons/pg.py:133–148` is not race-safe; two concurrent `init_db` calls can both attempt the same ALTER.
- `no-worker-specific-test-handling` — The `find_parallel_uuid_test_handling` probe returned 0 matches, so parallel correctness relies solely on UUID uniqueness and composite keys, not on any per-worker configuration in code.
