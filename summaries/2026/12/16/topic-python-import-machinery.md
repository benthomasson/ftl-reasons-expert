---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Deepen understanding of `sys.modules`, package `__path__`, and `from package import *` semantics.

## Overview

This codebase ships two top-level packages side-by-side: `reasons` and `reasons_lib`. `reasons` is the real implementation; `reasons_lib` is a "shim tree" — each file inside it is a one-line `from reasons.<module> import *`. That makes `from ... import *` semantics load-bearing for the entire public surface of `reasons_lib`, while `sys.modules` and `__path__` are never touched anywhere (`find_sys_modules_usage.total_count: 0`, `find_package_path_usage.total_count: 0`). The result is a fully static, physical copy of the module tree that re-binds names but shares identity with the originals. Here's what that means for each topic.

## `sys.modules` — the import cache

`sys.modules` is the flat dict Python consults before running any import. Every fully-qualified module name (`"reasons"`, `"reasons.api"`, `"reasons_lib.api"`) is a key; the value is the module object created by the first import. On subsequent imports, Python returns the cached object instead of re-executing the file.

In this codebase, `sys.modules` is **not referenced** anywhere — zero matches for `sys\.modules`. No module is manually registered, aliased, unloaded, or replaced. Consequences worth knowing:

1. **`reasons` and `reasons_lib` are two distinct `sys.modules` entries.** `import reasons; import reasons_lib` produces two different module objects at `sys.modules["reasons"]` and `sys.modules["reasons_lib"]`. They are not aliases.

2. **But their contained objects are identical.** Because `reasons_lib/__init__.py:2` is `from reasons import *` and each wrapper does `from reasons.<mod> import *`, the shims **re-bind** names rather than re-define them. After importing both packages:
   - `reasons_lib.Justification is reasons.Justification` → `True`
   - `reasons_lib.Node is reasons.Node` → `True`
   - `isinstance(reasons_lib.Node(...), reasons.Node)` → `True`
   
   `Justification`, `Node`, and `Nogood` (defined in `reasons/__init__.py:5`, `:29`, `:55`) are the same class objects in both namespaces. This matters for `isinstance`, `functools.singledispatch`, pickling (the pickle stores `Node.__module__ == "reasons"`, so unpickled instances are the same objects regardless of which shim was used at call site), and any identity-based caching.

3. **Submodules are cached separately per name.** `import reasons.api` and `import reasons_lib.api` create two distinct entries in `sys.modules`, even though `reasons_lib/api.py:2` (`from reasons.api import *`) *requires* `reasons.api` to be imported first. The cache is name-keyed, and both names traverse the same physical `reasons/api.py`.

4. **Failure semantics:** If `reasons.api` raises during initial import, Python removes the partially-initialized module from `sys.modules` before propagating. Because every shim is a star import of the same `reasons` submodules, a failure inside any `reasons/*.py` module surfaces as a failure when the corresponding shim is imported — no `try/except` around module registration exists to hide it.

5. **`importlib` usage in the codebase is unrelated to module loading.** `find_importlib_pkgutil_extension` reports only two hits — `reasons/metadata.py:17` and `reasons/cli.py:13` — both `from importlib.metadata import version`, used purely to read package versions. No `pkgutil`, `find_spec`, `ModuleType`, or `extend_path` is used.

## `__path__` — package search directories

When a module is a package (has an `__init__.py`), Python sets `module.__path__` to the list of directories to search for its submodules. `import reasons.api` does this: it iterates over `reasons.__path__` and loads the first `api.py` it finds. `pkgutil.extend_path` is the usual hook to make one package span multiple directories (namespace packages).

In this codebase, `__path__` is **never modified** — zero matches, and no `pkgutil`/`extend_path`. That means:

1. **Neither package is a namespace package.** Both `reasons/` and `reasons_lib/` contain an `__init__.py` (confirmed in the reads), and each has exactly one directory in its `__path__`.

2. **`reasons.__path__` does not include `reasons_lib`** (and vice versa). They are completely disjoint import roots. If you tried `import reasons.lib` expecting a fallback into `reasons_lib/`, it would not work — that spelling would look for `reasons/lib.py` or `reasons/lib/__init__.py`, which don't exist.

3. **Packaging is explicit, not discovery-based.** `pyproject.toml`'s `[tool.setuptools]` section lists `packages = ["reasons", "reasons_lib"]` explicitly. Setuptools therefore installs both directories at the top of site-packages as ordinary (non-namespace) packages. There is no intent to merge their paths at runtime.

4. **That's why the shim has to be physically copied.** If the author had wanted `import reasons_lib.api` to *be* `reasons.api`, they would have had to manipulate `sys.modules` or extend `reasons.__path__` to cover `reasons_lib/` — and they didn't. Instead every `reasons_lib/*.py` file exists on disk and is maintained independently.

## `from package import *` — the load-bearing import

The semantics of `from X import *` in Python 3:

1. **If `X.__all__` is defined**, import exactly those names (missing → `AttributeError`).
2. **If `X.__all__` is absent**, import every name in `X`'s namespace that does **not** start with `_`. This includes names defined in `X`, names imported into `X` from other modules (e.g., `dataclass` and `field` imported at `reasons/__init__.py:1`), and — for packages specifically — any submodules already bound into the package's namespace. Dunder names (`__name__`, `__path__`, `__builtins__`, etc.) are excluded by the underscore rule.

Applying this to the codebase:

**`reasons/__init__.py` has no `__all__`.** The 58 returned lines contain only `from dataclasses import dataclass, field`, the three dataclass definitions, and docstrings — no `__all__` assignment. `inspect_reasons_package_imports` confirms the only import in the file is `dataclasses`. So:

- `from reasons import *` at `reasons_lib/__init__.py:2` binds exactly: `dataclass`, `field`, `Justification`, `Node`, `Nogood`.
- It does **not** bind `api`, `ask`, `cli`, or any other submodule — because `reasons/__init__.py` never imported those into its namespace.

This has a real consequence: **`reasons_lib` is not a transparent replacement for `reasons` at the package level.** After `import reasons_lib`, `dir(reasons_lib)` will not include `reasons_lib.api`, `reasons_lib.cli`, etc. Users must do `import reasons_lib.api` explicitly. The top-level shim only mirrors the top-level `reasons/__init__.py` namespace.

**Each per-module shim re-exports the corresponding `reasons` module.** `reasons_lib/api.py:2` is `from reasons.api import *`, and so on for `ask`, `cli`, `cluster`, etc. (33 total matches for `from .* import \*`). If the source module — say `reasons/api.py` — also lacks `__all__`, then every non-underscore name in its namespace is re-exported, including any third-party imports it does internally. For example, if `reasons/api.py` contains `import requests`, then `reasons_lib.api.requests` is `requests`, and `from reasons_lib.api import *` would leak `requests`. Pyflakes' `F403` ("star import used") is exactly this warning, which is why every shim carries `# noqa: F401,F403`.

**Private names are not mirrored.** If `reasons/api.py` has `_helper()`, `from reasons.api import *` at `reasons_lib/api.py:2` skips it. Accessing `reasons_lib.api._helper` still works (it's a re-exported attribute), but `from reasons_lib.api import *` won't see it. This is a subtle asymmetry compared to `import reasons.api` followed by attribute access.

## What this pattern actually buys (and costs)

- **Identity is preserved for classes and functions** — because `from X import *` re-binds, `reasons_lib.Justification is reasons.Justification` and `reasons_lib.api.SomeFunc is reasons.api.SomeFunc` hold. No type fragmentation across the two trees.
- **Path/module identity is *not* preserved** — `reasons_lib.api` and `reasons.api` are distinct module objects in `sys.modules`, and their `__path__`s differ. Only the *contents* are shared.
- **The public surface is implicit** — because neither `__init__.py` defines `__all__`, the shim contract is "whatever public names happen to live in the source module's namespace." If `reasons/api.py` starts importing a new dependency, that dependency becomes part of `reasons_lib.api`'s public surface automatically. If a name is renamed in `reasons`, the corresponding shim silently breaks (or, worse, silently loses the name).
- **Zero runtime magic, fully explicit packaging** — `pyproject.toml`'s `[tool.setuptools]` explicitly lists both packages, so nothing depends on `pkgutil`-style discovery or `sys.modules` games. This is the trade-off the authors made.

## What the observations can't tell us

- Whether `reasons/api.py`, `reasons/ask.py`, etc., define `__all__` — the shim files were located but their source modules were not read. Without that, we cannot say whether the shim's public surface is narrow (intentional `__all__`) or leaky (side-effect of star import).
- Why two packages exist at all. `pyproject.toml` ships both, and no deprecation marker is visible, but git history / README / issue tracker would be needed to know whether `reasons_lib` is a stable public alias, a compatibility shim, or legacy.
- Whether tests import `reasons` or `reasons_lib`. The `find_star_imports` search shows source files, not test usage; tests' import paths would tell us which tree is treated as canonical.

## Topics to Explore

- [file] `reasons/api.py` — Check whether it defines `__all__`; that single fact determines whether `from reasons_lib.api import *` re-exports only declared names or leaks every transitively imported dependency.
- [file] `reasons_lib/cli.py` — The smallest per-module shim; confirm whether `from reasons.cli import *` actually brings `main` (referenced in `pyproject.toml`'s `[project.scripts]`) into the shim's namespace, and whether any private helpers in `reasons/cli.py` are silently dropped.
- [file] `reasons/__init__.py` — Re-read once with an eye on whether adding an `__all__` (or `from . import api` lines) would change `from reasons import *` behavior at `reasons_lib/__init__.py:2`.
- [general] `__all__` audit across `reasons/*.py` — A repo-wide search for `__all__` will reveal whether the shim tree is a stable interface or an accidental reflection of each module's current namespace.
- [general] `reasons_lib-deprecation-status` — Whether the shim is intended to be the stable public API (`reasons_lib`) or a temporary alias over `reasons` changes how aggressively `__all__` should be added to both packages.

## Beliefs

- `sys-modules-not-manipulated` — No source file reads or writes `sys.modules`; the import cache is populated only by normal `import`/`from ... import` statements.
- `reasons-lib-is-a-physical-shim-tree` — `reasons_lib/` is a physically separate package of 33 re-export files (e.g., `reasons_lib/api.py:2`), not a `__path__`-extended or `sys.modules`-aliased view of `reasons/`.
- `reasons-init-has-no-all` — `reasons/__init__.py` does not define `__all__` and imports no submodules, so `from reasons import *` at `reasons_lib/__init__.py:2` binds only `dataclass`, `field`, `Justification`, `Node`, `Nogood` — no `api`, `ask`, `cli`, or other submodule names.
- `reasons-lib-shares-class-identity-with-reasons` — Because shims re-bind rather than re-define, `reasons_lib.Justification is reasons.Justification` and `reasons_lib.Node is reasons.Node` hold even though `reasons` and `reasons_lib` are distinct `sys.modules` entries.
- `reasons-lib-star-imports-require-source-modules-to-be-import-safe` — Every `reasons_lib/*.py` shim triggers a full import of the corresponding `reasons.*` module (e.g., `reasons_lib/api.py:2` forces `reasons.api` to execute), so a failure in any `reasons/api.py` initializer propagates up through the shim's `from ... import *` with no wrapping `try/except`.
