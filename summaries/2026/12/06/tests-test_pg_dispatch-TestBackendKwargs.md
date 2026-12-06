---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Function: TestBackendKwargs in tests/test_pg_dispatch.py

# `TestBackendKwargs` — Explanation

## Purpose

`TestBackendKwargs` is a plain pytest test class (no `__init__`, methods prefixed `test_`) that exercises `reasons.cli._backend_kwargs`. That helper translates a parsed `argparse.Namespace` (plus a couple of environment variables) into the keyword arguments that downstream `reasons.api` / `reasons.pg` functions unpack to select a backend:

- `{"db_path": <path>}` → SQLite mode
- `{"pg_conninfo": <conninfo>, "domain_id": <id>}` → PostgreSQL mode

The class exists to lock in three behavioral rules of `_backend_kwargs`:

1. **Default backend is SQLite** using `args.db`.
2. **Precedence is CLI > env var > default** for the two PG-related fields.
3. **PG mode is not optional-without-pairing**: if a PG conninfo is resolved but a domain/project ID is not, the helper exits the process (`SystemExit`) instead of silently doing something wrong.

Each method is a narrative specification of one branch of that decision tree.

## Contract

**Preconditions (assumed by the tests, not enforced by types):**
- `args` has attributes `db` (str), `pg` (str | None), `domain_id` (str | None). `argparse.Namespace` provides these dynamically — nothing statically checks them.
- Environment may contain `REASONS_PG_CONNINFO` and `REASONS_PROJECT_ID`. Tests that depend on those keys being absent explicitly scrub them.

**Postconditions (what the tests assert):**
- Return value is *exactly* one of:
  - `{"db_path": <args.db>}`
  - `{"pg_conninfo": <resolved conninfo>, "domain_id": <resolved id>}`
- No extra keys are produced (assertions use exact `==`).
- When PG mode is selected but a domain ID cannot be resolved, `SystemExit` is raised.

**Invariants:**
- The returned dict is always safe to splat (`**kwargs`) into public API functions such as `hash_sources`, `check_stale`, `lookup`, `add_repo`, etc., which all accept the corresponding keyword names.
- Resolution is "first truthy wins" for both `pg` and `domain_id`, resolved independently.

## Parameters

The class has no parameters; the *subject* function has:

| Source | Symbol | Type | Meaning |
|---|---|---|---|
| `args` | `db` | str | Path to the SQLite database file (e.g. `"reasons.db"`). Only consumed in SQLite mode. |
| `args` | `pg` | str \| None | PostgreSQL conninfo from `--pg`. `None` means "not set on CLI". |
| `args` | `domain_id` | str \| None | Project/domain identifier for PG. `None` means "not set on CLI". |
| env | `REASONS_PG_CONNINFO` | str \| unset | Fallback PG conninfo. |
| env | `REASONS_PROJECT_ID` | str \| unset | Fallback domain/project ID. |

**Edge cases each test isolates:**
- `test_sqlite_default` and `test_pg_missing_domain_id_exits` **rebuild a filtered copy of `os.environ`** (excluding the two `REASONS_*` keys) and apply it with `patch.dict(..., clear=True)`. This is essential: without it, a developer whose shell has `REASONS_PG_CONNINFO` exported would flip those tests into PG mode and break them.
- `test_pg_with_domain_id` and `test_cli_overrides_env` do *not* clear the host environment. That's safe only because CLI values trump env values in every case they cover.
- `test_env_var_fallback` uses `patch.dict` *without* `clear=True`, so it merges — but it sets exactly the two keys under test, which is sufficient since `_backend_kwargs` only reads those two.

A minor style quirk: the module never does `import os` at the top; the tests use `__import__("os").environ` inline, and `patch.dict`'s string target `"os.environ"` triggers mock's own import machinery. This works but is unusual.

## Return Value

Each test method returns `None` — pytest convention: assertions pass silently or raise `AssertionError` / `SystemExit`.

What the *class* documents as the return contract of `_backend_kwargs`:

- SQLite path: `{"db_path": "reasons.db"}` (exact equality asserted — no `domain_id` key leaked in).
- PG path: `{"pg_conninfo": ..., "domain_id": ...}` (exact equality asserted — no `db_path` leaked in).
- Error path: `SystemExit` (from `sys.exit(...)` inside the helper; not a returned error dict).

`SystemExit` subclasses `BaseException`, not `Exception`, which is precisely why `pytest.raises(SystemExit)` is used instead of `pytest.raises(Exception)`. Callers are expected to let this propagate to terminate the CLI.

## Algorithm (walkthrough)

### Per-test algorithm

1. Construct `argparse.Namespace(db=..., pg=..., domain_id=...)`.
2. Optionally build a sanitized env dict (or patch in specific keys).
3. Call `_backend_kwargs(args)` inside the env patch.
4. Compare the returned dict with `==`, or wrap the call in `pytest.raises(SystemExit)`.

### Inferred logic of `_backend_kwargs` (reconstructed from the tests)

```
pg        = args.pg        or os.environ.get("REASONS_PG_CONNINFO")
domain_id = args.domain_id or os.environ.get("REASONS_PROJECT_ID")

if pg:
    if not domain_id:
        sys.exit(...)          # non-zero exit: "domain_id required with pg"
    return {"pg_conninfo": pg, "domain_id": domain_id}

return {"db_path": args.db}
```

Mapping to tests:

| Test | `args.pg` | `args.domain_id` | env | Result |
|---|---|---|---|---|
| `test_sqlite_default` | `None` | `None` | scrubbed | `{"db_path": "reasons.db"}` |
| `test_pg_with_domain_id` | URL | `"abc-123"` | host | PG kwargs |
| `test_pg_missing_domain_id_exits` | URL | `None` | scrubbed | `SystemExit` |
| `test_env_var_fallback` | `None` | `None` | both set | PG kwargs from env |
| `test_cli_overrides_env` | URL | `"cli-proj"` | both set to *env* values | PG kwargs from CLI |

The `test_cli_overrides_env` test is the strongest precedence proof: both CLI and env are populated, yet the assertion requires the CLI values, so `or`-chaining must run `args` first.

## Side Effects

- **Environment mutation during tests only**: `unittest.mock.patch.dict` temporarily replaces `os.environ` and restores it on exit. `clear=True` variants temporarily blank out the entire environment.
- **Process-control signal**: in `test_pg_missing_domain_id_exits`, the subject function raises `SystemExit`, which pytest catches. In production this call *terminates the process*; nothing in the test class swallows it.
- **No I/O, no DB connections**: `_backend_kwargs` builds a dict only — SQLite files are not opened and PG connections are not attempted. Backend-touching behavior is tested elsewhere (`TestHashSourcesDispatch`, `TestPgDispatch`, etc.).

## Error Handling

- **`SystemExit`** is the only error case covered. It is expected, not caught at the caller level — the CLI contract is "exit non-zero with a usage message."
- The exact exit message / code is **not asserted** — only that the process attempts to exit. If you change the message, these tests still pass. That's a small coverage gap.
- No `ValueError` / `RuntimeError` is expected from this helper. If types drift (e.g. `args.pg` becomes an object), the tests would not catch it.

## Usage Patterns

Typical production usage:

```python
args  = parser.parse_args(argv)
kwargs = _backend_kwargs(args)   # may sys.exit on missing domain_id
result = hash_sources(**kwargs)  # or check_stale(**kwargs), lookup(**kwargs), ...
```

Caller obligations:
- Pass an `argparse.Namespace` with the three expected attributes (dynamic — not enforced by type hints).
- Accept that this function may terminate the process; don't wrap it in `except Exception`.
- Do not pre-normalize falsy values — the helper treats `None` and `""` identically via `or` (so `args.pg=""` behaves like unset; `args.domain_id=""` also behaves like unset, which would trigger `SystemExit` if a conninfo is present).

The tests themselves are also useful as documentation of the intended precedence — they read as a decision table.

## Dependencies

- `argparse` — provides `Namespace` for the fake parsed args.
- `pytest` — test runner, `pytest.raises(SystemExit)`.
- `unittest.mock.patch` (`patch.dict`) — environment control.
- `os` — accessed via `__import__("os")` inline; not imported at module top.
- `reasons.cli._backend_kwargs` — subject under test (imported at the top of the file).
- Names of the two `REASONS_*` env vars are hard-coded across tests.

### Assumptions not enforced by the type system

- `args` **must** expose `.db`, `.pg`, `.domain_id`; a typo would surface only at runtime.
- The env-var names are a fixed string contract — nothing guarantees `_backend_kwargs` and these tests read the same constants.
- `SystemExit` (not a `ValueError` or `typer.Exit`) is the agreed failure mode for missing `domain_id`.
- Default SQLite filename `"reasons.db"` lives in the *test*, not in the helper — `_backend_kwargs` returns whatever `args.db` holds; the default is set by the CLI parser.
- Empty strings are treated as unset (inferred from `or`, not from explicit checks). No test verifies this but it's the natural consequence of the implementation.

## Topics to Explore

- [function] `reasons/cli.py:_backend_kwargs` — See the actual precedence logic and the `sys.exit` message/code for the missing-domain_id case.
- [file] `reasons/cli.py` — Understand how `--db`, `--pg`, and `--domain-id` are declared and whether the parser supplies defaults for `pg` / `domain_id` before `_backend_kwargs` runs.
- [function] `reasons/cli.py:_require_sqlite` — Sibling helper that blocks SQLite-only subcommands when PG is configured; note its env-var check mirrors `_backend_kwargs`.
- [file] `reasons/api.py` — See how `pg_conninfo=` and `domain_id=` kwargs are consumed (dispatch to `PgApi`) versus `db_path=` (SQLite path).
- [general] `env-var-precedence-convention` — Compare how `REASONS_PG_CONNINFO` / `REASONS_PROJECT_ID` are resolved here vs. elsewhere in the CLI (e.g., `_require_sqlite`, `reasons.api` dispatch helpers) to confirm the convention is uniform.

## Beliefs

- `cli-args-override-env-vars` — When both a CLI value and a matching `REASONS_*` env var are set, `_backend_kwargs` returns the CLI value.
- `pg-mode-requires-domain-id` — A resolved PG conninfo *without* a resolved `domain_id` causes `_backend_kwargs` to raise `SystemExit`.
- `backend-kwargs-is-sqlite-xor-pg` — The return dict contains either `db_path` or `pg_conninfo`+`domain_id`, never both.
- `env-vars-enable-pg-without-cli-flags` — Setting `REASONS_PG_CONNINFO` and `REASONS_PROJECT_ID` alone is sufficient for `_backend_kwargs` to select PG mode.
- `sqlite-default-tests-scrub-reasons-env` — Tests that expect SQLite behavior explicitly remove the two `REASONS_*` keys to avoid host-environment contamination.
