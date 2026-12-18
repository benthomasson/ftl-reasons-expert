---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Check installed pytest plugins for any session/module-scoped fixtures not visible in repo search.

## Bottom line

The repo observations show **no project-owned session/module-scoped fixtures**, but they do **not** prove there are none from installed pytest plugins. Repo search only sees source files in the checkout; installed plugins live in the Python environment and must be inspected at runtime with `pytest --trace-config`, `pytest --fixtures`, etc.

## What the observations establish

- `pyproject.toml` line 15 declares the `test` extra as `["pytest", "pytest-cov", "pyyaml"]`. By name, `pytest-cov` is the only pytest plugin there; `pyyaml` is not a pytest plugin. This is a dependency declaration, not an inventory of the active environment.
- Search for `pytest_plugins|pytest11|pytest_plugin` found **0 matches**. So the project does not load plugins via `pytest_plugins`, and does not expose its own `pytest11` entry point. That still does not list plugins installed in the environment.
- `tests/conftest.py` has session-level **hooks**, not fixtures:
  - `pytest_configure` at line 9
  - `pytest_sessionstart` at line 26
  - `pytest_sessionfinish` at line 30
- `tests/conftest.py` has only one fixture:
  - `pg_api` at lines 48–49, with no `scope=` argument, so it is default **function scoped**.
- The repo search for session/module-scoped or autouse fixtures found only `@pytest.fixture(autouse=True)` in:
  - `tests/test_pubsub.py:17`
  - `tests/test_embeddings.py:56`
  - `tests/test_review.py:449`  
  These are autouse, but the matches do not show session/module scope, so they are function-scoped unless scope is set elsewhere.
- `CONTRIBUTING.md:22–23` says the project uses pytest with “no additional plugins beyond pytest-cov.”
- The CI plugin-install search returned 0 matches in the provided data, so it adds no evidence either way.

## What is missing

To actually answer “check installed pytest plugins for session/module-scoped fixtures not visible in repo search,” run in the same environment used for tests:

```bash
pytest --trace-config
pytest --fixtures
pytest --fixtures-per-test
pytest --setup-show -q
python - <<'PY'
import importlib.metadata as md
for ep in md.entry_points().select(group="pytest11"):
    print(ep.name, ep.value)
PY
```

Look for output such as `[session scope]` or `[module scope]` in `pytest --fixtures`, and for `S` / `M` setup markers in `pytest --setup-show`. The missing observation is the actual runtime plugin and fixture inventory; without that, plugin-provided hidden fixtures cannot be ruled out.

## Topics to Explore

- [file] `tests/conftest.py` — Contains the only repo fixture, `pg_api`, plus session hooks that are not fixtures.
- [function] `tests/conftest.py:pg_api` — Default function-scoped PostgreSQL fixture with per-test cleanup.
- [general] `pytest-plugin-introspection` — Use `pytest --trace-config` and `pytest --fixtures` to identify active third-party plugins and their fixture scopes.
- [general] `pytest-fixture-scopes` — Understand how `session`, `module`, `class`, and `function` scopes affect test isolation and hidden state.
- [file] `pyproject.toml` — The `test` extra declares `pytest-cov`, but not the full runtime plugin set.

## Beliefs

- `repo-conftest-defines-one-fixture` — `tests/conftest.py` defines only `pg_api` as a fixture.
- `pg-api-fixture-is-function-scoped` — `pg_api` has no explicit `scope`, so it is function-scoped.
- `session-hooks-are-not-fixtures` — `pytest_sessionstart` and `pytest_sessionfinish` in `tests/conftest.py` are hooks, not fixtures.
- `repo-search-finds-no-plugin-declarations` — The project has no `pytest_plugins`, `pytest11`, or `pytest_plugin` matches.
- `plugin-fixture-audit-requires-runtime-inspection` — Installed plugin fixtures cannot be enumerated reliably from repo search alone.
