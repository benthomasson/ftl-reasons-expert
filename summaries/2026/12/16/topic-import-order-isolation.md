---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Understand why subprocess-based tests or `sys.modules` cleanup are needed for import parity tests.

## Why subprocess isolation or `sys.modules` cleanup matters for import parity

### What the package layout implies

The project ships **two importable packages** from the same source tree:

- `pyproject.toml:30` declares `packages = ["reasons", "reasons_lib"]`.
- `reasons_lib/__init__.py:1` is only:
  ```python
  from reasons import *  # noqa: F401,F403
  ```
- `reasons/__init__.py` defines the real public objects (`Justification`, `Node`, `Nogood`) and also imports `dataclass` and `field` at module scope (`reasons/__init__.py:2`).

So `reasons_lib` is not an independent implementation. It is a **star-import shim** whose namespace is a snapshot of `reasons.__dict__` at the moment `reasons_lib` is first imported.

That makes an “import parity” test deceptively hard: the two namespaces are supposed to match, but one is produced by importing the other. The test must therefore control **when** the star import happens and **what state** `reasons` is in at that moment.

### Why a naive in-process parity test can pass or fail incorrectly

A naive test looks like:

```python
import reasons
import reasons_lib

assert set(dir(reasons)) == set(dir(reasons_lib))
```

This can be wrong in at least three ways.

1. **`sys.modules` caching hides mutations.**
   Python caches `reasons` in `sys.modules`. If an earlier test does something like `reasons.foo = 1`, or monkeypatches a name, then a later `import reasons_lib` executes `from reasons import *` against the **mutated** module. `reasons_lib` then also has `foo`, so the parity assertion passes even though clean first-import parity may be broken. This is a false positive.

2. **Order dependence produces false negatives.**
   If `reasons_lib` is imported first, it snapshots `reasons` before some later mutation. A subsequent mutation to `reasons` does not update `reasons_lib`. A parity assertion after that mutation reports a mismatch that would not occur in a clean interpreter. This is a false negative.

3. **Test collection itself warms the cache.**
   Pytest imports test modules during collection. Any module-level `import reasons` in a test file, or any plugin/fixture that imports `reasons`, puts it in `sys.modules` before the parity test body runs. Even deleting it inside the test does not necessarily undo references held by the test module itself.

The same issue applies to `importlib.reload(reasons)`: reloading `reasons` does not rebind names that were already copied into `reasons_lib` by the earlier `from reasons import *`.

### Why `sys.modules` cleanup is needed

An in-process cleanup fixture would need to remove at least:

- `"reasons"`
- every `"reasons.*"` submodule
- `"reasons_lib"`
- every `"reasons_lib.*"` submodule

and then call `importlib.invalidate_caches()`, optionally `gc.collect()`, before re-importing.

That is needed because `tests/conftest.py` currently has **no such cleanup**. The only session-wide hooks are:

- `pytest_sessionstart` around line 26, which records root entries.
- `pytest_sessionfinish` around line 28, which fails the run if new root entries appear.

Neither touches `sys.modules`. The `pg_api` fixture (`tests/conftest.py` around line 48) lazily imports `reasons.pg` inside the fixture body, which inserts `reasons` into `sys.modules` for the remainder of the process when used. So even a single PostgreSQL-marked test can leave a warm `reasons` module behind.

However, `sys.modules` cleanup is fragile:

- Bound names in already-imported test modules (`from reasons import Node`) keep old objects alive.
- Dataclass classes carry `__module__ = "reasons"`; pickling and `repr` look them up via `sys.modules`, so removing `reasons` while old instances exist can break later code.
- Parent-package attributes and submodule references can leave inconsistent half-loaded state.
- Deleting `"reasons"` does not remove names already bound in `reasons_lib.__dict__`.

That is why subprocess-based tests are often safer.

### Why subprocess-based tests are needed

A subprocess test runs each import scenario in a **fresh interpreter**, for example:

- Process A: `import reasons`, dump public names / identities.
- Process B: `import reasons_lib`, dump public names / identities.
- Optionally compare against a third process that imports both in a specific order.

This guarantees:

- a cold `sys.modules`
- no pytest plugin or fixture pre-imports
- no mutation leakage from earlier tests
- no order dependence between the two imports
- no reference-cycle or dataclass `__module__` residue

In other words, subprocess isolation is the only straightforward way to answer: “what does a user see when they import `reasons_lib` first in a clean environment?” That is the scenario compatibility aliases are supposed to support. In-process tests cannot reliably manufacture that scenario once any test, fixture, or plugin has touched `reasons`.

Subprocess tests are slower and more verbose, which is why they are usually reserved for a small number of import-surface assertions. But for a package whose entire `reasons_lib` surface is generated by `from reasons import *`, they are the correct tool.

### What the observations are missing

The observed code does **not actually contain import parity tests**:

- the search for `parity|sys\.modules|subprocess|reasons_lib` returned zero matches;
- `sys.modules` appears nowhere;
- `subprocess` appears nowhere in tests;
- `reasons_lib` appears nowhere outside packaging and its shim `__init__.py`.

So the codebase currently has no test that enforces parity, and no cleanup mechanism that would make an in-process parity test stable. The above explains why those mechanisms would be required once such a test is added.

Also note that parity is not fully guaranteed by the current shim anyway: `reasons_lib` has its own `__path__` (`reasons_lib/`), so `import reasons_lib.pg` will not find `reasons/pg.py` unless `reasons_lib` explicitly re-exports submodules. A subprocess/cleanup strategy fixes **module caching** problems, not missing submodule re-exports; that is a separate parity scope decision.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — The single star-import shim; understanding exactly what `from reasons import *` binds is central to parity semantics.
- [file] `reasons/__init__.py` — Defines the public dataclasses and currently has no `__all__`, so the star-import surface includes `dataclass` and `field` as well.
- [file] `tests/conftest.py` — Contains session hooks and the `pg_api` fixture, but no autouse `sys.modules` cleanup; this is where an isolation fixture would live.
- [general] `import-parity-scope` — Decide whether parity means top-level names, object identity, `__all__`, submodule importability, or `__module__` values.
- [general] `sys-modules-cleanup-pattern` — Techniques and pitfalls of popping modules, invalidating caches, and forcing re-import in-process.

## Beliefs

- `reasons-lib-is-a-star-import-shim` — `reasons_lib/__init__.py` exposes `reasons` only through `from reasons import *`.
- `reasons-lib-has-no-independent-implementation` — `reasons_lib` defines no classes or functions of its own; it re-exports objects defined in `reasons`.
- `star-import-snapshots-reasons-names` — Names in `reasons_lib.__dict__` are bound at import time and do not track later mutations to `reasons.__dict__`.
- `reasons-exports-dataclass-helpers` — Because `reasons/__init__.py` has no `__all__` and imports `dataclass`/`field`, a star import also exposes those names.
- `conftest-lacks-sys-modules-cleanup` — `tests/conftest.py` contains no autouse fixture that removes `reasons` or `reasons_lib` from `sys.modules` between tests.
- `pyproject-ships-both-packages` — `pyproject.toml:30` includes both `reasons` and `reasons_lib` in the setuptools package list.
