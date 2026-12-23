---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: No test file in the observations runs identical scenarios against `Network`+`Storage` and `PgApi`; extraction needs this to be safe

# No Parity Tests Between Backends — and Why That Blocks Safe Extraction

**The claim, in one sentence:** the codebase has two parallel implementations of the same belief-network semantics — the default `Network`+`Storage` path and the PostgreSQL-native `PgApi` (`reasons/pg.py:98`) — and nothing in the observed test corpus runs the *same scenario* through both and compares results. Since the repo is visibly mid-extraction (see the `reasons_lib/pg.py` shim), any code moved between or shared across these backends has no safety net proving both sides still behave identically.

## The two backends, as far as the observations reach

Only one backend is directly visible:

- **`PgApi`** is defined at `reasons/pg.py:98`, instantiated as a context manager (the dispatch tests mock `__enter__`/`__exit__` on it), and configured with `pg_conninfo` + `domain_id` — see `TestBackendKwargs::test_pg_with_domain_id` (`tests/test_pg_dispatch.py:48`).

The other backend is only visible *indirectly*, but its existence is unambiguous:

- `TestBackendKwargs::test_sqlite_default` (`tests/test_pg_dispatch.py:40`) shows the default configuration is `{"db_path": "reasons.db"}` — a file-backed store, i.e. `Storage`, with a `Network` reasoning layer behind the API functions.
- `TestRequireSqlite` (`tests/test_pg_dispatch.py:80–98`) shows some commands (`hash-sources`) are *sqlite-only* and exit when PG is configured.
- The patch target `reasons.api.export_network` (`tests/test_pg_dispatch.py`, `TestExportMarkdownPgPath`) confirms a Network concept lives in `reasons/api.py`.

So the API layer is dual-mode: each entry point either operates on `db_path` (Network+Storage) or dispatches to `PgApi` via `_pg_dispatch`. And `reasons_lib/pg.py` — a 3-line shim that only does `from reasons.pg import *` — proves a module reorganization/extraction is already in flight.

## What the observed tests actually cover

**`tests/conftest.py` — one fixture, one backend.** The only backend fixture is `pg_api` (`tests/conftest.py:47–69`): it builds a real `PgApi` with a unique `domain_id`, runs `init_db()`, and cleans up by deleting from the five `rms_*` tables (`conftest.py:65–67`). There is **no `network` or `storage` fixture anywhere in conftest** — so no test *can* request both backends in one run. The PG side is also gated: `pg_available`/`skip_no_pg` (`conftest.py:43–44`).

**`tests/test_pg.py` — a behavioral spec for one backend only.** 1,335 lines of real-behavior tests, all via the `pg_api` fixture, all carrying `pytestmark = [pytest.mark.pg, skip_no_pg]` (`tests/test_pg.py:8`). These tests encode the *shared domain semantics* — IN/OUT propagation, `sl`/`unless` justification gating, referential integrity (`KeyError` on phantom refs, `test_pg.py:64–66`), retraction cascades (`test_retract_cascade`, `test_pg.py:115–122`), access-tag inheritance. This reads like a spec that `Network` must also satisfy — but it is executed against exactly one implementation, and silently skips without `DATABASE_URL`.

**`tests/test_pg_dispatch.py` — plumbing tests, PgApi fully mocked.** Every reference to `PgApi` here is `patch("reasons.pg.PgApi")` wrapping a `MagicMock` (`tests/test_pg_dispatch.py:22`, `:31`), and even the markdown tests patch `reasons.api.export_network`. This file verifies *routing* — which method gets called with which kwargs — and is structurally incapable of detecting behavioral drift in either backend.

**The greps.** `PgApi`, `Network(`, and `from reasons` all return zero matches — but note these results can't be reconciled with the file contents shown (`test_pg_dispatch.py` literally contains both `PgApi` and `from reasons.api import ...`), so those greps were evidently scoped somewhere other than the files read. The file reads, not the greps, are the reliable evidence — and the reads show no parity suite.

## Why extraction needs identical-scenario tests

If you extract shared logic (justification evaluation, ref-integrity validation, cascade propagation) from one backend into a common module and rewire both:

1. **The `Network` side has zero observed coverage.** A regression there would be invisible — nothing in the observations even instantiates `Network(`.
2. **The PG side's coverage is env-gated.** Without `DATABASE_URL`, the entire 1,335-line `test_pg.py` suite skips, so CI gives false confidence.
3. **Accidental divergence gets locked in.** Behaviors like sorted access tags (`["aws", "billing"]`, `test_pg.py:52`) or the `changed`/`went_out`/`went_in` result-dict shape may or may not match Network's today — only a test that runs, say, the `test_retract_cascade` steps against *both* backends and asserts identical results can distinguish intentional from accidental differences before you unify them.

There's also a **fixture asymmetry**: a parity harness needs a Network/Storage counterpart to `pg_api` with equivalent isolation (unique `domain_id` + `rms_*` DELETE vs. a `tmp_path` DB file — conftest's repo-root guard at `conftest.py:12–17, 29–40` forbids writing into the checkout). None of this exists.

## What the observations can't confirm

The claim is safely scoped to "in the observations," but be aware of the gaps: `Network` and `Storage` themselves were never located or read; `reasons/api.py` and `reasons/cli.py` bodies are unseen; only the first 150 of 1,335 lines of `test_pg.py` and 200 of 573 lines of `test_pg_dispatch.py` were read; and there's no listing of the `tests/` directory — so a Network test file (e.g., a `test_api.py`) could exist unobserved. The grep results are mis-scoped and prove nothing either way. What *is* established: within everything read, the two backends are never exercised side-by-side.

## Topics to Explore

- [file] `reasons/api.py` — Contains `_pg_dispatch`, `export_network`, and the dual-mode entry points (`add_repo`, `lookup`, `check_stale`, ...); this is where the Network/Storage vs. PgApi split is wired and where any extraction bites first.
- [file] `reasons/pg.py` — The full `PgApi` class from line 98; its public method surface (`add_node`, `retract_node`, `show_node`, ...) defines one half of the parity contract extraction must preserve.
- [repo] `tests/` directory listing — Only three test artifacts were observed; enumerate the rest to determine whether `Network`/`Storage` have any behavioral coverage at all.
- [diff] `reasons_lib/pg.py` — Blame/log this shim to reconstruct the `reasons` ↔ `reasons_lib` reorganization and identify which extraction is in flight.
- [general] `backend-parity-harness` — Design for a parametrized fixture pair (tmp-path Network+Storage vs. `pg_api`) running one shared scenario corpus with identical assertions.

## Beliefs

- `conftest-has-single-backend-fixture` — `tests/conftest.py:47–69` defines exactly one backend fixture (`pg_api`); no Network/Storage fixture exists, so no test can exercise both backends in one run.
- `test-pg-requires-database-url` — Every test in `tests/test_pg.py` carries `pytestmark = [pytest.mark.pg, skip_no_pg]` (line 8), so the entire 1,335-line PgApi suite silently skips when `DATABASE_URL` is unset.
- `test-pg-dispatch-mocks-pgapi` — All `PgApi` references in `tests/test_pg_dispatch.py` are `patch("reasons.pg.PgApi")` MagicMocks (lines 22, 31); the file tests routing only and cannot detect behavioral regressions.
- `reasons-lib-pg-reexports-reasons-pg` — `reasons_lib/pg.py` is a 3-line backwards-compatibility shim whose only statement is `from reasons.pg import *`, showing the package layout is mid-extraction.
- `rms-cleanup-tables-mirror-export-schema` — The five `rms_*` tables cleaned by the `pg_api` fixture (`conftest.py:65–67`) correspond to the `nodes`, `justifications`, `nogoods`, and `meta` sections of `TestExportMarkdownPgPath.EXPORT_DATA`, implying both backends are meant to implement one domain model.
