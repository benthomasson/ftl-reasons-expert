---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: No tests assert `--domain-id` vs `--project-id` or `REASONS_DOMAIN_ID` vs `REASONS_PROJECT_ID` ordering; consider adding one.

## Explanation

The observation is about a **silent test-coverage gap in the PostgreSQL domain-ID resolution chain** in `reasons/cli.py`.

### What the production code does

The CLI supports two canonical/deprecated flag pairs and two canonical/deprecated env-var pairs:

| Source | Location |
|---|---|
| `--domain-id` (canonical flag) | `reasons/cli.py:3208-3209` |
| `--project-id` (deprecated flag) | `reasons/cli.py:3210-3211` — help text says `"(deprecated alias for --domain-id)"` |
| `REASONS_DOMAIN_ID` (canonical env) | `reasons/cli.py:1309` |
| `REASONS_PROJECT_ID` (deprecated env) | `reasons/cli.py:1310` |

The four sources are collapsed by a short-circuit `or` chain, spread across `reasons/cli.py:1307-1310`:

```python
... = (
    getattr(args, "domain_id", None)        # line 1307 (inferred)
    or getattr(args, "project_id", None)    # line 1308
    or os.environ.get("REASONS_DOMAIN_ID")  # line 1309
    or os.environ.get("REASONS_PROJECT_ID") # line 1310
)
if not ...:
    print("Error: --domain-id is required with --pg", file=sys.stderr)  # line 1313
```

Because Python's `or` evaluates left-to-right, the **de facto precedence is**:

```
--domain-id  >  --project-id  >  REASONS_DOMAIN_ID  >  REASONS_PROJECT_ID
```

The winning value is passed as the second argument to `PgApi(conninfo, domain_id)` (`reasons/pg.py:104`, `.112`), and `domain_id` is a partition key on every table (`reasons/pg.py:25, 38, 44, 58, 74`). So getting the precedence wrong is a **data-correctness bug**, not a cosmetic one — operations would land in a different domain's rowset. A wrong resolution is also exactly the kind of change a refactor "obvious enough to skip tests for" would introduce.

### What the tests actually cover

The repo-wide search for `REASONS_DOMAIN_ID|REASONS_PROJECT_ID|domain-id|project-id` returns only **four non-metadata hits in tests — all `REASONS_PROJECT_ID`** in `tests/test_pg_dispatch.py`:

- Lines 44 and 60 scrub the environment while *preserving* `REASONS_PG_CONNINFO` and `REASONS_PROJECT_ID`.
- Lines 68 and 76 set `REASONS_PROJECT_ID: "env-proj"` and let the CLI fall through to it.

Consequences:

1. **No test ever sets `REASONS_DOMAIN_ID`.** The canonical env var is exercised only implicitly by the fall-through path when nothing else is set.
2. **No test ever passes `--domain-id` or `--project-id` as flags.** Flags are never tested on the PG path.
3. **No test sets competing values.** So if someone reorders the `or` chain — e.g., moves `args.project_id` above `args.domain_id`, or hoists the env lookups above the flags — every existing test still passes.
4. **The edge case at line 1313 (`Error: --domain-id is required with --pg`)** — resolution yielding nothing — is also untested.

The subtle case worth pinning specifically: because `args.project_id` is evaluated (line 1308) **before** both env vars (1309-1310), the *deprecated* flag beats the *canonical* env var. `--project-id=B` with `REASONS_DOMAIN_ID=A` in the shell resolves to `B`. That may or may not be intended, but nothing in the suite says which way is right.

### What a pinning test should assert

A single parameterized test in `tests/test_pg_dispatch.py` covering each pairwise conflict would lock in the contract:

1. `--domain-id=A --project-id=B` → uses `A`.
2. `REASONS_DOMAIN_ID=A REASONS_PROJECT_ID=B` (no flags) → uses `A`.
3. `--project-id=B` + `REASONS_DOMAIN_ID=A` (no `--domain-id`) → uses `B` (current behavior; the deprecated flag wins over the canonical env).
4. None of the four → exit 1 with the `Error: --domain-id is required with --pg` message (`reasons/cli.py:1313`).

### What I can't verify from the observations

The snippet shows only lines 1308-1313 of the resolution block. The `))` trailing line 1310 implies the assignment starts one or two lines above, but the **exact opening (`getattr(args, "domain_id", ...)`)** and whether there is any pre- or post-`setattr` normalization (e.g., rewriting `args.project_id` into `args.domain_id` earlier) are not visible. If such normalization exists earlier in the function, the effective precedence could differ from the straightforward `or` reading. That function — most likely `_backend_kwargs(args)` given every command calls `**_backend_kwargs(args)` (see `reasons/cli.py:cmd_init`, `.cmd_add`, `.cmd_status`, etc.) — should be read in full before writing the test.

The relevant branch appears to be `fix-rename-project-id-to-domain-id` (`.git/packed-refs:31`, `.git/FETCH_HEAD:31`), so its diff likely documents the intended ordering.

## Topics to Explore

- [function] `reasons/cli.py:_backend_kwargs` — Contains the four-source `or` chain at lines 1307-1310; read the full body to confirm the opening expression and any `setattr` normalization before writing the test.
- [file] `tests/test_pg_dispatch.py` — The only test file touching the env/flag dispatch; the four `REASONS_PROJECT_ID` hits at lines 44, 60, 68, 76 show exactly what is and isn't covered.
- [file] `reasons/pg.py` — Shows that `domain_id` is a partition key on every table (lines 25, 38, 44, 58, 74, 79-83), which is why precedence is a data-correctness concern.
- [diff] `origin/fix-rename-project-id-to-domain-id` — The branch referenced in `.git/packed-refs`/`.git/FETCH_HEAD`; its diff should reveal the intended rename and whether ordering tests were planned.
- [general] `env-var-precedence-convention` — How the repo treats legacy vs. canonical flag/env aliases elsewhere (e.g., `REASONS_PG_CONNINFO` handling in `reasons/cli.py:cmd_mark_duplicate` at ~176).

## Beliefs

- `domain-id-precedence-is-domain-flag-then-project-flag-then-env-domain-then-env-project` — `reasons/cli.py:1307-1310` resolves the PG domain ID from `--domain-id`, then `--project-id`, then `REASONS_DOMAIN_ID`, then `REASONS_PROJECT_ID` via a short-circuit `or` chain.
- `reasons-project-id-is-deprecated-alias-of-domain-id` — `reasons/cli.py:3210-3211` registers `--project-id` with help text `"(deprecated alias for --domain-id)"`, and the same alias exists for the env vars at lines 1309-1310.
- `pg-tables-partition-by-domain-id` — Every table in `reasons/pg.py` includes `domain_id` in its primary key or filter (lines 25, 38, 44, 58, 74), so a wrong resolution routes operations to a different domain.
- `tests-cover-reasons-project-id-but-not-ordering` — The only test-file references to env/flag names are four `REASONS_PROJECT_ID` uses in `tests/test_pg_dispatch.py`; no test sets `REASONS_DOMAIN_ID`, `--domain-id`, or `--project-id`, or sets two sources simultaneously.
- `pg-domain-id-missing-causes-exit-1` — When the resolution chain yields no value, `reasons/cli.py:1313` prints `Error: --domain-id is required with --pg` to stderr and exits non-zero.
