---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Understand how Python encodes relative imports through `ImportFrom.level` and why `module` alone is insufficient.

## What the observations actually contain

Every targeted grep returned **zero matches**:

| Pattern | Result |
|---|---|
| `ImportFrom` | 0 |
| `node\.module` / `\.module` | 0 |
| `relative import` / `relative_import` | 0 |
| `import ast` / `ast\.` | 0 |
| `\.level` / `level` | 0 |

The two files that were read — `reasons/import_agent.py` (600 lines, lines 1–300 returned) and `reasons/import_beliefs.py` (301 lines, lines 1–300 returned) — do not use Python's `ast` module at all. Their "import" concept is about **belief files** (markdown/JSON), not Python module import statements.

So the code path the question is about **is not in these observations**. I'll explain the concept from CPython's `ast` semantics and then tie it to the relative imports that *do* appear in the observed files.

## How Python encodes relative imports

`ast.ImportFrom` has three fields:

- `level: int` — number of leading dots (`0` = absolute).
- `module: str | None` — the dotted name **after** the dots; `None` when nothing follows.
- `names: list[ast.alias]` — the bound names.

Encoding table:

| Source statement | `level` | `module` |
|---|---|---|
| `from foo import bar` | `0` | `'foo'` |
| `from . import bar` | `1` | `None` |
| `from .foo import bar` | `1` | `'foo'` |
| `from .. import bar` | `2` | `None` |
| `from ..foo.bar import baz` | `2` | `'foo.bar'` |

## Why `module` alone is insufficient

1. **Absolute vs. relative collide on `module`.** `from foo import bar` and `from .foo import bar` both yield `module == 'foo'`. The *only* field that distinguishes them is `level` (`0` vs `1`). Drop `level` and you cannot tell whether `foo` is resolved from `sys.path` or from inside the current package.

2. **Bare relative imports have no module name at all.** `from . import x`, `from .. import x`, and `from ... import x` all produce `module is None`. Only `level` (`1`, `2`, `3`) tells them apart — and the actual submodule bound is driven by `names`, not `module`.

3. **Resolution needs the importer's `__package__`.** CPython resolves through `importlib._bootstrap._resolve_name(name, package, level)`:

   ```python
   if level > 0:
       bits = package.rsplit('.', level - 1)
       base = bits[0]                      # walk up (level - 1) packages
       return f"{base}.{module}" if module else base
   return module                            # absolute
   ```

   `(module, level)` is only half the answer: `level` says *how many packages to walk up*, `__package__` says *where you start*. Two modules importing `from .foo import bar` from `pkg.a` and `pkg.b` target different absolute modules (`pkg.a.foo` vs `pkg.b.foo`).

4. **The target may live in `names`, not `module`.** For `from . import foo`, `module` is `None` and `foo` is a submodule; the "real" target is only recoverable from `names` combined with `level` and the importer's package.

## Concrete examples already in the observations

Both observed files use exactly the syntax the question is about:

- `reasons/import_agent.py` (top-level imports):
  - `from . import Justification, Nogood` → `ImportFrom(module=None, names=[Justification, Nogood], level=1)`
  - `from .import_beliefs import parse_beliefs, parse_nogoods` → `ImportFrom(module='import_beliefs', names=[...], level=1)`
- `reasons/import_beliefs.py` (top-level imports):
  - `from . import Justification, Node, Nogood` → `level=1, module=None`
  - `from .network import Network` → `level=1, module='network'`

So even though no code in `reasons/` **consumes** `ImportFrom`, the codebase **contains** imports whose encoding is `level=1` with either `module=None` or a bare submodule name. If a downstream analyzer only read `node.module`, it would see `'import_beliefs'` / `'network'` and be unable to tell whether those are local `reasons.*` submodules or unrelated top-level packages on `sys.path`. The `level == 1` is what pins them to the `reasons` package.

## What's missing from the observations to fully answer

- The file(s) that actually parse Python source and would build `ImportFrom` nodes. Greps for `ast` returned nothing in `reasons/`, so this logic lives elsewhere (or isn't written yet).
- Lines **301–600** of `reasons/import_agent.py` (only 1–300 were returned) in case AST handling lives further down.
- The resolver that combines `level` with the importer's `__package__` — nothing in the read files does that.

## Topics to Explore

- [file] `reasons/import_agent.py` — Lines 301–600 were not returned; if AST/relative-import handling exists anywhere in this module, it likely lives there.
- [function] `reasons/import_beliefs.py:parse_beliefs` — Shows the codebase's own "import" parsing via regex (`re.match(r"^### (\S+) \[(IN|OUT|STALE)\]...`); useful contrast to `ast.ImportFrom`.
- [general] `importlib._bootstrap._resolve_name` — Reference implementation that turns `(module, level, package)` into a fully-qualified module name; explains exactly why `level` is required.
- [general] `python-ast-importfrom-semantics` — `ast.ImportFrom` docs and PEP 328 ("Imports: Multi-Line and Absolute/Relative") for the original design rationale.
- [file] `reasons/network.py` — Imported via `from .network import Network`; contains `add_node`, `retract`, and `_rebuild_dependents` used by the import pipeline, and would be the reference example of the `from .X` (level=1, module='X') encoding.

## Beliefs

- `import-agent-uses-package-relative-imports` — `reasons/import_agent.py` contains `from . import Justification, Nogood` (`ImportFrom(module=None, level=1)`) and `from .import_beliefs import parse_beliefs, parse_nogoods` (`ImportFrom(module='import_beliefs', level=1)`).
- `import-beliefs-uses-package-relative-imports` — `reasons/import_beliefs.py` imports its siblings via `from . import Justification, Node, Nogood` and `from .network import Network`, both `level=1` relative imports.
- `importfrom-level-unused-in-reasons` — No references to `ast`, `ImportFrom`, `node.module`, or `.level` appear in the observed `reasons/` files, so relative-import resolution via `ImportFrom.level` is not implemented in the visible code.
- `belief-parsers-use-regex-not-ast` — `parse_beliefs` and `parse_nogoods` in `reasons/import_beliefs.py` use `re.match` over markdown headers rather than `ast`.
- `import-agent-relative-import-needs-level` — Without `level`, `node.module == 'import_beliefs'` in `reasons/import_agent.py` is ambiguous between the local `reasons.import_beliefs` submodule and any top-level `import_beliefs` on `sys.path`; `level == 1` is what disambiguates.
