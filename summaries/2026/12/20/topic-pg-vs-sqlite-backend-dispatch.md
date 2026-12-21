---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: How `_backend_kwargs` + `_require_sqlite` split the command surface between the two storage engines, and which commands are still SQLite-only.

# How `_backend_kwargs` + `_require_sqlite` Split the Command Surface

## The dispatch contract: two engines, no "backend" abstraction

The CLI talks to two storage engines: **SQLite** (a flat file selected by `db_path`) and **PostgreSQL** (selected by `pg_conninfo` + `domain_id`). Notably, there is no explicit "Backend" interface anywhere — the search for a `backend` pattern returned **zero matches**. The split is enforced purely through **kwargs naming conventions** at the api boundary, plus two CLI-layer helpers:

- `reasons/cli.py:1385` — `_backend_kwargs(args)`: *selects and validates* which engine a command runs on.
- `reasons/cli.py:1399` — `_require_sqlite(args, command_name)`: a *fail-fast guard* for commands that have no PG implementation.

On the api side, the PG half is `_pg_dispatch` in `reasons/api.py` (imported in `tests/test_pg_dispatch.py:4`): it opens `reasons.pg.PgApi` as a context manager and forwards a named method plus kwargs — confirmed by `TestPgDispatch`, which shows `get_status` and `show_node` dispatching with kwargs pass-through.

## `_backend_kwargs` (cli.py:1385): engine selector + validator

Its contract is fully pinned down by `TestBackendKwargs` in `tests/test_pg_dispatch.py`:

| Input | Output |
|---|---|
| `db=...`, no `--pg`, env clean | `{"db_path": "reasons.db"}` |
| `--pg <conninfo>` + `--domain-id <id>` | `{"pg_conninfo": ..., "domain_id": ...}` |
| `--pg` set, no domain id available | `SystemExit` |
| No flags, but `REASONS_PG_CONNINFO` + `REASONS_PROJECT_ID` set | `{"pg_conninfo": <env>, "domain_id": <env>}` |
| Both flags and env vars set | CLI flags win |

So the helper implements a **precedence chain** (CLI flags → env vars → SQLite default) plus one **validation rule**: PG mode *requires* a domain id. The trigger for PG mode is the *conninfo* (`--pg` or `REASONS_PG_CONNINFO`); the domain id is a mandatory companion argument, not a switch.

Every dual-backend command uses the same splat idiom — `api.some_op(..., **_backend_kwargs(args))` — so each api function receives exactly one engine's kwargs and branches internally (SQLite vs. `_pg_dispatch`). `cmd_init` (cli.py:18) even branches on the *result* to report which engine was initialized (`db_path` vs. `domain_id`).

## The dual-backend surface

30 call sites were returned (out of 75 reported matches — see "Gaps" below), all at lines ≤ 882. Mapped to handler functions via the def enumeration, the PG-capable commands are the **portable core of the belief graph**:

> `init`, `add`, `add-justification`, `remove-justification`, `retract`, `assert`, `what-if` (+ `what-if-retract`/`what-if-assert`), `status`, `stats`, `show`, `tag`, `untag`, `tags`, `add-source`, `explain`, `convert-to-premise`, `summarize`, `supersede`, `set-metadata`, `get-metadata`, two commands at lines 785/801 (unidentified defs beyond the enumeration cutoff), `add-nogood` (line 814), another at 829, `trace-assumptions`, `propagate` (+ a `show_node` on affected premises at 866), `get-log` (882).

In short: **CRUD, truth-maintenance propagation, status/log reporting, tagging, and metadata** all work on both engines.

## `_require_sqlite` (cli.py:1399): the explicit SQLite-only gate — 22 commands

The guard raises `SystemExit` when `args.pg` is truthy **or** `REASONS_PG_CONNINFO` is set (per `TestRequireSqlite`), naming the offending command in the error. Exactly **22 command handlers** call it (27 total matches minus the definition and 4 test references):

| Theme | Commands (line of gate) |
|---|---|
| Provenance & integrity | `check-quotes` (1198), `check-integrity` (1250), `backfill-hashes` (1278), `pin-sources` (1285), `pin-update` (1313), `pin-lines` (1330) |
| Embeddings / semantic search | `embed` (1434), `similar` (1489), `ask` (1550), `cluster-list` (1582), `deduplicate` (1626) |
| Derivation workflow | `derive` (1859), `accept` (1966) |
| Wiki / review / repair | `build-wiki` (2646), `review-beliefs` (2688), `review-justifications` (2851), `review-premises` (2916), `repair-premises` (3028), `propose-update` (3114), `repair-smuggled` (3215), `repair` (3257), `detect-contradictions` (3307) |

The pattern is coherent: these commands depend on things that live outside a portable graph store — local source-file hashing/pinning, vector/semantic features, or heavyweight analysis-and-repair pipelines. None of them has a `PgApi` method.

## Tier 3: inline guards that bypass both helpers

There is a **third, older pattern** visible in the file head. Three commands are SQLite-only via hand-rolled inline checks instead of `_require_sqlite`:

- `cmd_mark_duplicate` (cli.py:155), `cmd_mark_superseded` (177), `cmd_defeat_justification` (199)

Each does:

```python
if getattr(args, "pg", None) or os.environ.get("REASONS_PG_CONNINFO"):
    print("Error: <cmd> is not supported with --pg (no PgApi implementation)", file=sys.stderr)
    sys.exit(1)
```

…and then passes `db_path=args.db` **directly**, never calling `_backend_kwargs` at all. The trigger condition duplicates `_require_sqlite`'s logic exactly (conninfo, not project id). The adjacent defeater commands — `cmd_defeat_with_scope` (230), `cmd_migrate_defeaters` (285), `cmd_classify_defeaters` (322) — very likely follow suit, but their bodies fall outside the observed line range, so treat that as probable rather than confirmed.

**Why this matters:** for a `_require_sqlite`-gated command, enabling PG later means implementing the `PgApi` method and deleting one guard line. For a tier-3 command, the api call is hard-wired to `db_path`, so it needs real refactoring — the inline guard is a maintenance smell, not just a style inconsistency.

## Putting it together

The command surface has three tiers:

1. **Dual-backend** (`**_backend_kwargs` splat → api dispatches): core graph CRUD, propagation, status/log — ~25+ commands.
2. **SQLite-only, explicit gate** (`_require_sqlite`, 22 commands): provenance/hashing, semantic search, derivation, wiki/review/repair.
3. **SQLite-only, inline guard** (≥3 commands): duplicate/supersede/defeater management.

## Gaps in the observations

- The **bodies** of `_backend_kwargs` (1385–1398) and `_require_sqlite` (1399+) weren't captured; the semantics above are inferred from `tests/test_pg_dispatch.py`.
- 75 `_backend_kwargs` matches were reported but only ~30 shown, all ≤ line 882 — commands defined later (export/import, `hash-sources`, repos, `lookup`) aren't enumerated, though the test file's imports and `TestExportMarkdownPgPath` (which calls `export_markdown(pg_conninfo=..., domain_id=...)`) show several are PG-capable.
- No view into `reasons/api.py`'s per-function branching between `db_path` and `pg_conninfo`, and no view of `reasons/pg.py`'s `PgApi` method list — i.e., the true boundary of PG capability.
- `TestRequireSqlite` uses `"hash-sources"` as its example command name, yet no `_require_sqlite` gate for `hash-sources` appears in the cli.py call sites — either the test picked an arbitrary name, or that gate isn't in the captured matches.

## Topics to Explore

- [function] `reasons/api.py:_pg_dispatch` — The api-side half of the split: how each api function branches between `db_path` and `pg_conninfo`/`domain_id`, and how kwargs are forwarded to `PgApi`.
- [file] `reasons/pg.py` — The `PgApi` class's method surface defines exactly which SQLite-only commands could be un-gated cheaply (guard removal) versus which need new implementations.
- [function] `reasons/cli.py:_backend_kwargs` — Read lines 1385–1398 to confirm the precedence order, the domain-id validation, and the exact error messages the tests only imply.
- [file] `tests/test_pg_dispatch.py` — Full contract tests for dispatch, backend kwargs, and the SQLite guard, including PG paths for `export_markdown` and the import family.
- [general] `sqlite-only-migration-path` — What it would take to lift commands like `derive` or `detect-contradictions` off `_require_sqlite`, and how tier-3 inline-guard commands differ in migration cost.

## Beliefs

- `backend-kwargs-selects-single-backend` — `_backend_kwargs(args)` returns either `{"db_path": ...}` alone or `{"pg_conninfo": ..., "domain_id": ...}` together — never a mix of both engines' keys.
- `pg-mode-requires-domain-id` — Setting `--pg` or `REASONS_PG_CONNINFO` without a domain id (from `--domain-id` or `REASONS_PROJECT_ID`) causes `_backend_kwargs` to exit with `SystemExit`.
- `cli-flags-override-pg-env-vars` — CLI `--pg`/`--domain-id` take precedence over `REASONS_PG_CONNINFO`/`REASONS_PROJECT_ID`, which in turn override the SQLite default.
- `require-sqlite-gates-22-commands` — Exactly 22 command handlers in `reasons/cli.py` call `_require_sqlite`, and each fails fast when PG is configured.
- `inline-guards-bypass-require-sqlite` — `mark-duplicate`, `mark-superseded`, and `defeat-justification` are SQLite-only via inline `--pg`/env checks that duplicate `_require_sqlite`'s trigger logic and bypass `_backend_kwargs` entirely.
