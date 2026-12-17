---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Identity vs. duplication, `__name__`/`__spec__` implications, per-submodule registration, and packaging impact under `[tool.setuptools] packages`.

## What is installed vs. what is shimmed

The project defines two top-level import packages in `pyproject.toml`:

```toml
[tool.setuptools]
packages = ["reasons", "reasons_lib"]
```

and two console entry points:

```toml
[project.scripts]
reasons = "reasons.cli:main"
reasons-mcp = "reasons.mcp_server:main"
```

So the real implementation lives under `reasons`. `reasons_lib` is a compatibility/re-export shim:

- `reasons_lib/__init__.py:1` does `from reasons import *`.
- `reasons_lib/cli.py:1` does `from reasons.cli import *`.
- `grep_reasons_lib_references` found **no** internal references to `reasons_lib` anywhere, including tests. It appears to exist only as an external alias surface.

There is no dynamic import-alias machinery visible: `grep_identity_spec_registration` did not find `sys.modules`, `ModuleSpec`, or `__spec__` manipulation. The only relevant `__name__` uses are logging and a `__main__` guard:

- `reasons/api.py:29`: `logger = logging.getLogger(__name__)`
- `reasons/pubsub.py:16`: `logger = logging.getLogger(__name__)`
- `reasons/mcp_server.py:598`: `if __name__ == "__main__":`
- `reasons/llm.py:241` uses `type(exc).__name__`, which is unrelated to module identity.

## Identity vs. duplication

The key distinction is **object identity vs. module identity**.

`from reasons import *` in `reasons_lib/__init__.py` does not copy class code. It copies bindings:

| Expression | Likely result |
|---|---|
| `reasons_lib.Node is reasons.Node` | `True` |
| `reasons_lib.Justification is reasons.Justification` | `True` |
| `reasons_lib.Nogood is reasons.Nogood` | `True` |
| `reasons_lib is reasons` | `False` |

Similarly, `reasons_lib/cli.py` copies bindings from `reasons.cli`:

| Expression | Likely result |
|---|---|
| `reasons_lib.cli.cmd_add is reasons.cli.cmd_add` | `True` |
| `reasons_lib.cli is reasons.cli` | `False` |
| `reasons_lib.cli.__name__` | `"reasons_lib.cli"` |
| `reasons.cli.__name__` | `"reasons.cli"` |
| `reasons_lib.cli.cmd_add.__module__` | `"reasons.cli"` |

So functions/classes are shared objects, but the alias module is a distinct module object with its own module namespace. Mutating `reasons_lib.cli.some_name = ...` does not change `reasons.cli.some_name`, because `reasons_lib.cli` has its own `__dict__`. However, imported functions still execute with `reasons.cli` as their globals, so inside `cmd_add` the global lookup sees `reasons.cli.api`, not `reasons_lib.cli.api`.

`reasons_lib/__init__.py` is especially thin because `reasons/__init__.py` only imports dataclasses and `dataclass`/`field`. Since `reasons/__init__.py` has no `__all__` in the observed content, `from reasons import *` exports public names present there: `dataclass`, `field`, `Justification`, `Node`, and `Nogood`. It does **not** automatically expose `reasons.api`, `reasons.cli`, etc.

There is an order-dependence caveat: if some code imports `reasons.api` before `reasons_lib`, then Python may set an `api` attribute on the `reasons` package object, and `from reasons import *` could leak that attribute into `reasons_lib`. That is not a reliable public contract. The current shim does not explicitly declare its exports.

## `__name__` and `__spec__` implications

Because `reasons_lib/cli.py` is a real file loaded as `reasons_lib.cli`, it has its own:

- `reasons_lib.cli.__name__ == "reasons_lib.cli"`
- `reasons_lib.cli.__spec__.name == "reasons_lib.cli"`
- `reasons_lib.cli.__package__ == "reasons_lib"`

But the functions imported from `reasons.cli` keep the identity of their defining module:

- `cmd_add.__module__ == "reasons.cli"`
- `cmd_add.__globals__` is the `reasons.cli` module dict
- any module-level `__name__` lookup inside `reasons.cli` sees `"reasons.cli"`

This matters for:

1. **Logging**  
   `reasons/api.py:29` creates its logger as `logging.getLogger(__name__)` when `reasons.api` is imported. That logger is named `"reasons.api"`, not `"reasons_lib.api"`. The same applies to `reasons/pubsub.py:16`. Importing through a shim does not rename the logger.

2. **Pickling / introspection**  
   `Node`, `Justification`, and `Nogood` are defined in `reasons/__init__.py`. Their `__module__` is `"reasons"`. A pickled `reasons_lib.Node` instance still refers to `reasons.Node`, not `reasons_lib.Node`. If code expects `reasons_lib.Node.__module__ == "reasons_lib"`, it will be false.

3. **`python -m` and `__main__` guards**  
   `reasons/mcp_server.py:598` only runs its `main()` path when the module is executed as `__main__`. Importing it as `reasons.mcp_server` from the console entry point does not trigger that guard directly; the entry point calls `main`. A hypothetical `reasons_lib/mcp_server.py` shim would only import `reasons.mcp_server`; it would not trigger the original module’s `if __name__ == "__main__"` block. The existing `reasons_lib/cli.py` similarly has no `if __name__ == "__main__"` guard.

If you instead used `sys.modules["reasons_lib.api"] = importlib.import_module("reasons.api")`, the alias key would resolve, but the module object would still have `__name__ == "reasons.api"` and `__spec__.name == "reasons.api"`. That can confuse `importlib.reload`, introspection, and tooling. The current file-per-shim approach avoids that specific `__spec__` mismatch for the alias module itself, but re-exported functions/classes still point back to `reasons.*`.

## Per-submodule registration

The import system registers modules by fully qualified name in `sys.modules`. `from reasons import *` only copies attributes into `reasons_lib`’s namespace; it does **not** register `sys.modules["reasons_lib.api"]`.

Current state:

- `reasons_lib` exists because `reasons_lib/__init__.py` exists.
- `reasons_lib.cli` exists because `reasons_lib/cli.py` exists.
- `reasons_lib.api`, `reasons_lib.pg`, `reasons_lib.mcp_server`, etc. do **not** exist as modules in the observed tree.
- `import reasons_lib.api` would therefore fail with `ModuleNotFoundError`, even though `reasons_lib.cli` can expose an `api` attribute indirectly through `reasons.cli`.

Important nuance: `reasons_lib.cli.api` can exist as an attribute because `reasons/cli.py` imports `from . import api`, and the star import copies the `api` binding. But that is attribute access:

```python
import reasons_lib.cli
reasons_lib.cli.api       # may work
import reasons_lib.api    # still fails; not a registered submodule
```

To make `reasons_lib.api` importable, you need either:

1. A real shim file: `reasons_lib/api.py` containing something like `from reasons.api import *`, or
2. Explicit registration in `reasons_lib/__init__.py`:

```python
import sys
import importlib

sys.modules[__name__ + ".api"] = importlib.import_module("reasons.api")
```

Option 1 creates a distinct alias module whose `__name__` is `"reasons_lib.api"`. Option 2 makes `reasons_lib.api` resolve to the exact same module object as `reasons.api`, whose `__name__` remains `"reasons.api"`. The current code uses neither for `api`; it only uses option 1 for `cli`.

## Packaging impact under `[tool.setuptools] packages`

`[tool.setuptools] packages = ["reasons", "reasons_lib"]` explicitly includes both top-level packages. With explicit `packages`, setuptools does not auto-discover arbitrary packages.

Consequences:

- Direct modules inside listed packages are included. So `reasons/cli.py`, `reasons/api.py`, `reasons/mcp_server.py`, and `reasons_lib/cli.py` ship because `reasons` and `reasons_lib` are listed.
- Subpackages are not automatically included unless they are also listed or package discovery is enabled. The observations do not show the full directory tree, so we cannot verify whether `reasons` contains any subpackages that would be omitted.
- Adding a new module like `reasons_lib/api.py` does **not** require a `pyproject.toml` change, because `reasons_lib` is already listed as a package and direct `.py` modules under it are included.
- Adding a new subpackage like `reasons_lib/api/__init__.py` would require adding `"reasons_lib.api"` to `packages`, or switching to a `find` directive.
- The console scripts target `reasons.cli:main` and `reasons.mcp_server:main`, not `reasons_lib`. So `reasons_lib` is not required for the installed CLI commands. It is a compatibility import surface.
- If `reasons_lib` were removed from the `packages` list, the source files could remain in the repo but would not be included in the wheel, so `import reasons_lib` would fail in an installed environment.

The observations are insufficient to confirm the complete package tree, any `__all__` definitions later in `reasons/cli.py`, or whether tests exercise `reasons_lib`. The grep result suggests `reasons_lib` is currently untested by the visible test suite.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — Confirms the top-level star-import shim and the exact names it leaks from `reasons`.
- [file] `reasons_lib/cli.py` — Shows the only explicit submodule shim and why `reasons_lib.cli` exists while `reasons_lib.api` does not.
- [general] `setuptools-package-discovery` — Compare the explicit `packages = ["reasons", "reasons_lib"]` list against `find` to understand subpackage inclusion.
- [function] `reasons/cli.py:main` — Verify how the console entry point is wired and whether a `reasons_lib` alias entry point would behave identically.
- [general] `importlib-sys-modules-aliasing` — Explore true alias registration via `sys.modules` and the `__name__`/`__spec__` mismatches it can introduce.

## Beliefs

- `reasons-lib-is-a-star-import-shim` — `reasons_lib/__init__.py` and `reasons_lib/cli.py` re-export names from `reasons` rather than defining independent implementations.
- `reasons-lib-does-not-register-submodules` — No `sys.modules`, `ModuleSpec`, or `__spec__` aliasing exists; only `reasons_lib.cli` has a real alias module file.
- `entry-points-target-reasons-only` — The `[project.scripts]` entries point to `reasons.cli:main` and `reasons.mcp_server:main`, not to `reasons_lib`.
- `star-imports-preserve-object-identity` — `reasons_lib.Node` and `reasons_lib.cli.cmd_add` are the same objects as their `reasons` counterparts, while the containing module objects remain distinct.
- `explicit-packages-list-includes-direct-modules` — Under `[tool.setuptools] packages = ["reasons", "reasons_lib"]`, direct modules like `reasons/cli.py` and `reasons_lib/cli.py` ship, but unlisted subpackages would not.
