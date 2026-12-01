---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Decide whether to extract a CLI runner function, a runner class, or dependency-injected callables.

## Decision: CLI runner function vs. runner class vs. dependency-injected callables

### What the observations actually show

The CLI module (`reasons/cli.py`, 4192 lines) is structured as a **collection of module-level `cmd_*` functions plus a `main()` dispatcher**. The docstring is explicit about the design intent:

> "Thin wrappers around reasons.api — each command calls an api function and formats the result dict for terminal output." (`reasons/cli.py`, lines 2–3)

Concrete structural evidence:

- **Every `cmd_*` function is a plain function receiving an `argparse` `Namespace`**, e.g. `cmd_init(args)`, `cmd_add(args)`, `cmd_add_justification(args)`, `cmd_retract(args)`, `cmd_mark_duplicate(args)`, `cmd_defeat_with_scope(args)`, `cmd_migrate_defeaters(args)`, `cmd_classify_defeaters(args)`, `cmd_what_if(args)`, `cmd_status(args)`.
- **Delegation is via a module-level import**: `from . import api` (`reasons/cli.py` line 13). Every command calls `api.<method>(...)` (`api.init_db`, `api.add_node`, `api.add_justification`, `api.retract_node`, `api.get_status`, …).
- **Backend selection is a functional seam, not object state**: `_backend_kwargs(args)` is splatted into each `api.*` call (e.g. `cmd_init`, `cmd_retract`, `cmd_add`), and `_require_sqlite` is the counterpart that some subcommands import directly (`tests/test_pg_dispatch.py:15`).
- **Shared formatting is factored into helper functions**, not methods: `_print_cascade`, `_print_restoration_hints`, `_warn_multi_premise`, `_print_what_if_results`, `_parse_visible_to`.
- **No class is visible** across the first 500 lines and none is referenced anywhere in the test imports.

### How each option fits

**Runner function** — Already exists. `reasons/cli.py:main` is the console entry point declared in `pyproject.toml`:

```
[project.scripts]
reasons = "reasons.cli:main"
```

This pins `main` to a *function* (string target `module:attribute`). Converting `main` to a class method would require a wrapper function anyway, so the entrypoint constraint argues for keeping the runner as a function.

**Runner class** — Poor fit given the current shape:

1. **No cross-command state.** Each `cmd_*` reads from `args`, calls `api.*`, prints, and exits. There is no session, connection cache, or config object that would justify an instance.
2. **The test surface imports plain functions.** `tests/test_roundtrip.py:111` and `:123` import `cmd_show`; `tests/test_search_sources.py:112,126,141` import `cmd_search_sources`; `tests/test_source_type.py:54,66` also import `cmd_show`; `tests/test_hf_default_org.py:215,220` import `cmd_pull`, `cmd_import_hf`, `cmd_publish`. A class refactor would break ~28 import sites (see `find_cli_entrypoint_usages.total_count: 28`), including `from reasons.cli import main` in `tests/test_cli.py:10` and 15+ other test files.
3. **The test harness assumes function-level invocation.** `tests/test_cli.py:17–24` builds an argv list and calls `main()` under `patch.object(sys, "argv", …)` + `patch.object(sys, "stdout"/"stderr", …)`, catching `SystemExit` to read `e.code`. That's a functional contract.

**Dependency-injected callables** — Partially present already, and this is the strongest direction to formalize. The `api` module is the natural DI seam:

- Every command is a thin wrapper that translates CLI args → `api.*` call → terminal text.
- Tests today exercise `api` end-to-end against a real SQLite file (`tests/test_cli.py` uses a `db_path` fixture and real `cmd_*` behavior). That means switching to injected callables is **not** needed to make the current tests pass — it would only reduce coupling if you wanted to mock `api` per test.
- `_backend_kwargs(args)` and `_require_sqlite` already provide argument-driven backend selection (`--db` vs `--pg` / `REASONS_PG_CONNINFO` checks in `cmd_mark_duplicate`, `cmd_mark_superseded`, `cmd_defeat_justification`, `cmd_defeat_with_scope`, `cmd_migrate_defeaters`, `cmd_classify_defeaters`). That's a partial DI mechanism at the *backend* layer, not the *function* layer.

### Recommendation

For the decision you must make:

1. **Keep `main()` as a runner function.** The `[project.scripts]` entrypoint and the 20+ tests importing `reasons.cli:main` lock this in. Introducing a runner class would be a large, low-value refactor.
2. **Keep `cmd_*` as plain callables**, because tests import them individually (`cmd_show`, `cmd_search_sources`, `cmd_pull`, `cmd_import_hf`, `cmd_publish`) and call them with an `argparse.Namespace`-like object.
3. **Treat `api` as the dependency-injection boundary you already have.** If you need narrower unit tests, prefer **injecting `api` per-call** (e.g. `def cmd_add(args, *, api=api)` or a `_dispatch(cmd, args, api=api)` wrapper) over introducing a runner class. This preserves the "thin wrapper" intent stated on line 2 of `reasons/cli.py` and reaches all ~28 existing import sites without breaking them.
4. **`reasons_lib/cli.py` is a re-export shim** (`from reasons.cli import *`), so whichever surface you keep must remain importable from `reasons.cli` for backwards compatibility.

The main *unresolved* pressure is the **4192-line file size**, but that is a module-organization question (split `cmd_*` into submodules and re-export in `reasons/cli.py`), not a runner-function/class/DI question. Do not conflate the two.

### What would change this recommendation

- If `cmd_*` acquired shared mutable state (a cached connection, a live `pg` session, a context for `--verbose`), a runner class becomes defensible.
- If `api` gained a Protocol/interface and tests wanted to inject fakes, promoting `api` to an explicit parameter is lighter than a class.
- If the entrypoint were rewritten (e.g. `reasons = "reasons.cli:CLIRunner().__call__"`), the class option becomes viable — but no evidence of that exists in `pyproject.toml`.

### What is missing from the observations

- The body of `main()` (argparse setup, subparsers, dispatch table) is not in the first 500 lines; the decision doesn't hinge on it, but the dispatch table shape tells you whether `main` is one function or one function per subcommand.
- `_backend_kwargs` and `_require_sqlite` implementations aren't shown — only their import in `tests/test_pg_dispatch.py:15`. Their shape determines whether the DI seam is at the args level or the api level.
- Whether any test monkeypatches `reasons.cli.api` (none of the 500 lines shown do; they use real DBs).
- Full command inventory beyond line ~500 of `reasons/cli.py`.

## Topics to Explore

- [file] `reasons/cli.py` — 4192-line module; determine whether the 500-line sample's function-per-command pattern holds for the rest and whether any command retains cross-invocation state.
- [function] `reasons/cli.py:main` — The argparse parser construction and subcommand dispatch are not shown; confirm it is a single dispatcher function and not a class-based entrypoint.
- [function] `reasons/cli.py:_backend_kwargs` — The dependency-injection seam for SQLite vs PostgreSQL; its signature decides whether injection happens at the `args` level or the `api` level.
- [file] `tests/test_pg_dispatch.py` — Imports `_backend_kwargs` and `_require_sqlite` directly; the closest thing to unit-level testing of the backend seam.
- [general] `runner-class-refactor-cost` — Count the ~28 `from reasons.cli import …` sites and the `[project.scripts]` entrypoint to size the cost of a class-based refactor versus per-call injection.

## Beliefs

- `cli-entrypoint-is-a-function` — `pyproject.toml` declares `reasons = "reasons.cli:main"`, so the console entrypoint is a module-level function, not a class.
- `cli-delegates-to-api` — Every visible `cmd_*` in `reasons/cli.py` calls `api.<method>` (e.g. `api.init_db`, `api.add_node`, `api.retract_node`) and formats the returned dict; the module docstring on line 2 states this contract.
- `cli-backend-selection-uses-args` — `_backend_kwargs(args)` supplies backend parameters to each `api.*` call, making args the current dependency-injection seam rather than an injected object.
- `cli-commands-are-stdlib-only` — `reasons/cli.py` imports only `argparse`, `json`, `os`, `sys`, `pathlib.Path`, `importlib.metadata.version`, and `from . import api`; no CLI framework or DI container is in use.
- `cli-exit-semantics-are-systemexit` — `cmd_*` functions raise `SystemExit` via `sys.exit(1)` on `KeyError`/`ValueError`/`FileExistsError`/`IndexError`, and `tests/test_cli.py:17–24` relies on catching `SystemExit` to assert exit codes.
- `cli-tests-import-functions-directly` — Tests import `main`, `cmd_show`, `cmd_search_sources`, `cmd_pull`, `cmd_import_hf`, `cmd_publish`, `_backend_kwargs`, and `_require_sqlite` as module-level symbols from `reasons.cli` (at least 28 total import sites per `find_cli_entrypoint_usages`).
- `reasons-lib-cli-is-shim` — `reasons_lib/cli.py` is a 3-line re-export (`from reasons.cli import *`) preserved for backwards compatibility, so any surface kept in `reasons.cli` must remain importable unchanged.
- `cli-tests-patch-stdio` — `tests/test_cli.py` invokes `main()` in-process by patching `sys.argv`, `sys.stdout`, and `sys.stderr`, indicating a function-oriented test contract rather than object construction.
