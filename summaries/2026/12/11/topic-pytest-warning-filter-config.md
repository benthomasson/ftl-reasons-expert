---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Check `pyproject.toml` / `pytest.ini` for `filterwarnings`; `error` vs `default` vs `always` determines whether you assert with `pytest.warns` or `pytest.raises`.

The pytest configuration lives in `pyproject.toml` under `[tool.pytest.ini_options]` at **line 33**, with `testpaths = ["tests"]` at line 34. There is **no `filterwarnings` setting** in that section, and the search found no `pytest.ini`-based warning configuration.

That matters because `filterwarnings` controls whether warnings behave like ordinary warnings or like exceptions:

- `default` — show the first occurrence of the warning per location; execution continues.
- `always` — show every occurrence; execution continues.
- `error` — promote matching warnings into exceptions.

So for warning tests:

- With **no `filterwarnings = ["error"]`**, a warning is normally captured/reported by pytest, not raised as an exception. Assert emitted warnings with `pytest.warns(...)`.
- With **`filterwarnings = ["error"]`**, `warnings.warn(...)` raises the warning as an exception, so `pytest.raises(ExpectedWarning)` becomes the natural assertion style. `pytest.warns` can still be used in many cases because it installs its own warning capture, but the project-level policy should determine the convention.

In this repo, the observations show:

- `pyproject.toml` line 33 has `[tool.pytest.ini_options]`.
- No `filterwarnings` entry is present.
- `tests/conftest.py` does not configure warning filters.
- The test tree has **zero** matches for `pytest.warns` or `pytest.raises`.
- The source tree has **zero** matches for `warnings.warn` or `warn(`.

Therefore, there is currently no warning-testing convention in this codebase and no project-level warning-to-error policy. If a warning is added and expected in tests, the current configuration implies using `pytest.warns` rather than `pytest.raises`. If the project later adds `filterwarnings = ["error"]`, expected-warning tests should be reviewed and likely converted to `pytest.raises(ExpectedWarning)` — or the team should explicitly standardize on `pytest.warns` despite the `error` filter.

## Topics to Explore

- [file] `pyproject.toml` — Confirm the exact `[tool.pytest.ini_options]` section and whether `filterwarnings` is added later.
- [file] `tests/conftest.py` — Check whether warning filters are ever installed programmatically rather than through pytest config.
- [general] `pytest-warning-filter-policy` — Decide whether this project wants `default`, `always`, or `error` for warnings and document the corresponding assertion style.
- [general] `pytest-warns-vs-raises` — Explore how `pytest.warns` records warnings under different warning filters.
- [general] `warning-emission-sites` — Search for future `warnings.warn` call sites once warning behavior is introduced.

## Beliefs

- `pyproject-has-pytest-ini-options` — `pyproject.toml` contains `[tool.pytest.ini_options]` at line 33 and sets `testpaths = ["tests"]`.
- `no-filterwarnings-configured` — No `filterwarnings` setting appears in `pyproject.toml`; the only pytest config match is `[tool.pytest.ini_options]` at line 33.
- `no-pytest-ini-match` — The warning-filter search found no `pytest.ini` match; pytest configuration is in `pyproject.toml`.
- `no-warning-assertions-in-tests` — The test tree contains zero matches for `pytest.warns` or `pytest.raises`.
- `no-warning-emissions-in-source` — The source tree contains zero matches for `warnings.warn` or `warn(`.
