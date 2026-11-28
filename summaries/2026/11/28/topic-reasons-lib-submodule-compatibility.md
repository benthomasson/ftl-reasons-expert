---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Verify whether `import reasons_lib.api` resolves through a real shim file, not just `from reasons import *`.

## Answer: Yes — `import reasons_lib.api` resolves through a real shim file

The observations confirm that `reasons_lib.api` is **not** just a name leaked from `reasons_lib/__init__.py`'s `from reasons import *`. It is a real, on-disk submodule shim with its own file.

### Evidence chain

1. **The submodule file exists.** `read_reasons_lib_api` shows `reasons_lib/api.py` with 3 lines:
   ```python
   """Backwards-compatibility shim — use ``from reasons.api`` instead."""
   from reasons.api import *  # noqa: F401,F403
   ```
   This is a genuine file, so the import machinery has an `api` submodule to bind.

2. **`reasons_lib` is an installed package.** `read_pyproject_packaging` lists:
   ```toml
   [tool.setuptools]
   packages = ["reasons", "reasons_lib"]
   ```
   Combined with `reasons_lib/__init__.py` (from `read_reasons_lib_init`), `reasons_lib` has a `__path__`, so `reasons_lib.api` is resolvable as a submodule of that package.

3. **The imports are static and declarative.** `imports_from_reasons_lib_api` shows the only import in `reasons_lib/api.py` is `from reasons.api import *` (module `reasons.api`, name `["*"]`). And `grep_sys_modules_or_path_manipulation` found **zero** matches for `sys.modules|__path__|import reasons` in `reasons_lib` — no dynamic redirection, no fake modules. Resolution is done purely by Python's standard import machinery.

4. **The submodule shim specifically targets `reasons.api`, not `reasons`.** This is the key distinction the question is asking about. `reasons_lib/__init__.py` does `from reasons import *` (package-level re-export), but `reasons_lib/api.py` does `from reasons.api import *` (module-level re-export of the real 6316-line `reasons/api.py`). So `import reasons_lib.api` reaches `reasons/api.py` through `reasons_lib/api.py`, **not** by relying on the package `__init__`.

5. **Two shim layers, not one.** `read_reasons_lib_init` shows `reasons_lib/__init__.py` also is a shim (`from reasons import *`). But the submodule import does not depend on it: Python first executes `reasons_lib/__init__.py` when importing the package, then uses `reasons_lib.__path__` to locate and execute `reasons_lib/api.py`. The file is authoritative for `reasons_lib.api`.

### What actually gets bound

- `import reasons_lib` → executes `__init__.py` → rebinds top-level names from `reasons`.
- `import reasons_lib.api` → also executes `__init__.py`, then imports `reasons_lib/api.py` and sets `sys.modules["reasons_lib.api"]` to that shim module. That shim then does `from reasons.api import *`, so attribute access like `reasons_lib.api.Storage` resolves to `reasons.api.Storage`.

So the symbol origin is `reasons/api.py`, but the *module identity* for `import reasons_lib.api` is the real file `reasons_lib/api.py`, not an attribute of `reasons` or `reasons_lib.__init__`.

### Caveat worth noting

`grep_wildcard_import_in_reasons_lib` reports **0 matches** for `from reasons import \*`, yet `read_reasons_lib_init` clearly shows that exact line in `reasons_lib/__init__.py`. This grep result is inconsistent with the file content — most likely the grep was scoped incorrectly (e.g., file-name search or excluded `__init__.py`). Rely on the file read, not on that grep count, when assessing `__init__.py`.

Also, the `from reasons import *` in `__init__.py` depends on how `reasons/__init__.py` defines `__all__`; that determines which names (potentially including an `api` attribute) get re-exported at the package level. This doesn't affect submodule resolution, but it does affect what `from reasons_lib import *` gives you.

## Topics to Explore

- [file] `reasons/__init__.py` — Determines which names `from reasons import *` actually re-exports (including whether `api` is exposed as a package attribute), which affects `from reasons_lib import *` behavior.
- [file] `reasons/api.py` — The 6316-line real implementation; check top-level definitions to understand what `from reasons.api import *` actually publishes.
- [general] `python-import-resolution` — How `import pkg.sub` executes `pkg/__init__.py` first and then uses `pkg.__path__` to locate `pkg/sub.py`, and how that interacts with names imported by `from pkg import *`.
- [general] `shim-deprecation-strategy` — Both shim files carry "Backwards-compatibility shim" docstrings; worth verifying there is no removal plan or test coverage that pins the old import path.
- [file] `pyproject.toml` — Confirm packaging of `reasons_lib` (packages list) and any future migration/alias mapping that might change how the shim is shipped.

## Beliefs

- `reasons-lib-api-is-real-shim-file` — `reasons_lib/api.py` exists as a real 3-line module and is the target of `import reasons_lib.api`.
- `reasons-lib-api-reexports-reasons-api` — `reasons_lib/api.py` uses `from reasons.api import *`, so its exported symbols originate in `reasons/api.py`.
- `reasons-lib-is-configured-package` — `pyproject.toml` lists `reasons_lib` under `[tool.setuptools] packages`, so `reasons_lib/api.py` is installed as a submodule.
- `import-resolution-requires-no-dynamic-imports` — No `sys.modules`, `__path__`, or dynamic import manipulation exists in `reasons_lib`; resolution uses standard Python import machinery.
- `reasons-lib-init-shim-is-separate-from-api-shim` — `reasons_lib/__init__.py` re-exports top-level `reasons` names via `from reasons import *`, independent of the `reasons_lib/api.py` submodule shim.
