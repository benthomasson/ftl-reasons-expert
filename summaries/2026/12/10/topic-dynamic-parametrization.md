---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Check for `pytest_generate_tests`, `pytest.param`, async tests, and inherited methods that regex patterns may miss.

## What this check is verifying

The four searches target the "hard-to-grep" corners of pytest test discovery — patterns that a naive `grep "def test_"` sweep will silently miss:

| Check | Regex | What it captures that plain `def test_` misses |
|-------|-------|------------------------------------------------|
| `locate_pytest_generate_tests_anywhere` | `pytest_generate_tests` | A `conftest.py` hook that synthesizes tests at collection time (cross-product parametrization, conditional test injection, dynamic IDs) |
| `locate_pytest_param_in_tests` | `pytest\.param` | Explicit parameter tuples inside `@pytest.mark.parametrize(..., [pytest.param(...)])` carrying `id=` / `marks=` |
| `locate_async_tests` | `async\s+def\s+test` | Coroutine tests that require an async plugin (`pytest-asyncio`, `anyio`, etc.) and often a mode config |
| `locate_test_classes_for_inheritance` | `class\s+\w+|unittest\.TestCase` | Class-based tests whose `test_*` methods may live in a parent class (not in the child file) |

## What the observations actually show

All four searches returned **0 matches**:

- `pytest_generate_tests` — 0 anywhere. This is **consistent** with what we can verify: `tests/conftest.py` (71 lines, read in full) defines `pytest_configure` (line 9), `pytest_sessionstart` (line 26), and `pytest_sessionfinish` (line 30), but no `pytest_generate_tests`.
- `pytest.param` — 0 in "tests". But note this only rules out explicit `pytest.param` sugar; it does **not** rule out `@pytest.mark.parametrize("x", [1, 2, 3])` with bare tuples.
- `async def test` — 0. If the scan genuinely covered `tests/`, then no coroutine tests exist.
- `class\s+\w+|unittest\.TestCase` — 0. The regex itself is questionable (empty alternation branch + only `unittest.TestCase` literal), so a 0 here is weak evidence.
- `search_regex_test_scanner` — 0. **No** in-repo regex test discovery exists; all four checks above came from external sweeps.

Relevant config in `pyproject.toml`:
- `[tool.pytest.ini_options] testpaths = ["tests"]` — discovery is scoped to `tests/`.
- **No** `asyncio_mode`, **no** `anyio_mode`, **no** `python_files`/`python_classes` overrides. So any async test would require an explicit plugin marker.

## Why "0 matches" is not the whole answer

The regexes are necessary but not sufficient for auditing coverage. Specific misses:

1. **`pytest_generate_tests` absence ≠ no parametrization.** The common form is `@pytest.mark.parametrize`, which this sweep never searched for. You can only conclude: *no centralized collection-time hook exists in conftest*.

2. **`pytest.param` absence ≠ no parameter sets.** Most `parametrize` calls use bare tuples. `pytest.param` is opt-in sugar for per-case IDs and marks.

3. **Async regex is fragile against class-based or plugin-driven forms.** `async\s+def\s+test` would match inline `async def test_foo`: yes. It would *not* surface async tests hidden behind `anyio_mode = "auto"`, custom `python_functions` collection rules, or `@pytest.mark.asyncio` on non-`test`-prefixed names. Since `pyproject.toml` sets neither mode, explicit markers are required — worth grepping directly for `@pytest.mark.asyncio` / `@pytest.mark.anyio` in test files.

4. **Inheritance check is structurally blind.** `class\s+\w+|unittest\.TestCase` matches a `class Foo(Base)` *declaration*, but pytest collects `test_*` methods inherited from `Base` that never appear textually in `Foo`'s file. A parent/child split will not show up in either pattern. A 0 count here likely means either (a) the suite is purely function-based, or (b) the scan scope did not include the `tests/` modules (only `tests/conftest.py` is exposed in these observations).

## The biggest gap in the observations

**The actual test modules under `tests/` were not listed or read** — only `tests/conftest.py`. With `testpaths = ["tests"]` and 0 results for all four sweeps, we cannot distinguish:

- "this repo simply has function-based, non-parametrized, sync tests"
- "the search scope missed files that actually contain parametrized/async/inherited tests"

To close this, we'd need: (a) a directory listing of `tests/`, (b) the full content of at least one test module, and (c) a search for `parametrize`, `asyncio`, `anyio`, and `TestBase`-style names — none of which are in the current data.

## Topics to Explore

- [file] `tests/conftest.py` — Confirms which pytest hooks exist (`configure`, `sessionstart`, `sessionfinish`) and which do not (`generate_tests`, `collection_modifyitems`); the `pg_api` fixture at line 48 shows the yield/cleanup contract that other tests depend on
- [general] `tests-directory-placeholder` — A directory listing of `tests/` is missing from observations; it's required to decide whether the 0-match results reflect a truly absent pattern or a scan-scope gap
- [general] `parametrize-vs-pytest-param-audit` — The current sweep searched only `pytest.param`; a follow-up should search `@pytest.mark.parametrize` and count tuples-vs-`pytest.param` usage to size parameterized coverage
- [general] `async-test-detection-strategy` — Since `pyproject.toml` has no `asyncio_mode`/`anyio_mode`, any async test would need an explicit marker; grep for `@pytest.mark.asyncio` / `@pytest.mark.anyio` rather than trusting the `async def test` regex alone
- [general] `test-class-inheritance-audit` — The `class\s+\w+|unittest\.TestCase` regex both over- and under-matches; a manual scan for base test classes (e.g., `class .*\((Test|Base)\w+\)`) is the only reliable way to spot inherited test methods

## Beliefs

- `pytest-generate-tests-hook-is-absent` — `tests/conftest.py` defines `pytest_configure` (line 9), `pytest_sessionstart` (line 26), and `pytest_sessionfinish` (line 30), but no `pytest_generate_tests`, so collection-time parametrization is not centralized in the shared conftest.
- `testpaths-restricts-discovery-to-tests-dir` — `[tool.pytest.ini_options] testpaths = ["tests"]` in `pyproject.toml` scopes default test discovery to the `tests/` directory; tests elsewhere require a CLI override.
- `no-async-mode-is-configured` — `pyproject.toml` sets neither `asyncio_mode` nor `anyio_mode`, so any coroutine test must carry an explicit plugin marker to be collected.
- `pg-api-fixture-cleans-by-domain-id` — The `pg_api` fixture (line 48) generates a per-test `domain_id`, yields a `PgApi`, then deletes rows from `rms_propagation_log`, `rms_justifications`, `rms_nogoods`, `rms_network_meta`, and `rms_nodes` filtered by that `domain_id` before `api.close()`.
- `sessionfinish-enforces-repo-root-cleanliness` — `pytest_sessionfinish` (line 30) sets `session.exitstatus = pytest.ExitCode.TESTS_FAILED` if new non-artefact entries appear in the repository root, using a baseline captured in `pytest_sessionstart`.
