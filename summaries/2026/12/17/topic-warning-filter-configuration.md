---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Explore `python -W`, `PYTHONWARNINGS`, and `pyproject.toml [tool.pytest.ini_options] filterwarnings` so you can test the notice under default vs. opt-in filters.

# Exploring `python -W`, `PYTHONWARNINGS`, and `[tool.pytest.ini_options] filterwarnings`

## What the snapshot actually shows

Before walking through the mechanisms, it's important to name the gap: **the "notice" you want to test does not yet exist in the code.** The observations are unanimous on this:

- `find_warnings_warn_calls` — 0 matches. No code emits a warning.
- `find_warning_categories` — 0 matches. No `UserWarning`, `DeprecationWarning`, `PendingDeprecationWarning`, or `FutureWarning` reference anywhere.
- `find_filterwarnings_config` and `find_pythonwarnings_references` — 0 matches. No project files configure filters.
- `find_notice_mentions` — 0 matches. "notice" appears nowhere.
- `pyproject.toml:33-34` — `[tool.pytest.ini_options]` exists but contains **only** `testpaths = ["tests"]`. There is no `filterwarnings` key.
- `tests/conftest.py:8-11` — `pytest_configure` only registers a marker; it does nothing with `warnings`. `pytest_sessionstart` (line 27) and `pytest_sessionfinish` (line 30) are also unrelated (they guard the repo root against test artefacts). The `pg_api` fixture (line 56) likewise has nothing to do with warnings.

So the exploration below is the *design you would implement* to test the notice — not a description of something already wired up. You will need three pieces that are all missing: **(1)** an emitter, **(2)** a distinguishable category, and **(3)** a filter configuration you can toggle.

---

## The three knobs, and what each one controls

### 1. `python -W <action>:<category>:<module>:<lineno>`

A command-line switch that adds one or more entries to `sys.warnoptions` **at interpreter startup**, before any user code runs.

```
python -W error::Notice script.py
python -W default::reasons.Notice script.py
```

Each `-W` option is parsed into a `(action, message, category, module, lineno)` tuple. Actions you'll actually use:

| Action | Effect |
| --- | --- |
| `default` | Print the first occurrence per location |
| `always` | Print every occurrence |
| `error` | Raise the warning as an exception |
| `ignore` | Swallow entirely |
| `once` | Print once for the whole process |

The category can be a fully qualified name (e.g. `reasons.notice.Notice`) so you can turn **only** your notice into an error, leaving other `UserWarning`s alone.

### 2. `PYTHONWARNINGS`

The same grammar as `-W`, but sourced from the environment at startup. Useful in CI matrices:

```bash
PYTHONWARNINGS=error::reasons.Notice pytest
```

It feeds the same filter list as `-W`. Because both are combined into one list, and the warnings machinery uses the *first matching* entry, running with both set is confusing — pick one per run so you can reason about precedence.

### 3. `[tool.pytest.ini_options] filterwarnings = [...]`

In `pyproject.toml` this is the project-wide policy. It goes in the block that currently ends at `pyproject.toml:34` (`testpaths = ["tests"]`), so a new entry would look like:

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
filterwarnings = [
    "ignore::DeprecationWarning",
    "error::reasons.notice.Notice",
]
```

Pytest reads these at session start and **prepends** them to the filter list, so they take precedence over the interpreter's defaults. This is the right place to encode the *default* policy — and the `-W` / `PYTHONWARNINGS` knobs become the per-run override for testing the *opt-in* behavior.

---

## Recommended test strategy for "default vs opt-in"

1. **Add an emitter.** Without a `warnings.warn(..., Notice)` call, no filter has anything to act on. This is the biggest missing piece — `find_warnings_warn_calls` returned zero.
2. **Define a category.** `class Notice(UserWarning)` in the package. Without a distinct subclass, an `-W` entry can only target `UserWarning` broadly and will affect unrelated third-party warnings. `find_warning_categories` currently shows none of the built-in categories are used either, so this is greenfield.
3. **Set a default policy.** Add `filterwarnings` to `[tool.pytest.ini_options]` after line 34 of `pyproject.toml` — e.g. `["ignore::reasons.notice.Notice"]` if the notice should be silent by default.
4. **Test the default run.** A plain `pytest` should now hide the notice. Assert silence with `warnings.catch_warnings(record=True)` or a `pytest.warns` complement.
5. **Test the opt-in run.** Invoke `pytest -W error::reasons.notice.Notice` (or `PYTHONWARNINGS=error::reasons.notice.Notice pytest`) and assert the notice escalates to an exception / is surfaced. This exercises precedence: the command-line filter should override the ini filter.
6. **Test per-call override without editing config.** Use `pytest.mark.filterwarnings("error::reasons.notice.Notice")` on a single test — the most granular knob, and the one you'll want in `tests/` where `pytest.warns` assertions will live.

`tests/conftest.py` already defines `pytest_configure` (line 8). That is the natural place to add a session-wide reset of `warnings.filters` if you want deterministic isolation between tests, since nothing in that file currently touches `warnings` (all three hooks — lines 8, 27, 30 — are unrelated).

---

## Topics to Explore

- [file] `pyproject.toml` — Add a `filterwarnings` list under `[tool.pytest.ini_options]` (after line 34) to define the default notice policy; currently only `testpaths` is configured.
- [function] `tests/conftest.py:pytest_configure` — The existing project-wide pytest hook (line 8) and the natural spot to register a custom warning category or reset `warnings.filters` between tests.
- [general] `notice-warning-category` — Define a `Notice(UserWarning)` subclass so `-W`, `PYTHONWARNINGS`, and ini filters can target the notice by module-qualified name without touching unrelated warnings.
- [general] `filter-precedence-matrix` — Run a small matrix of `-W`, `PYTHONWARNINGS`, and ini `filterwarnings` combinations to confirm which source wins when they conflict, then document the observed precedence.
- [file] `tests/` — Where `pytest.warns(Notice)` assertions should live; the snapshot shows no warning-related tests exist yet.

## Beliefs

- `no-warning-emitters-exist` — `find_warnings_warn_calls` returned zero matches, so no code path currently emits any warning, including the notice.
- `filterwarnings-config-is-absent` — `pyproject.toml` `[tool.pytest.ini_options]` (lines 33-34) contains only `testpaths = ["tests"]`; pytest therefore runs with Python's built-in default warning filters.
- `conftest-has-no-warning-hooks` — `tests/conftest.py` defines `pytest_configure` (line 8), `pytest_sessionstart` (line 27), and `pytest_sessionfinish` (line 30), and none of them reference `warnings`.
- `opt-in-filtering-requires-custom-category` — Because `find_warning_categories` returned zero matches, no project-specific warning symbol exists, so an `-W` or `PYTHONWARNINGS` entry cannot yet target the notice without also affecting `UserWarning`.
- `notice-testing-requires-emitter-and-filter` — The snapshot contains neither the emission primitive (`warnings.warn`) nor any filter configuration, so a default-vs-opt-in test cannot be written without adding both.
