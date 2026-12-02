---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Explore how `@pytest.mark.parametrize`, class methods, and `importorskip` make the collected total diverge from a raw `def test_` count.

## Short answer

The provided observations do **not** contain an actual pytest collected-item count. They contain a zero-match pattern scan for the constructs in question:

- `parametrized_tests.total_count == 0`
- `test_classes.total_count == 0`
- `importorskip_usage.total_count == 0`
- `raw_test_definitions.total_count == 0`

So, **within the observed search scope**, there is no evidence of `@pytest.mark.parametrize`, `class Test...`, or `pytest.importorskip` changing the collected total. If those zero counts are complete and accurate, the raw `def test_` count and the collected total would both be zero in that scope.

The concrete collection-related facts we do have are:

- `pyproject.toml:33-34` sets `testpaths = ["tests"]`, so default pytest collection is scoped to `tests/`.
- `tests/conftest.py:9-10` defines `pytest_configure`, which registers the `pg` marker.
- `tests/conftest.py:13-14` defines `pg_available` and `skip_no_pg = pytest.mark.skipif(...)`.
- `tests/conftest.py:17-21` defines `pg_api`, which calls `pytest.skip(...)` if `DATABASE_URL` is unset.
- `tests/conftest.py:23` imports `PgApi` inside the fixture, not via `pytest.importorskip`.

None of the conftest behavior above reduces collection count. It affects skip/error status after collection, because fixtures and `skipif` markers are evaluated during test setup/execution, not during initial item collection.

## How the three mechanisms normally make collected totals diverge

### `@pytest.mark.parametrize`

A raw `def test_` count counts one function once. Pytest instead creates one collected item per parameter set.

For example:

```python
@pytest.mark.parametrize("x", [1, 2, 3])
def test_value(x):
    ...
```

Raw count: `1`.  
Collected count: `3`.

If multiple parametrized decorators are stacked, pytest can produce a cartesian product, multiplying further.

In this snapshot, the observation says:

```text
parametrized_tests.total_count == 0
```

So no decorator-based parametrization was detected in the searched scope. However, the pattern only targets `@pytest.mark.parametrize`; it would not detect dynamic parametrization via `pytest_generate_tests` or indirect `pytest.param` usage elsewhere.

### Class methods

Pytest’s default collection rules collect `test_*` methods only from classes matching its class pattern, typically `Test*`, and excludes classes with `__init__`. The raw regex `^\s*def test_` can match indented methods, but it does not know whether the containing class is collectable.

Examples of divergence:

- A method in `class Helper:` named `test_internal` matches raw `def test_`, but pytest will not collect it.
- A method in `class TestFeature:` named `test_case` is collected.
- An inherited test method may be collected under subclasses while only defined once in source.
- A `unittest.TestCase` class named `class MyTests(...)` will not match `^class Test` but may still be collected by pytest’s unittest integration.

In this snapshot:

```text
test_classes.total_count == 0
```

So no `class Test...` declarations were detected in the searched scope. That means class-based collection rules are not evidenced as contributing divergence here.

### `pytest.importorskip`

`pytest.importorskip` behaves very differently from a fixture skip or a test-level `skipif`.

- If `pytest.importorskip("optional_dep")` is used at module import time, it can skip the entire module during collection. Raw `def test_` occurrences in that file exist, but pytest may report the module as a collection-time skip rather than collecting each function as an individual test item.
- If `importorskip` is used inside a test body, the test is still collected and is skipped later.

In this snapshot:

```text
importorskip_usage.total_count == 0
```

So no `importorskip` usage was detected. The conftest skip is not equivalent: `tests/conftest.py:14` defines `skip_no_pg` with `pytest.mark.skipif`, and `tests/conftest.py:17-21` calls `pytest.skip` inside the `pg_api` fixture. Those still collect the test items and only skip them later.

## Important inconsistency in the observations

The `pytestmark_skips` search reports zero matches:

```text
matches: []
total_count: 0
```

But `tests/conftest.py:14` clearly contains:

```python
skip_no_pg = pytest.mark.skipif(not pg_available, reason="DATABASE_URL not set")
```

That means the `pytestmark_skips` search **could not have included `tests/conftest.py`**, or it was otherwise incomplete. This is important: the zero-match results should not be treated as a complete repository-wide truth unless the search scope is known.

## What is missing

To actually answer “how much does the collected total diverge from raw `def test_` count,” we would need:

- The actual pytest collection output, e.g. `pytest --collect-only -q`.
- The list of test files under `tests/`.
- The exact scope of each regex search.
- Whether dynamic parametrization exists outside the literal decorator pattern.
- Whether there are `async def test_` functions, `unittest.TestCase` classes, inherited test methods, or plugin-generated test items.

## Topics to Explore

- [file] `tests/` — The directory selected by `testpaths`; inspect its test modules to compare raw `def test_` occurrences against actual pytest collection.
- [general] `pytest-collect-only` — Run `pytest --collect-only -q` to get the authoritative collected item count and see parametrization/skip effects.
- [function] `tests/conftest.py:pg_api` — Demonstrates fixture-level skipping, which does not prevent collection.
- [general] `regex-search-scope` — Verify whether the pattern searches included `tests/conftest.py` and all test files, especially because `pytestmark_skips` missed `tests/conftest.py:14`.
- [general] `dynamic-parametrization` — Check for `pytest_generate_tests`, `pytest.param`, async tests, and inherited methods that regex patterns may miss.

## Beliefs

- `pytest-testpaths-is-tests` — `pyproject.toml:34` sets `testpaths = ["tests"]`, restricting default pytest collection to the `tests/` directory.
- `pytest-configure-registers-pg-marker` — `tests/conftest.py:9-10` registers the `pg` marker through `pytest_configure`.
- `conftest-defines-postgres-skipif` — `tests/conftest.py:13-14` derives `pg_available` from `DATABASE_URL` and defines `skip_no_pg` with `pytest.mark.skipif`.
- `pg-api-fixture-skips-at-setup` — `tests/conftest.py:17-21` calls `pytest.skip` inside the `pg_api` fixture when `DATABASE_URL` is unset, so the skip happens after collection.
- `pytestmark-search-excludes-conftest` — The `pytestmark_skips` search cannot have included `tests/conftest.py`, because line 14 contains `pytest.mark.skipif` while the reported match list is empty.
