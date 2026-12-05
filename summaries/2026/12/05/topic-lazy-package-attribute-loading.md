---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Compare the `__getattr__` + `importlib.import_module` pattern used by `scipy`/`numpy`/`pandas` submodule access against eager imports for cycle and cost trade-offs.

## Comparing `__getattr__` + `importlib.import_module` vs. eager imports

### Quick note on the observations

The pattern you're asking about (a package-level `def __getattr__` that lazily resolves submodules via `importlib.import_module`) **is not present in this codebase**:

- `find_getattr_defs` reports `total_count: 0` — no `def __getattr__` anywhere.
- The two `importlib` hits (`reasons/metadata.py:17`, `reasons/cli.py:13`) both import **`importlib.metadata.version`**, which is runtime version lookup, not lazy module loading.
- `file_imports_reasons_init.imports` is `[]`, and the only `from_imports` is `dataclasses` at `reasons/__init__.py:3`.

So the comparison is conceptual for this repo. Below is what the pattern buys you, what it costs, and why this codebase (currently) doesn't need it.

---

### How the SciPy/NumPy/pandas pattern works

The gist is roughly:

```python
# scipy/__init__.py (schematic)
import importlib

_SUBMODULES = {"linalg", "sparse", "signal", "optimize", ...}

def __getattr__(name):
    if name in _SUBMODULES:
        module = importlib.import_module(f"{__name__}.{name}")
        globals()[name] = module  # cache it
        return module
    raise AttributeError(f"module {__name__!r} has no attribute {name!r}")
```

Effect: `import scipy` is nearly free; `scipy.linalg` triggers `import scipy.linalg` on first touch and caches it in `globals()`. Without this, `import scipy; scipy.linalg` raises `AttributeError` — you must write `import scipy.linalg`.

---

### Eager imports: what this repo actually does

`reasons/__init__.py` (59 lines) is fully eager, but it's *cheap* eager:

- Line 3: `from dataclasses import dataclass, field` — the only import.
- Lines 7, 26, 55: `@dataclass class Justification`, `class Node`, `class Nogood`.
- No submodule imports; no optional-dep imports; no cycles possible from `__init__` because it never references a `reasons.*` submodule.

`reasons_lib/__init__.py` (3 lines) is also eager:

- Line 2: `from reasons import *` — a star import shim that pulls every public name out of `reasons`.

`pyproject.toml` advertises a **large optional-dependency surface** (`cluster = ["sentence-transformers>=2.2", "scikit-learn>=1.2"]`, `mcp = ["mcp>=1.0"]`, `api = ["langchain-anthropic>=0.3"]`, `llm = [...]`, etc.). But those are **not** imported by `reasons/__init__.py` — they're presumably imported inside modules reached only through the entry points `reasons.cli:main` and `reasons.mcp_server:main`. That means heavy deps are *already* lazy by virtue of the Python import graph: they load only when the entry-point module imports them.

---

### Cycle trade-offs

**Eager imports** create the classic failure mode: if `reasons/__init__.py` did `from .node import Node`, and `reasons/node.py` did `from reasons import Justification`, you'd have a partial-init cycle. Python resolves it sometimes, fails confusingly other times (`ImportError: cannot import name X from partially initialized module`). The mitigation today is structural: `reasons/__init__.py` imports **nothing from its own package**, so it can be fully initialized before any submodule needs it. The whole `reasons` package is therefore a leaf from the init-file's perspective — cycle-free by construction.

**The `__getattr__` pattern** breaks cycles more flexibly because the submodule is only imported when it's first *used*, not when the package is *loaded*. If `reasons.node` ever needed `reasons.Justification`, the lazy `__getattr__` would let `reasons/__init__.py` finish initializing first. That's the "why SciPy does it" answer: heavy submodule graphs with bidirectional references between the package and its children.

For **this** repo, the cycle risk of eager imports is currently **nil** — `reasons/__init__.py` imports only `dataclasses`. Adding `__getattr__` would add indirection to protect against a cycle that isn't possible.

### Cost trade-offs

| Dimension | Eager `import reasons` | Lazy `__getattr__` |
|---|---|---|
| Wall-clock import of `reasons` | ~instant (dataclasses only) | ~instant (same, plus a `__getattr__` lookup) |
| Cost of first submodule touch | zero extra (already loaded, if eager) | one `importlib.import_module` call (small) |
| Per-attribute cost forever | zero | one dict/globals lookup, then cached |
| IDE / mypy discovery | full static discovery | static tools may miss lazily-exported names unless you also define `__all__` and/or `__dir__` |
| Traceback / debugging | direct | stack shows `importlib.import_module` frames |
| Risk of "loaded but unused" submodules | real | eliminated |

Since `reasons/__init__.py` is already zero-runtime-dep and only declares three dataclasses, **there is no eager cost to reclaim**. The lazy pattern would buy nothing at the top level.

### The concrete trap for this repo

If someone *added* `__getattr__` to `reasons/__init__.py` later, the existing `reasons_lib/__init__.py:2` would break:

```python
from reasons import *  # noqa: F401,F403
```

- With eager imports and **no `__all__`**, `from reasons import *` publishes all non-underscore globals (`Justification`, `Node`, `Nogood`) — works today.
- With `__getattr__` and **no `__all__`**, star import only enumerates names already in `module.__dict__`. Names produced lazily by `__getattr__` would *not* be re-exported by the shim.

So the pattern is only compatible with `reasons_lib/__init__.py` if `reasons/__init__.py` also defines `__all__ = ["Justification", "Node", "Nogood"]`. Right now no `__all__` appears in `reasons/__init__.py`, and `find_lazy_import_markers` confirms `__all__` is absent across the codebase (only one unrelated match: `tests/test_mcp_server.py:56` for a test named `test_lazy_discovery`).

### Where the lazy pattern *would* be justified in this repo

The `pyproject.toml` `[project.optional-dependencies]` table lists at least eight dependency groups with heavy packages (transformers, sklearn, langchain-anthropic, langfuse, openai, mcp). If the corresponding `reasons/*.py` modules live under the package and get reachable via `import reasons` through **any** eager `__init__` import, you'd pay for them. Today they are only reachable via `reasons.cli:main` and `reasons.mcp_server:main`, so the deferral is already structural.

The candidates for conversion are therefore **not** `reasons/__init__.py` but whichever module first imports those optional packages — that module is already lazily reached, so no `__getattr__` is required.

### Verdict

- Keep `reasons/__init__.py` eager: it is already minimal, cycle-free, and cheap.
- Keep `reasons_lib/__init__.py:2` star-import shim working by adding an explicit `__all__` to `reasons/__init__.py` — this is a cheap fix and future-proofs against any future lazy refactor.
- Only introduce `__getattr__ + importlib.import_module` if/when you (a) want `import reasons; reasons.foo` to work for a *submodule* without an explicit `import`, or (b) actually need to break a cycle between `reasons/__init__.py` and a submodule. Neither condition holds today.

---

## Topics to Explore

- [file] `reasons/__init__.py` — The package root; confirm there is no `__all__` and evaluate whether adding one is worth doing to protect `reasons_lib`.
- [file] `reasons_lib/__init__.py` — The 3-line compatibility shim; its `from reasons import *` semantics are the main obstacle to any future lazy refactor.
- [general] `optional-dependency-boundaries` — Find where `sentence-transformers`, `scikit-learn`, `langchain-anthropic`, `mcp`, and `openai` are actually imported; verify they are not reachable from `import reasons`.
- [general] `import-graph-of-entry-points` — Map `reasons.cli:main` and `reasons.mcp_server:main` transitive imports to confirm heavy deps are deferred to entry-point invocation.
- [general] `numpy-scipy-pandas-lazy-pattern` — Study the real `__getattr__` implementations in those libraries (and NumPy's adjacent `__getattr__` for removed aliases) to see how they also implement `__dir__`, `__all__`, and submodule caching.

## Beliefs

- `reasons-package-uses-only-dataclasses` — `reasons/__init__.py` imports exclusively from `dataclasses` and defines no runtime dependencies.
- `no-getattr-pattern-present` — There are zero `def __getattr__` definitions in the codebase, so no lazy submodule resolution is in use today.
- `importlib-usage-is-metadata-only` — The only `importlib` imports (`reasons/metadata.py:17`, `reasons/cli.py:13`) target `importlib.metadata.version` for runtime version lookup, not `importlib.import_module` for module loading.
- `reasons-lib-shim-requires-all` — `reasons_lib/__init__.py:2` uses `from reasons import *`; converting `reasons/__init__.py` to a lazy `__getattr__` pattern would break the shim unless `reasons/__init__.py` also defines `__all__`.
- `optional-deps-are-structurally-lazy` — Heavy optional dependencies (`scikit-learn`, `sentence-transformers`, `langchain-anthropic`, `mcp`) are declared in `pyproject.toml` but are not imported by `reasons/__init__.py`, so `import reasons` does not pay for them.
- `runtime-dependencies-are-empty` — `pyproject.toml` sets `dependencies = []`, so `import reasons` never triggers third-party imports.
