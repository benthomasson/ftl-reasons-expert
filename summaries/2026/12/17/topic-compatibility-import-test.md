---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Add or run a test importing expected names directly from `reasons_lib.api`, e.g. `from reasons_lib.api import add_node`.

# Adding a Test for the `reasons_lib.api` Compatibility Shim

## What `reasons_lib.api` actually is

From the observations, `reasons_lib/api.py` is a 3-line re-export shim:

```python
from reasons.api import *  # noqa: F401,F403
```

It exists purely to expose the same public names as `reasons.api` under a legacy `reasons_lib` namespace. The package-level `reasons_lib/__init__.py` does the same for the whole `reasons` package:

```python
from reasons import *  # noqa: F401,F403
```

Both packages are installed (`pyproject.toml` → `packages = ["reasons", "reasons_lib"]`), so both namespaces must work identically for existing callers.

## The gap: this shim is currently untested

The search in `search_existing_reasons_lib_api_imports` for the pattern `from reasons_lib\.api import|import reasons_lib\.api` returned **zero matches**. In other words:

- Every existing test in `tests/test_api.py` uses `from reasons import api` and calls `api.add_node(...)`, `api.retract_node(...)`, etc.
- Nothing exercises the legacy `reasons_lib.api` path.
- If `import *` silently dropped a name (e.g. because of a rename or `__all__` change), only external `reasons_lib` consumers would break — and CI would never catch it.

`add_node` is defined in `reasons/api.py` at **line 277** as a public top-level function, so `from reasons_lib.api import add_node` *should* work. But "should work" is exactly what a test should pin down.

## Where to add the test

`pyproject.toml` sets `testpaths = ["tests"]`, so any test module under `tests/` is auto-discovered. Two reasonable options:

1. **Append to `tests/test_api.py`** — it already has the `db_path` fixture (lines 7–10) and dozens of `TestAddNode`-style test classes, so a new `TestReasonsLibShim` class drops in cleanly and reuses the same fixture.
2. **Add a small `tests/test_reasons_lib_shim.py`** — keeps the compatibility surface explicit and isolated from the main behavioural tests.

Either way, model the content after existing tests like `TestAddNode.test_add_premise` (lines 30–36).

## Suggested test content

```python
# tests/test_reasons_lib_shim.py
import pytest


def test_reasons_lib_api_exports_add_node():
    from reasons_lib.api import add_node
    assert callable(add_node)


def test_reasons_lib_api_add_node_roundtrip(db_path):
    from reasons_lib.api import add_node, show_node, get_status

    result = add_node("a", "Premise A", db_path=db_path)

    assert result["node_id"] == "a"
    assert result["truth_value"] == "IN"
    assert show_node("a", db_path=db_path)["text"] == "Premise A"
    assert get_status(db_path=db_path)["in_count"] == 1


@pytest.mark.parametrize("name", [
    "add_node", "retract_node", "assert_node", "propagate",
    "show_node", "explain_node", "list_nodes", "get_status",
    "get_belief_set", "get_log", "export_network", "search",
    "add_nogood", "init_db",
])
def test_reasons_lib_api_has_public_name(name):
    import reasons_lib.api as legacy
    assert hasattr(legacy, name), f"{name!r} missing from reasons_lib.api shim"
```

- The `db_path` fixture is already defined at `tests/test_api.py:7-10`; either import it or move the file next to it.
- The `parametrize` block catches accidental removals or renames of any public API function — the whole point of the shim is that these stay addressable by name.

## Caveat: private names are *not* re-exported

Several existing tests import private helpers directly:

- `from reasons.api import _fts_search` — e.g. `TestFtsSearch.test_porter_stemming` and many others in `tests/test_api.py`.
- `from reasons.storage import Storage` inside `TestPropagate.test_with_changes`.

`from reasons.api import *` only re-exports names not beginning with `_` (unless `reasons/api.py` explicitly declares `__all__` — the first 200 lines shown in `compare_legacy_api_module` do **not** declare one). So the shim will **not** expose `_fts_search`, and any test written against `reasons_lib.api` must stick to public names like `add_node`, `show_node`, `search`, etc. If you need to assert private-helper parity, that's a separate concern and would require an explicit `__all__` in `reasons_lib/api.py`.

## Running it

After adding the file, `pytest` will pick it up automatically via the `testpaths` setting:

```bash
pytest tests/test_reasons_lib_shim.py -v
```

If the parametrized export test fails, that is a real signal — the shim has drifted from `reasons.api`.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — The sibling package-level shim; if you want to guarantee `from reasons_lib import add_node` works too, a parallel test belongs here.
- [function] `reasons/api.py:add_node` — The real implementation at line 277 that the shim must expose unchanged.
- [file] `tests/test_api.py` — Existing `TestAddNode`, `TestShowNode`, `TestGetStatus` classes (lines 28–170) to copy assertions from and the `db_path` fixture to reuse.
- [general] `reasons-api-all` — Check whether `reasons/api.py` defines `__all__`; if it doesn't, `import *` semantics fully determine the shim's public surface, and private helpers like `_fts_search` are invisible through `reasons_lib.api`.
- [file] `pyproject.toml` — Confirms `testpaths = ["tests"]` and that `reasons_lib` is a packaged module, so the shim ships to users.

## Beliefs

- `reasons-lib-api-reexports-reasons-api` — `reasons_lib/api.py` is a one-line `from reasons.api import *` that re-exports `reasons.api`'s public namespace.
- `reasons-lib-api-shim-is-untested` — A repo-wide search for `from reasons_lib.api import` / `import reasons_lib.api` returns zero matches, so no existing test exercises this shim.
- `add-node-is-exported-via-shim` — `add_node` is defined publicly at `reasons/api.py:277` and therefore becomes accessible via `from reasons_lib.api import add_node`.
- `reasons-lib-api-excludes-underscore-names` — Because the shim uses `import *` with no visible `__all__`, private helpers such as `_fts_search` are not importable through `reasons_lib.api`.
- `pytest-discovers-tests-in-tests-dir` — `pyproject.toml` sets `testpaths = ["tests"]`, so any new test file must live under `tests/` to be collected.
