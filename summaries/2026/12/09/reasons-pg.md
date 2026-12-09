---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# File: reasons/pg.py

# `reasons/pg.py` — PostgreSQL-native storage backend

## Purpose

`reasons/pg.py` implements a **PostgreSQL backend** for the project's belief/dependency network ("RMS" = reason maintenance system). It is a direct counterpart to `reasons/storage.py` (the SQLite/in-memory-oriented path) and is selected in `reasons/api.py` when a PostgreSQL connection is configured.

Its core responsibility: replace the prior "load the whole network into memory, mutate, write back" model with **transactional SQL operations that touch only the rows they need**. This enables:

- Concurrent writers (row-level locks via SQL transactions, no full-network rewrite).
- Multi-tenant deployment (every row is keyed on `domain_id UUID`).
- Durable propagation logs, nogoods, and metadata without loading a `Network` object.

The module also implements derived behavior (truth-value propagation, backtracking, excuses/defenses, imports/exports) natively in SQL + bounded Python loops rather than leveraging a full in-memory graph.

---

## Key Components

### Module level

| Symbol | Contract |
|---|---|
| `psycopg` / `dict_row` | Optional import; `psycopg = None` on `ImportError` so the module can be imported without the driver. |
| `SCHEMA` | DDL for `rms_nodes`, `rms_justifications`, `rms_nogoods`, `rms_propagation_log`, `rms_network_meta`. Every table keys on `domain_id`. `truth_value` is constrained to `IN`/`OUT`; justification `type` to `SL`/`CP`. |
| `INDEXES` | b-tree indexes on `domain_id` and `(node_id, domain_id)`; **GIN** indexes for full-text (`to_tsvector('english', text)`) and for JSONB containment over `antecedents`/`outlist`. |
| `_require_psycopg()` | Raises `ImportError` with install hint if driver missing. Called from `PgApi.__init__`. |

### `PgApi` — the storage facade

**Constructor / lifecycle**
- `__init__(conninfo, domain_id)` — accepts *either* a string conninfo (opens its own connection, `_owns_conn = True`) or a caller-provided connection object (`_owns_conn = False`). `domain_id` is coerced to `str` (the UUID column casts it back).
- `close()` — closes only if the instance owns the connection.
- `__enter__` / `__exit__` — context-manager; on an exception the connection is rolled back before close. This is *not* a per-`with`-block transaction boundary for methods that commit internally.

**Schema**
- `init_db(project_name="")` — creates tables/indexes, then runs **online migrations** (`ADD COLUMN source_url`, `updated_at`, `reviewed_at`, `verified_at`, `retracted_at`, each guarded by an `information_schema` lookup), then seeds `rms_network_meta` rows (`schema_version`, `project_name`, `created_at`, `updated_at`) via `ON CONFLICT DO NOTHING`. Idempotent.

**Mutation primitives (transactional — commit at end)**
- `add_node(...)` — validates existence (raises `ValueError` if already present), parses `sl`/`cp`/`unless` strings via `_parse_justifications`, applies namespace rewriting, validates antecedents, inserts via `_add_node_raw`, inherits access tags, commits. Returns `{node_id, truth_value, type, premise_count}`.
- `add_justification(...)` — parses justs, inserts, recomputes `_compute_truth`, propagates if the value changed. Commits.
- `retract_node(node_id, reason="")` — sets `truth_value='OUT'`, stamps `_retracted:True` + `retract_reason` into metadata and `retracted_at`. Short-circuits if already OUT. Propagates.
- `assert_node(node_id)` — clears `_retracted`, sets `IN`, `retracted_at=NULL`, propagates.
- `remove_justification(node_id, index)` — refuses when only one justification exists (`ValueError`) and when there are zero (`ValueError` "premise"). Recomputes + propagates.
- `set_metadata(node_id, key, value)` — merges a single key into JSONB metadata.
- `convert_to_premise(node_id)` — deletes all justifications, forces `IN`, propagates.
- `supersede(old_id, new_id)` — appends `new_id` to old's `outlist`, records `superseded_by` and reverse `supersedes` in metadata, then propagates.
- `summarize(summary_id, text, over, source="")` — creates a summary node with one `SL` justification whose antecedents are `over`; annotates covered nodes with `summarized_by`.

**Raw internal primitives (no commit, caller owns transaction)**
- `_add_node_raw(cur, ...)` — inserts the node and its justifications, computes initial truth, logs. Deliberately does *not* validate refs or inherit access tags — that is the caller's job (documented in its docstring).
- `_propagate(cur, changed_id)` — BFS across dependents recomputing truth values.
- `_compute_truth(cur, node_id)` — the truth-of-a-node decision.
- `_find_dependents(cur, ids)` — reverse lookup via JSONB `@>` containment; returns a `set`.
- `_log(cur, action, target, value)` — inserts into `rms_propagation_log`.

**Read operations**
- `get_status`, `show_node`, `list_nodes`, `search`, `lookup`, `list_gated`, `list_negative`, `topics`, `list_namespaces`, `export_network`, `get_belief_set`, `get_log`.
- `search()` uses `to_tsvector`/`plainto_tsquery` + `ILIKE` and expands by 1-hop neighbors via `_expand_neighbors`; format `dict` returns structured, otherwise calls `_format_results` (json/minimal/compact/markdown). `lookup()` does **all-terms substring matching in Python** over a full text block per node, with progressive relaxation (max 50 trials) when no matches — this one is *not* SQL-native.
- `list_gated()` — finds OUT nodes that have justifications whose `outlist` contains an IN node; those IN nodes are "blockers".

**Dialectical operations**
- `challenge(target_id, reason, challenge_id=None)` — creates a premise challenge node, appends it to target's `outlist` (creating an SL justification if target was a premise), updates `challenges` metadata, recomputes truth, propagates. Delegates to `_challenge_internal`.
- `defend(target_id, challenge_id, reason, defense_id=None)` — literally challenges the challenge; stores `defense_target` and `defends` metadata.

**Simulation**
- `what_if_retract` / `what_if_assert` — snapshot `id->truth_value` map, run the mutation + propagation, collect changes with `_collect_what_if_results` (which computes `depth` via `_cascade_depth_pg` and `dependent_count` via `_find_dependents`), then **`conn.rollback()` in a `finally`**. Simulations never persist. Result sorted by `(depth, id)`.

**Nogoods / backtracking**
- `add_nogood(node_ids)` — creates a content-based ID `nogood-{sorted joined}` (with `-2`, `-3`, … suffix on collision). If all named nodes are IN, runs dependency-directed backtracking: `_find_culprits_internal` returns candidate premise retractions sorted by `_entrenchment` ascending; if none, falls back to the node with fewest dependents. Retracts victim, propagates.
- `find_culprits`, `explain_node`, `trace_assumptions`, `trace_access_tags` — recursive walks over justifications.

**Source tracking**
- `add_repo` / `list_repos` — stored as `rms_network_meta` rows keyed by `repo:<name>`.
- `hash_sources(force=False, repos=None)` — backfills `source_hash` for nodes with `source` but no hash. Delegates path resolution to `check_stale.resolve_source_path` and `hash_file`.
- `check_stale(repos=None, upgrade_hashes=False, git_aware=False)` — checks every IN node with a stored hash; recognizes "truncated hash" (16 chars, prefix match) and either upgrades or reports. Reports `source_deleted`, `content_changed`, `truncated_hash`.

**Namespacing (per-agent isolation inside one domain)**
- `ensure_namespace(ns)` — creates `{ns}:active` premise (`role=agent_premise`). Idempotent.
- `add_node(namespace=...)` prefixes refs lacking `:` and appends `{ns}:active` as antecedent to every justification (creating one if none were provided).
- `import_agent(...)` — creates `{agent}:inactive` "kill switch" node (an SL premise with `outlist=[{agent}:active]`), then inserts prefixed claims; each justification's `outlist` includes `inactive_id`. So if the agent is marked inactive, its claims go OUT as a group.
- `sync_agent(...)` — "remote wins" incremental update: adds/updates/removes/asserts claims; handles local-only IDs by retracting them.

**Imports/exports**
- `import_json(data)` — multi-pass topological insert respecting in-data dependency edges, then `propagate()`, then applies truth-value overrides and timestamp restorations.
- `import_beliefs(beliefs_text, nogoods_text=None)` — parses markdown via `import_beliefs.parse_beliefs`, topological insert, propagate, retract STALE/OUT.

**Compaction**
- `compact(budget=500, truncate=True, visible_to=None, include_out=False)` — builds a token-budgeted Markdown summary: leading header, nogoods section, OUT section (with retract reasons), IN section (with dependency arrows and dependent counts). Text truncated at 80 chars. Estimates tokens at `len(text)//4`; drops whole blocks once the *budget* would be exceeded and appends `... (N more X omitted)`. Nodes covered by a summary are hidden and counted.

### Internal helpers

| Helper | Behavior |
|---|---|
| `_parse_justifications(sl, cp, unless, label)` | Splits comma-separated strings into `SL` and `CP` just dicts, sharing `outlist` from `unless`. |
| `_validate_refs(cur, justifications)` | Ensures every referenced node exists, else `KeyError`. |
| `_is_visible(metadata, visible_to)` | `True` iff metadata has no `access_tags` or all tags are in `visible_to`. |
| `_inherit_access_tags(cur, node_id, justifications)` | Unions antecedents' `access_tags` into the node's metadata. |
| `_format_results / _format_markdown / _format_json / _format_minimal / _format_compact` | Render `search` output. |
| `_trace_assumptions_recursive` / `_trace_access_tags_recursive` / `_explain_recursive` | DFS over antecedent edges. |
| `_entrenchment(cur, node_id)` | Score used to pick the least-entrenched culprit: +100 if premise, +50 if `source`, +25 if `source_hash`, +10×dependents, + a `beliefs_type` score (AXIOM/WARNING 90, OBSERVATION 80, DERIVED 40, PREDICTED 30, NOTE 10, default 20). |

---

## Patterns

- **Repository/facade + strategy dispatch.** `PgApi` mirrors the method surface of the in-memory `Network`/`ReasonsApi` (`add_node`, `retract_node`, `challenge`, `search`, `propagate`, `compact`, …). `reasons/api.py` picks this class when a PG config is present.
- **Two-tier public/internal API.** Public mutators own the transaction (`self.conn.commit()` at the end). Internal `_add_node_raw`, `_propagate`, `_compute_truth`, `_log` assume a cursor inside someone else's transaction — used by importers and dialectical methods that need many row updates atomically.
- **Domain-scoped multi-tenancy.** Every query has `domain_id = %s`, and `PRIMARY KEY (id, domain_id)` on nodes/nogoods/meta means the same logical ID can coexist across tenants.
- **JSONB for list edges.** Antecedents and outlist are JSONB arrays; dependents are resolved via JSONB containment `@>` (GIN-indexed). This avoids a separate edge table.
- **BFS fixpoint propagation.** `_propagate` and `propagate` run the truth-value recomputation in a loop until no node changes; `propagate` bounds iterations at `count(nodes)+1` as a safety net.
- **Rollback-based simulation.** `what_if_*` uses `try: … finally: self.conn.rollback()` — relies on the connection *not* being autocommit and never commits inside the block.
- **"Raws" pattern / template method.** `add_node` composes `_parse_justifications` → optional namespace rewrite → `_validate_refs` → `_add_node_raw` → `_inherit_access_tags`.
- **Fixed-content IDs for stable invariants.** Nogoods use `nogood-{sorted ids}` so duplicate discovery reuses the ID; challenges/defenses derive IDs from the target with `-N` suffixes on collision.
- **Kill-switch node pattern.** For namespaced agents, an `{ns}:inactive` node appears in every outlist, so setting it IN cascades all agent claims OUT without touching individual justifications.

---

## Dependencies

**Imports**
- `psycopg` (v3) + `psycopg.rows.dict_row` — driver.
- `json`, `re`, `deque`, `datetime`, `timezone`, `combinations` — stdlib.
- `reasons.metadata.SCHEMA_VERSION`, `reasons.metadata.build_meta` — schema/meta versioning.
- `reasons.check_stale.hash_file`, `resolve_source_path` — source hashing.
- `reasons.api._STOP_WORDS`, `reasons.api.NEGATIVE_TERMS`, `NEGATIVE_CLASSIFY_PROMPT`, `NEGATIVE_BATCH_SIZE`, `_TOPIC_STOP_WORDS` — shared constants.
- `reasons.llm.invoke_model` — LLM batch classification for `list_negative`.
- `reasons.import_beliefs.parse_beliefs`, `parse_nogoods`, `strip_frontmatter`.
- `reasons.import_agent._topo_sort_claims`.

**Imported by**
- `reasons/api.py` — dispatches `ReasonsApi` to `PgApi` when PG configured.
- `reasons_lib/pg.py` — mirrored copy in the sibling `reasons_lib` package.
- `tests/conftest.py` and `tests/test_pg.py` — integration/unit coverage.

**Constraint:** Requires psycopg ≥3.1 and a real PostgreSQL instance with **`uuid`** and **`jsonb`** support. Missing driver raises a helpful `ImportError` at construction time (`_require_psycopg`).

---

## Flow

1. **Init** — caller builds `PgApi(conninfo_or_conn, domain_id)` → optionally `init_db(project_name)` (idempotent schema + migration + meta seed).
2. **Node creation** — `add_node` → parse justs → namespace rewrite → `_validate_refs` → `_add_node_raw` (insert node + justs, compute truth, log) → `_inherit_access_tags` → `commit`. Initial truth is `IN` for premises, otherwise `_compute_truth` (IN iff **some** justification has all antecedents IN *and* all outlist nodes OUT).
3. **Mutation** — `add_justification` / `retract_node` / `assert_node` / `remove_justification` / `convert_to_premise` / `supersede` / `challenge` / `defend` each: fetch old truth → mutate rows → recompute → `_propagate` if changed → `_log` → `commit`.
4. **Propagation** — `_propagate(cur, changed_id)` BFS: fetch all dependents of the frontier, load their truth values and justifications in bulk, load cited truth values into a `truth_cache`, evaluate each dependent, update those whose value changes, enqueue them. Records each change via `_log`. Returns `(went_out, went_in)`.
5. **Fixpoint recompute** — `propagate()` repeats the pass until no changes or `max_iterations = node_count+1` (loop bound). Used after bulk imports.
6. **Backtracking** — `add_nogood`: if all named nodes are IN, `_find_culprits_internal` traces each IN node's premises via `_trace_assumptions_recursive`, scores candidates via `_entrenchment`, sorts ascending, picks the first; if none, picks the named node with the fewest dependents. Sets `_retracted`, `truth_value='OUT'`, propagates.
7. **Simulation** — `what_if_*` snapshots truth values, performs the mutation, collects changed nodes (with depth + dependent count), then **rolls back** so DB state is unchanged.
8. **Import** — `import_json` and `import_beliefs` multi-pass topological insert (dependencies must appear before dependents for the raw insert to compute truth correctly), then `propagate()`, then apply truth overrides / retractions for STALE/OUT.
9. **Read paths** — many read methods stream via a single cursor (with format-specific renderers or per-domain filters); `lookup` and `compact` materialize the domain into Python for substring/summary work.
10. **Search** — `search` runs FTS + `ILIKE` in SQL, applies visibility/OUT filters and neighbor expansion in Python, renders per `format`.

---

## Invariants

- **Domain scoping is mandatory.** Every query predicates on `domain_id`. Every primary key/foreign key includes `domain_id`. `PgApi.domain_id` is used as a parameter, never interpolated into SQL (except safe column names in `init_db` migrations, which iterate a fixed tuple `("updated_at","reviewed_at","verified_at","retracted_at")`).
- **Truth value is derivable.** `_compute_truth` returns `IN` iff at least one justification satisfies `(all antecedents IN) ∧ (all outlist OUT)`. Premises (no justifications) always return `IN`. `_propagate` respects `_retracted` metadata and never overwrites retracted nodes.
- **Access-tag inheritance is monotone up.** `_inherit_access_tags` only ever *adds* tags: a derived node's `access_tags` ⊇ union of antecedent tags. This means no derived node can be less restricted than its dependencies.
- **`_retracted` metadata is the durable "retracted" flag.** Even if a node is `OUT` due to propagation (not manual retraction), a `_retracted` flag is used for user-requested retractions (`retract_node`, `add_nogood`, `import_agent` out-of-band retractions). `_propagate` skips nodes with `_retracted: True` (they would otherwise get flipped back to IN by a valid justification).
- **`add_node` is not idempotent** — a second add raises `ValueError`. `add_justification` requires the target node to exist (`KeyError`). `remove_justification` refuses the last justification for a node (`ValueError`) and refuses premises.
- **Nogood IDs are stable but avoid collision** — `nogood-{sorted ids}` with `-2`, `-3` suffix.
- **What-if never persists.** `conn.rollback()` in `finally` is the contract; the simulation must not call `commit()`.
- **Importers must ensure dependency order** — `_add_node_raw` inserts the node as given; if a dependent is added before its antecedent, `_compute_truth` will read `OUT` for the missing antecedent and mark it OUT. `import_json` / `import_beliefs` / `import_agent` use multi-pass / `_topo_sort_claims` to enforce ordering. If a cycle remains, they fall back to inserting the remaining nodes unsorted (which is safe only because the final `propagate()` fixpoint corrects truth values — the log is the only observable difference).
- **Namespace active premise is auto-wired.** When `add_node` is called with a namespace, every justification gets `{ns}:active` appended to `antecedents` (and one `SL` justification is synthesized if none was provided). `ensure_namespace` is idempotent (`created: False` if already present).
- **Agent kill switch.** Every `import_agent`/`sync_agent` justification's `outlist` includes `{agent}:inactive`, and `{agent}:inactive` itself has `outlist=[{agent}:active]`. Setting the active node OUT flips all agent beliefs OUT in one propagation pass.

---

## Error Handling

- **Import-time guard:** `_require_psycopg()` raises `ImportError` with the exact `pip install 'psycopg[binary]>=3.1'` command.
- **Missing entities:** `KeyError(f"Node '{id}' not found")` for node/justification lookups, `KeyError(f"Referenced nodes do not exist: …")` in `_validate_refs`, `KeyError` in `summarize` for missing `over` nodes.
- **Duplicate/conflicting writes:** `ValueError(f"Node '{id}' already exists")` in `add_node`, `add_justification` requires the node to exist; `remove_justification` raises `IndexError` for out-of-range index, `ValueError` for premise-only or last-justification cases; `convert_to_premise` requires the node exists.
- **Access control:** `PermissionError(f"Access denied for node '{id}'")` in `show_node` / `trace_access_tags` when `visible_to` fails `_is_visible`. Read lists silently *filter* by visibility instead.
- **Transaction rollback:** `__exit__` rolls back on exception so a partially-applied `with PgApi(...) as api: …` is discarded. Individual public methods commit at the end; failures before `commit()` leave the connection in a clean rollback state (though the connection may still hold an open cursor — the caller should generally let the context manager manage it).
- **What-if always rolls back,** including on exceptions in the block.
- **Not silently swallowed:** `_compute_truth` and `_propagate` never raise for missing antecedents (missing nodes are treated as `OUT`). `_validate_refs` is the *only* place that enforces referential integrity — and it is *not* invoked from `_add_node_raw`, so raw call sites (importers, `summarize`, `challenge`, `defend`) can insert dangling references on purpose (e.g. importing a network with unresolved refs).
- **`list_negative` LLM errors:** any exception from `invoke_model` propagates out of `list_negative` — the caller must handle LLM failures.
- **`psycopg` errors** propagate as `psycopg.Error` subclasses; there is no translation to project-specific exceptions.

---

## Topics to Explore

- [file] `reasons/storage.py` — The SQLite/network counterpart to `PgApi`; comparing method-by-method will clarify which behaviors are shared contract vs. backend-specific.
- [function] `reasons/api.py:ReasonsApi` — Where the `PgApi` backend is selected; shows which other modules call into `PgApi` and what their expected return shapes are.
- [file] `tests/test_pg.py` — Integration test coverage for `add_node`, propagation, nogoods, and what-if; the fastest way to see concrete usage patterns and required fixtures.
- [function] `reasons/check_stale.py:resolve_source_path` — Used by `hash_sources` and `check_stale` to resolve repo-relative paths; explains the `repos` argument shape and `agent=` handling.
- [function] `reasons/import_agent.py:_topo_sort_claims` — The ordering routine that `import_agent`/`sync_agent` rely on to insert nodes in dependency order.

---

## Beliefs

- `pg-api-per-call-transactions` — Public `PgApi` mutators call `self.conn.commit()` at the end of each method; `_add_node_raw`, `_propagate`, `_compute_truth`, and `_log` never commit and are meant to be composed inside a caller's transaction.
- `pg-domain-id-isolation` — Every SQL query in `PgApi` filters by `domain_id` (or keys on it in a PRIMARY KEY), so a single physical database can host multiple independent belief networks without cross-talk.
- `pg-uses-jsonb-for-antecedents` — Antecedents and outlist are stored as JSONB arrays with GIN indexes; `_find_dependents` uses `antecedents @> %s::jsonb OR outlist @> %s::jsonb` to find reverse edges.
- `pg-compute-truth-or-semantics` — `_compute_truth(node_id)` returns `"IN"` iff at least one justification has all antecedents IN and all outlist nodes OUT; premises (zero justifications) always return `"IN"`.
- `pg-what-if-always-rolls-back` — `what_if_retract` and `what_if_assert` invoke `self.conn.rollback()` in a `finally` block, guaranteeing simulations never persist.
- `pg-namespace-injects-active-premise` — When `add_node` is called with a `namespace=`, it ensures `{ns}:active` exists and appends it to every justification's `antecedents`, even if the node had no justifications originally.
