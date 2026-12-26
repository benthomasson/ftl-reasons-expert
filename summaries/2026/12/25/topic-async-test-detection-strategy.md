---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Since `pyproject.toml` has no `asyncio_mode`/`anyio_mode`, any async test would need an explicit marker; grep for `@pytest.mark.asyncio` / `@pytest.mark.anyio` rather than trusting the `async def test` regex alone

# Async Test Detection in `ftl-reasons`: Premise Verified, and the Answer Is "Zero"

Your reasoning is sound, and the config confirms it — but the observations reveal something stronger: **this repo has no async tests at all, and no async test plugin installed anywhere.** Both detection strategies (marker grep and `async def` regex) return an empty set.

## 1. The pytest config is two lines long

The entire pytest configuration lives in `[tool.pytest.ini_options]` at the end of `pyproject.toml` (lines 33–34):

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
```

No `asyncio_mode`, no `addopts`, no `--strict-markers`. Two consequences:

- **pytest-asyncio defaults to strict mode**, so a bare `async def test_*` would *not* run — it needs `@pytest.mark.asyncio`. Only `asyncio_mode = "auto"` would make the `async def test` regex sufficient on its own. That setting doesn't exist here.
- **Small correction to the premise:** anyio's pytest plugin has no "mode" setting at all — there is no `anyio_mode` option. It *always* requires `@pytest.mark.anyio` paired with the `anyio_backend` fixture. For anyio, the marker grep is the only valid signal in any repo, auto-configured or not.

The "strict by default" assumption is also verified against the conftest: `grep_auto_marking_hooks` (`pytest_collection_modifyitems|pytest_pycollect_makeitem|pytest_addoption`) returned **0 matches**, so nothing programmatically attaches async markers at collection time. The only marker registered anywhere is `pg`, via `pytest_configure` at `tests/conftest.py:9-10`.

## 2. The stronger finding: async tests aren't just unmarked — they're unsupported

Look at the test extras in `pyproject.toml`:

- Line 15: `test = ["pytest", "pytest-cov", "pyyaml"]`
- Line 17: `test-pg = ["psycopg[binary]>=3.1", "pytest", "pytest-cov"]`

Neither includes `pytest-asyncio`, `anyio`, or `trio`. pytest core cannot execute coroutines: a bare `async def test_*` in this environment would be **skipped with a `PytestUnhandledCoroutineWarning`**, and `@pytest.mark.asyncio` would itself trigger an unknown-marker warning (no `--strict-markers`, so not an error). So the explicit markers you'd grep for couldn't even function in a `pip install .[test]` environment.

One subtlety worth knowing: anyio auto-registers its pytest plugin *whenever it's installed*, and it will be present in dev environments that install the `mcp` extra (line 19: `mcp = ["mcp>=1.0"]` — the MCP SDK depends on anyio). But that plugin still requires the explicit marker, so no accidental auto-async behavior is possible even there.

## 3. Every async-related grep is empty

| Signal | Pattern | Matches |
|---|---|---|
| pytest-asyncio marker | `pytest\.mark\.asyncio` | **0** |
| anyio marker | `pytest\.mark\.anyio` | **0** |
| Async test functions | `async def` (tests) | **0** |
| anyio backend fixture | `anyio_backend` | **0** |
| Auto-marking hooks | `pytest_collection_modifyitems\|pytest_pycollect_makeitem\|pytest_addoption` | **0** |
| Sync→async bridges | `asyncio\.run\|anyio\.run\|run_until_complete` (tests) | **0** |

That last row matters as much as the others: tests don't just avoid writing `async def`, they also never *bridge* into async code via `asyncio.run()` / `anyio.run()`. Combined with the `reasons-mcp = "reasons.mcp_server:main"` script entry (line 28) and the `mcp` extra, this strongly suggests the repo contains async **production** code (the MCP SDK's server API is anyio-based) that the test suite never executes. Note the `pg_api` fixture (`tests/conftest.py:48-70`) even uses psycopg's *sync* API (`api.conn.rollback()`, `api.conn.cursor()`, `api.conn.commit()` at lines 64–69) despite psycopg 3 offering an async variant — the sync-everywhere posture in tests looks deliberate.

## 4. Why the marker-grep guidance is still the right habit

Even though it's moot here, the methodology is correct:

1. In strict mode (the default), a marker-less `async def test_*` is skipped, so the regex alone **overcounts runnable** async tests; the marker grep finds exactly the ones that execute.
2. `async def` also matches fixtures, helpers, and production code — in this repo it would presumably match inside `reasons/mcp_server.py` if the grep scope extended beyond `tests/`.
3. Auto-marking can hide in `pytest_collection_modifyitems` hooks or in other config files (`pytest.ini`, `tox.ini`, `setup.cfg`). Here, the only config surface is the two-line `[tool.pytest.ini_options]` block, and the hook inventory came back clean — so the assumption is *verified* rather than trusted.

## 5. Gaps in the observations

- The greps don't state their search paths. The `async def` grep appears scoped to `tests/` (per its name), so the async surface of production code — especially `reasons/mcp_server.py` — was **not** surveyed.
- No actual test files were read (only `tests/conftest.py`), so we can't confirm whether any test even imports `reasons.mcp_server`.
- No lockfile inspection. `uv.lock` (listed as a tool artefact at `tests/conftest.py:17-18`) would definitively show whether anyio or pytest-asyncio resolve into the test environment transitively.

---

## Topics to Explore

- [file] `reasons/mcp_server.py` — The target of the `reasons-mcp` script (pyproject.toml line 28); likely the repo's only async surface, and per the greps entirely untested — confirm whether it uses `async def`/FastMCP and how it's (not) covered.
- [general] `pytest-asyncio-strict-vs-auto` — Why `asyncio_mode` defaults to strict, what happens to a bare `async def test_*` without the marker (skip + `PytestUnhandledCoroutineWarning`), and what "auto" mode would change.
- [general] `anyio-pytest-plugin` — How `@pytest.mark.anyio` plus the `anyio_backend` fixture work, and the subtlety that the plugin auto-registers whenever anyio is installed (e.g., transitively via the `mcp` extra) yet never auto-marks tests.
- [repo] `uv.lock` — Confirm whether anyio (via `mcp`) or pytest-asyncio resolve into the locked test environment; `tests/conftest.py` treats this file as an allowed artefact, so it likely exists locally.
- [function] `tests/conftest.py:pytest_configure` — The repo's single marker registration (`pg`, lines 9–10); the template you'd extend if async testing is ever added.

## Beliefs

- `pytest-config-defines-only-testpaths` — `[tool.pytest.ini_options]` in `pyproject.toml` (lines 33–34) sets only `testpaths = ["tests"]`; there is no `asyncio_mode`, `addopts`, or async plugin configuration anywhere in the repo.
- `test-suite-contains-no-async-code` — Greps across the tests for `async def`, `pytest.mark.asyncio`, `pytest.mark.anyio`, `anyio_backend`, and `asyncio.run|anyio.run|run_until_complete` all return zero matches.
- `test-extras-exclude-async-pytest-plugins` — Neither the `test` (line 15) nor `test-pg` (line 17) extra installs pytest-asyncio, anyio, or trio, so an environment built from `.[test]` alone cannot run async tests even with explicit markers.
- `missing-async-plugin-causes-async-test-skip` — A bare `async def test_*` added to this suite would be skipped with a `PytestUnhandledCoroutineWarning` rather than executed, because pytest cannot run coroutines natively and no async plugin is configured.
- `mcp-extra-implies-untested-async-production-code` — The `mcp` extra (`mcp>=1.0`, line 19) and `reasons-mcp` entry point (line 28) imply async server code in `reasons/mcp_server.py` that the fully synchronous test suite never invokes.
