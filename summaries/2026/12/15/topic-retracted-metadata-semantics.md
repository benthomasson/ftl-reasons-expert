---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: What `metadata["_retracted"]` means vs `truth_value == "OUT"`, since both are used to keep a node OUT for different reasons.

# `truth_value == "OUT"` vs `metadata["_retracted"]`

Both end up making a node OUT, but they answer two different questions: **"what does the RMS currently think?"** vs **"what did a human or remote source command?"**.

## `truth_value: "IN" | "OUT"` — the computed state

- It's a **first-class Node attribute**, stored as a real column (`truth_value TEXT NOT NULL DEFAULT 'IN'`) in the `nodes` table (`reasons/storage.py`, `SCHEMA`). It's what gets exported, filtered, and shown to users.
- It's a **derived state**: a node is IN when at least one of its justifications is satisfied (antecedents IN, outlist OUT), and OUT otherwise.
- It can flip **automatically** during propagation. When a premise goes OUT, dependents cascade OUT and only `truth_value` changes — nothing else is touched.
- It drives user-facing filtering: `tests/test_hide_out.py` exercises `search`, `lookup`, and `compact` all gating on `node.truth_value == "OUT"` (e.g. `reasons/api.py:3076`, `3208`, `3322`).

## `metadata["_retracted"]` — the "lock OUT" directive

- It's a **flag inside the node's JSON metadata blob** (`metadata_json` column in `storage.py`), not a first-class column. Not indexable, not queryable as a column.
- It means: **"this node was deliberately retracted (by a user or by an imported source that told us the claim is OUT/STALE) and it must stay OUT even if propagation would otherwise flip it back IN."** It's a *directive*, not a state.
- It's set when:
  - A user calls `Network.retract_node` — see the guard at `reasons/network.py:162-169` (`if node.truth_value == "OUT": node.metadata["_retracted"] = True`, then set both).
  - An import sees an OUT/STALE claim: `reasons/import_agent.py:311-312`, `464-468`, `477-478`, `495-498`. The comment at `import_agent.py:464-466` is explicit: *"Set `_retracted` directly instead of using `retract_after` … `_retracted` to keep OUT-with-justifications nodes locked."*
- It's **consulted during propagation and re-derivation**:
  - `reasons/network.py:915` — `if node.justifications and not node.metadata.get("_retracted"):` skips re-deriving a node that has justifications but is locked OUT.
  - `reasons/network.py:946` — `if dep.metadata.get("_retracted"):` treats a locked dependency as unavailable.
  - `reasons/import_agent.py:411-415` — comment at 402-404 says `_retracted` is set *"so both `_propagate()` … remote explicitly sends IN (the else branch clears `_retracted`)."*
  - `reasons/api.py:1629` — *"be satisfied if not for the `_retracted` flag. For each, creates a defeater"* — the API materializes a defeater justification so the RMS itself enforces the OUT.
- It's cleared only by **explicit un-lock actions**:
  - `reasons/api.py:1709` — `node.metadata.pop("_retracted", None)` (the sanctioned unretract path; propagation is then allowed to recompute).
  - `reasons/import_agent.py:425-426`, `485` — the remote explicitly said IN.
  - `reasons/network.py:194`.

## Why both exist

`truth_value` is a **consequence** — the fallout of the current belief graph. `_retracted` is a **premise/override** — intent that has to survive re-propagation.

Without the flag, a node imported with an OUT status would only stay OUT until the next propagation pass, at which point its justifications might flip it back IN and silently override what the remote told us. `retract_node` sets **both** (`network.py:162-169`) for the same reason: even if a new supporting justification arrives later, the user's explicit retraction should still hold. The only way to release that lock is the un-lock path at `api.py:1709`, which pops the flag and lets the RMS decide the new truth value.

Put short:

| | `truth_value == "OUT"` | `metadata["_retracted"]` |
|---|---|---|
| Kind | State (result of propagation) | Directive (override that survives propagation) |
| Storage | Real DB column | `metadata_json` field |
| Who sets it | RMS propagation, `retract_node` | `retract_node`, `import_agent` (OUT/STALE claims) |
| Can it flip IN by itself? | Yes — new valid justification → IN | No — must be explicitly popped |
| Typical consumer | Export/search/wiki filtering (`test_hide_out.py`) | Propagation guards (`network.py:915,946`), api defeater creation (`api.py:1629`), wiki flag (`build_wiki.py:134`) |

## What's not in the observations (worth confirming)

- The full body of `_propagate` (we only see its call sites) — would confirm exactly which branches check `_retracted`.
- The full `retract_node` body around `network.py:162-169` and the exact unretract function at `api.py:1709`.
- The body of the import branch at `import_agent.py:411-426`, `.464-468`, `.477-498` — we have comments but not full logic.
- Whether `_retracted` is ever set without also setting `truth_value = "OUT"` in practice (the observations suggest not).

---

## Topics to Explore

- [function] `reasons/network.py:_propagate` — Where `_retracted` is actually read (`network.py:915`, `946`) and how the propagation loop distinguishes "locked OUT" from "computed OUT"
- [function] `reasons/network.py:retract_node` — Confirms `truth_value = "OUT"` and `metadata["_retracted"] = True` are set together around lines 162-169
- [function] `reasons/api.py:unretract_node` — The counterpart at `api.py:1709` that pops `_retracted` and hands control back to propagation
- [file] `reasons/import_agent.py` — The import branch at lines 400-500 encodes remote OUT/STALE claims as `_retracted`, and clears it when the remote says IN
- [file] `reasons/export_markdown.py` — How `status == "OUT"` (truth_value) interacts with `retract_reason` (metadata) for rendering

## Beliefs

- `retracted-flag-prevents-propagation-flip` — `metadata["_retracted"]` is checked at `network.py:915` and `946` to skip propagation; `truth_value == "OUT"` alone does not prevent a node from being re-derived IN.
- `retract-node-sets-truth-value-and-retracted-flag` — `Network.retract_node` sets `truth_value = "OUT"` and `metadata["_retracted"] = True` in the same code path (`network.py:162-169`).
- `unretract-clears-retracted-flag` — `api.py:1709` pops `_retracted`, which is the sanctioned release path for a locked-OUT node.
- `import-agent-encodes-remote-retraction-via-flag` — `import_agent.py` sets `_retracted` for OUT/STALE claims (`411-415`, `464-468`) and pops it when the remote explicitly says IN (`425-426`, `485`).
- `retracted-flag-is-metadata-not-a-column` — `_retracted` lives inside the `metadata_json` column, whereas `truth_value` is a first-class column in the `nodes` table (`storage.py`, `SCHEMA`).
- `api-creates-defeater-for-retracted-nodes` — `api.py:1629` materializes a defeater justification for nodes whose justification would otherwise be satisfied "if not for the `_retracted` flag."
