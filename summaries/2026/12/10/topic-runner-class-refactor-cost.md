---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Count the ~28 `from reasons.cli import …` sites and the `[project.scripts]` entrypoint to size the cost of a class-based refactor versus per-call injection.

# Sizing a CLI refactor: import sites and entrypoint

## What the counts actually show

The observation reports **29** matches for `from reasons.cli import`, not 28. The “~28” is best read as **28 test import sites**, plus one non-test compatibility shim:

| Category | Sites | Symbols imported | Examples |
|---|---:|---|---|
| `main` imports | 18 | `main` | `tests/test_ask.py:16`, `tests/test_cli.py:10`, `tests/test_review.py:17` |
| Direct command-function imports | 9 sites | 10 symbols | `tests/test_hf_default_org.py:215` imports `cmd_pull, cmd_import_hf`; `tests/test_roundtrip.py:111,123` and `tests/test_source_type.py:54,66` import `cmd_show`; `tests/test_search_sources.py:112,126,141` import `cmd_search_sources` |
| Private helper imports | 1 | `_backend_kwargs, _require_sqlite` | `tests/test_pg_dispatch.py:15` |
| Wildcard compatibility shim | 1 | `*` | `reasons_lib/cli.py:2` |
| **Total** | **29** | | |

So the import-site cost is heavily weighted toward `main`: **18/29 sites import only `main`**, while **10 test sites** import specific command functions/helpers and **1 site** is a wildcard re-export shim.

The packaged entrypoint is separate and small:

- `pyproject.toml` around lines 25–27:
  - `[project.scripts]`
  - `reasons = "reasons.cli:main"`
  - `reasons-mcp = "reasons.mcp_server:main"`

Only the `reasons` console script points into `reasons.cli`; `reasons-mcp` points to `reasons.mcp_server:main` and is a separate surface.

## Why this matters for class-based refactor vs per-call injection

### Class-based refactor

A class-based refactor would likely move module-level `cmd_*` functions into methods and inject `api` or backend state through the constructor. The observed `reasons/cli.py` is **4,468 lines**, and the first 220 lines already show module-level command wrappers such as `cmd_init`, `cmd_add`, `cmd_add_justification`, `cmd_retract`, `cmd_mark_duplicate`, `cmd_mark_superseded`, and `cmd_defeat_justification` calling `api.*` directly.

That means the class refactor has two distinct costs:

1. **Internal command-body churn**: every command that calls `api.foo(...)` or `**_backend_kwargs(args)` likely needs to become `self.api.foo(...)` or use injected state. The exact number of commands is unknown because the top-level structure scan returned 0 matches despite visible `def` statements in the first 220 lines, so the full symbol inventory is missing. At minimum, the observed snippet shows 11 top-level definitions in the first 220 lines.

2. **External import-surface churn**:
   - The **18 `main` import sites** are insulated if `reasons.cli:main` remains a module-level function wrapper.
   - The **10 non-main test import sites** in 5 test files would break or need compatibility wrappers if `cmd_show`, `cmd_search_sources`, `cmd_pull`, `cmd_import_hf`, `cmd_publish`, `_backend_kwargs`, or `_require_sqlite` move into a class or become methods.
   - `reasons_lib/cli.py:2` does `from reasons.cli import *`; a class refactor must decide whether to preserve module-level names for that compatibility shim.
   - `pyproject.toml` line 26 can remain unchanged if you keep `def main(): ...` as a thin shim. If you point the console script at a class or instance method, packaging gets more fragile.

So a class-based refactor is **low-churn externally only if you preserve `main` and module-level `cmd_*`/helper shims**. Without shims, the minimum external edits are the 5 test files that directly import command functions/helpers, plus `reasons_lib/cli.py`, plus any entrypoint change.

### Per-call injection

Per-call injection is lower-risk against this import surface because it can preserve all existing module-level names. For example, command functions can gain optional parameters such as `api_client=None`, defaulting to the current `api` module. Then:

- The 18 `main` import sites are unaffected.
- The 10 direct command/helper import sites still work if signatures remain backward-compatible.
- `reasons_lib/cli.py:2` still re-exports the same names.
- `pyproject.toml:26` stays as `reasons.cli:main`.

The internal work is still broad: each command body that currently calls `api.*` directly must be changed to use the injected dependency. But the migration can be incremental, command by command, and does not force a class lifecycle or packaging change.

## Bottom line

- **Import-site count**: 29 total; 18 are `main`-only and are cheap to preserve; 10 test sites directly depend on command/helper functions in 5 test files; 1 wildcard shim exists in `reasons_lib/cli.py`.
- **Entrypoint count**: one CLI entrypoint into `reasons.cli`, `reasons = "reasons.cli:main"`, plus a separate `reasons-mcp` entrypoint.
- **Class-based refactor**: potentially cleaner internally, but higher blast radius unless you keep `main` and module-level command/helper shims. Without shims, expect edits in the direct-command test files and the `reasons_lib` shim, plus possible packaging changes.
- **Per-call injection**: lower migration risk because it can keep all 29 import sites and the `pyproject.toml` entrypoint unchanged, while still improving testability.
- **Missing data**: the full `reasons/cli.py` symbol inventory. The structure scan returned 0 matches, which conflicts with the visible `def` statements, so we cannot yet count how many command functions/methods the internal refactor would touch.

## Topics to Explore

- [file] `reasons/cli.py` — Full 4,468-line CLI module; inspect all `cmd_*` functions, helpers, and `main` to count the actual method-conversion work.
- [function] `reasons/cli.py:main` — Entrypoint target; confirm argparse dispatch and whether a module-level shim can preserve `reasons.cli:main`.
- [file] `reasons_lib/cli.py` — Wildcard re-export shim; determine whether a class refactor must preserve module-level names for compatibility.
- [file] `pyproject.toml` — Entry point block around lines 25–27; decide whether to keep `reasons.cli:main` or change the console-script target.
- [general] `per-call-injection` — Compare optional `api_client` parameters against constructor injection for command-level test seams.

## Beliefs

- `reasons-cli-has-29-import-sites` — There are 29 `from reasons.cli import ...` matches: 28 under `tests/` plus `reasons_lib/cli.py:2`.
- `main-is-the-dominant-import` — 18 of the 29 import sites import `main`; the remaining 11 import command functions, private helpers, or `*`.
- `pyproject-entrypoint-targets-main` — `pyproject.toml` maps `reasons` to `reasons.cli:main` and `reasons-mcp` to `reasons.mcp_server:main`.
- `cli-commands-call-api-globally` — In the observed first 220 lines of `reasons/cli.py`, command functions call module-level `api.*` and pass `**_backend_kwargs(args)`.
- `direct-command-tests-depend-on-module-functions` — Tests directly import `cmd_show`, `cmd_search_sources`, `cmd_pull`, `cmd_import_hf`, `cmd_publish`, `_backend_kwargs`, and `_require_sqlite`, so a class-based conversion needs shims or test edits.
