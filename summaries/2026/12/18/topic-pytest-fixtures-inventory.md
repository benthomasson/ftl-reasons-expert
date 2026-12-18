---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Run `pytest --fixtures` to enumerate fixtures, including plugin-provided ones, and resolve the inconsistent `@pytest.fixture` search result.

## What the observations show

`tests/conftest.py` is the authoritative source here. It clearly defines pytest hooks and a fixture:

- `pytest_configure` at `tests/conftest.py:9` — registers the `pg` marker.
- `pytest_sessionstart` at `tests/conftest.py:26` and `pytest_sessionfinish` at `tests/conftest.py:30` — enforce that tests do not leave new repository-root artefacts.
- `@pytest.fixture` at `tests/conftest.py:48`, followed by `def pg_api()` at `tests/conftest.py:49` — provides a `PgApi` instance, skips when `DATABASE_URL` is unset, yields it, then deletes rows for the generated `domain_id` from the `rms_*` tables and closes the connection.

`pyproject.toml` has only minimal pytest configuration:

- `[tool.pytest.ini_options]` at `pyproject.toml:33`
- `testpaths = ["tests"]` at `pyproject.toml:34`
- Test dependencies include `pytest` and `pytest-cov` at `pyproject.toml:15` and `pyproject.toml:17`
- There is no local `pytest11` entry point or `pytest_plugins` declaration in the observed `pyproject.toml`.

## Run `pytest --fixtures`

Use pytest itself to enumerate fixtures, because it performs runtime discovery through the plugin manager and loaded `conftest.py` files:

```bash
# From the repository root, in the same environment used for tests:
python -m pytest --fixtures
```

Because `testpaths = ["tests"]` is set in `pyproject.toml:34`, no path argument is normally needed. If you want to force discovery through the test tree, run:

```bash
pytest --fixtures tests
```

If the project uses a virtualenv, activate it first, or use the project runner, for example:

```bash
uv run pytest --fixtures
```

`pytest --fixtures` lists:

- built-in pytest fixtures such as `tmp_path`, `monkeypatch`, `capsys`, `caplog`, `request`, etc.
- fixtures provided by installed pytest plugins
- fixtures defined in project `conftest.py` files, including `pg_api` from `tests/conftest.py:48`

For this repository, the expected output should include a section for `tests.conftest` or `tests/conftest.py` containing `pg_api`. The fixture will still be listed even if `DATABASE_URL` is unset; using it will trigger the `pytest.skip("DATABASE_URL not set")` at `tests/conftest.py:51-52`.

Plugin-provided fixtures appear only if the corresponding plugin is installed in the same Python environment. That is why the optional test dependencies in `pyproject.toml:15` and `pyproject.toml:17` matter: the environment running `pytest --fixtures` must match the environment used for the actual test run.

## Resolving the inconsistent `@pytest.fixture` search result

The static search results are false negatives:

- `find_pytest_fixture_decorators` reports zero matches for `@pytest\.fixture`, but `tests/conftest.py:48` contains exactly `@pytest.fixture`.
- `find_pytest_plugin_hooks` reports zero matches for a pattern that includes `pytest_configure` and `def pytest_`, but `tests/conftest.py:9`, `:26`, and `:30` contain those hook definitions.
- `find_fixture_references` reports zero matches for `fixture|fixtures`, but `tests/conftest.py:1` contains `"""Shared fixtures for tests."""` and `tests/conftest.py:48` contains `@pytest.fixture`.

Therefore, the search operations did not scan `tests/conftest.py`, or they were filtered to a narrower scope such as config files or non-test files. The zero result is not evidence that the fixture or hooks are absent. You can verify the file directly with:

```bash
rg -n '@pytest\.fixture|def pytest_|pytest_configure|pytest_session' tests/conftest.py
```

For fixture availability, prefer `pytest --fixtures` over grep. Grep only sees text in repository files; `pytest --fixtures` sees the runtime result after loading `conftest.py`, installed plugins, and pytest internals. The absence of `pytest11` or `entry_points` in the observed `pyproject.toml` is consistent with this repository not defining a local plugin, but it does not mean plugin fixtures are unavailable: plugins installed as packages can still contribute fixtures at runtime.

## Topics to Explore

- [file] `tests/conftest.py` — Contains the local pytest hooks and the `pg_api` fixture definition.
- [function] `tests/conftest.py:pg_api` — Shows the conditional PostgreSQL fixture, yield cleanup, and table deletion behavior.
- [file] `pyproject.toml` — Defines `testpaths`, optional test dependencies, and the absence of local pytest plugin entry points.
- [general] `pytest-fixture-resolution` — How pytest discovers fixtures from conftest files, core, and installed plugins.
- [general] `pytest-plugin-entry-points` — How installed packages expose pytest plugins via `pytest11` entry points and contribute fixtures.

## Beliefs

- `tests-conftest-defines-pg-api-fixture` — `tests/conftest.py:48` defines a `pg_api` fixture that yields a `PgApi` instance and cleans up rows for its generated `domain_id` after the test.
- `pg-api-fixture-skips-without-database-url` — The `pg_api` fixture calls `pytest.skip("DATABASE_URL not set")` when `DATABASE_URL` is absent.
- `pyproject-testpaths-limits-default-discovery-to-tests` — `pyproject.toml:34` sets `testpaths = ["tests"]`, so default pytest discovery is rooted at `tests`.
- `static-fixture-decorator-search-is-false-negative` — The observed zero-match `@pytest.fixture` search contradicts `tests/conftest.py:48` and therefore did not cover that file.
- `repo-has-no-pytest11-entry-point` — The observed `pyproject.toml` contains no `pytest11` entry point, so any plugin-provided fixtures come from installed packages rather than a local plugin declaration.
