---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Function: PgApi in reasons/pg.py

# `PgApi` Class Explanation

## Purpose

`PgApi` is the **PostgreSQL-native implementation** of a Justification-based Truth Maintenance System (JTMS/ATMS-style) belief network. It stores every belief (node), justification, nogood (contradiction), propagation log entry, and piece of network metadata directly in PostgreSQL tables, and exposes an API that mirrors the in-memory `Network` API in `reasons/api.py`.

Why it exists:

- **No full-network load/save.** Every operation is a targeted SQL transaction. The docstring states this explicitly.
- **Concurrency and multi-tenancy.** Every row is scoped by `domain_id`, so multiple domains share one database, and concurrent writers don't fight over a single in-memory object.
- **Durability and queryability.** Font–text search, JSONB containment, and `ON CONFLICT` upserts are used where they add leverage.
- **Dispatch target.** `tests/test_pg_dispatch.py` implies PgApi is one of several backends picked behind a dispatcher (likely selected by DSN/project config).

The class is monolithic: it contains the schema DDL, node/justification CRUD, propagation, nogood backtracking, dialectical operations (challenge/defend), namespace gating, access-tag propagation, import paths, and a fair amount of formatting and reporting logic.

---

## Contract

### Preconditions

- `init_db()` has been called at least once against the target database (`CREATE TABLE IF NOT EXISTS` makes it idempotent). Otherwise every other method fails with `UndefinedTable` from PostgreSQL.
- `psycopg` (v3) must be importable — enforced by `_require_psycopg()` in `__init__`.
- `domain_id` must be **parseable as a PostgreSQL UUID** — the schema declares `domain_id UUID NOT NULL`. `__init__` coerces to `str`, but nothing checks validity; the first query will raise `InvalidTextRepresentation` if you pass a non-UUID string.
- If `conninfo` is an existing connection, it must be a `psycopg.Connection` (duck-typed). The class won't verify `.cursor()` exists.
- The connection must **not** be in autocommit mode. `psycopg.connect(..., autocommit=False)` is used for owned connections; if you supply your own connection with autocommit on, rollback semantics in `what_if_*` break.

### Postconditions

- Every public mutation ends with `self.conn.commit()` (except reads and the two `what_if_*` simulations). On success, side effects are durable.
- Every mutation returns a Python dict describing what happened (specific keys per method — see Return Value).
- `what_if_*` always `rollback()`es in a `finally`, so simulated state is never committed.
- All writes are scoped to `self.domain_id`; cross-domain leakage cannot happen through these methods.

### Invariants enforced (or assumed)

- `truth_value ∈ {'IN', 'OUT'}` (DB CHECK constraint).
- `justifications.type ∈ {'SL', 'CP'}` (DB CHECK constraint).
- FK `rms_justifications (node_id, domain_id) REFERENCES rms_nodes ON DELETE CASCADE` — deleting a node drops its justifications.
- A **retracted node** has `truth_value='OUT'` **and** `metadata._retracted == True`; `_propagate` explicitly skips such nodes so they stay frozen OUT.
- A **premise** is any node with zero justifications; `_compute_truth` returns `'IN'` for such a node.
- Access tags propagate **upward** (derived inherits from antecedents) via `_inherit_access_tags`; they never flow downward.
- References to non-existent node IDs (`truth_cache.get(x, "OUT")`) are treated as `OUT`, so unknown antecedents make a justification invalid — no exception is raised just because a reference dangles.

### Assumptions not enforced by types

- `visible_to` is expected to be an iterable of strings; `_is_visible` uses `t in visible_to` for every tag.
- JSONB columns are read back as `dict`/`list` **or** `str` depending on psycopg's JSON loaders; the code guards with `isinstance(x, str)` in most places, but not uniformly — a custom loader change could surface a bug.
- The caller is responsible for calling `init_db()` before other methods — not enforced.
- `over` in `summarize` and `node_ids` in `add_nogood` are expected to be iterables of strings; passing a bare `str` iterates characters.

---

## Parameters

### Constructor: `__init__(conninfo, domain_id)`

| Name | Meaning | Edge cases |
|---|---|---|
| `conninfo` | Either a **DSN string** (PgApi will `psycopg.connect(..., autocommit=False)` and own the connection) or an existing `psycopg.Connection` (borrowed). | If it's falsy or not a valid DSN, `psycopg.connect` raises. If it's a non-`str`, anything else, the class treats it as a connection and will fail at the first `cursor()` call. |
| `domain_id` | The tenant/network identifier. Coerced to `str`. Passed as a parameter to every SQL query. | Must be UUID-parseable (schema column is `UUID`). Non-UUID values raise at the first query. |

Ownership is decided **only** by `isinstance(conninfo, str)`. There's no way to force ownership of a borrowed connection or to prevent ownership of a string DSN.

### Method-parameter patterns

- `node_id: str` — primary key part; in namespaced methods (`add_node`, `add_justification`) a bare ID is auto-prefixed with `<namespace>:` if it contains no `:`.
- `sl`, `cp`, `unless` — comma-delimited strings parsed by `_parse_justifications`; `sl` and `cp` map to `antecedents`, `unless` becomes the `outlist`.
- `visible_to: Iterable[str] | None` — access-tag allowlist; if `None`, no filtering. A node is visible only if **all** its `access_tags` are in `visible_to`.
- `include_out: bool` — whether OUT (retracted) nodes participate in `search`/`lookup`/`compact`.
- `format: str` — `"markdown"` (default), `"json"`, `"minimal"`, `"compact"`, `"dict"`. Note: `"dict"` is handled *before* `_format_results`; the other formats return strings.
- `repos: dict[str, str] | None` — repo name → path mapping; falls back to `_load_repos()` which reads `rms_network_meta` rows with `key LIKE 'repo:%'`.
- `model: str` — LLM model name passed to `reasons.llm.invoke_model` in `list_negative`.

---

## Return Value

Shapes vary, but the common patterns are:

- **Lifecycle**: `close()` → `None`; `__enter__` → `self`.
- **Schema**: `init_db` → `{"domain_id": ..., "created": True}`.
- **Mutations** return a dict whose key is typically `changed` (a list of node IDs whose truth value flipped) plus method-specific fields:
  - `add_node` → `{node_id, truth_value, type: "premise"|"derived", premise_count}` — note `premise_count` is the domain-wide count of premises **after** the add, not an increment.
  - `add_justification` / `remove_justification` → `{node_id, old_truth_value, new_truth_value, changed}`.
  - `retract_node` / `assert_node` → `{changed, went_out, went_in}`.
  - `add_nogood` → `{nogood_id, changed, backtracked_to}` (or `backtracked_to: None` if contradiction wasn't active).
  - `import_json` / `import_beliefs` / `import_agent` / `sync_agent` → count dictionaries.
- **Reads**: dictionaries (`get_status`, `show_node`, `list_nodes`, `list_gated`, `list_negative`, `get_log`, `export_network`, `explain_node`, `trace_assumptions`, `trace_access_tags`, `list_namespaces`), a list (`get_belief_set`), or a formatted string (`search`, `lookup`, `compact`).
- **`search` type inconsistency**: with `format="markdown"`/`"json"`/etc. it returns a `str`; with `format="dict"` it returns a `dict`. When no matches, `format="dict"` yields `{"results": [], "count": 0}` while other formats yield the string `"No results found."` — callers must branch on `format`.
- **`what_if_retract` / `what_if_assert`** → `{node_id, already_X: bool, retracted: [{id, text, depth, dependents}], restored: [...], total_affected: int}`, sorted by `(depth, id)`.

Caller obligations:

- Check for early-exit keys (`already_out`, `already_in`, `backtracked_to: None`).
- Do not assume `format="json"` returns a dict — it returns a JSON **string**.
- Handle `KeyError`, `ValueError`, `PermissionError`, `IndexError`, and `ImportError` explicitly.

---

## Algorithm (walkthrough of the important paths)

### 1. Lifecycle

```
__init__:
  _require_psycopg()
  if isinstance(conninfo, str): conn = psycopg.connect(...); _owns_conn = True
  else:                        conn = conninfo;              _owns_conn = False
  domain_id = str(domain_id)

__enter__           -> return self
__exit__(exc_type):
  if exc_type is not None: conn.rollback()
  close()  # no-op if borrowed
close(): if _owns_conn: conn.close()
```

`__exit__` returns `None`, so exceptions propagate. Borrowed connections are **not** closed but **are** rolled back on exception — a caller who wraps a larger transaction around a `PgApi` block will have that transaction rolled back if an exception escapes.

### 2. Truth computation (`_compute_truth`)

```
1. Load all justifications for the node.
2. If empty → "IN"  (premise).
3. Batch-load truth values of every antecedent + outlist entry into a `truth_cache`.
4. For each justification: valid iff
      all antecedents ∈ cache AND == "IN"
      all outlist entries ∈ cache AND == "OUT"
   (missing entries default to "OUT")
5. Return "IN" if any justification is valid, else "OUT".
```

Semantics: a node is **IN if it is a premise, or if any single justification supports it**. Multiple justifications are redundant alternatives, not conjunctive requirements.

### 3. Propagation (`_propagate`)

BFS over dependents:

```
queue = [changed_id]; visited = {changed_id}
while queue:
  batch = drain queue
  deps = _find_dependents(batch) - visited
  for each dep (skip if metadata._retracted or no justifications):
      new_tv = "<same logic as _compute_truth, but using batched truth_cache>"
      if new_tv != old_tv:
          UPDATE, log("propagate"), queue it, split into went_out / went_in
return (went_out, went_in)
```

Key details:

- `_find_dependents` issues **one query per input ID** using JSONB containment `antecedents @> '[id]' OR outlist @> '[id]'`. GIN indexes on `antecedents`/`outlist` make this fast, but the loop is O(N) queries — a batching opportunity for very large batches.
- **Retracted nodes are skipped** (`metadata._retracted`), so they never resurrect from propagation — the retraction flag is the actual persistence of "truth", not just `truth_value='OUT'`.
- **Premises (no justifications) are skipped** — propagation does not change them.
- Reads and writes are interleaved per-batch; BFS continues until the queue is empty, so transitive cascades terminate naturally. `propagate()` (the public fixpoint method) is a slower, stricter alternative that recomputes *all* derived nodes per pass, until no changes (up to `node_count+1` passes).

### 4. Add node (`add_node`)

```
- build metadata: {access_tags, example} (if provided)
- if namespace and ID has no ':' → prefix it; ensure_namespace(namespace)
- SELECT exists? → raise ValueError if so
- parse sl/cp/unless into a list of justification dicts
- if namespace:
     prefix bare antecedents/outlist entries with "<ns>:"
     ensure "<ns>:active" is in every justified node's antecedents
     if no justifications: add default SL with [active] as antecedent
- _validate_refs (raises KeyError for missing referenced nodes)
- _add_node_raw:
      INSERT node row (default truth IN placeholder)
      INSERT justifications rows
      compute truth via _compute_truth
      UPDATE node truth_value
      log("add")
- _inherit_access_tags: union access_tags of antecedents into the new node
- SELECT premise_count (domain-wide count of nodes with no justifications)
- commit; return dict
```

Because namespaced nodes always include `<ns>:active` as an antecedent, retracting `<ns>:active` cascades all of the agent's beliefs to `OUT` — this is the namespace "kill switch."

### 5. Retract / Assert

`retract_node`:
- If already `OUT`: just stamp `retracted_at`/`updated_at`/reason and return empty `changed`.
- Else: `truth_value='OUT'`, set `metadata._retracted=True`, `retracted_at`, `updated_at`; log; `_propagate(node_id)`.

`assert_node`:
- If already `IN`: **return early without touching metadata** (this differs from retract's idempotent path).
- Else: `truth_value='IN'`, remove `_retracted` from metadata, clear `retracted_at`; log; `_propagate`.

The asymmetry matters: retracting twice updates the reason; asserting twice is a no-op.

### 6. What-if (simulation)

Both methods:

```
before = {id: truth_value for all nodes in domain}
UPDATE target truth_value
went_out, went_in = _propagate(target)
retracted/restored = _collect_what_if_results(cur, went_out+went_in, before, source_id)
finally: rollback()   # <-- never commits
```

`_collect_what_if_results` re-reads text + new truth for affected IDs, computes BFS depth via `_cascade_depth_pg`, and computes dependent counts. Results are sorted by `(depth, id)` before return.

Caveat: because the whole simulation runs inside a single try/finally with no commit, a *borrowed* connection's prior uncommitted state would also be rolled back. Since `PgApi` commits at the end of every mutation, this is normally safe — but it means no `PgApi` mutation can be composed into a longer caller-managed transaction.

### 7. Challenge / Defend

Both funnel through `_challenge_internal`:

```
1. Verify target exists (else KeyError).
2. Generate challenge_id (either caller-supplied or "challenge-<target>[-N]").
   Insert [challenge_id] INTO target's outlist (creating a placeholder
   SL justification if target was a premise).
3. INSERT a challenge node as an IN premise.
4. Append challenge_id to target.metadata.challenges.
5. Recompute truth of target; if flipped, UPDATE + _propagate.
```

Because the challenge node is `IN`, the target's outlist is now violated → target flips `OUT`. The `defend` wrapper calls `_challenge_internal(challenge_id, reason, defense_id)` — i.e., **challenges the challenge** — so the defense node flips the *challenge* node `OUT`, which un-violates the target's outlist and makes the target `IN` again. It then stamps `defense_target` and `defends` into the defense node's metadata.

### 8. Nogoods + dependency-directed backtracking (`add_nogood`)

```
1. Verify all node_ids exist (KeyError if not).
2. Build a deterministic id "nogood-<sorted-joined>" (suffix -2, -3... on collision).
3. INSERT rms_nogoods row; log.
4. If not all node_ids are IN → no contradiction; commit; return.
5. Otherwise:
     culprits = _find_culprits_internal(cur, node_ids)   # sorted by entrenchment ASC
     victim   = culprits[0].premise  (or the node with fewest dependents if none)
     set victim truth_value='OUT', metadata._retracted=True; log("retract")
     _propagate(victim)
```

`_find_culprits_internal` enumerates all premises underlying each nogood node (via `_trace_assumptions_recursive`), then scores each candidate premise by `_entrenchment`:

```
+100 if node is a premise (no justifications)
+50  if source set
+25  if source_hash set
+10 × number of dependents
+{AXIOM/WARNING:90, OBSERVATION:80, DERIVED:40, PREDICTED:30, NOTE:10, default:20}
```

Smallest score wins — i.e., the least entrenched premise that would still "resolve" the contradiction is retracted.

### 9. Namespace import / sync (`import_agent`, `sync_agent`)

```
ensure_namespace(agent_name)  # creates "<ns>:active" IN premise if missing
create "<ns>:inactive" premise with:
    justification: {antecedents: [], outlist: [active]}
    metadata: {agent, role: "agent_inactive"}
```

The kill switch works via the outlist: `<ns>:inactive` is `IN` only when `<ns>:active` is `OUT`. Every imported claim's justification contains `<ns>:inactive` in its outlist. Therefore:

- Retract `<ns>:active` → `<ns>:inactive` becomes `IN` → every claim with `inactive` in its outlist flips `OUT`.
- Assert `<ns>:active` → `<ns>:inactive` becomes `OUT` → claims become eligible again.

`import_agent` skips already-existing nodes; `sync_agent` diffs each claim against the local row (text, source fields, justifications, retraction state) and updates in place, removes beliefs that vanished remotely, then `propagate()`s.

### 10. Compact (`compact`)

Renders a token-budget-limited markdown summary:

1. Fetch all nodes (filtered by OUT/visibility) and their dependent counts (JSONB unnest).
2. Sort IN nodes by dependent count descending.
3. Sections (each skipped if over budget): `## Nogoods`, `## OUT (retracted)`, `## IN (active)`.
4. `## IN` hides any node that is listed in some other node's `metadata.summarizes`; summary nodes themselves render with a `[summary]` prefix.
5. Budget is estimated as `ceil(len(text)/4)` tokens; a footer reports the final estimate and truncates mid-section with `... (N more X nodes omitted)` if needed.

---

## Side Effects

- **Database mutations**: every mutation method writes to `rms_nodes`, `rms_justifications`, `rms_nogoods`, `rms_propagation_log`, and/or `rms_network_meta`, then commits.
- **Propagation log**: `_log` always inserts a row for add/retract/assert/propagate/add-justification/remove-justification/convert-to-premise/nogood/backtrack/recompute/supersede.
- **Audit timestamps**: `created_at`/`updated_at`/`retracted_at` are stamped in UTC for most mutations. Note the mixed use of `datetime.now()` (naive) in `challenge`, `ensure_namespace`, `add_nogood`, and `summarize` vs `datetime.now(timezone.utc)` (aware) elsewhere — a timezone consistency caveat.
- **Transaction state**: with `autocommit=False`, *any* statement (even SELECT-only methods like `get_status`) opens a transaction. Reads don't `commit()`, so a matching commit/rollback/close is required to release locks. In the typical `with PgApi(...) as api: api.get_status()` pattern, `close()` implicitly rolls back the read-only transaction.
- **External calls**: `list_negative` prints progress to `sys.stderr` and calls `reasons.llm.invoke_model(prompt, model=...)`; `hash_sources`/`check_stale` call `reasons.check_stale.hash_file` and `resolve_source_path`.
- **Exception-time rollback**: `__exit__` rolls back on exception; `what_if_*` always rolls back.

---

## Error Handling

| Exception | Raised by |
|---|---|
| `ImportError` | `_require_psycopg()` when `psycopg` isn't installed. |
| `KeyError` | Missing target/challenge/defense node, dangling references in `_validate_refs`, missing nogood nodes, missing `show_node` target, `remove_justification` on a premise, `summarize` over missing nodes. |
| `ValueError` | Duplicate `node_id` in `add_node`/`summarize`, duplicate challenge/defense IDs, `add_justification` with no `sl`/`cp`, `remove_justification` on the last justification. |
| `PermissionError` | `show_node` / `trace_access_tags` / `_explain_recursive` when `_is_visible` fails. |
| `IndexError` | `remove_justification` with out-of-range index. |
| `psycopg` errors (not wrapped) | Any DB-level failure (FK violation, invalid UUID, connection dropped). |
| `FileNotFoundError` etc. | Propagated from `hash_file` if a path disappears between query and hash. |

Handled/inlined "errors":

- `search` / `compact` return empty result dicts or `"No results found."` instead of raising for empty data.
- `what_if_*` returns `already_in`/`already_out` short-circuits instead of raising.
- `retract_node` on already-OUT sets a `reason`-only path (no propagation).
- `add_nogood` on a non-contradictory set commits with `backtracked_to: None`.

Not handled:

- Unknown referenced nodes during propagation **do not raise** — they're treated as `OUT`, so a stale reference silently weakens justifications. Only `add_node`/`add_justification` consult `_validate_refs`; import paths call `_add_node_raw` and skip validation.

---

## Usage Patterns

Typical usage (from `test_pg_dispatch.py` shape):

```python
with PgApi(dsn, domain_id) as api:
    api.init_db(project_name="...")
    api.add_node("root", "Root premise")
    api.add_node("a", "A", sl="root")
    api.retract_node("root", reason="no longer believed")
    api.get_status()
```

Caller obligations:

- Call `init_db()` once per database (idempotent).
- Do not wrap `PgApi` calls inside a longer caller-managed transaction — each method commits.
- Do not assume `search`/`lookup` return dicts (they return strings unless `format="dict"`).
- After adding to a namespace (`namespace=`), also call `ensure_namespace` if you want the "kill switch" semantics isolated from auto-creation — the add already does it, but the caller must understand that all namespaced nodes have `<ns>:active` as a hard antecedent.
- Recompute-dependent bulk operations (imports) call `propagate()` internally, but `_add_node_raw` callers must manage their own commits and post-validation.

Anti-patterns to avoid:

- Using the same borrowed connection across multiple `PgApi` instances with overlapping transactions — the rollback-on-exception will surprise you.
- Relying on `get_status`, `search`, `show_node` alone without a following commit/close — you hold a read snapshot open.
- Storing a non-UUID `domain_id` — will fail on first query.

---

## Dependencies

- `psycopg` v3 — installed optionally, guarded by `_require_psycopg`.
- `psycopg.rows.dict_row` — imported but unused in the source shown (dead import).
- `reasons.metadata.SCHEMA_VERSION` and `reasons.metadata.build_meta` — schema versioning and export metadata.
- `reasons.check_stale.hash_file` and `resolve_source_path` — stale-source checking; `reasons.api._STOP_WORDS` and `_TOPIC_STOP_WORDS` — search/topics stopword lists.
- `reasons.api.NEGATIVE_TERMS`, `NEGATIVE_CLASSIFY_PROMPT`, `NEGATIVE_BATCH_SIZE` — heuristic pre-filter and prompt template for `list_negative`.
- `reasons.llm.invoke_model` — LLM classification in `list_negative`.
- `reasons.import_beliefs.parse_beliefs`, `parse_nogoods`, `strip_frontmatter` — markdown import.
- `reasons.import_agent._topo_sort_claims` — dependency order for agent imports.

---

## Topics to Explore

- [file] `reasons/api.py` — The in-memory `Network` counterpart that PgApi mirrors; compare truth model, return shapes, and where error semantics diverge (e.g., string vs dict search results, propagation timing).
- [function] `reasons/pg.py:_compute_truth` — The single source of truth for IN/OUT semantics; worth reading alongside `_propagate` and `add_nogood` to see how "unknown refs = OUT" ripples through cascades.
- [function] `reasons/pg.py:_find_culprits_internal` — Dependency-directed backtracking victim selection; pair with `_entrenchment` and `_trace_assumptions_recursive` to understand the "least entrenched premise" strategy.
- [file] `tests/test_pg.py` — Concrete expected behaviors for edge cases (idempotency of retract vs assert, cyclic references, what-if rollback guarantees, namespace kill-switch).
- [general] `jtms-justification-semantics` — Understand the SL/CP distinction, outlist ("unless") semantics, and how challenge/defend/supersede all reuse the same outlist-violation mechanism to flip truth.

---

## Beliefs

- `pgapi-is-postgres-storage-backend` — PgApi is a PostgreSQL-native backend for the belief/dependency network where every public mutation runs as its own SQL transaction with no full-network load/save.
- `truth-requires-valid-justification-or-premise` — A node is `IN` iff it has no justifications (premise) or at least one justification whose antecedents are all `IN` and whose outlist entries are all `OUT`; otherwise it is `OUT`.
- `retracted-nodes-are-frozen-out` — Retracted nodes carry `metadata._retracted == True` and are explicitly skipped by `_propagate`, so they stay `OUT` even if their justifications would otherwise support them.
- `missing-refs-default-to-out` — `_compute_truth` and `_propagate` treat unknown referenced nodes as `OUT`, so dangling references silently invalidate justifications rather than raising; only `add_node`/`add_justification` pre-validate via `_validate_refs`.
- `agent-namespace-is-gated-by-active-premise` — Namespaced nodes always include `<ns>:active` as an antecedent; `<ns>:inactive` is created with `active` in its outlist, so retracting `active` cascades every namespaced belief to `OUT` via the outlist violation.
