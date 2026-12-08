---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# File: reasons/pg.py

# `reasons/pg.py` — PostgreSQL-Native Storage Backend

## 1. Purpose

`reasons/pg.py` implements a **PostgreSQL-native backend** for the belief/dependency network. Its role is to be a drop-in structural equivalent of the in-memory/SQLite network (see `reasons/storage.py`) but with two explicit goals stated in the module docstring:

1. **Each operation is a SQL transaction — no full-network load/save.** Unlike the file/SQLite backend, state lives durably in Postgres; operations mutate it incrementally.
2. **Concurrent writers and multi-tenant deployment.** Every table is partitioned by `domain_id` (UUID), so many independent networks share one database. All primary keys are `(id, domain_id)` composite keys.

The class `PgApi` re-exposes the same verb set as `reasons/api.py` (`add_node`, `retract_node`, `propagate`, `explain_node`, `import_*`, `compact`, …) so callers can select backend by configuration. It is imported by `reasons/api.py` as an alternate store, and directly exercised by `tests/test_pg.py` and `tests/test_pg_dispatch.py`.

---

## 2. Key Components

### Constants

| Constant | Purpose |
|---|---|
| `SCHEMA` | `CREATE TABLE IF NOT EXISTS` DDL for `rms_nodes`, `rms_justifications`, `rms_nogoods`, `rms_propagation_log`, `rms_network_meta`. All tables carry `domain_id`. |
| `INDEXES` | Non-unique indices plus **GIN indices** on `to_tsvector('english', text)` (FTS), `antecedents`, and `outlist`. These are what make dependency traversal and neighbor expansion cheap. |
| `_require_psycopg()` | Raises a helpful `ImportError` if `psycopg` failed at import time (`psycopg = None`). |

### The `PgApi` class

Construction: `PgApi(conninfo, domain_id)`

- If `conninfo` is a `str`, it opens and **owns** a connection (`autocommit=False`, `_owns_conn = True`).
- Otherwise it accepts an existing `psycopg.Connection`, does not own it (`_owns_conn = False`), and does not close it. This is the injection point tests use.
- Implements `__enter__`/`__exit__`: on exception it calls `self.conn.rollback()`, then `self.close()`.

#### Schema / lifecycle
- `init_db(project_name="")` — creates tables, applies indices, **migrates pre-existing DBs** (adds `source_url` column if missing, then loops over `updated_at`/`reviewed_at`/`verified_at`/`retracted_at`), and seeds `rms_network_meta` with `schema_version` (from `.metadata.SCHEMA_VERSION`), `project_name`, `created_at`, `updated_at`. This is the migration-on-init pattern; there is no separate migration module.

#### Core mutations
- `_add_node_raw(cur, id, text, justifications=None, source, source_url, source_hash, date, metadata, created_at, updated_at)` — **low-level insert, no validation, no cascade, no access-tag inheritance.** Caller must manage the transaction. Computes initial truth via `_compute_truth` (or `"IN"` for a premise) and writes a log row. `date` defaults to `now_ts.isoformat()` — note this mixes "source date" with "creation date" for nodes added without an explicit date.
- `add_node(node_id, text, sl, cp, unless, label, source, source_url, access_tags, namespace, example)` — high-level; enforces uniqueness, parses justifications, applies namespace prefixing, validates refs, then calls `_add_node_raw`. Returns `{node_id, truth_value, type (premise|derived), premise_count}`.
- `add_justification(...)` — appends a justification to an existing node, recomputes truth, propagates, and returns `old_truth_value`/`new_truth_value`/`changed` lists.
- `retract_node(node_id, reason="")` — sets `truth_value='OUT'`, stamps `metadata['_retracted']=True`, `retracted_at`, and propagates.
- `assert_node(node_id)` — reverses retraction, clears `_retracted`, propagates.
- `remove_justification(node_id, index)` — 0-based index must be in range; last remaining justification cannot be removed (use `convert_to_premise`).
- `convert_to_premise(node_id)` — deletes all justifications, forces `IN`, propagates.
- `supersede(old_id, new_id)` — appends `new_id` to `old_id`'s outlist (creating a dummy `SL` justification if `old_id` had none) and records `metadata['superseded_by']`/`['supersedes']`. Then propagates.
- `summarize(summary_id, text, over, source)` — creates a new node whose `SL` justification antecedents are the covered nodes and label `"summarizes"`, records `metadata['summarizes']`, and adds `summarized_by` back on each covered node.

#### Read operations
- `get_status(visible_to=None)`, `list_nodes(status, premises_only, has_dependents, namespace, label, visible_to, limit, offset)` — filtered listings.
- `show_node(node_id, visible_to=None)` — full node with justifications + dependents + timestamps. Raises `KeyError` if missing, `PermissionError` if access-tag gated.
- `search(query, visible_to, format, include_out)` — `plainto_tsquery('english', %s)` OR `id ILIKE`; ranked by `ts_rank`. Then `_expand_neighbors` to include 1-hop matches. Formats: `dict`, `json`, `minimal`, `compact`, `markdown`.
- `lookup(query, ...)` — a *different* search: loads **all** nodes and justifications into memory, builds a "belief block" per node (id, text, source, source_hash, date, `depends_on`, dependents), does all-terms substring matching with stop-word removal, then **progressive relaxation** over combinations of terms with a `_MAX_RELAXATION = 50` combinatorial budget.
- `hash_sources(force=False, repos=None)` — backfills `source_hash` by reading files via `.check_stale.hash_file` / `resolve_source_path`.
- `check_stale(repos, upgrade_hashes, git_aware)` — for every `IN` node with a source, re-hashes. Handles the **16-char truncated hash upgrade** case: if `source_hash` is 16 chars and `current_hash.startswith(source_hash)`, upgrade in one update instead of flagging stale.
- `list_negative(model, skip_llm)` — keyword prefilter with `NEGATIVE_TERMS` from `.api`, then LLM classification in batches (`NEGATIVE_BATCH_SIZE`).
- `list_gated(visible_to)` — finds `OUT` nodes whose `outlist` contains an `IN` node; returns `{blockers: {blocker_id: {text, gated: [...]}}, gated_count, blocker_count}`. Skips nodes with `superseded_by`.
- `topics(limit)` — splits node ids on `[-._:]` and ranks words (excluding `_TOPIC_STOP_WORDS`).
- `export_network(visible_to)` — the inverse of `import_json`; serializes nodes, justifications, nogoods, repos, and `meta` via `build_meta`. `_`-prefixed metadata keys are stripped.
- `trace_assumptions`, `trace_access_tags`, `explain_node`, `get_log`, `get_belief_set` — inspection utilities.

#### Dialectical & backtracking
- `challenge(target_id, reason, challenge_id=None)` — creates a premise node (`metadata['challenge_target']`) and appends it to the target's outlist, then propagates.
- `defend(target_id, challenge_id, reason, defense_id=None)` — creates a "defense" node (a challenge *against the challenge*), sets `defense_target`/`defends` metadata, links the defense as a challenge to the original challenge.
- `add_nogood(node_ids)` — validates all exist, generates `nogood-<sorted ids joined by ->`; if contradiction is active, runs **dependency-directed backtracking** (`_find_culprits_internal`) to pick the least-entrenched premise that `would_resolve` this nogood, retracts it, and propagates. Fallback victim = node with fewest dependents.
- `_find_culprits_internal` / `_trace_assumptions_recursive` / `_entrenchment` — walks each IN nogood node's antecedents down to premises, then scores each premise. **Score = +100 if premise, +50 source, +25 source_hash, +10·dependents, +26 default type bonus (or explicit belief-type mapping AXIOM/WARNING=90, OBSERVATION=80, DERIVED=40, PREDICTED=30, NOTE=10).** Candidates sorted ascending so **least entrenched is sacrificed first**.

#### Namespacing
- `ensure_namespace(namespace)` — inserts `namespace:active` as an `IN` premise with `metadata={'role':'agent_premise'}` if not present.
- `add_node(namespace=...)` — if given, auto-prefixes antecedents/outlists without `:`, and appends `namespace:active` to each justification's antecedents.
- `list_namespaces()` — enumerates `%:active` nodes and counts their sibling beliefs.

#### Import operations
- `import_json(data)` — topological import. Pass repeatedly over `remaining`, resolving nodes whose in-data deps are already added. Same-`len` no-progress pass falls back to inserting everything (dangling refs allowed). After import: `propagate()`, then apply each node's original `truth_value` (with `_retracted` metadata for OUT), then restore exact `updated_at`/`reviewed_at`/`verified_at`/`retracted_at` from import data.
- `import_beliefs(beliefs_text, nogoods_text=None)` — parses via `.import_beliefs.parse_beliefs`, topological order, translates `depends_on`→antecedents, `unless`→outlist, maps `status in (STALE, OUT)` to a post-propagate retraction pass. Handles frontmatter via `strip_frontmatter`.
- `import_agent(agent_name, claims, nogoods, source_path)` — creates a `namespace:inactive` node with `SL(antecedents=[], outlist=[namespace:active])`, then adds each claim as `<ns>:<id>` with every justification's outlist including `inactive_id`. **Result: retracting `namespace:active` makes `namespace:inactive` IN, which defeats every agent belief at once (kill switch).**
- `sync_agent(...)` — "remote wins": adds new, updates changed text/source/metadata/justifications, retracts local-only nodes (`local_agent_ids - remote_ids`), and re-asserts previously-`_retracted` nodes. Calls `propagate()` twice (once before retracting, once after) so the fixpoint handles assert/retract interactions.
- `_import_agent_nogoods(prefix, nogoods)` — prefixes and inserts valid nogoods (≥2 surviving nodes).

#### Internal machinery
- `_compute_truth(cur, node_id)` — **the semantic core.** Fetch all justifications; if none → `"IN"` (premise). Otherwise, batch-fetch referenced truth values, and return `"IN"` if *any* justification has **all antecedents IN and all outlist OUT**. Missing referenced nodes are treated as `"OUT"`.
- `_propagate(cur, changed_id)` — BFS queue of changed nodes; batches dependents via `_find_dependents`, fetches states & justifications in bulk `ANY(...)` queries, recomputes each dependent's truth, and enqueues descendants when changed. Returns `(went_out, went_in)` for the caller to order the mutation response.
- `_find_dependents(cur, node_ids)` — issues **one query per node_id** (not batched): `antecedents @> %s::jsonb OR outlist @> %s::jsonb`. O(N) queries for N changed nodes.
- `_find_culprits_internal` / `_trace_assumptions_recursive` / `_entrenchment` — described above.
- `_log(cur, action, target, value)` — appends to `rms_propagation_log`.
- `_validate_refs(cur, justifications)` — raises `KeyError("Referenced nodes do not exist: ...")` if any antecedent/outlist id is missing.
- `_parse_justifications(sl, cp, unless, label)` — splits comma lists, produces `SL`/`CP` dicts. `unless` applies to both.
- `_is_visible(metadata, visible_to)` — `all(t in visible_to for t in metadata["access_tags"])`.
- `_inherit_access_tags(cur, node_id, justifications)` — unions antecedents' `access_tags` into the node's container. Called after `add_node`, `add_justification`, `summarize`.
- `_format_results` / `_format_markdown` / `_format_json` / `_format_minimal` / `_format_compact` — result renderers selected by `format`.

---

## 3. Patterns

- **Connection ownership flag** (`_owns_conn`): callers may inject a connection (test harness) or pass a DSN. Only `close()` respects ownership; `__exit__` always calls `close()` which is a no-op for non-owned.
- **Transaction-per-method with explicit commit at the end**: every public mutation opens `csv cursor`, does work, then `self.conn.commit()`. Exceptions (from validation) naturally roll back via `__exit__` if called in a `with PgApi(...)` block.
- **What-if via always-rollback**: `what_if_retract`/`what_if_assert` wrap the mutation in `try/finally: self.conn.rollback()` — the diff is captured before rollback. This intentionally performs the real propagation to derive cascade effects, then discards them.
- **Soft deletion spine**: `_retracted=True` in metadata is a separate flag from `truth_value='OUT'`. `_propagate` skips `_retracted` nodes so they don't accidentally come back `IN` even if their justification becomes valid; `assert_node`/`sync_agent` explicitly clear the flag.
- **Namespace + kill-switch convention**: `namespace:active` (premise, IN by default), `namespace:inactive` (`SL([], outlist=[active])`). Every agent belief has `inactive` in its outlist. When `active` is retracted, `inactive` becomes `IN` and defeats all beliefs at once. This is a two-node circuit breaker.
- **JSONB containment for reverse-index lookups**: `antecedents @> '["x"]'::jsonb` avoids maintaining a separate edge table. Requires the GIN index.
- **Metadata as loosely-typed bag with reserved keys**: `_retracted`, `retract_reason`, `superseded_by`, `supersedes`, `summarizes`, `summarized_by`, `challenge_target`, `challenges`, `defense_target`, `defends`, `access_tags`, `agent`, `original_id`, `imported_from`, `role`, `stale_reason`. `_`-prefixed keys are internal and stripped on `export_network`.
- **Composite primary key for multi-tenancy**: `(id, domain_id)` everywhere; `domain_id` is always in WHERE/SELECT/UPDATE.
- **Batched truth lookups**: `_compute_truth` and `_propagate` both pre-fetch `SELECT id, truth_value FROM rms_nodes WHERE id = ANY(%s)` into a local `truth_cache` instead of N queries per antecedent.

---

## 4. Dependencies

### What this module imports
- Runtime: `psycopg` (v3, optional at import — set to `None` if missing).
- Standard lib: `json`, `re`, `deque`, `datetime`/`timezone`, `combinations`, `Path`.
- Internal:
  - `.metadata.SCHEMA_VERSION` (in `init_db`), `.metadata.build_meta` (in `export_network`).
  - `.check_stale.hash_file`, `.check_stale.resolve_source_path`.
  - `.api._STOP_WORDS`, `.api._TOPIC_STOP_WORDS`, `.api.NEGATIVE_TERMS`, `.api.NEGATIVE_CLASSIFY_PROMPT`, `.api.NEGATIVE_BATCH_SIZE`.
  - `.llm.invoke_model` (only when `skip_llm=False` in `list_negative`).
  - `.import_beliefs.parse_beliefs` / `parse_nogoods` / `strip_frontmatter`.
  - `.import_agent._topo_sort_claims`.
  - `.api._STOP_WORDS` — note: **imported inside `lookup`** (deferred) not at module level, and `lookup` imports it from `reasons.api` (not `.api`), unlike the other credits.

### What imports this module
- `reasons/api.py` — selects `PgApi` based on config/DSN.
- `reasons_lib/pg.py` — a vendored/subclassing mirror.
- `tests/conftest.py` — provides a `pg` fixture (likely skips when no `PG_DSN`).
- `tests/test_pg.py` — primary behavioral suite.

### Note on dead imports
`from psycopg.rows import dict_row` is imported but never used — all cursors read tuples positionally. Row access is `row[0]`, `row[1]`, etc.

---

## 5. Flow

Take `add_justification("A", sl="B,C", unless="D")` as the canonical flow:

1. Resolve namespace prefix if requested.
2. `SELECT truth_value FROM rms_nodes WHERE id=%s AND domain_id=%s` — capture `old_value`; `KeyError` if not found.
3. `_parse_justifications(sl, cp, unless, label)` → e.g. `[{"type":"SL","antecedents":["B","C"],"outlist":["D"],"label":""}]`.
4. `_validate_refs(cur, justifications)` → confirms `B, C, D` exist (raises `KeyError` otherwise).
5. `INSERT INTO rms_justifications ...` (one per parsed justification).
6. `_inherit_access_tags(cur, node_id, justifications)` → fetch antecedent metadata, union `access_tags`, `UPDATE rms_nodes SET metadata=...`.
7. `new_value = _compute_truth(cur, node_id)` — batch-fetch `B,C,D` truth values, evaluate all justifications.
8. If `old_value != new_value`:
   - `UPDATE rms_nodes SET truth_value=...`
   - `_propagate(cur, node_id)` — BFS through dependents, updating each.
   - `changed` = `[node_id] + went_out + went_in`.
9. `_log(cur, "add-justification", node_id, new_value)`.
10. `self.conn.commit()`.
11. Return dict with `old_truth_value`, `new_truth_value`, `changed`.

**Propagation walk** (`_propagate`):

- Seed the queue with `changed_id`; a `visited` set prevents cycles.
- Drain the queue in batches (BFS levels), call `_find_dependents` on the batch (via one JSONB containment query per node — note: this is the only non-batched part, so propagation cost is O(affected × queries)).
- For each dependent, fetch state (`SELECT ... WHERE id = ANY(...)`) and its justifications; batch-fetch all referenced truth values into `truth_cache`.
- Skip dependents with `metadata['_retracted']`.
- Skip premises (no justifications) — they keep their stored truth.
- Recompute via the SL/CP algorithm; when changed, `UPDATE`, log `"propagate"`, mark visited, enqueue.
- Return `(went_out, went_in)`.

**Import flow** (`import_json`) is instructive because it bypasses `_compute_truth` propagation during insertion:

1. Optional `rms_network_meta` upsert from `data["meta"]`.
2. Load existing node ids into `added`.
3. Loop up to `len(remaining)+1` times:
   - For each `remaining` node whose **in-data** dependencies are all in `added`, call `_add_node_raw` and mark added.
   - If no progress, insert everything (dangling refs tolerated) and break.
4. Commit, then `self.propagate()` to fixpoint.
5. Apply each imported `truth_value` (with `metadata._retracted` for OUT, else clear `_retracted`).
6. Restore exact timestamps via individual `UPDATE` per node.
7. Insert nogoods (skip existing ids).
8. Commit.

---

## 6. Invariants

- **`(id, domain_id)` is the primary key on every table.** No cross-domain leakage is possible; every WHERE clause includes `domain_id`. All queries must include `domain_id`.
- **`truth_value ∈ {'IN','OUT'}`** (CHECK constraint). `type ∈ {'SL','CP'}` on justifications.
- **Premises (no justifications) always compute `"IN"`.** `_compute_truth` returns `"IN"` when a node has zero justification rows; `_propagate` skips such nodes so retracting one is only possible via `retract_node`.
- **A derived node is IN iff at least one justification satisfies `all(antecedents IN)` AND `all(outlist OUT)`.** Missing referenced nodes resolve to `"OUT"` — so a dangling antecedent keeps the node OUT (fail-safe) while a dangling outlist node leaves the justification valid (fail-open for defeat).
- **`_retracted` metadata pins a node OUT across propagation.** Even if a justification becomes valid, `_propagate` skips it; `assert_node` is the only path that clears the flag and recomputes.
- **Access tags are monotonically unioned from antecedents** in `_inherit_access_tags`. Once inherited, they cannot be removed via this path; they gate reads via `_is_visible`.
- **Justification index ordering is by `id` ascending** and `remove_justification` treats `index == -1 or >= len` as `IndexError`.
- **The last remaining justification cannot be removed** — `remove_justification` raises `ValueError("has only one justification")`. Use `convert_to_premise`.
- **`namespace:active` is an IN premise with `role='agent_premise'`; `namespace:inactive` is `SL([], outlist=[active])`.** Any agent belief has `inactive` in every justification's outlist. This makes deactivation a single retract.
- **`sync_agent` "remote wins"** — local-only nodes are retracted (soft, `_retracted=True`); nodes present remotely but absent locally are inserted; existing rows are updated to match remote text/source/hash/date/metadata.
- **All what-if queries leave DB unchanged** (`finally: self.conn.rollback()`).
- **`source_hash` truncation**: `len==16 and current.startswith(stored)` is upgradeable (not stale) when `upgrade_hashes=True`; otherwise flagged as `"truncated_hash"` stale.

---

## 7. Error Handling

| Location | Behavior |
|---|---|
| Module import of `psycopg` | Set to `None`; `_require_psycopg()` raises `ImportError` with install instructions on `PgApi.__init__`. |
| `add_node` uniqueness | Raises `ValueError(f"Node '{node_id}' already exists")` if `SELECT 1` returns a row. |
| `add_justification` / `retract_node` / `assert_node` / `remove_justification` / `set_metadata` / `convert_to_premise` / `supersede` / `show_node` / `challenge` / `defend` / `trace_access_tags` | Raise `KeyError(f"Node '{...}' not found")` when the target is missing. |
| `_validate_refs` | Raises `KeyError("Referenced nodes do not exist: ...")` for any missing antecedent/outlist id. |
| `add_nogood` | Raises `KeyError("Node '{nid}' not found")` for each missing nogood member. |
| `defend` | `KeyError` if target or challenge missing; `ValueError("Defense node '{id}' already exists")` if the caller-supplied `defense_id` collides. |
| `remove_justification` | `ValueError` for premise, `IndexError` for out-of-range index, `ValueError` for last justification. |
| `summarize` | `KeyError("Node(s) not found: ...")` for missing `over`; `ValueError("Node '{summary_id}' already exists")` for duplicate. |
| `show_node` / `trace_access_tags` | `PermissionError` when `visible_to` is set and the node's `access_tags` aren't a subset of `visible_to`. |
| `what_if_retract` / `what_if_assert` | `KeyError` for missing node; wrapped in `finally: rollback` so any exception still discards partial writes. |
| `__exit__` | On any exception from a `with PgApi(...)` block: `self.conn.rollback()` then `self.close()`. |
| `list_negative` | Swallows `json.JSONDecodeError` while parsing LLM responses; only extracts the *first* JSON array match. LLM errors propagate out of `invoke_model`. |
| `_format_results` unknown format | Silently falls back to markdown. |
| Missing referenced node during `_compute_truth` / `_propagate` | Treated as `"OUT"` — no exception. This is intentional; imports may temporarily have dangling refs. |

---

## Topics to Explore

- [file] `reasons/api.py` — the sibling non-Postgres implementation of the exact same verb set; comparing method signatures proves `PgApi` compatibility (and where `what_if_*`, `_STOP_WORDS`, `NEGATIVE_TERMS` originate).
- [function] `reasons/pg.py:_propagate` — the BFS propagation loop; understanding its `visited`/batched-`ANY` strategy is essential for reasoning about cascade cost and correctness.
- [function] `reasons/pg.py:_find_culprits_internal` — the dependency-directed backtracking that picks the least-entrenched premise; pairs with `_entrenchment` scoring to explain `add_nogood` victim selection.
- [file] `reasons/import_agent.py` — source of `_topo_sort_claims` and the normalization contract (`claims`, `raw_justifications`, `is_out`) that `import_agent`/`sync_agent` consume.
- [general] `namespace-kill-switch` — the `active`/`inactive` two-node circuit breaker; trace how retracting `active` flows through `_compute_truth` to defeat every prefixed belief.

---

## Beliefs

- `pg-api-requires-psycopg-v3` — `PgApi.__init__` raises `ImportError` if `psycopg` is not installed; the module degrades to `psycopg = None` rather than failing at import time.
- `derived-node-in-iff-any-justification-satisfied` — `_compute_truth` returns `"IN"` iff at least one justification has all antecedents `IN` and all outlist nodes `OUT`; missing references count as `"OUT"`.
- `premises-always-compute-to-in` — Nodes with zero `rms_justifications` rows are premises and `_compute_truth` returns `"IN"` for them.
- `_retracted-metadata-pins-node-out-during-propagation` — `_propagate` skips nodes whose metadata contains `_retracted`, so they cannot be re-asserted by ordinary propagation (only `assert_node`/`sync_agent` clear it).
- `what-if-operations-commit-nothing` — Both `what_if_retract` and `what_if_assert` execute real propagation but wrap it in `try/finally: self.conn.rollback()` so the database is unchanged.
- `agent-inactive-node-is-created-by-sl-with-empty-antecedents-and-outlist-active` — `import_agent`/`sync_agent` insert `namespace:inactive` as `SL(antecedents=[], outlist=[namespace:active])`, making it the single kill switch that defeats every prefixed agent belief.
