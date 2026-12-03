---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Function: cmd_verify in reasons/cli.py

# `cmd_verify` — CLI command handler

## Purpose

`cmd_verify` implements the `reasons verify <node_id>` subcommand. It asks the LLM-backed verification pipeline in `reasons.api.verify_belief` to check a belief (or, with `--trace`, all leaf premises it rests on) against its source documents, then formats the returned verdicts into a human-readable terminal report with per-belief markers, category counts, and optional retraction/verification-stamp warnings.

It exists as a **thin formatter**: it does no verification logic itself. All LLM calls, source-file reading, retraction, and `verified_at` stamping happen inside `api.verify_belief`; `cmd_verify` only resets the cost tracker, calls that API, and turns its result dict into CLI output.

## Contract

**Preconditions**
- `args.node_id` exists (string) — the belief to verify.
- `args.timeout` exists (int) — passed straight to the API.
- `args.trace`, `args.retract`, `args.dry_run`, `args.model` exist (argparse guarantees this for the `verify` subparser; `getattr` is only defensive against hand-constructed args in tests).
- `.api.verify_belief` is importable and callable.

**Postconditions (success path, non-dry-run)**
- Every belief ID in `result["beliefs_checked"]` appears exactly once in the output loop.
- Every belief ID lands in exactly one of {confirmed, stale, partial, inconclusive}.
- If the API reported failures (`retract_failed`, `stamp_failed`), a warning line is printed to **stderr**.
- If the LLM cost tracker recorded cost, a summary line is printed to **stderr**.
- Database state may have been mutated by the API (retractions, `verified_at` stamps) — the CLI does not guard against this.

**Postconditions (dry-run path)**
- Only a header line plus one line per considered belief are printed.
- Returns before touching `result["results"]` or `result["is_derived"]` — the contract implies the API may omit those keys in dry-run mode.

**Invariants**
- The function never raises for expected "soft" API problems (failed retraction, failed stamp): those are conveyed via optional result keys and printed as warnings.
- It **does not** catch exceptions from `api.verify_belief` — any `KeyError`, `ValueError`, network error, or timeout propagates up to `main()` and will terminate the process with a traceback (unlike other commands in this file which catch `KeyError`/`ValueError`).

## Parameters

`args` — an `argparse.Namespace` built by the `verify` subparser:

| Attribute | Type | Meaning |
|---|---|---|
| `node_id` | `str` | The belief to verify (positional). Read as `args.node_id`, no `getattr` fallback. |
| `trace` | `bool` | When `True`, API traverses derived belief's antecedents and verifies each leaf premise. Also gates the "Antecedent summary" block. |
| `retract` | `bool` | When `True`, API is expected to retract beliefs returned with a `STALE` verdict. |
| `dry_run` | `bool` | When `True`, API calls no LLM; CLI prints what *would* be verified and returns early. |
| `model` | `str \| None` | LLM model identifier. `getattr(..., "claude") or "claude"` doubles up as a safety net: argparse default is `"claude"`, but empty/`None` (e.g. in unit tests) also collapses to `"claude"`. |
| `timeout` | `int` | Per-call LLM timeout passed through unchanged (default 120s per parser). |
| `pg`, `domain_id`, `db` | — | Consumed by `_backend_kwargs(args)` to select SQLite vs. PostgreSQL backend. `--pg` without `--domain-id` causes `_backend_kwargs` to print an error and `sys.exit(1)`. |

## Return Value

`None`. Pure side-effect command. The caller (`main()` dispatch table) does nothing with the return value.

## Algorithm

1. **Lazy import** of `reset_cost_tracker` and `format_cost_summary` from `.llm`. This is inside the function to avoid importing the LLM stack on unrelated commands.
2. **Reset the cost tracker** so any cost reported at the end reflects only this invocation.
3. **Call `api.verify_belief(...)`** with `node_id` and flags forwarded from args; `**_backend_kwargs(args)` supplies either `db_path` or `pg_conninfo`+`domain_id`.
4. **Extract `beliefs` = `result["beliefs_checked"]`**.
5. **Dry-run branch**: if `result["dry_run"]`, print a header with `len(beliefs)` and one line per belief noting whether it has a source (`"yes"` / `"NO"`). `return` immediately — no summary, no cost line.
6. **Build marker map**: `CONFIRMED→+`, `STALE→-`, `PARTIAL→~`, `INCONCLUSIVE→?`.
7. **Iterate `beliefs`** (not `results`), for each:
   - `v = verdicts.get(bid, {})` — missing → treated as INCONCLUSIVE.
   - `verdict = v.get("verdict", "INCONCLUSIVE")`, `reason`, `quote`.
   - Print `[{marker}] {verdict}: {bid}` plus reason/quote lines if present.
   - Append `bid` to the matching bucket.
8. **Antecedent summary**: only when `result["is_derived"]` is truthy **and** `args.trace` was passed. Prints `{confirmed}/{total} confirmed, …` — useful when verifying a derived belief whose antecedents were separately checked.
9. **Failure warnings**: if `result.get("retract_failed")` or `result.get("stamp_failed")` are present and non-empty, print `WARNING: …` to **stderr** (so they don't mix into stdout piping).
10. **Results line**: `Results: N confirmed, N stale, N partial, N inconclusive`.
11. **Cost line** via `format_cost_summary()` — printed only if the function returns a truthy string.

## Side Effects

- **Resets global LLM cost tracker** (module-level state in `.llm`).
- **Calls `api.verify_belief`**, which may:
  - read source files, call the LLM,
  - **retract** STALE beliefs (when `--retract` is set),
  - **stamp `verified_at`** on CONFIRMED beliefs,
  - mutate the database via `db_path` or `pg_conninfo`.
- **Writes to stdout** — per-belief lines, antecedent summary, final totals.
- **Writes to stderr** — retraction/stamping warnings and the cost summary.
- **May call `sys.exit(1)`** indirectly before the API call if `_backend_kwargs` sees `--pg` without `--domain-id`.

## Error Handling

The function is deliberately *light* on error handling compared to siblings:
- **No `try`/`except`** around `api.verify_belief`. Any `KeyError`, `ValueError`, `FileNotFoundError`, `subprocess.TimeoutExpired`, or LLM-side error will propagate and crash the CLI with a traceback. This is different from `cmd_retract`, `cmd_add`, `cmd_show`, etc., which all catch expected errors and `sys.exit(1)` cleanly. The likely reason: verify errors are rare and come from the LLM pipeline, so surfacing the traceback is preferable for debugging.
- **Soft failures** from the API are surfaced via result keys:
  - `retract_failed: list[str]` → warning to stderr
  - `stamp_failed: list[str]` → warning to stderr
- **Missing per-belief verdict** is not an error — it downgrades to `INCONCLUSIVE`.
- **Missing cost summary** (`format_cost_summary()` returns `""`/`None`) is silently skipped.

## Usage Patterns

Invoked only via `main()`:
```python
commands = {..., "verify": cmd_verify, ...}
```
Typical invocations:
```bash
reasons verify belief-xyz                     # verify one belief
reasons verify belief-xyz --trace             # verify + trace antecedents
reasons verify belief-xyz --retract           # verify + auto-retract STALE
reasons verify belief-xyz --dry-run           # list wht would be checked
reasons verify belief-xyz -m claude --timeout 60
reasons --pg "postgres://…" --domain-id abc verify belief-xyz
```

**Caller obligations**: none beyond providing the expected args. Because the function may exit with a Python traceback on API failure, scripts that want reliable exit codes should wrap it in a supervisor or ensure the API itself is robust.

## Dependencies

- `reasons.llm.reset_cost_tracker`, `reasons.llm.format_cost_summary` — global cost accounting for LLM calls.
- `reasons.api.verify_belief` — the actual verification engine.
- `reasons.cli._backend_kwargs` — resolves backend selection (`db_path` vs. `{pg_conninfo, domain_id}`).
- `sys.stderr` — for warnings and cost, so stdout stays greppable.
- `argparse.Namespace` — the parsed args object.

## Assumptions not enforced by the type system

1. **`beliefs_checked` items expose `id` and (optionally) `source`** — accessed via `b["id"]` and `b.get("source")`. If a belief lacks `id`, a `KeyError` will crash the command.
2. **`results` is keyed by belief ID** and each value is a dict with optional string keys `verdict`, `reason`, `quote`. No schema validation.
3. **`result["dry_run"]`, `result["beliefs_checked"]`, `result["is_derived"]`, `result["results"]`** are guaranteed on the non-dry-run path; **`results` and `is_derived` may be absent on the dry-run path** (the function returns before touching them).
4. **`retract_failed` and `stamp_failed` are optional** — the `.get(...)` guard confirms the API is *not* required to include them when nothing failed.
5. **The API honors `retract=True` by retracting STALE verdicts** — otherwise `retract_failed` would never be reported.
6. **`format_cost_summary()` returns a falsy value when nothing was tracked** — the `if cost:` guard depends on this.

## Topics to Explore

- [function] `reasons/api.py:verify_belief` — The actual verification pipeline: how `beliefs_checked`, `results`, `is_derived`, `retract_failed`, and `stamp_failed` are produced; how `--trace` walks antecedents; how retraction and `verified_at` stamping are applied.
- [function] `reasons/llm.py:format_cost_summary` — Contract on the return value (empty string vs. `None`) that the `if cost:` guard relies on.
- [file] `tests/test_cli.py` — How `cmd_verify` is exercised in unit tests (esp. the dry-run and per-verdict marker paths); whether `verify_belief` is mocked and what shape of result dict tests assume.
- [general] `reasons-verify-verdict-semantics` — What exactly distinguishes `CONFIRMED` vs. `PARTIAL` vs. `STALE` vs. `INCONCLUSIVE` in the LLM prompt, and how that maps to retraction.
- [general] `reasons-cli-error-handling-conventions` — Why `cmd_verify` (and `cmd_derive`, `cmd_review_*`) deliberately swallow no exceptions while `cmd_retract`, `cmd_show`, `cmd_add` catch `KeyError`/`ValueError` and call `sys.exit(1)`.

## Beliefs

- `cmd-verify-resets-cost-tracker-before-verify` — `cmd_verify` calls `reset_cost_tracker()` immediately before `api.verify_belief`, so the cost line reflects only this invocation.
- `cmd-verify-returns-early-in-dry-run` — In dry-run mode `cmd_verify` returns before touching `result["results"]` or `result["is_derived"]`, allowing the API to omit those keys.
- `cmd-verify-does-not-catch-api-exceptions` — Unlike sibling commands, `cmd_verify` has no `try`/`except` around `api.verify_belief`; exceptions propagate and terminate the CLI.
- `cmd-verify-treats-missing-verdict-as-inconclusive` — A belief in `beliefs_checked` with no entry in `results` is bucketed as `INCONCLUSIVE` via `verdicts.get(bid, {}).get("verdict", "INCONCLUSIVE")`.
- `cmd-verify-may-mutate-db-via-retract-and-stamp` — The function's only DB effects are indirect: `--retract` retracts `STALE` verdicts and confirmed beliefs get `verified_at` stamped inside `api.verify_belief`.
- `cmd-verify-iterates-beliefs-not-results` — The output loop is driven by `beliefs_checked`, so any extra keys in `results` that aren't in `beliefs_checked` are silently ignored.
