---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Function: cmd_what_if in reasons/cli.py

# `cmd_what_if` — `reasons/cli.py`

`cmd_what_if` is the argparse handler for the `reasons what-if` subcommand. It runs a **read-only simulation** ("dry run") of one of three belief-revision operations — `retract`, `assert`, or `supersede` — and prints the cascade of nodes that would flip OUT or IN if the operation were actually applied. The database is never modified; every report ends with an explicit `(database NOT modified)` disclaimer.

In a reason-maintenance system, retracting a premise can silently invalidate a whole tree of derived beliefs (and can revive beliefs that were being suppressed by it). This command lets you preview the blast radius *before* committing with the real `retract` / `assert` / `supersede` commands.

## 1. Purpose

- Implements `reasons what-if <action> <node_id>` — registered in `main()` under the `"what-if"` dispatch key, with subparser help text: *"Simulate retracting, asserting, or superseding a node (read-only)"*.
- It is the dry-run counterpart of `cmd_retract`, `cmd_assert`, and `cmd_supersede`.
- It follows the file's stated design: *"Thin wrappers around reasons.api — each command calls an api function and formats the result dict for terminal output."* The actual simulation logic lives in `api.what_if_retract` / `api.what_if_assert` / `api.what_if_supersede`; this function validates arguments, dispatches, and formats output.

## 2. Contract

**Preconditions**
- `args` is the argparse `Namespace` from the `what-if` subparser: `action` ∈ {`retract`, `assert`, `supersede`} (enforced by `choices` in the parser, **not** by this function), `node_id` (str), optional `--text` / `--new-id`, plus global backend flags (`--db`, `--pg`, `--domain-id`/`--project-id` or matching env vars).
- The database must exist and contain `node_id` — otherwise the api layer raises `KeyError` → exit 1.
- For `supersede`, `--text` must be present and non-empty.

**Postconditions**
- Success: a simulation report (or no-op message) on stdout, exit code 0, database unchanged.
- Failure: error message on stderr, exit code 1.

**Invariants**
- No writes occur at this layer; the function *trusts* the api's what-if functions to be side-effect-free. The only enforcement of read-only-ness is the help text and the printed disclaimer — nothing in code verifies it.
- Exit code 0 covers both no-op and effective simulations; callers cannot distinguish the two by exit status, only by parsing stdout.

## 3. Parameters

The single parameter is `args: argparse.Namespace`. Fields consumed:

| Field | Type | Meaning | Edge cases |
|---|---|---|---|
| `args.action` | `str` | Which simulation to run | The `else` branch treats *anything* other than `"retract"`/`"supersede"` as `assert` — safe only because argparse validates `choices` |
| `args.node_id` | `str` | Node to simulate | Unknown id → `KeyError` from api → exit 1 |
| `args.text` | `str` or `None` | Replacement text for `supersede` | `None` or `""` → stderr + exit 1; whitespace-only (`--text " "`) **passes** the `if not text` check and is forwarded to the api |
| `args.new_id` | `str` or `None` | Custom successor id for `supersede` | If `None`, the api auto-generates one; the generated id is echoed back via `result['new_id']`, so the user learns the id they *would* get |
| backend fields | various | `--db`, `--pg`, `--domain-id`/`--project-id`, consumed indirectly via `_backend_kwargs(args)` | `--pg` without a domain id → `_backend_kwargs` prints its own error and exits 1 |

Note: `getattr(args, "text", None)` / `getattr(args, "new_id", None)` are defensively written. With the real subparser both attributes always exist (argparse defaults them to `None`); the `getattr` fallbacks only matter if the function is invoked directly with a hand-built `Namespace` (e.g., in tests).

## 4. Return Value

`None`. Like every `cmd_*` in this file, it is side-effect-driven: output goes to stdout/stderr, and errors terminate via `sys.exit(1)`. The api result dict is local and never returned; the early `return` statements end the process with exit code 0.

## 5. Algorithm

1. `action = args.action`.
2. Inside a `try` (so `KeyError` from the api becomes a clean exit):
   - **`retract`** → `api.what_if_retract(args.node_id, **_backend_kwargs(args))`. If the result carries a truthy `already_out` flag, print `"<node_id> is already OUT — nothing to simulate."` and return (exit 0).
   - **`supersede`** → validate first: `text = getattr(args, "text", None)`; if falsy, print `Error: --text is required for what-if supersede` to stderr and `sys.exit(1)` **before** any api call. Otherwise call `api.what_if_supersede(args.node_id, text, new_id=custom_new_id, **_backend_kwargs(args))`, then apply the same `already_out` early return (supersede implies retracting the old node, so an already-OUT target is a no-op too).
   - **`else` (= `assert`)** → `api.what_if_assert(args.node_id, **_backend_kwargs(args))`; a truthy `already_in` flag prints `"<node_id> is already IN — nothing to simulate."` and returns.
3. `except KeyError` → print `Error: <e>` to stderr, exit 1. This is the codebase's "node not found" convention: the api raises `KeyError` with a message, and `KeyError.__str__` is `repr(...)` of its argument, so the message prints with surrounding quotes (`Error: 'some-node'`).
4. Rendering (after the `try`, so a `KeyError` raised here would be an unhandled traceback — the code assumes a well-formed result):
   - **`supersede`**: print `What if '<node_id>' were superseded by '<result['new_id']>'?` — this also reveals the auto-generated successor id when `--new-id` was omitted. Then:
     - If `result["retracted"] or result["restored"]` is truthy → delegate to `_print_what_if_results(result, "supersede", args.node_id)`.
     - Otherwise → print `Superseding <node_id> would affect no other nodes.` plus `Total: <node_id> → <new_id> (database NOT modified)`.
   - **`retract` / `assert`**: delegate entirely to `_print_what_if_results(result, action, args.node_id)`.

`_print_what_if_results` (same file) renders:
- Both lists empty → `"(Retracting|Asserting) <node_id> would affect no other nodes."` (unreachable for supersede, which pre-checks).
- Otherwise, a `Would go OUT:` section from `result["retracted"]` and a `Would go IN:` section from `result["restored"]`. Items are dicts (`id`, `text`, `depth`, `dependents`); the formatter emits `--- depth N ---` separators whenever depth *changes* between consecutive items, truncates text to 80 chars, and annotates non-zero dependent counts with `(N dependents)`.
- A final `Total: N would go OUT, M would go IN (database NOT modified)` line.

**Quirk:** when supersede delegates to `_print_what_if_results`, the helper's ternary `verb = "retracted" if action == "retract" else "asserted"` maps `"supersede"` to `"asserted"`, so the output contains *two* headers: `What if 'X' were superseded by 'Y'?` followed by `What if 'X' were asserted?`. The helper's docstring says it was written for "what-if retract and assert"; the supersede reuse stretches it.

## 6. Side Effects

- **stdout**: simulation report, no-op messages, supersede header.
- **stderr**: error messages (missing `--text`, unknown node, backend misconfiguration).
- **Process exit codes**: 0 on success/no-op, 1 on error.
- **No database writes, no file I/O** at this layer. `_backend_kwargs` reads environment variables (`REASONS_PG_CONNINFO`, `REASONS_DOMAIN_ID`, `REASONS_PROJECT_ID`) and may itself `sys.exit(1)`.

## 7. Error Handling

| Condition | Detection | Handling | Exit |
|---|---|---|---|
| Unknown `node_id` | api raises `KeyError` | caught, `Error: <e>` → stderr | 1 |
| `--text` missing/empty (supersede) | `if not text` before the api call | stderr message | 1 |
| `--pg` without domain id | `_backend_kwargs` | its own stderr message | 1 |
| Node already in target state | `already_out` / `already_in` flags | informational stdout message | **0** |

Notably **not** handled: only `KeyError` is caught. Compare `cmd_supersede`, which catches `(KeyError, ValueError)`. If `api.what_if_supersede` raises `ValueError` (e.g., a `--new-id` colliding with an existing node), it escapes as an unhandled traceback. Likewise, `result['new_id']`, `result["retracted"]`, `result["restored"]` are accessed with `[]` *after* the `try` block, so a malformed api result would traceback instead of producing a clean error (in practice the api contract guarantees these keys).

## 8. Usage Patterns

```bash
reasons what-if retract some-belief
reasons what-if assert some-belief
reasons what-if supersede old-belief --text "Revised statement"            # new id auto-generated
reasons what-if supersede old-belief --text "Revised statement" --new-id v2
reasons what-if retract some-belief --db other.db
reasons what-if retract some-belief --pg "postgres://…" --domain-id acme
```

Registered in `main()` as `"what-if": cmd_what_if`. Typical workflow: run `what-if` to preview the cascade, then commit with the real `retract` / `assert` / `supersede`. Unlike many commands in this file (which call `_require_sqlite`), what-if supports **both** SQLite and PostgreSQL backends via `_backend_kwargs`. Scripts wrapping this command must parse stdout for results — the exit code cannot distinguish no-op from effective simulation. Related tests live in `tests/test_cli.py`.

## 9. Dependencies

- `reasons.api` (top-level `from . import api`): `what_if_retract`, `what_if_assert`, `what_if_supersede` — the actual simulation engines and the source of the result-dict contract (`retracted`, `restored`, optional `already_out`/`already_in`, `new_id` for supersede).
- `_backend_kwargs` (same file): maps CLI/env configuration to `{"db_path": args.db}` or `{"pg_conninfo": ..., "domain_id": ...}`, splatted into every api call.
- `_print_what_if_results` (same file): shared renderer.
- `sys` (stderr, exit codes); `os`/env indirectly via `_backend_kwargs`.

## Assumptions not enforced by the type system

1. `args.action` is one of the three argparse choices — the `else` branch silently aliases any other value to `assert`.
2. The api result dict is well-formed, and `retracted`/`restored` items arrive **pre-sorted by `depth`** — the formatter's separators only react to *changes*, so unsorted input would emit a separator per item.
3. The api's `KeyError` argument is a user-presentable message (printed verbatim, including Python's added quotes).
4. `api.what_if_*` are genuinely read-only — nothing in this layer verifies it; the guarantee lives in the api layer.
5. Whitespace-only `--text` is accepted as valid input.

---

## Topics to Explore

- [function] `reasons/api.py:what_if_supersede` — Where the simulation actually happens: how a successor node is drafted, how the cascade is computed without persisting, and how `new_id` is auto-generated when `--new-id` is omitted.
- [function] `reasons/cli.py:_print_what_if_results` — The shared renderer for all three actions; compare its "retract/else asserted" verb logic and its docstring against the supersede call site that produces the double header.
- [function] `reasons/cli.py:cmd_retract` — The mutating counterpart; note the different result contract (`went_out`/`went_in` via `_print_cascade`, plus restoration hints) versus the what-if preview's `retracted`/`restored` with depth metadata.
- [file] `tests/test_cli.py` — How the what-if command's dispatch, early exits, and output formatting are exercised.
- [general] `truth-maintenance-systems` — Doyle's TMS / de Kleer's ATMS background: SL/CP justifications, outlists (`unless`), and why retracting one node both knocks dependents OUT and restores nodes that were suppressed by it.

## Beliefs

- `what-if-performs-no-writes` — `cmd_what_if` issues no database writes; it only invokes the `api.what_if_*` simulation functions, and every report it prints states "(database NOT modified)".
- `what-if-requires-text-for-supersede` — The supersede action exits 1 with a stderr message when `--text` is missing or empty; retract and assert require no extra arguments.
- `what-if-exits-zero-on-noop` — When the target node is already in the simulated state (`already_out` for retract/supersede, `already_in` for assert), the command prints an informational stdout message and exits 0.
- `what-if-catches-only-keyerror` — `cmd_what_if` handles only `KeyError` from the api layer; any other exception type (e.g., `ValueError`, which `cmd_supersede` also catches) propagates as an unhandled traceback.
- `what-if-supersede-dual-header` — A supersede simulation that affects other nodes prints both "What if 'X' were superseded by 'Y'?" and "What if 'X' were asserted?", because `_print_what_if_results` maps every non-retract action to the verb "asserted".
