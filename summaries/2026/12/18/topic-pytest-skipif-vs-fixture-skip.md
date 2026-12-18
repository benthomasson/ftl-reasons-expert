---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Understand why mark-based skips can happen before fixture setup, while `pytest.skip` inside a fixture happens during setup.

The difference is about **when pytest evaluates the skip** in the test item lifecycle.

A pytest test item goes roughly through:

1. **Collection** — pytest imports test modules and collects test functions plus their marks.
2. **Setup** — pytest resolves and runs fixtures for the item.
3. **Call** — pytest runs the test function body.
4. **Teardown** — pytest tears down fixtures.

A `pytest.mark.skipif` is declarative metadata attached to the test item. Pytest’s skipping machinery checks that mark **before fixture setup begins**. If the condition is true, pytest skips the item without executing its fixture closure.

In this repo, `tests/conftest.py:45` defines:

```python
skip_no_pg = pytest.mark.skipif(not pg_available, reason="DATABASE_URL not set")
```

and `tests/test_pg.py:9` applies it at module level:

```python
pytestmark = [pytest.mark.pg, skip_no_pg]
```

So every test in `tests/test_pg.py` inherits the `skipif` mark. When `DATABASE_URL` is missing, pytest can decide “skip this item” before running `pg_api` or any other fixture for that item. That is why a mark-based skip can appear **before fixture setup**.

By contrast, `pg_api` is a normal fixture in `tests/conftest.py:48-52`:

```python
@pytest.fixture
def pg_api():
    """Provide a PgApi instance with a unique domain_id, cleaned up after test."""
    if not pg_available:
        pytest.skip("DATABASE_URL not set")
```

If an unmarked test requests `pg_api`, pytest has already decided not to skip the item, so it enters fixture setup and starts executing the `pg_api` function body. At `tests/conftest.py:52`, the fixture calls `pytest.skip(...)`. That raises pytest’s skip exception **while the fixture is being set up**, so the test is reported as skipped during setup. The fixture never reaches its `yield`, never imports `reasons.pg.PgApi`, and never calls `api.init_db()`.

So the two skip paths are redundant but happen at different phases:

- `skip_no_pg` at `tests/conftest.py:45` is a declarative mark. Pytest checks it before fixture setup, so `pg_api` never runs.
- `pytest.skip(...)` at `tests/conftest.py:52` is imperative code inside the fixture. It runs only after fixture setup has begun, so the skip is recorded during setup.

The `pg` marker registration at `tests/conftest.py:10` is unrelated to skip timing; it only registers the custom marker name.

## Topics to Explore

- [file] `tests/test_pg.py` — Shows module-level `pytestmark` applying `skip_no_pg` to every test in the module.
- [function] `tests/conftest.py:pg_api` — Demonstrates an imperative fixture-time skip before importing `PgApi` or initializing the database.
- [general] `pytest-item-lifecycle` — Explore the collection, setup, call, and teardown phases and where marks versus fixtures are evaluated.
- [file] `tests/test_mcp_server.py` — Compares `pytest.importorskip` at module import time with fixture-time skipping.
- [general] `pytest-skip-vs-skipif` — Understand declarative skip marks versus imperative `pytest.skip` exceptions.

## Beliefs

- `test-pg-uses-module-level-skip-mark` — `tests/test_pg.py:9` assigns `skip_no_pg` to `pytestmark`, so every test in that module inherits the skipif condition.
- `skip-no-pg-prevents-fixture-setup` — When `DATABASE_URL` is unset, the module-level `skip_no_pg` mark prevents `pg_api` fixture setup from running for tests in `tests/test_pg.py`.
- `pg-api-fixture-skips-during-setup` — The `pg_api` fixture calls `pytest.skip` at `tests/conftest.py:52`, so unmarked tests requesting it are skipped while resolving the fixture.
- `pg-available-is-computed-at-import` — `pg_available` is computed from `DATABASE_URL` at `tests/conftest.py:44` and reused by both the skip mark and the fixture guard.
- `pytest-configure-registers-pg-marker` — `pytest_configure` registers the `pg` marker at `tests/conftest.py:10`, separate from skip behavior.
