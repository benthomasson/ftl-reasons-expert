---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Look for tests that exercise the same operations on SQLite and PG and compare semantic results, not just mock dispatch.

# Finding Dual-Backend Semantic Tests (SQLite + PG)

## Short answer: they don't exist in this codebase (as observed)

Despite having a thorough PG test suite, **no test in the observed files parametrizes over both backends or compares their semantic outputs**. There is a two-tier split instead:

1. **`tests/test_pg.py`** (1313 lines) — exercises real PG semantics against a live DB via the `pg_api` fixture.
2. **`tests/test_pg_dispatch.py`** (573 lines) — exercises the *dispatch plumbing* using `MagicMock`.

The utility searches confirm the gap:
- `find_sqlite_pg_tests` (pattern `sqlite|postgres|pg`) → **0 matches**
- `find_backend_parametrization` → **0 matches**
- `find_semantic_comparison_helpers` (pattern `compare|semantic|same|equal|assert.*(sqlite|pg|postgres)`) → **0 matches**

So "look for tests that exercise the same operation on SQLite and PG and compare semantic results" returns **nothing in this snapshot**. The right next step is to add them.

## What actually exists, and why it doesn't meet the bar

### 1. `tests/test_pg.py` — real PG semantics, but no SQLite counterpart

The test classes are semantic and concrete. For example:

| Test | Setup | Semantic assertion |
|---|---|---|
| `TestAddNode.test_add_premise` (`test_pg.py` ~line 17) | `pg_api.add_node("a", "Alpha premise")` | `result["truth_value"] == "IN"`, `result["type"] == "premise"` |
| `TestPropagation.test_diamond_dependency` (~line 170) | diamond graph → `retract_node("a")` | `set(result["went_out"]) == {"a","b","c","d"}` |
| `TestPropagation.test_multiple_justifications` (~line 215) | two justifications sharing node `c`, retract one antecedent | `show_node("c")["truth_value"] == "IN"` (still supported) |
| `TestListGated.test_active_gate` (~line 320+) | `unless="blocker"` node | `blocker_count == 1`, `blockers["blocker"]["gated"][0]["id"] == "gated"` |

These are exactly the assertions you'd want *mirrored* on SQLite. But there's no `sqlite_api` fixture in `tests/conftest.py` — only `pg_api` (lines 18–28), gated on `DATABASE_URL`. So SQLite is presumably tested for storage round-trips elsewhere (not in the observed files), but never against the same scenario as PG.

### 2. `tests/test_pg_dispatch.py` — mock dispatch, not semantics

Every test in this file follows the shape:

```python
mock_pg = MagicMock()
mock_pg.get_status.return_value = {"total": 5}
with patch("reasons.pg.PgApi") as MockPgApi:
    ...
    result = _pg_dispatch("postgresql://...", "proj-1", "get_status")
assert result == {"total": 5}
```

(`test_pg_dispatch.py` ~lines 22–42)

This verifies that `_pg_dispatch` opens a `PgApi` context manager, invokes the named method with the right kwargs, and returns its result unmodified. It says nothing about *whether the result is semantically correct*. It's a wiring test, which is fine, but it's the opposite of the "compare semantic results" test the reader is asking about.

### 3. `_backend_kwargs` / `_require_sqlite` — routing, not semantics

`TestBackendKwargs` (`test_pg_dispatch.py` ~lines 50–100) only confirms kwargs resolution (`pg_conninfo`, `domain_id`, env fallback). `TestRequireSqlite` confirms some CLI subcommands still reject PG. Again: routing tests, not semantics.

### 4. `conftest.py` — one fixture, one backend

`tests/conftest.py:18` defines `pg_api`:

```python
@pytest.fixture
def pg_api():
    if not pg_available:
        pytest.skip("DATABASE_URL not set")
    from reasons.pg import PgApi
    ...
    api = PgApi(conninfo, domain_id)
    api.init_db()
    yield api
    # deletes from rms_* tables by domain_id
```

There is **no** equivalent `sqlite_api` fixture, and **no** parametrized `api` fixture that would dispatch to either. That's the missing plumbing — a dual-backend test has nowhere to plug in today.

## What a "semantic parity" test would look like (the missing shape)

Given the interfaces, a proper test would look roughly like:

```python
@pytest.fixture(params=["sqlite", "pg"])
def api(request, ...):
    if request.param == "pg":
        return _make_pg_api()
    return _make_sqlite_api()   # wraps reasons.storage.Storage

@pytest.mark.parametrize("scenario", ["diamond", "outlist", "multi-justif"])
def test_diamond_retraction_parity(api, scenario):
    build_scenario(api, scenario)
    result = api.retract_node("a")
    # identical assertion for both backends
    assert set(result["went_out"]) == {"a","b","c","d"}
```

The reason this is missing is instructive: `reasons/storage.py` exposes a stateful `Storage` (load/save whole `Network`) while `reasons/pg.py` exposes a statement-level `PgApi` (`add_node`, `retract_node`, `show_node`, `get_status`, `list_gated`, ...). No shared `Api` interface exists in the observed files, so there's no adapter to pass to a parametrized fixture. That's the real structural gap behind "no dual-backend semantic tests."

## Where the parity problem shows up concretely

- **`_compute_truth` lives only in PG** (`reasons/pg.py` `_add_node_raw` and friends). SQLite truth computation is presumably in `reasons/network.py` (not shown). If both exist, they're the two implementations you most want to compare.
- **`_inherit_access_tags`** is PG-specific (`reasons/pg.py`), and `TestAddNode.test_access_tag_inheritance` (`test_pg.py` ~lines 70–80) exercises it. There's no SQLite equivalent in the observed files to compare against.
- **Gated listing**: `reasons/pg.py` has `list_gated` (see `TestListGated`, `test_pg.py` ~line 320+). `reasons/storage.py` (lines 1–400 shown) exposes no `list_gated` — so even the operations surface differs between backends.

## What's missing from the observations

To fully answer "does a dual-backend semantic test suite exist?", I'd also need to see:

- The SQLite test file (e.g., `tests/test_storage.py` or similar) — not shown.
- `reasons/api.py` — where `_pg_dispatch` and the SQLite path presumably branch on `pg_conninfo`.
- Any `pytest.parametrization` in files not scanned (the utility search returned 0, but the search scope isn't visible).

Still, within the observed surface, the answer is unambiguous: **tests split into (a) PG-only semantic and (b) mock-dispatch, with no cross-backend semantic comparison.**

## Topics to Explore

- [file] `tests/test_storage.py` — Need to confirm whether SQLite has its own semantic tests and how closely they mirror `test_pg.py` scenarios; this is the counterpart that would be parametrized.
- [function] `reasons/pg.py:PgApi.list_gated` — PG exposes `list_gated`; check whether `reasons/storage.py` implements an equivalent, since a semantic parity test would require both to produce identical dicts.
- [file] `reasons/api.py` — Where `_pg_dispatch` and the SQLite branch diverge; a shared `Api` adapter (the missing piece) would likely live here or be added here.
- [function] `reasons/pg.py:PgApi._compute_truth` — Core IN/OUT logic for PG; the SQLite equivalent in `reasons/network.py` is the natural target for a semantic-parity test.
- [general] `dual-backend-fixture-design` — To add the parity tests you'd need a parametrized `api` fixture in `tests/conftest.py` that yields either a `Storage`-backed adapter or `PgApi`; explore how that adapter should abstract load/save vs. per-node ops.

## Beliefs

- `pg-tests-require-live-database` — `tests/test_pg.py` is skipped unless `DATABASE_URL` is set, because `tests/conftest.py:pg_available` gates the `pg_api` fixture.
- `pg-dispatch-tests-use-mocking-not-live-backend` — All tests in `tests/test_pg_dispatch.py` patch `reasons.pg.PgApi` with `MagicMock`; they verify kwargs and return-value plumbing, not semantic results.
- `no-dual-backend-parametrization-exists` — Utility searches for `parametrize.*(backend|sqlite|pg)` and for any `sqlite`/`pg` co-mention returned 0 matches across the scanned test surface.
- `conftest-provides-only-pg-fixture` — `tests/conftest.py` defines `pg_api` only; there is no `sqlite_api` fixture, so a parametrized dual-backend fixture would need to be added.
- `sqlite-tests-split-from-pg-tests` — The observed test layout separates PG-native tests (`test_pg.py`) from dispatch tests (`test_pg_dispatch.py`); SQLite semantics are exercised elsewhere (file not shown) and are never asserted against PG output.
