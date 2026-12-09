---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Function: cmd_mark_duplicate in reasons/cli.py

## `cmd_mark_duplicate` — CLI handler for `reasons mark-duplicate`

### Purpose

This is the thin CLI wrapper for `api.mark_duplicate`. It exists to:
- reject the command early in PostgreSQL mode (there is no `PgApi` implementation for marking duplicates),
- translate a CLI invocation (`reasons mark-duplicate SOURCE --of CANONICAL`) into an `api.mark_duplicate(source_id, canonical_id, db_path=...)` call,
- turn the API result dict into human-readable terminal output, including a summary of the retraction cascade.

The actual "mark as duplicate" semantics (retract the source, stamp `duplicate_of` metadata, recompute cascade) live in `reasons.api`; this function only formats the result and exits.

### Contract

- **Preconditions** (enforced by argparse, not by the function itself)
  - `args.source_id` — positional string, the duplicate node to retract.
  - `args.canonical_id` — set from `--of` (required), the canonical node.
  - `args.db` — populated by the global `--db` default (`api.DEFAULT_DB`).
  - `args.pg` — either `None` or a connection string; may be absent on the namespace entirely, hence the `getattr` guard.
  - The source and canonical nodes should exist in the SQLite DB, and should be distinct (the function does not check this; it trusts `api.mark_duplicate` to raise).
- **Postconditions on success**
  - The source node has been retracted and tagged with `duplicate_of=<canonical_id>` (per the printed message — the actual mutation is done by the API).
  - stdout contains three lines: a "Marked …" line, a "Status: Retracted …" line, and (conditionally) a cascade count line.
  - The function returns `None` (implicit).
- **Postconditions on error**
  - Either early exit via `sys.exit(1)` before any mutation (PG mode), or `sys.exit(1)` after the API raised (in which case the API is responsible for atomicity — the except block does not roll back).
- **Invariants / assumptions not enforced by the type system**
  - `args` has `.source_id` and `.canonical_id` attributes (argparse registration guarantees this only via `main()`'s `mark-duplicate` subparser). Calling this function with a hand-constructed `Namespace` lacking those fields would raise `AttributeError` — which is **not** caught.
  - The API return dict has at least keys `source_id`, `canonical_id`, `changed`, where `changed` is an iterable of node ID strings.
  - The source node ID must not equal the canonical node ID (the API is expected to raise `ValueError`; nothing here enforces it).
  - `args.pg` is either `None`/absent or a non-empty string that is treated as truthy.

### Parameters

Single positional: `args` — an `argparse.Namespace`. Fields consumed:

| Field | Source | Type | Notes |
|---|---|---|---|
| `source_id` | positional | `str` | Required. If the ID doesn't exist, expect `KeyError` from the API. |
| `canonical_id` | `--of` (required) | `str` | Required. Same existence expectations. |
| `db` | global `--db` | `str` (path) | Passed straight through as `db_path`. |
| `pg` | global `--pg` | `str \| None` | May be absent; read via `getattr(args, "pg", None)`. |

Edge cases:
- Empty `--pg` string (`--pg ""`) is falsy, so it will not trigger the PG guard — but the env-var check will still trigger if `REASONS_PG_CONNINFO` is set.
- If both `source_id == canonical_id`, the guard doesn't catch it; `api.mark_duplicate` is expected to raise `ValueError`.
- If `changed` is `[]` or `None`-like falsy, the cascade line is skipped entirely.

### Return value

None (implicit). This function is side-effect-only and terminates the process on any error path. Callers (the `commands[args.command](args)` dispatch in `main()`) do not receive a result.

### Algorithm

1. **Backend guard.** If `getattr(args, "pg", None)` is truthy **or** `os.environ.get("REASONS_PG_CONNINFO")` is set, print an error to stderr and `sys.exit(1)`. This is an inline equivalent of `_require_sqlite(args, "mark-duplicate")` but with a bespoke message.
2. **API call** inside `try`:
   ```python
   result = api.mark_duplicate(args.source_id, args.canonical_id, db_path=args.db)
   ```
   Note: this bypasses `_backend_kwargs(args)` (which every other backend-aware command uses). This is intentional given step 1 already rejects PG, but it also means the `--domain-id`/`--project-id` requirement is never applied to this command.
3. **Error catch.** On `KeyError` (missing node) or `ValueError` (invalid transition, e.g. self-duplicate), print `Error: {e}` to stderr and exit 1. `IndexError`, `PermissionError`, DB errors, etc. are **not** caught — they propagate as tracebacks.
4. **Success formatting.** Two unconditional prints using `result['source_id']` and `result['canonical_id']` (which are echoed back from the API rather than trusting `args.*`).
5. **Cascade summary.**
   - `if result["changed"]:` — truthy check, so `None` and `[]` both skip.
   - `went_out = [nid for nid in result["changed"] if nid != args.source_id]` — the source itself is filtered out of the cascade count, because the source is trivially "OUT" (it was just retracted). Only *dependent* beliefs are interesting to the operator.
   - Only print the `Cascade:` line if `went_out` is non-empty. If `changed` contained only the source node, no cascade line appears.

### Side effects

- **Database mutation** — via `api.mark_duplicate` (the source node's truth value changes to OUT and `duplicate_of` metadata is written). This function does not roll back on error.
- **stdout** — up to three lines of formatted status on success.
- **stderr** — error message on PG rejection or API error.
- **process exit** — `sys.exit(1)` in the PG-rejection and exception paths.
- **No filesystem, no network, no global state mutation** in this function itself.

### Error handling

| Failure | Handling |
|---|---|
| `--pg` set or `REASONS_PG_CONNINFO` set | stderr message + `exit(1)`, before any mutation |
| `KeyError` from `api.mark_duplicate` (node not found) | stderr message + `exit(1)` |
| `ValueError` from `api.mark_duplicate` (semantic error) | stderr message + `exit(1)` |
| `IndexError`, `PermissionError`, DB exceptions | **propagate** — uncaught |
| `AttributeError` on `args.source_id`/`args.canonical_id` | **propagate** — uncaught (only reachable via misuse of the dispatch table) |
| Missing `changed` key in result | **propagate** — the `if result["changed"]` is a hard subscript, not `.get` |

The asymmetry with other commands is notable: most use `_backend_kwargs` + `_require_sqlite`; this one inlines the guard and passes `db_path` directly.

### Usage patterns

Called only from `main()` via the dispatch dictionary:
```python
commands = { ..., "mark-duplicate": cmd_mark_duplicate, ... }
...
commands[args.command](args)
```
Typical invocation:
```
reasons mark-duplicate dup-node-42 --of canonical-node-7
reasons --db /path/to/reasons.db mark-duplicate A --of B
```
Caller obligations:
- Must provide `--of` (argparse refuses otherwise).
- Must not pass `--pg` or `--domain-id` (the PG guard rejects, and there is no Pg path).
- The caller accepts that this is an **irreversible** operation from the CLI's perspective — there is no `what-if` companion for this specific action (unlike `retract`/`assert`/`supersede` which have `what-if`).

### Dependencies

- `os` — for `REASONS_PG_CONNINFO` env check.
- `sys` — for stderr and `exit(1)`.
- `reasons.api` — specifically `api.mark_duplicate`, expected to honor the `(source_id, canonical_id, db_path=...)` signature and return a dict with `source_id`, `canonical_id`, `changed`.
- Indirect: `argparse` in `main()` must have registered the `mark-duplicate` subparser with `source_id` positional and `--of` → `canonical_id`.

## Topics to Explore

- [file] `reasons/api.py` — To see the actual `mark_duplicate` implementation: does it call `retract_node` internally, and what makes it raise `ValueError` vs `KeyError`?
- [function] `reasons/api.py:mark_duplicate` — The result-dict contract, especially whether `changed` includes the source itself and whether `duplicate_of` is written atomically.
- [file] `tests/test_cli.py` — Assertions on CLI output format and exit codes for `mark-duplicate` (especially PG rejection and self-duplicate).
- [general] `cascade-semantics` — How `changed` is produced by the retraction propagation engine, and why excluding `args.source_id` is necessary.
- [general] `backend-kwargs-consistency` — Why `cmd_mark_duplicate` bypasses `_backend_kwargs` while `cmd_mark_superseded` (its sibling) does too, and what that means if PG support is ever added.

## Beliefs

- `mark-duplicate-rejects-pg-mode` — `cmd_mark_duplicate` exits with status 1 when `--pg` is set or `REASONS_PG_CONNINFO` is in the environment, before calling `api.mark_duplicate`.
- `mark-duplicate-bypasses-backend-kwargs` — `cmd_mark_duplicate` passes `db_path=args.db` directly instead of calling `_backend_kwargs(args)`, unlike most commands.
- `mark-duplicate-excludes-source-from-cascade-count` — The `Cascade:` count is `len([nid for nid in result["changed"] if nid != args.source_id])`, so the just-retracted source is never counted as a dependent.
- `mark-duplicate-exits-on-key-or-value-error` — `KeyError` and `ValueError` from `api.mark_duplicate` are caught, printed to stderr, and converted to `sys.exit(1)`; other exceptions are not handled.
- `mark-duplicate-requires-of-flag` — The `canonical_id` argument is enforced by argparse (`--of`, `required=True`), not by `cmd_mark_duplicate` itself.
- `mark-duplicate-output-uses-api-result` — The success lines read `result['source_id']` and `result['canonical_id']` from the API dict rather than echoing `args.*`.
