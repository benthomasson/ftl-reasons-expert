---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Search beyond the provided zero-match result to determine whether dry-run defaults are set in CLI, API, or lower-level repair functions.

## Where dry-run defaults actually live

The zero-match results for `find_repair_function_signatures`, `inspect_cli_repair_args`, and `inspect_api_repair_args` are misleading. The broader `dry[_-]?run` search and the file reads show that dry-run is definitely present, with **different defaults at different layers**.

### Lower-level repair functions

In `reasons/repair.py`, the main repair orchestrators default to **applying changes**:

- `repair_beliefs(...)` has `dry_run=False` in its signature at `reasons/repair.py:361`.
- `repair_smuggled_beliefs(...)` also has `dry_run=False` at `reasons/repair.py:497`.
- The internal helper `_do_search_and_link(...)` has no default for `dry_run`; it receives it explicitly at `reasons/repair.py:301`.
- Actual writes are gated on `if not dry_run:`:
  - `reasons/repair.py:344` gates `api.add_justification`
  - `reasons/repair.py:437` gates metadata for linked repairs
  - `reasons/repair.py:455` gates supersede/soften writes
  - `reasons/repair.py:464` gates retract/abandon writes
  - `reasons/repair.py:476` gates research metadata writes
  - `reasons/repair.py:597` is another `if not dry_run:` gate in the smuggled-belief path

So the lower-level repair modules are **not dry-run by default**. Unless a caller passes `dry_run=True`, these functions will apply repairs.

The tests confirm this behavior:

- `tests/test_repair.py::TestRepairSmuggledBeliefs::test_full_repair_flow` calls `repair_smuggled_beliefs(...)` without `dry_run` and expects `api.add_justification` to be called.
- `tests/test_repair.py::TestRepairSmuggledBeliefs::test_dry_run_no_apply` passes `dry_run=True` and asserts `api.add_justification` is **not** called.

### Premise repair module

`reasons/repair_premises.py` has a different design. Its `repair_premises(...)` function has **no `dry_run` parameter at all**. It returns rewrite/retract recommendation dictionaries and does not perform database writes itself. Dry-run enforcement for premise repair must therefore happen in whatever caller applies those returned actions.

### API layer

The API layer is mixed and has some defaults that differ from the lower-level repair functions.

Some API functions default to **dry-run True**:

- `reasons/api.py:1623`: `dry_run: bool = True`
- `reasons/api.py:1634`: `with _with_network(db_path, write=not dry_run) as net:`
- `reasons/api.py:1674`: `if dry_run:`
- `reasons/api.py:1718`: `if not dry_run and migrated:`
- `reasons/api.py:1728`: another `dry_run: bool = True`
- `reasons/api.py:1741`: docstring says `dry_run: If True, classify but don't write to db`
- `reasons/api.py:1786`: `if not dry_run:`

Other API functions default to **dry-run False**:

- `reasons/api.py:4209`: `dry_run: bool = False`
- `reasons/api.py:4246`: `with _with_network(db_path, write=not dry_run) as net:`
- `reasons/api.py:4339`: `if not dry_run:`
- `reasons/api.py:4436`: conditional result based on `dry_run`
- `reasons/api.py:4607`: `dry_run: bool = False`
- `reasons/api.py:4669`: `if dry_run:`
- `reasons/api.py:4676` and `reasons/api.py:4721`: result dictionaries include `"dry_run": True/False`
- `reasons/api.py:4884`: `dry_run: bool = False`
- `reasons/api.py:4894`: docstring mentions `(unless dry_run=True)`
- `reasons/api.py:4969`: `if not dry_run and results:`

So API defaults depend on the specific API function. Some API operations are safe-by-default previews, while others write by default.

### CLI layer

The CLI layer is **not determinable from the provided observations**. The `inspect_cli_repair_args` search returned zero matches, but that is not trustworthy because `tests/test_repair.py` clearly invokes CLI commands like:

- `run_cli("repair-smuggled", "--help")`
- `run_cli("repair-smuggled", db_path="test.db")`

The observations include only `reasons/cli.py` imports, not the repair command definitions. Therefore we cannot tell whether the CLI:

1. calls lower-level functions like `repair_smuggled_beliefs` directly, inheriting `dry_run=False`, or
2. calls an API wrapper that defaults to `dry_run=True`, or
3. explicitly passes `dry_run` based on a CLI flag.

This is the key missing piece.

## Summary

Dry-run defaults are definitely set in the codebase:

- **Lower-level repair orchestrators** in `reasons/repair.py` default to `dry_run=False`.
- **Internal repair helpers** receive `dry_run` explicitly and gate writes with `if not dry_run`.
- **Premise repair** has no `dry_run` parameter and returns actions rather than writing directly.
- **API functions** have mixed defaults: some are `dry_run=True` (`reasons/api.py:1623`, `:1728`) and some are `dry_run=False` (`reasons/api.py:4209`, `:4607`, `:4884`).
- **CLI defaults** cannot be confirmed because the CLI repair argument definitions are absent from the observations.

The important risk is a possible default mismatch: if the CLI calls a lower-level repair function without explicitly passing `dry_run=True`, it will apply changes by default. If it calls an API wrapper that defaults to `dry_run=True`, it will preview by default.

## Topics to Explore

- [file] `reasons/cli.py` — Inspect the repair command definitions to see whether CLI commands pass `dry_run` explicitly or rely on lower-level/API defaults.
- [function] `reasons/api.py:repair_smuggled_beliefs` — Identify the exact API function around line 1623 and confirm its `dry_run=True` default and call path from the CLI.
- [function] `reasons/repair_premises.py:repair_premises` — Find the caller that applies rewrite/retract recommendations and verify whether that caller implements dry-run behavior.
- [general] `dry-run-default-mismatch` — Compare API defaults (`True` for some functions) with lower-level repair defaults (`False`) to assess accidental-write risk.
- [file] `tests/test_repair.py` — Add or inspect CLI-level tests for dry-run defaults, since current tests cover the lower-level `dry_run=True` path but not the CLI default.

## Beliefs

- `repair-beliefs-defaults-to-dry-run-false` — `repair_beliefs` in `reasons/repair.py:361` has `dry_run=False`, so it applies repairs unless the caller overrides it.
- `repair-smuggled-beliefs-defaults-to-dry-run-false` — `repair_smuggled_beliefs` in `reasons/repair.py:497` also defaults to `dry_run=False`, and tests confirm `add_justification` is called when `dry_run` is omitted.
- `api-has-mixed-dry-run-defaults` — API functions at `reasons/api.py:1623` and `:1728` default to `dry_run=True`, while functions at `:4209`, `:4607`, and `:4884` default to `dry_run=False`.
- `repair-premises-has-no-dry-run-parameter` — `repair_premises` in `reasons/repair_premises.py` returns rewrite/retract recommendations and has no `dry_run` parameter; dry-run enforcement must happen in its caller.
- `cli-dry-run-default-is-not-observable` — The provided observations do not include `reasons/cli.py` repair argument definitions, and the zero-match `inspect_cli_repair_args` result is contradicted by CLI tests invoking `repair-smuggled`.
