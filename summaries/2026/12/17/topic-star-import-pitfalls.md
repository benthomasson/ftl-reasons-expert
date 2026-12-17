---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Why F403 exists, how star imports defeat static analysis, and how `__all__` mitigates (but does not eliminate) the risk.

# Why F403 exists, and what it is telling you

F403 is a Pyflakes/Flake8 diagnostic for `from module import *`. The usual message is:

> `'from module import *' used; unable to detect undefined names`

It exists because static analyzers do not execute imports. For a star import, the set of bound names is determined at runtime by the imported module’s `__all__`, or—if there is no `__all__`—by every non-underscore name in that module’s namespace. A linter cannot reliably know that set without importing and executing the module, dealing with conditional imports, dynamic `__all__`, cycles, side effects, etc. Rather than silently pretending it understands the import, it emits F403 and marks the analysis hole.

In this repo, the star imports are deliberately suppressed. For example:

```python
# reasons_lib/api.py, line 2
from reasons.api import *  # noqa: F401,F403
```

and similarly in `reasons_lib/__init__.py:2`, `reasons_lib/ask.py:2`, `reasons_lib/build_wiki.py:2`, and the rest of the `reasons_lib/*` shims. The scan reports `find_star_imports.total_count = 33`, while `find_all_declarations.total_count = 0`: there are many star imports, but no `__all__` declarations anywhere.

The `F401` suppression is there because the shim is not using the imported names locally; it is re-exporting them. The `F403` suppression is there because the mechanism is a star import. The `# noqa` makes CI green, but it does not make the import statically analyzable.

# How star imports defeat static analysis

Star imports break or weaken several kinds of static reasoning:

- **Name resolution is opaque.** For `reasons_lib/api.py:2`, a tool cannot know which names `reasons.lua`—sorry, `reasons.api`—actually exposes unless it can resolve the source module and its export rules. Since `reasons/api.py` has no `__all__`, the runtime export set is “all public names in the module namespace,” including imported modules and symbols.
- **Dependency edges become coarse.** Tools can see that `reasons_lib/api.py` depends on `reasons.api`, but not which names it re-exports. That weakens go-to-definition, rename support, dead-code detection, import sorting, layering checks, and API-surface analysis.
- **Undefined-name detection is disabled at the boundary.** If code inside a module uses a name that may have come from `import *`, linters emit F405 (“may be undefined, or defined from star imports”). In these shims there is no local use, so F405 is not observed, but the structural blindness remains.
- **Runtime namespace pollution is real, not theoretical.** Because `reasons/__init__.py` has no `__all__` and imports `dataclass` and `field` at line 3, `from reasons import *` in `reasons_lib/__init__.py:2` will re-export `dataclass` and `field` alongside `Justification`, `Node`, and `Nogood`. Similarly, `reasons/api.py` imports public names such as `json`, `logging`, `os`, `re`, `sqlite3`, `sys`, `Path`, `Storage`, and `DEFAULT_DB` near the top of the module; without `__all__`, `from reasons.api import *` in `reasons_lib/api.py:2` exposes those too.
- **The compatibility shim’s API can grow accidentally.** If someone adds a new public function to `reasons.api`, it automatically becomes part of `reasons_lib.api` through line 2. There is no explicit export contract, so the backwards-compatibility layer is not actually pinned to a stable surface.

A useful nuance: the scan shows the star imports are confined to `reasons_lib` shims. The core `reasons` package itself does not appear to use star imports, so the static-analysis damage is mostly at the compatibility boundary. That limits the blast radius, but it does not eliminate it for consumers of `reasons_lib`.

# How `__all__` mitigates, but does not eliminate, the risk

`__all__` would help by making the export set explicit. For example, `reasons/__init__.py` could declare:

```python
__all__ = ["Justification", "Node", "Nogood"]
```

That would prevent `dataclass` and `field` from leaking through `reasons_lib/__init__.py:2`. Likewise, `reasons/api.py` could declare a literal `__all__` containing only the intended public API functions and classes, which would make `from reasons.api import *` much narrower and give type checkers/IDEs a declarative list to inspect.

But `__all__` is not a complete fix:

- The star-import line still exists. `from reasons.api import *` at `reasons_lib/api.py:2` is still a star import, and F403 may still fire; `__all__` does not by itself restore explicit name-level dependency edges.
- `__all__` can drift. If it lists a missing name, the star import can fail at runtime; if it omits a public name, users break. It needs tests or lint enforcement.
- Dynamic `__all__` defeats static tools. A literal list is analyzable; a computed list may not be.
- Consumers can still write `from reasons_lib.api import *`. `__all__` narrows what they receive, but their own star import remains opaque to static analysis.
- This repo currently has no `__all__` at all, and the observed `pyproject.toml` contains no Ruff/Flake8 configuration enforcing export lists or banning star imports. The only guard is the inline `# noqa: F401,F403` on each shim.

The stronger fix is usually explicit re-exports in the shim:

```python
from reasons.api import init_db, clear_network_cache  # etc.
__all__ = ["init_db", "clear_network_cache"]
```

That makes the compatibility layer explicit, keeps the public surface intentional, and gives static tools real names to work with. `__all__` is a useful mitigation when a star import must remain, but it is not a substitute for explicit imports at the boundary.

The observations do not show external consumers of `reasons_lib` or whether the project runs a linter in CI beyond the inline suppressions; those details would determine the full blast radius.

## Topics to Explore

- [file] `reasons/api.py` — Inspect the top-level imports and public functions to see what `from reasons.api import *` actually re-exports absent `__all__`.
- [file] `reasons_lib/__init__.py` — Verify that `from reasons import *` re-exports `dataclass` and `field` because `reasons/__init__.py` has no `__all__`.
- [general] `ruff-F403-F401-F405-config` — Check whether the repo can enforce explicit re-exports, ban star imports, or detect F405 at the shim boundary.
- [function] `reasons/api.py:init_db` — Trace a real public API function that the `reasons_lib/api.py` shim exposes through a star import.
- [file] `pyproject.toml` — Confirm there is currently no lint configuration enforcing `__all__` or restricting star imports.

## Beliefs

- `reasons-lib-shims-use-star-imports` — Every listed `reasons_lib/*.py` shim contains a line-2 star import with `# noqa: F401,F403`.
- `no-module-declares-all` — A repository scan for `__all__` found zero declarations, so star imports export every non-underscore module-level name.
- `reasons-init-exports-dataclass-and-field` — Because `reasons/__init__.py` has no `__all__` and imports `dataclass` and `field` at line 3, `from reasons import *` re-exports those names.
- `reasons-lib-api-re-exports-imported-modules` — `reasons_lib/api.py` line 2 star-imports `reasons.api`, whose top-level imports include public names such as `json`, `logging`, `os`, `sqlite3`, and `Storage`.
- `F403-suppression-does-not-restore-static-analysis` — The inline `noqa` suppresses the linter signal but does not make star-imported names statically resolvable.
