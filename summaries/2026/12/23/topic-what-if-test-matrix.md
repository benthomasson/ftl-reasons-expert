---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Design the three test shapes (outer-transaction, sequence-gap, snapshot-isolation) and mark them `@skip_no_pg` so they run only when `DATABASE_URL` is set.

# Designing the three `@skip_no_pg` test shapes

This task has two halves that the observations cover unevenly: the **skip machinery is fully visible** and simple to plug into, while the **three test shapes themselves depend on `reasons/pg.py`**, which was never actually read (the observation `read_pg_module_implementation` only shows `reasons_lib/pg.py`, a one-line re-export shim). I'll design the shapes to the extent the evidence allows and flag exactly where the design must stop pending a read of the real implementation.

## The skip machinery you're plugging into

Everything is already in place:

- `tests/conftest.py:44` — `pg_available = bool(os.environ.get("DATABASE_URL"))`, evaluated once at conftest import.
- `tests/conftest.py:45` — `skip_no_pg = pytest.mark.skipif(not pg_available, reason="DATABASE_URL not set")`. This is a mark object, so it works both as a decorator (`@skip_no_pg`) and inside a `pytestmark` list.
- `tests/test_pg.py:9` — `pytestmark = [pytest.mark.pg, skip_no_pg]` applies both marks to **every** test in the module.
- `tests/conftest.py:9-10` — `pytest_configure` registers the `pg` marker, so `pytest -m pg` / `-m "not pg"` selection works cleanly.
- `tests/conftest.py:51-52` — the `pg_api` fixture *also* calls `pytest.skip(...)` at runtime, a second line of defense for any fixture-using test that somehow loses the mark.

**Key placement decision:** if the three shapes go into `tests/test_pg.py`, they inherit `pytestmark` at line 9 for free — zero marking code needed. If they go into a new file (test_pg.py is already 1,335 lines), replicate lines 7–9 verbatim. Prefer module-level `pytestmark` over scattered `@skip_no_pg` decorators, for one concrete reason: **the snapshot-isolation shape opens connections the fixture never touches**, so the module mark is its *only* skip guard — the fixture-level skip at conftest.py:52 never runs for it.

## Shape 1 — outer-transaction

**Question it answers:** does `PgApi` cooperate with a caller-owned transaction, and is the connection recoverable after an aborted one?

The evidence this shape is anticipated: the `pg_api` cleanup block (conftest.py:63–64) does `api.conn.rollback()` *before* the `DELETE`s, with the comment "rollback any failed transaction first." In psycopg3, after a failed statement the connection sits in an aborted state where every subsequent statement raises `InFailedSqlTransaction` until a rollback. The fixture is defensively handling exactly the situation these tests will create. The fixture also confirms `PgApi` exposes its live connection as the public attribute `conn` (conftest.py:64–69 drives it directly with `rollback`, `cursor`, `commit`).

Shape sketch:

```python
class TestOuterTransaction:
    def test_caller_rollback_discards_writes(self, pg_api):
        pg_api.add_node("a", "Alpha")               # committed baseline
        with pytest.raises(RuntimeError):
            with pg_api.conn.transaction():          # psycopg3 transaction block
                pg_api.add_node("b", "Beta")
                raise RuntimeError                   # forces rollback
        # assertion depends on PgApi's commit policy — see below
        assert pg_api.show_node("a")["truth_value"] == "IN"

    def test_connection_usable_after_abort(self, pg_api):
        pg_api.add_node("a", "Alpha")
        with pytest.raises(Exception):
            pg_api.add_node("a", "duplicate")        # aborts the tx
        pg_api.conn.rollback()
        assert pg_api.show_node("a")["truth_value"] == "IN"
```

**The open question:** whether `show_node("b")` raises `KeyError` after the rollback depends on whether `PgApi` commits per-operation or leaves commits to the caller. The fixture's cleanup works under *both* policies (if PgApi never commits, the rollback erases the data and the `DELETE`s are no-ops; if it does commit, the `DELETE`s do the work), so the observations can't disambiguate. **This test is precisely the artifact that pins that contract** — but you must read `reasons/pg.py` first to write the right assertion.

## Shape 2 — sequence-gap

**Question it answers:** PostgreSQL sequences are **non-transactional** — a rolled-back insert still consumes an ID. The test documents and pins that the application never assumes ID contiguity, only monotonicity.

The load-bearing evidence: existing `TestGetLog` tests assert ordering (`result["entries"][-1]["action"] == "add"`), so log-entry ordering in `rms_propagation_log` is a real contract. The shape:

```python
class TestSequenceGap:
    def test_rollback_leaves_gap_but_order_holds(self, pg_api):
        pg_api.add_node("a", "Alpha")
        with pytest.raises(RuntimeError):
            with pg_api.conn.transaction():
                pg_api.add_node("b", "Beta")         # burns a sequence value
                raise RuntimeError
        pg_api.add_node("c", "Gamma")
        entries = pg_api.get_log()["entries"]
        ids = [e["id"] for e in entries]             # field name TBD from reasons/pg.py
        assert ids == sorted(ids)                    # monotonic …
        assert ids[-1] > ids[0] + 1                  # … but non-contiguous
```

This shape is *semantically* pg-only, not just conveniently so: SQLite (the other backend, per the dispatch tests in `tests/test_pg_dispatch.py`) reuses rowids and has no sequences, so the assertion is false there. The gap assertion is also why the second `add_node` must succeed — the point is the app tolerates the gap.

## Shape 3 — snapshot-isolation

**Question it answers:** a reader holding a transaction snapshot never sees a concurrent writer's commit until it ends its transaction (MVCC).

There's direct precedent for a second connection at `tests/test_pg.py:543` (`api2 = PgApi(os.environ["DATABASE_URL"], project2)`). Two technical points shape the design:

1. **PostgreSQL's default is READ COMMITTED — a fresh snapshot per *statement*, not per transaction.** To get a transaction-length snapshot you must explicitly `BEGIN ISOLATION LEVEL REPEATABLE READ`, otherwise the "still sees old state" assertion fails. Pin the isolation level explicitly.
2. **The `pg_api` fixture cleans only *its own* `domain_id`** (conftest.py:57, 64–69). A second `PgApi` on a fresh uuid leaks rows — and the repo-root hygiene hook (conftest.py:30–41) only watches the **filesystem**, so leaked database rows go undetected. Either reuse the fixture's `domain_id` (requires `PgApi` to expose it — unverified) or have the test delete its own rows.

```python
class TestSnapshotIsolation:
    def test_reader_snapshot_shields_concurrent_commit(self, pg_api):
        import psycopg                              # deferred import — see below
        pg_api.add_node("a", "Alpha")
        reader = psycopg.connect(os.environ["DATABASE_URL"], autocommit=True)
        try:
            reader.execute("BEGIN ISOLATION LEVEL REPEATABLE READ")
            def count_nodes():
                with reader.cursor() as cur:       # filter by the fixture's domain_id!
                    cur.execute("SELECT count(*) FROM rms_nodes WHERE domain_id = %s",
                                (pg_api.domain_id,))
                    return cur.fetchone()[0]
            before = count_nodes()                  # snapshot taken
            pg_api.add_node("b", "Beta")            # writer commits mid-snapshot
            assert count_nodes() == before          # 'b' invisible
            reader.execute("COMMIT")
            assert count_nodes() == before + 1      # new snapshot sees it
        finally:
            reader.close()
```

## Why skip-if, not fail — and one import subtlety

`pyproject.toml` installs `psycopg` only in the `pg` / `test-pg` extras; the plain `test` extra is `["pytest", "pytest-cov", "pyyaml"]`. So in a default environment these tests are **impossible** to run, not merely inconvenient — and a module-level `import psycopg` would break *collection* of the whole file. Follow conftest.py:54's pattern: `conftest` deliberately imports `PgApi` *inside* the fixture body; your new tests must likewise keep any psycopg import inside the test function. Combined with the module `pytestmark`, the tests show as `SKIPPED (DATABASE_URL not set)` and the default `pytest` run (testpaths = `["tests"]`) stays green.

## What the observations don't tell us

1. **`reasons/pg.py` was never read.** Unknown: per-method commit policy (decides Shape 1's assertions), `init_db` DDL (which columns are sequence-backed — decides Shape 2's target), whether `domain_id` is a public attribute (decides Shape 3's cleanup strategy), context-manager commit/rollback semantics.
2. **`tests/test_pg.py` lines 500–1335 are unread.** Line 543 hints at an existing multi-connection test; there may already be transaction-adjacent tests or naming conventions to match — check before adding to avoid collisions.
3. **No CI configuration was observed**, so how `DATABASE_URL` gets injected into the pg job (and whether `-m pg` is used there) is unknown.

## Topics to Explore

- [file] `reasons/pg.py` — The real PgApi implementation behind the `reasons_lib/pg.py` re-export shim; its commit policy, `init_db` DDL, and sequence-backed columns determine the exact assertions in all three shapes.
- [file] `tests/test_pg.py` — The unread lines 500–1335; line 543 opens a second `PgApi` and is the precedent your snapshot-isolation test should follow or extend.
- [general] `psycopg3-transaction-api` — `conn.transaction()` savepoint blocks, autocommit modes, and aborted-transaction recovery; the primitives the outer-transaction and snapshot-isolation shapes are built on.
- [general] `postgres-sequence-semantics` — Sequences are non-transactional (rolled-back inserts still consume IDs), which is exactly the behavior the sequence-gap shape pins and the reason it can't be ported to SQLite.
- [function] `tests/conftest.py:pg_api` — The rollback-then-delete cleanup contract your tests must leave intact, and the only place the library's live connection is manipulated from outside.

## Beliefs

- `pg-tests-require-database-url` — Every test collected under `tests/test_pg.py` is skipped with reason "DATABASE_URL not set" when the variable is absent, via `pytestmark` at `tests/test_pg.py:9` and `skip_no_pg` at `tests/conftest.py:45`.
- `pg-api-fixture-cleans-by-domain-id` — The `pg_api` fixture isolates test data with a fresh `uuid4` `domain_id` (conftest.py:57) and deletes its rows from all five `rms_*` tables after each test (conftest.py:64–69).
- `test-extra-omits-psycopg` — The `test` extra in `pyproject.toml` installs pytest, pytest-cov, and pyyaml but not psycopg; only the `pg` and `test-pg` extras provide it, so `reasons.pg`/psycopg must be imported inside fixtures and test bodies, never at module scope.
- `pg-api-exposes-live-connection` — `PgApi` exposes its psycopg connection as the public attribute `conn`, which the conftest fixture drives directly with `rollback`, `cursor`, and `commit` (tests/conftest.py:64–69).
- `root-hygiene-covers-filesystem-only` — The session-finish check (tests/conftest.py:30–41) fails the run only for new filesystem entries in the repo root; leaked database rows are invisible to it, so multi-connection tests must clean up their own rows.
