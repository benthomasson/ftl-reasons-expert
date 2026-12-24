---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Function: accept_proposal in reasons/mcp_server.py

# `accept_proposal` — MCP Tool for Committing Proposals

**Location:** `reasons/mcp_server.py` (Tier 3: Proposals)
**Signature:** `accept_proposal(proposal_id: str, voter: str = "") -> str`

## 1. Purpose

This is the **commit step** of the proposal workflow — the gate through which a pending proposal becomes an actual change to the belief network.

The system deliberately separates *proposing* changes from *applying* them. `propose_retract`, `propose_supersede`, `propose_add`, `propose_nogood`, and `propose_update` all record intent as pending proposals without touching truth values. Of the three resolution tools (`accept_proposal`, `reject_proposal`, `withdraw_proposal`), **only this one mutates the network**.

Note what this function is *not*: it contains zero business logic. It's a thin adapter at the MCP boundary. All real work — pending-status check, drift re-validation, change application, status transition — lives in `api.accept_proposal`. This function resolves the DB path, delegates, serializes the result, and translates exceptions into JSON error payloads.

## 2. Contract

**Preconditions** (enforced in the API layer, not here):
- A proposal with `proposal_id` exists in the database.
- The proposal is in `pending` status.
- The target belief has not drifted since proposal creation (snapshot matches live state).

**Postconditions:**
- Returns a string, always — for the caught exception paths. The function never raises `KeyError`/`ValueError` itself.
- Success: pretty-printed JSON of the API result dict.
- Expected failure: `{"error": "<message>"}`.
- Drift: per the docstring, drift is *not* an error — the proposal transitions to `stale` and nothing is applied. Presumably that comes back as a normal result describing the stale transition (the exact shape lives in the API).

**Invariants:**
- The MCP layer never touches the network directly; all mutations flow through `reasons.api`.
- Errors-as-data: the caller must inspect the parsed response for an `"error"` key, not rely on transport-level error signals.

**Assumptions not enforced by the type system:**
- `proposal_id` follows the `prop-{target_id}-{action}-{n}` convention (per `show_proposal`'s docstring example). Any string type-checks.
- Empty `voter` (`""`) is acceptable to the API — audit degradation is silently tolerated.
- `api.accept_proposal` returns a JSON-serializable dict. If it didn't, `json.dumps` would raise `TypeError`, which is **uncaught**.
- `KeyError`/`ValueError` cover all expected failure modes. They don't — see §7.

## 3. Parameters

- **`proposal_id: str`** (required) — the proposal identifier, e.g. `"prop-node-id-retract-0"`. Edge cases: nonexistent ID → `KeyError` path; already-resolved (accepted/rejected/withdrawn/stale) ID → likely `ValueError` path; empty string → `KeyError` path.
- **`voter: str = ""`** (optional) — identity recorded with the resolution for the audit trail. Note the asymmetry with creation-side tools: proposals have a `proposer`, resolutions have a `voter`. There is no validation here that the voter is non-empty, authorized, or distinct from the proposer. If the proposal's access-control `tags` are enforced at acceptance, that happens in the API layer — invisible from this file.

Because both parameters are plain `str`, FastMCP's schema generation is trivial; the docstring `Args:` lines are what the LLM actually sees as parameter descriptions. Docstring quality here is functional, not cosmetic.

## 4. Return Value

Always a JSON string (on the caught paths):

- **Success:** `json.dumps(result, indent=2)` — indented, LLM-friendly. Contents are determined by the API; based on sibling tools, expect status transition info, applied action, and cascade impact (which beliefs changed truth value).
- **Expected failure:** `json.dumps({"error": str(e)})` — note: *not* indented, and `str()` of a `KeyError` includes repr-quotes of its argument. If the API raises `KeyError("prop-x")`, the client sees `{"error": "'prop-x'"}` — cryptic. Compare with `show`/`explain`/`show_proposal`, which catch `KeyError` and format friendlier messages like `f"Node '{node_id}' not found"`. The proposal tools just pass `str(e)` through.
- **Uncaught failure:** anything outside `KeyError`/`ValueError` propagates, breaking the "always returns JSON" contract.

**Caller obligation:** parse the JSON and branch on the presence of `"error"`.

## 5. Algorithm

1. **Registration (import time):** `@mcp.tool()` wraps the function and registers it with the `FastMCP("reasons")` instance. FastMCP derives the tool's JSON schema from the signature plus the docstring summary and `Args` section. The server runs via `main()` → `mcp.run()` over stdio.
2. **Invocation:** an MCP client (e.g., Claude) sends the tool call; FastMCP dispatches with `proposal_id` and `voter` as strings.
3. **DB resolution:** `_get_db()` returns the cached `_db` global. In the normal server flow, `main()` already set it via `_find_db()` at startup; the lazy path in `_get_db()` matters only when tools are called without `main()` (e.g., direct imports in tests). Resolution order: `REASONS_DB` env var → walk up from cwd looking for `reasons.db` → `api.DEFAULT_DB`. The result is cached for process lifetime.
4. **Delegation:** `api.accept_proposal(proposal_id, voter=voter, db_path=...)` does the real work: load the proposal, require pending status, compare the stored snapshot against live network state (drift re-validation — essentially optimistic concurrency control, like an HTTP `ETag`/`If-Match`), then either apply the change (retract cascade, supersede, add, nogood backtracking) and mark accepted, or mark stale without applying.
5. **Serialization:** result dict → pretty JSON.
6. **Error translation:** `except (KeyError, ValueError)` → `{"error": str(e)}`.

## 6. Side Effects

**Direct:** possibly initializes the `_db` module global; reads env vars/filesystem on first resolution.

**Via the API call (the significant ones):**
- **Network mutation:** accepting a retract cascades `OUT` to all dependents; supersede retracts the old node and creates a replacement; add inserts a new node; nogood triggers dependency-directed backtracking that retracts the weakest premise. Truth values of arbitrarily many beliefs can flip in one call.
- **Proposal record mutation:** status `pending` → `accepted` (or `stale`), with voter and resolution recorded.
- SQLite reads/writes at `db_path`, under whatever transaction boundary the API layer uses.

No network I/O; no writes to stdout from this function (FastMCP owns the transport).

## 7. Error Handling

**Caught and converted to JSON error payloads:**
- `KeyError` — the codebase's canonical "not found" signal (same pattern in `show`, `explain`, `show_proposal`).
- `ValueError` — invalid state transitions (e.g., accepting a non-pending proposal).

**Not caught — and note the inconsistency:** `propose_update` catches `(KeyError, ValueError, RuntimeError, OSError)`, but this function catches only the first two. An `OSError` from the database or a `RuntimeError` from the API escapes the handler and surfaces as a tool exception rather than a JSON error. `TypeError` from `json.dumps` on a non-serializable result would also escape.

Nothing is silently swallowed — errors surface in the response payload — but the "always returns a string" contract only holds for the two caught types.

## 8. Usage Patterns

Typical propose → review → resolve flow:

1. Create proposals (`propose_retract`, `propose_supersede`, `propose_add`, `propose_nogood`, or bulk `propose_update`).
2. Review: `list_proposals(proposal_status="pending")` → `show_proposal(id)` to inspect the stored snapshot and computed cascade impact.
3. Resolve: `accept_proposal(id, voter="...")` — or `reject_proposal` / `withdraw_proposal`, which leave the network untouched.

**Caller obligations:**
- Verify the proposal is pending first, or handle the `ValueError` result gracefully.
- Always pass `voter` in real usage — the `""` default degrades the audit trail.
- On success, read the cascade results in the response to report what actually changed.
- On drift, expect a `stale` outcome (not an `"error"` key) — the correct recovery is to re-propose against current state.

**Why drift detection exists architecturally:** each MCP client session spawns its own server process, and the CLI operates on the same SQLite file. Multiple writers share one DB with no visible locking at this layer; the snapshot-and-revalidate pattern is the coordination mechanism preventing stale proposals from clobbering concurrent changes.

## 9. Dependencies

- `json` (stdlib) — response serialization.
- `reasons.api` — `api.accept_proposal` (all logic) and `api.DEFAULT_DB` (fallback path via `_find_db`).
- `mcp.server.fastmcp.FastMCP` — tool registration, schema generation, stdio transport.
- `_get_db` / `_find_db` — module-local; depend on `os.environ["REASONS_DB"]`, a cwd-upward filesystem walk, and existence checks.
- Transitive: `sqlite3` via the API layer; the proposals table schema (which stores snapshots used for drift checks).

---

## Topics to Explore

- [function] `reasons/api.py:accept_proposal` — Where drift re-validation, the pending-status check, and change application actually live; the MCP layer is only a facade over this.
- [general] `proposal-lifecycle` — The `pending → accepted/rejected/withdrawn/stale` state machine and which transitions each tool permits.
- [function] `reasons/mcp_server.py:_find_db` — DB path resolution order (env var → cwd walk → DEFAULT_DB) and the process-lifetime caching of `_db`.
- [file] `tests/test_api.py` — Contract tests for acceptance behavior, drift scenarios, and cascade effects that define the API's real guarantees.
- [general] `mcp-error-convention` — The errors-as-JSON-payload pattern and its inconsistencies across tools (`propose_update` catches `RuntimeError`/`OSError`; `accept_proposal` doesn't).

## Beliefs

- `accept-proposal-delegates-to-api` — All business logic — pending-status check, drift re-validation, change application, status transition — lives in `reasons.api.accept_proposal`; the MCP function only resolves the DB path, delegates, and serializes.
- `accept-proposal-returns-error-not-raises` — `KeyError` and `ValueError` from the API layer are converted into a JSON string with an `"error"` key rather than propagated to the MCP client.
- `accept-proposal-mutates-network` — Accepting a proposal is the only proposal-resolution operation that changes belief truth values; `reject_proposal` and `withdraw_proposal` leave the network untouched.
- `drift-causes-stale-status` — If the target belief changed since the proposal was created, acceptance marks the proposal `stale` instead of applying the change.
- `accept-proposal-misses-runtime-errors` — Unlike `propose_update`, `accept_proposal` does not catch `RuntimeError` or `OSError`, so those failures escape the JSON-error convention and propagate as tool exceptions.
