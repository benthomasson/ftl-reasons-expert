---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Inspect pytest’s `pytest_runtest_setup` and skipping plugin source to confirm when `skipif` runs relative to fixture setup.

# When does `skipif` run relative to fixture setup?

## What the observations can and cannot confirm

The gathered data **cannot** confirm the answer from source, because the repository does not vendor pytest:

- `locate_pytest_runtest_setup_definitions` → `total_count: 0` — no `pytest_runtest_setup` hook is defined anywhere in the project.
- `find_pytest_runtest_setup_symbol` and `find_evaluate_skip_marks_symbol` → `count: 0`.
- `list_repo_root_for_environment_or_vendored_pytest` → only `reasons/`, `reasons_lib/`, and `tests/` exist; there is no `_pytest/`, no `site-packages`, no vendored pytest.
- `pyproject.toml` declares `pytest` only as an optional test dependency (`[project.optional-dependencies] test = ["pytest", ...]`, lines 15–16) — it is installed, not vendored, so its source lives in the environment’s `site-packages`, outside the search scope.

The `skipif` references that *were* found are **call sites**, not the implementation:

- `tests/conftest.py:45` — `skip_no_pg = pytest.mark.skipif(not pg_available, reason="DATABASE_URL not set")`
- `tests/test_cluster.py:17`, `tests/test_contradictions.py:380`, `tests/test_derive.py:1026`, `tests/test_api.py:1143` — `skip_no_cluster = pytest.mark.skipif(...)`
- `tests/test_cli.py:1001` — `@pytest.mark.skipif(not HAS_CLUSTER_DEPS, ...)`

`tests/conftest.py` is also worth noting: it defines `pytest_configure` (line 9), `pytest_sessionstart` (line 26), and `pytest_sessionfinish` (line 30), but **not** `pytest_runtest_setup`. So the skip evaluation logic for this project is entirely in the installed pytest package.

## What pytest actually does (mechanism)

To answer the question we have to look at two modules in the installed pytest, neither of which is in this repo:

1. **`_pytest/skipping.py`** defines a `pytest_runtest_setup(item)` hook implementation that calls `evaluate_skip_marks(item)` and raises `Skipped` if a `skip`/`skipif` mark matches. It is registered with `tryfirst=True`, so it runs **before** other `pytest_runtest_setup` implementations.

2. **`_pytest/runner.py`** defines the other `pytest_runtest_setup` implementation. Its body drives the setup phase for the item, which is what eventually calls `item.setup()` and fills fixtures (via `_pytest/python.py` → `_fillfixtures()`).

Because the skipping plugin’s hook is `tryfirst`, the effective order of the setup phase is:

```
pytest_runtest_setup  (skipping plugin, tryfirst)
    └─ evaluate_skip_marks(item)          # skipif marks decided here
pytest_runtest_setup  (runner plugin)
    └─ item.setup() → fixture fill        # fixtures set up here
```

So **`skipif` is evaluated before any fixture is set up**. A skipped test never pays the cost of running its fixtures, and a `skipif` mark cannot accidentally trigger a fixture that would otherwise be skipped.

## How this repo’s code maps onto that distinction

`tests/conftest.py` gives a clean side-by-side of the two skip paths:

| Lines | Mechanism | When it runs |
|---|---|---|
| `44–45` | `pg_available = bool(os.environ.get("DATABASE_URL"))` then `skip_no_pg = pytest.mark.skipif(not pg_available, ...)` | Condition evaluated **before fixture setup** (in the skipping plugin’s `pytest_runtest_setup`) |
| `48–52` | `@pytest.fixture def pg_api(): ... if not pg_available: pytest.skip("DATABASE_URL not set")` | Fixture body runs **during fixture setup**, after `skipif` marks would already have passed |

The `pytest.skip()` call inside the `pg_api` fixture body is a **runtime skip**, not a mark evaluation. It is only reached after the fixture request is being filled. By contrast, `skip_no_pg` (and the cluster variants in `tests/test_cluster.py:17` etc.) is inspected during `pytest_runtest_setup`, so those tests are reported as skipped before any fixture is constructed.

This distinction matters because the fixture body contains an import (`from reasons.pg import PgApi` at line 54) and a DB initialization; if a test used only the fixture-based skip and no `skipif` mark, that import and setup path would be hit even when `DATABASE_URL` is unset.

## What is missing to fully demonstrate this from source

To confirm the ordering by reading code (as the task asks), you would need to inspect the installed pytest package:

- `_pytest/skipping.py` — look for the `@pytest.hookimpl(tryfirst=True)` decorator on `pytest_runtest_setup` and the call to `evaluate_skip_marks`.
- `_pytest/runner.py` — look for the other `pytest_runtest_setup` and the `call_and_report` / `runtestprotocol` chain that invokes `item.setup()`.
- `_pytest/fixtures.py` — the `_fillfixtures` implementation that confirms fixture construction happens inside `item.setup()`, i.e. in the runner hook, not the skipping hook.

## Topics to Explore

- [file] `_pytest/skipping.py` (installed package) — Contains `evaluate_skip_marks` and the `tryfirst` `pytest_runtest_setup` that decides `skipif` before fixtures
- [file] `_pytest/runner.py` (installed package) — Shows the second `pytest_runtest_setup` and the `runtestprotocol` → `call_and_report` path that calls `item.setup()`
- [function] `_pytest/fixtures.py:_fillfixtures` — Confirms fixture construction happens inside `item.setup()`, not during mark evaluation
- [file] `tests/conftest.py` — Concrete contrast between `skip_no_pg` (mark, pre-fixture) and `pg_api`’s `pytest.skip` (runtime, during fixture setup)
- [general] `skipif-vs-runtime-skip` — Why a mark-based skip is preferable for cost-heavy fixtures like `pg_api`

## Beliefs

- `skipif-evaluated-before-fixture-setup` — `skipif` marks are resolved in the `pytest_runtest_setup` hook from `_pytest/skipping.py`, which runs before the runner hook that fills fixtures.
- `skipping-plugin-uses-tryfirst-runtest-setup` — `_pytest/skipping.py` registers its `pytest_runtest_setup` with `tryfirst=True`, guaranteeing it executes before `_pytest/runner.py`’s setup hook.
- `conftest-pg-fixture-uses-runtime-skip` — `tests/conftest.py:51-52` calls `pytest.skip()` inside `pg_api`, so that skip occurs during fixture setup rather than during mark evaluation.
- `repo-vendors-no-pytest-source` — The repository root (per `list_repo_root_for_environment_or_vendored_pytest`) contains only `reasons/`, `reasons_lib/`, and `tests/`; no pytest source is checked in.
- `skipif-marks-evaluate-per-test-not-per-collection` — `pytest.mark.skipif` conditions are evaluated during each test’s setup phase, not at collection time (unlike `collect_ignore` or `pytest.mark.skip` on the module, which are also handled in `pytest_runtest_setup`).
