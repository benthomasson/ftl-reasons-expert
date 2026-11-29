---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Explores whether `domain_id` cleanup fully isolates tests that share the same tables and database.

## Verdict

`domain_id` cleanup provides **row-level isolation**, not **full test isolation**.

If every DB test uses the `pg_api` fixture and every operation through `PgApi` is correctly scoped by `self.domain_id`, then two tests sharing the same PostgreSQL database and tables should not see each other’s RMS rows. Cleanup removes only rows for that test’s UUID. However, shared schema/DDL, shared sequences, cross-domain bugs, direct SQL, and any non-domain-scoped SQL would break full isolation.

## What the fixture does

In `tests/conftest.py`:

- `tests/conftest.py:25` creates a fresh UUID per fixture instance:
  ```python
  domain_id = str(uuid.uuid4())
  ```
- `tests/conftest.py:26-27` constructs `PgApi` with that domain and calls `init_db()`:
  ```python
  api = PgApi(conninfo, domain_id)
  api.init_db()
  ```
- `tests/conftest.py:31-37` performs teardown by rolling back any open transaction, deleting from all five RMS tables using `WHERE domain_id = %s`, and committing:
  ```python
  api.conn.rollback()
  with api.conn.cursor() as cur:
      for table in ("rms_propagation_log", "rms_justifications",
                    "rms_nogoods", "rms_network_meta", "rms_nodes"):
          cur.execute(f"DELETE FROM {table} WHERE domain_id = %s", (domain_id,))
  api.conn.commit()
  ```
- `tests/conftest.py:38` closes the connection.

The tables in the returned `reasons/pg.py` schema all have `domain_id`:

- `rms_nodes`: `domain_id UUID NOT NULL`, PK `(id, domain_id)`
- `rms_justifications`: `domain_id UUID NOT NULL`, FK `(node_id, domain_id) REFERENCES rms_nodes(id, domain_id)`
- `rms_nogoods`: `domain_id UUID NOT NULL`, PK `(id, domain_id)`
- `rms_propagation_log`: `domain_id UUID NOT NULL`
- `rms_network_meta`: `domain_id UUID NOT NULL`, PK `(key, domain_id)`

So the cleanup is correctly deleting rows **belonging to the fixture’s domain** from every table currently represented in the schema excerpt.

## Why this gives partial isolation

The returned `PgApi` methods consistently carry `self.domain_id` into SQL predicates. For example:

- `_add_node_raw` sets `pid = self.domain_id` and inserts `domain_id` values for nodes and justifications.
- `add_node` checks existence with `WHERE id = %s AND domain_id = %s`.
- `add_justification`, `retract_node`, `assert_node`, and the `what_if_*` methods use `pid = self.domain_id` in their lookups and updates.

Because each test gets a unique UUID, and because the APIs appear to filter by that UUID, rows for different tests are logically separated even when they live in the same physical tables. Cleanup then deletes only the rows created under that UUID.

That is the intended isolation model: **multi-tenant row isolation by `domain_id`**, not per-test database or per-test schema isolation.

## Where isolation is not complete

Several shared database concerns remain:

1. **Schema/DDL is shared and not domain-scoped.**  
   `PgApi.init_db()` executes `CREATE TABLE IF NOT EXISTS`, `CREATE INDEX IF NOT EXISTS`, and `ALTER TABLE` statements. These are database-wide operations. Concurrent tests can contend on DDL locks or observe schema migrations. `domain_id` cleanup cannot isolate this.

2. **SERIAL sequences are database-global.**  
   In the schema excerpt, `rms_justifications.id` and `rms_propagation_log.id` are `SERIAL PRIMARY KEY`. Their sequences are shared across all domains and are not reset by the teardown `DELETE`. Tests that assert on generated IDs, insertion order, or sequence gaps may be order-dependent.

3. **The cleanup only covers the five listed tables.**  
   If future tables are added, or if tests create additional database objects, the fixture will not clean them.

4. **It only cleans rows for the fixture’s original UUID.**  
   The teardown uses the local `domain_id` value from `tests/conftest.py:25`, not `api.domain_id`. If a test mutates `api.domain_id`, rows written under the mutated value would not be cleaned by this fixture.

5. **Any non-domain-scoped SQL can leak across tests.**  
   The returned 500 lines of `reasons/pg.py` look domain-scoped, but the file is 3,736 lines. We cannot prove all SQL in the file filters by `domain_id` from the excerpt alone.

6. **Direct SQL or tests that bypass `pg_api` are not protected.**  
   The observations show `grep_domain_id_in_tests` and `grep_cleanup_sql_in_tests` returning no matches, which is consistent with tests relying on the fixture. But it does not prove every test uses the fixture or avoids direct database access.

7. **Committed cross-domain damage is not repaired.**  
   Cleanup deletes the fixture’s rows. If a test bugs out and modifies another domain’s rows, the teardown will not undo that.

## Observation caveats

The grep observations are internally inconsistent: `grep_domain_id_in_pg` reports zero matches, but the `read_pg_module` excerpt clearly contains many `domain_id` occurrences. Similarly, `find_cleanup_symbol` returns no definitions because the cleanup is inline fixture teardown, not a named `cleanup` function.

So the grep results should be treated as unreliable or incomplete for this question. The strongest evidence is the `tests/conftest.py` fixture and the returned `reasons/pg.py` excerpt.

## Bottom line

`domain_id` cleanup fully isolates **rows that are correctly written and read under the fixture’s unique domain**. It does **not** fully isolate tests sharing the same tables and database, because schema, indexes, sequences, and any non-domain-scoped or direct database state remain shared.

## Topics to Explore

- [file] `reasons/pg.py` — Audit the full 3,736-line file to confirm every query, update, delete, and migration is correctly scoped by `domain_id`.
- [function] `reasons/pg.py:PgApi._validate_refs` — Verify that cross-domain references are rejected and that justifications cannot point at another domain’s nodes.
- [function] `reasons/pg.py:PgApi.init_db` — Understand exactly which DDL and metadata mutations are shared across tests and whether concurrent `init_db()` calls are safe.
- [general] `serial-sequence-isolation` — Check whether tests assert on `rms_justifications.id` or `rms_propagation_log.id` and therefore depend on shared PostgreSQL sequences.
- [general] `test-fixture-coverage` — Determine whether every database-touching test uses `pg_api` and whether any test opens its own connection or runs direct SQL.

## Beliefs

- `pg-api-fixture-uses-unique-domain-id` — Each `pg_api` fixture instance creates a fresh UUID and passes it to `PgApi` as the test domain.
- `cleanup-deletes-only-fixture-domain` — The teardown deletes rows with `WHERE domain_id = %s` using the fixture’s UUID from all five RMS tables.
- `rms-tables-have-domain-id-columns` — The returned schema defines `domain_id` on `rms_nodes`, `rms_justifications`, `rms_nogoods`, `rms_propagation_log`, and `rms_network_meta`.
- `init-db-runs-shared-ddl` — `PgApi.init_db()` executes non-domain-scoped `CREATE TABLE`, `CREATE INDEX`, and `ALTER TABLE` statements.
- `serial-ids-are-shared-across-domains` — `rms_justifications.id` and `rms_propagation_log.id` use PostgreSQL `SERIAL` sequences that are not reset by per-domain cleanup.
