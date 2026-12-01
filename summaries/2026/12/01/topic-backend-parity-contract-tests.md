---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Add tests that run the same scenario against SQLite and Postgres and compare dict key sets and nested shapes.

# Adding SQLite/Postgres Parity Tests

## The task in context

This task asks you to add **parity tests** — tests that execute the exact same scenario against both the SQLite backend and the Postgres backend, then assert that the returned Python dicts have **identical key sets at every nesting level**, even though the underlying values (timestamps, domain ids, ids from auto-increment columns) will naturally differ.

Today, neither side is validated against the other. `tests/test_pg.py` (1313 lines, all methods taking `pg_api`) exercises specific keys on the Postgres path — e.g. `test_show_premise` asserts `result["justifications"] == []` (`tests/test_pg.py`, `TestShowNode`), `test_search_dict_format` asserts `result["results"]`, `result["count"]`, `result["neighbors"]` (`TestSearch`), and `test_list_gated` asserts `result["blockers"]`, `result["gated_count"]`, `result["blocker_count"]`. But **no SQLite counterpart test with the same shape assertions exists**, and

> `grep_sqlite_postgres_comparison_tests` → 0 matches

confirms there is no test anywhere that literally invokes both backends and compares their outputs.

## The two backends

| Aspect | SQLite (`reasons/storage.py`) | Postgres (`reasons/pg.py`) |
|---|---|---|
| Entry point | `Storage(db_path, project_name)` — `__init__` at L115 | `PgApi(conninfo, domain_id)` — `__init__` at L80 |
| Persistence model | Whole-network save/load. `save()` snapshots external tags/sources, **deletes every row**, rewrites all (`storage.py` L211 comment: *"simple strategy for small networks"*) | One SQL transaction per operation. `add_node`, `add_justification`, `retract_node` each commit |
| Row shape | Rows are read into `Network`/`Node`/`Justification` objects (`storage.py` `load()`), then higher layers serialize to dicts | `psycopg.rows.dict_row` is imported (`pg.py` L14-15), so methods return dicts directly |
| Method surface | `save()` / `load()` (plus whatever `reasons/api.py` layers on top) | `add_node`, `add_justification`, `retract_node`, `assert_node`, `show_node`, `get_status`, `search`, `list_nodes`, `list_gated`, … |
| Cleanup strategy for tests | Fresh tmp-path DB per test (natural) | Delete rows `WHERE domain_id = <uuid>` (`tests/conftest.py` L32-37) |

`tests/test_pg.py` is the existing behavioral spec for the PG methods and enumerates exactly the scenarios that parity tests need to mirror:
- `TestAddNode` — premise / derived / out-of-truth / with outlist / duplicate
- `TestRefIntegrity` — phantom antecedents raise `KeyError`
- `TestRetractNode` / `TestAssertNode` — cascade semantics and `changed`/`went_out`/`went_in` shapes
- `TestPropagation` — diamond, outlist blocking, multiple justifications
- `TestGetStatus` / `TestShowNode` / `TestSearch` / `TestListNodes` / `TestListGated` — output shape specs

## What the comparison needs to do

Two pieces are missing before this task can be executed:

### 1. A SQLite fixture equivalent to `pg_api`

`tests/conftest.py` (40 lines total) only defines the `pg_api` fixture (L17-40) and the `skip_no_pg` marker (L10-11). It has no `sqlite_api` fixture. The SQLite path isn't `Storage` directly — `Storage.save` / `Storage.load` operate on a `Network` object, and the dict-shaped read APIs (`show_node`, `search`, `get_status`, `list_nodes`, `list_gated`) live one layer up (likely `reasons/api.py` or `reasons/network.py`, neither of which is in the observations). The fixture needs to bootstrap that layer against a `tmp_path` file DB, then expose the same method names as `PgApi`.

### 2. A recursive shape comparator

Comparing dicts directly with `==` fails because values differ (`created_at` timestamps, `domain_id`, UUIDs). What you need is a helper like:

```python
def assert_same_shape(a, b, path="root"):
    if isinstance(a, dict) and isinstance(b, dict):
        assert set(a) == set(b), f"{path}: keys {a.keys() ^ b.keys()}"
        for k in a:
            assert_same_shape(a[k], b[k], f"{path}.{k}")
    elif isinstance(a, list) and isinstance(b, list):
        assert len(a) == len(b), f"{path}: {len(a)} vs {len(b)}"
        for i, (x, y) in enumerate(zip(a, b)):
            assert_same_shape(x, y, f"{path}[{i}]")
    else:
        # scalar — assert both None, or both non-None of compatible type
        assert (a is None) == (b is None), f"{path}: null mismatch"
        if a is not None:
            assert isinstance(a, type(b)) or (
                isinstance(a, (int, float)) and isinstance(b, (int, float))
            ), f"{path}: {type(a)} vs {type(b)}"
```

The key insight: **keys and containers must match, leaf values may not**. This lives in `tests/conftest.py` (or a new `tests/_shape.py`) alongside a `sqlite_api` fixture.

### 3. Parametrized scenarios

Each scenario that `test_pg.py` exercises should be re-run as a "run once, call twice, compare" test:

```python
@pytest.mark.parametrize("scenario", [
    "add_premise",
    "add_derived",
    "retract_cascade",
    "show_derived",
    "search_dict",
    "list_gated_active",
])
def test_dict_shape_parity(scenario, sqlite_api, pg_api, request):
    run = request.getfixturevalue(f"scenario_{scenario}")
    sqlite_out = run(sqlite_api)
    pg_out     = run(pg_api)
    assert_same_shape(sqlite_out, pg_out)
```

where each `scenario_*` helper uses the same input IDs and returns the result dict from the shared method (e.g. `api.show_node("b")` after `add_node("a",…)` + `add_node("b", sl="a")`).

## Gotchas you'll hit

- **Metadata key drift.** `retract_node` in PG writes `metadata["_retracted"] = True` and `metadata["retract_reason"]` (`pg.py`, around the `retract_node` body). SQLite must produce the same keys in `metadata`. `test_pg.py::TestRetractNode::test_retract_with_reason` asserts `result["metadata"].get("retract_reason") == "obsolete"` — the SQLite equivalent must match.
- **Access-tag ordering.** `pg.py` `add_node` stores `sorted(access_tags)`. `Storage.save` iterates `node.metadata.get("access_tags", [])` unsorted. Any comparison test that inspects the tag list element-by-element will catch a divergence — which is the point.
- **`premise_count` computation.** `PgApi.add_node` returns `premise_count` computed via a correlated NOT EXISTS count. The SQLite layer needs an equivalent key, or this baseline test will legitimately fail and surface a real API gap.
- **Truthy field names.** PG `add_node` returns `node_id` + `truth_value` + `type` + `premise_count`; `add_justification` returns `node_id` + `old_truth_value` + `new_truth_value` + `changed`; `retract_node` returns `changed` + `went_out` + `went_in`. The SQLite path must return the *same* key names, not e.g. `id` vs `node_id`.
- **JSONB ordering.** Postgres JSONB does **not** preserve insertion order; `json.dumps` in SQLite does. Since the comparator only checks keys, not order of dict items, this is fine — but if a nested dict becomes a keyed lookup in a list, element order matters and you'll need `sorted(...)` normalization.
- **`test_pg_dispatch.py` shows you don't need real PG for dispatch tests**, but *this* task explicitly requires real Postgres (`DATABASE_URL`) because the whole point is exercising the actual storage paths. The existing `skip_no_pg` marker (`conftest.py` L11) should be applied to the new collection.

## Gaps in the observations

Before implementing, read:
- `reasons/api.py` — contains the actual dispatch (`_pg_dispatch`, `export_markdown`, …) and the SQLite-side wrapper that produces dict output. That wrapper *is* the thing being compared.
- `reasons/network.py` — the `Network` object whose methods the SQLite path calls.
- `tests/test_storage.py` (if it exists) — the existing SQLite-specific spec to see what keys are currently asserted.
- The rest of `reasons/pg.py` (only lines 0-400 shown of 3736) — specifically `show_node`, `search`, `get_status`, `list_nodes`, `list_gated`, to catalog the exact key sets that need mirroring.

## Topics to Explore

- [file] `reasons/api.py` — The SQLite↔PG dispatch layer; the SQLite side of the API being compared lives here and isn't in the observations.
- [file] `reasons/network.py` — The in-memory `Network` model that the SQLite path mutates between `Storage.load` and `Storage.save`; sets up which methods the new fixture must expose.
- [function] `reasons/storage.py:Storage.save` — Whole-network delete-and-rewrite strategy; the reason every SQLite parity test needs its own `tmp_path` DB.
- [function] `reasons/pg.py:PgApi.show_node` — The output whose key set the SQLite path must match; catalog `id`, `truth_value`, `justifications`, `dependents`, `metadata`, etc.
- [general] `jsonb-vs-json-shape-parity` — How Postgres JSONB round-tripping and SQLite `json.dumps`/`json.loads` might produce differing nested dict shapes for `metadata`.

## Beliefs

- `pg-api-add-node-returns-premise-count` — `PgApi.add_node` returns a dict with `node_id`, `truth_value`, `type`, and `premise_count` keys (seen in `reasons/pg.py`, `add_node` return block).
- `pg-api-retract-returns-changed-sets` — `PgApi.retract_node` returns `{"changed": [...], "went_out": [...], "went_in": [...]}`; the SQLite path must produce the same top-level keys for parity.
- `sqlite-storage-uses-whole-network-rewrite` — `Storage.save()` deletes all `nodes`, `justifications`, `nogoods`, and clears `node_tags`/`node_sources` before re-inserting (`reasons/storage.py` save body), so each SQLite fixture instance must be fresh.
- `pg-fixture-skipped-without-database-url` — `tests/conftest.py` sets `skip_no_pg = pytest.mark.skipif(not pg_available, ...)` where `pg_available = bool(os.environ.get("DATABASE_URL"))`; all parity tests must inherit this skip.
- `no-existing-backend-comparison-tests` — A grep for `sqlite|postgres|SQLite|Postgres|key set|keys()|nested|shape` across the test suite returns zero matches, so this task introduces the first parity assertions.
