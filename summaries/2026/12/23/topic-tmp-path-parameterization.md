---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Design a pytest fixture that copies a seeded DB into `tmp_path` per test so the same hash/assert harness can be applied uniformly to every `dry_run` entry point without cross-test contamination from relative `reasons.db` defaults.

# Designing a Per-Test Seeded-DB Fixture for `dry_run` Coverage

## Read this first: what the observations do and don't show

The observations give us the **constraint environment** and the **house fixture style**, but not the target code. Three greps that the task depends on came back empty:

- `dry.run` → **0 matches** — the actual `dry_run` entry points were not found in the indexed corpus.
- `reasons\.db` → **0 matches** — the default-path literal was not found, so we can't see *how* or *when* the relative default is resolved.
- `connect`, `tmp_path`, `sha256|hashlib|merkle` → **0 matches** — there is no existing connection helper, no existing `tmp_path` fixture usage, and no existing hash harness to extend.

So the fixture and harness below are a **design derived from the conftest patterns**, not a description of existing code. What the observations *do* establish is exactly why the fixture must exist — the repo already enforces the invariant it protects.

## The constraint: the repo-root guard makes leakage a hard failure

`tests/conftest.py` already contains a tripwire for the exact contamination mode in question:

- `pytest_sessionstart` (`tests/conftest.py:26-27`) snapshots the repo root's entries into `session.config._root_entries_before`.
- `_root_entries()` (`tests/conftest.py:21-23`) lists `_REPO_ROOT` (`tests/conftest.py:16`), excluding `_TOOL_ARTEFACTS` (`tests/conftest.py:17-18` — `.pytest_cache`, `__pycache__`, `.venv`, coverage outputs, etc.).
- `pytest_sessionfinish` (`tests/conftest.py:30-41`) diffs the two sets and, if anything new appeared, prints *"tests left new entries in the repository root: …"* in red and **overrides `session.exitstatus` to `ExitCode.TESTS_FAILED`**.

Consequence: if any `dry_run` test invokes an entry point that defaults to a relative `reasons.db` while CWD is the repo root, two failures occur simultaneously — (1) every such test **shares and mutates the same file**, creating order-dependent cross-test contamination, and (2) the leaked `reasons.db` **fails the entire session** via the guard, even if every assertion passed. The fixture must solve both by construction.

The house style template is `pg_api` (`tests/conftest.py:48-70`): gate with a skip, give each test a **unique identity** (`domain_id = str(uuid.uuid4())`, `conftest.py:57`), and tear down explicitly (`conftest.py:64-69`). The SQLite analogue of the uuid4 domain_id is a per-test `tmp_path`; the analogue of the explicit teardown is *none needed*, because pytest owns `tmp_path` cleanup.

## The design

### 1. Session-scoped seed build, function-scoped copy

```python
# tests/conftest.py — additions
import hashlib, shutil, sqlite3
from pathlib import Path

@pytest.fixture(scope="session")
def seed_db(tmp_path_factory):
    """Build the canonical seeded DB once per session, RNG seeds pinned."""
    db = tmp_path_factory.mktemp("seed") / "reasons.db"
    # Drive the library API here, pinning every `seed=` parameter you hit:
    # reasons/api.py:4012 and reasons/api.py:5766 accept `seed: int | None`.
    # Close the connection afterwards so any WAL journal is checkpointed.
    ...
    return db

@pytest.fixture
def dry_run_db(tmp_path, monkeypatch, seed_db):
    """Private copy of the seeded DB per test; CWD moved into tmp_path."""
    db = tmp_path / "reasons.db"
    shutil.copy2(seed_db, db)                  # cheap: SQLite is one file
    monkeypatch.chdir(tmp_path)                # relative defaults land here
    monkeypatch.setenv("REASONS_DB", str(db))  # env-configured entry points
    return db                                  # no teardown: pytest owns tmp_path
```

Rationale per piece:

- **Copy, never share.** Any test running a non-dry command would mutate a shared seed file and poison every later test. A function-scoped `shutil.copy2` from a session-scoped build gives isolation at O(filesize) per test, while paying the expensive seeding cost once.
- **`monkeypatch.chdir` is the linchpin for "relative `reasons.db` defaults".** Instead of patching each entry point's default (which the zero-match grep shows we can't even locate yet), move CWD: every `open("reasons.db")` / `sqlite3.connect("reasons.db")` / `Path("reasons.db")` resolution lands in that test's `tmp_path`. `monkeypatch` auto-undoes the chdir at test end, so isolation is free. It also survives **subprocess invocations** (`python -m reasons ...`), which in-process monkeypatching would not — the child inherits CWD and env.
- **Guard compatibility.** `_REPO_ROOT` (`conftest.py:16`) is absolute and computed at import time from `__file__`, so chdir during tests cannot confuse `pytest_sessionfinish`.
- **WAL caveat.** If the seed builder leaves `-wal`/`-shm` sidecars, a plain file copy misses recent commits. Ensure the builder's connection is closed (checkpoint on close), or use `sqlite3.Connection.backup()` to produce the seed file.

### 2. The uniform hash/assert harness

```python
def db_digest(db: Path) -> str:
    """Stable sha256 over logical content: table names + sorted rows."""
    con = sqlite3.connect(f"file:{db}?mode=ro", uri=True)  # harness can't mutate
    try:
        h = hashlib.sha256()
        names = [r[0] for r in con.execute(
            "SELECT name FROM sqlite_master WHERE type='table' "
            "AND name NOT LIKE 'sqlite_%' ORDER BY name")]
        for name in names:
            h.update(name.encode())
            cols = [r[1] for r in con.execute(f'PRAGMA table_info("{name}")')]
            order = ", ".join(f'"{c}"' for c in cols)
            for row in con.execute(f'SELECT * FROM "{name}" ORDER BY {order}'):
                h.update(repr(row).encode())
        return h.hexdigest()
    finally:
        con.close()

@pytest.fixture
def dry_run(dry_run_db):
    """Same harness for every entry point: run it, assert DB unchanged."""
    def run(entry_point, *args, **kwargs):
        before = db_digest(dry_run_db)
        result = entry_point(*args, **kwargs)
        assert db_digest(dry_run_db) == before, \
            f"{entry_point} mutated the seeded DB during a dry run"
        return result
    return run
```

Determinism requirements that make this uniform and stable:

- **`ORDER BY` on every scan.** SQLite row order is unspecified; without it, digests churn across VACUUMs and query-plan changes.
- **Skip internal tables** (`sqlite_sequence`, `sqlite_stat1`) — they change for bookkeeping reasons unrelated to logical content.
- **Open read-only via URI `mode=ro`** so the harness itself can never be the contaminator.
- The core invariant — **digest before == digest after** — is the same assertion for every `dry_run` entry point, whether it's an in-process function or a CLI subprocess, precisely because isolation is done via CWD/env rather than per-entry-point plumbing. A stricter alternative is hashing raw file bytes before/after, which additionally catches page-level churn but is brittle; a looser one excludes timestamp columns if some entry point legitimately stamps a "last dry-run" time — that's a spec question to surface per entry point.

### 3. Seed reproducibility: the `seed` naming collision

All 53 `seed` matches in the corpus are **RNG seeds, not database seeding**: `KMeans(random_state=seed)` (`reasons/cluster.py:122`), `random.Random(seed)` (`reasons/cluster.py:131`, `reasons/derive.py:206`), `--seed` argparse flags (`reasons/cli.py:3651`, `:4051`, `:4155`), and `seed: int | None = None` API params (`reasons/api.py:4012`, `:5766`). Two consequences: the seeded DB is greenfield (nothing to reuse), and the seed builder **must pin every one of these RNG seeds** — otherwise the expected digests in the harness churn from machine to machine and run to run.

## Gaps you must close before implementing

1. **Entry-point inventory.** Zero matches for `dry.run` means the actual entry points weren't in the indexed corpus (the regex `dry.run` would have matched `dry_run`, `--dry-run`, `dryrun`). Enumerate them, and note whether each accepts an explicit DB path — those get `dry_run_db` passed directly; the rest rely on the chdir/env shim.
2. **The default's resolution time.** If the relative default is resolved at *import time* (module-level `connect("reasons.db")`) rather than call time, `monkeypatch.chdir` is defeated. The `reasons\.db` grep found nothing, so the default likely lives in an argparse `default=` near the `--seed` blocks in `reasons/cli.py`, or is assembled from a constant.
3. **Seeding path.** No DB-creation code was observed. Decide whether the session-scoped builder drives `reasons/api.py` programmatically or materializes a committed fixture file.

## Topics to Explore

- [repo] `dry-run-entry-point-inventory` — The `dry.run` grep returned zero matches, so the real entry points (CLI flags vs. API functions) and their DB-path plumbing are unknown; this inventory determines whether the chdir/env shim is sufficient or explicit path params are needed.
- [file] `reasons/cli.py` — Per-command argparse defaults cluster around the `--seed` flags (lines 3651, 4051, 4155); the DB-path default and its resolution time almost certainly live in the same blocks.
- [file] `reasons/api.py` — The programmatic API (note `seed:` parameters at lines 4012 and 5766) is the likely surface for building the seeded DB deterministically inside the session-scoped fixture.
- [file] `tests/conftest.py` — The `pytest_sessionfinish` guard (lines 30-41) and `pg_api` fixture (lines 48-70) define the isolation, gating, and teardown conventions any new fixture must follow.
- [general] `sqlite-deterministic-hashing` — WAL sidecars, unordered scans, `sqlite_sequence`, and read-only URI mode determine whether a digest is stable enough for before/after equality asserts.

## Beliefs

- `root-entry-guard-causes-session-failure` — `pytest_sessionfinish` (`tests/conftest.py:30-41`) overrides `session.exitstatus` to `ExitCode.TESTS_FAILED` whenever `_root_entries()` reports names absent from the snapshot taken by `pytest_sessionstart` (`conftest.py:26-27`).
- `seed-parameter-maps-to-rng-state` — Every `seed=` in the corpus (`reasons/cluster.py:90`, `reasons/derive.py:185`, `reasons/api.py:4012`, `reasons/api.py:5766`, `reasons/cli.py:3651`) parameterizes `random.Random`/KMeans reproducibility; none of them seeds a database.
- `pg-api-fixture-prevents-cross-test-contamination` — `pg_api` (`tests/conftest.py:48-70`) isolates PostgreSQL tests by binding all rows to a per-test uuid4 `domain_id` (`conftest.py:57`) and deleting that domain from the five `rms_*` tables on teardown (`conftest.py:64-69`).
- `root-entry-guard-misses-nested-artifacts` — `_root_entries` uses `os.listdir(_REPO_ROOT)` (`conftest.py:22`), so the guard detects only top-level additions; a stray DB file created inside a pre-existing subdirectory escapes it entirely.
- `conftest-lacks-sqlite-hash-support` — Zero corpus matches for `tmp_path`, `sha256|hashlib|merkle`, `reasons\.db`, and `connect` mean the seeded-DB fixture and hash harness have no existing implementation to extend and are fully greenfield.
