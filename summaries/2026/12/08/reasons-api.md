---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# File: reasons/api.py

# `reasons/api.py` — Functional API for the Reason Maintenance System

## 1. Purpose

This module is the **public, stateless functional API** for the Reason Maintenance System (RMS). Its one responsibility: give any Python caller (the CLI, MCP server, LangGraph tools, scripts) **plain functions** that open a database, do one thing, save if needed, and close — so callers never have to manage `Storage` lifecycle, transactions, or `argparse`.

Every function in this file:
- takes `db_path: str = DEFAULT_DB` (and optionally `pg_conninfo/domain_id` for the PostgreSQL backend),
- returns a **JSON-serializable `dict`** (or `str` for text-format endpoints such as `lookup`, `search`, `compact`, `export_markdown`, `export_card`),
- raises Python exceptions for programmer errors rather than returning error dicts.

It is the single seam between the domain logic in `network.py`, `storage.py`, `pg.py` and the outside world (`cli.py`, `mcp_server.py`, tests, and the mirrored `reasons_lib/api.py`).

## 2. Key Components

### Configuration constants
- `DEFAULT_DB = "reasons.db"` — default SQLite path used everywhere.
- `_network_cache: dict[str, tuple[float, Network]]` — the mtime-keyed LRU-ish cache; `clear_network_cache()` clears it globally or per path.
- `SOURCE_TYPES = {"code", "document", "self-description", "derived"}` — the whitelist enforced by `add_node` when `source_type` is provided.
- `_STOP_WORDS`, `_TOPIC_STOP_WORDS` — stopword sets used by `lookup`/`search`/`topics`.
- `NEGATIVE_TERMS`, `NEGATIVE_BATCH_SIZE`, `NEGATIVE_CLASSIFY_PROMPT` — the keyword + LLM classifier behind `list_negative`.

### Core infrastructure helpers
- `_is_visible(node, visible_to)` — access-tag gate: node visible iff every tag in `node.metadata["access_tags"]` is in `visible_to`; nodes with no tags are always visible.
- `_get_node_tags(db_path, node_ids)` / `_filter_by_tags(node_ids, tag_filters, db_path)` — pull tags from the `node_tags` table and apply AND-of-ORs filter semantics (`{"topic": [...]}` auto-prefixes to `topic:`, `{"tag": [...]}` matches tags verbatim).
- `_resolve_namespace(node_id, namespace)` — prefixes `namespace:` unless the ID already contains `:` (so cross-namespace references survive).
- `_with_network(db_path, write=False)` — the **load/operate/save context manager**, described in Flow below.
- `_pg_dispatch(pg_conninfo, domain_id, method_name, **kwargs)` — routes a call to `PgApi(pg_conninfo, domain_id).<method_name>(...)`.
- `_cascade_depth(net, target_id, retracted_id)` — BFS over `node.dependents` to compute cascade depth for what-if reports.
- `_node_depth(nid, net, memo)` — recursion/memo DFS for `list_nodes`'s `min_depth`/`max_depth`/`sort=depth`.
- `_id_match_rank(node_id, query)` — 0/1/2 ranking used to float ID-name matches to the top of `lookup`.

### Mutation entry points
- `init_db`, `ensure_namespace`, `list_namespaces`
- `add_node` (with `any_mode` expansion, outlist-only justifications, namespace auto-dependency on `ns:active`)
- `add_justification`, `remove_justification`, `retract_node`, `assert_node`, `propagate`
- `what_if_retract`, `what_if_assert`, `what_if_supersede` — all deep-copy the loaded `Network` and **never persist**.
- `supersede`, `supersede_with_text`, `summarize`, `convert_to_premise`, `set_metadata`
- `mark_duplicate`, `mark_superseded`
- `defeat_justification`, `defeat_with_scope`, `migrate_retract_to_defeaters`, `classify_defeat_reason_types`
- `challenge`, `defend`, `add_nogood`

### Read / query entry points
- `get_status`, `get_stats`, `show_node`, `list_nodes`, `get_belief_set`, `get_log`
- `explain_node`, `trace_assumptions`, `trace_access_tags`, `find_culprits`
- `lookup`, `search` (FTS5, OR-pipe, regex, substring fallback), `topics`, `compact`
- `list_gated`, `list_nogoods`, `list_negative`, `list_clusters`
- `list_proposals`, `show_proposal`

### Persistence / transport
- `export_network`, `export_markdown`, `export_card` (with a stub-network reconstruction path when `pg_conninfo` is used)
- `import_beliefs`, `import_agent`, `sync_agent`, `import_json`, `import_hf`, `import_api`, `export_api`, `publish_hf`
- `sync_status`, `merge_networks` — three-phase merge (trivial / detect / resolve) with strategies `ours | theirs | newest | interactive`.

### Staleness / integrity / provenance
- `check_stale`, `hash_sources`, `pin_sources`, `pin_update`, `pin_lines`, `check_quotes`, `check_integrity`, `backfill_hashes`

### Embeddings
- `embed_nodes`, `embed_check`, `similar`, plus `_embedding_texts`. These raise `NotImplementedError` for PG.

### LLM-driven workflows
- `derive_prompt`, `derive_apply`
- `review_beliefs`, `review_justifications`, `review_premises`
- `repair_premises`, `repair_smuggled`, `repair` (= `research`), `propose_update`, `store_llm_proposals`
- `detect_contradictions`, `write_contradiction_plan`, `parse_contradiction_plan`, `apply_contradiction_plan`
- `deduplicate`, `write_dedup_plan`, `parse_dedup_plan`, `apply_dedup_plan`
- `build_wiki`, `report_gated`, `report_belief`, `verify_belief`

### Proposal state machine (SQLite proposals table)
- `_proposals_db`, `_next_proposal_id`, `_stale_older_pending`
- `propose_retraction`, `propose_supersession`, `propose_addition`, `propose_nogood`
- `list_proposals`, `show_proposal`, `accept_proposal`, `reject_proposal`, `withdraw_proposal`

## 3. Patterns

**Context-manager per operation.** Every state-touching function uses `with _with_network(db_path, write=...) as net:`. `_with_network` is a hand-rolled context manager class `_Ctx` (not `@contextmanager`), which is what lets it distinguish read vs. write on entry/exit and cache by file `mtime`.

**Dual-backend dispatch.** Every public function starts with `if pg_conninfo: return _pg_dispatch(...)`. Unsupported features raise `NotImplementedError(...)` with a message naming the parameter (e.g. `any_mode`, `depth`, `tag`, `add_tags`, `check_quotes`, `embed`). This keeps SQLite as the reference implementation and PostgreSQL a strict subset.

**JSON-serializable dict returns.** Every operation returns a dict; write paths often return structured diffs, e.g. `retract_node` -> `{"changed", "went_out", "went_in", "restoration_hints"}`.

**Namespace prefixing with `_resolve_namespace`.** A single ID can be used with or without a namespace; `_resolve_namespace` handles both. Justifications are also rewritten before storing.

**Lazy imports inside functions.** Heavy or circular dependencies (`numpy`, `embeddings`, `llm`, `review`, `cluster`, `derive`, `check_stale` submodules, `pg`) are imported *inside* the functions that need them, so import of `api.py` stays cheap and cycles with `network`, `storage`, etc. are avoided.

**Deep-copy for what-if.** `what_if_retract`, `what_if_assert`, `what_if_supersede` `copy.deepcopy(net)`, mutate the copy, report, and don't save. This is essential because `_with_network(..., write=False)` may hand back the *shared cached* `Network`.

**Formatting via private helpers.** Search output is rendered by `_format_markdown`, `_format_json`, `_format_minimal`, `_format_compact`, `_format_names_only`; search-path selection by `_fts_search`, `_or_search`, `_regex_search`, `_substring_search`. These are pure formatters/search backends.

**Proposal workflow as staged writes.** LLM-reviewed changes are staged as pending rows (with snapshot + impact), re-validated on accept, and either applied atomically or `_mark_stale`'d on drift. This lets LLM proposals be reviewed before touching truth values.

**Defeater creation is graph-native.** `defeat_justification` and `defeat_with_scope` create premise nodes and append the defeater ID to `justification.outlist` rather than stringifying retraction; the graph's `recompute_all()` propagates OUT.

## 4. Dependencies

### Internal imports (subject to circularity rules)
- `from . import Justification` — the `Justification` type re-exported from `network`.
- `from .storage import PROPOSALS_SCHEMA, Storage` — schema DDL + persistence.
- `from .network import Network` — needed for reconstructing networks from PG exports.
- `from .pg import PgApi` — lazily imported inside `_pg_dispatch`.
- `from .metadata import build_meta` — export meta builder.
- `from . import pubsub` — change detection / publish on writes.
- Everything else (check_stale, check_quotes, merkle, compact, embeddings, derive, review, repair, cluster, build_wiki, report_*, ask, verify, llm, hf, mind_service, import_*, export_card) is **imported lazily per function**.

### What depends on it (via `reasons/…`)
- `reasons/cli.py` — the CLI is a thin wrapper over this module.
- `reasons/mcp_server.py` — MCP tool handlers are thin wrappers.
- `reasons/pg.py` — the PostgreSQL backend mirrors the API surface; `PgApi` methods correspond to functions here.
- `reasons/ask.py`, `reasons/contradictions.py`, `reasons/derive.py`, `reasons/repair.py` — call back into `api.py` for graph access.
- `reasons_lib/api.py` — a mirrored library-target copy.
- ~50 test modules under `tests/`.

## 5. Flow

### Read path
```
caller -> api function (visible_to=..., db_path=...)
  -> _with_network(db_path, write=False)
       -> os.path.getmtime(db_path)
       -> hit? return cached Network
       -> miss?  Storage(db_path).load() -> Network
  -> operate read-only
  -> __exit__: close store; refresh cache entry if not (write and error)
```

### Write path
```
caller -> api function (write=True)
  -> _with_network(db_path, write=True)
       -> ALWAYS Storage(db_path).load() (fresh; cache ignored)
       -> __enter__: if pubsub.has_subscribers -> snapshot truth_values
  -> mutate Network
  -> __exit__ (no exception):
       store.save(net)
       if _before is not None: compute_changes + publish
       store.close()
       cache[db_path] = (new mtime, net)
```

### Search (`search(...)`)
1. `_fts_search` (FTS5 with porter stemmer, relaxes the query tuple-by-tuple up to `_MAX_RELAXATION_QUERIES = 50` if no hits), or `_or_search` (union pipes), or `_regex_search`, or `_substring_search` (fallback when FTS returns empty).
2. Apply **namespace** filter, **visibility** (`_is_visible`), **tag** filter (`_filter_by_tags`).
3. Drop OUT beliefs unless `include_out=True`; optionally record the dropped IDs into `out_hidden` before dropping them.
4. Sort by `relevance | newest | oldest` on `created_at`.
5. Paginate by `offset/limit`.
6. Optionally expand `depth` hops via BFS over antecedents/dependents; filter OUT + invisible neighbors.
7. Dispatch to a `_format_*` renderer.

### Export / Import
- `export_network` joins tables to include `tags` and `sources`, strips `_`-prefixed metadata, and (with `visible_to`) filters nodes and nogoods.
- `import_json` does a **topological pass** over the JSON nodes so antecedents exist before dependents; adds nodes, then forcibly overrides `truth_value` (`net.retract`/`net.assert_node`) to match the snapshot, then restores timestamps, then imports nogoods, repos, and (after writing) tags/sources via raw SQL `INSERT OR IGNORE`.

### Proposal write path
```
propose_retraction(target_id)
  -> _with_network(write=False): validate node IN, snapshot {truth_value, text_hash}
  -> what_if_retract(...)  (impact)
  -> _proposals_db(db_path)
       _stale_older_pending(target, "retract")
       INSERT pending row with snapshot_json + impact_json + tags_json
  -> return {proposal_id, status:"pending", impact, staled}

accept_proposal(proposal_id)
  -> _proposals_db: SELECT pending row -> (action, snapshot, ...)
  -> re-validate against live network: exists? IN? text_hash unchanged? new_id free?
  -> on drift: _mark_stale(reason) and return applied=False
  -> apply via add_node / retract_node / supersede_with_text / add_nogood
  -> UPDATE status='accepted' WHERE status='pending'  (race-safe)
```

## 6. Invariants

- **Stateless surface**: callers never see `Storage` or `Network` objects; every entry point opens its own context and returns a `dict`.
- **Access visibility is uniform**: `_is_visible` is enforced in `show_node`, `explain_node`, `trace_assumptions`, `trace_access_tags`, `get_status`, `list_nodes`, `search`, `lookup`, `export_network`, `compact`, `build_wiki`, `export_markdown`, `export_card`, `list_gated`, `embed_nodes`, `similar`, `check_quotes`, `list_negative`. A node is visible only if **all** its `access_tags ⊆ visible_to`.
- **`what_if_*` never persist**: they deep-copy the network to avoid corrupting the mtime cache (comment at `what_if_retract`: "Work on a copy to avoid corrupting the cached network").
- **Write path always saves and broadcasts**: with no exception the store saves and, if there are subscribers, `pubsub.compute_changes`/`publish` fire.
- **`_resolve_namespace` is idempotent-ish**: a node ID that already has `:` is *not* re-prefixed, so cross-namespace references are preserved.
- **`source_type` whitelist**: `add_node` raises `ValueError` if `source_type` is not in `SOURCE_TYPES`.
- **Justification input**: `add_justification` raises `ValueError("Must provide --sl, --cp, or --unless")` when all three are empty.
- **Self-reference forbidden**: `mark_duplicate`/`mark_superseded` raise `ValueError` on `source_id == canonical_id`.
- **Defeaters require a valid target and index**: `defeat_justification` raises `KeyError` for missing node, `ValueError` for no justifications, `IndexError` out of range; `defeat_with_scope` also requires non-empty `scope_findings`.
- **Proposal IDs are deterministic**: `_next_proposal_id` formats `prop-<target>-<action>-<N>` and `_stale_older_pending` auto-stales previous pendings for the same `(target, action)` — there is always at most one pending proposal per target/action pair.
- **Proposal accept is race-safe**: `UPDATE ... WHERE id = ? AND status = 'pending'`; a `rowcount == 0` returns `{applied: False, status: "stale", ...}` instead of double-applying.
- **IDs are matched first in `lookup`**: nodes whose ID matches the query (exact, case-insensitive, or hyphen/colon-part run) get rank 0/1/2 and are returned before text matches.
- **`import_json` ordering**: nodes are added only when all antecedents/outlist IDs *present in the file* already exist; on no progress, the remaining nodes are added anyway (in the order encountered) to avoid infinite loops.

## 7. Error Handling

- **`KeyError`** for unknown node/proposal IDs (`Node '<id>' not found`, `Proposal '<id>' not found`).
- **`ValueError`** for semantic misuse: self-reference, no SL/CP/unless, bad `source_type`, already OUT, missing snapshot for nogood, unknown merge `strategy`, unknown proposal `action`.
- **`FileNotFoundError`** for every file-taking importer (`import_beliefs`, `import_agent`, `sync_agent`, `import_json`, `merge_networks`, `imported nogoods file`).
- **`PermissionError`** when `visible_to` is provided and `_is_visible` fails in `show_node`, `explain_node`, `trace_assumptions`, `trace_access_tags`, `check_quotes`.
- **`NotImplementedError`** for backend/feature gaps: `any_mode` with PG, `depth`, `tag` in `search`, `add_tags`/`remove_tags`/`get_tags`/`add_source`, `check_quotes`, `embed*`/`similar` with PG, `merge_networks` with PG.
- **Silent fallback in FTS**: `_fts_search` catches `sqlite3.OperationalError` and `sqlite3.DatabaseError` and returns `[]`, letting `search` fall through to `_substring_search`.
- **Best-effort retraction during verify**: `verify_belief` catches `Exception` around `retract_node` and records `retract_failed` in the result rather than raising; same for `stamp_failed`.
- **Repair swallows per-node errors**: `repair_premises` catches update errors per node, sets `r["action"] = "error"`, and continues. `repair_smuggled` / `repair` aggregate status counts instead of raising.
- **Cache update guard**: `_with_network.__exit__` refreshes the cache entry only when `not (write and exc_type is not None)`, so a failed write doesn't poison the cache.
- **`check_quotes` tolerates missing tables**: `except sqlite3.OperationalError` around the `node_sources` query; returns an empty list.
- **`classify_defeat_reason_types`** logs warnings on failed `set_metadata` via returned `errors` list rather than raising.

---

## Topics to Explore

- [file] `reasons/network.py` — Where `Network`, `Node`, `Justification`, `add_node`, `retract`, `assert_node`, `add_justification`, `supersede`, `defeat`, `recompute_all` actually live; every `with _with_network(...) as net` mutation lands there.
- [file] `reasons/storage.py` — Owns `Storage` and `PROPOSALS_SCHEMA`; explains the `save`/`load`/`close` contract that `_with_network` relies on and how tags/sources tables are kept in sync.
- [file] `reasons/pg.py` — The `PgApi` mirror that `_pg_dispatch` routes to; look at which methods exist to know the real PostgreSQL feature ceiling.
- [function] `reasons/api.py:_with_network` — The mtime-cache + write-save-broadcast seam; changing this affects every public function.
- [general] `proposal-lifecycle` — The pending→accepted/rejected/withdrawn/stale state machine, drift re-validation, and the `prop-<target>-<action>-<N>` ID scheme.

## Beliefs

- `all-writes-route-through-_with-network` — Every state-mutating public function acquires a fresh `Storage` via `_with_network(db_path, write=True)` and saves only when the block exits without an exception.
- `what-if-functions-never-persist` — `what_if_retract`, `what_if_assert`, and `what_if_supersede` deep-copy the loaded `Network`, mutate the copy, and never call `store.save`.
- `postgres-backend-is-a-subset` — Any public function that starts with `if pg_conninfo:` either dispatches to `PgApi` or raises `NotImplementedError`; SQLite remains the reference implementation.
- `access-tags-requires-subset-visibility` — A node is visible to `visible_to` iff every tag in `node.metadata["access_tags"]` appears in `visible_to`; nodes without tags are always visible.
- `namespace-prefix-skips-ids-containing-colon` — `_resolve_namespace` only prepends `<namespace>:` when the ID does not already contain `:`, so cross-namespace references survive.
- `accept-proposal-revalidates-against-live-network` — `accept_proposal` re-checks existence, IN/OUT state, `text_hash`, and `new_id` collisions, marks the row `stale` on any drift, and uses `UPDATE ... WHERE status='pending'` to make acceptance race-safe.
- `fts-search-silently-falls-back-to-substring` — `_fts_search` swallows `sqlite3.OperationalError`/`DatabaseError` and returns `[]`, which causes `search()` to call `_substring_search`.
