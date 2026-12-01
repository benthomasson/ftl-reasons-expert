---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Line 291 in reasons/cli.py

# `reasons/cli.py:291` — `dry_run = not args.apply`

This is a single boolean-assignment statement inside `cmd_migrate_defeaters`, but it encodes the safety contract for the whole command.

## 1. Purpose

Invert the `--apply` CLI flag into a `dry_run` boolean so that **the default behavior is non-destructive**. A user must explicitly pass `--apply` to mutate the database; otherwise the migration is simulated and printed as a preview. This is the classic “preview-by-default” pattern used throughout the CLI (see `cmd_classify_defeaters`, where the same `dry_run = not args.apply` line appears).

## 2. Contract

- **Preconditions:**
  - `args` is a parsed `argparse.Namespace` for the `migrate-defeaters` subparser.
  - `args.apply` exists and is a `bool`. This is **assumed**, not enforced — this line uses direct attribute access (`args.apply`) rather than the defensive `getattr(args, "apply", False)` idiom used elsewhere (e.g., line 261 for `defeater_id`, line 290 for `node_ids`).
  - The `--pg` guard above (lines 286–288) has already exited the process if a Postgres backend was requested, so at this point we are guaranteed to be on the SQLite path.
- **Postconditions:**
  - If `args.apply is True`, then `dry_run is False` → `api.migrate_retract_to_defeaters` will actually mutate the DB.
  - If `args.apply is False` (default), then `dry_run is True` → API receives a preview request; lines 297–299 additionally print “Dry run — no changes applied”.
- **Invariant:** `dry_run == (not args.apply)` for the remainder of the function. Nowhere between line 291 and the API call is `dry_run` reassigned.

## 3. Parameters

| Name | Type | Meaning | Edge cases |
|------|------|---------|------------|
| `args` | `argparse.Namespace` | Parsed CLI arguments for `migrate-defeaters` | Must contain `.apply`; if absent → `AttributeError` |
| `args.apply` | `bool` | Set to `True` only when `--apply` was present on the command line (`action="store_true"`) | Default `False`; never `None` unless the subparser spec changes |

The flag itself is declared in `main()`:

```python
p = sub.add_parser("migrate-defeaters", help="Convert string-based retract_reason to graph-native defeaters")
p.add_argument("node_ids", nargs="*", help="Specific nodes to migrate (default: all candidates)")
p.add_argument("--apply", action="store_true", help="Apply changes (default is dry-run)")
```

So `args.apply` is `True` iff the literal token `--apply` appears after `migrate-defeaters`.

## 4. Return Value

None — it’s a statement, not a function. Its “output” is the local variable `dry_run`, which is forwarded at line 294:

```python
result = api.migrate_retract_to_defeaters(
    node_ids=node_ids, dry_run=dry_run, db_path=args.db,
)
```

The downstream `result["migrated"]` list is then interpreted as *would-migrate* when `dry_run` is true (line 302 uses `'Would migrate' if dry_run else 'Migrated'`), so the truthiness of this variable drives every output string in the rest of the function.

## 5. Algorithm

1. `node_ids = getattr(args, "node_ids", None) or None` (line 290) — normalizes the `nargs="*"` empty list to `None` so the API interprets it as “all candidates”.
2. `dry_run = not args.apply` (line 291) — flip the boolean.
3. Call `api.migrate_retract_to_defeaters(...)` with `dry_run` and `node_ids`.
4. Format the result: if `dry_run`, print the banner and use “Would migrate” prefix; otherwise use “Migrated”.

That’s it — the statement itself has no branching or side effects beyond the assignment.

## 6. Side Effects

- **None directly.** The line itself is a pure expression.
- **Indirectly**, it controls whether side effects happen downstream: `dry_run=False` causes `api.migrate_retract_to_defeaters` to write to the SQLite DB, cascading truth-value changes and possibly defeating justifications.
- Because `dry_run` defaults to `True`, running `reasons migrate-defeaters` with no flags produces **zero writes**, even if `node_ids` were supplied.

## 7. Error Handling

- No `try`/`except` here. If `args` lacks `apply` (e.g., someone calls `cmd_migrate_defeaters` programmatically with a custom Namespace), an `AttributeError` propagates out of `main()` as an unhandled traceback.
- This is a **latent brittleness**: the sibling line 290 deliberately uses `getattr(args, "node_ids", None)`, so there is clearly precedent for tolerance — line 291 chooses strictness instead, betting that the subparser in `main()` is the only entry point. If that assumption is ever violated (tests, scripted invocation), expect breakage.
- The upstream `--pg` guard (lines 286–288) exits before this line can be reached on the Postgres path, so this code path is guaranteed SQLite.

## 8. Usage Patterns

Called only from `main()`’s dispatch:

```python
commands = { ..., "migrate-defeaters": cmd_migrate_defeaters, ... }
...
commands[args.command](args)
```

Typical invocations:

```
reasons migrate-defeaters                 # dry run, all candidates
reasons migrate-defeaters beliefs/foo     # dry run, specific nodes
reasons migrate-defeaters --apply         # real migration
reasons migrate-defeaters b1 b2 --apply   # real migration, targeted
```

**Caller obligations:** If you ever call `cmd_migrate_defeaters` directly (e.g., in tests), you must supply a `Namespace`/`SimpleNamespace` that has at least `.apply` and (for line 290) `.node_ids` and `.db`. The `--apply` flag is the *only* opt-in to mutation — forgetting it silently produces a preview, which is safe but not obviously “wrong” to a caller expecting changes.

## 9. Dependencies

- `argparse` — for the `Namespace` type shape.
- `os` / `sys` — used by the preceding PG guard (`sys.exit`, `os.environ`).
- `reasons.api.migrate_retract_to_defeaters` — the sole consumer of `dry_run`.
- Indirectly: `reasons/api.py` (SQLite backend) determines what `dry_run=True` means — typically a `SELECT`-only pass that returns the same result shape as the real run, differing only in whether `UPDATE` statements are issued.

## Topics to Explore

- [function] `reasons/cli.py:cmd_migrate_defeaters` — Full context including the `--pg` guard, node_id normalization at line 290, and the `Would migrate`/`Migrated` output switch driven by `dry_run`.
- [function] `reasons/api.py:migrate_retract_to_defeaters` — How `dry_run=True` is implemented (SELECT-only vs. a transaction that is rolled back) and what shape `result["migrated"]` takes.
- [general] `preview-by-default-pattern` — Compare `cmd_migrate_defeaters` with `cmd_classify_defeaters`; both use `dry_run = not args.apply`, but other commands like `cmd_retract` commit immediately — this is an inconsistency worth understanding.
- [general] `argparse-store-true-semantics` — Why `args.apply` is reliably present and reliably a bool when reached via `main()`, and why that guarantee does not exist for direct calls.
- [file] `reasons/cli.py` — The full set of subcommands and which of them use `--apply` vs. commit eagerly.

## Beliefs

- `apply-flag-defaults-to-dry-run` — For `migrate-defeaters`, omitting `--apply` sets `dry_run=True` and the command performs no DB writes.
- `dry-run-controls-migrate-output-text` — Line 302 uses the `dry_run` flag to choose between “Would migrate” and “Migrated” prefixes, so the boolean flows into user-visible output as well as API behavior.
- `cmd-migrate-defeaters-assumes-args-apply` — Line 291 accesses `args.apply` directly (no `getattr`), so any caller bypassing `main()`’s subparser must provide that attribute or hit `AttributeError`.
- `migrate-defeaters-is-sqlite-only` — The `--pg` / `REASONS_PG_CONNINFO` guard at lines 286–288 exits before line 291, so this command never runs against Postgres.
- `node-ids-empty-list-normalized-to-none` — Line 290’s `or None` converts the `nargs="*"` default `[]` to `None`, meaning “all candidates”, which is why `migrate-defeaters` with no positional args targets every migratable node in the preview.
