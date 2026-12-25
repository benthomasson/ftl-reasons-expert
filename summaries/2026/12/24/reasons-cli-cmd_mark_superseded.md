---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Function: cmd_mark_superseded in reasons/cli.py

# `cmd_mark_superseded` — `reasons/cli.py`

## 1. Purpose

`cmd_mark_superseded` is the CLI handler for the `reasons mark-superseded OLD_ID --by NEW_ID` command. It retracts an obsolete belief ("hard retract") and records `superseded_by=<new_id>` in its metadata, then reports how many dependent beliefs cascaded OUT as a result.

It exists as one of the thin wrappers the module docstring describes: it contains **no truth-maintenance logic of its own** — it guards the backend, delegates to `api.mark_superseded`, and formats the result dict for the terminal.

The argparse help text makes the key distinction explicit: *"hard retract; see 'supersede' for outlist-based"*. This is the **irreversible** variant:

- `supersede` (`cmd_supersede`) → adds the new node to the old node's justification **outlist**, so the old belief automatically comes back IN if the replacement is later retracted. Supports `--text` (create the successor) and `--transitive` (version chains).
- `mark-superseded` → retracts the old node outright and writes metadata. The old belief stays OUT regardless of what happens to the replacement. It requires the replacement to already exist.

## 2. Contract

**Preconditions**
- `args` is an argparse `Namespace` with `old_id` (positional), `new_id` (from the required `--by` flag), `db`, and `pg`. The `pg` attribute is read defensively via `getattr`; the rest are hard attribute accesses.
- The backend must be SQLite: neither `--pg` nor the `REASONS_PG_CONNINFO` environment variable may be set.
- Both `old_id` and `new_id` must exist in the database (enforced by the API layer, not here).

**Postconditions**
- On success: `old_id` is OUT with `superseded_by=<new_id>` metadata; all dependents that lost their support are OUT; confirmation lines on stdout; process exits 0 (implicitly, by returning).
- On failure: a single `Error: <message>` line on stderr and `sys.exit(1)`.

**Invariants**
- The function never raises for *expected* failure modes — it converts them into stderr + exit code 1.
- All business invariants (retraction, cascade, metadata) are enforced in `api.mark_superseded`, not here.

**Assumptions not enforced by the type system**
- The result dict from the API has exactly the keys `old_id`, `new_id`, `changed`. Note the subtlety: the `try/except` only wraps the API call. If the dict is malformed, the `KeyError` raised at *print time* is **outside** the `except` and escapes as a raw traceback.
- `result["old_id"] == args.old_id` — the cascade filter compares against `args.old_id`, not `result["old_id"]`. If the API ever normalized IDs (e.g., namespace prefixes), the filter would silently misbehave.
- Every entry in `changed` other than `old_id` represents a node that went **OUT** — the output message asserts this ("went OUT"), but the CLI doesn't verify it. In a TMS, retracting a node could in principle let a node go IN (if `old_id` sat in someone's outlist), so this is a semantic assumption baked into the message.
- The API signals expected failures with plain `KeyError`/`ValueError` — anything else (missing DB file, sqlite errors) propagates uncaught.

## 3. Parameters

| Parameter | Source | Meaning / edge cases |
|---|---|---|
| `args` | argparse dispatch | The parsed command line. Typed only as "whatever argparse produced" — see assumptions above. |
| `args.old_id` | positional `old_id` | The obsolete node to retract. If it doesn't exist, the API raises `KeyError` → exit 1. |
| `args.new_id` | `--by` (dest=`new_id`, `required=True`) | The replacement node. Argparse guarantees presence; existence is the API's job. `old_id == new_id` presumably raises `ValueError` in the API. |
| `args.db` | global `--db` | SQLite path, defaulting to `api.DEFAULT_DB` (`reasons.db`). Passed directly as `db_path=` — **not** through `_backend_kwargs`, since the pg path was already rejected. |
| `args.pg` | global `--pg` | Read with `getattr(..., None)` so a hand-built namespace without it doesn't crash. |
| env `REASONS_PG_CONNINFO` | environment | Presence alone blocks the command, even without `--pg` — the whole CLI is pg-capable, so this command must explicitly opt out. |

## 4. Return Value

`None` — always. This is a command function, not a query:

- **Success path**: text on stdout, function returns, `main()` ends, exit code 0.
- **Error path**: `Error: <msg>` on stderr, `sys.exit(1)` — callers (only `main()`'s dispatch dict) never see a return value in this case because `SystemExit` propagates.

There is no structured output; if scripting needs the affected node IDs, this command doesn't provide them (only a count — see below).

## 5. Algorithm

1. **Backend guard**: `if getattr(args, "pg", None) or os.environ.get("REASONS_PG_CONNINFO")` → print the "no PgApi implementation" error to stderr, `sys.exit(1)`. This check is *inlined* rather than using the `_require_sqlite` helper other commands use — with a slightly different message. Minor inconsistency worth knowing about.
2. **Delegate**: call `api.mark_superseded(args.old_id, args.new_id, db_path=args.db)`. The API does the real work: hard-retract `old_id`, write `superseded_by` metadata, run truth-maintenance propagation, and return `{"old_id": ..., "new_id": ..., "changed": [...]}`.
3. **Error translation**: catch `(KeyError, ValueError)` from the API call → `Error: {e}` on stderr, exit 1.
4. **Confirmation**: print `Marked {old_id} as superseded by {new_id}` and the status line `Retracted with metadata superseded_by={new_id}`.
5. **Cascade summary**: if `result["changed"]` is non-empty, build `went_out = [nid for nid in changed if nid != args.old_id]` — filtering out the retracted node itself, since its going OUT is already stated in the status line. If anything remains, print `Cascade: {len(went_out)} dependent belief(s) went OUT`. Note: **count only, no IDs** — unlike `cmd_add_justification`, which prints the joined ID list.

## 6. Side Effects

- **Database mutation** (via the API): `old_id` retracted, metadata written, dependent truth values recomputed and persisted.
- **stdout**: confirmation + optional cascade count.
- **stderr**: error messages.
- **Process state**: `sys.exit(1)` on both error paths; reads `REASONS_PG_CONNINFO` from the environment.

## 7. Error Handling

| Condition | Exception | Behavior |
|---|---|---|
| `--pg` flag or `REASONS_PG_CONNINFO` set | none | stderr message, exit 1 |
| `old_id` / `new_id` missing from DB | `KeyError` (from API) | `Error: {e}` on stderr, exit 1 |
| Invalid operation (e.g., self-supersession) | `ValueError` (from API) | `Error: {e}` on stderr, exit 1 |
| Missing DB file, sqlite errors, malformed result dict | anything else | **not caught** — propagates as a traceback |

The narrow `(KeyError, ValueError)` catch mirrors the sibling commands (`cmd_mark_duplicate`, `cmd_defeat_justification`). Errors are never swallowed silently: every caught path produces visible stderr output and a nonzero exit code.

## 8. Usage Patterns

Registered in `main()`'s dispatch table as `"mark-superseded": cmd_mark_superseded` and invoked as:

```
reasons mark-superseded old-belief --by new-belief [--db path]
```

Caller obligations are minimal (argparse handles them): `--by` is required, and `--db`/`--pg` come from the root parser. The structural twin is `cmd_mark_duplicate` (`mark-duplicate SRC --of CANONICAL`), which is line-for-line the same shape but records `duplicate_of` instead of `superseded_by`. Reach for `mark-superseded` when the replacement already exists and irreversibility is acceptable; reach for `supersede` when you want the old belief to revive if the replacement is retracted.

## 9. Dependencies

- **`os`** — environment variable check.
- **`sys`** — `stderr`, `exit`.
- **`reasons.api`** — `api.mark_superseded` holds all real logic; transitively the SQLite TMS backend.
- **argparse wiring in `main()`** — defines the subcommand, the required `--by` flag, and dispatch.
- Does **not** depend on `_backend_kwargs` or `_require_sqlite`, despite both existing in this file — it inlines equivalent (but differently-worded) logic.

---

## Topics to Explore

- [function] `reasons/api.py:mark_superseded` — The actual implementation: how the hard retract, metadata write, and cascade propagation are performed; this CLI function is only formatting.
- [function] `reasons/cli.py:cmd_supersede` — The reversible outlist-based counterpart; comparing the two clarifies when each supersession mechanism is appropriate.
- [function] `reasons/cli.py:cmd_mark_duplicate` — Structural twin that records `duplicate_of` metadata; useful for spotting shared patterns worth extracting.
- [function] `reasons/cli.py:_backend_kwargs` — How every other command selects SQLite vs PostgreSQL backends, and why the pg-guarded commands bypass it.
- [file] `tests/test_cli.py` — Coverage for this command's pg guard, error translation, and output formatting.

## Beliefs

- `mark-superseded-requires-sqlite` — `cmd_mark_superseded` exits 1 when `--pg` or `REASONS_PG_CONNINFO` is set, because no PgApi implementation exists for it.
- `mark-superseded-performs-hard-retract` — The command retracts `old_id` outright and records `superseded_by=<new_id>` metadata, providing none of the outlist-based reversibility that `supersede` gives.
- `cmd-mark-superseded-converts-expected-errors-to-exit-1` — `KeyError` and `ValueError` from `api.mark_superseded` become a stderr message plus exit code 1, while any other exception escapes as an uncaught traceback.
- `mark-superseded-reports-cascade-count-not-ids` — The cascade output prints only the number of dependent beliefs that went OUT, never their IDs.
- `mark-superseded-filters-self-from-changed` — The cascade count excludes `old_id` itself by comparing against `args.old_id`, assuming it equals `result["old_id"]`.
