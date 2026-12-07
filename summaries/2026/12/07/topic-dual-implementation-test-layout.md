---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Decide where the parity test should live and whether it should depend on `pg_api` or only in-memory data.

# Where the parity test should live and whether it should depend on `pg_api`

Based on the observed codebase, there are **no existing mentions of “parity”** (`find_parity_mentions` returned zero matches). The only PostgreSQL test fixture is `pg_api` defined in `tests/conftest.py` at line 18. It provides a real `PgApi` instance with a unique `domain_id`, calls `init_db()`, and cleans up all test data afterward. It also skips automatically when `DATABASE_URL` is not set (`tests/conftest.py` lines 12–15, 19–20).

Therefore:

- **Location**: The parity test should live in a test module that already uses the `pg_api` fixture, such as `tests/test_pg.py`, or in a new dedicated file (e.g. `tests/test_parity.py`) if it is intended to cover both backends symmetrically. It should **not** live in `tests/conftest.py`, which is only for fixtures.
- **Dependency**: It **should depend on `pg_api`** for the PostgreSQL side because a real PostgreSQL instance is required to verify parity with the in‑memory SQLite backend. Relying only on in‑memory data would not exercise PostgreSQL and would defeat the purpose of a parity test.
- **Marking**: The test should be marked with the existing `pg` marker (registered in `tests/conftest.py` line 10) or use the `skip_no_pg` marker (line 12) so that it is skipped cleanly when `DATABASE_URL` is absent.
- **In‑memory side**: The test should also create an in‑memory SQLite backend (likely via `reasons.api` or `reasons.pg`—note that `reasons_lib/api.py` and `reasons_lib/pg.py` are only backwards‑compatibility shims) and compare observable behaviour (e.g. `add_node`, `show_node`, `retract_node`) against the same operations performed through `pg_api`.

**What is missing**: The observations do not include the SQLite implementation or the public API surface beyond the shims and dispatch tests, so the exact parity assertions and the precise test file name cannot be determined from the given data. However, the decision to place the test alongside `pg_api` usage and to depend on that fixture is clearly supported.

## Topics to Explore

- [file] `tests/test_pg.py` — Existing PostgreSQL tests that use the `pg_api` fixture; a parity test could be added here.
- [file] `tests/conftest.py` — Defines the `pg_api` fixture and the `pg` marker; shows how PostgreSQL tests are skipped and cleaned up.
- [function] `tests/conftest.py:pg_api` — The fixture that provides a real PostgreSQL connection with unique domain isolation.
- [file] `reasons/api.py` — The real API module behind the `reasons_lib/api.py` shim; likely contains the SQLite backend entry points for comparison.
- [file] `reasons/pg.py` — The real PostgreSQL module behind the `reasons_lib/pg.py` shim; contains `PgApi` used by the fixture.

## Beliefs

- `parity-test-should-use-pg-api-fixture` — A parity test comparing SQLite and PostgreSQL must depend on the `pg_api` fixture because that fixture provides a real, isolated PostgreSQL instance.
- `pg-api-fixture-requires-database-url` — The `pg_api` fixture skips the test when `DATABASE_URL` is not set (tests/conftest.py lines 12–15, 19–20).
- `pg-api-fixture-cleans-up-test-data` — After each test, the `pg_api` fixture deletes rows for its unique `domain_id` from all PostgreSQL tables (tests/conftest.py lines 31–39).
- `reasons-lib-api-is-a-shim` — `reasons_lib/api.py` re-exports from `reasons.api` and is a backwards-compatibility shim.
- `reasons-lib-pg-is-a-shim` — `reasons_lib/pg.py` re-exports from `reasons.pg` and is a backwards-compatibility shim.
