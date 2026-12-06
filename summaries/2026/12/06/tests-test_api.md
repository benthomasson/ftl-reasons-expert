---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# File: tests/test_api.py

# `tests/test_api.py` — Explanation

This is the comprehensive test suite for `reasons/api.py`, the functional (non-class, function-based) Python interface to the belief network. It exercises essentially every public function in `api.py` and pins down the behavioral contract a downstream caller (CLI, MCP server, LLM workers) can rely on.

## Purpose

`reasons/api.py` is a thin, thread-agnostic wrapper over `reasons/storage.py` and the belief-network algorithms (retraction cascade, propagation, nogoods, FTS, clustering, proposals). `tests/test_api.py` is the guardrail for that contract:

- Verifies CRUD on nodes (`add_node`, `retract_node`, `assert_node`, `supersede`, `supersede_with_text`).
- Verifies derived-state transitions (`propagate`, cascade retraction, restoration).
- Verifies read surfaces (`show_node`, `get_status`, `list_nodes`, `get_stats`, `get_log`, `get_belief_set`, `explain_node`, `list_gated`, `list_nogoods`).
- Verifies full-text search semantics, including a **backwards-compatibility migration test** for the FTS5 tokenizer.
- Verifies the proposal workflow (propose → accept/reject/withdraw, with staleness and drift).
- Verifies schema-evolution behavior for tags/sources and concurrent-merge workflows.
- Acts as a regression net for edge cases (diamonds vs. circular refs, empty DBs, malformed LLM output, unknown IDs).

The suite is the de-facto specification of `api.py`'s return-dict shapes — everything from `{"created": True}` to `{"cluster_ids": ...}` to `{"new_in_db": []}` is asserted here.

## Key Components

### Fixtures

- **`db_path` (module-level)**: `tests/test_api.py:11-15` — creates a fresh SQLite DB in `tmp_path` and calls `api.init_db(db_path=p)`. Every test class that needs a DB depends on it.
- **`TestSupersedeWithText.db_path`**, **`TestWhatIfSupersede.db_path`**, **`TestProposeRetraction.db_path`**, etc. — local overrides that pre-seed `a`, `b`, and `derived-ab` (a node derived from both) so cascade tests have a dependent in place.
- **`TestListClusters.db_with_beliefs`**: seeds 10 IN + 5 OUT nodes to test status filtering before `reasons.cluster.list_clusters`.
- **`TestDeduplicateSemantic.db_with_similar`**: two near-duplicate texts + one distinct text, for semantic clustering.
- **`skip_no_cluster`** (`tests/test_api.py:2142-2146`): `pytest.mark.skipif` on `HAS_CLUSTER_DEPS`, so the heavy `sentence-transformers` / `scikit-learn` tests are skipped in lightweight environments.

### Test classes (grouped by API surface)

| Class | Targets |
|---|---|
| `TestInitDb` | `init_db` — creation, refusal on existing, `force=True` |
| `TestAddNode` | `add_node` — premise vs. justification, duplicate rejection |
| `TestRetractNode` / `TestAssertNode` | cascade semantics, idempotency, missing IDs |
| `TestPropagate` | re-derive OUT nodes that should be IN |
| `TestGetStatus` / `TestShowNode` / `TestExplainNode` / `TestGetStats` | read-side projections |
| `TestAddNogood` / `TestListNogoods` / `TestGetBeliefSet` | contradictions and belief set |
| `TestListNodesDepth` | `min_depth` / `max_depth` / `label` filtering |
| `TestFtsSearch` | full-text search, stemming, hyphenation, pagination, **migration** |
| `TestListGated` | `unless=` gates (blockers) semantics |
| `TestExportNetwork` / `TestMergeNetworks` / `TestSyncStatus` | file-based fan-in/fan-out |
| `TestListNegative` | keyword filter + LLM classification (mocked) |
| `TestSupersedeWithText` / `TestWhatIfSupersede` | versioned text replacement, dry-run |
| `TestSetMetadata` | key/value metadata overwrite |
| `TestListClusters` / `TestDeduplicateSemantic` | clustering surfaces |
| `TestLifecycleTimestamps` | `created_at` / `updated_at` / `reviewed_at` / `verified_at` / `retracted_at` |
| `TestProposeRetraction` / `TestProposeSupersession` / `TestProposeAddition` / `TestProposeNogood` | proposal creation, staleness-on-newer, invalidation |
| `TestAcceptProposal` / `TestRejectProposal` / `TestWithdrawProposal` | apply/ignore/withdraw, drift detection |
| `TestProposalTags` | tag filter and sort order |
| `TestStoreLlmProposals` | LLM proposal → `api.propose_*` translation, skipping invalid |
| `TestOrSearch` | `A|B` operator, rank-merge |
| `TestRegexSearch` | `regex=True` path |
| `TestNamesOnlyFormat` / `TestSearchPagination` / `TestStatusPagination` | formatting and pagination contracts |
| `TestNodeTags` / `TestNodeSources` / `TestExportImportTagsSources` / `TestTagFiltering` | tag/source schema, migrations, filtering |

### Notable helper-level assertions

- **`_fts_search`** is imported directly (`from reasons.api import _fts_search`) and tested against raw SQLite in `test_store_with_old_fts_table_is_migrated`. That test deliberately rebuilds `nodes_fts` using the old `tokenize="porter unicode61 tokenchars '-_'"` definition, then calls `Storage(db_path).close()` to trigger migration, and asserts (a) `tokenchars` no longer appears in the table DDL, and (b) the index was rebuilt from the parsed text.
- **`_fts_query`** is wrapped with `mock_patch` in `test_long_query_does_not_explode` — enforcing that a 20-term query causes ≤51 `_fts_query` calls (i.e., progressive relaxation is bounded).
- **`_merge_ranked`** is unit-tested directly: `[["a","b"],["b","c"]] → ["b","a","c"]` proves "best position, then more matches, then earlier alternative" tie-breaking.
- **`api._with_network`** is used by `TestProposeNogood.test_accept_nogood_missing_node` to forcibly delete a node after a proposal is filed, to test drift detection.

## Patterns

1. **Arrange–Act–Assert with a shared DB fixture.** Nearly every test is: `init_db` (or `db_path`), `add_node(...)`, invoke target, assert.

2. **Fixture as factory.** `db_path` accepts `tmp_path` from pytest and returns a string path — every test gets a *fresh* DB. Long-lived state lives only inside a test.

3. **Public-API-only assertions.** Except for `_fts_search` / `_fts_query` / `_merge_ranked` / `Storage`, all assertions go through `api.*` return values. This keeps the tests stable against internal refactoring.

4. **Mock boundaries, not internals.** LLM calls are patched at `reasons.llm.invoke_model` (not at `api.list_negative`), so batching, JSON parsing, and ID validation are exercised end-to-end. Clustering is patched at `reasons.cluster.list_clusters` (not the API) so filter logic in `api.list_clusters` is tested in isolation.

5. **Optional-dependency gating.** `skip_no_cluster = pytest.mark.skipif(not HAS_CLUSTER_DEPS, ...)` is the convention the repo uses for heavy ML deps. Every semantic-dedup test is a member of the decorated class.

6. **File-based end-to-end flows.** `TestMergeNetworks` / `TestSyncStatus` / `TestExportImportTagsSources` all write JSON to `tmp_path`, then re-read it — verifying that `export_network` and `import_json` are round-trip compatible.

7. **Star-import of state via `Storage`.** For low-level invariants (e.g., directly setting a node's `truth_value` to `OUT` to force a repair scenario in `TestPropagate.test_with_changes`), the tests import `Storage`, load the network, mutate, save, and close. This is a controlled escape hatch from the public API.

8. **Ordering invariants encoded explicitly.** E.g., `test_pipes_interleave_alternatives_by_rank` asserts exact ID order `["zz-heavy", "yy-heavy", "aa-light", "bb-light"]` — pinning the "round-robin by rank, best position first" merge strategy.

9. **Proposal lifecycle as a small state machine.** Tests cover `pending → accepted`, `pending → rejected`, `pending → withdrawn`, `pending → stale` (superseded by a newer proposal or by drift), and `pending → stale` (add-node-already-exists, new-id-collision).

## Dependencies

### Imports used by this file

- `pytest` — fixtures, `pytest.raises`, `pytest.mark.skipif`.
- `unittest.mock.patch` / `patch as mock_patch` — patching `reasons.llm.invoke_model` and `reasons.api._fts_query` / `reasons.cluster.list_clusters`.
- `json` — round-tripping `export_network()` output.
- `sqlite3` — direct DB manipulation in the FTS migration test.
- `from reasons import api` — the system under test.
- `from reasons.storage import Storage` — low-level access to force states (`test_with_changes`, `test_verified_at_preserved_through_export_import`).
- `from reasons.api import _fts_search, _fts_query, _merge_ranked` — internal units tested directly.
- `from reasons.cluster import HAS_CLUSTER_DEPS` — capability flag for skipif.
- `from datetime import datetime, timezone` — set `verified_at` in the timestamp-preservation test.

### What depends on this file

- Nothing in the codebase imports it; test discovery picks it up via `pytest`, and `tests/__init__.py` makes it a package.
- `pyproject.toml` is where pytest discovery is configured.

### Transitive dependencies exercised

- `reasons/api.py` → `reasons/storage.py` → `sqlite3` → SQLite's `fts5` + `porter` tokenizer.
- `reasons/api.py` → `reasons/llm.py` → external `claude` CLI (mocked).
- `reasons/api.py` → `reasons/cluster.py` → `sentence-transformers` / `scikit-learn` (skipped if absent).

## Flow

The control flow for a typical test is:

```
pytest            →  collects TestXxx
                  →  creates tmp_path
                  →  fixture db_path runs api.init_db(db_path=str(tmp_path/"test_reasons.db"))
                  →  test body: api.add_node("a", "Premise A", db_path=db_path)
                  →  api.<method_under_test>(..., db_path=db_path)
                  →  asserts on returned dict / list / raised exception
                  →  tmp_path is cleaned up
```

**State transitions of a node** (as encoded by the tests):
- fresh `add_node` → `truth_value == "IN"`, type `"premise"` (no `sl`) or `"SL"` (`sl` provided).
- `retract_node(id)` → truth to `"OUT"`, sets `retracted_at`, returns `{"changed": [...]}` including cascaded dependents.
- `assert_node(id)` → back to `"IN"`, clears `retracted_at`, returns `{"changed": [...]}` including cascaded restorations.
- `propagate()` → re-derives OUT nodes whose antecedents are all IN again (after a direct `Storage.save` desync).
- `supersede_with_text` → old node OUT, new node IN with copied `access_tags` metadata.
- `propose_*` → creates a proposal row; no truth change.
- `accept_proposal` → applies the proposal *if* node state still matches the proposal's snapshot; otherwise marks it `"stale"` and returns `applied=False`.

**Proposal flow** (`TestProposeRetraction` etc.):

```
propose_retraction(target)           → status: pending, stales older same-target/action proposals
       ├── accept_proposal(id)       → applies; if state drifted → status: stale
       ├── reject_proposal(id)       → status: rejected, no truth change
       └── withdraw_proposal(id)     → status: withdrawn, no truth change
```

**Search flow** (`TestFtsSearch` / `TestOrSearch` / `TestRegexSearch`):

- Normal path: tokenize natural-language query → drop stop words → `_fts_search` (porter stemmed) → progressive relaxation over `_fts_query` calls (bounded by ≤51 in `test_long_query_does_not_explode`).
- `A|B` path: split on `|`, run each independently, `_merge_ranked` interleaves by rank.
- `regex=True` path: bypass FTS, compile as case-insensitive regex against `text`; invalid regex raises `ValueError`.

## Invariants

The tests enforce these rules of `api.py`:

1. **`init_db` never overwrites by accident.** `FileExistsError` unless `force=True` (`TestInitDb.test_refuses_existing`).
2. **Node IDs are unique.** `add_node` on a duplicate ID raises `ValueError` (`TestAddNode.test_add_duplicate_raises`).
3. **Missing IDs raise `KeyError`.** `show_node`, `retract_node`, `set_metadata`, `add_source`, `add_tags`, `propose_retraction`, etc. all surface `KeyError("...")` for unknown IDs.
4. **Retraction is a transitive closure.** `retract_node("a")` returns `{"changed": ["a", "b", "c"]}` when `b→a` and `c→b` justify (`TestEndToEnd.test_retract_and_restore_chain`).
5. **Idempotency.** Retracting an already-OUT node returns `{"changed": []}` (`test_retract_already_out`); asserting an already-IN node returns `{"changed": []}`.
6. **Proposals never mutate the network.** `propose_retraction` / `propose_supersession` / `propose_addition` / `propose_nogood` all leave `truth_value` untouched (`test_no_truth_change` in each class).
7. **One pending proposal per (target, action).** A newer proposal stales older ones on the same target+action; different actions do **not** stale each other (`TestProposeSupersession.test_different_actions_dont_stale_each_other`).
8. **Acceptance validates current state.** `accept_proposal` returns `{"applied": False, "status": "stale"}` when the target was retracted/deleted or the new ID was taken since proposal time (`TestAcceptProposal.test_drift_*`).
9. **Nogoods require ≥2 distinct existing nodes.** `propose_nogood(["x"])` raises `ValueError("... at least 2 ...")`; unknown IDs raise `KeyError("not found")`.
10. **`what_if_supersede` is read-only.** It never writes; `get_status` is identical before and after (`TestWhatIfSupersede.test_does_not_mutate_db`).
11. **Auto-generated IDs skip existing ones.** `a-v2` exists → next supersede produces `a-v3` (`test_auto_id_increments`).
12. **Timestamps are lifecycle-correct.** `created_at == updated_at` at creation; `retracted_at` set on retraction, cleared on assertion; cascade-retracted dependents do **not** get `retracted_at` (`test_cascade_does_not_set_retracted_at_on_dependents`); export/import round-trips all timestamps.
13. **Tags are ordered and idempotent.** `add_tags` twice with the same tag yields one entry; `list_proposals` returns proposals with sorted tag arrays (`test_tags_sorted`).
14. **Export preserves tags and sources.** `export_network` includes `tags` and `sources` per node; `import_json` rehydrates them (`test_round_trip_preserves_tags_and_sources`).
15. **FTS index auto-migrates from a legacy schema.** After `Storage(db_path).close()`, the old tokenizer is gone and previously-unmatched `deactivation` starts matching (`test_store_with_old_fts_table_is_migrated`).
16. **Search filters combine with AND.** Multiple tag filters (`topic` + `status`) all must match (`test_list_filter_by_topic_and_status`); within a facet, values OR (`test_list_filter_by_multiple_topics_or`).

## Error Handling

- **Expected exceptions are asserted via `pytest.raises`**, not swallowed:
  - `FileExistsError` — `init_db` on existing path.
  - `ValueError` — duplicate `add_node`, `propose_nogood(<2 nodes)`, `search(..., regex=True)` with bad pattern, `accept_proposal` / `reject_proposal` / `withdraw_proposal` on non-pending proposals, `propose_supersession` when `new_id` already exists.
  - `KeyError` — missing node/proposal lookups, including `propose_nogood(["x","missing"])`.
  - `FileNotFoundError` — `merge_networks` with a missing JSON file; also explicitly propagated up from `reasons.llm.invoke_model` in `test_claude_not_found_propagates`.
- **LLM output is treated defensively.** `TestListNegative` covers:
  - multiline JSON (`'[\n  "a",\n  "b"\n]'`),
  - prose with brackets before the JSON payload (`'Based on [analysis]... ["a"]'`),
  - total garbage (`"Sorry, I cannot do that."`) — returns `{"count": 0}`, no exception,
  - unknown IDs — silently filtered out,
  - `FileNotFoundError` from the `claude` CLI — **propagates** to the caller.
- **Batching is explicit.** `test_batching_large_set` (120 nodes) asserts exactly 3 `invoke_model` calls with the configured batch size.
- **Idempotency as non-error.** Re-retracting an OUT node or re-asserting an IN node returns `{"changed": []}` — no exception. This is the "no-op" contract.

## Topics to Explore

- [file] `reasons/api.py` — The system under test; this file's assertions describe its exact return-dict contract per function.
- [function] `reasons/api.py:_fts_search` — The FTS query builder whose progressive-relaxation bounds (`≤51` calls) and legacy-tokenizer migration are pinned by `TestFtsSearch`.
- [function] `reasons/api.py:accept_proposal` — Implements the drift detection logic (`applied: False / status: "stale"`) exercised by `TestAcceptProposal.test_drift_*`.
- [file] `reasons/storage.py` — Owns SQLite schema, FTS table, migration on load/close, and timestamp persistence; `Storage` is used directly in several tests to force states.
- [file] `reasons/cluster.py` — Provides `HAS_CLUSTER_DEPS` and `list_clusters`, which `TestListClusters` / `TestDeduplicateSemantic` patch/inspect.
- [general] `proposal-lifecycle` — The pending→accepted/rejected/withdrawn/stale state machine and one-pending-per-(target,action) invariant, which is only fully visible by reading the whole `TestPropose*` / `TestAccept*` / `TestReject*` / `TestWithdraw*` block together.

## Beliefs

- `init-db-refuses-existing-without-force` — `api.init_db` raises `FileExistsError` on an existing path unless `force=True`.
- `retraction-cascades-to-dependents` — `retract_node` returns `{"changed": [...]}` containing the transitive closure of justified dependents.
- `proposals-are-side-effect-free` — `propose_retraction` / `propose_supersession` / `propose_addition` / `propose_nogood` never mutate `truth_value`; only `accept_proposal` does.
- `one-pending-proposal-per-target-action` — Creating a newer pending proposal stales older ones on the same target with the same action, but not on different actions.
- `accept-proposal-is-drift-safe` — `accept_proposal` returns `{"applied": False, "status": "stale"}` when the target node or its proposed new ID changed since the proposal was filed.
- `fts-index-migrates-legacy-tokenizer` — Loading a DB with the old `tokenchars '-_'` FTS tokenizer rebuilds `nodes_fts` without `tokenchars`, restoring porter stemming matches.
- `llm-invocation-batches-fixed-size` — `list_negative` batches candidate beliefs and makes one `invoke_model` call per batch (120 candidates → 3 calls).
- `supersede-auto-id-skips-existing` — Auto-generated supersede IDs increment past already-taken suffixes (`a-v2` exists → next is `a-v3`).
