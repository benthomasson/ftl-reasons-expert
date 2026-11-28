---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Compare `reasons_lib/` against the canonical `reasons/` package to verify one-to-one shim coverage.

`reasons_lib/` is a thin backwards-compatibility shim package, but the observations do **not** support a claim of one-to-one shim coverage. At best, the observed shims cover the top-level package, `api`, and `cli`; at least `merkle` and `mcp_server` appear uncovered.

## Coverage Comparison

| Canonical module | Observed shim | Evidence | Assessment |
|---|---|---|---|
| `reasons/__init__.py` | `reasons_lib/__init__.py` | `reasons_lib/__init__.py:2` does `from reasons import *`; canonical defines `Justification`, `Node`, and `Nogood` around lines 6, 27, and 53 of `reasons/__init__.py` | Top-level path shim exists. Symbol-level parity is loose because star import behavior depends on canonical `__all__`; no `__all__` is visible in the observed canonical file. |
| `reasons/api.py` | `reasons_lib/api.py` | `reasons_lib/api.py:2` does `from reasons.api import *` | Path shim exists. Canonical `reasons/api.py` contents were not observed, so exact symbol coverage is unverified. |
| `reasons/cli.py` | `reasons_lib/cli.py` | `reasons_lib/cli.py:2` does `from reasons.cli import *`; `pyproject.toml:27` defines `reasons = "reasons.cli:main"` | Path shim exists. The canonical CLI entry point is still `reasons.cli:main`; no `reasons_lib` console script is observed. |
| `reasons/merkle.py` | none observed | Canonical `reasons/merkle.py` has 147 lines and defines functions such as `compute_text_hash`, `compute_merkle_hash`, `verify_all`, and `backfill_hashes` | No `reasons_lib/merkle.py` is observed. Code using `import reasons_lib.merkle` or `from reasons_lib.merkle import verify_all` would fail. |
| `reasons/mcp_server.py` | none observed | `pyproject.toml:28` defines `reasons-mcp = "reasons.mcp_server:main"` | No `reasons_lib/mcp_server.py` is observed. If old compatibility requires `reasons_lib.mcp_server`, coverage is incomplete. |
| Other canonical modules | unknown | No full directory listing was provided | Cannot verify one-to-one coverage without enumerating all modules under `reasons/`. |

## Important Caveats

- The two grep observations are inconsistent with the file contents:
  - `grep_shim_imports_in_reasons_lib` reports zero matches for `from reasons|import reasons`, but `reasons_lib/__init__.py:2`, `reasons_lib/api.py:2`, and `reasons_lib/cli.py:2` visibly contain `from reasons...` imports.
  - `grep_reasons_lib_usages` reports zero matches for `reasons_lib`, but `pyproject.toml:31` contains `packages = ["reasons", "reasons_lib"]`.
  - These grep results should be treated as unreliable or stale until re-run.
- `from reasons import *` will export all non-underscore names if canonical `reasons/__init__.py` has no `__all__`. The observed canonical file imports `dataclass` and `field` at line 3, so `reasons_lib` may also re-export those implementation details, not just `Justification`, `Node`, and `Nogood`.
- A package `__init__.py` star import does not automatically create submodule attributes such as `reasons_lib.api` after only `import reasons_lib`. Explicit `import reasons_lib.api` and `from reasons_lib.api import ...` can work because the submodule files exist, but `import reasons_lib; reasons_lib.api` may not work unless the submodule was imported elsewhere.

## Verdict

The observed evidence shows **partial shim coverage**, not one-to-one coverage:

- Present: `reasons_lib/__init__.py`, `reasons_lib/api.py`, `reasons_lib/cli.py`.
- Missing or unobserved: `reasons_lib/merkle.py`, `reasons_lib/mcp_server.py`, and any other canonical modules not listed in the observations.
- The shims use broad star imports, so exact public-symbol parity is not proven.

To verify this properly, we need a full module listing of both packages, the contents of `reasons/api.py`, `reasons/cli.py`, and `reasons/mcp_server.py`, and any `__all__` declarations in canonical modules.

## Topics to Explore

- [file] `reasons/merkle.py` — Canonical Merkle module has no observed `reasons_lib/merkle.py` shim; verify whether old import paths need it.
- [file] `reasons/mcp_server.py` — Referenced by `reasons-mcp` entry point; check whether `reasons_lib/mcp_server.py` is required for backward compatibility.
- [function] `reasons/merkle.py:verify_all` — Representative canonical function not reachable through any observed `reasons_lib` module.
- [general] `shim-coverage-test` — Add a test that enumerates canonical modules and asserts matching `reasons_lib` import paths and public symbols.
- [file] `pyproject.toml` — Lines 27-31 define entry points and package inclusion; confirm intended shim scope and script names.

## Beliefs

- `reasons-lib-installed-with-reasons` — `pyproject.toml:31` includes both `reasons` and `reasons_lib` in `tool.setuptools.packages`.
- `reasons-lib-init-is-star-import-shim` — `reasons_lib/__init__.py:2` re-exports canonical top-level names via `from reasons import *`.
- `reasons-lib-api-and-cli-are-star-import-shims` — `reasons_lib/api.py:2` and `reasons_lib/cli.py:2` re-export from `reasons.api` and `reasons.cli`.
- `reasons-lib-lacks-merkle-shim` — `reasons/merkle.py` exists canonically, but no `reasons_lib/merkle.py` is observed.
- `reasons-mcp-server-has-no-observed-shim` — `pyproject.toml:28` references `reasons.mcp_server:main`, and no `reasons_lib/mcp_server.py` is observed.
