---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Understand whether the CLI uses `set_defaults(func=...)`, a dict registry, or dynamic `getattr` dispatch.

# How the `reasons` CLI dispatches commands

**TL;DR:** `set_defaults(func=...)` is definitively ruled out. The 138 `getattr` calls are **not** dispatch — every one of the ~30 surfaced matches is defensive access of optional argparse attributes (`getattr(args, "pg", None)`, etc.). Whether the actual dispatch is a dict registry, a convention-based `getattr`/`globals()` lookup, or an if/elif chain **cannot be confirmed from these observations**: the dispatch site lives in the ~91% of `reasons/cli.py` (4,468 lines, only 400 read) that was never observed, and the one grep designed to find it returned a false negative.

| Candidate mechanism | Verdict | Evidence |
|---|---|---|
| `set_defaults(func=...)` | ❌ Ruled out | Literal grep: **0 matches** |
| Dynamic `getattr` dispatch | ❓ Unresolved | 138 matches; all ~30 shown are `getattr(args, "opt", default)` argument access, none dispatch-shaped |
| Dict registry | ❓ Unresolved | Detecting grep was invalid (see §3); a local dict in `main()` would evade every grep run |

## 1. `set_defaults` is ruled out — and the zero is trustworthy

The grep for `set_defaults` returned zero matches. We know this grep actually searched the full file rather than just the 400 lines read, because the `getattr` grep produced matches at lines 424–461, well past the read window. So the classic pattern (`sub.add_parser("add").set_defaults(func=cmd_add)`) genuinely does not exist anywhere in `reasons/cli.py`.

## 2. The `getattr` calls are argument access, not dispatch

There are 138 `getattr` occurrences; the ~30 surfaced matches (lines 22–461) all follow one idiom: `getattr(args, "<option>", <default>)`, used when a handler might receive a namespace that lacks that option. Three clusters:

- **Optional per-command flags:** `namespace`, `any`, `access_tags`, `example`, `source_type`, `accepted_pr` in `cmd_add` (lines 44–61, 65); `defeater_id`/`reason_type` in the defeat commands (209–210, 252, 261); `node_ids` (290); the `--type` filter (329); query filters `all`/`status`/`premises`/`limit` (457–461).
- **The `--pg` backend guard**, repeated verbatim in six handlers (lines 156, 178, 200, 231, 286, 323): `if getattr(args, "pg", None) or os.environ.get("REASONS_PG_CONNINFO"):` — these commands (`mark-duplicate`, `mark-superseded`, `defeat-justification`, `defeat-with-scope`, `migrate-defeaters`, `classify-defeaters`) hard-fail with exit 1 on the PostgreSQL backend.

A telling detail: those same handlers read `args.db` **directly** (`db_path=args.db`) while guarding `pg` with `getattr`. So `--db` is evidently added to every subparser, `--pg` is not, and handlers are written to tolerate heterogeneous namespaces. This is namespace-tolerance, not dispatch — and it hints handlers may be invoked outside their own subparser (note the second entry point `reasons-mcp = "reasons.mcp_server:main"` in `pyproject.toml` and the `reasons_lib/cli.py` star-import shim). **Caveat:** the match list was truncated at ~30 of 138, so a dispatch-shaped `getattr(sys.modules[__name__], ...)` deeper in the file cannot be excluded.

## 3. The registry/subparser grep is a false negative — discard it

The pattern `(add_parser|subparsers|COMMANDS|handlers\s*=)` returned zero matches, yet a subcommand CLI like this one *must* call `add_subparsers()` somewhere — the code itself prints `reasons add-justification {hint['node_id']} --sl {surviving} --any` as a user-facing suggestion in `_print_restoration_hints`, and every handler receives an argparse-shaped `args` object. The only consistent explanation is that the search tool treated the parenthesized pattern as a **literal string**, so it tells us nothing about `add_parser`, `COMMANDS`, or `handlers =` individually. In particular, a dict registry defined as a local inside `main()` (e.g., `commands = {"add": cmd_add, ...}`) would have evaded every grep that was run — the searches only would have caught an uppercase `COMMANDS` or `handlers =` had the regex actually worked.

## 4. Strong circumstantial evidence for *convention-based* dispatch

The first ~460 lines define a flat set of module-level handlers with a rigid naming convention: `cmd_init` (~line 17), `cmd_add` (~41), `cmd_add_justification` (~68), `cmd_remove_justification`, `cmd_retract`, `cmd_mark_duplicate` (~153), `cmd_mark_superseded`, `cmd_defeat_justification` (~197), `cmd_defeat_with_scope` (~228), `cmd_migrate_defeaters` (~283), `cmd_classify_defeaters` (~320), `cmd_assert`, and more past the read window.

Crucially, **dashed CLI verbs map to underscored handlers**: `add-justification` → `cmd_add_justification`, `defeat-with-scope` → `cmd_defeat_with_scope`, `migrate-defeaters` → `cmd_migrate_defeaters`. That dash→underscore transform plus the `cmd_` prefix is exactly the precondition for a lookup like `getattr(sys.modules[__name__], f"cmd_{args.command.replace('-', '_')}")` or `globals()[...]` — but it is *equally* compatible with a dict registry whose values are those same functions. The naming convention alone cannot discriminate between the two.

## What's missing to close the question

- **`main()`** — `[project.scripts]` binds the `reasons` executable to `reasons.cli:main`, and it does not appear in the first 400 lines. It is the dispatch site.
- **The `add_subparsers()`/`add_parser()` wiring** and whatever connects a parsed verb to its `cmd_*` handler.
- **`_backend_kwargs(args)`** — called by most handlers but never shown; likely the densest concentration of the `getattr(args, ...)` idiom.

My inference, clearly labeled as inference: `set_defaults` is out; a 4,468-line file with dozens of verbs makes a hand-written if/elif chain unlikely; so the answer is almost certainly either a dict registry inside `main()` or a convention-based `getattr`/`globals()` lookup — both sitting in the unread 91% of the file.

## Topics to Explore

- [function] `reasons/cli.py:main` — The entry point per `[project.scripts]` and the actual dispatch site; read lines ~400–4468 to see how parsed verbs route to `cmd_*` handlers.
- [function] `reasons/cli.py:_backend_kwargs` — Referenced by nearly every handler but never shown; explains how `--db`/`--pg`/`REASONS_PG_CONNINFO` are extracted and why the `getattr(args, ..., default)` idiom is pervasive.
- [file] `reasons/mcp_server.py` — The second console script (`reasons-mcp`); if it reuses `cmd_*` handlers with non-argparse namespaces, that justifies the duck-typed argument access and reveals handlers as a shared API surface.
- [file] `reasons/api.py` — Per the module docstring, every CLI command is a thin wrapper around an `api` function; this defines the result-dict contract (`changed`, `went_out`, `went_in`, `restoration_hints`) the handlers format.
- [general] `dispatch-verification-greps` — Re-run discovery with single literal patterns (`def main`, `add_subparsers`, `parse_args`, `"cmd_"`, `globals(`) because the alternation pattern `(add_parser|...)` was treated as a literal string and silently returned a false negative.

## Beliefs

- `cli-does-not-use-set-defaults` — The string `set_defaults` occurs zero times in the codebase, so argparse's `set_defaults(func=...)` dispatch pattern is definitively not used.
- `reasons-script-maps-to-cli-main` — `[project.scripts]` in `pyproject.toml` binds the `reasons` executable to `reasons.cli:main`, so all command dispatch lives in `main()` inside `reasons/cli.py`.
- `cli-getattr-accesses-args-namespace` — Every surfaced `getattr` in `reasons/cli.py` reads an optional attribute from the parsed `args` namespace with a default (e.g., `getattr(args, "pg", None)` at line 156), never a module or globals object.
- `cli-dash-verb-maps-to-underscore-handler` — Each dashed CLI verb corresponds to an underscored `cmd_*` handler (`add-justification` → `cmd_add_justification`), the precondition for name-convention-based dispatch.
- `defeater-commands-reject-pg-backend` — Six handlers (lines 156, 178, 200, 231, 286, 323) exit with status 1 when `--pg` or `REASONS_PG_CONNINFO` indicates the PostgreSQL backend, because no PgApi implementation exists for them.
