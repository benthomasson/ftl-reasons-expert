---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: How to write any future search tool so it checks both the PyPI distribution name `ftl-reasons` and the import name `reasons` without double-counting the TMS `dependents` symbols

# Designing a Future Search Tool for `ftl-reasons` / `reasons` / `dependents`

## 1. Understand the entity graph first

The repo conflates three distinct names and one TMS concept:

| Layer | Name | Where it lives |
|---|---|---|
| PyPI distribution | `ftl-reasons` | `pyproject.toml:7` (`name = "ftl-reasons"`) |
| Import package | `reasons` | `pyproject.toml` `[tool.setuptools] packages` and `[project.scripts] reasons = "reasons.cli:main"` |
| Backward-compat shim | `reasons_lib` | `reasons_lib/__init__.py:1-2` → `from reasons import *`; likewise `reasons_lib/api.py:2`, `reasons_lib/ask.py:2`, etc. |
| TMS domain concept | `dependents` | Described in `reasons/mcp_server.py` docstrings for `show()` ("...justifications, and dependents") and `retract()` ("cascading OUT to all dependents") |

A future search tool that naively greps for `ftl-reasons` **and** `reasons` will produce at least three kinds of false inflation:

1. **Alias inflation** — `ftl-reasons` and `reasons` point to the same project; a build file referencing both counts the same logical dependency twice.
2. **Shim inflation** — every `reasons_lib/*.py` file re-exports `reasons`, so a search for `reasons` hits the real module *and* every shim line that points at it (see `reasons/mcp_server.py:23` vs `reasons_lib/api.py:2`, `reasons_lib/ask.py:2`, …).
3. **Pathological noise** — `find_distribution_name_ftl_reasons` returned **148** hits, essentially all of them under `.git/` (`config`, `logs/HEAD`, `FETCH_HEAD`, etc.). None are semantic references to the package.

For `dependents`, the mismatch is even more telling: `find_dependents_usage_in_reasons` returned **0 matches**, yet `reasons/mcp_server.py` contains multiple docstring occurrences of `dependents` (in `show()`, `retract()`, `assert_belief()`). That discrepancy is the exact symptom the future tool must be designed around — either the current search excluded docstrings, or scoped the wrong directory.

## 2. Core design rules

### Rule 1 — Establish a canonical identity table
Resolve every alias to a single canonical key before counting:

```python
CANONICAL_PACKAGE = {
    "ftl-reasons": "reasons",     # PyPI distribution
    "reasons":     "reasons",     # import package
    "reasons_lib": "reasons",     # backcompat shim (reasons_lib/__init__.py:2)
}
```

For the TMS concept, resolve to a *graph relation*, not a string:

```python
TMS_SYMBOL = {
    "dependents": ("tms", "dependents-of"),
}
```

The rule is: **identity = the canonical symbol, not the matched token.**

### Rule 2 — Report one logical entity per canonical key + location
Instead of emitting one row per matched alias, emit one row per `(canonical_symbol, file, scope, symbol_id)` and list matched aliases as metadata:

```python
{
    "canonical": "reasons",
    "matched_aliases": ["ftl-reasons", "reasons"],
    "file": "pyproject.toml",
    "line": 7,
    "kind": "metadata",
}
```

This prevents `pyproject.toml` from being counted once for `ftl-reasons` (line 7) and again for `reasons` (`[project.scripts]`, `[tool.setuptools] packages`) as if they were separate dependencies.

### Rule 3 — Distinguish scope (code vs docstring vs runtime payload)
`dependents` appears in at least three shapes in `reasons/mcp_server.py`:
- as English prose inside `show()` / `retract()` docstrings,
- as a conceptual field inside `api.show_node()`'s return value,
- (likely) as an internal list in the TMS retraction cascade consumed by `retract()`.

Tag each hit with a `kind`:

```python
SCHEMA = {
    "code:name",        # Name node with id="dependents"
    "code:attr",        # Attribute .dependents
    "docstring",        # prose mention
    "config",           # pyproject.toml, requirements.txt
    "json-payload",     # field in serialized output
}
```

Only sum across `kind` buckets when the user asks for it. Otherwise a docstring and a runtime field get double-counted.

### Rule 4 — Prefer AST/semantic parsing over regex
Regex cannot distinguish "dependents" as an English word from the TMS field. Walk `ast.Name`, `ast.Attribute`, and `ast.Subscript` nodes directly:

```python
import ast, pathlib

def scan_package_refs(root: pathlib.Path):
    for path in root.rglob("*.py"):
        tree = ast.parse(path.read_text(), filename=str(path))
        for node in ast.walk(tree):
            if isinstance(node, ast.Import):
                for alias in node.names:
                    if alias.name.split(".")[0] in CANONICAL_PACKAGE:
                        yield (canonical(alias.name), path, node.lineno, "code:import")
            elif isinstance(node, ast.ImportFrom):
                if node.module and node.module.split(".")[0] in CANONICAL_PACKAGE:
                    yield (canonical(node.module), path, node.lineno, "code:import")
```

This automatically:
- dedups `from reasons import api` (`reasons/mcp_server.py:23`) with `from reasons.api import _STOP_WORDS` (`reasons/pg.py:943`) into a single "reasons imported" fact,
- flags every `reasons_lib/*.py` shim as *the shim file*, not as a new dependency,
- lets you collapse every `dependents` symbol (field, attribute, docstring keyword) into the same `tms.dependents-of` relation.

### Rule 5 — Canonicalize the location *before* counting
Normalize file paths (drop `.git/`, `.venv/`, `__pycache__/`, resolve symlinks) and line ranges. Without this, the 148 hits in `.git/FETCH_HEAD`, `.git/logs/refs/heads/main`, etc. will dwarf everything else. A single "ignore VCS meta" filter reduces the false-positive rate of `ftl-reasons` search from 148 → near 1.

### Rule 6 — Count logical entities, not occurrences
Final scoring should aggregate to the canonical key:

```python
logical_hits = {
    "reasons":   {"config": 1, "imports": 2},   # pyproject.toml, pg.py:943, pg.py:1324 (mcp_server.py:23 is inside the pkg, so exclude if self-referencing)
    "dependents": {"docstring": 3, "code": 0},   # show(), retract(), assert_belief()
}
```

A search tool that reports `ftl-reasons: 148` and `reasons: 141` is useless. A tool that reports `reasons: 1 distribution, 2 external imports` is correct.

## 3. Worked example against the observations

- `pyproject.toml:7` `name = "ftl-reasons"` → canonical `reasons`, kind=`config`, matched `["ftl-reasons"]`.
- `reasons/mcp_server.py:23` `from reasons import api` → canonical `reasons`, kind=`code:import`, self-reference (excluded if scope is "external usage").
- `reasons_lib/api.py:2` `from reasons.api import *` → canonical `reasons`, kind=`compat-shim`, matched `["reasons"]`, tagged `is_shim=True` so it doesn't inflate import counts.
- `reasons/mcp_server.py:show()` docstring → canonical `dependents`, kind=`docstring`, symbol_id=`show.dependents`.
- `reasons/mcp_server.py:retract()` docstring → canonical `dependents`, kind=`docstring`, symbol_id=`retract.dependents`.

Notice that the `dependents` symbol now yields **2 distinct docstring anchors**, not 2 *unrelated* hits — the symbol identity is the same, only the call site differs. A report like `dependents: referenced in show, retract, assert_belief` is exactly what you want.

## 4. What's missing from the observations

A fully rigorous design needs some pieces we cannot see here:

- **The actual `dependents` field construction** — likely in `reasons/api.py` (`show_node`) or `reasons/pg.py`, but neither appears in the observations. Without it, the AST walker can only tag docstrings, not the internal TMS list.
- **`reasons.api.search` return shape** — `reasons/pg.py:736` is in the observations but its body is not; we don't know whether it returns dicts, dataclasses, or strings.
- **Whether an existing search infra exists** — `reasons/ask.py:219` `search_source_chunks` and `reasons/pg.py:736` `search` are two different search backends today, and neither is an alias-aware symbol index.
- **Whether `.git/` exclusion is already configured** — the `.gitignore` and any ripgrep/ignore config are not shown, so we can't say the noise is already dealt with.
- **The `dependents` mismatch source** — we cannot tell whether the 0-match result came from scope, regex, or a bug; the future tool needs an explicit `include_docstrings=True/False` knob to prevent the same silent failure.

## Topics to Explore

- [file] `reasons/api.py` — Confirm where `show_node` builds and returns the `dependents` list; that's the canonical TMS entity the search tool needs to index.
- [function] `reasons/pg.py:search` — Core belief search; compare its result shape against the future tool's canonical view.
- [function] `reasons/ask.py:search_source_chunks` — Existing scoped search (FTS over `sources.db`); a useful precedent for scoped, non-aliased search and for how `reasons` itself already separates "search" concerns.
- [file] `reasons_lib/__init__.py` — The shim pattern that creates alias inflation; every future scan should classify these files as `is_shim=True`.
- [general] `package-alias-registry` — A hypothetical `PACKAGE_MANIFEST` used by tooling to map `ftl-reasons ↔ reasons ↔ reasons_lib` in one place, replacing `pyproject.toml:7` + `[tool.setuptools]` + the shim tree with a single source of truth.

## Beliefs

- `ftl-reasons-is-distribution-name` — `pyproject.toml:7` sets `[project].name = "ftl-reasons"`, which is the PyPI distribution name and is not importable.
- `reasons-is-import-name` — `pyproject.toml` `[tool.setuptools] packages = ["reasons", "reasons_lib"]` and `[project.scripts] reasons = "reasons.cli:main"` establish `reasons` as the importable package and console entry point.
- `reasons-lib-shims-reasons` — `reasons_lib/__init__.py:2` (`from reasons import *`) and each `reasons_lib/<module>.py` forward-import make `reasons_lib` a pure compatibility shim, so counting both `reasons_lib` and `reasons` occurrences double-counts the same symbols.
- `dependents-is-tms-graph-property` — `reasons/mcp_server.py` exposes `dependents` in the `show()` docstring and describes the cascade in `retract()` and `assert_belief()`, identifying it as a TMS graph relation (the set of beliefs whose justifications reference a node), not a generic English word.
- `search-tool-dedup-requires-canonical-symbol-key` — Any future search tool must key results by `(canonical_symbol, file, scope, symbol_id)` rather than by matched literal, otherwise `ftl-reasons`/`reasons`/`reasons_lib` and docstring/code mentions of `dependents` will each inflate the count independently.
