---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Common patterns for skipping integration tests when an environment variable is absent.

## Explanation

The codebase uses two primary mechanisms for skipping integration tests when prerequisites are absent: `pytest.mark.skipif` for statically knowable conditions, and `pytest.skip()` inside fixtures/tests for runtime or defensive guards. PostgreSQL is the clearest environment-variable example.

### 1. Probe the environment variable once and define a reusable marker

In `tests/conftest.py:13`:

```python
pg_available = bool(os.environ.get("DATABASE_URL"))
```

Line 14 turns that into a named skip marker:

```python
skip_no_pg = pytest.mark.skipif(not pg_available, reason="DATABASE_URL not set")
```

This is the standard pattern:

- Read the env var once at module import time.
- Convert it to a boolean.
- Define a reusable `pytest.mark.skipif` decorator.
- Give the skip a clear reason string.

Because this runs at import time, it works well when the env var is configured before pytest starts. It would not react to `os.environ` mutation during the test session. The observations show the marker definition, but not a test decorated with `@skip_no_pg`.

### 2. Duplicate the guard inside the fixture that needs the service

`tests/conftest.py:20-21` defines the defensive fixture guard:

```python
if not pg_available:
    pytest.skip("DATABASE_URL not set")
```

This appears inside `pg_api`, before importing `reasons.pg` and before using `os.environ["DATABASE_URL"]` at line 25. This is a useful pattern because:

- It protects tests that use `pg_api` even if they forget `@skip_no_pg`.
- It skips before importing optional dependencies.
- It skips before attempting to connect to PostgreSQL.

The fixture then creates a `PgApi` instance with a unique `domain_id` and cleans up test rows in its teardown.

### 3. Use local skip markers for optional dependency groups

Several test modules define a module-local skip marker for cluster dependencies:

- `tests/test_cluster.py:17` defines `skip_no_cluster`
- `tests/test_contradictions.py:380` defines `skip_no_cluster`
- `tests/test_derive.py:1026` defines `skip_no_cluster`
- `tests/test_api.py:1143` defines `skip_no_cluster`

`tests/test_cli.py:999` uses an inline decorator instead:

```python
@pytest.mark.skipif(not HAS_CLUSTER_DEPS, ...)
```

This is the same idea as the env-var pattern, but the prerequisite is a Python dependency group rather than an env var. The exact condition bodies for the `skip_no_cluster` definitions are not included in the observations, but the naming and the `test_cluster.py` usage make the intent clear.

### 4. Use `pytest.skip()` inside tests for runtime-discovered conditions

Some skips cannot be decided cleanly at collection time, or they represent negative-path tests. Examples:

- `tests/test_cluster.py:26`: `pytest.skip("deps are installed, can't test missing-dep path")`
- `tests/test_import_beliefs.py:255`: `pytest.skip("beliefs-pi not found")`
- `tests/test_import_json.py:150`: `pytest.skip("physics-pi-meta not found")`

This pattern is appropriate when the missing resource is discovered while the test runs, or when the test is specifically trying to exercise a missing-dependency path that is no longer missing.

### 5. Register custom markers

`tests/conftest.py:8-9` registers the `pg` marker:

```python
config.addinivalue_line("markers", "pg: requires PostgreSQL (set DATABASE_URL)")
```

`pyproject.toml:33-34` only configures `testpaths = ["tests"]`; marker registration lives in `conftest.py`. Registering the marker prevents pytest warnings and documents what the integration requirement means.

### What the observations do not show

The only test env-var guard clearly shown is `DATABASE_URL` in `tests/conftest.py:13`. Other integration-related env vars exist in source code:

- `HF_TOKEN` at `reasons/hf.py:18`
- `LANGFUSE_PUBLIC_KEY` at `reasons/llm.py:164`
- `GOOGLE_CLOUD_PROJECT` and `GOOGLE_CLOUD_REGION` at `reasons/llm.py:219-225`
- `REASONS_DB` at `reasons/mcp_server.py:32-33`
- `MIND_SERVICE_URL`, `MIND_AGENT_ID`, and `MIND_API_KEY` at `reasons/mind_service.py:15-17`
- `REASONS_PG_CONNINFO` throughout `reasons/cli.py`

However, the observations do not show tests skipping on those variables. Also, the first scoped search reports zero `skipif` matches in tests, while the broader search lists several test-file matches; I am relying on the broader result.

In short: the canonical pattern here is a module-level env probe, a named `pytest.mark.skipif` marker with a reason, and a matching `pytest.skip()` guard inside any fixture that would otherwise import or connect to the external service.

## Topics to Explore

- [file] `tests/conftest.py` — Shows the full `DATABASE_URL` availability probe, shared skip marker, and fixture-level skip guard.
- [function] `tests/conftest.py:pytest_configure` — Registers the custom `pg` marker and documents the PostgreSQL integration requirement.
- [file] `tests/test_cluster.py` — Demonstrates local optional-dependency skip markers plus runtime `pytest.skip()` for missing-dependency paths.
- [general] `optional-dependency-test-strategy` — How `HAS_CLUSTER_DEPS`, `skip_no_cluster`, and the `cluster` extra in `pyproject.toml` interact.
- [file] `pyproject.toml` — Pytest configuration currently only sets `testpaths`; check whether markers or `addopts` should be centralized there.

## Beliefs

- `database-url-presence-enables-postgres-tests` — `tests/conftest.py:13` derives `pg_available` from `DATABASE_URL`, and line 14 uses it for the `skip_no_pg` marker.
- `pg-api-fixture-enforces-skip-guard` — `tests/conftest.py:pg_api` calls `pytest.skip("DATABASE_URL not set")` before importing `reasons.pg` or opening a connection.
- `pg-marker-is-registered-in-pytest-configure` — `tests/conftest.py:pytest_configure` registers the `pg` marker with the description `requires PostgreSQL (set DATABASE_URL)`.
- `cluster-test-modules-define-local-skip-no-cluster` — `tests/test_cluster.py:17`, `tests/test_contradictions.py:380`, `tests/test_derive.py:1026`, and `tests/test_api.py:1143` each define a local `skip_no_cluster` marker.
- `runtime-resource-skips-use-pytest-skip` — `tests/test_cluster.py:26`, `tests/test_import_beliefs.py:255`, and `tests/test_import_json.py:150` call `pytest.skip()` for conditions discovered at test runtime.
