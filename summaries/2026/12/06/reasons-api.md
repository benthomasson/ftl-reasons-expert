---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# File: reasons/api.py

# `reasons/api.py` — Functional API for the Reason Maintenance System

## Purpose

This is the **single public entry point** for every operation on the belief network — used by the CLI (`reasons/cli.py`), the MCP server (`reasons/mcp_server.py`), LangGraph tools, and scripts. Its job is to hide three things from callers:

1. **Storage lifecycle** — every function opens the SQLite DB, loads the `Network`, operates, saves, and closes.
2. **Dual-backend complexity** — every function transparently dispatches to PostgreSQL when `pg_conninfo` is passed, and to SQLite otherwise.
3. **Argparse / CLI plumbing** — the API takes typed kwargs and returns JSON-serializable `dict`s (or `str` for text exports).

The module is essentially a **facade** over `Storage`, `Network`, and ~30 sibling modules (`check_stale`, `review`, `repair`, `contradictions`, `cluster`, `derive`, `import_agent`, `import_beliefs`, `export_markdown`, `export_card`, `report_*`, `verify`, `merkle`, `compact`, `build_wiki`, `pg`, `mind_service`, `hf`, etc.). It is ~2500 lines but the surface is largely uniform: parse args → dispatch → load/operate → save → return dict.

---

## Key Components

### Constants
- `DEFAULT_DB = "reasons.db"` — default database path.
- `SOURCE_TYPES = {"code", "document", "self-description", "derived"}` — validated in `add_node`.
- `_STOP_WORDS` / `_TOPIC_STOP_WORDS` — English stopword lists used by `lookup` and `topics`.
- `NEGATIVE_BATCH_SIZE = 50`, `NEGATIVE_TERMS`, `NEGATIVE_CLASSIFY_PROMPT` — used by `list_negative` for keyword pre-filter + LLM classification.

### Infrastructure helpers (module-private)

| Function | Contract |
|---|---|
| `_is_visible(node, visible_to)` | Node visible iff every tag in `node.metadata["access_tags"]` is in `visible_to`. Empty tags → visible. |
| `_get_node_tags(db_path, node_ids=None)` | Reads `node_tags` table directly. Returns `{node_id: [tag,...]}`. Empty list means "no results". |
| `_filter_by_tags(node_ids, tag_filters, db_path)` | Applies `{"tag": [...], "topic": [...]}` filter — AND across keys, OR within values. `tag` key requires exact match; other keys auto-prefix (`topic:networking`). |
| `_resolve_namespace(node_id, namespace)` | Prefixes with `namespace:` **only if** the ID has no colon. Avoids double-prefixing. |
| `_with_network(db_path, write=False)` | Context manager. Read: reuses cache keyed by `(mtime, Network)`. Write: loads fresh, saves on `__exit__`, updates cache, and publishes pubsub events if any subscriber exists. |
| `_pg_dispatch(pg_conninfo, domain_id, method, **kwargs)` | Opens `PgApi`, calls `getattr(pg, method)(**kwargs)`. |
| `_cascade_depth(net, target_id, retracted_id)` | BFS over `node.dependents` to find shortest justification path length. |
| `_node_depth(nid, net, memo)` | Recursive depth where premises=0, derived=max(antecedent depths)+1; memoized, cycle-guarded. |
| `clear_network_cache(db_path=None)` | Drops one path or the whole `_network_cache`. |

### Query / read functions
- `get_status(...)` — filtered node list + aggregate counters (`in_count`, `out_count`, `by_namespace`, `challenged_count`, `superseded_count`), paginated with `limit`/`offset`.
- `get_stats(db_path)` — pure SQL: counts `nodes`, `nogoods`, and blocked/blocker pairs by comparing `outlist_json` against IN nodes. **Does not load the network.**
- `show_node(...)` — full detail: justifications, dependents, tags, sources; raises `PermissionError` if not visible.
- `explain_node`, `trace_assumptions`, `trace_access_tags` — delegate to `net.explain`, `net.trace_assumptions`, `net.trace_access_tags`. `trace_assumptions` additionally filters premises by visibility.
- `list_nodes(...)` — combines `status`, `namespace`, `premises_only`, `has_dependents`, `challenged`, `label`, `tag`, depth range, review-age filters, `by_impact`, `sort`, `limit`/`offset`.
- `list_gated(...)` — groups OUT nodes by IN `outlist` blocker: `{"blockers": {bid: {text, gated[]}}, ...}`.
- `list_nogoods`, `list_namespaces`, `list_repos`, `topics`, `list_clusters`, `list_negative`.
- `search(...)` — tiered full-text search (see Flow).
- `lookup(...)` — simpler all-terms scan over ID/text/source/depth/deps; also has progressive relaxation.
- `compact(...)` — token-budgeted summary; special `format="names-only"` path bypasses PG and enumerates IDs.

### Write / mutation functions
- `add_node(...)` — union of typed args; `any_mode` expands an SL into one justification per antecedent (OR semantics). Auto-creates `ns:active` premise when `namespace` is given and prepends it to justifications.
- `add_justification(...)` — requires `sl`, `cp`, or `unless`; same `any_mode`/namespace handling.
- `retract_node(...)`, `assert_node(...)`, `propagate(...)` — cascade and return `went_out`/`went_in`. `retract_node` also emits `restoration_hints` (surviving SL premises).
- `what_if_retract`, `what_if_assert`, `what_if_supersede` — deep-copy the network, mutate in memory, **never save**. Return `{retracted, restored, total_affected}` sorted by `(depth, id)`.
- `convert_to_premise`, `remove_justification`, `summarize`, `supersede`, `supersede_with_text`, `set_metadata`, `mark_duplicate`, `mark_superseded`, `challenge`, `defend`, `add_nogood`, `defeat_justification`, `defeat_with_scope`, `migrate_retract_to_defeaters`.

### Search internals
- `_fts_search(query, db_path)` — FTS5 query with stopwords removed, progressive relaxation dropping terms (budget 50), falling back to `[]` on `sqlite3.OperationalError` (no FTS5 table).
- `_or_search(query, db_path, net)` — splits on `|`, merges with `_merge_ranked`.
- `_merge_ranked(ranked_lists)` — a node's position = best `(pos, alt)` across lists; tiebreak by hit count, alt order, then ID.
- `_regex_search(query, net)` — compiles regex, searches ID + text.
- `_format_{markdown,json,minimal,compact,names_only}` — formatting layer.

### Imports / exports
- `export_network(...)` — full dict `{meta, nodes, nogoods, repos}`; nodes include tags/sources (loaded via SQL).
- `export_markdown(...)` / `export_card(...)` — in PG mode, reconstruct a transient `Network` from `export_network` output, wire dependents, then call the exporter.
- `import_beliefs`, `import_agent`, `sync_agent`, `import_json`, `import_hf`, `import_api` — importers; JSON path is lossless round-trip including truth values, timestamps, tags, sources, nogoods, repos.
- `publish_hf`, `export_api`.

### Staleness / integrity
- `check_stale`, `check_quotes`, `check_integrity`, `backfill_hashes`, `hash_sources`, `pin_sources`, `pin_update`, `pin_lines`.

### Review / repair / contradictions / dedup
- `review_beliefs`, `review_justifications`, `review_premises`, `repair_premises`, `repair_smuggled`, `repair` (= `research`), `propose_update`, `store_llm_proposals`.
- `detect_contradictions`, `write_contradiction_plan`, `parse_contradiction_plan`, `apply_contradiction_plan`.
- `deduplicate`, `write_dedup_plan`, `parse_dedup_plan`, `apply_dedup_plan` — commonly accompanied by helper `_rewrite_dependents(net, old_id, new_id)` which redirects justifications and the reverse `dependents` index.

### Proposals subsystem (own SQL layer)
- `_proposals_db`, `_next_proposal_id`, `_stale_older_pending` — small SQLite helpers that create the `proposals` table on demand via `PROPOSALS_SCHEMA`, ALTER-add `tags_json` if missing.
- `propose_retraction`, `propose_supersession`, `propose_addition`, `propose_nogood` — compute impact via `what_if_*`, auto-stale older pending proposals for the same `(target, action)`, insert a `pending` row. Never mutate truth values.
- `list_proposals`, `show_proposal`.
- `accept_proposal` — re-loads, re-validates node existence/truth/text-hash (and `new_id` collision for supersede), then calls the appropriate mutation, then **guards the final UPDATE with `AND status = 'pending'`** as a concurrent-accept race check.
- `reject_proposal`, `withdraw_proposal`.

### Sync / merge
- `sync_status(network_file, db_path)` — diffs JSON export vs live DB via `_compute_sync_diff`.
- `merge_networks(theirs_file, strategy, dry_run, ...)` — three-phase merge: trivial add of `only_theirs`, detect conflicts, resolve by `ours`/`theirs`/`newest`/`interactive`. Uses `_merge_add_node` for topological insertion.

---

## Patterns

### 1. Context-manager load/save/close with mtime cache
`_with_network(db_path, write=False)` is the workhorse:

```python
mtime = os.path.getmtime(db_path)
cached = _network_cache.get(db_path)
if cached and cached[0] == mtime and not write:
    self.network = cached[1]        # fast read
else:
    self.store = Storage(db_path)
    self.network = self.store.load()
```

On `__exit__`:
- If `write` and no exception: `store.save(...)`, then if there are pubsub subscribers, diff `truth_value` before/after and `pubsub.publish(...)`.
- Always closes the store.
- Updates cache **only when the write did not raise** — failed writes never poison the cache.

### 2. Dual-backend dispatch at the top of most functions
```python
if pg_conninfo:
    return _pg_dispatch(pg_conninfo, domain_id, "method_name", **kwargs)
```
Some functions explicitly raise `NotImplementedError` on PG (`any_mode`, `add_tags`, `remove_tags`, `get_tags`, `add_source`, `check_quotes`, `merge_networks`). Others (`list_nodes`) check *which parameters* are unsupported and raise a descriptive error naming them.

### 3. Simulation via deep copy
`what_if_*` (and `propose_*`, which call `what_if_*` to compute impact) `copy.deepcopy(net)` before mutating so the `_network_cache` copy stays pristine. They use `write=False` so `__exit__` does **not** persist.

### 4. Namespace prefixing
`_resolve_namespace` skips prefixing if the ID already contains `:`. `add_node`/`add_justification` prepend the `ns:active` premise as the first SL antecedent, ensuring every namespaced belief inherits the namespace's trust gate.

### 5. Access-tag subset check
`_is_visible(node, visible_to)` requires `set(metadata["access_tags"]) <= set(visible_to)`. Used in ~15 places; some functions (`show_node`, `explain_node`, `trace_*`, `check_quotes`) raise `PermissionError` when the target is not visible, others just filter results.

### 6. Progressive relaxation
Both `lookup` and `_fts_search` drop query terms (down to `max(1, len//2)`) with a budget cap (`50`) to still return *something* when the full AND yields nothing.

### 7. Proposal staging
`propose_*` never touches truth values — it snapshots `{truth_value, text_hash}` and pre-computed `what_if_*` impact. `accept_proposal` re-validates against the live state (drift, ID collisions) and marks the proposal `stale` **before** applying, then updates with `WHERE id = ? AND status = 'pending'` as a race guard.

### 8. Direct SQL for lightweight reads
`get_stats`, `_get_node_tags`, `_filter_by_tags`, `add_tags`, `add_source`, `show_node`'s tags/sources block, `_proposals_db` — all bypass `Network` loading to keep these cheap.

---

## Dependencies

### What it imports (critical)
- **Core objects**: `Justification`, `Node`, `Nogood`, `Network` (from `.` and `.network`), `Storage`, `PROPOSALS_SCHEMA` (from `.storage`).
- **Cross-cutting**: `.pubsub`, `.metadata.build_meta`, `.pg.PgApi`.
- **Domain logic** (lazy imports in many functions): `check_stale`, `check_quotes`, `merkle`, `compact`, `derive`, `review`, `review_justifications`, `review_premises`, `repair`, `repair_premises`, `propose_update`, `contradictions`, `cluster`, `import_agent`, `import_beliefs`, `export_markdown`, `export_card`, `report_gated`, `report_belief`, `verify`, `build_wiki`, `hf`, `mind_service`, `ask`, `llm`.
- **Stdlib**: `sqlite3`, `json`, `re`, `copy`, `os`, `sys`, `Path`, `datetime`, `timezone`, `combinations`, `deque`, `defaultdict`, `timedelta`, `tempfile`, `random`.

Most domain imports are **lazy** (inside functions) to avoid circular imports and to keep module load light.

### What imports it (from `imported_by`)
- **Primary consumers**: `reasons/cli.py`, `reasons/mcp_server.py`, `reasons/ask.py`, `reasons/contradictions.py`, `reasons/derive.py`, `reasons/repair.py`, `reasons/pg.py`, and the mirror `reasons_lib/api.py`.
- **~35 test files** — essentially every test imports `api` and drives the system through these functions. This makes the public function contracts the real test surface.

The `reasons_lib/` package appears to mirror `reasons/` (likely a published copy or vendored snapshot); `reasons_lib/api.py` is listed as reading *this* file, which suggests the two are kept in lockstep.

---

## Flow

1. **Entry**. Caller supplies kwargs and (usually) `db_path=DEFAULT_DB`.
2. **Backend branch**. Function checks `pg_conninfo`:
   - Truthy → `_pg_dispatch(...)` and return.
   - Falsy → continue on SQLite path.
3. **Load**. Either:
   - `with _with_network(db_path, write=...) as net:` → load/cache → mutate → save on exit.
   - Direct `sqlite3.connect(db_path)` for tag/source/proposal/stats queries.
4. **Operate**. Either `net.<method>(...)` or module-level logic (sorting, filtering, formatting).
5. **Return**. Build JSON-serializable dict (or markdown str); helpers like `_format_*`, `export_*` do the presentation.
6. **Save** (write path only). `_with_network.__exit__` writes via `Storage.save`, publishes pubsub change events if subscribers exist, updates cache.
7. **Simulation flow** (`what_if_*`): load with `write=False` → `copy.deepcopy` → mutate → snapshot `before` → return diff of truth values; the cache keeps the *unretracted* copy.

The **search flow** is worth calling out specifically:

```
if regex:               matched_ids = _regex_search(...)
elif "|" in query:      matched_ids = _or_search(...)     # _merge_ranked
else:                   matched_ids = _fts_search(...)    # + progressive relaxation
                        if not matched_ids: _substring_search(...)
→ filter OUT (unless include_out)
→ filter namespace prefix
→ filter by _is_visible
→ filter by _filter_by_tags
→ sort (newest/oldest if requested)
→ paginate (offset, limit)
→ BFS neighbor expansion along antecedents + dependents (depth hops)
→ filter neighbors similarly
→ _format_{markdown,json,minimal,compact,names_only}
```

---

## Invariants

- **`source_type` must be in `SOURCE_TYPES`** — `add_node` raises `ValueError` otherwise.
- **One justification type per call** — `add_justification` requires exactly one of `sl`, `cp`, or `unless`.
- **`any_mode` unsupported on PostgreSQL** — raises `NotImplementedError` in both `add_node` and `add_justification`.
- **No self-duplication** — `mark_duplicate` and `mark_superseded` raise `ValueError` if source == target.
- **Nogood needs ≥ 2 claims** — `propose_nogood` raises `ValueError`.
- **`defeat_*` needs valid index** — out-of-range `justification_index` raises `IndexError`; a node with no justifications raises `ValueError`.
- **Write paths must go through `_with_network(write=True)`** — every mutation function uses it, so cache/DB stay coherent.
- **Simulation must not persist** — `what_if_*` uses `write=False` and `copy.deepcopy`.
- **`_resolve_namespace` never double-prefixes** — only if `":" not in node_id`.
- **`accept_proposal` is atomic and drift-checked** — a `WHERE status = 'pending'` guard prevents races; drift (truth change, text hash change, ID collision) marks `stale` without applying.
- **Import is topological** — `import_json` and `merge_networks` add nodes whose antecedents are already present first; a fallback pass adds the rest if no progress is made.
- **A node's visibility is all-or-nothing** — `_is_visible` requires *every* tag in `visible_to`; filtering is not partial.

---

## Error Handling

- **`FileExistsError`** — `init_db` when `db_path` exists and `force=False`.
- **`FileNotFoundError`** — importers (`import_beliefs`, `import_agent`, `sync_agent`, `import_json`, `import_hf`, `import_api`, `merge_networks`) when a source path is missing.
- **`KeyError`** — missing node/proposal (`show_node`, `explain_node`, `trace_*`, `what_if_*`, `defeat_*`, `show_proposal`, `accept_proposal`, `reject_proposal`, `withdraw_proposal`).
- **`PermissionError`** — access-tag check fails on `show_node`, `explain_node`, `trace_assumptions`, `trace_access_tags`, `check_quotes` (only when `node_id` is explicitly given).
- **`ValueError`** — invalid `source_type`, unknown `merge_networks` strategy, self-duplicate/supersede, unknown proposal action, already-resolved proposal.
- **`IndexError`** — out-of-range justification index in `defeat_justification` / `defeat_with_scope`.
- **`NotImplementedError`** — PG-unsupported parameter combinations (`any_mode`, `add_tags`, `remove_tags`, `get_tags`, `add_source`, `check_quotes`, `merge_networks`, and per-param checks in `list_nodes` / `search`).
- **`sqlite3.OperationalError` is swallowed** in `_fts_search` and in `check_quotes`'s `node_sources` query — both fall back to empty results rather than failing the call.
- **LLM classification failures** (`list_negative`, `classify_defeat_reason_types`) are captured as `errors` entries rather than raised.
- **`verify_belief`** catches `Exception` around `retract_node` and stamped writes, collecting failures into `retract_failed` / `stamp_failed` arrays rather than aborting.
- **`merge_networks`** deliberately surfaces a structured `conflict_details` payload for `interactive` strategy rather than raising.

---

## Topics to Explore

- [file] `reasons/storage.py` — Defines `Storage.load`/`save`, `PROPOSALS_SCHEMA`, and the actual persistence contract the `_with_network` context manager depends on.
- [function] `reasons/network.py:Network` — The in-memory graph the API drives; explore `retract`, `assert_node`, `recompute_all`, `explain`, `trace_assumptions`, `supersede` to see the TMS engine behind the API calls.
- [function] `reasons/pubsub.py:compute_changes` / `reasons/pubsub.py:publish` — The write-path event publication contract invoked from `_with_network.__exit__`.
- [file] `reasons/pg.py` — The PostgreSQL backend; shows how `_pg_dispatch` methods are implemented and which parameters are actually supported there.
- [general] `proposals-lifecycle` — Trace `propose_retraction` → `what_if_retract` snapshot → `accept_proposal` re-validation → final UPDATE with `status='pending'` guard, to understand how concurrent state changes are reconciled.

## Beliefs

- `api-is-a-functional-facade` — `reasons/api.py` exposes standalone functions that manage `Storage` open/save/close internally and return JSON-serializable dicts.
- `network-cache-keyed-by-mtime` — `_network_cache` is keyed by `(db_path, mtime)` so read-only calls reuse an unchanged in-memory `Network` without touching disk state.
- `write-path-invalidates-cache` — Every mutation function runs inside `_with_network(write=True)`, which loads fresh, saves on clean exit, and only then updates the cache.
- `pg-dispatch-requires-pg-conninfo` — Every dual-backend function checks `pg_conninfo` at the top and delegates through `_pg_dispatch` rather than importing `PgApi` eagerly.
- `access-tags-subset-visibility` — `_is_visible` requires every tag in `node.metadata["access_tags"]` to appear in the caller's `visible_to` list; empty tags make a node always visible.
- `namespace-prefix-skips-fully-qualified-ids-headless` — `_resolve_namespace` prefixes with `namespace:` only when the ID contains no `:` (cross-namespace references stay untouched).
- `what-if-operations-deep-copy-network` — All `what_if_*` functions `copy.deepcopy` the cached `Network` and use `write=False`, so simulation never persists and never corrupts the cache.
- `accept-proposal-revalidates-then-applies` — `accept_proposal` re-checks truth/value/text-hash drift and `new_id` collisions before applying, marking the proposal `stale` if state changed, and races are resolved by the `WHERE status = 'pending'` guard.
- `fts-relaxation-capped-at-fifty` — `_fts_search` relaxes by dropping query terms in decreasing-size combinations with a global budget of 50 FTS queries before giving up.
- `any-mode-pg-unsupported` — Both `add_node` and `add_justification` raise `NotImplementedError` when `any_mode=True` and `pg_conninfo` is set.
- `source-type-validated-on-add-node` — `add_node` rejects any `source_type` outside `{"code", "document", "self-description", "derived"}` with `ValueError`.
- `import-json-restores-truth-values-exactly` — `import_json` re-asserts each node's target `truth_value` via `net.retract`/`net.assert_node` and overwrites `reviewed_at` / `verified_at` / `retracted_at` afterward, making the export/import a lossless round-trip.
