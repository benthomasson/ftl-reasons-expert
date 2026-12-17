---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Understand why module `__getattr__` handles `from pkg import name` but not `import pkg.submodule`.

# Explanation

**Short answer:** Module-level `__getattr__` is an *attribute-access hook* (PEP 562), not an import-system hook. It is consulted when Python evaluates `getattr(pkg, "name")` and normal module attribute lookup fails. `from pkg import name` reaches that attribute lookup. `import pkg.submodule` instead asks the import machinery to locate and load a module named `pkg.submodule`; it does not use `pkg.__getattr__("submodule")` to resolve the dotted import target.

In Python terms:

```python
# pkg/__init__.py
def __getattr__(name):
    if name == "dynamic":
        return 42
    raise AttributeError(name)
```

Then:

```python
from pkg import dynamic   # works: fromlist handling does getattr(pkg, "dynamic")
import pkg.submodule      # fails unless pkg.submodule is importable as a real module
```

`from pkg import name` works because the import machinery imports `pkg`, then processes the `fromlist` by checking whether `pkg` has the requested attribute. Missing attributes can be supplied by module `__getattr__`.

`import pkg.submodule` does **not** work that way. The interpreter asks the import system to find and load `pkg.submodule` via `sys.modules`, `sys.meta_path`, `sys.path`, and the package `__path__`. It does not ask `pkg.__getattr__("submodule")` whether that module exists. A module `__getattr__` returning a module-like object can satisfy `from pkg import submodule`, but it is not enough for `import pkg.submodule` unless `pkg.submodule` is also registered/findable through the import system.

## What the observed code shows

The observations do **not** show any module-level `__getattr__` in this codebase:

- `find_module_getattr_definitions` returned `matches: []`, `total_count: 0`.
- `reasons/__init__.py` lines 1-58 define dataclasses `Justification`, `Node`, and `Nogood`; there is no `__getattr__`, no `__all__`, and no lazy submodule logic.
- `find_lazy_submodule_logic_in_reasons_init` searched for `__all__|import_module|submodule|lazy` and found `total_count: 0`.
- `reasons_lib/__init__.py` line 1 is just `from reasons import *  # noqa: F401,F403`, so it is a normal eager re-export, not a dynamic attribute hook.
- `pyproject.toml` declares only `packages = ["reasons", "reasons_lib"]` under `[tool.setuptools]`.

So, for this repository, any working `from reasons import Name` is explained by a real attribute defined or imported in `reasons/__init__.py`, not by module `__getattr__`. For example, `from reasons import Node` would work because `Node` is defined in `reasons/__init__.py` as a dataclass.

The observations are insufficient to explain a codebase-specific `__getattr__` behavior because no such `__getattr__` exists in the observed files. To diagnose a real case, we would need the exact file that defines `__getattr__`, the exact import statements, the traceback, and the package layout.

## Topics to Explore

- [file] `reasons/__init__.py` — Confirms the public names and shows there is no module-level `__getattr__`.
- [file] `reasons_lib/__init__.py` — Shows that re-exports are done through `from reasons import *`, not lazy attribute handling.
- [file] `pyproject.toml` — Shows the declared package list and entry points such as `reasons.cli:main`.
- [general] `PEP 562 module __getattr__` — Explains the exact semantics of module attribute hooks.
- [general] `importlib fromlist handling` — Explains why `from pkg import name` checks attributes before falling back to submodule import.

## Beliefs

- `reasons-init-has-no-module-getattr` — `reasons/__init__.py` lines 1-58 contain no `__getattr__` definition.
- `reasons-init-defines-justification-node-nogood` — `reasons/__init__.py` defines the dataclasses `Justification`, `Node`, and `Nogood`.
- `reasons-lib-reexports-reasons-names` — `reasons_lib/__init__.py` line 1 performs `from reasons import *`.
- `pyproject-declares-only-two-packages` — `pyproject.toml` declares `packages = ["reasons", "reasons_lib"]`.
- `module-getattr-search-found-none` — The `__getattr__` search across the observed codebase returned zero matches.
