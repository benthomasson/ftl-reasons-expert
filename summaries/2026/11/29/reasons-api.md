---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# File: reasons/api.py

# `reasons/api.py` — Explanation

## Purpose

`reasons/api.py` is the **single public Python API surface** for the Reason Maintenance System (a justification-based TMS). It wraps the lower-level graph engine (`Network`), the persistence layer (`Storage`/SQLite and, optionally, PostgreSQL via `PgApi`), and the many auxiliary modules (`import_*`, `export_*`, `review_*`, `repair*`, `deduplicate`, `contradictions`, etc.) behind **plain functions that accept `db_path`, do the whole load‑operate‑save cycle themselves, and return JSON-serializable dicts** (or strings for the "export"/"format" functions).

The docstring at the top states the contract explicitly:

> Each function opens the database, operates, saves, and closes.
> All functions return dicts suitable for JSON serialization.

Anything that callers like `reasons/cli.py`, `reasons/mcp_server.py`, or a LangGraph tool need to do to a belief network goes through one of the ~150 functions here. The `reasons_lib/api.py` file (near-duplicate directory) suggests this is a "library" surface that is being productized separately.

The module is the **hub** of the package — nearly every other module is either imported here or imports from here (see Dependencies).

---

## Key Components

### Backend-dispatch and load/save plumbing (top of file)

- `_pg_dispatch(pg_conninfo, domain_id, method_name, **kwargs)` — Lazy-imports `PgApi` and calls `getattr(pg, method_name)(**kwargs)`. This is the mechanism that makes **every** API function dual-backend: `if pg_conninfo: return _pg_dispatch(...)`. The name of the API function and the method on `PgApi` must match. `from .pg import PgApi` is **inside** the function to break a circular import.
- `_with_network(db_path, write=False)` — The core context manager. Behavior:
  - On init: check `os.path.getmtime(db_path)`; if `write=False` and the cache has an entry with the same mtime, reuse `_network_cache[db_path][1]`; otherwise construct `Storage(db_path)` and call `.load()`.
  - On `__enter__` for writes: if `pubsub.has_subscribers(db_path)`, snapshot truth values into `self._before`.
  - On `__exit__` for writes without exception: `store.save(network)`, then `pubsub.compute_changes(before, after, db_path)` / `pubsub.publish(events, db_path)`.
  - Always `store.close()`. On success (or a read), refresh `_network_cache[db_path] = (mtime, self.network)`.
  - `return False` → exceptions propagate to the caller (no swallowing).
- `clear_network_cache(db_path=None)` — Drop the cached `Network` for one path or all.
- `DEFAULT_DB = "reasons.db"` — Fallback path on every function.

### Access control (data-level visibility)

- `_is_visible(node, visible_to)` — `True` if `node.metadata["access_tags"]` is empty **or** is a subset of `visible_to` (i.e., "all tags must be approved by the caller").
- `_get_node_tags(db_path, node_ids=None)` — Loads `{node_id: [tag, ...]}` from the `node_tags` table. Passing `node_ids=[]` returns `{}` instead of scanning everything.
- `_filter_by_tags(node_ids, tag_filters, db_path)` — `tag_filters` is a dict of filter groups; `"tag"` uses exact match, other keys auto-prefix as `f"{key}:{v}"` and do contains-match. **All groups ANDed; values within a group ORed.**
- `_resolve_namespace(node_id, namespace)` — Prefixes with `namespace:` only if `namespace` is set **and** `node_id` has no `:` already. Idempotent; preserves cross-namespace references.
- `SOURCE_TYPES = {"code", "document", "self-description", "derived"}` — Validation set for `add_node(source_type=...)`.

### CRUD & core mutations

All of `init_db`, `ensure_namespace`, `add_node`, `add_justification`, `retract_node`, `assert_node`, `propagate`, `challenge`, `defend`, `add_nogood`, `convert_to_premise`, `remove_justification`, `supersede`, `supersede_with_text`, `summarize`, `set_metadata`, `mark_duplicate`, `mark_superseded` use `_with_network(write=True)` and delegate to the corresponding `Network` method. Return shapes are documented per function (e.g., `retract_node` → `{"changed", "went_out", "went_in", "restoration_hints"}`).

`add_node` is the most complex:
- Parses comma-separated `sl` / `cp` / `unless` strings into `Justification` objects.
- `any_mode=True` **expands a multi-antecedent SL into one justification per antecedent** (OR semantics) — but raises `NotImplementedError` when `pg_conninfo` is set.
- With `namespace=...`: auto-creates `ns:active` premise, prepends it to the first justification's antecedents, and rewrites antecedent/outlist IDs via `_resolve_namespace`.
- Validates `source_type` against `SOURCE_TYPES`; raises `ValueError` otherwise.
- Merges `access_tags`, `example`, `source_type`, `accepted_pr` into `node.metadata`.

`add_node` returns `{"node_id", "truth_value", "type", "premise_count"}` where `type` is `"premise"` when there are no justifications.

### What-if simulation

- `what_if_retract`, `what_if_assert`, `what_if_supersede` — Load the network **read-only**, `copy.deepcopy(net)`, perform the retraction/assertion/supersession in memory, and diff `before` vs `after`. **The database is not touched.**
- `_cascade_depth(net, target_id, retracted_id)` — BFS over `node.dependents` from `retracted_id` to compute the shortest path length (depth) to `target_id`. Used to sort cascade results.
- These distinctions matter: `retracted`/`restored` are lists of `{id, text, depth, dependents}`, sorted by `(depth, id)`.

### Query & introspection

- `get_status`, `get_stats` (pure SQL fast path), `show_node`, `explain_node`, `trace_assumptions`, `trace_access_tags`, `find_culprits`, `list_nodes`, `list_gated`, `list_nogoods`, `list_namespaces`, `get_log`, `get_belief_set`, `topics`.
- `show_node` / `explain_node` / `trace_assumptions` / `trace_access_tags` all accept `visible_to` and `raise PermissionError` if the node's tags aren't a subset of `visible_to`. `trace_assumptions` **also filters** returned premise IDs by visibility after tracing.
- `list_nodes` is the richest query: filters on status, premises_only, has_dependents, challenged, namespace, min/max depth (`_node_depth` computes the max depth via supported justification or all justifications), not_reviewed_since (ISO parsing), never_reviewed, label, tag, and supports `sort="created"|"updated"|"depth"|"impact"`. **Total count is returned as `count` before applying `limit`/`offset`.**
- `search` — Layered: FTS5 (`_fts_search`) with progressive term-relaxation budget (max 50 subqueries), OR-query split on `|` (`_or_search`), regex (`_regex_search` with an experimental warning to stderr), and finally substring fallback (`_substring_search`) on node id or text. Result formatters: `_format_markdown`, `_format_json`, `_format_minimal`, `_format_compact`, `_format_names_only`. The `_STOP_WORDS` set is used to strip the noise words; if that empties the query, the raw words with `len>1` are used instead.
- `lookup` — Simpler term-based search over a "belief block" (id + text + source + hash + date + antecedents + dependents), with a progressive relaxation pass (≤50 combos) if the initial AND-query returns nothing.

### Defeater / dialectical machinery

- `defeat_justification(node_id, justification_index, reason, defeater_type, defeater_id, defeat_reason_type)` — Creates a **premise defeater** node, appends its ID to the justification's outlist, recomputes, and returns `actually_changed` (filtered to nodes whose truth value actually flipped). Requires: node exists, has justifications, `0 <= index < len(justifications)`.
- `defeat_with_scope(...)` — Richer version: creates one **scope belief** premise per finding (`scope-{ant}-for-{node}-j{idx}[-N]`), then a derived defeater whose SL justification cites those scope beliefs. This makes the defeat itself defeatable by challenging the scope premises.
- `migrate_retract_to_defeaters(node_ids, dry_run)` — Repairs legacy string-based `retract_reason` metadata: finds OUT nodes whose justifications would be satisfied if not for `_retracted`, converts to graph-native defeaters. **Inlines the defeat logic** rather than calling `defeat_justification` (which would nest `_with_network` contexts — see the comment at that branch).
- `classify_defeat_reason_types(...)` — LLM classification via `review.classify_defeat_reason`. Uses `export_network` **then** `set_metadata`, which re-open the DB twice.

### Export / import / HF / mind-service

- `export_network` — Full dict `{"meta", "nodes", "nogoods", "repos"}`. Merges tag/source rows from `node_tags` / `node_sources` into each node's export dict; strips `_`-prefixed metadata; filters nodes and nogoods by `visible_to`.
- `export_markdown`, `export_card` — In PG mode they reconstruct a `Network` from the exported JSON and then call the underlying `_export`/`_export_card`. In SQLite mode they either filter the loaded `Network` (visible_to path) or export directly.
- `import_beliefs`, `import_agent`, `sync_agent` — Auto-discover a sibling `nogoods.md` if not supplied; dispatch JSON vs markdown based on file suffix. PG path normalizes JSON/markdown via `_normalize_*` then dispatch.
- `import_json` — Topological sort loop (`max_passes = len(remaining) + 1`) so antecedents exist before dependents; falls back to adding remaining nodes anyway if no progress. Restores exact truth values, reviewed/verified/retracted timestamps, tags, and sources **after** save via raw SQL.
- `import_hf`, `publish_hf`, `import_api`, `export_api` — Thin wrappers over `hf.py` / `mind_service.py`.

### Proposals (a persistent "pending change" system)

Entirely independent of the Network graph — stored in a `proposals` table created via `PROPOSALS_SCHEMA` (imported from `storage`).

- `_proposals_db(db_path)` — Opens a connection, applies `journal_mode=WAL`, enables foreign keys, executes `PROPOSALS_SCHEMA`, and lazily `ALTER TABLE ... ADD COLUMN tags_json` for old DBs.
- `_next_proposal_id(conn, target, action)` — `prop-{target}-{action}-{n}` where `n` is the current count.
- `_stale_older_pending(conn, target, action, now)` — Every new pending proposal **invalidates older pending ones for the same `(target, action)`** by setting them to `stale`.
- `propose_retraction` / `propose_supersession` / `propose_addition` / `propose_nogood` — Compute `impact` (via the what-if functions) and a `snapshot` (`truth_value`, `text_hash`, or node IDs). `propose_supersession` auto-generates `-vN` IDs and rejects if target is already OUT or new ID exists. `propose_addition` rejects if the node already exists. `propose_nogood` requires ≥2 IDs and computes `target_id` as the sorted join.
- `list_proposals`, `show_proposal` — Straight SELECTs, with tag filtering done in Python after deserialization.
- `accept_proposal` — **Re-validates against the live network before applying**:
  - `add`: rejects (stale) if `target_id` now exists.
  - `retract`/`supersede`: rejects if target no longer exists, is already OUT, `truth_value` drifted, `text_hash` changed, or (supersede) `new_id` now collides.
  - On drift, calls `_mark_stale(reason)` and returns `{applied: False, status: "stale", reason}`.
  - Successful application is followed by a `WHERE id = ? AND status = 'pending'` UPDATE; if `rowcount == 0` (concurrent accept race) it returns `stale` **even though the action already happened**. That's a known hazard.
- `reject_proposal`, `withdraw_proposal` — Same conditional UPDATE pattern; raise `ValueError` if the proposal isn't pending.

### Review / repair / contradictions / dedup

Most of these are **wrappers around sibling modules** (`review.py`, `review_justifications.py`, `review_premises.py`, `repair.py`, `repair_premises.py`, `propose_update.py`, `contradictions.py`, `deduplicate` in `cluster.py` / `derive.py`) that adapt `Network`/`export_network` dicts to those modules' inputs and translate results back to stored metadata (via `set_metadata`/`_with_network`). Key ones:

- `review_beliefs` — Filters derived, IN, and visible beliefs; samples; calls `review.review_beliefs`; on success writes `reviewed_at`, `updated_at`, and `metadata["review_result"]` in a single write context.
- `review_justifications` — Read-only; classifies multi-antecedent SL as ALL / ANY / MIXED.
- `review_premises` — Resolves source files via `check_stale.resolve_source_path`; skips with stderr warning if the file is missing; writes `last_premise_reviewed` + `premise_review_result`.
- `repair_premises` — Uses a `repair_premises` module, then applies `supersede_with_text` for rewrites and `retract_node` for retractions via **two separate `_with_network` write calls per result**. A failure is caught and reported in `r["action"] = "error"`.
- `repair` / `research` (`research = repair` alias) — Triages invalid reviews into link / soften / abandon / needs-research via `repair.repair_beliefs`.
- `repair_smuggled` — Similar; tries to link smuggled premises to existing ones.
- `propose_update` — Calls `propose_update.propose_updates`, computes per-proposal cascade via `what_if_retract`.
- `store_llm_proposals` — Converts `propose_update()` output into pending proposals, dispatching on `action` ("retract" → `propose_retraction`; "update" with `proposed_text` → `propose_supersession`).
- `detect_contradictions` — Optional semantic mode (`contradictions.detect_contradictions_semantic` with embeddings); with `auto_apply=True` it records a nogood for each contradiction found.
- `write_contradiction_plan` / `parse_contradiction_plan` / `apply_contradiction_plan` — Human-review-in-loop format: `### NOGOOD <id> [APPLY|SKIP]` lines and `- Claims: a, b` bullets.
- `deduplicate` — Union-find over (a) Jaccard on ID tokens (`derive._tokenize_id`, `_jaccard`) or (b) cosine on embeddings (`cluster.ClusterCache`). With `auto=True`, `_rewrite_dependents` retargets justifications from the discarded node to `keep` before retracting. `write_dedup_plan` / `parse_dedup_plan` / `apply_dedup_plan` mirror the contradiction-plan flow.

### Constants worth knowing

- `DEFAULT_DB = "reasons.db"`
- `SOURCE_TYPES = {"code", "document", "self-description", "derived"}`
- `NEGATIVE_TERMS` — the keyword pre-filter list for `list_negative`.
- `NEGATIVE_BATCH_SIZE = 50` and `NEGATIVE_CLASSIFY_PROMPT` — prompt template for LLM classification in `list_negative`.
- `_STOP_WORDS` — English filler words stripped before FTS query; `_TOPIC_STOP_WORDS` — smaller set for `topics()` and wiki topic extraction.

---

## Patterns

1. **Dual-backend dispatch.** Every public function has the signature `(..., db_path=DEFAULT_DB, pg_conninfo=None, domain_id=None)` and begins with `if pg_conninfo: return _pg_dispatch(...)`. The PostgreSQL implementation (`pg.PgApi`) must implement same-named methods with compatible kwargs. **Behavioral parity is an implicit contract.** Gaps are explicit `NotImplementedError` (`any_mode`, `add_tags`, `merge`, `search depth`, `tag filter` on PG, etc.).

2. **Load/save context manager.** `_with_network(db_path, write=bool)` centralizes:
   - Cache lookup / invalidation by mtime
   - `Storage.load` / `Storage.save` / `Storage.close`
   - Pubsub event diffing on successful writes
   - No writes on exception; no cache update on failed writes

3. **Caching by file mtime.** Reads reuse cached `Network` objects keyed by `(db_path, mtime)`. Writes always reload from disk and update the cache afterwards. `clear_network_cache` is the escape hatch.

4. **Namespacing via premise nodes.** `ns:active` is the "this agent is trusted" premise. Adding a belief with `namespace=X` makes `X:active` a ju
