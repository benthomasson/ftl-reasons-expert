---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Several handlers (`mark-duplicate`, `defeat-*`, `migrate-defeaters`, `classify-defeaters`) still inline the same check instead of calling `_require_sqlite`; a cleanup opportunity if these should ever be unified.

## Explanation

`_require_sqlite` is defined once at `reasons/cli.py:1319` and is used as the standard SQLite-backend gate across many command paths. Observed production call sites include `check-integrity` at `reasons/cli.py:1173`, `backfill-hashes` at `reasons/cli.py:1201`, `pin-sources` at `reasons/cli.py:1208`, `pin-update` at `reasons/cli.py:1236`, `pin-lines` at `reasons/cli.py:1253`, `ask` at `reasons/cli.py:1372`, `deduplicate` at `reasons/cli.py:1448`, `derive` at `reasons/cli.py:1681`, and `accept` at `reasons/cli.py:1788`. The helper is also imported and exercised in `tests/test_pg_dispatch.py:15`, with calls for `hash-sources` at `tests/test_pg_dispatch.py:88`, `93`, and `99`.

The commands called out in the observation are registered and dispatched in `reasons/cli.py`, but they do **not** appear in the observed `_require_sqlite` usage list:

| Command | Parser registration | Command map | Observed PG-specific branch |
|---|---:|---:|---:|
| `mark-duplicate` | `reasons/cli.py:3263` | `reasons/cli.py:4103` | `reasons/cli.py:157` |
| `defeat-justification` | `reasons/cli.py:3273` | `reasons/cli.py:4105` | `reasons/cli.py:201` |
| `defeat-with-scope` | `reasons/cli.py:3287` | `reasons/cli.py:4106` | `reasons/cli.py:232` |
| `migrate-defeaters` | `reasons/cli.py:3302` | `reasons/cli.py:4107` | `reasons/cli.py:287` |
| `classify-defeaters` | `reasons/cli.py:3307` | `reasons/cli.py:4108` | `reasons/cli.py:324` |

Those observed branches print command-specific `--pg` unsupported errors, for example:

- `reasons/cli.py:157`: `mark-duplicate` is not supported with `--pg`
- `reasons/cli.py:201`: `defeat-justification` is not supported with `--pg`
- `reasons/cli.py:232`: `defeat-with-scope` is not supported with `--pg`
- `reasons/cli.py:287`: `migrate-defeaters` is not supported with `--pg`
- `reasons/cli.py:324`: `classify-defeaters` is not supported with `--pg`

So the cleanup opportunity is real at the command-validation level: these commands have dedicated inline PG checks instead of going through `_require_sqlite`. If their behavior should be “this command requires SQLite,” they could be unified by calling `_require_sqlite(args, "<command-name>")` in the same way as the existing `check-integrity`, `pin-sources`, `deduplicate`, etc. call sites.

However, the observations are not sufficient to prove the inline checks are byte-for-byte equivalent to `_require_sqlite`. The body of `_require_sqlite` is not shown, and the handler implementations for `cmd_mark_duplicate`, `cmd_defeat_justification`, `cmd_defeat_with_scope`, `cmd_migrate_defeaters`, and `cmd_classify_defeaters` are not shown either. The observed evidence only confirms that those commands have separate PG-unsupported branches and are absent from the `_require_sqlite` call-site list. Before unifying, verify whether `_require_sqlite` produces the same error text and exit behavior, and whether the inline checks are intentionally different because these commands have “no PgApi implementation” rather than merely requiring SQLite.

## Topics to Explore

- [function] `reasons/cli.py:_require_sqlite` — Inspect the helper body to confirm its backend check, error message, and exit behavior before replacing the inline checks.
- [function] `reasons/cli.py:cmd_mark_duplicate` — Verify whether the inline PG check lives in the handler itself or in a shared dispatch/validation path.
- [file] `reasons/cli.py` — Review lines around `140-330` and `3260-3310` to map the PG validation flow against parser registration.
- [file] `tests/test_pg_dispatch.py` — See how `_require_sqlite` behavior is asserted, especially around `hash-sources` at lines `88`, `93`, and `99`.
- [general] `pg-unsupported-command-policy` — Determine whether “not supported with --pg” is a stable user-facing contract or a message that can be standardized through `_require_sqlite`.

## Beliefs

- `require-sqlite-is-defined-once` — `_require_sqlite` has a single definition at `reasons/cli.py:1319`.
- `require-sqlite-is-used-across-many-command-paths` — `_require_sqlite` is called by commands including `check-integrity`, `backfill-hashes`, `pin-sources`, `ask`, `deduplicate`, `derive`, and `accept`.
- `mark-duplicate-lacks-require-sqlite-call` — `mark-duplicate` does not appear in the observed `_require_sqlite` usage list and instead has a PG-specific branch at `reasons/cli.py:157`.
- `defeat-commands-have-dedicated-pg-errors` — `defeat-justification` and `defeat-with-scope` have dedicated PG-unsupported messages at `reasons/cli.py:201` and `reasons/cli.py:232`.
- `migrate-and-classify-defeaters-have-dedicated-pg-errors` — `migrate-defeaters` and `classify-defeaters` have dedicated PG-unsupported messages at `reasons/cli.py:287` and `reasons/cli.py:324`.
