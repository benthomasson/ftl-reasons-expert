---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Actual test modules are missing from the observations and determine the collected item count and parametrization.

# Test Collection Analysis: What the Observations Establish vs. What's Missing

## The inventory is solid; the module *contents* are not

The one fully reliable observation is `list_actual_test_modules`: `tests/` contains **71 entries**, of which **69 are actual test modules** (`tests/test_access_tags.py` through `tests/test_verify.py`). The other two entries are:

- `tests/__init__.py` — makes `tests` a package; produces **zero collected items** (it doesn't match pytest's default `python_files` pattern of `test_*.py` / `*_test.py`)
- `tests/conftest.py` — loaded as a plugin, never collected as a module; also zero items

`pyproject.toml` (final stanza, lines 33–34) pins down the collection scope:

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
```

That is the *entire* pytest configuration — no `addopts`, no `python_files`/`python_functions`/`python_classes` overrides, no `norecursedirs`. So default collection rules apply: every one of the 69 `test_*.py` files will be imported and collected, yielding one item per top-level `test_*` function and per `test_*` method inside `Test*` classes.

## The four content searches are vacuous, not zero

Here is the core problem. Look at these results together:

| Observation | Pattern | Reported result |
|---|---|---|
| `count_test_functions_per_module` | `def test_` | 0 matches |
| `find_test_classes` | `class Test` | 0 matches |
| `find_parametrization` | `parametrize\|pytest_generate_tests` | 0 matches |
| `find_collection_hooks` | `pytest_collection_modifyitems\|collect_ignore\|pytest_addoption` | 0 matches |

**Zero `def test_` matches across 69 test modules is not a possible state of a working suite** — a `test_*.py` file with no test functions collects nothing. The only consistent explanation is that these searches never actually read any module body. The observations contain file *names* for all 71 entries but file *contents* for exactly two files: `tests/conftest.py` (71 lines, complete) and `pyproject.toml` (35 lines, complete).

So the correct reading of these zero-counts is "**no data**," not "**zero**."

One partial exception: `find_collection_hooks` returning zero *is* corroborated for the one file we can see. The full `tests/conftest.py` contains `pytest_configure` (lines 9–10), `pytest_sessionstart` (lines 26–27), `pytest_sessionfinish` (lines 30–41), and the `pg_api` fixture (lines 48–70) — and none of `pytest_collection_modifyitems`, `collect_ignore`, or `pytest_addoption`. But that verification covers one file out of seventy-one.

## What we *can* determine about collection

1. **69 modules enter collection.** All match `test_*.py`; `testpaths = ["tests"]` points at them; nothing in the visible configuration deselects any.
2. **`tests/conftest.py` cannot change the collected item set.** Its hooks run around the session, not on the item list:
   - `pytest_configure` (line 10) only registers the `pg` marker — this silences unknown-marker warnings; it adds/removes no items.
   - `pytest_sessionstart`/`pytest_sessionfinish` (lines 26–41) implement a repo-hygiene guard: if a test leaves new files in the repository root, `pytest_sessionfinish` **forces `ExitCode.TESTS_FAILED`** (line 41). This changes the exit status of an otherwise-passing run; it never changes the collected count.
3. **Postgres gating is post-collection.** `skip_no_pg` (line 45) is a `skipif` marker, and `pg_api` calls `pytest.skip("DATABASE_URL not set")` at line 52 inside the fixture body. Skips happen at setup/run time — a skipped test is still a collected item. The collected count is identical with or without `DATABASE_URL` set; only the passed/failed/skipped breakdown changes.
4. **Optional dependencies are deferred at least once.** `pg_api` does `from reasons.pg import PgApi` *inside* the fixture (line 54), so a missing `psycopg` cannot break collection of modules using this fixture. Whether the 69 modules follow the same deferred-import discipline for their optional dependencies (`mcp`, `langchain-anthropic`, `sentence-transformers`, …) is unknown — and it matters, because a module-level import of a missing optional package raises a **collection error**, removing that module's items entirely.

## What we *cannot* determine — and why

- **The collected item count.** Items = Σ over 69 modules of (top-level `test_*` functions + `test_*` methods in `Test*` classes), each multiplied by any parametrization. None of those terms is observed. The strict lower bound is 0 (a module may define no tests); the practical expectation is ≥ 69, but that is an assumption, not an observation.
- **Parametrization.** The `parametrize|pytest_generate_tests` search reported zero, but per the argument above that result is untrustworthy. Any `@pytest.mark.parametrize` (which expands one function into `len(argvalues)` items, cartesian across stacked decorators) or a `pytest_generate_tests` hook in any of the 69 modules would inflate the count invisibly to us.
- **A root-level conftest.** Only `tests/` was enumerated. If a `conftest.py` sits at the repository root next to `pyproject.toml`, it could define `collect_ignore`, `pytest_addoption`, or `pytest_collection_modifyitems` and change everything above. Unobserved.

## How to close the gap

The definitive answer is one command:

```bash
pytest --collect-only -q
```

The final line reports `N tests collected` (plus any `errors`/`deselected`), and the printed node IDs expose parametrization directly — IDs like `test_foo[case-3]` tell you exactly which functions are parametrized and by how much. Statically, re-run the content searches against the 69 module bodies (the earlier run evidently never opened them), looking for `def test_`, `class Test`, `@pytest.mark.parametrize`, `pytest_generate_tests`, and module-level imports of optional dependencies.

## Topics to Explore

- [general] `collect-only-run` — Run `pytest --collect-only -q` to get the definitive collected item count; the printed node IDs also expose every parametrized test (`test_x[case-2]`-style IDs).
- [file] `tests/test_pg.py` — The module most likely to use the `pg` marker and `pg_api` fixture; reading it confirms whether the content searches were broken and establishes a test-density baseline.
- [function] `tests/conftest.py:pg_api` — The deferred `from reasons.pg import PgApi` (line 54) plus per-`domain_id` cleanup shows how optional-dependency tests avoid collection-time import errors.
- [repo] `repo-root` — Only `tests/` was enumerated; check for a root-level `conftest.py` or secondary ini file (`pytest.ini`, `tox.ini`, `setup.cfg`) that could add `collect_ignore`, `addopts`, or collection hooks.
- [general] `parametrize-audit` — Re-run content searches over the 69 module bodies for `@pytest.mark.parametrize` and `pytest_generate_tests` to compute the expansion multiplier on the item count.

## Beliefs

- `tests-dir-contains-69-test-modules` — `tests/` holds 69 `test_*.py` modules; the remaining 2 of its 71 entries are `__init__.py` and `conftest.py`, neither of which produces collected items.
- `pyproject-configures-only-testpaths` — The sole `[tool.pytest.ini_options]` setting is `testpaths = ["tests"]` (pyproject.toml line 34), so pytest's default collection patterns apply unmodified.
- `conftest-lacks-collection-hooks` — `tests/conftest.py` defines `pytest_configure`, `pytest_sessionstart`, `pytest_sessionfinish`, and the `pg_api` fixture, but none of `pytest_collection_modifyitems`/`collect_ignore`/`pytest_addoption`/`pytest_generate_tests`, so it cannot alter the collected item set.
- `pg-gating-skips-after-collection` — `DATABASE_URL`-gated skips (`skip_no_pg` marker at line 45; `pg_api`'s `pytest.skip` at line 52) deselect tests at setup/run time, so the collected item count is independent of `DATABASE_URL`.
- `module-contents-unobserved` — None of the 69 test module bodies appear in the observations, so the zero-match search results are vacuous and the collected item count and parametrization cannot be determined from the gathered data.
