---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Determine whether tests intentionally use the PostgreSQL fixture instead of module patching.

## Verdict

Yes — for the `PgApi` behavior tests in `tests/test_pg.py`, the suite intentionally uses the real PostgreSQL fixture `pg_api` instead of patching `reasons.pg.PgApi`. The separate dispatch/CLI tests in `tests/test_pg_dispatch.py` intentionally use module patching instead. These are two different test layers, not inconsistent choices.

## Evidence

### 1. The fixture connects to a real database

`tests/conftest.py:43-44` computes PostgreSQL availability from `DATABASE_URL`:

```python
pg_available = bool(os.environ.get("DATABASE_URL"))
skip_no_pg = pytest.mark.skipif(not pg_available, reason="DATABASE_URL not set")
```

Then `tests/conftest.py:47-60` defines `pg_api`, which imports and instantiates the real `PgApi`:

```python
@pytest.fixture
def pg_api():
    ...
    from reasons.pg import PgApi

    conninfo = os.environ["DATABASE_URL"]
    domain_id = str(uuid.uuid4())
    api = PgApi(conninfo, domain_id)
    api.init_db()

    yield api
```

This is not a mock or monkeypatch. It opens a real psycopg connection through `reasons.pg.PgApi`, initializes the schema, and gives each test a unique `domain_id`.

Cleanup is also real-database cleanup in `tests/conftest.py:62-69`: it rolls back, deletes rows for the test `domain_id` from `rms_propagation_log`, `rms_justifications`, `rms_nogoods`, `rms_network_meta`, and `rms_nodes`, commits, and closes the connection. That lifecycle strongly indicates deliberate integration testing.

### 2. `tests/test_pg.py` opts into the real fixture at module scope

`tests/test_pg.py:6-8` imports the skip marker and marks the whole module:

```python
from tests.conftest import skip_no_pg

pytestmark = [pytest.mark.pg, skip_no_pg]
```

The `pg` marker is registered in `tests/conftest.py:8-9`:

```python
def pytest_configure(config):
    config.addinivalue_line("markers", "pg: requires PostgreSQL (set DATABASE_URL)")
```

Every test in the returned portion of `tests/test_pg.py` requests `pg_api`, for example `tests/test_pg.py:13-16`:

```python
def test_add_premise(self, pg_api):
    result = pg_api.add_node("a", "Alpha premise")
    assert result["node_id"] == "a"
    assert result["truth_value"] == "IN"
    assert result["type"] == "premise"
```

The tests directly exercise `add_node`, `retract_node`, `assert_node`, `show_node`, `get_status`, `search`, etc. against the live `PgApi`. In the visible `tests/test_pg.py` content, there is no use of `patch`, `monkeypatch`, `mocker`, or `unittest.mock`.

### 3. Patching is used where appropriate: dispatch tests

The blanket interpretation “PostgreSQL tests never patch” would be wrong. `tests/test_pg_dispatch.py:4` imports mocking tools:

```python
from unittest.mock import patch, MagicMock
```

And `tests/test_pg_dispatch.py:20-22` patches `reasons.pg.PgApi`:

```python
mock_pg = MagicMock()
mock_pg.get_status.return_value = {"total": 5}
with patch("reasons.pg.PgApi") as MockPgApi:
    ...
    result = _pg_dispatch("postgresql://...", "proj-1", "get_status")
```

That file also patches `reasons.api.export_network` in the markdown-export tests, e.g. around `tests/test_pg_dispatch.py:145`. These tests are verifying dispatch, argument mapping, and export formatting without requiring a live database. That is intentional unit-level testing.

So the pattern is:

| Test file | Intent | Backend strategy |
|---|---|---|
| `tests/test_pg.py` | Verify real `PgApi` behavior and SQL semantics | Real `pg_api` fixture, skipped without `DATABASE_URL` |
| `tests/test_pg_dispatch.py` | Verify dispatch, CLI wiring, import/export routing | `unittest.mock.patch` / `MagicMock` |

### 4. One observation is misleading

The observation `find_module_patching_in_pg_tests` reports `total_count: 0`, but `tests/test_pg_dispatch.py` clearly contains `patch` and `MagicMock`. That search was likely scoped only to `tests/test_pg.py`, or the search result is unreliable. The raw file content is sufficient: `tests/test_pg.py` uses the real fixture, while `tests/test_pg_dispatch.py` uses patching.

## Conclusion

The PostgreSQL fixture is not accidental. `tests/test_pg.py` is intentionally an integration-test module: it uses `pg_api`, requires `DATABASE_URL`, connects to a real PostgreSQL database, and skips otherwise. Module patching is intentionally reserved for the dispatch/CLI/unit-test layer in `tests/test_pg_dispatch.py`.

## Topics to Explore

- [file] `tests/conftest.py` — Defines the real `pg_api` fixture, skip behavior, unique `domain_id`, and cleanup lifecycle.
- [file] `tests/test_pg.py` — Full integration coverage of `PgApi` behavior against a live PostgreSQL database.
- [file] `tests/test_pg_dispatch.py` — Shows where `PgApi` is intentionally mocked for dispatch and CLI routing tests.
- [file] `reasons/pg.py` — Implements the actual PostgreSQL API, schema, transactions, and table names used by fixture cleanup.
- [general] `pg-test-ci-configuration` — How CI sets `DATABASE_URL`, runs or skips `pytest.mark.pg`, and provisions PostgreSQL for integration tests.

## Beliefs

- `test-pg-requires-database-url` — `tests/test_pg.py` is skipped unless `DATABASE_URL` is set because its module-level `pytestmark` includes `skip_no_pg`.
- `pg-api-fixture-uses-real-pgapi` — The `pg_api` fixture imports and instantiates `reasons.pg.PgApi` with `DATABASE_URL` and a unique UUID `domain_id`.
- `pg-api-fixture-cleans-test-domain` — The fixture deletes rows for its `domain_id` from `rms_propagation_log`, `rms_justifications`, `rms_nogoods`, `rms_network_meta`, and `rms_nodes` after each test.
- `test-pg-dispatch-mocks-pgapi` — `tests/test_pg_dispatch.py` patches `reasons.pg.PgApi` with `MagicMock` to test dispatch behavior without a live database.
- `pg-marker-registered-in-conftest` — The `pg` pytest marker is registered in `tests/conftest.py:pytest_configure`.
