---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Function: cmd_supersede in reasons/cli.py

# `cmd_supersede` — Walkthrough

## Purpose

`cmd_supersede` is the CLI handler for the `reasons supersede` subcommand. It performs a **reversible** supersession: the old belief is put OUT by defeating it with an outlist reference to a new belief, rather than being hard-retracted. If the new belief is later retracted, the old one can come back IN via normal propagation. This contrasts with `cmd_mark_superseded`, which performs a hard retract (status changes permanently to OUT with `superseded_by` metadata) and does not reverse.

The handler accepts two mutually exclusive entry modes:

1. **Supersede an existing belief by ID** — `reasons supersede OLD NEW` — delegates to `api.supersede`.
2. **Create a successor and supersede with it** — `reasons supersede OLD --text "..." [--id CUSTOM]` — delegates to `api.supersede_with_text`.

The functions in this module are "thin wrappers around `reasons.api`" (per the module docstring): parse/validate CLI args, call the API, catch the API's expected exception types, and format the result dict for the terminal.

## Contract

**Preconditions**
- `args` is an `argparse.Namespace` produced by the `supersede` subparser. It must have attributes: `old_id`, `new_id`, `db`. Optionally: `text`, `id`, `transitive`, and either-db-or-pg attributes consumed by `_backend_kwargs`.
- Exactly one of `args.new_id` (truthy) or `args.text` (truthy) must be supplied.
- The old belief `args.old_id` must exist in the database.

**Postconditions (on success)**
- A supersession relationship is established between `old_id` and `new_id` (the new node may have been created if `--text` was used).
- A truth-value cascade has been computed; `result["changed"]` lists nodes whose truth value changed.
- The function prints `Superseded <old_id> by <new_id>` and, if any node changed, `Changed: <comma-joined list>`.
- The function returns `None` — the caller is `commands[args.command](args)` and the CLI exits normally from `sys.exit` only on error.

**Invariants / enforced rules**
- `new_id` and `--text` are mutually exclusive; both or neither is a usage error → exit 1 with a message.
- `--id` (custom successor ID) is ignored unless `--text` is used.

**Assumptions NOT enforced by the type system**
- `args.new_id`, `args.old_id`, and `args.db` are accessed as plain attributes. If a caller constructs a mock `args` missing any of these, this function raises `AttributeError` — while `text`, `id`, and `transitive` use `getattr(..., default)`. This asymmetry means the function assumes the real parser produced `args`, breaking mock-safety for three fields only.
- `args.db` is always present (global parser arg) but on the `--text` branch it is used **directly**, not through `_backend_kwargs`, so `--pg`/`--domain-id` are silently ignored on that path.
- The `--id` flag on the non-text branch is silently ignored, not rejected.

## Parameters

`args` — argparse namespace. Relevant fields:

| Field | Type | From | Meaning |
|---|---|---|---|
| `args.old_id` | `str` | positional (required) | Belief being superseded |
| `args.new_id` | `str \| None` | positional `nargs="?"`, default `None` | Existing successor's ID; `None` when using `--text` |
| `args.text` | `str \| None` | `--text`, default `None` | Replacement text; triggers creation of a successor node |
| `args.id` | `str \| None` | `--id`, default `None` | Custom ID for the auto-created successor (only meaningful with `--text`) |
| `args.transitive` | `bool` | `--transitive`, default `False` | Also defeat ancestors in the supersession chain (version-chain semantics) |
| `args.db` | `str` | global `--db` | SQLite path; used directly in the `--text` branch |
| `args.pg`, `args.domain_id` | `str \| None` | globals | Consumed by `_backend_kwargs` only on the non-text branch |

Edge cases:

- **Empty-string `new_id`**: `new_id = ""` is falsy, so the `not text and not new_id` check trips and the command exits with the "either new_id or --text is required" message — an empty positional ID is treated as absent.
- **Empty-string `text`**: same treatment (falsy), so `--text ""` with no `new_id` also errors out.
- **`--id` alone with no `--text`**: silently ignored — no error, no warning.

## Return Value

Returns `None` on the normal success path (the printed output is the observable effect; the CLI process exits 0 implicitly). On error paths the function calls `sys.exit(1)` after printing a message to stderr. Uncaught exceptions (anything not in `(KeyError, ValueError)`) propagate to the caller and, at the top of `main()`, would surface as a traceback.

Callers are expected to treat `cmd_supersede` as a terminal command — they don't consume a return value.

## Algorithm

1. Read inputs:
   - `new_id = args.new_id`
   - `text = getattr(args, "text", None)`
   - `custom_id = getattr(args, "id", None)`
2. **Validate mutual exclusivity**: if both `text` and `new_id` are truthy → stderr error *"cannot specify both new_id and --text"*, exit 1.
3. **Validate at least one source**: if both are falsy → stderr error *"either new_id or --text is required"*, exit 1.
4. Read `transitive = getattr(args, "transitive", False)`.
5. **Dispatch inside a try block**:
   - **Text branch** (`if text:`): call
     ```python
     api.supersede_with_text(args.old_id, text, new_id=custom_id,
                             db_path=args.db, transitive=transitive)
     ```
     Note `custom_id` is passed as the *new node's* ID, and `args.db` is used directly (SQLite only).
   - **New-id branch** (`else:`): call
     ```python
     api.supersede(args.old_id, new_id, transitive=transitive,
                   **_backend_kwargs(args))
     ```
     Here the backend is chosen via `_backend_kwargs`, so `--pg`/`--domain-id` work.
6. **Error handling** in the try: `except (KeyError, ValueError) as e: print(f"Error: {e}", file=sys.stderr); sys.exit(1)`. `KeyError` covers "old/new belief not found"; `ValueError` covers semantic validation from the API layer (e.g. the API deciding a supersession is invalid). Network/DB errors of other types are *not* caught.
7. **Report**: always prints `Superseded {result['old_id']} by {result['new_id']}`, then `Changed: {joined result['changed']}` only when `result["changed"]` is non-empty.

Note that `_backend_kwargs(args)` itself can `sys.exit(1)` when `--pg` is set without a domain ID. Since it's called inside the try block, that `SystemExit` bypasses the `(KeyError, ValueError)` handler (as it should).

## Side Effects

- **Writes to the database** through the API: either creates a successor node (`--text`) or reuses an existing one, adds an outlist/justification relationship, and re-propagates truth values, mutating the `IN`/`OUT` state of related nodes.
- **stdout**: prints the "Superseded … by …" line and optional "Changed: …" line.
- **stderr**: prints validation or API errors.
- **Process state**: calls `sys.exit(1)` on error — this raises `SystemExit`, unwinding past `commands[args.command](args)` and terminating the process with status 1.
- No config or file writes beyond what the API layer performs.

## Error Handling

| Failure | Where | Behavior |
|---|---|---|
| Both `new_id` and `--text` | validation | stderr message, `sys.exit(1)` |
| Neither `new_id` nor `--text` | validation | stderr message, `sys.exit(1)` |
| `KeyError` (belief not found) | API call | stderr `Error: ...`, `sys.exit(1)` |
| `ValueError` (invalid supersession) | API call | stderr `Error: ...`, `sys.exit(1)` |
| `_backend_kwargs` exits when `--pg` without domain | API branch only | `SystemExit` from inside try — not caught, propagates |
| Anything else (`OSError`, `sqlite3.Error`, `PostgresError`, …) | API call | **not caught** — traceback |
| Missing `args.new_id`/`args.old_id`/`args.db` | any | **not caught** — `AttributeError` |

The only swallows are `KeyError`/`ValueError`; the function will not silently ignore DB connectivity failures.

## Usage Patterns

Typical invocation from the top of `main()`:

```bash
# supersede an existing old belief by another existing belief
reasons supersede old-claim new-claim

# create a successor inline and supersede with it
reasons supersede old-claim --text "new wording of the claim" --id new-claim

# apply version-chain semantics
reasons supersede v1 v2 --transitive
```

Caller obligations:
- Ensure `--text` and `new_id` aren't both passed (the CLI enforces via argparse help text *and* runtime validation).
- Anything invoking `cmd_supersede` directly (e.g. a test) must supply a namespace with `new_id`, `old_id`, and `db` attributes even when using the `--text` path — those are read unconditionally.
- Anything relying on `--pg` must **not** use `--text` against a PostgreSQL-backed network: the text branch hardcodes `db_path=args.db` and will hit the local SQLite file.

Related siblings that share the same domain but different semantics: `cmd_mark_superseded` (irreversible hard retract, SQLite only, explicitly rejects `--pg`), and `cmd_what_if` with `action="supersede"` (read-only simulation, `--text` required, but uses `_backend_kwargs` for backend selection — so it *does* support `--pg`).

## Topics to Explore

- [function] `reasons/api.py:supersede` — The implementation of the reversible outlist-based supersession, including how `transitive` walks the chain.
- [function] `reasons/api.py:supersede_with_text` — How a successor node is created (and whether the custom `--id` is auto-generated when omitted), and why it only takes `db_path` rather than a backend abstraction.
- [function] `reasons/cli.py:_backend_kwargs` — The `--pg` vs `--db` selection logic, and why it matters that the `--text` branch bypasses it.
- [function] `reasons/cli.py:cmd_mark_superseded` — The irreversible counterpart with explicitly declared SQLite-only support, so you can compare the intentional vs accidental backend-limiting patterns.
- [function] `reasons/cli.py:cmd_what_if` — Read-only supersede simulation; useful for confirming that the `supersede`/`supersede_with_text` result dicts share the same schema.

## Beliefs

- `supersede-is-reversible-via-outlist` — `cmd_supersede` implements reversible supersession by adding an outlist defeater, unlike `cmd_mark_superseded` which hard-retracts with `superseded_by` metadata.
- `supersede-rejects-both-and-neither` — The command exits 1 if both `new_id` and `--text` are provided, or if neither is provided; empty strings on either are treated as absent.
- `custom-id-used-only-with-text` — `args.id` (`--id`) is only passed to `api.supersede_with_text`; if `--id` is given without `--text` it is silently ignored, with no error emitted.
- `supersede-text-path-is-sqlite-only` — The `--text` branch hardcodes `db_path=args.db`, ignoring `--pg`/`--domain-id` that the `new-id` branch honors via `_backend_kwargs`.
- `supersede-catches-key-value-errors-only` — Only `KeyError` and `ValueError` from the API layer are translated to "Error: …" + `sys.exit(1)`; all other exceptions (including `_backend_kwargs`' own `SystemExit`) bypass the handler.
