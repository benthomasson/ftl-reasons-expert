---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: `ast.ImportFrom` docs and PEP 328 ("Imports: Multi-Line and Absolute/Relative") for the original design rationale.

# `ast.ImportFrom` and PEP 328 — Explained Against the `reasons` Codebase

## Honest framing first

The observation set does **not** contain any code that uses `ast.ImportFrom`, the `ast` module, or any documentation referencing PEP 328. Every one of the targeted searches returned empty:

| Search | Pattern | Matches |
|---|---|---|
| `find_ast_importfrom_usages` | `ast\.ImportFrom\|ImportFrom` | **0** |
| `find_ast_usage` | `\bast\.` | **0** |
| `find_pep328_and_import_rationale` | `PEP 328\|absolute import\|relative import\|…` | **0** |

So the "original design rationale" as it applies to *this* repo cannot be reconstructed from the observations — the concepts simply do not appear in `reasons/import_agent.py`, `reasons/import_beliefs.py`, `reasons_lib/import_agent.py`, or any of the tests. The word "import" in this codebase is about **ingesting beliefs into a truth-maintenance network**, not about Python module imports.

Below I explain what `ast.ImportFrom` and PEP 328 actually are, and point out where the codebase *does* rely on PEP 328's syntax (`from . import …`, `from .network import Network`) even though it never references the PEP by name.

---

## What `ast.ImportFrom` is

`ast.ImportFrom` is the AST node class that represents a `from MODULE import NAME, NAME` statement. Per the Python reference it has three fields:

- `module: str | None` — the dotted module name, or `None` for bare relative imports (`from . import x`).
- `names: list[ast.alias]` — the imported names (`*`, `a as b`, etc.).
- `level: int` — **the number of leading dots**. `0` means absolute; `1` is `from . import x`, `2` is `from .. import x`, and so on.

That `level` field is literally the codification of PEP 328's proposal. If someone asked "where in the Python API is the PEP 328 relative-import design visible?", the answer is `ast.ImportFrom.level` (paired with `ImportFrom.module = None` when `level > 0`).

## What PEP 328 is

**PEP 328 – "Imports: Multi-Line and Absolute/Relative"** (Aahz, 2004) addressed two problems in Python 2:

1. **Ambiguity in `import foo`**: In Python 2, inside a package, `import foo` could mean "top-level `foo`" or "sibling `foo`" depending on `sys.path`. There was no way to say "definitely absolute" or "definitely this package."
2. **Multi-line imports**: `from foo import a, b, c, ...` had to be parenthesized awkwardly.

The PEP introduced (and Python 3 adopted as default):

- **Explicit relative imports**: a leading dot means "relative to the current package." `from . import x`, `from ..sibling import y`.
- **Absolute-by-default imports**, initially gated behind `from __future__ import absolute_import` in 2.5, mandatory in 3.0.
- **Parenthesized multi-line `from … import ( … )`**.

The design rationale, in one sentence: *the syntax `from . import x` makes the intended scope explicit and visible in the source text, eliminating a class of bugs where a package-local module shadowed a stdlib module of the same name.*

---

## Where the `reasons` codebase actually exercises PEP 328

Even though the searches found zero references to the PEP, the observed code depends on PEP 328's leading-dot syntax throughout. All relative imports below are the exact language feature PEP 328 introduced.

### `reasons/import_agent.py` (module top, after the docstring)

```python
from pathlib import Path

from . import Justification, Nogood                    # PEP 328: level=1, module=None
from .import_beliefs import parse_beliefs, parse_nogoods  # PEP 328: level=1, module="import_beliefs"
from .network import Network                           # PEP 328: level=1, module="network"
```

If parsed by `ast.parse`, these would produce three `ast.ImportFrom` nodes with `level=1` and `module` of `None`, `"import_beliefs"`, and `"network"` respectively. Without PEP 328 (i.e., under Python 2 semantics without the future import), `from reasons import Justification` could have been ambiguous depending on `sys.path`.

### `reasons/import_beliefs.py` (module top)

```python
import re
from pathlib import Path

from . import Justification, Node, Nogood
from .network import Network
```

Same pattern: `from . import Justification, Node, Nogood` is only unambiguously "sibling of `import_beliefs`" because of PEP 328's `level=1` semantics. Under Python 2 without `absolute_import`, `from . import Justification` would raise `SyntaxError` (the leading-dot form didn't exist), and a user would have to write `from reasons import Justification`, which would resolve through the parent package's namespace rather than the package itself — with different shadowing behaviour.

### `reasons_lib/import_agent.py` (entire file, 3 lines)

```python
from reasons.import_agent import *  # noqa: F401,F403
```

This is a **shield/alias module** that re-exports the implementation from a different top-level package. Because Python 3 (per PEP 328) treats `from reasons.import_agent import *` as an absolute import, this file is unambiguous: it does *not* try to find a subpackage `import_agent` inside `reasons_lib`. Under the Python 2 fallback resolution order, if `reasons_lib` had happened to contain a `reasons` subpackage, this line would have silently resolved to the wrong module. PEP 328 is what lets `reasons_lib/import_agent.py` be a three-line file with no explicit `from __future__ import absolute_import`.

---

## What is *missing* from the observations

To actually reconstruct "the original design rationale for `ast.ImportFrom` / PEP 328 **as adopted in this repo**", you would need at minimum:

1. **`git log` / issue history** on `reasons/import_agent.py` and `reasons_lib/import_agent.py` — commit messages or PR descriptions explaining why the package was split (`reasons` vs `reasons_lib`) and why the shim uses `import *`.
2. **`pyproject.toml` / `setup.py`** — to see whether `reasons_lib` is an actual distributed package, in which case the `import *` shim is a compatibility layer whose rationale lives in packaging history, not in Python syntax docs.
3. **Any tooling around the codebase** (linters, codegen, reflection, serialization) that touches `ast` — none appeared in these searches, but the searches were limited to the shown files.
4. **Any documentation directory** — the `reasons` CLI has a docstring in `import_agent.py` listing usage examples, but no design-rationale doc was surfaced.

Without those, the honest answer to "why does this codebase design its imports this way?" is: *it uses PEP 328's default-Python-3 semantics without comment; the observations contain evidence of use but no stated rationale.*

---

## Topics to Explore

- [general] `pep-328-full-text` — The normative PEP text, especially §"Rationale for Relative Imports" and §"Relative Imports and `__name__`", which explains why the leading-dot form was chosen over the alternatives (e.g. `from .foo import bar` vs an `import .foo` spelling)
- [general] `cpython-ast-ImportFrom` — The `ast` module reference for `ImportFrom` fields `level`, `module`, `names`, and the pairing rule that `module is None` implies `level > 0`
- [file] `reasons/import_agent.py` — The top-of-file import block (before the `_fixup_dependents` helper) is the direct consumer of PEP 328 relative-import syntax; also shows how the file uses `from .` to reach `Justification`, `Nogood`, and `parse_beliefs`
- [file] `reasons_lib/import_agent.py` — The three-line `from reasons.import_agent import *` shim; worth reading alongside `pyproject.toml` to understand whether it is a packaging compatibility layer
- [general] `reasons-vs-reasons-lib-split` — Why a second top-level package exists at all (naming overlay, distribution convenience, or a rename in progress?) — this is the actual "original design rationale" that the observations lack

## Beliefs

- `no-ast-importfrom-usage` — Searches for `ast.ImportFrom` and `\bast\.` across the observed files returned zero matches; the AST API is not used anywhere in `reasons/` or `reasons_lib/`
- `no-pep-328-documentation` — Searches for `PEP 328`, `absolute import`, and `relative import` returned zero matches; no file in the observations explains its import choices against PEP 328
- `reasons-package-uses-pep-328-relative-imports` — `reasons/import_agent.py` and `reasons/import_beliefs.py` both start with `from . import …` / `from .network import Network`, i.e. `ast.ImportFrom` nodes with `level=1`
- `reasons-lib-shim-uses-absolute-import` — `reasons_lib/import_agent.py:1` is a single `from reasons.import_agent import *  # noqa: F401,F403`, an absolute import whose unambiguous resolution depends on PEP 328 being Python 3 default
- `import-means-belief-ingest-not-module-import` — The verb "import" in `reasons/import_agent.py` and `reasons/import_beliefs.py` refers to ingesting belief/claim data into the RMS network (see `_import_claims`, `import_into_network`), not to Python module resolution
