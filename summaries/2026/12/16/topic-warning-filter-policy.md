---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Check whether `DeprecationWarning` or `FutureWarning` are surfaced in CLI runs and tests.

## Verdict

There is **no project-level mechanism** in the observations that deliberately surfaces, suppresses, asserts, or fails on `DeprecationWarning` / `FutureWarning`.

Evidence from the searches:

- `python_warning_controls.matches == []` and `total_count == 0` — no matches for `filterwarnings`, `simplefilter`, `catch_warnings`, `warnings.*`, `DeprecationWarning`, or `FutureWarning`.
- `test_warning_assertions.matches == []` and `total_count == 0` — no `pytest.warns(...)`, warning filters, or warning-class references in tests.
- `ci_warning_settings.matches == []` and `total_count == 0` — no CI references to `PYTHONWARNINGS`, `filterwarnings`, `DeprecationWarning`, `FutureWarning`, or even `pytest` in the searched CI settings.

So warning visibility is whatever the Python interpreter and pytest do by default, unless external environment flags such as `PYTHONWARNINGS` or `python -W ...` / `pytest -W ...` are supplied.

## CLI runs

The CLI does not install any warning filters.

- `reasons/cli.py:6-14` imports `argparse`, `json`, `os`, `sys`, `Path`, `importlib.metadata.version`, and `.api`; it does **not** import `warnings`.
- `reasons/cli.py:34` defines `_warn_multi_premise`, but that function only prints a user-facing tip; it does not call `warnings.warn`.
- `reasons_lib/cli.py:1` is just `from reasons.cli import *`, so it has no independent warning behavior.
- The console entry point is `reasons = "reasons.cli:main"` at `pyproject.toml:26`.

Practical consequence: because no filters are configured, CLI warning visibility depends on Python’s default filters and the environment. In typical Python defaults, `DeprecationWarning` is often hidden unless it is emitted from `__main__` or explicitly enabled, while `FutureWarning` is often shown by default. But this repository does not guarantee either behavior.

## Tests

Tests also do not explicitly surface or enforce warnings.

- `pyproject.toml:32-33` has `[tool.pytest.ini_options]` with only `testpaths = ["tests"]`. There is no visible `filterwarnings` setting.
- `tests/conftest.py:8-9` defines `pytest_configure`, but it only adds the `pg` marker.
- `tests/conftest.py:25-40` defines `pytest_sessionstart` / `pytest_sessionfinish`, but those only check for new repository-root artefacts.
- No `pytest.warns`, `warns(...)`, `filterwarnings`, `simplefilter`, or `catch_warnings` usage appears in the test-warning search.

Therefore, tests neither assert that these warnings occur nor fail when they occur. Pytest may still include a warnings summary in its output depending on its own defaults and the installed pytest version, but the repository does not explicitly configure or enforce that behavior.

## What Is Missing

The observations are enough to conclude that there is no explicit warning-control code or config. They are not enough to prove what appeared in a specific historical CI run, because the actual CI YAML/logs and test-run output are not included. Also, the CLI observation returns only the first 220 lines of `reasons/cli.py` and `pyproject.toml` returns 34 of 35 lines, so line-level inspection is partial; however, the global warning-control search reports zero matches, which makes hidden warning configuration unlikely.

## Topics to Explore

- [file] `pyproject.toml` — Add or verify `[tool.pytest.ini_options].filterwarnings` if warnings should be enforced as errors or documented as intentionally allowed.
- [file] `reasons/cli.py` — Inspect the full CLI file and `main()` path for any dynamic warning configuration or warning emission outside the first 220 lines.
- [file] `tests/conftest.py` — Confirm whether any future session-level hooks should filter warnings or whether tests should use `pytest.warns`.
- [general] `ci-warning-runs` — Review CI YAML and logs for `PYTHONWARNINGS`, `pytest -W`, or warning summaries in test output.
- [general] `python-default-warning-filters` — Understand interpreter defaults for `DeprecationWarning` vs `FutureWarning` and how pytest captures warnings.

## Beliefs

- `no-python-warning-controls` — The codebase search found zero matches for `filterwarnings`, `simplefilter`, `catch_warnings`, `warnings.*`, `DeprecationWarning`, or `FutureWarning`.
- `cli-has-no-warning-import` — `reasons/cli.py` imports no `warnings` module in the observed first 220 lines.
- `reasons-lib-cli-reexports` — `reasons_lib/cli.py` contains only a star import from `reasons.cli`, so it has no independent warning behavior.
- `pytest-config-lacks-filterwarnings` — `pyproject.toml` `[tool.pytest.ini_options]` contains `testpaths = ["tests"]` and no visible `filterwarnings` setting.
- `conftest-has-no-warning-assertions` — `tests/conftest.py` defines marker, session, and fixture hooks but no `pytest.warns` or warning-filter configuration.
