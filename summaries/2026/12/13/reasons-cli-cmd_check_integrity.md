---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Function: cmd_check_integrity in reasons/cli.py

# `cmd_check_integrity` — Explanation

## 1. Purpose

`cmd_check_integrity` is the CLI handler for the `reasons check-integrity` subcommand. It verifies that a SQLite-backed reason network's stored Merkle hashes still match the current state of the database — i.e., it detects whether node text or justification antecedents have been tampered with or otherwise mutated since their hashes were first computed.

The command exists as an integrity-audit tool: normal TMS operations never edit text in place (they retract/supersede/add), so any hash mismatch is a signal that someone modified rows out-of-band (raw SQL, manual DB edits, a bug, or corruption).

## 2. Contract

**Preconditions**
- The process must be using the SQLite backend. `_require_sqlite` rejects a PostgreSQL connection with an error message + `sys.exit(1)` before any work is done.
- `args.db` must be defined (guaranteed by the global `--db` argument in `main()`).
- The database at `args.db` should exist and be readable/initialized. This is **not** checked by this handler — if it is missing, the failure surfaces as an exception from `api.check_integrity` (see §7).

**Postconditions**
- On success with no mutations: prints a single confirmation line and returns with exit code 0.
- On any `text_mutations` or `chain_mutations`: prints the report and calls `sys.exit(1)`.
- Missing hashes alone: printed as a warning, but **do not** cause `sys.exit(1)`.
- Returns `None` on the success path (implicitly), or terminates the process via `sys.exit`.

**Invariants**
- Only the fields `"text_mutations"`, `"chain_mutations"`, and `"missing_hashes"` of the API result are read. Any additional fields the API returns are ignored.
- The exit code depends **only** on `text_mutations` + `chain_mutations`; `missing_hashes` never contributes to `total`.
- Each item in `text_mutations` must have a `"node_id"` key; each item in `chain_mutations` must have `"node_id"` and `"justification_index"`. These are unvalidated assumptions — a `KeyError` if absent.

## 3. Parameters

- `args` — an `argparse.Namespace` produced by `main()`. Relevant attributes:
  - `args.db` (`str`): path to the SQLite database. Set by the top-level `--db` argument (default `api.DEFAULT_DB`), always present.
  - `args.pg` (`str | None`, via `getattr` inside `_require_sqlite`): if truthy (or `REASONS_PG_CONNINFO` env var set), the command aborts. So `--pg` is an implicit "unsupported" edge case handled elsewhere.
  - Other attributes (e.g. `domain_id`) are irrelevant.

**Edge cases:**
- `args.db` pointing at a nonexistent file — depends entirely on how `api.check_integrity` handles a missing DB; this handler does no existence check.
- `missing_hashes` being `0` — falsy, skipped silently. A count > 0 triggers the warning path.
- Empty mutation lists — the corresponding `if` block is skipped, and `total` remains 0.

## 4. Return Value

- **Returns** `None` (implicit) only when the API call succeeds and `total == 0`. In that case the caller (`main()`) simply returns.
- **Exits the process** with `sys.exit(1)` when `total > 0` — the caller must expect that a nonzero exit means integrity issues were found.
- **Raises** whatever `api.check_integrity` raises (see §7); the caller does not wrap this in `try/except`, unlike sibling commands such as `cmd_show` or `cmd_add`.

Callers do **not** need to inspect the return value — the exit status is the meaningful result.

## 5. Algorithm (step-by-step)

1. **Backend guard:** call `_require_sqlite(args, "check-integrity")`. This reads `args.pg` and `REASONS_PG_CONNINFO`; if a PG backend is in use it prints `Error: check-integrity is not supported with --pg` to stderr and calls `sys.exit(1)`. Otherwise it returns `None`.

2. **Fetch report:** call `api.check_integrity(db_path=args.db)`. This returns a dict of the form:
   ```python
   {
     "text_mutations": [{"node_id": str, ...}, ...],
     "chain_mutations": [{"node_id": str, "justification_index": int, ...}, ...],
     "missing_hashes": int,
   }
   ```
   (The exact extra keys — hashes, timestamps — are not used here.)

3. **Report text mutations:** if `result["text_mutations"]` is truthy, print a header line with its count, then for each item print `  {node_id}: text changed since creation`, followed by a blank line.
   *Note:* the loop variable is `f`, and the string literal prefix is also `f"..."`. These do not collide — the prefix is tokenized as part of the string literal, not as a variable reference.

4. **Report chain mutations:** if `result["chain_mutations"]` is truthy, print a header line with its count, then for each item print `  {node_id} j{justification_index}: antecedent text changed`, followed by a blank line. Here the "chain" refers to the justification's stored hash over its antecedent texts — a mismatch means an antecedent's text was changed after this justification was recorded.

5. **Report missing hashes:** if `result["missing_hashes"]` is truthy, print `Missing hashes: {n} (run 'reasons backfill-hashes' to compute)` and a blank line. This is a remediation hint, not a failure.

6. **Decide exit:** `total = len(text_mutations) + len(chain_mutations)`. If `total` is truthy:
   - print `{total} integrity issue(s) found`
   - `sys.exit(1)`.
   
   Otherwise print `All Merkle hashes verified — no mutations detected` and return normally (exit 0).

**Subtle behavioral note:** despite the phrasing of the final message ("All Merkle hashes verified"), this line is also printed when there are missing hashes — because missing hashes are not counted as mutations. Correct handling of missing hashes is therefore "run `backfill-hashes`", which is exactly what the earlier warning says.

## 6. Side Effects

- **stdout writes** — human-readable report lines (and blank separator lines).
- **stderr write** — only via `_require_sqlite` when PG is used.
- **Process termination** — `sys.exit(1)` on mutation findings or when `_require_sqlite` rejects PG.
- **Read-only otherwise:** no DB writes, no filesystem mutations, no external calls beyond the `api.check_integrity` read.

## 7. Error Handling

- **Handled gracefully:** PostgreSQL backend — rejected by `_require_sqlite` with a clean stderr message and exit 1.
- **Not handled:** any exception from `api.check_integrity` (e.g. `FileNotFoundError` for a missing DB, `sqlite3.DatabaseError`, `KeyError` if the result dict lacks an expected key, or `PermissionError`). This handler has **no** `try/except` around the API call, unlike adjacent commands such as `cmd_check_quotes` or `cmd_check_stale`. Such failures therefore propagate as tracebacks out of `main()` (or, if `main()` were called under `-X faulthandler`, visibly to stderr). This is a deliberate-looking difference — the integrity check is a diagnostic that is supposed to be honest, so a broken DB failing loudly may be acceptable — but it is not enforced by any code comment.
- **Silent "0 hashes missing":** when `result["missing_hashes"]` is `0`, the branch is skipped entirely — no line is printed.
- **Ignored fields:** mutation dict entries surely carry the stored/expected and actual hash values, but they are not printed, so the operator does not see *what* changed — only that text changed.

## 8. Usage Patterns

Typical invocation from a shell:
```bash
reasons check-integrity            # uses default reasons.db
reasons check-integrity --db my.db
```
Integration in scripts/CI:
```bash
reasons check-integrity || echo "integrity failure"
```
- Since a nonzero exit indicates tampering/corruption, treat exit 1 as a hard failure in CI.
- Because "missing hashes" do not cause a nonzero exit, an automated check should *also* grep for `Missing hashes:` if it wants to enforce a fully-hashed DB. Combined with `reasons backfill-hashes`, the natural sequence is: backfill first, then `check-integrity` and expect exit 0.
- Do not call this against a PG-backed store — `_require_sqlite` will exit early by design (PgApi has no equivalent implementation, consistent with `mark-duplicate`, `defeat-justification`, `check-quotes`, etc.).

## 9. Dependencies

- `reasons/api.check_integrity` — the underlying hash computation and comparison. Its result dict shape is the actual contract this function relies on.
- `reasons/cli._require_sqlite` — local helper that reads `args.pg` / `REASONS_PG_CONNINFO` and enforces SQLite-only.
- `sys` — for `sys.exit(1)`.
- No JSON, no filesystem, no network.

**Assumptions not enforced by types:**
1. `api.check_integrity` never returns `None` and always includes all three documented keys.
2. Each mutation dict always contains `node_id` (and `justification_index` for chain mutations).
3. `missing_hashes` is an integer count (its formatting as `{result['missing_hashes']}` strongly suggests so; if it were a list, the message would contain `[...]`, which the wording "run 'reasons backfill-hashes' to compute" doesn't reflect).
4. The DB exists and is a valid RMS SQLite database — the handler does not check this before calling the API.
5. A successful integrity run is equivalent to "all text and chain hashes matched"; nothing else (e.g., schema version) is checked.

## Topics to Explore

- [function] `reasons/api.py:check_integrity` — The real hash comparison logic; needed to understand exactly what "text mutation" and "chain mutation" mean and how the Merkle chain is computed.
- [function] `reasons/cli.py:cmd_backfill_hashes` — The suggested remediation for missing hashes; shows how hashes are initially populated and why a missing hash is not treated as a mutation.
- [function] `reasons/cli.py:_require_sqlite` — The backend guard shared by multiple commands; documents the "PostgreSQL is not supported" policy across the CLI.
- [file] `tests/test_cli.py` — Exercises the CLI end-to-end; useful for understanding expected stdout/exit-code behavior for the various branches (mutations vs. missing hashes vs. clean).
- [general] `merkle-hash-integrity-model` — How the belief-network stores per-node text hashes and per-justification chain hashes; relevant because the CLI's correctness hinges entirely on the API's hashing scheme.

## Beliefs

- `check-integrity-exits-nonzero-only-on-mutations` — `cmd_check_integrity` calls `sys.exit(1)` iff `len(text_mutations) + len(chain_mutations) > 0`; missing hashes do not affect the exit code.
- `cmd-check-integrity-requires-sqlite` — The command is rejected under PostgreSQL via `_require_sqlite(args, "check-integrity")`, which exits 1 before calling `api.check_integrity`.
- `missing-hashes-are-advisory` — A nonzero `missing_hashes` is printed with a pointer to `reasons backfill-hashes` but still results in the final "All Merkle hashes verified — no mutations detected" message and exit 0.
- `cmd-check-integrity-does-not-catch-api-errors` — Unlike `cmd_check_quotes` and `cmd_check_stale`, `cmd_check_integrity` has no `try/except` around `api.check_integrity`, so API-layer exceptions (missing DB, `KeyError`, etc.) propagate as tracebacks.
- `cmd-check-integrity-output-omits-hash-values` — The report prints only `node_id` (text mutations) and `node_id` + `justification_index` (chain mutations); the actual stored/expected hash values in the API result are ignored.
