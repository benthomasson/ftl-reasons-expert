---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Compare `reasons_lib` filenames against `reasons` modules to find missing or stale compatibility shims.

The comparison is a parity check: `reasons_lib` is a backwards-compatibility package whose non-`__init__` modules should mirror same-named public modules in `reasons`.

From the observations:

- `reasons_lib/__init__.py` is the package-level shim: its docstring says “Backwards-compatibility shim — use `import reasons` instead,” and it re-exports the root package with `from reasons import *`.
- Representative module shims are only 3 lines and follow the same pattern:
  - `reasons_lib/api.py` line 1 docstring, then `from reasons.api import *`
  - `reasons_lib/check_stale.py` line 1 docstring, then `from reasons.check_stale import *`
- `pyproject.toml` line 31 ships both packages: `packages = ["reasons", "reasons_lib"]`.
- `CLAUDE.md` line 35 explicitly documents `reasons_lib/` as “backwards-compat shim — re-exports from `reasons/`.”

A correct comparison would be:

1. Enumerate `reasons/*.py` modules, excluding `__init__.py`.
2. Enumerate `reasons_lib/*.py` shims, excluding `__init__.py`.
3. Compute:
   - `reasons - reasons_lib` → candidate **missing shims**
   - `reasons_lib - reasons` → candidate **stale shims**
4. For names present in both, verify the shim is still exactly a thin re-export from the matching module.
5. Run an import check for each shim, e.g. `import reasons_lib.api`.

A minimal script would be:

```python
from pathlib import Path

reasons = {p.name for p in Path("reasons").glob("*.py")} - {"__init__.py"}
shims = {p.name for p in Path("reasons_lib").glob("*.py")} - {"__init__.py"}

print("missing shims:", sorted(reasons - shims))
print("stale candidates:", sorted(shims - reasons))
```

From the visible observations, `reasons_lib` has shims for at least:

`api`, `ask`, `build_wiki`, `check_stale`, `cli`, `cluster`, `compact`, `contradictions`, `derive`, `export_card`, `export_markdown`.

The `reasons` package is evidenced to contain those plus at least:

- `network.py`, `storage.py`, `import_beliefs.py`, `merkle.py` from the `CLAUDE.md` project structure
- `embeddings.py` from `reasons/embeddings.py` line 1
- `mcp_server.py` from the `pyproject.toml` script entry `reasons-mcp = "reasons.mcp_server:main"`

So visible **missing-shim candidates** are `network`, `storage`, `import_beliefs`, `merkle`, `embeddings`, and `mcp_server`. The most suspicious is `embeddings`: the observed `reasons_lib` shim list appears alphabetical and jumps from `derive.py` to `export_card.py`, so it likely omits `reasons_lib/embeddings.py` even though `reasons/embeddings.py` exists.

However, this is not conclusive. Some `reasons` modules may be new and intentionally not shimmed, and the compatibility-match output is truncated: it reports `total_count: 54` but only shows 30 matches. The full file listings for `reasons/` and `reasons_lib/` are not present in the observations.

For **stale shims**, no stale shim is proven by the observations. Each visible shim points to a same-named `reasons` module. The shims for `build_wiki`, `cluster`, and `derive` only have their own docstrings as evidence that the target exists, so they should be verified with an actual import or file listing. The root `reasons_lib/__init__.py` is not stale: `reasons/__init__.py` exists and defines top-level dataclasses such as `Justification`, `Node`, and `Nogood`.

In short: the comparison should be automated as a module-stem diff plus an import/content check. The observations show the shim pattern clearly, but do not contain enough complete directory data to produce a final missing/stale list.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — Root compatibility shim; check whether `from reasons import *` exposes the intended top-level API.
- [file] `reasons/embeddings.py` — Visible `reasons` module with no observed `reasons_lib/embeddings.py` shim; likely missing-shim candidate.
- [file] `pyproject.toml` — Confirms both `reasons` and `reasons_lib` are packaged and shows `reasons.mcp_server` entry point.
- [general] `shim-parity-test` — Add a test that enumerates module filenames and imports every shim to prevent future missing/stale shims.
- [general] `old-reasons-lib-public-api` — Use git history or the previous release to determine which modules actually need backwards-compatibility shims.

## Beliefs

- `reasons-lib-is-a-shim-package` — `reasons_lib` is a backwards-compatibility package that re-exports from `reasons`.
- `reasons-lib-init-reexports-reasons` — `reasons_lib/__init__.py` imports `from reasons import *`.
- `reasons-lib-api-maps-to-reasons-api` — `reasons_lib/api.py` imports `from reasons.api import *`.
- `reasons-lib-check-stale-maps-to-reasons-check-stale` — `reasons_lib/check_stale.py` imports `from reasons.check_stale import *`.
- `pyproject-packages-contains-reasons-lib` — `pyproject.toml` line 31 packages both `reasons` and `reasons_lib`.
