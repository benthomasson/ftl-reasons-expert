---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Grep the whole repo (docs, README, `tests/`) for `(no PgApi implementation)` and `not supported with --pg` to establish which strings external users/tools might depend on before renaming or dropping the parenthetical.

# Grep Results: `(no PgApi implementation)` and `not supported with --pg`

## Why this grep matters

Before renaming or dropping the `(no PgApi implementation)` parenthetical from CLI error messages, we need to know who depends on those strings. Stderr text is a de facto interface — test suites, CI wrappers, and user scripts may match on it. The grep distinguishes two classes of dependency:

- **Hard dependency**: test assertions that will fail on rename (breaks CI, visible immediately).
- **Soft dependency**: strings emitted to users but never asserted or documented (breaks nothing in-repo, risk is external and unmeasurable from the repo alone).

## What the greps found

### Production code: everything lives in `reasons/cli.py`

All 7 production occurrences of `not supported with --pg` are in `reasons/cli.py`:

| Line | Command | Parenthetical? |
|------|---------|----------------|
| 157 | `mark-duplicate` | ✅ yes |
| 179 | `mark-superseded` | ✅ yes |
| 201 | `defeat-justification` | ✅ yes |
| 232 | `defeat-with-scope` | ❌ no |
| 287 | `migrate-defeaters` | ✅ yes |
| 324 | `classify-defeaters` | ❌ no |
| 1402 | generic: `f"Error: {command_name} is not supported with --pg"` | ❌ no |

Two structural observations:

1. **The parenthetical is already inconsistent.** Only 4 of 7 messages carry it. `defeat-with-scope` (line 232) and `classify-defeaters` (line 324) presumably lack `PgApi` methods too, but don't say so. The parenthetical is commentary, not a load-bearing marker.
2. **The parenthetical leaks an internal class name.** It references `PgApi`, the class defined in `reasons/pg.py` (line ~85 of the 3,738-line module). If that class is ever renamed, the message goes stale. Dropping the parenthetical decouples user-facing stderr from an implementation detail — and note that `PgApi` is importable via two paths (`reasons.pg` and the `reasons_lib/pg.py` shim), so the internal name has more surface area than it appears.

### Docs and README: zero matches

Both doc-scoped greps returned zero matches. No documentation promises these exact strings — there is no documented contract to preserve.

### Tests: the substring is asserted; the parenthetical is not

Exactly two test sites pin the message:

- `tests/test_check_quotes.py:518` — `assert "not supported with --pg" in err`
- `tests/test_embeddings.py:708` — `assert "not supported with --pg" in err`

**No test asserts `(no PgApi implementation)` — not once.** From a test-breakage standpoint, dropping the parenthetical is free.

### Likely inference: the tested messages are the parenthetical-free ones

The generic message at `reasons/cli.py:1402` parameterizes on `command_name`, which matches the signature of `_require_sqlite(args, "hash-sources")` seen in `TestRequireSqlite` (`tests/test_pg_dispatch.py`) — that helper raises `SystemExit` when `--pg` or `REASONS_PG_CONNINFO` is set. If the two test assertions (`test_check_quotes.py:518`, `test_embeddings.py:708`) exercise commands routed through `_require_sqlite`, then **the only tested form of the message is the parenthetical-free generic one**, and the four parenthetical sites (lines 157–287) have no test coverage at all. This is an inference — see insufficiencies below.

## Verdict on the rename/drop

- **Keep verbatim**: `not supported with --pg` — this is the substring both tests assert, and it's the only stable, consistent token across all 7 sites.
- **Safe to drop**: `(no PgApi implementation)` — zero test references, zero doc references, already absent from 3 of 7 sibling messages.
- **Residual risk**: external tools parsing stderr for the full sentence. Since docs never mention these strings, such tooling is undocumented; the conservative play is a changelog note or a one-release deprecation, but nothing in-repo blocks the change.

## What the observations don't establish

1. **The `--pg` grep is broken.** `grep_dash_pg_flag_usage_in_python` returned 0 matches — almost certainly because `--pg` was parsed as a grep option, not a pattern (correct invocation: `grep -rn -- '--pg'` or `grep -rn -e '--pg'`). We lack the full inventory of `--pg` flag definitions, though `tests/test_pg_dispatch.py` confirms the machinery (`args.pg`, `REASONS_PG_CONNINFO`, `REASONS_PROJECT_ID`).
2. **The "docs" grep scope is unstated.** Zero matches were returned, but which paths were searched? If `README.md` wasn't included, its status is unverified. A definitive check needs an explicit `grep -rn -- "not supported with --pg" README* docs/`.
3. **`tests/test_pg_dispatch.py` is only partially read** (300 of 573 lines). The unseen tail could contain assertions on these error strings.
4. **No context around the print sites.** We haven't read `reasons/cli.py` around lines 157–324 or 1402, so we can't confirm which functions contain them or whether line 1402 is indeed inside `_require_sqlite`.
5. **No variant greps.** Broader patterns ("PgApi", "not supported", "PostgreSQL") weren't checked, so tools matching on looser patterns wouldn't be caught by this inventory.

---

## Topics to Explore

- [function] `reasons/cli.py:_require_sqlite` — The sqlite-only guard that likely contains line 1402's parameterized message; confirming it would prove the tested assertions exercise the parenthetical-free form
- [function] `reasons/cli.py:_backend_kwargs` — Resolves SQLite-vs-Pg backend selection from CLI args and the `REASONS_PG_CONNINFO`/`REASONS_PROJECT_ID` env vars; the upstream gate that decides whether any "not supported with --pg" path triggers
- [file] `tests/test_pg_dispatch.py` — Only 300 of 573 lines were read; the remainder may contain additional stderr-string assertions that constrain the rename
- [file] `reasons/pg.py` — The 3,738-line `PgApi` class; diff its method surface against the full CLI command set to confirm which commands are genuinely unimplemented vs. guarded for other reasons
- [general] `pg-feature-parity` — The root cause of these messages: the mapping between CLI commands and `PgApi` methods, and the policy for handling commands that fall through `_pg_dispatch`

## Beliefs

- `not-supported-with-pg-contained-in-cli-only` — All 7 production occurrences of "not supported with --pg" live in `reasons/cli.py` (lines 157, 179, 201, 232, 287, 324, 1402); the doc-scoped greps returned zero matches.
- `parenthetical-lacks-test-references` — No test asserts "(no PgApi implementation)"; `tests/test_check_quotes.py:518` and `tests/test_embeddings.py:708` match only the substring "not supported with --pg".
- `parenthetical-omitted-by-three-sites` — `reasons/cli.py` lines 232 (`defeat-with-scope`), 324 (`classify-defeaters`), and 1402 (generic `{command_name}`) emit "not supported with --pg" without the parenthetical, so the parenthetical is not a consistent marker across sibling messages.
- `four-commands-lack-pgapi-implementations` — `mark-duplicate`, `mark-superseded`, `defeat-justification`, and `migrate-defeaters` are the four commands whose error messages explicitly cite a missing `PgApi` implementation.
- `reasons-lib-pg-re-exports-reasons-pg` — `reasons_lib/pg.py` is a backwards-compatibility shim (`from reasons.pg import *`), so the `PgApi` class referenced by the parenthetical is importable via two module paths.
