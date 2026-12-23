---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: The Python packaging convention that makes the `ftl-reasons` vs. `reasons_lib` distinction necessary

# The `ftl-reasons` vs. `reasons_lib` Distinction: Distribution Names vs. Import Names

## The convention: the name you *install* and the name you *import* live in different registries

Python packaging deliberately separates two namespaces that newcomers often assume are the same thing:

1. **The distribution name** — `pyproject.toml:6`: `name = "ftl-reasons"`. This is the PyPI registry key, the thing that `pip install ftl-reasons`, `uv tool install ftl-reasons`, and `uvx ftl-reasons` (README.md, Install section, ~line 19) all resolve. Distribution names follow PEP 503: case-insensitive, with `-`/`_`/`.` treated as equivalent, and hyphens are completely legal.

2. **Import names** — the top-level packages that land on `sys.path`. These must be valid Python identifiers, because `import <name>` is parsed as Python source. `import ftl-reasons` is a `SyntaxError`: the hyphen parses as the subtraction operator. So a hyphenated distribution name can *never* be its own import name — the decoupling isn't a stylistic choice here, it's forced.

This is the same convention you see in `pip install Pillow` → `import PIL`, `pip install scikit-learn` → `import sklearn`, `pip install PyYAML` → `import yaml`. Pip's flat, hyphen-friendly namespace and Python's identifier-constrained import namespace are independent registries, and nothing in the toolchain tries to keep them aligned.

There's actually a **third** namespace in play — console-script names. `[project.scripts]` (pyproject.toml:27–28) declares:

```toml
reasons = "reasons.cli:main"
reasons-mcp = "reasons.mcp_server:main"
```

Note the asymmetry: the *command* `reasons-mcp` may contain a hyphen (it's a shell name), but its *module target* must not — hence `mcp_server` with an underscore. Commands, distributions, and imports each obey different naming rules.

## How one distribution ends up owning two import packages

`pyproject.toml:31`:

```toml
[tool.setuptools]
packages = ["reasons", "reasons_lib"]
```

This is the explicit declaration of the wheel's contents. Installing the `ftl-reasons` distribution puts **two** top-level packages on your path: `reasons/` (the real implementation — the `Node`, `Justification`, and `Nogood` dataclasses in `reasons/__init__.py`, plus `network.py`, `api.py`, `storage.py`, `cli.py`, and friends) and `reasons_lib/`. Nothing in Python's packaging model requires a distribution to contain exactly one import package, or requires the import package's name to resemble the distribution name. That one-to-many freedom is the mechanism that makes the whole arrangement work — and it's why the shim *must be listed*: forget `reasons_lib` in that array and every legacy import breaks on upgrade.

## Why `reasons_lib` exists: it's the old import name, kept on life support

`reasons_lib/__init__.py` is the entire package, in full:

```python
"""Backwards-compatibility shim — use ``import reasons`` instead."""
from reasons import *  # noqa: F401,F403
```

The evidence for what happened:

- **CHANGELOG.md:136** still describes "Python API layer (`reasons_lib.api`) returning dicts for CLI and tool-call consumers" — a path that only makes sense if `reasons_lib` once contained real submodules.
- **CLAUDE.md:24** documents `reasons/` as "also aliased as reasons_lib for backwards compat"; **CLAUDE.md:35** calls `reasons_lib/` a "backwards-compat shim — re-exports from reasons/".
- **CLAUDE.md** separately notes the *CLI* was renamed `rms` → `reasons` after a tool-name ablation showed "rms" confused LLMs.

Putting it together: the importable API used to live under `reasons_lib` and was renamed to `reasons` to match the command and branding. Renaming an import package is a hard breaking change — every downstream `from reasons_lib import Node` fails at import time. But because distribution names and import names are decoupled, the standard soft-landing costs nothing: keep shipping the old top-level package inside the same wheel as a re-export shim.

Worth noticing: the project shipped an import-level compat shim but did **not** keep an `rms` console script — `[project.scripts]` registers only `reasons` and `reasons-mcp`. The import rename got a graceful migration path; the command rename was a clean break.

## A sharp edge in the shim

`from reasons import *` with no `__all__` defined in `reasons/__init__.py` re-exports only the public names bound in that file's namespace — the three dataclasses (and, incidentally, the `dataclass`/`field` imports themselves). Star-import **does not** recreate submodule paths, and `reasons_lib/` contains only `__init__.py`:

- `from reasons_lib import Node` → works
- `import reasons_lib.api` → `ModuleNotFoundError` — no `api.py` in `reasons_lib/`, no `__path__` extension

Yet CHANGELOG.md:136 implies `reasons_lib.api` was once a real path. So this is *partial* backwards compatibility: top-level imports survive, deep imports silently break. A complete shim would re-export submodules explicitly or do `reasons_lib.__path__.extend(reasons.__path__)`. If any external consumer ever did `from reasons_lib.api import …`, this is a latent break worth flagging in review.

## Why the `ftl-` prefix at all?

The observations don't say what `ftl` denotes — that's a genuine gap. (The grep for `ftl[-_]reasons` returned zero matches, which is itself suspicious: the string plainly appears in `pyproject.toml:6` and throughout README.md's Install section, so that grep must have scanned a restricted fileset. The one safe conclusion: no `.py` file references the distribution name.) But the *shape* of the decision is a familiar PyPI convention: distribution names occupy a flat global namespace where a generic word like `reasons` is collision-prone, so authors prefix to claim a unique slot (`ftl-reasons`) while keeping the ergonomics they actually want — `import reasons` and the `reasons` command. The trade-off: the `ftl-` prefix protects the *PyPI* name, not `sys.path`. The top-level name `reasons` is still globally shared, and the shim squats `reasons_lib` too.

## Summary

| Name | Namespace | Declared in | Rules |
|---|---|---|---|
| `ftl-reasons` | PyPI distribution | pyproject.toml:6 | PEP 503; hyphens OK; normalized |
| `reasons` | import package | pyproject.toml:31 | must be a valid identifier |
| `reasons_lib` | import package (compat shim) | pyproject.toml:31 | must be a valid identifier |
| `reasons`, `reasons-mcp` | console commands | pyproject.toml:27–28 | shell names; hyphens OK; map to module paths |

The distinction is "necessary" twice over: hyphenated distribution names *cannot* be imported, forcing import names to differ from `ftl-reasons`; and the freedom to pick import names independently of the distribution is exactly what allowed the `reasons_lib` → `reasons` rename — with `reasons_lib` surviving only because one distribution may ship multiple top-level packages.

## Topics to Explore

- [general] `distribution-vs-import-namespaces` — PEP 503 normalization vs. Python's identifier constraint; compare `scikit-learn`→`sklearn` and `Pillow`→`PIL` to see how far the two names are allowed to drift
- [diff] `reasons_lib→reasons rename` — Locate the commit that renamed the import package (`git log --follow reasons/api.py`) and check whether deep paths like `reasons_lib.api` were migrated or silently broken by the shim
- [file] `CHANGELOG.md` — Entries around line 136 reference `reasons_lib.api`; read surrounding releases to date the rename and find any migration notes for downstream users
- [function] `reasons/cli.py:main` — Target of the `reasons = "reasons.cli:main"` entry point (pyproject.toml:27); shows how a console command is bound to a module path at install time
- [general] `star-import-shim-limits` — What `from reasons import *` re-exports when `__all__` is undefined, and whether `reasons_lib.__path__` extension would be needed to keep `reasons_lib.api` importable

## Beliefs

- `ftl-reasons-is-distribution-name-only` — `ftl-reasons` appears only as the `[project]` distribution name (pyproject.toml:6) and in install commands; it can never follow `import` because hyphens are invalid in Python identifiers.
- `ftl-reasons-contains-two-import-packages` — Per `[tool.setuptools] packages` (pyproject.toml:31), installing `ftl-reasons` places both `reasons` and `reasons_lib` on `sys.path`.
- `reasons-replaces-reasons-lib-as-import-name` — The canonical import package was renamed from `reasons_lib` to `reasons`; reasons_lib/__init__.py survives only as a re-export shim, and CHANGELOG.md:136 still references the old `reasons_lib.api` path.
- `reasons-lib-shim-omits-submodule-paths` — `from reasons import *` re-exports only the public names from reasons/__init__.py (`Node`, `Justification`, `Nogood`), so `import reasons_lib.api` raises ModuleNotFoundError despite that path existing historically.
- `console-script-names-permit-hyphens` — `[project.scripts]` registers the hyphenated command `reasons-mcp` pointing at the underscored module path `reasons.mcp_server:main`, demonstrating that command names and import paths obey different naming rules.
