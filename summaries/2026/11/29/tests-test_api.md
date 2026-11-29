---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# File: tests/test_api.py

# `tests/test_api.py`

## Purpose

This is the **behavioral test suite for `reasons.api`** — the functional Python facade over the belief-network engine. Where the rest of the project has one `test_*.py` per module (`test_network.py`, `test_cluster.py`, …), this file exercises the **public API surface as a client would use it**: DB lifecycle, node CRUD, truth propagation, querying/search, gating, statistics, merge/sync, proposals, tags, sources, timestamps, and optional cluster/semantic behavior.

It is a **leaf node in the dependency graph** (nothing imports it) and its responsibility is to pin the *contract* of every public `api.*` function — return-dict shapes, error types, state transitions, and ordering guarantees — against an isolated temp SQLite DB.

## Key Components

### Fixtures

| Fixture | Scope / location | What it does |
|---|---|---|
| `db_path` (top-level) | `tmp_path` | Creates `test_reasons.db` in `tmp_path`, calls `api.init_db(db_path=p)`, returns the path. Nearly every test class depends on this for a clean DB. |
| `db_with_beliefs` | `TestListClusters` | Seeds 10 IN nodes (`in-0..9`) + 5 OUT nodes (`out-0..4` retroactively retracted) to test status filtering. |
| `db_with_similar` | `TestDeduplicateSemantic` | Seeds 3 semantically-similar/dissimilar beliefs for semantic dedup. |
| `skip_no_cluster` | module level | `pytest.mark.skipif` gated on `reasons.cluster.HAS_CLUSTER_DEPS`; used to skip `TestDeduplicateSemantic` when `sentence-transformers`/`scikit-learn` are absent. |

### Test classes (one per API feature)

The classes map almost 1:1 to `api.*` functions:

- **Lifecycle / truth**: `TestInitDb`, `TestAddNode`, `TestRetractNode`, `TestAssertNode`, `TestPropagate`, `TestEndToEnd`
- **Inspection**: `TestGetStatus`, `TestShowNode`, `TestExplainNode`, `TestGetStats`, `TestListNodesDepth`
- **Search**: `TestFtsSearch`, `TestOrSearch`, `TestRegexSearch`, `TestSearchPagination`, `TestNamesOnlyFormat`
- **Gating / constraints**: `TestAddNogood`, `TestListNogoods`, `TestListGated`
- **Sync**: `TestExportNetwork`, `TestMergeNetworks`, `TestSyncStatus`
- **Analysis**: `TestListNegative`, `TestListClusters`, `TestDeduplicateSemantic`
- **Supersession / preview**: `TestSupersedeWithText`, `TestWhatIfSupersede`
- **Proposals (worker-bee flow)**: `TestProposeRetraction`, `TestProposeSupersession`, `TestProposeAddition`, `TestProposeNogood`, `TestProposalTags`, `TestStoreLlmProposals`, `TestAcceptProposal`, `TestRejectProposal`, `TestWithdrawProposal`
- **Metadata**: `TestSetMetadata`, `TestLifecycleTimestamps`
- **Tags & sources (newer subsystems)**: `TestNodeTags`, `TestNodeSources`, `TestTagFiltering`, `TestExportImportTagsSources`

### Constants / helper imports inside tests

Tests reach into `reasons.api` internals where necessary:

- `api._fts_search(query, db_path)` — the FTS entry point whose *degree of relaxation* is asserted directly (`test_long_query_does_not_explode`).
- `api._fts_query(conn, terms)` — patched to count invocations.
- `api._with_network(db_path, write=True)` — used in `test_accept_nogood_missing_node` to forcibly delete a node from the store and simulate drift.
- `reasons.storage.Storage` — loaded directly to mutate `net.nodes["b"].truth_value` / `verified_at` in tests that need lower-level state manipulation (`TestPropagate`, `TestLifecycleTimestamps`).

## Patterns

1. **Class-per-feature / one-assertion-family-per-method.** Each `Test*` class groups all scenarios for one `api` function; method names read as behaviors (`test_retract_cascades`, `test_accept_drift_target_already_out`).

2. **`tmp_path` + per-test DB = strict isolation.** The `db_path` fixture always calls `init_db`, so no test ever observes another's state. Tests that need two networks spin up `db1`/`db2` locally (e.g. `TestMergeNetworks.test_adds_new_beliefs`).

3. **Mock at the boundary, not the API.** LLM and cluster calls are patched at `reasons.llm.invoke_model` / `reasons.cluster.list_clusters`, so the *orchestration* logic (batching, JSON parsing, prompt building, tag filtering) is exercised while external I/O is stubbed. Example: `test_visible_to` inspects `mock_llm.call_args[0][0]` to assert the secret text was **excluded from the prompt**.

4. **Round-trip tests.** `export → json.dump → import_json` (and `merge_networks`) are tested for byte-identical truth, timestamps, tags, and sources (`TestExportImportTagsSources`, `TestLifecycleTimestamps`).

5. **Optional-dependency gating** via `skip_no_cluster` so the suite runs without ML wheels.

6. **Dict-return assertion style.** Almost every test asserts on the returned `dict` rather than inspecting the DB — the return shape *is* the contract.

## Dependencies

**Imports (what it pulls in):**
- `pytest`, `unittest.mock.patch` / `patch as mock_patch`
- `json` (imported locally inside tests that write JSON)
- `datetime.datetime, timezone`
- `from reasons import api`
- `from reasons.storage import Storage`
- `from reasons.api import _fts_search, _fts_query`
- `from reasons.cluster import HAS_CLUSTER_DEPS` (wrapped in try/except ImportError)
- Referenced via dotted string only: `reasons.llm.invoke_model` (patched), `reasons.cluster.list_clusters` (patched)

**Imported by:** nothing — it is a terminal test module.

## Flow

A representative test execution (`TestRetractNode.test_retract_cascades`):

1. `db_path` fixture → `api.init_db(db_path=...)` returns `{"created": True}`.
2. `api.add_node("a", "Premise A", db_path=path)` → inserts premise, truth `IN`, type `premise`.
3. `api.add_node("b", "Derived B", sl="a", db_path=path)` → inserts SL node justified by `a`, truth `IN`.
4. `api.retract_node("a", db_path=path)` → marks `a` OUT, runs truth propagation, which cascades OUT to dependents → returns `{"changed": {"a","b"}}`.
5. Assertion: `set(result["changed"]) == {"a","b"}`.

The **proposal flow** is the most important multi-step one:

1. `propose_retraction(target, ...)` → computes impact (via `what_if`-style preview) and writes a `pending` proposal row; **does not change truth**. Also auto-**stales** any prior *same-action* pending proposal for the same target.
2. `accept_proposal(id)` → re-checks drift; if target still matches the snapshot, applies the action and marks `accepted`; otherwise marks `stale`, returns `{"applied": False, "status": "stale"}`.
3. `show_proposal(id)` → returns snapshot, tags, status, resolver.

**Search flow** (`api.search`):
- Long queries are split into terms; `_fts_search` progressively relaxes (drops terms) with a bounded number of `_fts_query` calls (`test_long_query_does_not_explode` caps at 51).
- Stop words are filtered; all-stop-word queries fall back to the raw query; single-char terms yield `[]`.
- `depth=N` expands the result set to include antecedents up to N hops (`test_depth_1/2/0`).

## Invariants

- **Truth is binary `IN`/`OUT`.** `retract` sets OUT; `assert` sets IN. Adding a node with an existing id raises `ValueError`; retracting a missing node raises `KeyError`.
- **Cascade semantics:** retracting a premise marks all transitive dependents OUT; asserting it restores them (`test_retract_cascades`, `test_assert_restores`, `TestEndToEnd`).
- **Idempotent transitions return empty `changed`:** retracting an already-OUT node or asserting an already-IN node yields `changed == []`, not an error.
- **`propagate` reconciles externally-broken state:** it re-derives truth from justifications and reports what changed (`test_with_changes`).
- **`retracted_at` is only set for the explicitly retracted node**, never for cascade dependents (`test_cascade_does_not_set_retracted_at_on_dependents`); `assert_node` clears it.
- **Proposals never mutate the network** until accepted; `what_if_supersede` and `dry_run` merge never mutate.
- **Auto-id increments** are deterministic: `a-v2`, `a-v3` when earlier versions exist.
- **Proposal id format:** `prop-{target}-{action}-{n}` (e.g. `prop-a-retract-1`); only *same-action* proposals auto-stale each other (`test_different_actions_dont_stale_each_other`).
- **`add_nogood` id format:** `nogood-{n1}-{n2}`.
- **Explain cycle detection is path-based, not visited-set-based:** a diamond DAG (`root→left/right→top`) must *not* report "circular" (`test_explain_diamond_no_false_circular`), while a genuine cycle must.
- **`_fts_search` combination cap:** ≤ 51 `_fts_query` invocations for a 20-term query.
- **Tags are namespaced `prefix:value`** (`topic:`, `access:`, `status:`, `origin:`, `priority:`, `stream:`); `access_tags` on `add_node` are migrated to `access:*` tags. Tag lists are stored **sorted**.
- **Sources survive retract/assert** and are not duplicated by repeated save (`test_sources_no_duplication_after_save`).

## Error Handling

| Condition | Behavior asserted |
|---|---|
| `init_db` on existing DB | `FileExistsError` unless `force=True` |
| add duplicate node id | `ValueError` |
| `show_node` / `retract_node` / `set_metadata` / `add_tags` / `add_source` on missing id | `KeyError` |
| `merge_networks` on missing file | `FileNotFoundError` |
| invalid regex in `search(regex=True)` | `ValueError` |
| `propose_*` on already-OUT target | `ValueError` matching `"already OUT"` |
| `propose_addition` / supersede collision on new id | `ValueError` matching `"already exists"` / `"already exists"` |
| `propose_nogood` with < 2 nodes | `ValueError` matching `"at least 2"`; missing node → `KeyError` `"not found"` |
| `accept/reject/withdraw` on non-pending proposal | `ValueError` matching `"not pending"` |
| `accept_proposal` when target drifted (already OUT / deleted / id collision) | **No exception** — returns `{"applied": False, "status": "stale"}` and flips proposal to `stale` |
| `list_negative` when `invoke_model` raises `FileNotFoundError` (no `claude` CLI) | Propagates (not swallowed) |
| `list_negative` with malformed / non-JSON LLM response | Returns `count == 0` (graceful degradation) |
| `list_negative(skip_llm=True)` | Never calls LLM, uses heuristic matches only |

The general philosophy: **state-transition errors raise typed exceptions up front**, but **races/drift at accept time are resolved by returning a `stale` status** rather than raising.

## Topics to Explore

- [file] `reasons/api.py` — The module under test; every function signature and return dict asserted here originates from it.
- [function] `reasons/api.py:explain_node` — The path-based cycle detection that makes diamond DAGs pass while true cycles fail; worth reading to confirm the algorithm.
- [function] `reasons/api.py:_fts_search` — The progressive-relaxation + capped-combination search behind `TestFtsSearch`; the 51-call cap and stop-word/porter behavior live here.
- [file] `reasons/storage.py` — `Storage.load()` / `.save()` used directly by `TestPropagate` and `TestLifecycleTimestamps` to manipulate low-level state; defines how truth/timestamps/tags persist.
- [general] `proposal-workflow` — The propose→drift-check→accept/reject/withdraw lifecycle and auto-staling semantics, which recur across many test classes and are the most subtle contract in the suite.

## Beliefs

- `init-db-requires-force-for-existing` — `api.init_db` raises `FileExistsError` on an existing DB path and only overwrites when `force=True`.
- `retract-causes-transitive-out` — Retracting a premise marks every transitive dependent OUT and returns the full set in `changed`.
- `proposals-do-not-mutate-until-accepted` — `propose_*`, `what_if_supersede`, and `merge_networks(dry_run=True)` leave node truth values and counts unchanged.
- `accept-proposal-stales-on-drift` — When the target state changed after a proposal was made, `accept_proposal` returns `{"applied": False, "status": "stale"}` instead of raising.
- `cascade-preserves-dependents-retracted-at` — Only the explicitly retracted node receives a non-empty `retracted_at`; cascade dependents keep `retracted_at == ""`.
- `search-depth-expands-to-antecedents` — `api.search(depth=N)` includes up to N hops of justification antecedents, with `depth=0` disabling expansion.
