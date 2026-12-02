---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Function: cmd_accept in reasons/cli.py

## `cmd_accept` — Accept Proposals from a Derive File

### Purpose

`cmd_accept` implements the `reasons accept [FILE]` subcommand. It is the **second half of the derive workflow**: `reasons derive` writes proposed new beliefs to a markdown proposals file, a human reviews them, and then `reasons accept` parses that file, re-validates each proposal against the *current* network state, and applies the valid ones to the SQLite database via the derive helpers.

Why it re-validates even though `derive` already wrote the file: proposals may be stale — premises may have been retracted, IDs may now collide, or antecedents may have gone OUT between when the file was written and when it is accepted. `validate_proposals` is the gate that prevents accepting proposals whose support has eroded.

### Contract

- **Preconditions**
  - `args.file` exists as an attribute holding a path to a proposals markdown file (parser enforces this with `nargs="?"`, default `"proposed-derivations.md"`).
  - `args.db` points to a valid SQLite database — but note the function only checks that *PostgreSQL is not in use* via `_require_sqlite`; it does **not** verify `args.db` exists. If it doesn't, the exception bubbles up from `api.export_network`.
  - Backend must be SQLite (not `--pg`) — enforced by `_require_sqlite`.
- **Postconditions (success path)**
  - Every proposal returned in `valid` is passed to `apply_proposals` exactly once.
  - Resulting "Added <id> [<truth_value>]" lines are written to **stdout** (machine-parseable); diagnostics (SKIP, FAIL, summary) go to **stderr**.
  - The database may have been mutated (nodes added, truth values recomputed).
- **Postconditions (early exit paths)**
  - File missing → message to stderr, `sys.exit(1)`.
  - No proposals parsed → `"No proposals found in file."` to stdout, returns `None`.
  - No valid proposals after validation → `"No valid proposals to accept."` to stdout, returns `None`.
- **Invariants**
  - No proposal is applied unless it passed `validate_proposals` *and* `apply_proposals` accepted it.
  - Per-proposal success/failure is independent — a failing proposal does **not** abort the rest.

### Parameters

- `args` (`argparse.Namespace`) — populated by `main()` for the `accept` subcommand. Expected attributes:
  - `args.file: str | os.PathLike` — path to the proposals markdown file. Defaults to `"proposed-derivations.md"`. Edge case: a relative path is resolved against the current working directory, not the database.
  - `args.db: str` — SQLite database path. Only used via `db_path=args.db` calls.
  - `args.pg: str | None` and env `REASONS_PG_CONNINFO` — if truthy, `_require_sqlite` short-circuits with an error.

### Return Value

Returns `None` on every path (implicitly or explicitly via `return`). The caller in `main()` does `commands[args.command](args)` and discards the return value — this is a fire-and-forget CLI command. **All observable output is via side effects** (stdout/stderr/database).

### Algorithm

1. **Guard against non-SQLite backends.** `_require_sqlite(args, "accept")` prints an error and exits code 1 if `--pg` or `REASONS_PG_CONNINFO` was supplied.
2. **Lazy import of derive helpers.** `from .derive import parse_proposals, validate_proposals, apply_proposals` — deferred to keep CLI startup cost down and to only load the derive machinery when needed.
3. **Resolve and check file.** `Path(args.file).exists()` — if not, print `"File not found: …"` to stderr and `sys.exit(1)`.
4. **Read & parse.** `read_text()` → `parse_proposals(text)` returns a list of proposal dicts. If empty, print to **stdout** and return early.
5. **Load current network.** `api.export_network(db_path=args.db)` → pull `nodes` dict out of the result (defaulting to `{}`).
6. **Validate.** `validate_proposals(proposals, nodes)` returns `(valid, skipped)` — `skipped` is a list of `(proposal, reason)` pairs. Each is logged to stderr.
7. **Short-circuit if nothing is valid.** Print `"No valid proposals to accept."` (stdout) and return.
8. **Apply.** `apply_proposals(valid, db_path=args.db)` yields `(proposal, result)` pairs. For each:
   - If `result` is a `dict`, this is a success — print `"  Added <id> [<truth_value>]"` to **stdout** and increment `added`.
   - Otherwise `result` is treated as an error string — print `"  FAIL <id>: <result>"` to **stderr** and continue.
9. **Summarize.** Print `"Accepted <added> of <len(proposals)> proposals (<len(skipped)> skipped)."` to stderr.

Note the subtle count arithmetic: `added` is the number that *actually* applied, `len(proposals)` is the total read from the file, and `len(skipped)` is validation skips. If any valid proposal also failed during apply, then `added + len(skipped) < len(proposals)` — the summary does not surface post-validation failures in the fraction.

### Side Effects

- **Filesystem:** one read of `args.file`.
- **Database:** `apply_proposals` mutates the SQLite DB (adds nodes, runs propagation, may cascade existing truth values).
- **stdout:** "Added …" lines, plus early-exit informational messages.
- **stderr:** SKIP, FAIL, and the final summary.
- **Process exit:** `sys.exit(1)` on missing file or PostgreSQL backend.
- **Name shadowing:** the loop variable `result` inside `for p, result in results:` shadows the outer `result` variable that held the `export_network` response. Harmless here because `result` (outer) is not used afterward, but it is a readability hazard.

### Error Handling

- **File not found** — explicitly checked; exits with code 1 and a message.
- **Empty proposals file** — non-error, prints a note and returns 0.
- **Every proposal invalid** — non-error, prints a note and returns 0.
- **`parse_proposals` / `validate_proposals` / `apply_proposals` exceptions** — **not caught**. If a proposal is malformed such that the parser throws, the traceback surfaces to the user.
- **`api.export_network` exceptions** (missing DB, corrupt DB) — **not caught**. Same behavior.
- **Backend mismatch** — caught by `_require_sqlite` before any I/O.
- **Per-proposal apply failure** — represented as a non-dict return from `apply_proposals` (a string). These are logged but do **not** affect exit code — the command still returns 0 even if every valid proposal failed on apply.

This contrasts with commands like `cmd_add` and `cmd_retract`, which wrap their `api.*` calls in `try/except (ValueError, KeyError)` blocks. `cmd_accept` trusts the derive layer to signal errors via return values instead of exceptions.

### Usage Patterns

Typical invocation:

```bash
reasons derive --output proposed.md     # writes proposals
# …human review…
reasons accept proposed.md              # this function
```

The command is idempotent-ish: re-running it on the same file will re-validate against the updated network — probes whose IDs already exist will be rejected by `validate_proposals` (which is part of why validation happens again rather than trusting the file). Callers should not assume the accepted count equals `len(proposals) - len(skipped)`; that difference is exactly the post-validation apply failures.

### Dependencies

- `reasons.api.export_network` — loads the current network for validation.
- `reasons.derive.parse_proposals` — parses the proposals markdown format.
- `reasons.derive.validate_proposals` — validates against current nodes; returns `(valid, skipped)`.
- `reasons.derive.apply_proposals` — persists valid proposals; yields `(proposal, result)` where `result` is a dict on success, a string on failure.
- `_require_sqlite` from this module — backend guard.
- Stdlib: `sys`, `pathlib.Path`.

### Assumptions Not Enforced by Types

1. `args.file` and `args.db` exist on `args` — no `getattr` fallback, unlike most other commands.
2. `parse_proposals` returns a list of dicts with an `'id'` key (used unguarded in SKIP/FAIL/Added messages).
3. `validate_proposals` returns a 2-tuple of `(iterable_of_proposals, iterable_of_(proposal, reason))`.
4. `apply_proposals` yields `(proposal, dict|str)` — the code distinguishes success from failure purely by `isinstance(result, dict)`, so any future change to return a non-dict success value would be misinterpreted as a failure.
5. `api.export_network` returns a dict with a `nodes` sub-dict keyed by node ID.
6. The DB is initialized — no `init` call, no existence check.

## Topics to Explore

- [function] `reasons/derive.py:parse_proposals` — Understand the exact markdown format the proposals file must follow (headers, fields, edge cases for malformed input).
- [function] `reasons/derive.py:validate_proposals` — The rules that decide "valid" (probably: ID not taken, antecedents exist, outlist well-formed); explains why re-validation is critical.
- [function] `reasons/derive.py:apply_proposals` — How each valid proposal becomes a node, how cascading and truth-value recomputation work, and why failures are returned as strings rather than raised.
- [file] `tests/test_derive.py` — Concrete examples of proposal file shapes and expected accept outcomes.
- [file] `tests/test_cli.py` — How `cmd_accept` is exercised; especially any test that asserts the "X of N (M skipped)" summary and stderr/stdout split.

## Beliefs

- `accept-is-second-half-of-derive-workflow` — `cmd_accept` is intended to consume the markdown file produced by `cmd_derive` and is the positive half of the review-then-commit loop.
- `accept-requires-sqlite-backend` — `cmd_accept` refuses to run with `--pg`/`REASONS_PG_CONNINFO` because it calls `_require_sqlite` before any other work.
- `accept-revalidates-against-current-network` — Proposals are re-checked via `validate_proposals` against a fresh `export_network` snapshot, so proposals made stale by intervening changes are silently rejected rather than applied.
- `apply-failure-is-non-dict-result` — `apply_proposals` success is distinguished from failure solely by `isinstance(result, dict)`; string results are logged as `FAIL` and do not change the exit code.
- `accept-success-output-split-by-stream` — Per-proposal success lines ("Added …") go to stdout, while SKIP, FAIL, and the final summary go to stderr, enabling machine parsing of successful entries.
