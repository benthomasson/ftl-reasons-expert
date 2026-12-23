---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Sketch the `{version: migrator}` registry, `WRITE_VERSION`, and `MIN_SUPPORTED_VERSION` and thread them through the three call sites in a single PR.

# Sketch: the `{version: migrator}` registry for `reasons`

## What the observations establish first

Three facts anchor the design, and one of them is a trap:

1. **The constants are greenfield.** The `WRITE_VERSION|MIN_SUPPORTED_VERSION` search returned `total_count: 0` across the repo. Nothing to rename — this PR introduces both from scratch.
2. **A version concept already exists one level up.** The import analysis of `reasons/storage.py` shows `from metadata import SCHEMA_VERSION, build_meta`. The real module is `reasons/metadata.py`; `reasons_lib/metadata.py` is a 3-line `import *` shim over it (and `reasons_lib/storage.py` likewise). Note the *lowercase* `version` grep in storage also returned 0 — almost certainly a case-sensitivity artifact (`SCHEMA_VERSION` contains uppercase `VERSION`) or a scan of the shim. The AST-based import scan is the authoritative signal: **there is no DB-level version stamp today**; the code infers DB vintage structurally — see the comment at `reasons/storage.py:159`: *"Check which tables exist before SCHEMA creates them (for migration)"*.
3. **There is exactly one hand-rolled migration.** `migrate_retract_to_defeaters` (`reasons/api.py:1621`), surfaced through `cmd_migrate_defeaters` (`reasons/cli.py:285`), registered as a subparser (`cli.py:3493`), and dispatched from the table (`cli.py:4380`). It converts legacy `retract_reason` string metadata into graph-native defeater nodes.

The "three call sites" the constants must thread through are the three source files the `migrat` search hit: **storage** (open/init), **api** (the migrator), **cli** (the user-facing command).

## The sketch

**Semantics:**

- `WRITE_VERSION` — the schema version this build writes. After any successful open/migrate, the DB is stamped with it. It supersedes (or aliases) `SCHEMA_VERSION`.
- `MIN_SUPPORTED_VERSION` — the floor. DBs below it are refused with an explicit error, never best-effort parsed.
- `MIGRATORS: dict[int, callable]` — keyed by *target* version; `MIGRATORS[v]` upgrades a DB from `v-1` to `v`.

```python
# reasons/metadata.py — additions
MIN_SUPPORTED_VERSION = 1   # oldest DB version we will open
WRITE_VERSION = 2           # version this code stamps after migrating

# reasons/migrations.py — new leaf module (avoids storage <-> api import cycle)
from reasons.metadata import MIN_SUPPORTED_VERSION, WRITE_VERSION

MIGRATORS = {}  # {target_version: (db_path, dry_run) -> {"migrated", "skipped", "errors"}}

class UnsupportedDBVersion(Exception): ...

def run_pending(db_path, dry_run=False):
    current = read_version(db_path)            # PRAGMA user_version or meta-table row
    if current < MIN_SUPPORTED_VERSION:
        raise UnsupportedDBVersion(current, MIN_SUPPORTED_VERSION)
    if current > WRITE_VERSION:                # downgrade guard: newer DB, older code
        raise UnsupportedDBVersion(current, WRITE_VERSION)
    results = []
    for target in sorted(k for k in MIGRATORS if current < k <= WRITE_VERSION):
        res = MIGRATORS[target](db_path, dry_run=dry_run)
        results.append((target, res))
        if not dry_run and not res["errors"]:
            write_version(db_path, target)     # per-step stamp → crash-safe resume
    if not dry_run:
        write_version(db_path, WRITE_VERSION)
    return results
```

The migrator interface deliberately matches today's contract: `migrate_retract_to_defeaters` takes `(dry_run, db_path, node_ids)` and returns `{"migrated": [...], "skipped": [...], "errors": [...]}` (docstring at `api.py:1632`, exercised throughout `tests/test_migrate_defeaters.py`). Keep that result shape as the registry's per-step output and all eight tests keep passing untouched.

Version numbering: legacy DBs — the ones `storage.py:159` currently sniffs via table existence — are unversioned; treat them as **version 1**, the `retract_reason`-as-string era. The defeaters migration is `MIGRATORS[2]`:

```python
# reasons/api.py
MIGRATORS[2] = migrate_retract_to_defeaters   # v1 → v2: retract_reason strings → defeater nodes
```

Why a separate `migrations.py` rather than putting the registry in `metadata.py`: `api.py` owns the migrator bodies and `storage.py` must invoke the chain on open — a registry in `metadata.py` referencing api functions creates a cycle. A leaf module both can import avoids it.

## Threading through the three call sites

### 1. `reasons/storage.py` — the open/init path (around line 159)

The only place allowed to **write** `WRITE_VERSION`. Today it guesses vintage from table presence; the PR replaces the heuristic with the explicit stamp: read version → gate against `MIN_SUPPORTED_VERSION` (below → `UnsupportedDBVersion`) and `WRITE_VERSION` (above → same; downgrade guard) → run the chain → stamp. Each migrator plus its per-step stamp should share one SQLite transaction so a crash mid-chain leaves the DB at the prior version and the next open resumes. Keep the table-existence check solely to bootstrap unversioned DBs → version 1.

### 2. `reasons/api.py:1621` — the migrator becomes a registered version

`migrate_retract_to_defeaters` keeps its name, signature, and return contract (tests call it directly, e.g. `tests/test_migrate_defeaters.py:18`). What changes: it's registered as `MIGRATORS[2]`, and a new `migrate_to_current()` becomes the public chain entry. One policy decision the PR must record: the existing migrator **collects** errors rather than raising (`test_error_on_missing_node` asserts `errors[0]["id"] == "nonexistent"`). The chain runner needs an explicit rule — e.g., non-empty `errors` → don't stamp that step, halt the chain, report — and a test pinning it.

### 3. `reasons/cli.py:285` (wired at 3493/4380) — the user-facing surface

`cmd_migrate_defeaters` becomes a thin veneer over `migrate_to_current`. New user-visible outcomes: "already at version 2 (`WRITE_VERSION`) — nothing to migrate"; "database at version N is below minimum supported 1 — upgrade with an older build first". The `--dry-run` flag already flows through (`cli.py:302` branches `"Would migrate"` vs `"Migrated"`) and must keep working through the chain. The `--pg` guard at `cli.py:287` stays: PgApi has no migrator, so the version gate is SQLite-only for now — that limitation should be an explicit error, not a silent skip.

## Why a single PR

The three call sites form a closed loop. Land storage's stamping without the registry, and a v1 DB gets marked v2 without the defeaters migration ever running — permanent silent divergence (`retract_reason` lingering while the code assumes defeaters). Land the registry without the stamp and every migrator re-runs on every open — tolerable today only because `migrate_retract_to_defeaters` happens to be skip-safe (`test_skip_no_retract_reason`: nodes without `retract_reason` aren't candidates), which is an accident of this one migrator, not a contract you can impose on future ones. Landing everything together preserves the invariant: **any DB any build opens is either migrated to `WRITE_VERSION` or explicitly refused below `MIN_SUPPORTED_VERSION`.**

## What the observations can't tell us

- `reasons/metadata.py` itself was never read — only the `reasons_lib` shim. We don't know `SCHEMA_VERSION`'s value, what `build_meta` stamps (per-node? per-DB?), or whether any DB-level version storage exists.
- The persistence mechanism for the version (`PRAGMA user_version` vs. a meta-table row) is a design choice the observations can't inform — the lowercase-`version` grep zero is a case-sensitivity artifact, not evidence of absence.
- `init_db` (called by every test) wasn't examined, so the exact hook point in the open path is unconfirmed.
- PgApi's long-term version story is unspecified beyond `cli.py:287`'s refusal.

## Topics to Explore

- [file] `reasons/metadata.py` — The real module behind the `reasons_lib` shim; defines `SCHEMA_VERSION` and `build_meta`. The PR must decide whether `WRITE_VERSION` aliases or replaces `SCHEMA_VERSION`, and whether `build_meta` stamps per-node or per-DB.
- [function] `reasons/api.py:migrate_retract_to_defeaters` — The only existing migrator; its `(db_path, dry_run, node_ids)` signature and `{"migrated", "skipped", "errors"}` result define the registry's migrator interface.
- [file] `reasons/storage.py` — Around line 159 sits the pre-SCHEMA table-existence check that currently infers DB vintage; that's where the version read/gate/stamp logic belongs.
- [general] `version-persistence-mechanism` — Choose between SQLite `PRAGMA user_version` and a meta-table row for the DB-level stamp; the observations never reveal where a version is persisted today.
- [file] `tests/test_migrate_defeaters.py` — Eight tests pinning migrator behavior (dry-run, skip semantics, reversibility, node filter, error collection); they must pass unchanged and serve as the template for new version-gate tests.

## Beliefs

- `write-version-constants-are-greenfield` — `WRITE_VERSION` and `MIN_SUPPORTED_VERSION` match zero files in the codebase; the registry PR introduces both from scratch.
- `metadata-module-owns-schema-version` — `reasons/storage.py` imports `SCHEMA_VERSION` and `build_meta` from `metadata`, making `reasons/metadata.py` the existing home for version constants.
- `migrate-retract-to-defeaters-returns-fixed-contract` — `api.migrate_retract_to_defeaters` (`api.py:1621`) returns a dict with exactly the keys `migrated`, `skipped`, and `errors` (docstring `api.py:1632`; asserted throughout `tests/test_migrate_defeaters.py`).
- `migrate-defeaters-rejects-pg` — `cmd_migrate_defeaters` errors out on `--pg` runs (`cli.py:287`) because PgApi has no migration implementation, so the version gate initially covers SQLite only.
- `retract-reason-removal-prevents-remigration` — Migration removes `retract_reason` metadata (`test_metadata_cleared`), and nodes without `retract_reason` are not migration candidates (`test_skip_no_retract_reason`), so re-running the v1→v2 migrator on a migrated DB migrates nothing.
