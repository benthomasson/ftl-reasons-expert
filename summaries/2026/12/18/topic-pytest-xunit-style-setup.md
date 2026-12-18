---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Pytest’s discovery and invocation rules for module-level `setup_function`.

# Pytest module-level `setup_function`: discovery and invocation

## What the observations show

- `find_setup_function_defs` and `find_all_setup_function_mentions` both returned `total_count: 0`.
- `find_xunit_style_hooks` also returned `total_count: 0`, so no `setup_module`, `setup_function`, `setup_method`, or `setup_class`-style hooks were found.
- `pyproject.toml:34` sets:

  ```toml
  [tool.pytest.ini_options]
  testpaths = ["tests"]
  ```

  So a bare `pytest` invocation discovers tests under `tests/`.
- `tests/conftest.py` contains pytest hooks and a fixture, but no xunit-style setup function:
  - `pytest_configure` at `tests/conftest.py:9`
  - `pytest_sessionstart` at `tests/conftest.py:26`
  - `pytest_sessionfinish` at `tests/conftest.py:30`
  - `pg_api` fixture at `tests/conftest.py:48`

Therefore, in this repository as observed, there is no module-level `setup_function` for pytest to discover or invoke.

## Pytest discovery rules for module-level `setup_function`

Pytest’s classic xunit-style hooks are recognized by the Python test collector, not as normal pytest plugin hooks.

- Pytest collects test modules under `testpaths` using the default file patterns unless overridden. Here that means `tests/` from `pyproject.toml:34`.
- While collecting a test module, pytest looks for a module-level callable named exactly `setup_function`.
- It must be defined in the test module itself. Putting `setup_function` in `tests/conftest.py` does not make it a global xunit-style setup function for all tests.
- It does not need `@pytest.fixture`; it is not a fixture.
- It is not collected as a test because its name does not match pytest’s test naming patterns.
- It applies only to test items from that module, not to other modules.

Pytest also recognizes the matching `teardown_function(function)` in the same module.

## Invocation rules

When a module defines `setup_function`:

- Pytest calls it once before each module-level test function item in that module.
- It receives the test function object as its single positional argument:

  ```python
  def setup_function(function):
      ...
  ```

- It does not receive a `request` object and cannot request fixtures by parameter name.
- For parameterized tests, pytest creates multiple test items, so `setup_function` runs once per parameterized invocation, not just once per function definition.
- It is separate from `setup_module`, which runs once per module, and from `setup_method`, which is used for test methods inside classes.
- `teardown_function(function)`, if present, runs after the corresponding test function.
- Because pytest implements xunit-style setup as an autouse fixture, its exact interleaving with other fixtures follows normal fixture ordering. In general, module/session-scoped setup occurs before it, and function-scoped fixture teardown occurs around it according to fixture dependency and autouse ordering.

## What this means for this repository

Because the searches found zero `setup_function` definitions or mentions, pytest will not invoke any module-level `setup_function` in this codebase.

The visible setup behavior in `tests/conftest.py` comes from:

- session hooks such as `pytest_sessionstart` and `pytest_sessionfinish`
- the explicit `pg_api` fixture at `tests/conftest.py:48`

Those are not module-level xunit `setup_function` hooks.

To confirm whether any individual test module defines `setup_function`, you would need the contents of the test files under `tests/`; the observations report no matches repo-wide, but the individual test module contents are not included.

## Topics to Explore

- [file] `tests/conftest.py` — Shows the repo’s actual pytest hooks and fixtures; none are xunit-style `setup_function`.
- [file] `pyproject.toml` — Contains the `testpaths = ["tests"]` setting at line 34.
- [general] `pytest-xunit-style-hooks` — Learn the differences between `setup_module`, `setup_function`, `setup_method`, and `setup_class`.
- [general] `pytest-fixture-ordering` — Understand autouse fixture ordering relative to explicitly requested fixtures.
- [repo] `tests` — Inspect the individual test modules to confirm no module-level `setup_function` exists and see which fixtures are requested.

## Beliefs

- `no-setup-function-in-repo` — The repository-wide search found zero definitions and zero mentions of `setup_function`.
- `no-xunit-style-hooks-in-repo` — The search for `setup_*`/`teardown_*` module, function, method, and class hooks found zero matches.
- `pytest-discovers-under-tests` — `pyproject.toml` sets `testpaths = ["tests"]`, so bare `pytest` discovery is rooted at `tests/`.
- `conftest-pg-api-fixture-skips-without-database-url` — `tests/conftest.py:pg_api` calls `pytest.skip` when `DATABASE_URL` is not set.
- `conftest-sessionfinish-fails-on-new-root-entries` — `tests/conftest.py:pytest_sessionfinish` sets `session.exitstatus` to `pytest.ExitCode.TESTS_FAILED` when new non-tool entries appear in the repository root.
