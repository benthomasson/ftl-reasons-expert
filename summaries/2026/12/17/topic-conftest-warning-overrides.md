---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Check whether `conftest.py` or test markers apply `filterwarnings`, since that is outside the requested config-file scan.

## Answer

Based on the observations, **no**: neither `tests/conftest.py` nor test markers apply `filterwarnings`.

### Evidence from `tests/conftest.py`

- The imports at the top are only `os`, `uuid`, and `pytest`; there is no `warnings` import.
- `pytest_configure` appears at line 8. Its only action is:

  ```python
  config.addinivalue_line("markers", "pg: requires PostgreSQL (set DATABASE_URL)")
  ```

  at line 9. It does **not** register or apply a `filterwarnings` setting.
- The only pytest marker defined in `conftest.py` is:

  ```python
  skip_no_pg = pytest.mark.skipif(not pg_available, reason="DATABASE_URL not set")
  ```

  at line 44. This is a `skipif` marker for PostgreSQL tests, not a warning filter.
- The `pg_api` fixture at lines 47–69 uses `pytest.skip(...)` at line 51 and performs cleanup. It does not touch warnings.
- The session hooks `pytest_sessionstart` at line 25 and `pytest_sessionfinish` at line 29 implement repository-root artifact detection, not warning filtering.
- A grep for `warnings|filterwarnings|pytestmark` in `tests/conftest.py` returned **0 matches**.

### Evidence from test files and Python files

- `grep_filterwarnings_in_tests` returned **0 matches**.
- `grep_filterwarnings_in_python_files` returned **0 matches**.
- `grep_pytest_markers_in_tests` for `pytestmark|pytest\.mark\.filterwarnings` returned **0 matches**.

Therefore, the codebase observations do **not** show warning filtering via `conftest.py`, module-level `pytestmark`, or test-level `pytest.mark.filterwarnings`. If `filterwarnings` is configured, it would need to come from pytest configuration files, the command line (`-W`), `PYTHONWARNINGS`, or a plugin.

One caveat: `tests/conftest.py` is reported as 71 total lines but only 70 lines were returned. However, the conftest-specific grep for warnings-related tokens found zero matches, so the omitted line does not appear to change the conclusion.

## Topics to Explore

- [file] `tests/conftest.py` — Verify the full file, including the one unreturned line, and confirm the only marker registration is `pg`.
- [function] `tests/conftest.py:pytest_configure` — Confirm it only registers the `pg` marker and does not add warning filters.
- [general] `pytest-config-filterwarnings` — Search `pytest.ini`, `pyproject.toml`, `setup.cfg`, and `tox.ini` for `filterwarnings`, since that is the remaining likely source.
- [general] `pytest-warning-command-line` — Check whether CI or test commands pass `-W` or set `PYTHONWARNINGS`, which can apply filters outside Python code.
- [general] `pytest-markers` — Inventory all markers used in tests to distinguish skip/parametrize markers from any warning-related marker.

## Beliefs

- `conftest-registers-pg-marker` — `tests/conftest.py:pytest_configure` adds only the `pg` marker via `config.addinivalue_line`.
- `conftest-defines-skip-no-pg` — `tests/conftest.py:skip_no_pg` is a `pytest.mark.skipif` marker gated on `DATABASE_URL`, not a warning filter.
- `conftest-has-no-warnings-usage` — Grep for `warnings|filterwarnings|pytestmark` in `tests/conftest.py` returns zero matches.
- `tests-have-no-filterwarnings` — Grep for `filterwarnings` in test files returns zero matches.
- `python-files-have-no-filterwarnings` — Grep for `filterwarnings` across Python files returns zero matches.
