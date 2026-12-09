---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Determine whether “not supported with --pg” is a stable user-facing contract or a message that can be standardized through `_require_sqlite`.

## What the code actually shows

There are two coexisting patterns in `reasons/cli.py` for rejecting a command when Postgres is selected:

**Pattern A — the helper (`_require_sqlite`)** at `reasons/cli.py:1399`:

```python
def _require_sqlite(args, command_name):
    ...
    print(f"Error: {command_name} is not supported with --pg", file=sys.stderr)
```

It emits the canonical message `Error: <command> is not supported with --pg` and (per the tests at `tests/test_pg_dispatch.py:88–99`, which assert `pytest.raises(SystemExit)`) exits with code 1. It has 24 callers in `cli.py`: `check-quotes` (1198), `check-integrity` (1250), `backfill-hashes` (1278), `pin-sources` (1285), `pin-update` (1313), `pin-lines` (1330), `embed` (1434), `similar` (1489), `ask` (1550), `cluster-list` (1582), `deduplicate` (1626), `derive` (1859), `accept` (1966), `build-wiki` (2646), `review-beliefs` (2688), `review-justifications` (2851), `review-premises` (2916), `repair-premises` (3028), `propose-update` (3114), `repair-smuggled` (3215), `repair` (3257), `detect-contradictions` (3307).

**Pattern B — hand-rolled inline checks** at `cli.py:157, 179, 201, 232, 287, 324`, each of the form:

```python
if getattr(args, "pg", None) or os.environ.get("REASONS_PG_CONNINFO"):
    print("Error: <cmd> is not supported with --pg (no PgApi implementation)", file=sys.stderr)
    sys.exit(1)
```

covering `mark-duplicate`, `mark-superseded`, `defeat-justification`, `defeat-with-scope`, `migrate-defeaters`, `classify-defeaters`.

So the message is **already inconsistent** in the codebase: four of the six hand-rolled messages tack on `(no PgApi implementation)`, two do not, and the helper's message never does. The helper also doesn't emit the parenthetical.

## Which part is the contract?

The tests reveal the answer. At `tests/test_check_quotes.py:518` and `tests/test_embeddings.py:708`:

```python
assert "not supported with --pg" in err
```

Both are substring assertions against the *canonical* `_require_sqlite` message (they target `check-quotes` and `embed`, which already call `_require_sqlite`). So the only thing tests pin is the substring `not supported with --pg`. They do **not** pin:

- the `Error: ` prefix,
- the command name,
- the `(no PgApi implementation)` suffix,
- the exit code (though both paths call `sys.exit(1)`).

This means the **stable user-facing contract is the substring `not supported with --pg`**, plus "exit non-zero." The full text of any individual message is *not* a contract — the codebase already violates its own consistency.

## Can it be standardized through `_require_sqlite`?

Yes. `_require_sqlite(args, command_name)` produces `Error: <cmd> is not supported with --pg`, which:

1. Contains the exact substring the two existing tests assert on.
2. Enforces the same detection predicate (`args.pg` or `REASONS_PG_CONNINFO`) — matching the hand-rolled checks at lines 157/179/201/232/287/324 one-for-one.
3. Emits the same exit code (`sys.exit(1)`, confirmed by `TestRequireSqlite.test_pg_set_exits` / `test_env_pg_exits` at `tests/test_pg_dispatch.py:88–99`).

Migrating the six hand-rolled sites to `_require_sqlite(args, "<cmd>")` would therefore preserve every test-visible behavior.

## What actually changes

- The parenthetical `(no PgApi implementation)` would be dropped for `mark-duplicate`, `mark-superseded`, `defeat-justification`, and `migrate-defeaters`. That is a user-visible change, but it is not covered by any test in the observations.
- The message becomes uniform: `Error: <cmd> is not supported with --pg` — which is already what docs-writers/scripts most likely grep for.

The main risk is that some external tooling, wrapper script, or docs pin on `(no PgApi implementation)`. There is no evidence in the observations (no grep hits outside `cli.py`) either way — this is the exact thing that would need a repo-wide search before the migration.

## What's missing from the observations

- The full body of `_require_sqlite` (only the `def` line at 1399 and the print at 1402 are shown). The `sys.exit` is inferred from the tests, not directly observed.
- The exact `argparse` registration of `--pg` — `search_pg_option` returned 0 matches for the literal string `--pg`, which is almost certainly a search-tool quirk (the pattern starts with `-`), not a real absence. The detection code clearly reads `args.pg`, so the flag exists somewhere.
- No repo-wide grep for the exact suffix `(no PgApi implementation)` — needed before standardizing, to confirm no external consumers/doc references it.
- No grep for `not supported with --pg` inside documentation/`*.md` files — the same substring might also appear in user-facing docs, which would strengthen the argument that only that substring is the contract.

## Bottom line

`"not supported with --pg"` (the substring) is the stable, test-pinned user-facing contract; the surrounding full message is not, and the codebase already ships three variants of it. `_require_sqlite` is the correct standardizer: migrating the six inline checks to `_require_sqlite(args, "<command>")` preserves every tested behavior, unifies the message, and only drops the inconsistent `(no PgApi implementation)` suffix. The single pre-migration step is a repo-wide search for that suffix (and for the full message text in docs) to confirm no consumer relies on it.

## Topics to Explore

- [function] `reasons/cli.py:_require_sqlite` — Read the full body (lines 1399+) to confirm the exit code and any logging/cleanup before `sys.exit(1)`; observations only show the `def` and the `print`.
- [file] `reasons/cli.py` — Walk lines 150–330 to confirm the six hand-rolled checks are structurally identical to `_require_sqlite`'s predicate, and check for any other variants (e.g., in subparsers, decorators, or `set_defaults`).
- [general] `error-message-contract-audit` — Grep the whole repo (docs, README, `tests/`) for `(no PgApi implementation)` and `not supported with --pg` to establish which strings external users/tools might depend on before renaming or dropping the parenthetical.
- [file] `tests/test_pg_dispatch.py` — The `TestRequireSqlite` class (around lines 80–100) is the only direct coverage of the helper; check whether it asserts on stderr content or just `SystemExit`, since that determines the minimum contract you must preserve.
- [general] `pg-unsupported-command-inventory` — Build the full list of commands that currently reject `--pg` (helper callers + six inline) and cross-check against the CLI parser to make sure no unsupported command silently falls through to the SQLite path when `REASONS_PG_CONNINFO` is set.

## Beliefs

- `require-sqlite-message-contains-contract-substring` — `_require_sqlite` emits `Error: <command> is not supported with --pg`, which contains the only substring asserted by tests (`"not supported with --pg"` at `tests/test_check_quotes.py:518` and `tests/test_embeddings.py:708`).
- `not-supported-message-is-not-fully-standardized` — Six commands (`mark-duplicate`, `mark-superseded`, `defeat-justification`, `defeat-with-scope`, `migrate-defeaters`, `classify-defeaters`) print their own variants inline, four of which append `(no PgApi implementation)`, so the full message text is not currently uniform.
- `require-sqlite-detects-pg-via-args-or-env` — Both the helper and the six inline checks gate on `getattr(args, "pg", None) or os.environ.get("REASONS_PG_CONNINFO")`, so replacing the inline checks with the helper preserves detection semantics.
- `require-sqlite-exits-with-systemexit` — `TestRequireSqlite.test_pg_set_exits` and `test_env_pg_exits` (`tests/test_pg_dispatch.py:88–99`) prove `_require_sqlite` raises `SystemExit` when `--pg` or the env var is set, matching the `sys.exit(1)` used by the inline checks.
- `not-supported-tests-ignore-suffix` — The two test assertions use substring matching only, so dropping `(no PgApi implementation)` would not break any test visible in the observations.
