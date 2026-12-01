---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Audit which commands support PG (via `_backend_kwargs`) versus which are hard-blocked by the duplicated `args.pg` guard; this is the invariant a new subcommand must preserve.

# Auditing PG Support in `reasons/cli.py`

## TL;DR

`reasons/cli.py` implements two mutually exclusive ways a subcommand can deal with the Postgres backend. Every `cmd_*` function is in one of three buckets:

1. **Dual-backend** — the command threads `**_backend_kwargs(args)` into the underlying `reasons.api.*` call, so `reasons.api` can dispatch to either SQLite or `PgApi`.
2. **Hard-blocked with an inline guard** — the command starts with `if getattr(args, "pg", None) or os.environ.get("REASONS_PG_CONNINFO"): print("Error: <cmd> is not supported with --pg ..."); sys.exit(1)` before doing any work.
3. **Hard-blocked with `_require_sqlite`** — the newer, centralized version of the same guard (`_require_sqlite(args, "<cmd>")`).

Plus one latent **hybrid bug** in `cmd_supersede` where the `--text` branch silently falls back to SQLite even when `--pg` is passed.

The invariant a new subcommand must preserve: **it must pick exactly one bucket and apply it at the top of the function — never mix partial PG support into a single command path.** The `cmd_supersede` `--text` case is the counterexample that violates this invariant today.

---

## 1. The two mechanisms, side by side

### `_backend_kwargs` (defined at `reasons/cli.py:1305`)

The single source of truth for "which backend should this call use?" From `tests/test_pg_dispatch.py::TestBackendKwargs`:

| `args.pg` | `REASONS_PG_CONNINFO` | Returns |
|---|---|---|
| None | unset | `{"db_path": args.db}` |
| set | — | `{"pg_conninfo": <pg>, "domain_id": args.domain_id}` |
| None | set | `{"pg_conninfo": <env>, "domain_id": REASONS_PROJECT_ID}` |
| set, no `domain_id` | unset | `sys.exit(1)` |

The returned dict is splatted into `api.*` calls (`reasons/cli.py:23, 62, 81, 98, 141, 361, 419, 432, 437, 472, 517, 534, 607, 616, 627, 646, 657, 691, 707, 738, 752, 762, 785, 801, 814, 829, 847, 866, 873, 882`, and ~45 more after line 882). `reasons.api` then routes through `_pg_dispatch` (imported in `tests/test_pg_dispatch.py:10`) when `pg_conninfo` is present.

> Note: the definition at `reasons/cli.py:1305` appears *after* the first ~1300 lines of commands. That's fine because command bodies are resolved at call time, but it means `_backend_kwargs`'s contract must be inferred from the tests — the definition body itself isn't in the 1–1200-line snippet provided.

### The duplicated `args.pg` guard (the one to worry about)

Six commands start with the exact same three lines, only varying the subcommand name:

```python
if getattr(args, "pg", None) or os.environ.get("REASONS_PG_CONNINFO"):
    print("Error: mark-duplicate is not supported with --pg (no PgApi implementation)", file=sys.stderr)
    sys.exit(1)
```

Because of `os.environ.get("REASONS_PG_CONNINFO")`, the guard blocks even if the user did **not** pass `--pg` — it mirrors `_backend_kwargs`'s env-var fallback. That symmetry is deliberate and must be preserved.

### `_require_sqlite(args, name)` — the centralized form

Two commands use the helper instead:

```python
_require_sqlite(args, "check-integrity")
```

`tests/test_pg_dispatch.py::TestRequireSqlite` proves the helper: passes when `args.pg is None` and env is unset, exits when `args.pg` is truthy, exits when `REASONS_PG_CONNINFO` is set. This is the pattern a *new* SQLite-only subcommand should adopt instead of retyping the inline guard.

---

## 2. The audit table

### Category A — PG-capable (call `**_backend_kwargs(args)`)

| Command | Function | First `_backend_kwargs` line |
|---|---|---|
| `init` | `cmd_init` | 23 |
| `add` | `cmd_add` | 62 |
| `add-justification` | `cmd_add_justification` | 81 |
| `remove-justification` | `cmd_remove_justification` | 98 |
| `retract` | `cmd_retract` | 141 |
| `assert` | `cmd_assert` | 361 |
| `what-if` | `cmd_what_if` | 419/432/437 |
| `status` | `cmd_status` | 472 |
| `stats` | `cmd_stats` | 517 |
| `show` | `cmd_show` | 534 |
| `tag` | `cmd_tag` | 607 |
| `untag` | `cmd_untag` | 616 |
| `tags` | `cmd_tags` | 627 |
| `add-source` | `cmd_add_source` | 646 |
| `explain` | `cmd_explain` | 657 |
| `convert-to-premise` | `cmd_convert_to_premise` | 691 |
| `summarize` | `cmd_summarize` | 707 |
| `set-metadata` | `cmd_set_metadata` | 738 |
| `get-metadata` | `cmd_get_metadata` | 752/762 |
| `challenge` | `cmd_challenge` | 785 |
| `defend` | `cmd_defend` | 801 |
| `nogood` | `cmd_nogood` | 814 |
| `trace-access-tags` | `cmd_trace_access_tags` | 829 |
| `trace` | `cmd_trace` | 847/866 |
| `propagate` | `cmd_propagate` | 873 |
| `log` | `cmd_log` | 882 |
| `add-repo` / `repos` | `cmd_add_repo` / `cmd_repos` | after 882 |
| `import-agent` / `sync-agent` | `cmd_import_agent` / `cmd_sync_agent` | after 882 |
| `import-beliefs` / `import-json` | `cmd_import_beliefs` / `cmd_import_json` | after 882 |
| `import-hf` / `pull` | `cmd_import_hf` / `cmd_pull` | after 882 |
| `publish` | `cmd_publish` | after 882 |
| `import-api` / `export-api` | `cmd_import_api` / `cmd_export_api` | after 882 |
| `export` / `export-markdown` / `export-card` | `cmd_export` / `cmd_export_markdown` / `cmd_export_card` | after 882 |
| `hash-sources` / `check-stale` | `cmd_hash_sources` / `cmd_check_stale` | after 882 |
| `supersede` (new_id branch only) | `cmd_supersede` | after 882 (see Category D) |

These are the commands whose PG path is validated by `tests/test_pg_dispatch.py` (`export_markdown`, `import_json`, `import_beliefs`, `import_agent`, `sync_agent`, `hash_sources`, `check_stale`, `lookup`, `add_repo`, `list_repos`, `list_negative`).

### Category B — Hard-blocked via inline duplicated guard (6 commands)

All located between roughly lines 148–320 of `reasons/cli.py` (they sit between `cmd_retract` at 141 and `cmd_assert` at 361):

| Command | Function | Error message |
|---|---|---|
| `mark-duplicate` | `cmd_mark_duplicate` | `"... is not supported with --pg (no PgApi implementation)"` |
| `mark-superseded` | `cmd_mark_superseded` | same parenthetical form |
| `defeat-justification` | `cmd_defeat_justification` | same parenthetical form |
| `defeat-with-scope` | `cmd_defeat_with_scope` | `"... is not supported with --pg"` (**no parenthetical**) |
| `migrate-defeaters` | `cmd_migrate_defeaters` | parenthetical form |
| `classify-defeaters` | `cmd_classify_defeaters` | **no parenthetical** |

All six then go on to call `api.*(..., db_path=args.db)` — they never take `pg_conninfo`. The guard is placed as the first statement of the command in every case, so the PG rejection takes precedence over file-not-found or schema checks.

### Category C — Hard-blocked via `_require_sqlite` (2 commands)

| Command | Function | Guard |
|---|---|---|
| `check-integrity` | `cmd_check_integrity` | `_require_sqlite(args, "check-integrity")` |
| `backfill-hashes` | `cmd_backfill_hashes` | `_require_sqlite(args, "backfill-hashes")` |

Both are at the tail of the 1–1200-line snippet; `check-integrity`'s body follows the guard with `api.check_integrity(db_path=args.db)` (no `pg_conninfo`). This is the pattern the codebase is migrating toward.

### Category D — Hybrid / invariant violation (1 command)

`cmd_supersede` (just above `cmd_set_metadata`) branches on presence of `--text`:

```python
if text:
    result = api.supersede_with_text(
        args.old_id, text, new_id=custom_id, db_path=args.db, transitive=transitive,
    )
else:
    result = api.supersede(args.old_id, new_id, transitive=transitive,
                           **_backend_kwargs(args))
```

- `reasons supersede OLD NEW` → **PG-capable** ✅
- `reasons supersede OLD --text "..."` → **silently SQLite-only**, no `args.pg` check ❌

This is the only command where the backend decision is made *per-branch*. It is the concrete precedent for the "duplicated guard" problem — a future author copying this shape will reproduce the same silent fallback.

---

## 3. The invariant a new subcommand must preserve

For any new `cmd_<name>`:

1. **Pick exactly one bucket at the top of the function.** Either `**_backend_kwargs(args)` is threaded through the whole call path, or `_require_sqlite(args, "<name>")` / the inline `getattr(args, "pg", None) or os.environ.get("REASONS_PG_CONNINFO")` guard exits before any side effect.
2. **If PG-capable, the callee must actually dispatch.** The relevant `api.*` function needs a `pg_conninfo` branch that calls `_pg_dispatch` → `PgApi`. A CLI that passes `_backend_kwargs` to an `api.*` that ignores `pg_conninfo` is a silent SQLite bug in disguise.
3. **If SQLite-only, the guard must check both `args.pg` and the `REASONS_PG_CONNINFO` env var** — matching `_backend_kwargs`'s fallback, so `reasons <cmd>` with the env var set is still blocked.
4. **Prefer `_require_sqlite` over the inline guard.** The inline pattern is duplicated in six places and already has message drift (two variants: with and without `(no PgApi implementation)`).
5. **Multi-branch commands are the danger zone.** Any `if <flag>: ... else: ...` must audit *every* branch — `cmd_supersede` shows how a "dual-backend" command can ship a silent SQLite branch.

A quick self-audit for a new command:

```python
# If dual-backend:
result = api.some_op(..., **_backend_kwargs(args))
# and reasons.api.some_op must call _pg_dispatch when pg_conninfo is present

# If SQLite-only:
_require_sqlite(args, "my-new-cmd")   # first line, before any I/O
result = api.some_op(..., db_path=args.db)
```

---

## 4. Observation-reliability caveats

The raw observations contain two grep results that **contradict** the source read and should not be trusted:

- `grep_args_pg_guards` searched for `args\.pg` and returned **0 matches**. The actual guard is `getattr(args, "pg", None)`, which does not match the literal `args.pg` regex. The six guards clearly exist in the `read_cli_command_definitions` output (lines around 148–320).
- `grep_pg_references_in_cli` searched for `pg` and returned **0 matches**, which is impossible given `_backend_kwargs` (line 1305) and the ~30 `_backend_kwargs(args)` call sites, plus `REASONS_PG_CONNINFO` literals. This looks like a tool-scope or case-folding failure and should be re-run.

The `find_backend_kwargs_definition` and `read_*` results are trustworthy; the two `grep_*` results are not. Any conclusion about "duplicated guards" should be drawn from the `read_cli_command_definitions` content, not from the empty greps. Also note `grep_backend_kwargs_usages` reports `total_count: 75` but only 30 matches are printed — the usage list is truncated, so the audit above undercounts call sites after line 882.

---

## Topics to Explore

- [function] `reasons/cli.py:_backend_kwargs` — The definition body (line 1305) is outside the provided 1–1200-line slice; read it to confirm the exact return-dict keys (`pg_conninfo`, `domain_id` vs `db_path`) and the missing-`domain_id` exit path exercised by `TestBackendKwargs::test_pg_missing_domain_id_exits`.
- [function] `reasons/cli.py:_require_sqlite` — Centralized guard; confirm it is the intended replacement for the six inline `getattr(args, "pg", None) or os.environ.get(...)` blocks and whether the inline duplicates should be folded into it.
- [function] `reasons/cli.py:cmd_supersede` — The hybrid invariant violation; trace `api.supersede_with_text` to see whether adding a `pg_conninfo` branch is feasible or whether it should be hard-blocked via `_require_sqlite`.
- [file] `reasons/api.py` — Contains `_pg_dispatch` (imported by `tests/test_pg_dispatch.py:10`); verify the "dual-backend" contract that a CLI passing `_backend_kwargs` actually reaches `PgApi.<method>`.
- [general] `pg-cli-guard-migration` — Track the drift from six inline `args.pg` guards toward `_require_sqlite`; a new subcommand should default to `_require_sqlite` unless it needs PG, in which case it must add a `_pg_dispatch` branch downstream.

---

## Beliefs

- `cli-commands-either-use-backend-kwargs-or-guard-pg` — Every `cmd_*` in `reasons/cli.py` either splats `**_backend_kwargs(args)` into its `api.*` call (Category A) or hard-blocks on PG before doing any work (Categories B/C); there is no fourth mode.
- `backend-kwargs-produces-pg-conninfo-and-domain-id` — `_backend_kwargs` returns `{"db_path": args.db}` for SQLite and `{"pg_conninfo": ..., "domain_id": ...}` for PG, with `REASONS_PG_CONNINFO` / `REASONS_PROJECT_ID` env vars filling in when the CLI flag is absent.
- `pg-guard-checks-both-flag-and-env` — The hard-block guard rejects when `getattr(args, "pg", None)` is truthy **or** `os.environ.get("REASONS_PG_CONNINFO")` is set, so env-configured PG blocks SQLite-only commands even without `--pg`.
- `require-sqlite-centralizes-the-duplicated-pg-guard` — `_require_sqlite(args, name)` is the single helper used by `check-integrity` and `backfill-hashes`; it exits on PG and is the intended replacement for the six inline `args.pg` guard duplicates.
- `supersede-text-bypasses-backend-selection` — `cmd_supersede`'s `--text` branch passes `db_path=args.db` without checking `args.pg` or `REASONS_PG_CONNINFO`, silently routing PG users to SQLite and violating the one-bucket invariant.
