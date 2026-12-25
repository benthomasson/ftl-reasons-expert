---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Explore the distinction between CLI syntax errors and runtime domain errors.

# CLI Syntax Errors vs. Runtime Domain Errors

`reasons/cli.py` describes itself as "thin wrappers around reasons.api — each command calls an api function and formats the result dict for terminal output." That layering produces two fundamentally different failure regimes, plus a couple of hybrids worth knowing about.

## 1. Syntax errors: argparse kills the process before the domain is touched

The CLI uses `argparse` (imported at `reasons/cli.py:6`), and tests drive everything through `main()` (`from reasons.cli import main`, `tests/test_cli.py:9`). If argv doesn't match the declared grammar — unknown subcommand, missing positional, bad flag — argparse prints usage to stderr and raises `SystemExit(2)` *during parsing*. Consequences:

- No `cmd_*` handler executes
- No `api.*` call is made; no database is opened or mutated
- The failure is a pure function of argv — deterministic, independent of database state

One caveat: the observations only show the first 200 of 4,468 lines of `reasons/cli.py`, so `main()` itself (parser construction, dispatch) is unobserved. The exit-2 behavior is argparse's default convention, consistent with the architecture, but not directly witnessed in the shown code.

## 2. Runtime domain errors: the `try/except/sys.exit(1)` pattern

Every handler wraps exactly its `api.*` call in a `try` block and catches a narrow tuple of exceptions. The canonical shape, from `cmd_add` (`reasons/cli.py:41-67`):

```python
try:
    result = api.add_node(...)
    print(f"Added {result['node_id']} ...")   # success → stdout
except ValueError as e:
    print(f"Error: {e}", file=sys.stderr)     # failure → stderr
    sys.exit(1)
```

The exception type doubles as a coarse error taxonomy:

| Exception | Domain meaning | Handler(s) |
|---|---|---|
| `FileExistsError` | DB already initialized; CLI adds a remedy hint ("Use --force") | `cmd_init` (`reasons/cli.py:28-31`) |
| `ValueError` | Invalid input / duplicate node | `cmd_add`, `cmd_add_justification`, `cmd_mark_duplicate`, `cmd_mark_superseded` |
| `KeyError` | Unknown node ID | `cmd_retract`, `cmd_add_justification` |
| `IndexError` | Justification index out of range | `cmd_remove_justification` |

Properties that distinguish this tier from syntax errors:

- **State-dependent**: the same argv succeeds or fails depending on DB contents — `reasons add a ...` works once and fails on the second run (`test_add_duplicate_fails`).
- **stderr + exit 1**, uniformly. `cmd_init` is the only handler that adds an actionable remedy alongside the raw exception message.
- **Narrow catches imply a third tier**: only these builtins are caught. Anything else — a `sqlite3.OperationalError`, a `TypeError` from a formatting bug — escapes as a raw traceback. User errors get graceful messages; programmer errors get stack traces.

Note there appear to be **no custom exception classes** — every `except` clause names a builtin. However, the grep observations are unreliable on this point (see below).

## Hybrids

**Backend capability gates.** `cmd_mark_duplicate` and `cmd_mark_superseded` check `--pg` / `REASONS_PG_CONNINFO` *before* calling the API and exit 1 with "not supported with --pg (no PgApi implementation)". The invocation parses fine; this is neither a syntax error nor a domain-state error — it's a feature-availability failure the CLI layer owns because the API has no PgApi path for these operations.

**Idempotent no-ops.** Not every "nothing happened" is an error. `cmd_retract` on an already-OUT node exits 0 with "already OUT"; `assert` on an already-IN node exits 0 with "already IN" (`test_retract_already_out`, `test_assert_already_in`). The API signals this via the result dict (`result["changed"]` is falsy) rather than raising. So the contract is: **exceptions = failure; result-dict fields = successful outcomes, including no-ops.**

## How tests verify the contract

`run_cli` (`tests/test_cli.py:17-30`) is deliberately tier-agnostic: it patches `argv`/`stdout`/`stderr`, calls `main()`, catches `SystemExit`, and returns `e.code` — falling back to 0 if `main()` returns normally. One helper covers all tiers:

- `code == 0` — success and idempotent no-ops
- `code == 1` — domain errors, with assertions pinning the stderr channel (`assert "Error" in err`, `assert "--force" in err` — e.g., `test_init_refuses_existing`, `test_retract_missing`)
- `code == 2` — argparse usage errors. **No test in the observed excerpt exercises this path** (e.g., `run_cli("bogus-command")`); worth checking in the remaining ~1,550 lines of the test file.

## What the observations can't tell us

- **`main()` is unseen** — the argparse grammar, subparser definitions, and any global exception handling live past line 200 of `reasons/cli.py`.
- **The raise sites are unseen** — we only see the `except` side. `reasons/api.py` (and whatever backs it) is where these builtins actually originate.
- **The greps contradict the file contents.** `find_exit_code_handling` searched for `sys\.exit|SystemExit|argparse` and returned zero matches, yet all three are demonstrably present in the shown excerpt of `reasons/cli.py`. Those searches were evidently scoped elsewhere or misconfigured — so treat the zero-match results for `class \w*Error` and `raise \w*Error` as unreliable too.
- `reasons_lib/cli.py` is a pure re-export shim (`from reasons.cli import *`), so error behavior is identical regardless of import path.

## Topics to Explore

- [file] `reasons/api.py` — The raise side of the error contract: where ValueError/KeyError/IndexError/FileExistsError originate, and whether the API ever reports errors in result dicts instead of raising
- [function] `reasons/cli.py:main` — Builds the argparse grammar and dispatches subcommands; confirms where syntax errors exit(2) and whether any global exception handling wraps dispatch
- [general] `exit-code-contract` — The 0/1/2 semantics and how shell scripts, CI pipelines, or wrapper tools can distinguish usage mistakes from domain failures
- [function] `reasons/cli.py:_backend_kwargs` — How --db vs --pg/REASONS_PG_CONNINFO backend selection flows into every api.* call, and why some commands gate on it before calling the API
- [general] `unhandled-exception-tier` — What escapes the narrow except clauses (sqlite errors, TypeErrors) and whether tracebacks are intentional as a bug-vs-user-error signal

## Beliefs

- `domain-errors-map-to-exit-1` — Every exception caught in a `reasons/cli.py` command handler is printed to `sys.stderr` and terminates the process via `sys.exit(1)`.
- `caught-exceptions-are-builtins` — Handlers catch only builtin exception types (FileExistsError, ValueError, KeyError, IndexError); any other exception from `api.*` propagates as an unhandled traceback.
- `idempotent-noops-exit-0` — Retracting an already-OUT node or asserting an already-IN node exits 0 with an informational message, per `tests/test_cli.py`.
- `argparse-precedes-dispatch` — Argument parsing completes before any `cmd_*` handler runs, so syntax errors never trigger `api.*` calls or database access.
- `backend-gates-precede-api-calls` — `cmd_mark_duplicate` and `cmd_mark_superseded` exit 1 before invoking the API when the PostgreSQL backend is selected via `--pg` or `REASONS_PG_CONNINFO`.
