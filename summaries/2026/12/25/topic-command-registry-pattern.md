---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Search for differently named registry patterns such as `_COMMAND_MAP`, `_DISPATCH_TABLE`, `ACTIONS`, or `SUBCOMMANDS`.

# Registry-Pattern Search: A Definitive Negative Result (With One Caveat)

## What this search was checking

Many Python CLIs dispatch commands through a **table-driven registry**: a module-level dict (or decorated collection) maps command-name strings to handler functions — e.g. `_COMMAND_MAP = {"add": cmd_add, ...}` — and a generic entry point looks up the handler at runtime. Searching for names like `_COMMAND_MAP`, `_DISPATCH_TABLE`, `ACTIONS`, `SUBCOMMANDS`, and cousins (`registry`, `_HANDLERS`, `_VERBS`, `_ROUTES`, `_OPS`) is the standard reconnaissance step to find that wiring.

## The grep evidence: zero matches across every naming variant

All four probes came back empty:

| Probe | Pattern | Matches |
|---|---|---|
| Named registry patterns | `_COMMAND_MAP\|_DISPATCH_TABLE\|SUBCOMMANDS\|ACTIONS` | 0 |
| Dispatch variants | `[Dd]ispatch` | 0 |
| Other registry conventions | `[Rr]egistry\|_HANDLERS\|_VERBS\|_ROUTES\|_OPS\|command_map\|handler_map` | 0 |
| Dict-style handler mapping | `"<name>": cmd_...` literals | 0 |

The `[Dd]ispatch` result is especially telling: the word "dispatch" doesn't appear *anywhere* — not even as a function like `dispatch_command()`. **This codebase does not use a registry/dispatch-table pattern** (within the searched scope).

## What the code uses instead: flat `cmd_*` handler functions

`reasons/cli.py` (4,468 lines) declares one module-level function per command, each taking argparse's `args` namespace. Within the observed first 300 lines (line numbers below are 0-indexed offsets from the excerpt, so treat them as approximate):

| Handler | ≈Line | Wraps |
|---|---|---|
| `cmd_init` | 17 | `api.init_db` |
| `cmd_add` | 41 | `api.add_node` |
| `cmd_add_justification` | 70 | `api.add_justification` |
| `cmd_remove_justification` | 92 | `api.remove_justification` |
| `cmd_retract` | 138 | `api.retract_node` |
| `cmd_mark_duplicate` | 154 | `api.mark_duplicate` |
| `cmd_mark_superseded` | 177 | `api.mark_superseded` |
| `cmd_defeat_justification` | 200 | `api.defeat_justification` |
| `cmd_defeat_with_scope` | 233 | `api.defeat_with_scope` |
| `cmd_migrate_defeaters` | 284 | `api.migrate_retract_to_defeaters` |

Plus output helpers: `_warn_multi_premise` (≈34), `_print_cascade` (≈113), `_print_restoration_hints` (≈127), and a shared `_backend_kwargs(args)` helper referenced in every handler (first at ≈22) but defined beyond the excerpt.

The module docstring (lines 0–4) states the architecture plainly: *"Thin wrappers around reasons.api — each command calls an api function and formats the result dict for terminal output."*

**The "registry" is implicit — it's a naming convention.** Command names map deterministically to handlers: the help text in `_print_restoration_hints` (≈133) tells users to run `reasons add-justification ... --sl ... --any`, which corresponds to `cmd_add_justification`. Kebab-case command → `cmd_<snake_case>` function. To enumerate commands, grep `^def cmd_` — not `_COMMAND_MAP`.

Every handler follows the same implicit contract (this is what a registry *would* be dispatching to):
1. **PG guard** — several commands hard-fail under PostgreSQL mode by checking `args.pg` or `REASONS_PG_CONNINFO`, then `sys.exit(1)` (all five of `mark-duplicate`, `mark-superseded`, `defeat-justification`, `defeat-with-scope`, `migrate-defeaters` — note these also bypass `_backend_kwargs` and hardcode `db_path=args.db`).
2. **One `api.*` call** with `**_backend_kwargs(args)` (or explicit `db_path`).
3. **Error contract** — catch `(KeyError, ValueError, IndexError)`, print `Error: {e}` to stderr, `sys.exit(1)`.
4. **Format the result dict** to stdout, including cascade output via `_print_cascade`.

There's no registry hiding behind the compatibility package either: `reasons_lib/cli.py` is 3 lines — a docstring plus `from reasons.cli import *` (line 2). Pure re-export shim.

## Caveat: one observation is internally inconsistent

The grep for `add_parser|set_defaults` returned **0 matches**, yet `reasons/cli.py` imports `argparse` (line 6) and its help text references the `add-justification` subcommand (≈133). An argparse CLI with subcommands *must* call `add_parser` somewhere — typically paired with the de-facto dispatch idiom `set_defaults(func=cmd_add)`. We only observed lines 0–299 of a 4,468-line file, so the parser-construction code (presumably a `main()` near the bottom) was never captured, and the zero-match greps almost certainly did not actually cover `reasons/cli.py` (or were mis-scoped).

So the defensible conclusion is narrower than "no dispatch exists":

- ✅ No dict-based registry under any common name exists in the searched scope.
- ✅ The handler-side convention is unambiguous: `cmd_*` functions, directly referenced.
- ❓ The exact binding of command names → handlers (argparse `add_parser`/`set_defaults`, a spec list, or if/elif) is **unobserved** — it lives in `reasons/cli.py` lines ~300–4468.

## What's missing from the observations

1. Lines 300–4468 of `reasons/cli.py`, especially the parser-construction/`main()` region.
2. The definition of `_backend_kwargs` (used by every handler, never shown).
3. A correctly-scoped re-run of the greps (`add_parser`, `set_defaults(func=`, `parse_args`) plus the console-script entry point config to find the true entry path.
4. Whether `reasons/api.py` itself contains any registry-like structures — the zero-match greps may not have covered it.

## Topics to Explore

- [function] `reasons/cli.py:main` — Presumed-but-unobserved entry point where argparse subparsers are built and bound to `cmd_*` handlers; read the tail of the file to learn whether dispatch uses `set_defaults(func=...)`, a declarative spec loop, or explicit branching.
- [function] `reasons/cli.py:_backend_kwargs` — Shared helper invoked by every handler (first at ≈line 22) to select the SQLite vs. PostgreSQL backend; defined beyond the observed excerpt.
- [file] `reasons/api.py` — The business-logic layer every `cmd_*` function wraps; check whether any lookup-table patterns live there, since the zero-match greps may not have covered it.
- [general] `argparse-dispatch-idiom` — The `sub.add_parser("x").set_defaults(func=cmd_x)` pattern; knowing it lets you recognize the dispatch site instantly when you reach the unobserved region of `cli.py`.
- [repo] `pyproject.toml` — Console-script entry-point declaration that determines which module/function the `reasons` executable invokes, closing the loop from shell invocation to `cmd_*` handler.

## Beliefs

- `cli-contains-no-named-registry` — No symbol named `_COMMAND_MAP`, `_DISPATCH_TABLE`, `ACTIONS`, `SUBCOMMANDS`, or any `dispatch`/`registry`/`_HANDLERS`/`_VERBS`/`_ROUTES`/`_OPS` variant exists in the searched scope; command dispatch in this codebase is not a named lookup table.
- `cli-handlers-follow-cmd-prefix-convention` — Every command handler in `reasons/cli.py` is a module-level `cmd_*` function taking one `args` namespace, and each wraps exactly one call into `reasons.api`.
- `cli-handler-error-contract` — `cmd_*` handlers catch `(KeyError, ValueError, IndexError)`, print `Error: {e}` to stderr, and exit with status code 1 on failure.
- `five-cmd-handlers-reject-pg-backend` — `cmd_mark_duplicate`, `cmd_mark_superseded`, `cmd_defeat_justification`, `cmd_defeat_with_scope`, and `cmd_migrate_defeaters` exit(1) when `--pg` or `REASONS_PG_CONNINFO` is set, because no PgApi implementation exists for them.
- `cli-dispatch-wiring-lives-in-unobserved-region` — The subcommand-to-handler binding must exist in `reasons/cli.py` between lines ~300 and 4468 (argparse imported at line 6; `reasons add-justification` referenced in help text at ≈133), so the zero-match `add_parser|set_defaults` grep reflects incomplete search coverage, not absent dispatch.
