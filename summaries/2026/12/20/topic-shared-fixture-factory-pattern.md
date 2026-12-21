---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Decide whether the fixture should yield raw dicts or a callable whose defaults come from the real `export_network()` contract.

# Raw dicts vs. callable fixture for `export_network`

## Recommendation

Build the fixture as a **callable whose defaults are produced by calling the real `export_network()`**, with per-test overrides. Raw dicts are the wrong default here, though they're fine as the *override* material. Here's the reasoning against the observations.

## What the observations establish about the contract

1. **The contract lives in exactly one place**: `export_network` at `reasons/api.py:1886`, with signature `def export_network(visible_to: list[str] | None = None, db_path: str = DEFAULT_DB, ...)`. It also dispatches to PostgreSQL at `reasons/api.py:1893` (`_pg_dispatch(pg_conninfo, domain_id, "export_network", ...)`), so one signature fronts two backends.

2. **The contract is parameterized, not a single dict.** `visible_to` filters the output by user (`reasons/api.py:1886`; the CLI threads it through at `reasons/cli.py:1078`). There is no canonical "the network dict" — there's a family of them indexed by visibility.

3. **The return shape is load-bearing across the codebase.** The grep found 128 references. The dict contains a `nodes` key mapping `node_id -> node data` (`reasons/cli.py:2811`), and at least eight modules consume exactly that shape, per their docstrings: `contradictions.py:128`/`:192`, `derive.py:447`, `repair.py:503`, `repair_premises.py:134`, `review.py:221`, `review_justifications.py:117`, `review_premises.py:134`.

4. **The contract has subtle, documented gaps.** `reasons/api.py:5326` says it plainly: *"Enrich nodes with dependents (export_network doesn't include them)"*. A hand-rolled fixture dict will not know this. A test author who helpfully adds a `dependents` field to fixture data would be testing against a shape the real function never emits — green tests over fictional inputs.

5. **There is no existing fixture to match.** The grep for export fixtures in tests returned zero matches, so we're setting precedent. The one fixture that exists — `pg_api` in `tests/conftest.py` — is instructive: it does *not* fake anything. It instantiates a real `PgApi`, seeds a unique `domain_id`, and deletes rows from the five `rms_*` tables on teardown. The repo's fixture philosophy is "real object, isolated state, cleanup."

## Why raw dicts lose

- **Drift risk scales with consumer count.** Every hand-written dict literal in a fixture is a second copy of the contract defined at `reasons/api.py:1886`. With ~10 consuming modules and 15+ internal call sites in `api.py` alone, the shape will change, and hand-rolled fixtures rot silently.
- **They can't express the parameter space.** A raw dict is one frozen point; `visible_to` means tests for visibility-sensitive consumers need the fixture to vary the output the way the real function does.
- **They bake in wrong assumptions** like the `dependents` gap at `reasons/api.py:5326`.

## Why the callable wins

- **Defaults stay honest for free.** If the fixture calls `export_network(db_path=<temp_db>)` on a seeded temp DB, its baseline automatically tracks the real contract — including omissions and future changes.
- **Overrides give the ergonomics of raw dicts anyway.** The consumers in `contradictions.py`, `derive.py`, `repair.py`, and the `review*` modules take `nodes` as a plain parameter and never call `export_network` themselves. Unit tests of those want *minimal* graphs, not realistic ones. A factory gives both: real-contract baseline plus surgical overrides.
- **It fits the repo's constraints.** `export_network` accepts an explicit `db_path`, and `export_network(db_path=db_path)` is used as a cheap read at many internal sites (`api.py:1748`, `:4902`, `:5016`, `:5072`, `:5207`, `:5598`...), so a per-test seed-and-read is affordable. The root-cleanliness guard in `conftest.py` (`pytest_sessionstart`/`pytest_sessionfinish`) forces the DB under `tmp_path` — never the checkout, and never `DEFAULT_DB`.

Sketch:

```python
@pytest.fixture
def make_network(tmp_path):
    db = str(tmp_path / "fixture.db")
    _seed_minimal_graph(db)  # through the public mutation API, not raw SQL
    def _make(visible_to=None, **overrides):
        data = api.export_network(visible_to=visible_to, db_path=db)
        data.update(overrides)
        return data
    return _make
```

Two hard rules for the callable: **always pass `db_path` explicitly** (the parameter defaults to `DEFAULT_DB`, which would read the repo's real database), and **never pass `pg_conninfo`** — that triggers the dispatch at `reasons/api.py:1893` and drags in the PG skip logic. PG parity is `pg_api`'s job, not this fixture's.

## What the observations don't tell us (honest gaps)

- The **full body of `export_network`** past `reasons/api.py:1886` — we see only the signature line and the dispatch line, so the complete key set of the returned dict (beyond `nodes`) is unknown.
- The contents of **`reasons/network.py`**. The `reasons_lib/network.py` shim re-exports it, which suggests the shape-building logic may live there. If a *pure* builder exists, the fixture's defaults could come from that instead of a DB round-trip — even better. This could change the recommendation's mechanics, though not its direction.
- Whether `_pg_dispatch` guarantees **shape parity** between the PG and SQLite branches.
- Which **mutation functions** seed the DB, i.e., how to build `_seed_minimal_graph` without raw SQL.

## Topics to Explore

- [function] `reasons/api.py:export_network` — Reading the full body past line 1886 reveals the complete return schema (all top-level keys and node fields) and how the SQLite branch assembles it.
- [file] `reasons/network.py` — The module re-exported by the `reasons_lib/network.py` shim; may expose pure shape-building helpers the fixture can default from without a database.
- [function] `reasons/api.py:_pg_dispatch` — Determines whether the PG branch guarantees shape parity with SQLite, which decides if the fixture can safely pin to the SQLite path only.
- [file] `reasons/contradictions.py` — Representative consumer of the `nodes` dict; its docstring at line 128 defines the minimal shape the fixture's overrides must be able to express.
- [general] `fixture-db-seeding` — Which public mutation functions create nodes and edges, so the fixture can seed its temp DB through the API rather than raw SQL.

## Beliefs

- `export-network-dispatches-to-pg` — `export_network` routes to PostgreSQL via `_pg_dispatch` when `pg_conninfo` is supplied; otherwise it reads the SQLite database at `db_path`, which defaults to `DEFAULT_DB` (`reasons/api.py:1886-1893`).
- `export-network-returns-nodes-keyed-by-id` — The dict returned by `export_network` contains a `nodes` key mapping `node_id` to node data (`reasons/cli.py:2811`; docstrings in `contradictions.py:128` and six other modules).
- `export-network-omits-dependents` — Nodes produced by `export_network` do not include dependents; callers such as `reasons/api.py:5326` enrich them after export.
- `export-network-parameterizes-on-visible-to` — The `visible_to: list[str] | None` parameter filters the exported network by user visibility, so there is no single canonical output dict (`reasons/api.py:1886`; `reasons/cli.py:1078`).
- `conftest-blocks-repo-root-artifacts` — `tests/conftest.py` fails the session (exit status `TESTS_FAILED`) if tests leave new entries in the repository root, so any fixture database must live under `tmp_path`.
