---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Understand how pytest discovers sync, async, and class-based tests so zero-match searches can be interpreted correctly.

## How pytest discovers tests in this repo

Pytest’s collection is primarily **name-based**, with defaults overridden only where pytest configuration says so. In the observed configuration, `pyproject.toml` has `[tool.pytest.ini_options]` with `testpaths = ["tests"]` around lines 32–33. That means pytest starts discovery under `tests/` and then applies its default file/class/function naming rules.

### File and module discovery

- Pytest will look under `tests/` because of `testpaths = ["tests"]` in `pyproject.toml`.
- The default file patterns are `test_*.py` and `*_test.py`, so `tests/test_any_mode.py` is collectable.
- `tests/conftest.py` is not a test module. It is loaded for hooks and fixtures before tests run.

### Class-based test discovery

By default, pytest collects classes whose names start with `Test`. It then collects methods inside those classes whose names start with `test`.

The supplied `tests/test_any_mode.py` clearly has class-based tests:

- `class TestAnyModeAdd` at line 14
- `class TestAnyModeAddJustification` at line 81
- `class TestPremiseCountWarning` at line 110
- `class TestRestorationHints` at line 144

These classes have test methods such as `test_any_creates_separate_justifications` at line 17. Pytest would normally collect each of these as class-based test items and pass `self` plus any fixture arguments, such as the local `db` fixture defined at lines 7–11.

This is important because the observation block reports:

```json
"class_based_tests": {
  "pattern": "class Test",
  "matches": [],
  "total_count": 0
}
```

That zero-match result is **contradicted directly by the file contents**. It must be treated as a false negative, not as evidence that there are no class-based tests.

### Sync test discovery

The observed tests in `tests/test_any_mode.py` are sync methods using `def test_...`, for example:

- `def test_any_creates_separate_justifications(self, db):` at line 17
- `def test_any_survives_single_retraction(self, db):` at line 28
- `def test_any_goes_out_when_all_retracted(self, db):` at line 39

Pytest discovers these by method name inside discovered `Test*` classes. It also discovers top-level functions named `test_*`, though this file primarily uses class-based tests.

The local fixture `db` at lines 7–11 is decorated with `@pytest.fixture`, so it is not collected as a test itself. It is injected into test methods by argument name.

### Async test discovery

Pytest core does not natively execute async test coroutines. Async tests require a plugin such as `pytest-asyncio` or `anyio`. Pytest may still discover an `async def test_*` by name, but execution behavior depends on the pytest version and installed plugins; typically it warns, skips, or fails without suitable async support.

In the observed test file, there are no `async def test` methods. All observed test methods are sync `def test_...` methods. Also, the `test` optional dependency group in `pyproject.toml` line 14 lists only:

```toml
test = ["pytest", "pytest-cov", "pyyaml"]
```

There is no `pytest-asyncio`, `anyio`, or similar async plugin in that dependency group. So the `async_test_functions` zero-match result is consistent with the observed file being sync-only.

However, the `async_marks_and_plugins` zero-match result is also suspect. Its pattern includes `pytest\.mark`, and `tests/conftest.py` line 13 contains:

```python
skip_no_pg = pytest.mark.skipif(not pg_available, reason="DATABASE_URL not set")
```

That is not an async mark, but it means the aggregate zero-match for `pytestmark|pytest\.mark|asyncio|anyio` is a false negative because `pytest.mark` is present. Inspecting the actual content shows no `asyncio`, `anyio`, or `pytestmark` usage in the observed files.

### Collection hooks and overrides

The observed files do not show custom collection overrides such as:

- `python_classes`
- `python_functions`
- `python_files`
- `pytest_collection_modifyitems`
- `pytest_pycollect_makeitem`
- `collect_ignore`

`tests/conftest.py` defines `pytest_configure` at line 8 and registers the `pg` marker at lines 8–9, but that does not change pytest’s default test discovery rules. It also defines the `pg_api` fixture at line 17, which affects fixture availability and skipping, not collection naming.

Therefore, for the observed files, pytest’s default discovery behavior applies.

## Interpreting zero-match searches correctly

Use these rules for this codebase:

- A zero-match search is not authoritative by itself. Compare it against actual file contents.
- `class Test` zero-match is wrong: `tests/test_any_mode.py` contains `class TestAnyModeAdd` at line 14, plus three more `Test*` classes.
- `pytestmark|pytest\.mark|asyncio|anyio` zero-match is also wrong as an aggregate because `tests/conftest.py` line 13 contains `pytest.mark.skipif`. That mark is for PostgreSQL skipping, not async tests.
- `async def test` zero-match is consistent with the observed test file: it contains only sync `def test_...` methods.
- The authoritative way to resolve discovery questions is to run pytest’s own collector, for example `pytest --collect-only -q tests`, and inspect the reported node IDs.
- To prove there are no async tests repo-wide, search or collect the entire `tests/` tree. The current observations cover only `tests/test_any_mode.py` and `tests/conftest.py`, so repo-wide claims are still underdetermined.

## Topics to Explore

- [file] `tests/test_any_mode.py` — Contains concrete class-based sync tests that directly contradict the aggregate zero-match for `class Test`.
- [file] `pyproject.toml` — Shows `testpaths = ["tests"]` and the test dependency group, including the absence of an obvious async plugin.
- [function] `tests/conftest.py:pytest_configure` — Registers the `pg` marker but does not alter pytest’s collection naming rules.
- [general] `pytest-collect-only` — Run `pytest --collect-only -q tests` to let pytest itself enumerate discovered sync, class-based, and any async test items.
- [general] `async-test-plugin-configuration` — Check whether pytest-asyncio or anyio is installed globally or configured elsewhere, since pytest core does not natively run async tests.

## Beliefs

- `pytest-testpaths-targets-tests` — `pyproject.toml` sets `testpaths = ["tests"]`, so pytest collection starts under `tests/`.
- `class-test-matches-exist-despite-zero-aggregate` — `tests/test_any_mode.py` contains `class TestAnyModeAdd` at line 14, `TestAnyModeAddJustification` at line 81, `TestPremiseCountWarning` at line 110, and `TestRestorationHints` at line 144, making the `class Test` zero-match aggregate a false negative.
- `observed-test-methods-are-sync` — All observed test methods in `tests/test_any_mode.py` use `def test_...`, such as line 17, rather than `async def test_...`.
- `test-extra-lacks-async-plugin` — `pyproject.toml` line 14 lists only `pytest`, `pytest-cov`, and `pyyaml` in the `test` extra, with no `pytest-asyncio` or `anyio`.
- `conftest-registers-pg-marker-without-collection-override` — `tests/conftest.py:pytest_configure` at lines 8–9 registers the `pg` marker, and `skip_no_pg` at line 13 uses `pytest.mark.skipif`, but no collection hook or custom python test pattern is defined.
