---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: The normative PEP text, especially §"Rationale for Relative Imports" and §"Relative Imports and `__name__`", which explains why the leading-dot form was chosen over the alternatives (e.g. `from .foo import bar` vs an `import .foo` spelling)

# Relative Imports: PEP 328 in This Repo (and What's Missing)

## Up front: the normative text is **not** in the observations

The gathered observations do **not** contain PEP 328 itself. The search pattern `PEP ?328|relative import|Rationale for Relative Imports` returned **0 matches**, and the only `__name__`/`__package__` hits are incidental (`reasons/llm.py:241`, `reasons/mcp_server.py:598`, `reasons/pubsub.py:16`, `reasons/api.py:29`). There is no `__package__` usage at all.

So the answer below separates two things:

1. **What the PEP 328 spec says** (paraphrased from the normative document — *not* quotable from these observations).
2. **What this codebase actually demonstrates**, with file/line evidence.

If you want the *normative* wording, the observations are insufficient — you need to pull the PEP 328 text (and PEP 366, which extends it) from python.org.

## The PEP 328 position, paraphrased

PEP 328 ("Imports: Multi-Line and Absolute/Relative") makes three resolutions that this repo lives under:

- **Absolute imports are the default** in Python 3. `import foo` always means a top-level module, never a sibling of the current package. (In Python 2 this was only opt-in via `from __future__ import absolute_import`.)
- **Relative imports are expressed with leading dots in a `from` clause.** One dot = current package; two dots = parent; etc. The valid spellings are `from . import name` and `from .module import name` / `from ..module import name`.
- **`import .foo` is not a valid spelling.** The grammar for `import` expects a dotted *absolute* module name; the leading-dot form only exists on the `from` side, where the imported module is written relative to the package and the bound names are explicit.

### Why leading dots instead of `import .foo`

From the spec's rationale (paraphrased):

- **Unambiguity.** Module names cannot begin with a dot, so a leading dot can never collide with an absolute module name. `from .foo import bar` is syntactically distinguishable from every absolute import.
- **Locality of intent.** With `from .foo import bar`, the *reader* sees at the point of use that this resolves inside the current package — no need to reconstruct the package path from `__name__`.
- **Portability.** A package that imports siblings via `.` is relocatable: rename or move the package and the imports still work. Absolute sibling imports hard-code the package name.
- **The `from` clause carries the "which name is bound" decision.** `from . import api` (bind the submodule), `from . import Node` (bind a package attribute), and `from .llm import invoke_model` (bind an attribute of a sibling module) are all distinct, explicit forms. `import .foo` would need its own binding rules and a separate grammar branch — hence it was not adopted.

### What §"Relative Imports and `__name__`" establishes

Paraphrased: relative resolution is layered on the module's identity. For a module `foo.bar.baz`, `__name__` is `"foo.bar.baz"` and the containing package is `"foo.bar"`; relative imports resolve against that package. The special case `__name__ == "__main__"` breaks this — the runner is no longer a named package member, so relative imports have no package to resolve against. PEP 366 later added `__package__` to let such a module declare its package explicitly. (Note: this repo uses `__name__` but never `__package__`, so it is entirely on the "normal module" side of that machinery.)

## How this repo sits on top of those rules

The repo is a **pure Python 3.10+ package tree** (`pyproject.toml`: `requires-python = ">=3.10"`), so PEP 328's Python-3 defaults are simply the environment — no `__future__` import is needed or present.

**147 relative-import matches** across `reasons/`, all in the two legal `from .` spellings:

- **Bind a package attribute:** `reasons/network.py:14` — `from . import Node, Justification, Nogood`; `reasons/import_beliefs.py:17` — `from . import Justification, Node, Nogood`; `reasons/import_agent.py:22` — `from . import Justification, Nogood`. These resolve names exposed by the `reasons` package namespace itself.
- **Bind a submodule:** `reasons/ask.py:14` — `from . import api`; `reasons/derive.py:18` — `from . import api`; `reasons/repair.py:303/370/513` — `from . import api`. Here `api` is a sibling module, imported as a module object.
- **Bind an attribute of a sibling module:** `reasons/ask.py:15` — `from .llm import invoke_model`; `reasons/compact.py:10` — `from .network import Network`; `reasons/export_card.py:3-4` — `from .metadata import build_meta` / `from .network import Network`; and dozens more.

There is **no `import .foo` anywhere** — consistent with the grammar.

Package structure reinforces the PEP example set:

- `reasons/__init__.py` only imports `dataclass, field` from `dataclasses` — but sibling modules do `from . import Node, Justification, Nogood` (`reasons/network.py:14`, `reasons/import_beliefs.py:17`), which means those names are defined/bound at package level in `__init__.py` (not shown in the truncated observation, which lists only `from` imports, not top-level `class`/`=` assignments).
- `reasons_lib/__init__.py` does `from reasons import *`, a re-export shim — the `reasons_lib` package is a facade over `reasons`.

### The `__name__` section, as it shows up here

`reasons/mcp_server.py:598` — `if __name__ == "__main__":` — is exactly the boundary the `__name__` section warns about. The module is registered as a console script in `pyproject.toml` (`reasons-mcp = "reasons.mcp_server:main"`), so when launched via the entry point it is **imported**, `__name__ == "reasons.mcp_server"`, and relative imports work. When launched as `python -m reasons.mcp_server`, `__name__ == "__main__"` and the guard fires — modules reached that way are *not* in a resolvable package for relative imports unless `__package__` is set (PEP 366), which this repo does **not** do.

## What's missing from the observations

- The **actual PEP 328 text** — no file, excerpt, or quote is available to cite the normative sentences.
- Any **`__package__` assignment** or `-m`-aware bootstrap logic that PEP 366 describes.
- **Tests** that pin down relative-import behavior or import failures — none surfaced.
- The **full contents of `reasons/__init__.py`** — the observation only shows its `dataclasses` import, not the `Node`/`Justification`/`Nogood` bindings that `from . import …` depends on.

## Topics to Explore

- [file] `reasons/__init__.py` — Need the full file to see how `Node`, `Justification`, and `Nogood` are bound so sibling modules can do `from . import Node` at `reasons/network.py:14`.
- [function] `reasons/mcp_server.py:main` — The `__name__ == "__main__"` entry point that interacts with PEP 328/366 relative-import semantics.
- [file] `pyproject.toml` — `requires-python = ">=3.10"` and the `[project.scripts]` entry points that determine how modules are launched and therefore what `__name__` they see.
- [general] `pep328-normative-text` — Fetch PEP 328 (and PEP 366) from python.org to read the exact language in §"Rationale for Relative Imports" and §"Relative Imports and `__name__`".
- [general] `import-relocatability` — Confirm the codebase-wide payoff: every internal import uses `from .` so the package can be renamed/moved without editing import lines.

## Beliefs

- `relative-imports-use-from-dot-form-only` — All 147 relative-import matches in `reasons/` use `from .` or `from .<module> import`, and none use the invalid `import .foo` spelling.
- `reasons-package-exposes-core-types` — Sibling modules (`reasons/network.py:14`, `reasons/import_beliefs.py:17`, `reasons/import_agent.py:22`) resolve `Node`, `Justification`, and `Nogood` via `from . import …`, so those names must be bound in the `reasons` package namespace.
- `reasons-lib-replaces-reasons` — `reasons_lib/__init__.py` re-exports everything from `reasons` via `from reasons import *`, making it a facade/substitute for the `reasons` package.
- `python-3-10-default-absolute-imports` — `requires-python = ">=3.10"` in `pyproject.toml` guarantees PEP 328's absolute-import default applies with no `__future__` shim.
- `pep328-text-is-absent-from-repo` — A repo-wide search for `PEP ?328`, `relative import`, or `Rationale for Relative Imports` returns zero matches.
- `mcp-server-uses-dunder-name-guard` — `reasons/mcp_server.py:598` gates execution on `__name__ == "__main__"`, the case in which PEP 328 relative resolution would fail without a `__package__` (PEP 366).
