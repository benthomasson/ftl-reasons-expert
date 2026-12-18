---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Verify finalizer registration and LIFO ordering when mixing `request.addfinalizer` with yield-fixture teardown.

## What the observations show

The snapshot does **not** contain a case that mixes `request.addfinalizer` with yield-fixture teardown.

- `find_addfinalizer_usages` reports `total_count: 0`, so no `request.addfinalizer` call sites were found in the searched code.
- `find_finalizer_mentions_in_tests` also reports `total_count: 0`, so no tests mention finalizers.
- `find_pytest_fixtures_in_tests` reports `total_count: 0`, so no fixtures were found in the test files by that search.
- `tests/conftest.py` does contain one yield fixture: `pg_api` is declared around `tests/conftest.py:47-48`, yields at `tests/conftest.py:60`, and cleans up at `tests/conftest.py:63-69`.
- `pg_api` does **not** call `request.addfinalizer`. Its teardown is entirely the code after `yield api`.
- There is an inconsistency: `find_yield_fixtures_in_conftest` reports zero matches, but `read_test_conftest` clearly shows `yield api` at `tests/conftest.py:60`. Treat that search result as unreliable or incomplete.

Because no observed fixture both registers an `addfinalizer` and has a yield teardown, there is no actual mixed finalizer stack to inspect. Therefore, **LIFO interleaving cannot be verified from these observations alone**.

## Expected pytest semantics, if you add a mixed fixture

Pytest runs fixture finalizers in LIFO order: last registered, first executed. A yield fixture’s post-`yield` block is itself a finalizer that resumes the generator.

If you write:

```python
@pytest.fixture
def mixed(request):
    request.addfinalizer(fn)  # registered first
    yield
    teardown()                # registered later, when generator yields
```

then under LIFO, `teardown()` should run before `fn`. That is the opposite of the common intuition that `request.addfinalizer` is the “outer” cleanup. However, this repo does not currently show such a fixture, so that behavior is not verified here.

The only observed yield fixture, `pg_api`, is a pure yield fixture. Its cleanup block at `tests/conftest.py:63-69` rolls back, deletes from `rms_propagation_log`, `rms_justifications`, `rms_nogoods`, `rms_network_meta`, and `rms_nodes`, commits, and closes the connection. If an `addfinalizer` were later added before `yield api`, it would likely run after this whole cleanup block, including `api.close()`, which could be dangerous.

The `pytest_sessionfinish` hook at `tests/conftest.py:29` is a session hook, not a fixture finalizer, so it does not participate in fixture-level LIFO ordering.

## Topics to Explore

- [file] `tests/conftest.py` — Contains the only observed yield fixture, `pg_api`, plus session-level hooks; inspect the teardown block and any future finalizer additions.
- [function] `tests/conftest.py:pg_api` — The yield fixture whose post-`yield` cleanup would be ordered against any `request.addfinalizer` if one is added.
- [general] `addfinalizer-search` — Re-run a repo-wide search for `addfinalizer` and `finalizer`; the current observation reports zero matches and no mixed case.
- [general] `pytest-finalizer-order-test` — Add a small event-log fixture/test to assert the actual order of `request.addfinalizer` versus post-`yield` teardown.
- [general] `pytest-version-ordering` — Confirm the installed pytest version, because finalizer implementation details should be checked against that exact version.

## Beliefs

- `tests-conftest-defines-pg-api-yield-fixture` — `tests/conftest.py` defines `pg_api` as a `@pytest.fixture` with `yield api` and post-yield cleanup.
- `pg-api-teardown-deletes-domain-scoped-rows` — The `pg_api` teardown rolls back, deletes from five `rms_*` tables filtered by `domain_id`, commits, and closes the connection.
- `addfinalizer-not-present-in-observations` — The provided `find_addfinalizer_usages` result reports zero `addfinalizer` matches, so no `request.addfinalizer` call site is visible in the snapshot.
- `yield-fixture-search-contradicts-conftest-content` — `find_yield_fixtures_in_conftest` reports zero matches while `read_test_conftest` contains `yield api`, so that search result is unreliable.
- `mixed-finalizer-ordering-unverified` — No observed fixture both calls `request.addfinalizer` and has yield teardown, so LIFO interleaving cannot be verified from the observations.
