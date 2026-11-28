---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Estimate public downstream usage of the shim by searching for `import reasons_lib`, `from reasons_lib`, and `reasons_lib.api`.

## Explanation

The three code searches all returned **zero matches**:

| Search | Result | Meaning |
|---|---:|---|
| `import reasons_lib` | 0 | No direct module import in the searched codebase |
| `from reasons_lib` | 0 | No from-import of the shim in the searched codebase |
| `reasons_lib.api` | 0 in code grep | No executable code reference to the shim API |

However, this does **not** estimate *public downstream* usage. These observations appear to be from this repository only. To measure public downstream usage, you would need external sources such as GitHub/GitLab code search, Sourcegraph, PyPI download stats, or dependency/dependents services.

The shim is still clearly part of the distributed package:

- `pyproject.toml:6` — project name is `ftl-reasons`.
- `pyproject.toml:31` — setuptools packages include both `"reasons"` and `"reasons_lib"`, so the shim is shipped.
- `reasons_lib/__init__.py` — 3-line shim that re-exports from `reasons` via `from reasons import *`.
- `reasons_lib/api.py` — 3-line shim that re-exports from `reasons.api` via `from reasons.api import *`.

Documentation still references the shim:

- `CHANGELOG.md:136` — mentions ``reasons_lib.api`` as a Python API layer returning dicts.
- `CLAUDE.md:24` — says `reasons` is also aliased as `reasons_lib` for backwards compatibility.
- `CLAUDE.md:35` — describes `reasons_lib/` as a backwards-compat shim.

So the local evidence is: **no in-repo consumers of `reasons_lib` were found**, but the package still ships the shim and documents it as backwards compatibility. That suggests the shim may exist for external consumers, but the provided observations are insufficient to estimate actual public downstream usage.

## Topics to Explore

- [general] `external-code-search` — Search GitHub/GitLab/Sourcegraph outside this repo for `import reasons_lib`, `from reasons_lib`, and `reasons_lib.api` to estimate real downstream usage.
- [general] `pypi-ftl-reasons-downloads` — Use PyPI/pepy download statistics for `ftl-reasons` as a coarse adoption proxy.
- [file] `pyproject.toml` — Confirm packaging and dependency metadata; line 31 shows `reasons_lib` is distributed.
- [file] `CHANGELOG.md` — Inspect line 136 and surrounding history for when `reasons_lib.api` was introduced or promoted.
- [general] `dependents-registry` — Query libraries.io, deps.dev, or GitHub dependents for `ftl-reasons`.

## Beliefs

- `zero-in-repo-reasons-lib-imports` — The repository searches found 0 matches for `import reasons_lib`, `from reasons_lib`, and `reasons_lib.api`.
- `reasons-lib-is-distributed` — `pyproject.toml` line 31 includes `reasons_lib` in the setuptools packages list.
- `reasons-lib-reexports-reasons` — `reasons_lib/__init__.py` re-exports from `reasons`, and `reasons_lib/api.py` re-exports from `reasons.api`.
- `reasons-lib-is-documented-backwards-compat` — `CLAUDE.md` lines 24 and 35 describe `reasons_lib` as a backwards-compatible alias/shim.
- `local-grep-cannot-measure-public-downstream-usage` — External code and package registry searches are required to estimate public downstream usage.
