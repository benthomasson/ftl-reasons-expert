---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: How `sys.modules`, `importlib.reload`, and `pytest.warns` interact when testing import-time warnings.

# How `sys.modules`, `importlib.reload`, and `pytest.warns` interact when testing import-time warnings

## First: what the observations actually cover

The scrape provides **no direct evidence** of this pattern in your repo:

- `pytest.warns` — 0 matches
- `importlib.reload` / `reload(` — 0 matches
- `sys.modules` — 0 matches
- `warnings.warn` — 0 matches

The only file that was actually read is `tests/conftest.py` (lines 0–39). It defines `pytest_configure` (line 8) to register a `pg` marker, `pg_available`/`skip_no_pg` (lines 12–13) to skip DB tests, and a `pg_api` fixture (line 16) that seeds and cleans up `rms_*` tables. None of this touches the warning/import machinery.

So the explanation below is the **general mechanism** (how the three pieces fit together in any Python codebase), followed by what you'd need to observe to confirm it in *this* repo.

## The mechanism, piece by piece

### 1. Import-time warnings only fire once per module fingerprint
A module that calls `warnings.warn(...)` at module top level executes that call exactly once — when the module body first runs. Python deduplicates via the `__warningregistry__` dict attached to the module and via the active `warnings.filters`. Subsequent `import mymod` statements do **not** re-execute the body.

### 2. `sys.modules` is the reason
`sys.modules` is Python's import cache. Once `"mypackage.mymod"` is in there, `import mypackage.mymod` returns the cached object. Deleting it (`del sys.modules["mypackage.mymod"]` or `sys.modules.pop(name, None)`) is the only way to force a *fresh* module object and a *true* first-import re-execution.

### 3. `importlib.reload` is the "re-execute in place" escape hatch
`importlib.reload(mod)` re-runs the module body **in the existing module object's namespace** without touching `sys.modules`. This preserves object identity (other tests holding references to `mod` keep working) but only re-runs *that one module's* body — submodules with their own import-time warnings are **not** re-executed by reloading the parent package.

### 4. `pytest.warns` supplies the filter reset
`pytest.warns(...)` internally enters `warnings.catch_warnings(record=True)` and resets filters, which bumps `warnings._filters_mutated_counter`. That invalidates the per-module `__warningregistry__` version check — so warnings that were already deduped on a previous import become capturable again. In practice this means:

- `with pytest.warns(UserWarning): importlib.reload(mymod)` works **even if** `mymod` was imported earlier during test collection, **provided** the module body calls `warnings.warn` on every execution (i.e., it does not memoize in module-level state that `reload` preserves).
- `with pytest.warns(UserWarning): import mymod` **does not work** if `"mymod"` is still in `sys.modules` — the import is a no-op, the body never runs, and pytest raises `Failed: DID NOT WARN`.

## The canonical recipe

```python
# Fresh-first-import style (needed when the warning depends on truly
# first-import semantics, e.g. only fires when a config file is absent):
def test_import_warns(tmp_path, monkeypatch):
    monkeypatch.delitem(sys.modules, "mypackage.mymod", raising=False)
    monkeypatch.delitem(sys.modules, "mypackage", raising=False)  # parent too, if needed
    with pytest.warns(DeprecationWarning, match="old API"):
        import mypackage.mymod  # noqa: F401

# Reload style (safe when module identity must be preserved):
def test_reload_warns():
    from mypackage import mymod
    with pytest.warns(DeprecationWarning):
        importlib.reload(mymod)
```

Note the difference: **`sys.modules` manipulation gives you a first-import simulation; `importlib.reload` gives you a re-execution.** `pytest.warns` is the wrapper that decides *which* warnings get recorded and which classification/count/message is asserted.

## Typical pitfalls you should plan for

- **Collection-time import**: pytest imports test modules at collection, which transitively imports the module under test. By the time the test runs, the import-time warning has already fired. You need `sys.modules.pop` or `reload` **inside** the `pytest.warns` block, not outside.
- **Parent package cache**: popping `mypackage.mymod` isn't enough if `mypackage/__init__.py` also warns at import. Pop the parent (and consider whether you're breaking the test that imports the parent later).
- **Reload doesn't cascade**: `reload(mypackage)` does **not** reload `mypackage.sub`. If the warning lives in the submodule, reload the submodule directly.
- **`pytest.warns` requires ≥1 match**: with a wrong `match=` regex or a `DeprecationWarning` filtered by `-W error`, you'll get `DID NOT WARN` rather than a clean assertion diff.
- **Stale `__warningregistry__`**: normally harmless because `catch_warnings` bumps the filter version, but if the warning is emitted inside a `functools.lru_cache`-wrapped function or behind an explicit `_warned` flag stored outside the reloaded namespace, the second call won't re-emit.

## What's missing from the observations to ground this in *your* code

- No file was read that contains `warnings.warn` at module scope — you'd need the path of the module that emits the warning.
- No test file was read beyond `tests/conftest.py` — the `grep_warning_tests` result (`0` matches) is suspiciously empty; confirm the scrape wasn't limited to `conftest.py` before concluding the pattern is absent.
- No `pytest.ini` / `pyproject.toml` / `setup.cfg` was read — `filterwarnings`, `-W`, and `filterwarnings = error` settings materially change the recipe above (e.g., under `error`, the first import raises, which needs `pytest.warns` to catch it *before* the module is imported anywhere).

## Topics to Explore

- [file] `tests/conftest.py` — Only test-config file in the observations; verify there is no import-side-effect fixture here that already triggers warnings at collection.
- [general] `import-time-warning-emitters` — Run `grep -rn "warnings\.warn" src/` (or wherever the package lives) to find the actual modules whose first import should be tested; the current scrape returns 0 matches, which needs reconciling.
- [general] `pytest-warning-filter-config` — Check `pyproject.toml` / `pytest.ini` for `filterwarnings`; `error` vs `default` vs `always` determines whether you assert with `pytest.warns` or `pytest.raises`.
- [general] `sys-modules-teardown-strategy` — Decide whether tests use `monkeypatch.delitem(sys.modules, ...)` (auto-restored, recommended) vs manual `del sys.modules[...]` (leaks between tests).
- [file] `tests/conftest.py:pg_api` — Reference example of a fixture that mutates process-wide state (`api.conn`, table rows) and cleans up in teardown; a good template for an autouse fixture that restores `sys.modules` entries after warning tests.

## Beliefs

- `tests-conftest-registers-pg-marker` — `pytest_configure` at `tests/conftest.py:8` registers a `pg` marker via `config.addinivalue_line`.
- `tests-conftest-skips-without-database-url` — `pg_api` (line 16) calls `pytest.skip("DATABASE_URL not set")` when `pg_available` (line 12) is false.
- `tests-conftest-cleans-five-tables` — The `pg_api` teardown deletes rows from `rms_propagation_log`, `rms_justifications`, `rms_nogoods`, `rms_network_meta`, and `rms_nodes` scoped by `domain_id`.
- `no-pytest-warns-in-scanned-code` — The scan reports zero matches for `pytest.warns` and for `warns(|reload(`, so import-time warning assertions are not currently exercised in the observed tests.
- `no-sys-modules-manipulation-in-scanned-code` — The scan reports zero references to `sys.modules` and zero `importlib.reload` calls, so the reload-based warning-testing recipe is not installed in this codebase.
