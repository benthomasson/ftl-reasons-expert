---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Check whether pytest-asyncio or anyio is installed globally or configured elsewhere, since pytest core does not natively run async tests.

## What the observations show

Short answer: **this repository does not declare or configure `pytest-asyncio` or `anyio`**, and there are no async tests currently. That is not the same as proving the plugins are absent from the active Python environment or CI environment.

### 1. Project dependencies do not include an async pytest plugin

In `pyproject.toml`:

- `pyproject.toml:12` sets runtime dependencies to `[]`.
- `pyproject.toml:15` defines the `test` extra as:
  ```toml
  test = ["pytest", "pytest-cov", "pyyaml"]
  ```
  There is no `pytest-asyncio` or `anyio`.
- `pyproject.toml:17` defines `test-pg` similarly, again without an async test plugin.

So if someone runs `pip install -e '.[test]'` or `pip install -e '.[test-pg]'`, this project does not ask pip to install either async plugin.

### 2. Pytest config does not configure async behavior

`pyproject.toml:33-34` contains the only pytest configuration:

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
```

There is no:

- `asyncio_mode`
- `anyio_backend`
- async marker registration
- plugin-specific configuration

That matches the repository searches: `search_pytest_asyncio_configuration` and `search_anyio_configuration` both returned **0 matches**.

### 3. `tests/conftest.py` does not register async support

`tests/conftest.py` has several pytest hooks and fixtures, but none related to async execution:

- `tests/conftest.py:9-10` defines `pytest_configure`, which only registers the `pg` marker:
  ```python
  config.addinivalue_line("markers", "pg: requires PostgreSQL (set DATABASE_URL)")
  ```
- `tests/conftest.py:26-41` defines session lifecycle hooks for checking repository-root artifacts.
- `tests/conftest.py:48-70` defines the `pg_api` fixture.

There is no `pytest_asyncio` import, no `anyio_backend` fixture, and no async plugin hook.

### 4. No async tests currently exist

The search for `async def test_` returned **0 matches**. So the absence of async plugin configuration is currently consistent with the test suite: there are no async test functions that would require `pytest-asyncio` or `anyio`.

### 5. CI is the one unresolved place

The repository has a CI workflow at:

```text
.github/workflows/tests.yml
```

However, the observation only confirms that this file exists. The search for install/test commands matching `pip install|uv sync|pytest|asyncio|anyio` returned **0 matches**, so the provided data does not show how CI installs dependencies or invokes pytest. That means we cannot conclude from these observations whether CI installs `pytest-asyncio` or `anyio` globally or into a CI virtual environment.

### 6. How to check the actual environment

Because pytest plugins are auto-discovered from the installed environment, the repository alone cannot prove a plugin is absent. To check the active environment, use commands such as:

```bash
python -m pip show pytest-asyncio anyio
python -c "import pytest_asyncio, anyio; print('installed')"
pytest --trace-config
```

`pytest --trace-config` is especially useful because it shows which plugins pytest actually loaded.

### Conclusion

Within the codebase:

- `pytest-asyncio` is **not declared** in `pyproject.toml`.
- `anyio` is **not declared** in `pyproject.toml`.
- Neither plugin is configured in `[tool.pytest.ini_options]`.
- Neither plugin is wired into `tests/conftest.py`.
- No `async def test_` functions currently exist.

So if you add async tests in this project, you will likely need to add either `pytest-asyncio` or `anyio` as a test dependency and configure the corresponding plugin or marker usage. But to answer “is it installed globally?”, you must inspect the active Python environment or the contents of `.github/workflows/tests.yml`.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Inspect whether CI installs `pytest-asyncio` or `anyio` and how it invokes pytest.
- [file] `pyproject.toml` — Add or verify async test plugin dependencies and pytest options if async tests are introduced.
- [function] `tests/conftest.py:pytest_configure` — Current pytest marker registration point; would be a place to register async-related markers or config if needed.
- [general] `global-python-environment` — Use `pip show`, direct imports, and `pytest --trace-config` to detect installed pytest plugins.
- [general] `pytest-asyncio-vs-anyio` — Compare configuration and marker requirements before choosing an async test backend.

## Beliefs

- `test-extra-excludes-async-test-plugins` — The `test` optional dependency group in `pyproject.toml:15` contains only `pytest`, `pytest-cov`, and `pyyaml`, with no `pytest-asyncio` or `anyio`.
- `pytest-ini-options-only-set-testpaths` — `pyproject.toml:33-34` configures only `testpaths = ["tests"]` and does not define `asyncio_mode` or `anyio_backend`.
- `conftest-does-not-register-async-plugins` — `tests/conftest.py:9-10` registers only the `pg` marker, and the file contains no `pytest_asyncio` or `anyio` integration.
- `repo-contains-no-async-test-functions` — A search for `async def test_` returned zero matches.
- `ci-test-setup-is-unverified` — `.github/workflows/tests.yml` exists, but the provided search result contains no matching install or pytest invocation commands, so CI plugin installation cannot be inferred.
