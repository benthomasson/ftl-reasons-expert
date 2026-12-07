---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Function: add_node in reasons/pg.py

## Explanation of `PgApi.add_node`

### 1. Purpose

`PgApi.add_node` is the primary public entry point for adding a single belief (a *node*) to the PostgreSQL-backed dependency network. It encapsulates the entire write path for a new claim: duplicate detection, justification parsing, namespace prefixing/gating, reference validation, row insertion, truth-value computation, access-tag inheritance, and (finally) transaction commit. It is the counterpart of the in-memory `Network.add_node` (see `reasons/api.py`).

The method exists so that adding a belief is a single atomic database transaction rather than a load-modify-save of a JSON network, which enables multi-tenant, concurrent writer scenarios.

---

### 2. Contract

**Preconditions**
- `self.conn` is an open psycopg v3 connection with `autocommit=False` (created by `PgApi.__init__`).
- `self.domain_id` is a valid UUID string (the tenant key).
- `node_id` is a string; if `namespace` is passed and `node_id` contains no `:`, it will be auto-prefixed.
- `sl`, `cp`, `unless` are **comma-separated strings** (not lists). Passing lists will raise `AttributeError` because `_parse_justifications` calls `.split(",")`.
- Every antecedents/outlist reference must already exist in `rms_nodes` for this domain — validated later, so the caller cannot skip it.
- `access_tags`, if provided, must be an iterable of strings (only used via `sorted(...)`).

**Postconditions (on success)**
- A row in `rms_nodes` with `truth_value ∈ {'IN','OUT'}`.
- Zero or more rows in `rms_justifications` (one per parsed SL/CP clause).
- `access_tags` in `metadata` are sorted; inherited tags from antecedents are merged in via `_inherit_access_tags`.
- `_log` writes an `"add"` entry to `rms_propagation_log`.
- The connection is **committed** before return.

**Invariants guaranteed after return**
- `(node_id, domain_id)` is unique (PK).
- Every antecedent/outlist referenced by stored justifications exists.
- Under namespace mode: every stored justification has `namespace:active` in its antecedents (even the synthesized default SL one).
- `type == "premise"` iff no justifications were stored.

**Non-atomicity caveat**: `ensure_namespace` commits its own transaction. If `add_node` later raises (e.g., duplicate ID or missing reference), the newly created `namespace:active` premise will *remain* committed. `add_node` is therefore not atomic across the "ensure namespace + insert node" sequence.

---

### 3. Parameters

| Name | Type | Semantics / Edge cases |
|---|---|---|
| `node_id` | `str` | Unique belief identifier. Auto-prefixed with `namespace:` if `namespace` given and no `:` present. |
| `text` | `str` | Human-readable claim text; stored verbatim. |
| `sl` | `str` | Comma-separated "supportive law" antecedents. Parsed into an `SL` justification. Empty → skipped. |
| `cp` | `str` | Comma-separated "contrapositive" antecedents → an additional `CP` justification. |
| `unless` | `str` | Comma-separated outlist. **Only attached if `sl` or `cp` is non-empty** (`_parse_justifications` drops it otherwise). |
| `label` | `str` | Free-form label attached to every generated justification (e.g., `"summarizes"`). |
| `source` / `source_url` | `str` | Provenance fields written to the node row. |
| `access_tags` | `iterable[str] \| None` | If truthy, stored sorted in `metadata["access_tags"]`. Empty list is treated as absent (falsy check). |
| `namespace` | `str \| None` | Enables namespace mode (see §5 step 3 & 7). Triggers `ensure_namespace`. |
| `example` | `any \| None` | Stored in `metadata["example"]`. Uses `is not None`, so `example=""` still serializes. |

---

### 4. Return Value

```python
{
    "node_id": <str>,          # possibly namespace-prefixed
    "truth_value": "IN"|"OUT", # computed from justifications (IN if premise)
    "type": "premise"|"derived",
    "premise_count": <int>,    # total premises in this domain AFTER the insert
}
```

The caller **must** handle exceptions (see §7) — failed calls return no dict. Note that `type` is computed *after* namespace synthesis, so a namespace-only call with no `sl`/`cp` still returns `"derived"` (the synthesized SL gate counts as a justification). `premise_count` includes the just-inserted node if it is itself a premise, because the `SELECT COUNT` runs in the same transaction after `_add_node_raw`.

---

### 5. Algorithm

1. **Capture `pid = self.domain_id`.**

2. **Build metadata** from `access_tags` (truthy check → sorted list) and `example` (is-not-`None` check).

3. **Namespace pre-processing** (before opening the cursor):
   - If `namespace` and `node_id` has no `:`, prefix as `f"{namespace}:{node_id}"`.
   - Call `self.ensure_namespace(namespace)` — creates the `namespace:active` premise if missing. **This commits separately.**

4. **Open a cursor** `with self.conn.cursor() as cur:`.

5. **Duplicate check:** `SELECT 1 … WHERE id=%s AND domain_id=%s` → `ValueError` if present.

6. **Parse justifications:** `_parse_justifications(sl, cp, unless, label)` produces a list of `{type, antecedents, outlist, label}` dicts. Silent edge: `unless` without `sl` or `cp` yields no justification.

7. **Namespace rewriting** (only if `namespace` set):
   - Prefix every antecedent and outlist entry that lacks `:` with `namespace:`.
   - If justifications list is empty, synthesize one: `{type: "SL", antecedents: [namespace:active], outlist: [], label: ""}` — trust gate for otherwise-unconditional beliefs.
   - Otherwise, for each justification, append `namespace:active` to its antecedents if not already present. This enforces the "beliefs are only trusted because the agent is trusted" invariant.

8. **Validate references** (only if `justifications` non-empty): `_validate_refs` raises `KeyError` listing any missing antecedent/outlist node.

9. **Insert node and justifications:** `_add_node_raw(...)` inserts the node row (default `truth_value` placeholder), inserts justification rows, calls `_compute_truth` (SQL over referenced nodes) or returns `"IN"` for premises, then `UPDATE`s the node's `truth_value`, and logs `'add'`.

10. **Inherit access tags:** if `justifications`, `_inherit_access_tags` unions access tags from all antecedents into this node's metadata and `UPDATE`s.

11. **Count premises in the domain:** `SELECT COUNT(*) …` filtering nodes with no justification rows.

12. **Commit** `self.conn.commit()` after the `with` block.

13. **Return** the result dict.

---

### 6. Side Effects

- **Database writes**: `rms_nodes` (insert + truth_value update + metadata update for access tags), `rms_justifications` (one row per justification), `rms_propagation_log` (via `_log`).
- **Independent commit**: `ensure_namespace` commits its own transaction before `add_node`'s primary work starts.
- **Transaction boundary**: The method ends with `self.conn.commit()` — the caller must not rely on pending state.
- **No rollback on error**: If an exception is raised inside the `with self.conn.cursor()` block, the cursor context closes but the underlying connection is **not** rolled back. `add_node` does not use `with self.conn:`. A subsequent statement on the same connection will continue inside the same (partial) implicit transaction. `PgApi.__exit__` will roll back only if the caller uses `with PgApi(...) as api:` and the exception propagates out of the `with` block.

---

### 7. Error Handling

| Exception | Trigger |
|---|---|
| `ValueError(f"Node '{id}' already exists")` | Duplicate `(node_id, domain_id)`. |
| `KeyError("Referenced nodes do not exist: ...")` | `_validate_refs` failed — some antecedent/outlist not present. |
| `psycopg.errors.UniqueViolation` | Race condition between check and insert (or `ensure_namespace` racing another caller — `ensure_namespace` has no `ON CONFLICT`). |
| `AttributeError` | `sl`/`cp`/`unless` passed as non-string (e.g., list) — `.split` will fail. |
| `psycopg.*` | Any generic DB error (connection lost, constraint violation, etc.). |

**Not** returned as errors: a passing `unless` with empty `sl`/`cp` is silently discarded. Similarly `access_tags=[]` is treated as absent.

---

### 8. Usage Patterns

```python
# Pure premise
api.add_node("axiom-1", "The earth is round")  # type == "premise"

# Derived belief
api.add_node("theorem-1", "Geometry is consistent", sl="axiom-1")  # type == "derived"

# CP justification (contrapositive)
api.add_node("contra", "If not B then not A", cp="b-node")

# Namespace-scoped belief (only trusted while agent X is active)
api.add_node("claim-a", "X believes A", namespace="agent_x")

# Access-restricted belief
api.add_node("secret", "…", access_tags={"team-a", "audit"})
```

**Caller obligations**
- Treat the connection state as potentially dirty after any exception (the transaction is still open). Either roll back explicitly or wrap in `with api:` to leverage `__exit__`.
- If atomicity of "create namespace + publish node" matters, do not rely on `add_node` — call `ensure_namespace` yourself first, then `add_node`.
- `unless` must accompany at least one of `sl` or `cp` to have any effect.

---

### 9. Dependencies

- **Internal**:
  - `self._parse_justifications` — SL/CP/unless string parsing.
  - `self.ensure_namespace` — namespace `active` premise creation (itself an inserting, committing side-effect).
  - `self._validate_refs` — existence check over antecedents/outlist.
  - `self._add_node_raw` — the actual row/justification insert + truth computation + `_log`.
  - `self._inherit_access_tags` — metadata union from antecedents.
- **External**: `psycopg` (v3) — imported at module top; `_require_psycopg` gates class instantiation.
- **DB schema**: `rms_nodes`, `rms_justifications`, `rms_propagation_log` (see `SCHEMA` constant). Check constraints enforce `truth_value ∈ {'IN','OUT'}` and `justification.type ∈ {'SL','CP'}`.

---

## Topics to Explore

- [function] `reasons/pg.py:_add_node_raw` — The underlying insert primitive that `add_node` and import paths share; reveals how truth values are computed before `UPDATE`.
- [function] `reasons/pg.py:ensure_namespace` — Explains the `namespace:active` premise lifecycle and why `add_node` is not fully atomic across namespace creation.
- [function] `reasons/pg.py:_compute_truth` — The `IN`/`OUT` decision rule (SL/CP, inlist `all IN`, outlist `all OUT`) that `_add_node_raw` uses to set the node's initial truth value.
- [function] `reasons/pg.py:_inherit_access_tags` — The union logic that propagates access tags from antecedents, which is why `add_node` needs a post-insert `UPDATE`.
- [general] `namespace-trust-model` — How `namespace:*` prefixing + `namespace:active` gate implements per-agent trust, and how `list_namespaces` / `ensure_namespace` fit into that model.

## Beliefs

- `add-node-requires-unique-domain-scoped-id` — `add_node` enforces `(node_id, domain_id)` uniqueness twice: a `SELECT 1` pre-check raising `ValueError`, backed by the DB primary key.
- `add-node-produces-committed-transaction` — On success, `add_node` calls `self.conn.commit()` before returning; the caller must not commit again.
- `add-node-enforces-reference-existence` — Any antecedent/outlist that does not resolve to an existing (domain-scoped) node raises `KeyError` before any row is inserted.
- `namespace-mode-injects-active-premise-as-antecedent` — Every justification produced under `namespace=` (synthesized or provided) has `namespace:active` appended to its antecedents.
- `ensure-namespace-breaks-add-node-atomicity` — Because `ensure_namespace` commits its own transaction before the main insert, a subsequent failure in `add_node` leaves the newly created `namespace:active` premise persisted.
- `add-node-ignores-unless-without-sl-or-cp` — `_parse_justifications` only attaches `outlist` to an `SL`/`CP` justification, so a bare `unless=` argument on `add_node` has no observable effect.
