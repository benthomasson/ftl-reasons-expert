---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# File: reasons/api.py

# `reasons/api.py` — The Functional API Layer of the Reason Maintenance System

## 1. Purpose

This is the **single public API surface** for the RMS (Reason Maintenance System) — a belief-revision engine in the truth-maintenance tradition. Every consumer — `cli.py`, `mcp_server.py`, `ask.py`, `derive.py`, `repair.py`, `contradictions.py`, and ~55 test files — goes through this module.

It owns four responsibilities and delegates everything else:

1. **DB lifecycle** — open, operate, save, close, *per call*. Callers never touch `Storage` directly.
2. **Backend dispatch** — transparently routes every call to SQLite (default, `reasons.db`) or PostgreSQL (`pg_conninfo` → `PgApi`).
3. **Cross-cutting concerns** — read caching, pubsub change notification, access-tag filtering, namespace resolution.
4. **Contract normalization** — every function returns JSON-serializable dicts (or formatted strings for the search/export family).

It deliberately does **not** own: TMS algorithms (`network.py`), persistence/schema (`storage.py`), file parsing (`import_beliefs.py`, `import_agent.py`), or LLM prompting (`review.py`, `verify.py`, etc.) — those are pulled in via lazy imports.

## 2. Key Components

### 2.1 Infrastructure (the machinery everything runs on)

| Symbol | Contract |
|---|---|
| `_network_cache` | Module-level `{db_path: (mtime, Network)}`. Read calls reuse the cached `Network` only if the file's mtime matches; **write calls always bypass and load fresh**. |
| `_with_network(db_path, write=False)` | *Factory returning* a context manager (inner class `_Ctx`), not a `@contextmanager`. On `__enter__` of a write with pubsub subscribers, it snapshots `{node_id: truth_value}` into `_before`. On clean `__exit__` of a write: `store.save()` → `pubsub.compute_changes()` → `pubsub.publish()`. Cache is refreshed unless a write raised. |
| `_pg_dispatch(pg_conninfo, domain_id, method_name, **kwargs)` | Lazily imports `PgApi`, opens it, forwards the call. Keeps `pg.py` out of module import time. |
| `_is_visible(node, visible_to)` | Access control: nodes with no `access_tags` metadata are always visible; otherwise every tag must be in `visible_to`. |
| `_resolve_namespace(node_id, namespace)` | Prefixes `ns:` unless the ID already contains `:` (enables cross-namespace references). |
| `_filter_by_tags` / `_get_node_tags` | Tag filtering off the `node_tags` side table. `"tag"` key = exact match; other keys are auto-prefixed (`topic` → `topic:networking`). Groups ANDed, values within a group ORed. |
| `clear_network_cache` | Escape hatch for cache invalidation. |

### 2.2 Core TMS mutations

- `add_node` — parses `sl`/`cp`/`unless` comma-strings into `Justification` objects. `any_mode=True` expands one multi-antecedent SL into N single-antecedent SLs (OR semantics; rejected on PG). An `unless`-only call builds an SL with empty antecedents ("holds unless something is believed"). With `namespace`, it ensures `ns:active` exists and **prepends it as antecedent** — that's the retract-handle for the whole namespace.
- `retract_node` — delegates to `net.retract`, then computes `went_out`/`went_in` diffs and `restoration_hints` (for each cascaded node with a multi-antecedent SL, reports `surviving_premises` that are still IN).
- `defeat_justification` / `defeat_with_scope` — the graph-native defeat mechanism: create a defeater premise (or, for scope defeats, per-antecedent scope premises + a *derived* defeater citing them), append it to the target justification's `outlist`, register the reverse `dependents` edge, `recompute_all()`. Returns only `actually_changed` (nodes whose truth value really flipped).
- `supersede` / `supersede_with_text` — old node goes OUT via outlist when the new node is IN (reversible). Auto-ID: `{old_id}-v2`, `-v3`, … with a collision loop. Access tags are carried over to the successor.
- `add_nogood` — finds culprits *before* retracting so it can report `backtracked_to` (dependency-directed backtracking).
- `challenge` / `defend` — dialectical ops, thin delegation to `net.challenge`/`net.defend`.
- `mark_duplicate` / `mark_superseded` — the **older, metadata-string style** of retraction (writes `retract_reason` metadata). `migrate_retract_to_defeaters` converts these to defeaters; note it opens with `write=not dry_run` — the dry-run path is literally read-only because the context manager won't save.

### 2.3 Simulation — `what_if_retract` / `what_if_assert` / `what_if_supersede`

These three are near-clones of each other. The critical line is `net = copy.deepcopy(net)` **inside** the `with` block: the local name is rebound, so the cached/original `Network` object held by `_Ctx` is never mutated. Simulation tracks both directions — nodes going OUT (cascade) *and* nodes going IN (restored when an outlist blocker is removed) — sorted by `_cascade_depth` (BFS over `dependents` from the changed node).

### 2.4 Queries

- `get_status` — counts + `by_namespace` rollup (namespace = everything before the **last** colon, else `"(default)"`), then pagination via `offset`/`limit`.
- `get_stats` — deliberately **SQL-only**, no network load. Computes `blocked_count`/`blocker_count` by joining OUT nodes' `outlist_json` against the IN set.
- `show_node` — network fields + two extra SQL reads (`node_tags`, `node_sources`).
- `explain_node`, `trace_assumptions`, `trace_access_tags`, `find_culprits` — delegation to `net.*` with visibility gates.
- `list_nodes` — the richest filter surface: `premises_only`, `has_dependents`, `challenged`, `min_depth`/`max_depth` (via `_node_depth`, memoized, with a `memo[nid] = 0` cycle guard, depth measured along `supporting_justification` only), `never_reviewed`, `not_reviewed_since`, `by_impact` (sort by dependent count), label/tag/namespace filters, sort, pagination.
- `list_gated` — active gates: OUT (non-superseded) nodes whose outlist contains an IN node.

### 2.5 Search & embeddings

- `lookup` — substring all-terms match over id+text+source+hash+deps, with `_id_match_rank` boosting (rank 0 = exact ID, 1 = case-insensitive, 2 = a run of hyphen/colon-separated parts). Progressive relaxation drops terms (budget: 50 `combinations`) when nothing matches. `out_hidden` is an out-param that records which OUT nodes the same query *would* have matched.
- `search` — FTS5 (`nodes_fts`, BM25-ranked OR query) with substring fallback; `query|with|pipes` OR mode (`_merge_ranked` merges per-alternative rankings by best position, then hit count); experimental regex mode. Then: OUT filtering → namespace/visibility/tag filters → sort → pagination → **neighbor BFS expansion** to `depth` hops → one of five `_format_*` renderers.
- `_STOP_WORDS` / `_TOPIC_STOP_WORDS` — hand-rolled stop lists; topics() mines node-ID word frequency.
- `embed_nodes` / `embed_check` / `similar` — OpenAI-compatible embeddings via the injectable `embedder: Callable[[list[str]], list[list[float]]]` (which makes them unit-testable). `embed_check` runs the batch-fidelity check without storing anything.

### 2.6 Import / Export / Sync / Merge

- `export_network` — the canonical serialization: `{meta, nodes, nogoods, repos}`. **Strips underscore-prefixed metadata keys** (e.g. `_retracted`), merges in `node_tags`/`node_sources` from side tables.
- `import_json` — lossless round-trip. Topological import loop (`max_passes = len(remaining) + 1`, with a "no progress → add remaining anyway" escape hatch); restores exact truth values via `retract`/`assert_node`; restores timestamps **after** those calls so they aren't overwritten; imports nogoods deduped by ID; re-inserts tags/sources via direct SQL *after* the save.
- `import_beliefs`, `import_agent`, `sync_agent` — markdown (`beliefs.md` + sibling `nogoods.md` auto-discovery) and JSON variants; agent imports namespace everything under `agent_name:`.
- `import_hf` / `publish_hf` — HuggingFace round-trip (`network.json`, `beliefs.md`, README EEM card). `import_api` / `export_api` — mind-service round-trip. Both use `NamedTemporaryFile(delete=False)` + `finally: unlink()`.
- `merge_networks` — three-phase merge: trivial adds (topological), conflict detection (text/truth/justifications/metadata), resolution by `--strategy` (`ours`/`theirs`/`newest`/`interactive`).
- `sync_status` — diff DB vs a `network.json` with field precedence: text, truth_value, metadata, then a whole-JSON "other" bucket.
- `export_markdown` / `export_card` — note the PG path **reconstructs an in-memory `Network`** from the export dict (a serializer round-trip) before formatting; the SQLite path filters into a fresh `Network` when `visible_to` is set.

### 2.7 LLM-assisted QA & repair

`check_stale` (with `pinned_sha` git-awareness and pinned-lines "moved" vs "stale" distinction), `check_quotes` (literal quote lookup, no model), `check_integrity` (Merkle), `verify_belief`, `review_beliefs`/`review_justifications`/`review_premises`, `repair` / `repair_smuggled` / `repair_premises`, `research` (literally `research = repair` — a module-level alias), `propose_update`, `store_llm_proposals`, `detect_contradictions`, `classify_defeat_reason_types`, `list_negative` (keyword prefilter over `NEGATIVE_TERMS`, then LLM batching at `NEGATIVE_BATCH_SIZE = 50`, extracting the first parseable JSON array from the response via `re.finditer(r"\[.*?\]", ...)`).

Most follow a shared shape: `export_network` → filter candidates → delegate to the sibling module → optionally write metadata back inside a fresh `write=True` context. Several print progress to stderr directly (`list_negative`, `repair_premises`, `review_premises`) — CLI-flavored output embedded in the API layer; worth knowing if you call these from a server.

### 2.8 Dedup & clustering

`deduplicate` uses **union-find with path compression** over pairs exceeding `threshold` — Jaccard on ID tokens (`_tokenize_id`/`_jaccard` from `derive.py`) or embedding cosine (`sim_matrix` from `ClusterCache`). In `auto` mode (or via `apply_dedup_plan`), `_rewrite_dependents` rewrites every justification referencing the old node to point at the kept node — antecedents, outlists, *and* the reverse `dependents` index — before retracting. Human-in-the-loop trio: `write_dedup_plan` → edit → `parse_dedup_plan` → `apply_dedup_plan`; same pattern for contradictions (`write/parse/apply_contradiction_plan`).

### 2.9 Proposals — a parallel, non-mutating workflow

`propose_retraction` / `propose_supersession` / `propose_addition` / `propose_nogood` **never change truth values**. They open the network `write=False` to validate and snapshot (`truth_value`, `text_hash`), compute impact via `what_if_*`, then write only to the `proposals` table through a dedicated connection (`_proposals_db`: WAL mode, `foreign_keys=ON`, `PROPOSALS_SCHEMA`, plus an ad-hoc `ALTER TABLE` to add `tags_json` if missing). `_stale_older_pending` auto-supersedes older pending proposals for the same `(target, action)`.

`accept_proposal` is the most safety-critical function here:
1. Re-read the pending row; snapshot the proposal's `snapshot_json`.
2. Re-validate against the live network per action (existence, `truth_value` drift, `text_hash` drift, `new_id` collision) — drift ⇒ `_mark_stale`, nothing applied.
3. Apply via the regular API functions (`add_node`, `retract_node`, `supersede_with_text`, `add_nogood`).
4. Flip status with `UPDATE proposals SET status='accepted' ... WHERE id = ? AND status = 'pending'` — **zero affected rows means a concurrent accept won the race**, and it reports that instead of double-applying.

## 3. Patterns

- **Facade + strategy dispatch**: the `if pg_conninfo: return _pg_dispatch(...)` prologue on nearly every public function is a hand-rolled strategy pattern. Feature gaps are surfaced as `NotImplementedError` — `list_nodes` even aggregates unsupported PG option *names* into one error message.
- **mtime-validated read cache / write-through**: one cache for everything, keyed on file mtime; writes always bypass, then repopulate.
- **Snapshot-and-diff**: pubsub events (`_before` vs after) and `went_out`/`went_in` classification reuse the same before/after truth-value diff idiom.
- **Copy-on-simulate**: `deepcopy` inside the `with` block protects the shared cached object.
- **Lazy imports everywhere**: heavy/optional deps (`pg`, `llm`, `hf`, `embeddings`, `numpy`) are function-local. This also defers the `pg.py` ↔ `api.py` circularity to call time — `pg.py` is listed as an importer of this module.
- **Human-in-the-loop plan files**: write parseable markdown → human edits APPLY/SKIP markers → parse → apply.
- **Dry-run = read-only context**: `migrate_retract_to_defeaters` and `check_stale` pass `write=not dry_run` / `write=needs_write` so the context manager itself enforces persistence semantics.
- **Auto-ID generation**: `{old}-v2`, `-v3`… collision loops appear in four places (`supersede_with_text`, `what_if_supersede`, `propose_supersession`, scope-belief IDs in `defeat_with_scope`).
- **Minor smells to be aware of**: `from . import ask` inside `list_negative` appears unused; `sys` is imported at module top *and* re-imported locally in several functions; `what_if_retract` and `what_if_assert` are ~95% duplicated bodies.

## 4. Dependencies

**Internal (module-level):** `Justification`, `pubsub`, `build_meta` (metadata), `Network`, `Storage` + `PROPOSALS_SCHEMA`. **Function-local:** `pg.PgApi`, `import_beliefs`, `import_agent`, `hf`, `mind_service`, `derive`, `export_markdown`, `export_card`, `check_stale`, `check_quotes`, `merkle`, `compact`, `embeddings`, `build_wiki`, `report_gated`, `report_belief`, `ask`, `verify`, `llm`, `review`, `review_justifications`, `review_premises`, `repair_premises`, `propose_update`, `repair`, `contradictions`, `cluster`, plus `numpy` (semantic dedup only).

**Imported by:** `cli.py` and `mcp_server.py` (primary consumers), `ask.py`, `derive.py`, `repair.py`, `contradictions.py`, `pg.py`, and `reasons_lib/api.py` (which appears to be a shim package re-exporting this API), plus the bulk of `tests/`. This is effectively the only module tests exercise for behavior.

## 5. Flow

A **write** (e.g. `add_node`): parse strings → `_with_network(write=True)` → fresh `Storage` load (cache bypassed) → namespace resolution / validation → `net.add_node` (network recomputes cascades internally) → `__exit__`: save → pubsub diff/publish → cache refresh.

A **read** (e.g. `get_status`): `_with_network(write=False)` → mtime match against `_network_cache` → reuse or fresh load → filter (`_is_visible`, namespace) → aggregate → dict. Nothing saves; the same `Network` object may be shared across stacked read contexts.

A **simulation**: read context → early return for already-IN/OUT → `deepcopy` → mutate the copy → classify diffs → return. DB and cache untouched.

**Proposal accept**: proposals-table read → live-network drift validation → apply via API mutations → conditional status flip (race guard).

**JSON import**: topological passes over `data["nodes"]` → no-progress fallback → nogood/repo import → context exit (save) → direct SQL re-insert of tags/sources.

## 6. Invariants

- Every public function returns a JSON-serializable dict, string, or list — never ORM objects. (Exceptions: `get_belief_set` and `list_nogoods` return bare lists.)
- A node with no justifications is a **premise** (IN by default); `type` in `add_node`'s result is `"premise"` in that case.
- Namespace nodes always depend on `ns:active`; retracting it cascades the whole namespace OUT.
- `_is_visible`: missing `access_tags` ⇒ visible; otherwise tags must be a **subset** of `visible_to`. Enforcement differs by call site: `show_node`/`explain_node`/`trace_*`/`check_quotes` **raise `PermissionError`**, while `get_status`/`search`/`list_nodes`/`export_network` **silently filter**.
- `export_network` strips `_`-prefixed metadata; internal code may rely on it (e.g. `_retracted`).
- `add_node` validates `source_type` against `SOURCE_TYPES = {"code", "document", "self-description", "derived"}` and dedupes/sorts `access_tags`.
- Failed writes never save and never refresh the cache (the `if not (write and exc_type is not None)` guard in `__exit__`).
- `what_if_*` never persist anything.
- Proposals only mutate the `proposals` table; truth changes happen exclusively in `accept_proposal`, guarded by `WHERE status = 'pending'`.
- Defeaters are graph-native: present in `justification.outlist` **and** `defeater.dependents`, with `defeats_node`/`defeats_justification` metadata — never just a metadata string.

## 7. Error Handling

| Error | Raised where |
|---|---|
| `KeyError(f"Node '{id}' not found")` | all node-addressing functions |
| `PermissionError` | visibility gates on `show_node`, `explain_node`, `trace_assumptions`, `trace_access_tags`, `check_quotes` |
| `ValueError` | bad `source_type`, self-duplicate/supersede, missing `--sl/--cp/--unless`, unknown merge strategy, nogood with < 2 nodes, invalid regex, empty `scope_findings` |
| `IndexError` | `justification_index` out of range in the defeat functions |
| `FileExistsError` / `FileNotFoundError` | `init_db` without `force`; all file-based imports |
| `NotImplementedError` | PG-unsupported features: `any_mode`, `add_tags`/`remove_tags`/`get_tags`/`add_source`, `check_quotes`, `embed_nodes`/`embed_check`/`similar`, `merge_networks`, `search` with `depth != 1` or `tag` filters, and the aggregated `list_nodes` option list |

**Swallow-and-count** is the pattern for batch/LLM operations: `export_api` counts failed pushes per node (`logger.warning`), `repair_premises` catches `Exception` per node and sets `action: "error"`, `verify_belief` collects `retract_failed`/`stamp_failed` lists, `apply_contradiction_plan`/`apply_dedup_plan` collect `errors: list[str]`. `_fts_search` catches `sqlite3.OperationalError/DatabaseError` and returns `[]` so `search` falls back to substring matching. Embedding failures raise `EmbeddingError`/`FidelityError` from `embeddings.py` *before* anything is stored. Search misses are string returns (`"No results found."` / `"No beliefs found matching '...'"`), not exceptions.

---

## Topics to Explore

- [file] `reasons/network.py` — The TMS engine itself: `add_node`, `retract`, `explain`, `find_culprits`, `add_nogood`. `api.py` is a facade; all cascading semantics live here.
- [function] `reasons/api.py:_with_network` — The lifecycle heart: cache hits, pubsub snapshots, save-on-exit, and the exception guards that keep the cache coherent. Read `tests/test_network_cache.py` and `tests/test_pubsub.py` alongside it.
- [file] `reasons/storage.py` — Owns the SQLite schema, `PROPOSALS_SCHEMA`, and the load/save round-trip that the cache and import/export depend on.
- [file] `reasons/pg.py` — The PostgreSQL twin implementing the same method names `_pg_dispatch` forwards to; comparing the two reveals exactly which features are SQLite-only and why (`any_mode`, tags, embeddings).
- [general] `tms-semantics` — SL/CP justifications, outlists (`unless`), nogoods, and dependency-directed backtracking. Understanding these is prerequisite to understanding `defeat_justification`, `list_gated`, and `restoration_hints`.

## Beliefs

- `write-calls-bypass-network-cache` — `_with_network` reuses the cached `Network` only when the call is read-only and the DB file's mtime equals the cached mtime; `write=True` always loads fresh from `Storage`.
- `what-if-functions-never-persist` — `what_if_retract`, `what_if_assert`, and `what_if_supersede` open the network with `write=False` and mutate only a `copy.deepcopy` of it, so neither the database nor the module cache is ever modified by a simulation.
- `namespace-beliefs-depend-on-active-premise` — `add_node` with a `namespace` prepends `{namespace}:active` as an antecedent (creating it if absent), so retracting that single premise cascades every belief in the namespace to OUT.
- `accept-proposal-guards-against-races` — `accept_proposal` applies effects only after drift-checking `truth_value` and `text_hash` against the proposal snapshot, and finalizes with `UPDATE proposals ... WHERE id = ? AND status = 'pending'`, treating zero affected rows as a concurrent-accept race.
- `access-tag-enforcement-varies-by-call-site` — Visibility violations raise `PermissionError` in `show_node`/`explain_node`/`trace_assumptions`/`trace_access_tags`/`check_quotes` but are silently filtered out in `get_status`/`list_nodes`/`search`/`export_network`.
