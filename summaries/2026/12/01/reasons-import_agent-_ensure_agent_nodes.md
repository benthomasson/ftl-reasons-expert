---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Function: _ensure_agent_nodes in reasons/import_agent.py

# `_ensure_agent_nodes` — Explanation

## Purpose

`_ensure_agent_nodes` is the bootstrap helper for the per-agent "infrastructure nodes" that every imported agent gets in the belief network. When beliefs from another agent are imported or synced under a namespace (`aap-expert:belief-42`), the network needs two *pseudo-nodes* to model:

1. **`{agent}:active`** — a premise that represents *"we currently trust this agent's beliefs."* Being a premise (no justifications), it is assumed IN unless explicitly retracted.
2. **`{agent}:inactive`** — a derived relay node that is the logical **complement** of `active`. Its sole justification is an SL with an empty antecedent list and `active` in its *outlist*. That means `inactive` is IN **iff** `active` is OUT.

The complement is the "kill switch" mechanism described in the module docstring: every imported belief carries `{agent}:inactive` in its own outlist, so retracting `active` flips `inactive` to IN and cascades **all** of that agent's beliefs to OUT in one step.

Crucially, `active` is **not** added to each belief's antecedents — that would give every belief an always-satisfiable support that could never be individually retracted. Instead the *negation* goes into the outlist. `_ensure_agent_nodes` exists to guarantee this pair exists before any beliefs are wired up to it.

## Contract

**Preconditions**
- `network` is a `Network` instance exposing `.nodes` (dict-like, supports `in`) and `.add_node(...)` accepting at minimum `id`, `text`, `source`, `metadata`, and optionally `justifications`.
- `agent_name` is a string; it is interpolated verbatim into node IDs.
- `Justification` is importable from the package (it is, at the top of the file).

**Postconditions**
- `network.nodes` contains `f"{agent_name}:active"` after the call.
- `network.nodes` contains `f"{agent_name}:inactive"` after the call.
- If `active` was newly created, its metadata is `{"agent": agent_name, "role": "agent_premise"}` and it has **no justifications** (premise semantics).
- If `inactive` was newly created, it has exactly **one** `Justification(type="SL", antecedents=[], outlist=[active_id])` and metadata `{"agent": agent_name, "role": "agent_inactive"}`.
- The returned `created_premise` is `True` iff the `active` node was absent before this call.

**Invariants / assumptions not enforced by types**
- **Idempotent but not "refreshing".** If a node already exists it is left untouched — even if `source_path`, text, or metadata would now differ. Callers cannot use this function to update provenance on an existing agent's premise.
- **`created_premise` tracks only `active`.** If `active` existed but `inactive` did not, a node *is* created yet `created_premise` remains `False`. Do not use the flag as "anything was created."
- **`agent_name` is trusted verbatim.** It is dropped straight into an f-string; it could contain `:`, spaces, or reserved names and the function won't notice. Collision avoidance relies entirely on callers using sane names.
- **Ordering matters for the outlist dependency.** `active` is added *before* `inactive`, so when `add_node` processes `inactive`'s outlist referencing `active_id`, the referenced node already exists. The reverse order could break registration or validation inside `add_node`.
- **Premise/IN semantics are assumed, not guaranteed here.** The function never asserts or computes truth values; it relies on `add_node` (or the subsequent `recompute_all()` in the callers) to treat the no-justification `active` node as a premise and therefore IN.

## Parameters

| Param | Expected type | Meaning | Edge cases |
|---|---|---|---|
| `network` | `Network` | Mutable network object; the sole target of side effects. | Duck-typed — no `isinstance` check. Any object with `.nodes` and `.add_node` works but isn't the intended contract. |
| `agent_name` | `str` | Used to build `{agent_name}:active` / `:inactive` and to embed in node text/metadata. | Empty string → `:active` / `:inactive` nodes (weird, not prevented). Non-string coerced silently by the f-string. |
| `source_path` | `str`, default `""` | Provenance string stored on both new nodes' `.source`. | `""` produces nodes with empty source. Existing nodes are *not* re-stamped if a new path is passed on a later call. |

## Return Value

Returns a 3-tuple `(active_id, inactive_id, created_premise)`:

- `active_id` — `"{agent_name}:active"` (always the same string, exists or not).
- `inactive_id` — `"{agent_name}:inactive"`.
- `created_premise` — boolean; `True` **only** if the `active` node did not exist in `network.nodes` before this call.

Both callers (`_import_claims`, `_sync_claims`) capture the three values and put `created_premise` into their result dict. Within this module the flag is purely informational — it does **not** trigger an `assert_node` or any special branch. The `active` premise is expected to become IN via `add_node`'s default premise handling and/or the later `recompute_all()`.

## Algorithm

1. Build `active_id = f"{agent_name}:active"` and `inactive_id = f"{agent_name}:inactive"`.
2. Initialize `created_premise = False`.
3. **Membership check on `active`.** If `active_id` is not in `network.nodes`:
   - Call `network.add_node(id=active_id, text=..., source=source_path, metadata={"agent": agent_name, "role": "agent_premise"})`.
   - No `justifications` argument → node has none → premise.
   - Set `created_premise = True`.
   - If it **is** already present: skip; leave its text/source/metadata untouched.
4. **Membership check on `inactive`.** If `inactive_id` is not in `network.nodes`:
   - Call `network.add_node(...)` with a single `Justification(type="SL", antecedents=[], outlist=[active_id])`.
   - Because `active` was (re)ensured in step 3, `active_id` is a valid existing node at this point — important for dependent registration inside `add_node`.
   - If already present: skip (even if its justification is stale).
5. Return `(active_id, inactive_id, created_premise)`.

The two `if` blocks are independent, so the four states (both new / active new & inactive old / active old & inactive new / both old) are all handled correctly, except that `created_premise` only reflects the *active* half.

## Side Effects

- **Mutates `network.nodes`** by adding up to two nodes. Node-level mutations cascade inside `network.add_node` (truth-value bookkeeping, dependent registration) — not visible here but implied by `_fixup_dependents`'s existence.
- **Registers a justification** on `inactive` that references `active_id` in its outlist. Whether that back-reference is registered as a dependency at creation time depends on `add_node`; both callers invoke `_fixup_dependents(network)` later, which calls `network._rebuild_dependents()` to make sure outlist-to-antecedent pointers are consistent.
- **No I/O, logging, or external calls.** Purely in-memory.
- **No `recompute_all`/propagation.** Truth-value propagation happens later in `_import_claims` / `_sync_claims`.

## Error Handling

- **No try/except.** Any exception from `network.add_node` (validation errors, malformed justification, etc.) propagates to the caller.
- **No validation of inputs.** A `None` `agent_name` won't raise (f-string coerces to `"None:active"`); an empty `agent_name` yields `":active"` / `":inactive"` nodes. Neither is caught or warned about.
- **No detection of pre-existing but *inconsistent* nodes.** If `{agent}:inactive` exists with the wrong justification (e.g., someone edited the network manually), this function will not repair it. It assumes existing `active`/`inactive` nodes are already correct.
- **No partial-failure cleanup.** If `active` is added but `inactive`'s `add_node` raises, `active` remains in the network — the pair is not atomic.

## Usage Patterns

Called exactly at the start of `_import_claims` and `_sync_claims`:

```python
active_id, inactive_id, created_premise = _ensure_agent_nodes(
    network, agent_name, source_path
)
```

The returned `inactive_id` is then threaded into every imported belief via `_build_justifications(...)`, which prepends `inactive_id` to each belief's outlist. Callers are responsible for:

- Running `_fixup_dependents(network)` and `network.recompute_all()` afterwards (both `_import_claims` and `_sync_claims` do).
- Never assuming existing premise nodes can be re-stamped — call `_sync_claims` and rely on the remote-wins paths there, not on re-invoking `_ensure_agent_nodes` for updates.
- Using the same `agent_name` for import and sync of the same agent; otherwise two separate pairs of active/inactive nodes will be created.

## Dependencies

- **`Justification`** — imported at the top of the module (`from . import Justification, Nogood`). Provides the SL justification model used for the kill switch.
- **`Network`** (type annotation only on the public API; this helper itself is duck-typed). Relies on `network.nodes` (dict), `network.add_node`, and — indirectly through the callers — `network._rebuild_dependents`, `network.recompute_all`, `network.retract`, `network.assert_node`.
- **No external libraries.** Uses only f-strings and boolean literals.

## Topics to Explore

- [file] `reasons/network.py` — Understand `add_node` semantics: default truth value for premises, how outlist references are registered as dependents, and why `_rebuild_dependents` is needed.
- [function] `reasons/import_agent.py:_import_claims` — See full lifecycle of the returned `(active_id, inactive_id, created_premise)` and how `inactive_id` flows into every imported belief's outlist.
- [general] `kill-switch-justification-pattern` — The SL justification with empty antecedents and a negated outlist; the standard TMS idiom for "derived inverse."
- [file] `tests/test_import_agent.py` — Confirm tested behaviors of `active`/`inactive` creation, idempotency, and cascade-on-retraction.
- [function] `reasons/network.py:recompute_all` — Verify that no explicit assertion of `active` is required after node creation, and how `inactive` flips when `active` changes.

## Beliefs

- `ensure-agent-nodes-is-idempotent` — Repeated calls for the same `agent_name` never duplicate and never update the `active`/`inactive` nodes; only missing nodes are added.
- `inactive-node-requires-active-outlist` — The `inactive` node is created with exactly one SL justification whose only outlist entry is `active_id`, making it the logical inverse of `active`.
- `created-premise-signals-active-node-creation-only` — `created_premise` is `True` iff the `active` node was absent before the call; it is `False` when only `inactive` was newly created.
- `active-node-is-a-premise` — `active` is created with no justifications, so the network treats it as an IN-assumed premise once propagation runs.
- `agent-name-interpolated-verbatim` — Node IDs are built by direct f-string interpolation of `agent_name` with no validation or escaping for `:` or other reserved characters.
