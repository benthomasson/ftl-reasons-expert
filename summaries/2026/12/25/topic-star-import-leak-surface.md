---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Enumerate `dir(reasons)` vs `dir(reasons_lib)` at runtime to see exactly which dunders, imports, and submodules leak through

# Enumerating `dir(reasons)` vs `dir(reasons_lib)` at runtime

The whole question hinges on three structural facts visible in the observations:

1. **`reasons/__init__.py` is 59 lines of pure data model** — a docstring (line 1), one module-level import (`from dataclasses import dataclass, field`, line 3), and three dataclasses (`Justification` line 7, `Node` line 27, `Nogood` line 53). No submodules are imported by the package root itself.
2. **`reasons_lib/__init__.py` is a 3-line shim**: docstring (line 1) plus `from reasons import *` (line 3).
3. **No export control anywhere**: the repo-wide grep for `__all__|__getattr__|__dir__` returned **zero matches**, and nothing in the repo (including tests) imports `reasons_lib` at all.

(Line numbers below are 1-based.)

## The mechanics that determine the output

- For a module object, `dir()` enumerates the module's `__dict__` — you won't see the generic object-protocol dunders (`__init__`, `__repr__`, `__eq__`) that show up for functions. Since no `__dir__` override exists (grep: 0 matches), `sorted(vars(mod))` is the exact ground truth.
- Every normally-imported module starts with **nine machinery dunders**: `__name__`, `__doc__`, `__package__`, `__loader__`, `__spec__`, `__file__`, `__cached__`, `__builtins__`, plus `__path__` because both are regular packages.
- `from reasons import *` with no `__all__` copies **every non-underscore key of `reasons.__dict__`, at the moment the shim first executes**. It's a one-time snapshot, and it does *not* trigger submodule imports.

## Predicted `dir(reasons)` — fresh interpreter

```python
>>> import reasons
>>> dir(reasons)
['Justification', 'Node', 'Nogood', '__builtins__', '__cached__', '__doc__',
 '__file__', '__loader__', '__name__', '__package__', '__path__', '__spec__',
 'dataclass', 'field']
```

| Name | Provenance |
|---|---|
| `Justification`, `Node`, `Nogood` | intended exports (`reasons/__init__.py` lines 7, 27, 53) |
| `dataclass`, `field` | **leaked import** from `reasons/__init__.py:3` |
| 9 dunders | import machinery + the Doyle docstring on line 1 |

Then `dir(reasons)` **grows over the process lifetime**: importing `reasons.api` executes its import block (lines 22–26: `from . import pubsub`, `.metadata`, `.network`, `.storage`), and the import system attaches `api`, `pubsub`, `metadata`, `network`, `storage` as attributes on the `reasons` package. The entry points in `pyproject.toml` lines 26–27 (`reasons.cli:main`, `reasons.mcp_server:main`) prove `cli` and `mcp_server` exist too. Note that api.py's *own* stdlib imports (lines 10–20: `copy`, `json`, `sqlite3`, `sys`, `datetime`, `Path`, …) and its public module globals (`logger` line 29, `DEFAULT_DB` line 31) stay confined to `reasons.api`'s namespace — submodule names never merge upward into the package root.

## Predicted `dir(reasons_lib)` — fresh interpreter

```python
>>> import reasons_lib
>>> dir(reasons_lib)
['Justification', 'Node', 'Nogood', '__builtins__', '__cached__', '__doc__',
 '__file__', '__loader__', '__name__', '__package__', '__path__', '__spec__',
 'dataclass', 'field']
```

Name-for-name **identical to `dir(reasons)`** — 14 names. The five non-dunder names are the *same objects* (`reasons_lib.Node is reasons.Node` → `True`), while the nine dunders carry the shim's own values (`__name__ == "reasons_lib"`, `__doc__` is the shim docstring, `__file__`/`__cached__`/`__path__`/`__spec__` point at `reasons_lib/`). The underscore filter means `reasons`' dunders don't transfer — but `dataclass` and `field` do, because they aren't underscore-prefixed.

## The leak inventory

**Dunders:** nine per namespace, own values, none copied across. No `__all__`, `__test__`, or `__annotations__` in either (the root has no module-level annotated assignments).

**Imports:** `dataclass` and `field` leak from `reasons/__init__.py:3` into *both* namespaces — `from reasons_lib import dataclass` silently works today. The `# noqa: F401,F403` on `reasons_lib/__init__.py:3` suppresses exactly the lints that would have flagged this.

**Submodules (order-dependent):** this is the subtle leak. Because the star import snapshots `reasons.__dict__`:

```bash
# Experiment A — shim first: lean snapshot
$ python -c "import reasons_lib; print(sorted(n for n in dir(reasons_lib) if not n.startswith('_')))"
['Justification', 'Node', 'Nogood', 'dataclass', 'field']

# Experiment B — submodule first: fat snapshot
$ python -c "import reasons.api; import reasons_lib; print(sorted(n for n in dir(reasons_lib) if not n.startswith('_')))"
['Justification', 'Node', 'Nogood', 'api', 'dataclass', 'field',
 'metadata', 'network', 'pubsub', 'storage']

# Experiment C — shim first, submodule after: shim NEVER retro-gains them
$ python -c "import reasons_lib; import reasons.api; print(sorted(set(dir(reasons)) - set(dir(reasons_lib))))"
['api', 'metadata', 'network', 'pubsub', 'storage']
```

Each command must run in a **fresh interpreter** — `__init__` executes once per process, cached in `sys.modules`. So in a long-running process (e.g., the `reasons` CLI, whose entry point imports `reasons.api`), a late `import reasons_lib` snapshots the fat namespace. And there's a trap: after Experiment B, `reasons_lib.network` resolves as an *attribute* (the `reasons.network` module object), but `import reasons_lib.network` raises `ModuleNotFoundError`, because `reasons_lib.__path__` contains only the `reasons_lib` directory — an attribute is not a submodule. Use `pkgutil.iter_modules(reasons.__path__)` for "importable" vs `sys.modules` for "imported."

## What the observations can't tell us

- **No captured runtime output** — everything above is derived, not measured. Experiments A–C are the confirmation step, and import order is the decisive variable.
- **No directory listing** of `reasons/` or `reasons_lib/`. We infer submodules from api.py's imports and the entry points; the optional-dependency groups (`pg`, `cluster`, `llm`, `mcp` in `pyproject.toml` lines 15–23) hint at more modules whose names would appear in `dir(reasons)` once imported. We also can't confirm `reasons_lib/` contains *only* `__init__.py`.
- **api.py lines 101–6704 are unseen** — later top-level or function-local imports would extend the leak set in Experiment B.
- **`cli.py`/`mcp_server.py` import graphs** are unknown, and they determine the fat-snapshot contents in a CLI process.

## Why it matters

The shim is dead code internally (0 imports, 0 test references) yet shipped (`pyproject.toml:30`). Its accidental surface — `dataclass`, `field`, and whatever submodules happen to be loaded — is therefore invisible to CI while being de-facto public API. The one-line fix is appending `__all__ = ["Justification", "Node", "Nogood"]` to `reasons/__init__.py`, which pins the star import to exactly three names regardless of import order.

## Topics to Explore

- [file] `reasons/api.py` — Only 100 of 6,704 lines were observed; scan the rest for top-level and function-local imports to get the complete submodule set that can appear in `dir(reasons)` and leak into the shim.
- [file] `reasons/cli.py` — The console entry point (`reasons.cli:main`, pyproject.toml:26); its import graph decides whether a process that later imports `reasons_lib` snapshots a lean or fat `reasons.__dict__`.
- [general] `star-import-hygiene` — Adding `__all__` to `reasons/__init__.py` (or PEP 562 `__getattr__`/`__dir__` for deliberate lazy submodule re-export) pins the shim's surface; re-run the dir diff to verify the leak set shrinks to three names.
- [diff] `reasons_lib/__init__.py` — `git log --follow` the shim to find the pre-0.59.0 rename from `reasons_lib` to `reasons` and identify which names external code may still import through it.
- [general] `namespace-contract-test` — A pytest that imports `reasons_lib` in both orders (fresh subprocesses) and asserts the non-dunder dir set, converting the accidental leak surface into an enforced contract.

## Beliefs

- `missing-all-causes-star-import-fallback` — No module in the repo defines `__all__`, `__getattr__`, or `__dir__` (grep: 0 matches), so `from reasons import *` at `reasons_lib/__init__.py:3` copies every non-underscore entry of `reasons.__dict__` instead of a curated list.
- `reasons-init-imports-leak-into-shim` — `reasons/__init__.py:3` binds `dataclass` and `field` at module level, so both appear in `dir(reasons)` and `dir(reasons_lib)`, and `from reasons_lib import dataclass` succeeds as an alias of `dataclasses.dataclass`.
- `import-order-determines-reasons-lib-contents` — If `reasons.api` is imported before the first `import reasons_lib`, the shim's namespace gains `api`, `pubsub`, `metadata`, `network`, `storage`; if the shim is imported first it never gains them, because a module's `__init__` executes at most once per process.
- `reasons-lib-attributes-are-not-submodules` — After the order-dependent copy, `reasons_lib.network` resolves to the `reasons.network` module object, but `import reasons_lib.network` raises `ModuleNotFoundError` because `reasons_lib.__path__` contains only the `reasons_lib` directory.
- `reasons-lib-is-dead-code-internally` — Nothing in the repo imports `reasons_lib` (grep for `from reasons_lib|import reasons_lib`: 0 matches; tests: 0 matches), yet `pyproject.toml:30` ships it in `packages = ["reasons", "reasons_lib"]`, so its namespace contract — leaks included — is never exercised by CI.
