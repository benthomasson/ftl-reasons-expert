---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Run exact and broad external code searches for `from reasons_lib.api import`, `reasons_lib.api`, and `from reasons_lib import`, then inspect any non-test downstream hits.

# Understanding This Step: Auditing Consumers of the `reasons_lib` Compat Shim

## Why this step exists

This repository publishes `ftl-reasons` (pyproject.toml `[project]`, v0.59.0) whose import surface was apparently **renamed at some point**: the canonical package is now `reasons`, and `reasons_lib/` survives only as a backwards-compatibility shim (CLAUDE.md:24 calls it an "alias", CLAUDE.md:35 calls it a "backwards-compat shim — re-exports from `reasons/`"). CHANGELOG.md:136 still records the *old* path: "Python API layer (`reasons_lib.api`) returning dicts for CLI and tool-call consumers."

Before refactoring or deleting anything related to that shim, you need to know its blast radius. This step enumerates every way downstream code could depend on it:

| Pattern | What it catches | Result |
|---|---|---|
| `from reasons_lib.api import` | The exact historical consumer style implied by CHANGELOG.md:136 (e.g., `from reasons_lib.api import add_node`) | **0 matches** |
| `reasons_lib.api` (broad) | Superset: `import reasons_lib.api`, `reasons_lib.api.fn(...)`, `importlib.import_module("reasons_lib.api")` | **0 matches** |
| `from reasons_lib import` | Consumers of the shim's package-root re-exports (e.g., `from reasons_lib import Node`) | **0 matches** |

"Exact + broad" is belt-and-braces: exact patterns avoid false positives (comments, partial words), while the broad pattern catches forms exact matching misses (dynamic imports, attribute access). "Downstream hits" means *consuming* code rather than the shim's own definition; "non-test" because production importers constitute a real compatibility contract, while tests poking at internals don't.

## Result: the inspection clause is a no-op

All three searches return empty, so there are **no non-test downstream hits to inspect** — indeed no hits at all, test or otherwise. The complete in-repo inventory of `reasons_lib` references is:

- **CHANGELOG.md:136** — historical note advertising the old `reasons_lib.api` path.
- **CLAUDE.md:24** — describes `reasons/` as "also aliased as reasons_lib for backwards compat."
- **CLAUDE.md:35** — describes `reasons_lib/` as the shim.
- **pyproject.toml `[tool.setuptools]`** (~line 31) — `packages = ["reasons", "reasons_lib"]`, the line that actually ships the shim inside the wheel.

Two scoping details worth noticing:

1. The pyproject reference is *not* in the `docs_mentions_of_reasons_lib` results — that search was scoped to markdown. Likewise, the broad `reasons_lib.api` search returned 0 even though CHANGELOG.md:136 contains that exact substring, so the code searches excluded docs. Each search has a scope; neither alone gives the full picture.
2. The shim never self-matches: `reasons_lib/__init__.py` contains "import reasons" in its docstring but never the string `reasons_lib`.

## What the shim actually provides — and what it doesn't

`reasons_lib/__init__.py` is 3 lines; its sole executable statement is `from reasons import *`. And `reasons/__init__.py` (59 lines, shown in full) defines exactly three public dataclasses — `Justification`, `Node`, `Nogood` — with no `__all__` and **no submodule imports**. Consequences:

- `from reasons_lib import Node, Justification, Nogood` works: the shim's effective compat surface is just the data model.
- `from reasons_lib.api import <anything>` **cannot resolve through this shim**. Nothing binds `reasons.api` into the `reasons_lib` namespace — CLAUDE.md:24's word "aliased" overstates it; a real `sys.modules` alias would make `reasons_lib.api` work, a star-import shim does not. Unless an unobserved `reasons_lib/api.py` exists, `import reasons_lib.api` raises `ModuleNotFoundError` today, meaning CHANGELOG.md:136 describes a layout that no longer holds.
- The real API — `reasons/api.py` (6,704 lines, docstring matching the changelog: "All functions return dicts suitable for JSON serialization") — imports its siblings *relatively* (`from . import Justification`, `from . import pubsub`, `from .metadata import build_meta`, `from .network import Network`, `from .storage import PROPOSALS_SCHEMA, Storage`, lines ~22–26), so it's hardwired to the canonical `reasons` package name.
- Both console entry points (`reasons = "reasons.cli:main"`, `reasons-mcp = "reasons.mcp_server:main"`, `[project.scripts]`) target `reasons.*`, so even the installed CLIs never load the shim.

## Conclusion — and what the observations can't tell you

**In-repo conclusion:** `reasons_lib` has zero consumers; changing or removing it breaks nothing here. The flip side: nothing *exercises* it either — with `testpaths = ["tests"]` and zero hits, the shim's `from reasons import *` line is never executed in CI. If someone later adds an `__all__` to `reasons/__init__.py` that omits the dataclasses, the shim silently stops re-exporting them and no test fails.

**Gaps in the observations:**

1. **Search scope.** The instruction says "external code searches," but everything reported looks repo-internal. The defining consumers of a *backwards-compat* shim live outside the repo — other projects that pip-installed `ftl-reasons`, notebooks, org-wide code search. No evidence any of that was searched.
2. **Bare-import blind spot.** None of the three patterns matches `import reasons_lib` (or `import reasons_lib as rl` + `rl.Node(...)`). The only search that would catch that — a plain `reasons_lib` substring search — was docs-scoped.
3. **No directory listing of `reasons_lib/`.** We've seen `__init__.py` only; whether `reasons_lib/api.py` exists determines whether the `reasons_lib.api` path is dead or merely unused in-repo.

## Topics to Explore

- [general] `external-consumer-audit` — Because every in-repo search is empty, the only possible consumers of the shim live outside this repo; search installed site-packages, sibling repos, and org-wide code search for `reasons_lib` imports before touching it.
- [diff] `reasons_lib/__init__.py` — The git history of this file (and the `reasons_lib/` directory) reveals when the rename happened, whether `reasons_lib/api.py` ever existed, and which old import paths external code might legitimately use.
- [file] `reasons/api.py` — The 6,704-line functional API that CHANGELOG.md:136 describes under its old path; confirm its public function list and whether anything defines its export surface.
- [file] `reasons/__init__.py` — This 59-line file is the single point controlling the shim's compat surface: adding an `__all__` or submodule imports here silently changes what `from reasons_lib import *` re-exports, with no test guarding it.
- [general] `shim-deprecation-plan` — With zero in-repo consumers and zero test coverage, evaluate a deprecation path (e.g., a `DeprecationWarning` on import, then dropping `reasons_lib` from the `packages` list in a future release).

## Beliefs

- `reasons_lib-has-zero-in-repo-consumers` — No file in the repository matches `from reasons_lib.api import`, `reasons_lib.api`, or `from reasons_lib import`; every in-repo `reasons_lib` reference is documentation (CHANGELOG.md:136, CLAUDE.md:24, CLAUDE.md:35) or the `[tool.setuptools] packages` entry in pyproject.toml.
- `reasons_lib-shim-reexports-only-the-data-model` — The shim's sole executable statement (`from reasons import *`) copies only the public names of `reasons/__init__.py` — `Justification`, `Node`, `Nogood` — so nothing from the 6,704-line `reasons/api.py` is reachable through the shim.
- `reasons_lib-api-is-not-reexported` — Neither `reasons_lib/__init__.py` nor `reasons/__init__.py` imports or aliases the `api` submodule, so `import reasons_lib.api` raises ModuleNotFoundError unless an unobserved `reasons_lib/api.py` exists, making CHANGELOG.md:136's advertised path stale for the current layout.
- `console-entrypoints-bypass-the-shim` — Both `[project.scripts]` entry points (`reasons.cli:main` and `reasons.mcp_server:main`) resolve into the canonical `reasons` package, so the installed CLIs never execute `reasons_lib` code.
- `reasons_lib-shim-is-never-executed-in-ci` — No file, tests included, matches any of the three searched import forms, so the shim's star-import has no in-repo execution path and a silent break in its re-exports would go undetected by the test suite.
