---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Function: propose_nogood in reasons/mcp_server.py

# `propose_nogood` — Tier 3 MCP Tool (Proposal Workflow)

## 1. Purpose

`propose_nogood` is a thin MCP tool adapter that lets an LLM agent (e.g., Claude) *stage* a contradiction report against a belief network managed by `ftl-reasons`. In TMS (truth maintenance system) terminology, a **nogood** is a set of nodes that cannot all be believed simultaneously; recording one normally triggers **dependency-directed backtracking**, where the system retracts the "weakest premise" to restore consistency.

The key word is *propose*. This is the review-gated counterpart to the Tier-2 `nogood` tool, which calls `api.add_nogood` and mutates the network immediately. `propose_nogood` only persists a pending proposal with full attribution (`reason`, `basis`, `evidence`, `proposer`, `tags`); the contradiction and backtracking take effect only when a reviewer later calls `accept_proposal`. It exists so contradiction handling is auditable, attributable, and gated before any truth values change.

It follows the Tier-3 template exactly — compare `propose_retract` and `propose_supersede`. One deliberate difference: it has no `failure_mode` parameter, because a nogood characterizes a *conflict between* beliefs rather than a defect *of* one belief.

## 2. Contract

**Preconditions**
- `node_ids` refers to existing nodes and contains at least 2 entries. **Neither is enforced here or by the MCP schema** — the schema generated from `list[str]` has no `minItems` constraint, and existence/count checks happen in `api.propose_nogood` (which signals them via `KeyError`/`ValueError`).
- The database is resolvable and writable (via `_get_db()`).

**Postconditions**
- A proposal row with status `"pending"` exists in the proposals table.
- **No node's IN/OUT status changed**; no nogood was recorded in the TMS. The network is bit-for-bit unchanged with respect to truth values.

**Invariants**
- Every return path produces a `str` containing valid JSON.
- Not idempotent: repeated calls presumably create duplicate pending proposals (nothing here dedupes; verify in the api layer).

### Assumptions the type system doesn't enforce
- `len(node_ids) >= 2` — docstring-only; the LLM client is trusted to comply, with a `ValueError` backstop downstream.
- `basis` belongs to a closed vocabulary of evidential bases — the shared `"prior-knowledge"` default across all propose_* tools implies a taxonomy, but this function accepts any string.
- `tags` carries access-control semantics — enforced somewhere in the accept/reject path, not here.
- `api.propose_nogood` returns a JSON-serializable dict — if it didn't, `json.dumps` would raise `TypeError`, which escapes the `except` clause.
- The api's `KeyError` carries a self-describing message. Unlike `show`/`retract`, which format their own `"Node 'x' not found"` message, this tool passes through `str(e)` directly — a bare `KeyError("node-x")` would render as `"node-x"` with no context.

## 3. Parameters

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `node_ids` | `list[str]` | required | The contradictory belief IDs (≥ 2 per docstring) |
| `reason` | `str` | `""` | Why the nodes conflict; review context |
| `basis` | `str` | `"prior-knowledge"` | Evidential basis category |
| `evidence` | `str` | `""` | Supporting evidence text |
| `proposer` | `str` | `""` | Attribution identity (note: `propose_update` defaults to `"llm"`; the manual proposal tools default to `""`) |
| `tags` | `list[str] \| None` | `None` | Access-control tags; `list_proposals` filters by `tag`, so these participate in query filtering |

All optional params default to "empty," so an agent can invoke with just `node_ids`. The `None` default for `tags` correctly avoids a mutable-default footgun.

**Edge cases:** empty or single-element list → `ValueError` downstream; unknown node ID → `KeyError` downstream; `tags=None` vs `[]` are both forwarded and likely equivalent.

## 4. Return Value

Always a JSON string; success and failure are indistinguishable by type. The caller **must** `json.loads` the result and check for an `"error"` key:

- **Success:** pretty-printed (`indent=2`) serialization of whatever `api.propose_nogood` returns — by analogy with `show_proposal` ("snapshot, impact, and resolution history") and the other propose_* tools, likely a proposal ID (sibling format: `prop-...-retract-0`) plus the pending status and a cascade impact preview of the would-be retraction. The exact shape is owned by the api layer.
- **Failure:** `{"error": "<message>"}`.

Note that `indent=2` inflates token consumption in the LLM's context — a deliberate readability tradeoff applied uniformly across this file (the `compact` tool exists separately for budget-constrained reads).

## 5. Algorithm

1. FastMCP invokes the function after schema-validating arguments against the signature (so a non-list `node_ids` is rejected at the protocol boundary before this body runs).
2. Inside the `try`, `_get_db()` resolves the DB path — memoized in the module global `_db`; on first resolution: `REASONS_DB` env var, else walk up from cwd looking for `reasons.db`, else `api.DEFAULT_DB`. (In production, `main()` eagerly sets `_db` before `mcp.run()`, so discovery is fixed at startup; the lazy path matters for direct imports/tests.)
3. Delegate everything to `api.propose_nogood(node_ids, reason=..., basis=..., evidence=..., proposer=..., tags=..., db_path=...)` — validation, snapshot capture, impact computation, and the pending-proposal insert all live there.
4. Serialize the result dict to indented JSON and return it.
5. If step 3 raised `KeyError` or `ValueError`, catch it and return `{"error": str(e)}`.

That's the entire body: a parameter-marshalling adapter. All semantics are downstream.

## 6. Side Effects

- **DB write:** one pending proposal row inserted (via the api layer) — the *only* mutation this tool causes.
- **DB reads:** node lookups, snapshot, cascade impact.
- **Module state:** `_db` memoized on first call (or pre-set by `main()`); potential filesystem walk / env read on first resolution.
- **No network mutation:** truth values, justifications, and the nogood set are untouched.

## 7. Error Handling

| Exception | Origin | Behavior |
|---|---|---|
| `KeyError` | Unknown node ID in `node_ids` | Caught → `{"error": str(e)}` (message supplied by api) |
| `ValueError` | Validation (e.g., < 2 nodes) | Caught → `{"error": str(e)}` |
| `sqlite3.Error`, `OSError`, `RuntimeError`, `TypeError` | Missing/locked DB, serialization failures | **Not caught** — propagates to FastMCP and becomes a protocol-level tool error |

Note the asymmetry with the Tier-2 `nogood` tool, which catches only `KeyError`. The extra `ValueError` catch here is consistent with the other propose_* tools and supports the "minimum count validated downstream" reading. Either way, traceback context is discarded — the client sees only the message string.

## 8. Usage Patterns

The caller is an LLM agent over MCP stdio. Typical lifecycle:

```
search / show / explain  →  identify a conflict
propose_nogood           →  stage it (this tool)
list_proposals / show_proposal → review
accept_proposal / reject_proposal → resolve (accept re-validates against
                                      drift; on drift, proposal → "stale")
```

**Caller obligations:** pass ≥2 valid IDs; parse the JSON and check `"error"`; do not assume anything changed until `accept_proposal` returns; use the Tier-2 `nogood` tool instead when immediate resolution is wanted and no review gate is needed.

## 9. Dependencies

- `json` (stdlib) — serialization on both paths.
- `reasons.api.propose_nogood` — the real implementation; note the naming is 1:1 here, unlike siblings (`propose_retract` → `api.propose_retraction`, `propose_supersede` → `api.propose_supersession`, `propose_add` → `api.propose_addition`). Keyword-argument coupling is implicit; a signature drift in the api breaks this at call time.
- `mcp.server.fastmcp.FastMCP` — `@mcp.tool()` registers the function; the docstring and `Args` section become the tool description shown to the LLM, so **the docstring is a functional part of the API**, not just documentation.
- `_get_db` / `_find_db` / `_db` — module-level DB resolution state.
- Transitively: the SQLite database at the resolved path.

---

## Topics to Explore

- [function] `reasons/api.py:propose_nogood` — The real implementation: validation rules (minimum count, existence), snapshot/impact computation, and how the pending proposal row is persisted. This tool is a thin adapter; all semantics live there.
- [function] `reasons/mcp_server.py:nogood` — The immediate-effect counterpart (`api.add_nogood`); compare when recording a contradiction directly is appropriate vs. routing through the proposal workflow.
- [function] `reasons/mcp_server.py:accept_proposal` — The other half of the lifecycle: drift re-validation and the code path that finally triggers dependency-directed backtracking.
- [general] `dependency-directed-backtracking` — The classic TMS algorithm for resolving nogoods by retracting the "weakest" premise; find how premise strength is defined in this codebase.
- [file] `tests/test_api.py` — Tests covering the proposal lifecycle (propose → accept/reject → stale) and nogood resolution; the fastest way to pin down exact result shapes and validation rules.

## Beliefs

- `propose-nogood-never-mutates-network` — Calling this tool never changes any belief's IN/OUT status; the nogood and backtracking are applied only by `accept_proposal` after acceptance.
- `propose-nogood-returns-in-band-errors` — Both success and failure return a JSON string; `KeyError` and `ValueError` are serialized as `{"error": ...}` rather than raised to the MCP client.
- `propose-nogood-extends-nogood` — `propose_nogood` is the review-gated counterpart of the Tier-2 `nogood` tool; both resolve contradictions via dependency-directed backtracking, but only after different gating.
- `propose-nogood-produces-pending-proposal` — A successful call persists a new proposal row with status "pending" in the proposals table, attributed via `proposer` and `tags`.
- `mcp-db-path-resolution-order` — The database path is resolved once per process: `REASONS_DB` env var first, then the nearest `reasons.db` walking up from cwd, then `api.DEFAULT_DB`; cached in the `_db` module global.
