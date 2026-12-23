---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# File: tests/test_api.py

# `tests/test_api.py` — Executable Specification of the Functional API

## Purpose

This is the contract test suite for `reasons/api.py` — the functional, stateless Python API layered on top of the belief-revision engine. At ~45 test classes, it is the largest test file in the repo and functions as the **de facto executable specification** of the API surface: node lifecycle (`add_node`, `retract_node`, `assert_node`), truth-maintenance propagation, full-text search (FTS5), the proposal/review workflow, network merge/sync, tags/sources/metadata, and lifecycle timestamps.

The `TestEndToEnd` docstring explicitly ties it to `tests/test_network.py` ("same scenarios"), meaning engine semantics are re-verified *through* the API layer, not just at the engine level. A behavior change that passes `test_network.py` but breaks this file is an API regression, not an engine bug.

Note the repo has two parallel packages (`reasons/` and `reasons_lib/`); these tests bind to `from reasons import api`, so they pin the `reasons` package's contract.

## Key Components

### Fixtures

- **Module-level `db_path`** — creates a fresh SQLite DB via `api.init_db(db_path=p)` in `tmp_path` and returns the path string. Every API call threads `db_path` explicitly.
- **Class-level fixture shadowing** — `TestSupersedeWithText`, `TestWhatIfSupersede`, `TestProposeRetraction`, `TestProposeSupersession`, `TestProposeAddition`, `TestAcceptProposal`, `TestRejectProposal`, `TestWithdrawProposal` all redefine `db_path` and **skip `init_db` entirely** — they call `api.add_node(...)` directly on a nonexistent file. This documents a latent invariant: the storage layer auto-creates the schema on first write; `init_db` is for explicit, refusal-on-exists initialization.
- `TestListClusters.db_with_beliefs` — 10 IN nodes + 5 retracted nodes, used to verify status filtering passes the right node set downstream.

### Test-class taxonomy (by domain)

| Domain | Classes | Key contracts verified |
|---|---|---|
| DB lifecycle | `TestInitDb` | `created: True`; `FileExistsError` without `force=True` |
| Node CRUD / TMS | `TestAddNode`, `TestRetractNode`, `TestAssertNode`, `TestPropagate` | `truth_value` IN/OUT, cascade, idempotent re-retract (`changed: []`) |
| Introspection | `TestGetStatus`, `TestShowNode`, `TestExplainNode`, `TestGetStats`, `TestListGated`, `TestListNogoods` | result-dict shapes, circular-dependency detection, diamond ≠ circular |
| Search | `TestFtsSearch`, `TestOrSearch`, `TestRegexSearch`, `TestNamesOnlyFormat`, `TestSearchPagination` | Porter stemming, hyphen tokenization, relaxation budget, rank-interleaved OR |
| Merge/sync | `TestMergeNetworks`, `TestSyncStatus` | strategies `theirs`/`ours`/`newest`, `dry_run`, conflict details |
| LLM-assisted | `TestListNegative`, `TestStoreLlmProposals` | keyword prefilter → batched LLM → robust JSON parse |
| Proposals | `TestPropose{Retraction,Supersession,Addition,Nogood}`, `Test{Accept,Reject,Withdraw}Proposal`, `TestProposalTags` | full pending→resolved state machine, drift → stale |
| Supersession | `TestSupersedeWithText`, `TestWhatIfSupersede` | `what_if_*` is a true dry-run (DB untouched) |
| Tags/sources | `TestNodeTags`, `TestNodeSources`, `TestExportImportTagsSources`, `TestTagFiltering` | idempotency, access-tag migration, retract survival |
| Timestamps | `TestLifecycleTimestamps` | `created_at`/`updated_at`/`retracted_at`/`verified_at` semantics |
| Clustering | `TestListClusters`, `TestDeduplicateSemantic` | the latter wrapped in `skip_no_cluster` |

### Notable individual tests

- `TestFtsSearch.test_store_with_old_fts_table_is_migrated` — drops and recreates `nodes_fts` with the **pre-0.59.0 tokenizer** (`tokenchars '-_'`) via raw `sqlite3`, verifies search breaks, then verifies that merely opening/closing `Storage` migrates the schema (no `tokenchars` in DDL, rows preserved, stemming works again). This is a **schema-migration regression test**.
- `TestFtsSearch.test_long_query_does_not_explode` — wraps `reasons.api._fts_query` with a counting mock and asserts **≤ 51 FTS executions** for a 20-term query, pinning the combinatorial-relaxation budget.
- `TestPropagate.test_with_changes` — corrupts state out-of-band (loads via `Storage`, forces node `b` to `OUT`, saves), then verifies `propagate` repairs it. Proves `propagate` is a **full recompute**, not incremental bookkeeping.
- `TestOrSearch.test_merge_ranked` — unit-tests the private `_merge_ranked` directly, pinning the tie-breaking rules: best position first, then count of alternatives matched, then earliest alternative.
- `TestProposeNogood.test_accept_nogood_missing_node` — uses `api._with_network(db_path, write=True)` (a private context manager) to hard-delete a node, simulating drift between proposal and acceptance.

### Conditional skip

```python
try:
    from reasons.cluster import HAS_CLUSTER_DEPS
except ImportError:
    HAS_CLUSTER_DEPS = False

skip_no_cluster = pytest.mark.skipif(not HAS_CLUSTER_DEPS, reason="...")
```
`TestDeduplicateSemantic` is skipped unless `sentence-transformers` + `scikit-learn` are installed — the only environmentally-conditional tests in the file.

## Patterns

1. **Stateless API with `db_path` threading.** Every call takes `db_path`; the API holds no session state. Tests exploit this by creating isolated DBs per test via `tmp_path`.
2. **Boundary mocking with `unittest.mock.patch`.** External/expensive dependencies are patched, never invoked for real:
   - `reasons.llm.invoke_model` — patched with canned JSON, multiline JSON, prose-wrapped JSON (`'Based on [the analysis]... ["a"]'`), garbage (`"Sorry, I cannot do that."`), unknown IDs, and `side_effect=FileNotFoundError` — a deliberate **adversarial-response matrix** for LLM output parsing.
   - `reasons.cluster.list_clusters` — patched to verify argument marshalling (`seed`, `n_clusters`, filtered belief lists) rather than running embeddings.
3. **Private-API testing.** `_fts_search`, `_fts_query`, `_merge_ranked`, and `_with_network` are imported/used directly to test search internals below the formatting layer. Coupling smell, but deliberate — the public `search()` applies stop-word filtering and relaxation that would obscure tokenizer-level assertions.
4. **Direct storage/SQLite manipulation to simulate the un-simulatable**: legacy FTS schemas, corrupted truth values, manually set `verified_at` (which has no public setter).
5. **Idempotency, dry-run, and drift as first-class test categories** — `retract` on OUT node, `assert` on IN node, `merge_networks(dry_run=True)`, `what_if_supersede`, `list_negative(skip_llm=True)`, and accept-time drift each get dedicated tests.
6. **Function-scoped fixtures per class** allowing domain-specific seed data (the `a`/`b`/`derived-ab` triangle recurs across proposal tests).
7. **Lazy imports inside test bodies** (`import json`, `from reasons.api import _fts_search`) rather than module top — keeps module import cheap and namespace local; the header imports only `patch`, `pytest`, and `api`.

## Dependencies

**Imports (this file → others):**
- `reasons.api` — the system under test (both public functions and private helpers).
- `reasons.storage.Storage` — used to bypass the API for corruption/migration/timestamp-injection scenarios.
- `reasons.llm.invoke_model` and `reasons.cluster.list_clusters` / `HAS_CLUSTER_DEPS` — patched or feature-flagged, never executed for real.
- stdlib: `sqlite3` (legacy-schema simulation), `json` (merge/sync file fixtures), `datetime` (timestamp injection), `unittest.mock.patch`, `pytest`.

**Imported by:** Nothing — this is a pytest leaf. It is consumed by the CI workflows in `.github/workflows/` and shares fixtures with `tests/conftest.py` (the `db_path` fixture here is file-local, not conftest-provided). It conceptually pairs with `tests/test_network.py` (engine-level) and `tests/test_cli.py` (CLI-level) as the middle tier of a three-tier test pyramid.

## Flow

**Canonical test flow:** `tmp_path` fixture → seed via `api.add_node(...)` (each call opens/loads/mutates/saves the network) → invoke API function → assert on the returned dict.

**Proposal state machine** (the file's most elaborate flow):
```
propose_retraction / propose_supersession / propose_addition / propose_nogood
        │  (snapshot target state; auto-stale older pending proposals
        │   for the SAME target+action; different actions don't interact)
        ▼
    ┌─ pending ─┬─ accept_proposal ─→ applied=True, status=accepted,
    │           │                     resolved_by/resolved_at recorded
    │           ├─ reject_proposal ─→ rejected
    │           ├─ withdraw_proposal → withdrawn
    │           └─ accept + drift ──→ applied=False, status=stale
    └─ superseded by newer proposal ─→ stale
```
Drift cases covered: target already OUT, target deleted, proposed `new_id` now taken, add-target now exists. Acceptance applies the action (retract cascades, supersede creates `a-v2` and flips old to OUT, add creates the node).

**Merge flow:** build a "theirs" DB → `export_network` → mutate the JSON to manufacture conflicts → write to file → `merge_networks(file, strategy=...)` → assert on `{added, conflicts, conflict_details, only_ours, resolved, kept_theirs, kept_ours}`. `strategy="newest"` compares `updated_at` timestamps (tests inject `2099-...` vs `2000-...`).

**Search pipeline** (as reconstructed from the tests): query → stop-word filtering (all-stop-words → raw fallback; only single-char terms → `[]`) → pipe-splitting for OR queries → per-term ranked FTS (Porter stemmer) → `_merge_ranked` interleaving → optional antecedent expansion (`depth=1` direct supports, `depth=2` transitive, default `0`) → format (`default`/`compact` = ID list, `names-only` = newline string, `json` = serialized list) → `limit`/`offset` pagination. Regex mode bypasses FTS (`[invalid(regex` → `ValueError`).

**`list_negative` pipeline:** keyword prefilter over all nodes (`candidates`) → `visible_to` access filtering (internal-tagged text excluded from the LLM *prompt itself*) → batching (120 nodes → exactly 3 `invoke_model` calls) → robust JSON extraction → union of results.

## Invariants

- **Truth maintenance:** retracting a premise cascades to all transitive dependents; asserting restores them (`TestEndToEnd.test_retract_and_restore_chain`: `in_count` 3 → 0 → 3). Premises have `type == "premise"`; SL-derived nodes have `type == "SL"` and require `label` for depth/label filtering (premises are excluded from `label=` queries).
- **`retracted_at` is only set on the *directly* retracted node** — cascaded dependents go OUT with `retracted_at == ""` (`test_cascade_does_not_set_retracted_at_on_dependents`). `assert_node` clears it and guarantees `updated_at` monotonicity.
- **Created == updated at birth**; every mutation bumps `updated_at`; `export` → `import_json` roundtrips `created_at`, `updated_at`, `retracted_at`, `verified_at` byte-for-byte.
- **Proposals never mutate the network until accepted** — `propose_*` leave truth values and node counts untouched; `what_if_supersede` never writes at all (`test_does_not_mutate_db`).
- **Deterministic IDs:** nogoods are `nogood-<sorted-ids>` (`nogood-a-b`); proposals are `prop-<target>-<action>-<n>` with per-target counters (`prop-a-retract-1`, `prop-a-retract-2`); supersession auto-IDs are `<id>-v2`, incrementing past collisions (`a-v3`).
- **Tags/sources/metadata survive retract and assert**, tags are sorted and idempotent, `access_tags=["internal"]` on `add_node` migrates to `topic`-style `access:internal` tags.
- **FTS budget:** ≤ 51 `_fts_query` calls regardless of query length; no false positives on disjoint queries; hyphenated/underscored tokens match whole-word and by stem (`"forwarding"` finds `feed-forward`).
- **Gated semantics:** `unless=` blockers only appear in `list_gated` while IN and the gated node isn't superseded; retracting the blocker empties `blockers`.
- **Merge ordering:** dependent beliefs are added in dependency order (`test_adds_dependent_beliefs_in_order` — `a`→`b`→`c` imports cleanly, `c` lands IN).

## Error Handling

| Operation | Failure | Behavior |
|---|---|---|
| `init_db` | DB exists | `FileExistsError` unless `force=True` |
| `add_node` | duplicate ID | `ValueError` |
| `retract_node` / `assert_node` / `show_node` / `set_metadata` / `add_tags` / `add_source` / `propose_*` target / `show_proposal` / `accept/reject/withdraw_proposal` | missing node/proposal | `KeyError` |
| `retract_node` / `assert_node` | already OUT / already IN | **no exception** — idempotent, `changed: []` |
| `propose_retraction`/`propose_supersession` on OUT target | invalid state | `ValueError` matching `"already OUT"` |
| `accept/reject/withdraw` on non-pending | invalid state | `ValueError` matching `"not pending"` |
| `propose_nogood` with < 2 nodes / missing node | validation | `ValueError` `"at least 2"` / `KeyError` `"not found"` |
| `propose_supersession` with taken `new_id` / `propose_addition` with existing ID | validation | `ValueError` `"already exists"` |
| `merge_networks` | missing file | `FileNotFoundError` |
| `search(regex=True)` | bad pattern | `ValueError` |
| `accept_proposal` under drift | world changed | **not an exception** — `{applied: False, status: "stale"}` |
| `list_negative` LLM garbage / unknown IDs / prose-wrapped JSON | | **swallowed**: count 0 / filtered IDs / JSON extracted anyway |
| `list_negative` when `claude` CLI missing | env failure | `FileNotFoundError` **propagated** (test `test_claude_not_found_propagates`) |

Two asymmetries worth flagging to maintainers: `search` says `"No results found."` while `lookup` says `"No beliefs found"` (inconsistent UX, pinned by `TestNamesOnlyFormat`), and `test_dry_run` uses `pytest.raises(Exception)` — an overly broad assertion that would pass on any error, weakening the "nothing was written" guarantee.

## Topics to Explore

- [file] `reasons/api.py` — The module under test; this file's ~3000 lines are its executable spec, and reading them side-by-side reveals internal helpers (`_fts_search`, `_merge_ranked`, `_with_network`) not exposed publicly.
- [file] `reasons/storage.py` — Owns schema auto-creation (implied by fixtures that skip `init_db`) and the FTS migration triggered on open; the migration test encodes the pre-0.59.0 tokenizer contract.
- [file] `tests/test_network.py` — The engine-level twin of `TestEndToEnd`; comparing the two shows which TMS invariants are deliberately re-checked at each layer.
- [general] `truth-maintenance-semantics` — The IN/OUT truth values, SL justifications, `unless` gates, and nogoods are Doiyle-style TMS/ATMS concepts; understanding that literature explains why `propagate` is a full recompute and why nogoods have deterministic IDs.
- [file] `reasons/llm.py` — Defines `invoke_model` (the `claude` CLI boundary that `list_negative` mocks); explore to see the real prompt construction and how `visible_to` redaction is implemented.

## Beliefs

- `propose-actions-defer-mutation-until-accept` — No `propose_*` function changes any node's truth value or node count; only `accept_proposal` with `applied=True` mutates the network.
- `retract-cascade-skips-retracted-at-on-dependents` — `retracted_at` is set only on the directly retracted node; transitively OUT dependents keep `retracted_at == ""`.
- `storage-open-migrates-legacy-fts-schema` — Opening a database whose `nodes_fts` uses the pre-0.59.0 `tokenchars '-_'` tokenizer transparently rebuilds the index without `tokenchars` while preserving all rows.
- `accept-proposal-returns-stale-on-drift` — When the network state diverges from a proposal's snapshot, `accept_proposal` returns `{applied: False, status: "stale"}` instead of raising.
- `newer-proposal-stales-older-pending-for-same-target-and-action` — A second pending proposal for the same target and action moves the first to `stale`, while proposals with different actions on the same target leave each other pending.
