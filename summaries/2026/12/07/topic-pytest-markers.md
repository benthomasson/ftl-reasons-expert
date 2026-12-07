---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: How marker registration, `--markers`, and unknown-marker warnings work in pytest.

## How marker registration, `--markers`, and unknown-marker warnings work in pytest

Pytest markers are named, optional metadata you attach to tests with `@pytest.mark.<name>`. Markers are useful for selection (`-m "pg"`), skip/xfail semantics, and grouping. Pytest already knows about a set of **built-in** markers (`parametrize`, `skip`, `skipif`, `xfail`, `usefixtures`, `filterwarnings`, etc.) plus any markers added by installed plugins (e.g. `no_cover` from pytest-cov, which is in the `test` extra in `pyproject.toml` line 17). Anything else must be **registered** or pytest will warn.

### 1. Registration mechanisms

Pytest accepts custom marker declarations from two places:

**(a) Static configuration in `[tool.pytest.ini_options]`** (or `pytest.ini` / `setup.cfg` / `tox.ini`):

```toml
[tool.pytest.ini_options]
markers = [
  "pg: requires PostgreSQL (set DATABASE_URL)",
]
```

In this repo, `pyproject.toml` **does not** do this. Lines 33–35 are just:

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
```

So there is no static marker list and no `filterwarnings` entry in `pyproject.toml`.

**(b) Dynamic registration via the `pytest_configure` hook**, using `config.addinivalue_line("markers", "name: description")`. That is exactly what `tests/conftest.py` does:

```python
# tests/conftest.py:9-10
def pytest_configure(config):
    config.addinivalue_line("markers", "pg: requires PostgreSQL (set DATABASE_URL)")
```

This is the only custom marker registered in the observed codebase. Because `conftest.py` is imported by pytest during **configuration**, before collection begins, `@pytest.mark.pg` is valid on any test collected under `tests/` (which `testpaths = ["tests"]` points at, so it's the rootdir conftest pytest will discover and load).

One file to be careful about: `reasons/cli.py:2434` contains `markers = {`. This appears inside the CLI module, not under `[tool.pytest.ini_options]` or any `pytest_configure`, so it is **not** a pytest registration — it's unrelated CLI data. It should not be confused with pytest markers.

### 2. What `--markers` shows

`pytest --markers` is a configuration-time listing, not a collection-time report. It prints every known marker plus its description, one per line, typically as:

```
@pytest.mark.<name>(<arguments>): <description>
```

Built-ins and plugin-provided markers come first; custom-registered ones follow. Because registration happens in `pytest_configure`, running `pytest --markers` from the repo root will include:

- All pytest built-ins (`parametrize`, `skip`, `skipif`, `xfail`, `usefixtures`, `filterwarnings`, …)
- `no_cover` (from pytest-cov, enabled by the `test` extra)
- `pg` (registered dynamically in `tests/conftest.py:10`)

Nothing else. If you run `pytest --markers` from a subdirectory that does **not** cause `tests/conftest.py` to be loaded, `pg` would be missing — a useful diagnostic when a marker "disappears".

### 3. Unknown-marker warnings

When pytest sees `@pytest.mark.foo` and `foo` is not a built-in, plugin-supplied, or user-registered marker, it emits a `PytestUnknownMarkWarning` during collection. This is a **warning** by default, not an error. Common ways to handle it:

1. **Register** the marker (static or dynamic) — the preferred fix.
2. **Silence** it, e.g. `filterwarnings = ["ignore::pytest.PytestUnknownMarkWarning"]` in `pyproject.toml`.
3. **Promote** it to an error, e.g. `--strict-markers` on the CLI (recommended for CI, catches typos like `@pytest.mark.pgg`).

In this repo:

- There is no `filterwarnings` entry in `pyproject.toml` and no `PytestUnknownMarkWarning` reference anywhere in the observed files, so unknown markers would **warn by default**.
- The only user-registered marker is `pg`. Any other `@pytest.mark.<custom>` used in tests would produce an unknown-marker warning unless it comes from a plugin.

### 4. What the observations do and don't tell us

- `pg` is registered but **no observation shows `@pytest.mark.pg` actually applied** to a test. The marker is registered (so it's safe to use), but the "requires PostgreSQL" semantics are enforced at runtime by the `pg_api` fixture in `tests/conftest.py` via `pg_available = bool(os.environ.get("DATABASE_URL"))` (line 13), not by the marker itself. The marker's role is grouping/selection (`pytest -m pg`).
- `tests/conftest.py:14` defines `skip_no_pg = pytest.mark.skipif(...)`. That is a reusable decorator wrapping the built-in `skipif` marker — it does **not** need its own registration.
- There's a discrepancy worth flagging: `custom_marker_usage` (pattern `pytest\.mark\.[A-Za-z_][A-Za-z0-9_]*`) reports `total_count: 0`, yet `tests/conftest.py:14` clearly contains `pytest.mark.skipif(...)`. Similarly, `unknown_marker_warning_config` reports `total_count: 0` even though `tests/conftest.py:10` contains the literal string `"markers"`. Either the observation searches were run on a narrower scope than the file dumps, or those summaries are incomplete. What matters for the answer: no `PytestUnknownMarkWarning` suppression appears anywhere in the observed files, and only `pg` is registered as a custom marker.

### 5. Putting it together for this repo

- Marker authority comes from **two sources only**: pytest's built-ins/plugins and `tests/conftest.py:10`.
- `pyproject.toml`'s `[tool.pytest.ini_options]` contributes **only** `testpaths = ["tests"]`, so it does not participate in marker registration or warning filtering.
- `pytest --markers` from the repo root should list `pg` alongside the built-ins and `no_cover`.
- `reasons/cli.py:2434` `markers = {` is a red herring for pytest.
- To make marker typos fail fast in CI, the natural next step is `--strict-markers` or a `filterwarnings` entry in `pyproject.toml` — neither exists today.

## Topics to Explore

- [file] `tests/conftest.py` — Confirms the only dynamic marker registration (`pg` at line 10) and the `pg_api` fixture that does the actual DB gating (lines 17–40).
- [file] `pyproject.toml` — Verifies `[tool.pytest.ini_options]` (lines 33–35) has no static `markers` list and no `filterwarnings`, i.e. unknown markers are not suppressed or promoted project-wide.
- [general] `strict-markers` — Evaluate adding `--strict-markers` (or `filterwarnings = ["error::pytest.PytestUnknownMarkWarning"]`) to turn typos like `@pytest.mark.pgg` into collection errors in CI.
- [general] `pytest --markers` — Run it from the repo root and compare its output against the expected set (`pg`, `no_cover`, built-ins) to confirm conftest loading at config time.
- [file] `reasons/cli.py` — Inspect line 2434 to confirm the `markers = {` dict is a CLI status-reporting structure and not anything pytest reads.

## Beliefs

- `pg-marker-registered-via-pytest-configure` — The `pg` marker is registered dynamically in `tests/conftest.py:10` via `config.addinivalue_line("markers", ...)` inside `pytest_configure`, not via `pyproject.toml`.
- `pyproject-markers-config-is-absent` — `pyproject.toml`'s `[tool.pytest.ini_options]` (lines 33–35) declares only `testpaths = ["tests"]`; it contains no `markers`, `filterwarnings`, or `--markers`-related configuration.
- `unknown-markers-are-not-suppressed` — No `PytestUnknownMarkWarning` filter or suppression appears in the observed configuration, so unregistered `@pytest.mark.<custom>` usages will emit warnings by default.
- `pg-marker-description-maps-to-fixture-gating` — The `pg` marker's description ("requires PostgreSQL (set DATABASE_URL)") matches the runtime gate in `tests/conftest.py:13` where `pg_available` is derived from the `DATABASE_URL` environment variable.
- `cli-markers-dict-not-a-pytest-config` — `reasons/cli.py:2434` (`markers = {`) is a CLI-internal data structure and is not consumed by pytest for marker registration.
