---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Function: cmd_retract in reasons/cli.py

## `cmd_retract` — CLI handler for the `retract` command

### Purpose

`cmd_retract` is the terminal-facing handler wired to the `retract` subcommand. It is the "thin wrapper" pattern used throughout `reasons/cli.py`: it forwards the user's request to `api.retract_node`, then formats the returned result dict as human-readable output. Conceptually it is the user-facing entry point for the truth-maintenance operation "mark a belief OUT and cascade the effect through the justification graph."

It exists so the CLI does not have to know about truth values, cascade semantics, or PostgreSQL vs SQLite backends — that logic lives in `reasons.api` and `_backend_kwargs`.

### Contract

**Preconditions (implicit — argparse enforces some):**
- `args.node_id` is a string (required positional in the `retract` subparser).
- `args.reason` exists and is either a `str` or `None` (added as `--reason`).
- `args` also supports the attributes `_backend_kwargs` inspects: `pg`, `db`, `domain_id`, `project_id`.
- The identifier `args.node_id` must actually exist in the backing store, otherwise `api.retract_node` signals the miss by raising `KeyError`.
- The backing store must be reachable; `_backend_kwargs` will `sys.exit(1)` before this function runs its body if `--pg` was passed without a domain id.

**Postconditions:**
- On success, the store reflects the node as OUT (if it was IN) along with any cascaded retractions, and stdout contains a summary line plus any cascade/restoration output.
- On a missing node (`KeyError`), an error message is written to stderr and the process terminates with exit code `1`.

**Invariants / assumptions not enforced by the type system:**
- `api.retract_node` returns a `dict` that **must** contain a `"changed"` key. The access `result["changed"]` is **outside** the `try`, so a malformed result that lacks that key would raise an uncaught `KeyError`.
- `result["changed"]` is treated as a sequence whose truthiness denotes "did anything change?" — an empty list means "already OUT".
- Optional keys `went_out`, `went_in` are read defensively via `result.get(...)` inside `_print_cascade`.
- Optional key `restoration_hints` is only consumed when truthy, and `_print_restoration_hints` assumes each hint has `node_id`, `surviving_premises`, and `all_premises` keys.
- `api.retract_node` uses `KeyError` (not a dedicated exception) to mean "node not found", and does **not** use `ValueError` for domain errors on this path — otherwise it would propagate.

### Parameters

- **`args`** — `argparse.Namespace`. The relevant attributes:
  - `node_id` (str, required): identifier of the belief to retract.
  - `reason` (Optional[str]): free-text rationale stored with the retraction. `None` is normalized to `""` via `args.reason or ""`.
  - `db` (str): SQLite path, plumbed only when `_backend_kwargs` returns the SQLite branch.
  - `pg` (Optional[str]) and `domain_id` (Optional[str]): when the Postgres branch is taken, `_backend_kwargs` returns `{"pg_conninfo": ..., "domain_id": ...}` and may exit if `domain_id` is absent. The `reason` kwarg is always injected by this handler and is not overridable by the caller.

Edge cases:
- Empty `--reason` and omitted `--reason` are indistinguishable — both become `""`.
- `node_id` may point to a node that is already OUT. That is not an error; it becomes the "already OUT" branch.
- If `args.node_id` contains shell-special characters there is no sanitization here — the api layer is responsible for validating the identifier.

### Return Value

Returns `None`. This is a CLI leaf handler invoked for its side effects (mutating the store and printing). It can terminate the process via `sys.exit(1)` when `api.retract_node` raises `KeyError`.

### Algorithm

1. `result = api.retract_node(args.node_id, reason=args.reason or "", **_backend_kwargs(args))`
   - `_backend_kwargs(args)` picks the backend:
     - if `--pg`/`REASONS_PG_CONNINFO` is set **and** a domain id is available → `{"pg_conninfo": ..., "domain_id": ...}`
     - if `--pg` is set but no domain id → prints error to stderr and `sys.exit(1)` **before** the try block is entered
     - otherwise → `{"db_path": args.db}`
2. If the call raises `KeyError`, print `Error: {e}` to stderr and `sys.exit(1)`.
3. If `result["changed"]` is falsy → print `"{node_id} is already OUT"` and stop.
4. Else:
   - Print `"Retracted {node_id}"`.
   - Call `_print_cascade(result)` which prints `Went OUT (N):` / `Went IN (N):` sections derived from `result.get("went_out", [])` and `result.get("went_in", [])`.
   - If `result.get("restoration_hints")` is truthy, call `_print_restoration_hints(hints)`, which explains why multi-premise SL nodes went OUT and suggests `reasons add-justification ... --any`.

### Side Effects

- **Database mutation**: `api.retract_node` is a write operation — flips the target node to OUT and cascades through dependents.
- **stdout**: status line, cascade listing, optional restoration hint block.
- **stderr**: error message on `KeyError`; also possibly from `_backend_kwargs` when `--pg` is misused.
- **Process termination**: `sys.exit(1)` on missing node or misconfigured backend.

### Error Handling

- **`KeyError`** from `api.retract_node` — caught, converted into a stderr message and `exit(1)`.
- **`KeyError` from `result["changed"]`** — *not* caught. This is a latent bug surface: the guard is outside the `try:,` so if the API ever returns a dict lacking that key, the CLI crashes with a traceback rather than a clean message.
- **Any other exception** (e.g. `ValueError`, `PermissionError`, backend `sqlite3.OperationalError`, network errors for Postgres) — propagates uncaught. Compare `cmd_add_justification`/`cmd_remove_justification`, which catch `ValueError` too; `cmd_retract` is narrower.
- **`_backend_kwargs`** may independently `sys.exit(1)` if `--pg` is set without a resolvable domain id, before the API call is made.
- No error handling is wrapped around the print helpers, but they only use `.get` and bounded formatting.

### Usage Patterns

Invoked from `main()` via `commands[args.command](args)` when `args.command == "retract"`. Canonical invocations:

```
reasons retract my-node --reason "source removed" --db reasons.db
REASONS_PG_CONNINFO=postgres://... reasons --domain-id my-domain retract my-node
```

Caller obligations:
- The caller must not expect a return value.
- The caller should be prepared for `exit(1)` on missing node or misconfigured backend.
- If the caller is programmatic rather than shell-based, they must set `sys.argv` and allow argparse to build the Namespace — or construct an equivalent Namespace manually with `node_id`, `reason`, `db`, `pg`, `domain_id`, `project_id`.

### Dependencies

- `api.retract_node` — the real retraction engine (in `reasons/api.py`). Determines the shape of `result`.
- `_backend_kwargs` (same file) — determines SQLite vs Postgres parameter passthrough.
- `_print_cascade` (same file) — renders `went_out`/`went_in`.
- `_print_restoration_hints` (same file) — renders multi-premise-SL restore hints.
- `sys` — for `sys.stderr` and `sys.exit`.

## Topics to Explore

- [function] `reasons/api.py:retract_node` — Confirms the exact `result` dict shape (`changed`, `went_out`, `went_in`, `restoration_hints`) and which exceptions (KeyError vs ValueError) the api raises on missing vs invalid input.
- [function] `reasons/cli.py:_print_cascade` — Shows how the "went out" / "went in" listing is formatted and which keys it defensively reads.
- [function] `reasons/cli.py:_print_restoration_hints` — Explains when the multi-premise SL hint is emitted and what it recommends to the user.
- [function] `reasons/cli.py:_backend_kwargs` — Defines the SQLite/Postgres selection rule and the implicit requirement that `--pg` be paired with a domain id.
- [file] `tests/test_cli.py` — Existing coverage for this handler; useful to see which branches (already-OUT, cascade, restoration hints, KeyError) are exercised.

## Beliefs

- `cmd-retract-catches-only-keyerror` — `cmd_retract` catches only `KeyError`; any `ValueError` or backend error raised by `api.retract_node` propagates uncaught to the CLI process.
- `retract-node-result-must-contain-changed` — `cmd_retract` assumes `result["changed"]` exists, and that access occurs outside the `try` block, so a malformed api result would raise an uncaught `KeyError`.
- `retract-reason-defaults-to-empty-string` — `args.reason or ""` normalizes an omitted `--reason` to the empty string before it reaches `api.retract_node`.
- `cmd-retract-exits-with-code-1-on-missing-node` — A `KeyError` from `api.retract_node` causes `cmd_retract` to print to stderr and terminate the process with exit code 1.
- `cmd-retract-delegates-backend-selection` — `cmd_retract` does not know whether it is talking to SQLite or Postgres; `_backend_kwargs` decides and may itself exit when `--pg` is passed without a domain id.
