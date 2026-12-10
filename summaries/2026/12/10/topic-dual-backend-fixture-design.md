---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: To add the parity tests you'd need a parametrized `api` fixture in `tests/conftest.py` that yields either a `Storage`-backed adapter or `PgApi`; explore how that adapter should abstract load/save vs. per-node ops.

# Adding a parametrized `api` fixture

## What the codebase already gives you

Today there are three layers to consider:

1. **`tests/conftest.py`** already declares a `pg_api` fixture (lines 47–71) that hand-cleans a `PgApi` instance in its teardown, plus a `skip_no_pg` marker (line 44) gated on `DATABASE_URL`. There is **no** parametrized `api` fixture yet.

2. **`reasons/api.py`** is already the real "adapter." Every function takes either `db_path` **or** `pg_conninfo`/`domain_id`, and branches in the first few lines:
   - `if pg_conninfo: return _pg_dispatch(pg_conninfo, domain_id, "add_node", ...)` (e.g., inside `add_node`).
   - Otherwise the SQLite path opens `_with_network(db_path, write=True)`, mutates a `Network`, and `Storage.save()`s the whole thing on `__exit__`.

3. **`reasons/storage.py`** implements the load/save model:
   - `Storage.load()` (≈ line 380) rebuilds a full `Network`.
   - `Storage.save(network)` (≈ line 245) deletes and rewrites every table.

4. **`reasons/pg.py`** explicitly **does not** have a load/save model. Its module docstring says so ("Each operation is a SQL transaction — no full-network load/save"). `PgApi` exposes per-operation methods: `add_node`, `add_justification`, `retract_node`, `assert_node`, `what_if_retract`, etc. Each commits on its own.

So the "adapter" you need for parity tests is **already `reasons/api.py`** — the question is whether tests should exercise that adapter or try to build a *second* adapter that pretends `PgApi` supports `load`/`save`.

## The core mismatch

| | `Storage` path | `PgApi` path |
|---|---|---|
| Granularity | Whole-network load → mutate → save | One SQL transaction per op |
| Entry point | `_with_network(db_path)` context manager (`api.py`, ≈ lines 140–200) | `_pg_dispatch(pg_conninfo, domain_id, "method", **kw)` (≈ line 210) |
| Caching | `_network_cache` keyed by `(db_path, mtime)` (visible in `_with_network`) | None |
| Has `load()`/`save()` | Yes | **No** — deliberately |
| Multi-tenant | One DB file per test | `domain_id` scopes rows within shared tables |

That last row is the crux of the design question you're asking: *how should the adapter abstract load/save vs. per-node ops?*

## The two plausible adapter shapes

### Shape A — "pass-through kwargs" (recommended)

The parametrized fixture yields the **backend kwargs** for `api.py`, not a wrapped object:

```python
# tests/conftest.py
@pytest.fixture(params=["sqlite", "pg"])
def api(request, tmp_path):
    if request.param == "sqlite":
        from reasons import api
        db_path = str(tmp_path / "parity.db")
        api.init_db(db_path=db_path)
        yield {"db_path": db_path}
        return

    if not pg_available:
        pytest.skip("DATABASE_URL not set")
    from reasons.pg import PgApi
    domain_id = str(uuid.uuid4())
    pg = PgApi(os.environ["DATABASE_URL"], domain_id)
    pg.init_db()
    try:
        yield {"pg_conninfo": os.environ["DATABASE_URL"],
               "domain_id": domain_id}
    finally:
        pg.conn.rollback()
        with pg.conn.cursor() as cur:
            for table in ("rms_propagation_log", "rms_justifications",
                          "rms_nogoods", "rms_network_meta", "rms_nodes"):
                cur.execute(f"DELETE FROM {table} WHERE domain_id = %s",
                            (domain_id,))
        pg.conn.commit()
        pg.close()
```

Tests then use the **same `api.py` call across both variants**:

```python
def test_retract_cascades(api):
    api.add_node("a", "Premise A", **api)
    api.add_node("b", "Derived B", sl="a", **api)
    result = api.retract_node("a", **api)
    assert set(result["changed"]) == {"a", "b"}
```

Note the small import cycle trick: the fixture imports `reasons.api` locally so the test module can `from reasons import api` at top level without ordering issues.

**Why this is the right layer:** every backend difference (transaction scope, caching, `_with_network` reloads, PG-only `_pg_dispatch`) is inside `reasons/api.py`. Testing at that boundary is exactly what "parity" means for the CLI and LangGraph callers — they see only `api.<fn>(**backend_kwargs)`.

### Shape B — "fake load/save on `PgApi`" (avoid)

You could try to build an adapter class that has `.load()` and `.save()` for both backends. On the SQLite side it's trivial (`Storage(db_path).load()`, `.save(net)`); on the PG side you would have to:

1. Reconstruct a full `Network` by calling `export_network` or by hand-querying each table (expensive — `_collect_what_if_results` in `pg.py` already shows this pattern for a single op).
2. Diff the incoming `Network` against the last materialized snapshot and issue per-node `PgApi` calls — essentially reimplementing `Storage.save` on top of a per-op API.
3. Accept that two of those steps have *no correct answer* for concurrency (you'd be doing optimistic loads with no lock).

This is a lot of adapter code that exists **only to please the tests**, and it would introduce failure modes (missed diffs, race conditions) that hide real parity gaps instead of surfacing them. The codebase deliberately chose per-op transactions in `pg.py` (see the docstring); a test adapter that papers over the difference is testing the adapter, not the product.

**The takeaway:** *load/save vs. per-node* is a real divergence; the adapter should abstract it by living at `api.py`'s function boundary, not by re-creating a `load()/save()` pair over `PgApi`.

## Where the adapter must *not* hide differences (parity gaps to expose)

Look at what `api.py` already does that will make some "parity" tests fail or skip, and use those as explicit parity assertions:

1. **`any_mode` is unsupported on PG.** `add_node` and `add_justification` both `raise NotImplementedError("any_mode is not supported with PostgreSQL")` in the PG branch. Parity tests must either skip that param or assert the raise.

2. **`premise_count` means different things.** SQLite returns `max(len(j.antecedents) for j in justifications)` — i.e., the maximum antecedent arity of *this node's* justifications. `PgApi.add_node` returns the count of nodes in the domain that have **no** justifications — a network-wide premise count. This is a real semantic difference worth a dedicated parity test with a tightened assertion (probably "SQLite should match PG" is the goal).

3. **`type` field diverges.** SQLite returns `"SL"`/`"CP"`/`"premise"`. `PgApi.add_node` returns `"premise"` if there are no justifications, otherwise the generic `"derived"`. Same fix-up question.

4. **SQLite-only helpers used by `api.py`.** `_get_node_tags`, `_filter_by_tags`, and `_fts_search` open `sqlite3.connect(db_path)` directly. Any test that reaches them with a PG backend will either throw or silently pick up `DEFAULT_DB`. Either (a) skip those parity cases for now with a marker, or (b) file them as known gaps. Either way, they are the highest-signal first parity tests because they show where the "adapter" is *not* uniform.

5. **FTS semantics differ.** SQLite uses `nodes_fts` with `porter unicode61`; PG (`pg.py` `INDEXES`) uses `to_tsvector('english', text)`. Even after the helper methods are unified, `search()` results can diverge (porter vs. English stemmer, hyphen tokenization — recall `test_porter_stemming` and the `tokenchars` migration test in `test_api.py`). Search parity needs its own fixture or its own caveat.

6. **Cache behavior.** `_with_network` caches reads by `(db_path, mtime)`; PG has no cache. Tests like `test_store_with_old_fts_table_is_migrated` mutate SQLite directly; those can only run on the SQLite variant. Leave them in `test_api.py` with the existing `db_path` fixture and don't move them into the parametrized parity suite.

## How to keep the existing tests whole

- **`db_path` fixture** (`tests/test_api.py`, lines ~7–11): keep for SQLite-only behavior (init/force/refuse, FTS migrations, `propagate` after direct `Storage` mutation, `_network_cache` semantics).
- **`pg_api` fixture** (`tests/conftest.py`, lines 47–71): keep for direct `PgApi` unit tests — e.g., anything that pokes `_collect_what_if_results`, `_find_dependents`, `_inherit_access_tags`, which have no `api.py` equivalent.
- **New `api` fixture** (parametrized): the home for parity tests that exercise the `api.py` contract end-to-end. Put them in a new `tests/test_parity.py` so the SQLite-void still runs fast without PG installed, and the PG variant is opt-in via `DATABASE_URL`.

## Cleanup considerations specific to this codebase

- Mirror the existing `pg_api` cleanup block exactly — the `rms_propagation_log → rms_justifications → rms_nogoods → rms_network_meta → rms_nodes` order respects FKs, and rolling back before delete avoids poisoning subsequent tests (`tests/conftest.py`, lines 58–68).
- Use `tmp_path` for SQLite so the strict `pytest_sessionfinish` root-file check (`conftest.py`, lines 18–40) stays green.
- Parametrized fixture ordering: the `sqlite` variant should always run; when `DATABASE_URL` is unset, the `pg` variant should `pytest.skip` **inside** the fixture body (not via decorator) so you get two fixture instances and see the skip reason in the summary—matching the style of `pg_api`.

## Topics to Explore

- [function] `reasons/api.py:_with_network` — The whole-network load/save path that `Storage`-backed calls ride on; the caching and pubsub side effects here are what an adapter at a lower layer would have to reimplement.
- [file] `reasons/pg.py` — Per-op transactional methods; scanning `retract_node`, `assert_node`, `_collect_what_if_results` shows what "per-node" really means and rules out a clean `load()/save()` shim.
- [function] `reasons/api.py:_pg_dispatch` — The single seam where every dual-backend `api.py` function diverges; it's the natural place to add a small instrumentation hook when you start counting parity tests.
- [file] `tests/test_pg_dispatch.py` — Pattern reference for testing the dispatch layer with `unittest.mock.patch("reasons.pg.PgApi")`; the parity suite will supersede some of these by exercising real PG.
- [general] `parity-gap-fts-and-tags` — The three SQLite-only helpers (`_get_node_tags`, `_filter_by_tags`, `_fts_search`) are the biggest first obstacles to uniform parity; a short design doc on how they map to `pg.py`'s GIN indexes will save rework later.

## Beliefs

- `api-fixture-should-yield-backend-kwargs` — A parametrized fixture that yields `{"db_path": ...}` vs `{"pg_conninfo": ..., "domain_id": ...}` lets tests call `reasons.api.<fn>(**fixture)` unchanged, because every function already branches on `pg_conninfo` at its top.
- `storage-owns-load-save-pgapi-does-not` — `Storage` (reasons/storage.py) implements `load()`/`save()` over a whole `Network`, while `PgApi` (reasons/pg.py) deliberately exposes per-operation methods with no `load()`/`save()`, as stated in its module docstring.
- `api-py-is-the-parity-adapter` — `reasons/api.py` already dispatches to either `_with_network(db_path, write=...)` or `_pg_dispatch(...)` for every public function, so it is the only layer where parity can be tested without writing a second adapter.
- `any-mode-raises-notimplemented-on-pg` — `add_node` and `add_justification` in `reasons/api.py` explicitly raise `NotImplementedError("any_mode is not supported with PostgreSQL")` before dispatch, so parity tests must skip or assert that branch.
- `conftest-pg-api-fixture-cleans-by-domain-id` — The existing `pg_api` fixture (tests/conftest.py lines 47–71) deletes rows from `rms_propagation_log`, `rms_justifications`, `rms_nogoods`, `rms_network_meta`, and `rms_nodes` filtered by `domain_id`, and this cleanup must be replicated by any parametrized PG variant.
- `add-node-type-and-premise-count-diverge` — The SQLite branch returns `"type"` as `"SL"`/`"CP"`/`"premise"` and `"premise_count"` as the max antecedent arity, whereas `PgApi.add_node` returns `"premise"`/`"derived"` and a network-wide count of premise nodes; parity tests must reconcile or explicitly assert the difference.
