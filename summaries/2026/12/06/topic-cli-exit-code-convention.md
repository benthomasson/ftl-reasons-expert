---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Every handler must catch domain errors and `sys.exit(1)` rather than raise; the test helper relies on this.

# Why Every CLI Handler Must `sys.exit(1)` Instead of Raising

## The contract in one sentence

Every command handler in `reasons/cli.py` is expected to translate a domain failure into a **`SystemExit` with code `1`** (by printing a human-readable message to `sys.stderr` and calling `sys.exit(1)`), never to let the underlying exception bubble up. The test harness `run_cli` in `tests/test_cli.py` is built around exactly that behavior, so the moment a handler re-raises a domain error, the failure tests stop measuring the CLI contract and start crashing the test.

---

## 1. The handler side: `reasons/cli.py`

The docstring at the top of `reasons/cli.py` (line ~2) already frames the file as "Thin wrappers around reasons.api — each command calls an api function and formats the result dict for terminal output." That framing is important: handlers are *not* supposed to reason about the domain. The `api` module raises, the handler catches, prints, and exits.

The pattern is repeated in every visible handler. A few concrete examples from the excerpt:

| Handler | Approx. line | Exception caught | Failure behavior |
|---|---|---|---|
| `cmd_init` | `reasons/cli.py:17` | `FileExistsError` | prints two lines to stderr, `sys.exit(1)` (~lines 28–31) |
| `cmd_add` | `reasons/cli.py:41` | `ValueError` | prints `Error: …` to stderr, `sys.exit(1)` (~lines 65–67) |
| `cmd_add_justification` | `reasons/cli.py:~71` | `(KeyError, ValueError)` | same pattern |
| `cmd_remove_justification` | `reasons/cli.py:~95` | `(KeyError, ValueError, IndexError)` | same pattern |
| `cmd_retract` | `reasons/cli.py:~120` | `KeyError` | same pattern |
| `cmd_mark_duplicate` | `reasons/cli.py:~145` | `(KeyError, ValueError)` | same pattern |
| `cmd_mark_superseded` | `reasons/cli.py:~175` | `(KeyError, ValueError)` | same pattern |
| `cmd_defeat_justification` | `reasons/cli.py:~205` | `(KeyError, ValueError, IndexError)` | same pattern |
| `cmd_defeat_with_scope` | `reasons/cli.py:~240` | `(KeyError, ValueError, IndexError)` | same pattern, plus pre-flight file/JSON validation that also calls `sys.exit(1)` |

Two things stand out:

- **No custom exception type.** The search for `class .*Error|Domain|domain error` returned **zero matches** (`find_domain_error_definitions`). So "domain errors" here are the *builtin* exceptions (`ValueError`, `KeyError`, `IndexError`, `FileExistsError`) that `api.*` raises — not a dedicated `DomainError` class. This matters because it means "catch domain errors" is enforced by convention (catch each builtin the api layer can raise), not by type hierarchy.
- **A few handlers bypass the try/except on purpose**: `cmd_mark_duplicate`, `cmd_mark_superseded`, `cmd_defeat_justification`, `cmd_defeat_with_scope`, and `cmd_migrate_defeaters` all short-circuit with a direct `sys.exit(1)` when `--pg` is passed, because PgApi has no implementation for them. That is still the same contract — exit code 1, no exception escapes.

### ⚠️ A visible gap

`cmd_migrate_defeaters` (~line 250 in the excerpt) calls `api.migrate_retract_to_defeaters(...)` **outside** any `try/except`. If that api function can raise `ValueError` / `KeyError`, this handler already violates the stated invariant. The excerpt cuts off right after, so it must be verified in the rest of the 4,259-line file.

---

## 2. The test side: `tests/test_cli.py`

`run_cli` at `tests/test_cli.py:17` is the contract enforcer:

```python
def run_cli(*args, db_path=None):
    argv = ["reasons"]
    if db_path:
        argv += ["--db", db_path]
    argv += list(args)
    stdout, stderr = StringIO(), StringIO()
    with patch.object(sys, "argv", argv), \
         patch.object(sys, "stdout", stdout), \
         patch.object(sys, "stderr", stderr):
        try:
            main()
        except SystemExit as e:                             # line 28
            return stdout.getvalue(), stderr.getvalue(), e.code
    return stdout.getvalue(), stderr.getvalue(), 0          # line 30
```

The helper assumes exactly two outcomes of `main()`:

1. **Normal completion** → return `(stdout, stderr, 0)`.
2. **Handler calls `sys.exit(1)`** → `SystemExit` is caught at line 28, and `e.code` becomes the third tuple element.

What happens if a handler *raises* instead?

- The exception is **not** a `SystemExit`, so `run_cli`'s `try/except` does not catch it.
- `patch.object(sys, "stdout", …)` / `patch.object(sys, "stderr", …)` are still active, but the context manager unwinds as pytest re-raises.
- The test itself fails with the domain traceback (e.g., `KeyError: 'missing'`) rather than getting a clean `code == 1` to assert on.
- Tests like `test_init_refuses_existing`, `test_add_duplicate_fails`, `test_add_justification_missing_node`, and `test_retract_missing` **would never reach their `assert code == 1`** line.

So `run_cli` is not merely a convenience wrapper — it is the mechanism by which pytest observes the CLI's exit status at all. Without `sys.exit(1)` in handlers, there is no integer to assert against.

### What the tests actually assert

The excerpt of `tests/test_cli.py` shows the failure-path assertions that depend on `code == 1`:

- `test_init_refuses_existing` (`tests/test_cli.py:~57`) — `assert code == 1; assert "--force" in err` — verifies `cmd_init`'s `FileExistsError → sys.exit(1)` branch also prints the hint to stderr.
- `test_add_duplicate_fails` (`tests/test_cli.py:~85`) — `assert code == 1; assert "Error" in err` — verifies `cmd_add` catches `ValueError` from `api.add_node`.
- `test_add_justification_missing_node` (`tests/test_cli.py:~130`) — `assert code == 1; assert "Error" in err` — verifies `cmd_add_justification` catches `KeyError`.
- `test_retract_missing` (`tests/test_cli.py:~200`) — `assert code == 1` — verifies `cmd_retract` catches `KeyError`.

Because the handler prints via `print(..., file=sys.stderr)` *and then* calls `sys.exit(1)`, both `err` content and `code` are observably correct — the two halves of the contract are tested together.

---

## 3. Why this design (and not "just let it raise")

- **CLI ergonomics**: an unhandled exception prints a Python traceback to the user, which is noise. `sys.exit(1)` after a formatted `Error:` line is the conventional Unix-y output.
- **`argparse` compatibility**: `argparse` already raises `SystemExit` for arg errors (code 2), so handler-level `SystemExit` for domain errors keeps the whole CLI on one exception model — `main()` never needs to distinguish "arg parse failure" from "domain failure."
- **Testability**: as shown, it lets `run_cli` turn any failure into a plain integer to assert on, with no pytest plugin or subprocess needed.

---

## 4. Inconsistencies in the supplied observations (important)

Two searches in the observations contradict the source excerpts and should be treated as **search failures, not facts**:

- `find_sys_exit_usage_in_cli` reports `"matches": [], "total_count": 0` for `sys\.exit`, yet the excerpt of `reasons/cli.py` literally contains `sys.exit(1)` in `cmd_init`, `cmd_add`, `cmd_add_justification`, and many others. The grep almost certainly failed (wrong `cwd`, wrong regex escaping, or a stale index).
- `find_systemexit_expectations_in_tests` reports zero matches for `SystemExit|sys\.exit|exit_code`, yet `tests/test_cli.py:28` is literally `except SystemExit as e:` and every failure test asserts `code == 1`.

So the invariant *is* real in the code, but the automated searches should be re-run before trusting "zero usages." The statement under explanation is grounded in the actual source excerpt, not the failing greps.

Additionally, `find_domain_error_definitions` returning zero matches means **there is no centralized `DomainError` class** in what was searched — which is precisely why each handler must enumerate builtin exception types rather than catch one umbrella. That makes it easy for a new api function to raise a type the handler doesn't catch, silently breaking the contract.

---

## 5. Minimal recommendation

Two options if you want to make this invariant enforceable rather than conventional:

1. **Central wrapper** in `main()`: wrap the `args.func(args)` dispatch in `try/except (ValueError, KeyError, IndexError, FileExistsError)` and call `sys.exit(1)` there once, deleting the per-handler boilerplate. The test contract is preserved (still `SystemExit(1)`).
2. **Introduce a `DomainError` base class** in `reasons/api.py`, have all api failures inherit from it, and have `run_cli` (or `main()`) catch that single type. This removes the risk of `cmd_migrate_defeaters` (and any handler below line 300) forgetting to catch a new exception subtype.

Either change keeps the guarantee that `run_cli` reads `e.code == 1` on failure, which is the observable contract the tests rely on.

---

## Topics to Explore

- [file] `reasons/api.py` — Where `ValueError`, `KeyError`, `IndexError`, and `FileExistsError` actually originate; the message wording matters because handlers print `f"Error: {e}"` to stderr.
- [function] `reasons/cli.py:main` — The dispatcher; verify it does not catch `SystemExit` and that `argparse` failures still surface as `SystemExit(2)`.
- [function] `reasons/cli.py:cmd_migrate_defeaters` — The visible handler that calls the api outside any `try/except`; confirms whether the invariant is actually universal or aspirational.
- [file] `tests/test_cli.py` — Full 1,795 lines; enumerate every `assert code == 1` to confirm which handlers are contract-tested and which are not.
- [general] `cli-exit-code-contract` — Compare with `tests/conftest.py` and any subprocess-based tests (`subprocess.run`, `--pg` skips) to see whether exit codes are also asserted outside `run_cli`.

## Beliefs

- `handlers-catch-builtin-errors` — CLI handlers catch builtin exceptions (`FileExistsError`, `ValueError`, `KeyError`, `IndexError`) from `api.*`, not a custom `DomainError` class.
- `handlers-exit-via-sys-exit-on-domain-failure` — On a caught domain error, handlers print to `sys.stderr` and call `sys.exit(1)` instead of re-raising.
- `run-cli-requires-systemexit-to-observe-code` — `run_cli` at `tests/test_cli.py:17` catches `SystemExit` and returns `e.code`; an uncaught exception bypasses the helper entirely.
- `exit-code-1-maps-to-failure-tests` — Failure-path tests (`test_init_refuses_existing`, `test_add_duplicate_fails`, `test_add_justification_missing_node`, `test_retract_missing`) assert `code == 1` and rely on both stderr text and `SystemExit` code.
- `migrate-defeaters-may-violate-contract` — `cmd_migrate_defeaters` calls `api.migrate_retract_to_defeaters` outside a `try/except` in the visible excerpt, the only observable exception to the stated invariant.
