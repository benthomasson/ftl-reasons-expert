---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Trace how `_retracted` is set, cleared, and honored across `_import_claims`, `_sync_claims`, `_propagate`, and `recompute_all`; it is the linchpin of "OUT with preserved justifications" behavior.

## Trace of `_retracted` as the “OUT with preserved justifications” sentinel

`_retracted` is not the node’s truth value. It is a metadata sentinel stored at `node.metadata["_retracted"]`. Its purpose is to keep a node’s justifications structurally present while preventing those justifications from acting as live support during propagation/recompute. That is the “OUT with preserved justifications” behavior: the node remains in the graph with its justifications, but `_retracted` makes propagation treat it as locked out.

### 1. `_import_claims` sets `_retracted` for non-live imported claims

`_import_claims` is defined at `reasons/import_agent.py:263`. Within it, the observed set point is:

- `reasons/import_agent.py:311`  
  `network.nodes[node_id].metadata["_retracted"] = True`

It also tracks and returns the count:

- `reasons/import_agent.py:330`  
  `"claims_retracted": retracted`

The supporting docstring observation at `reasons/import_agent.py:537` says beliefs that are OUT/STALE in the source are marked with `_retracted`. So the import path creates OUT-with-preserved-justifications nodes by importing/finding the node, keeping its justifications, and setting the sentinel so propagation will not treat those justifications as currently satisfied support.

### 2. `_sync_claims` set/clears the flag based on remote IN vs OUT

`_sync_claims` is defined at `reasons/import_agent.py:336`. The relevant observations are:

- `reasons/import_agent.py:411-412`  
  If the node is not already retracted, it sets:
  `node.metadata["_retracted"] = True`

- `reasons/import_agent.py:425-426`  
  If the node is retracted, it clears:
  `node.metadata.pop("_retracted", None)`

The comments at `reasons/import_agent.py:402-404` explain the intended reconciliation: a remote flip to IN is handled by the branch that clears `_retracted`; otherwise the retracted state is kept so propagation stays locked. The docstring observation at `reasons/import_agent.py:578` also states: “`_retracted` flag cleared when remote says IN.”

So `_sync_claims` is the main state-reconciliation path: remote OUT/retracted → set sentinel; remote explicit IN → pop sentinel.

### 3. Propagation honors `_retracted` in `network.py`

The observations do not contain a definition for `_propagate` (`locate_propagate` returned `count: 0`), but the honor logic is visible in `reasons/network.py`:

- `reasons/network.py:915`  
  `if node.justifications and not node.metadata.get("_retracted"):`

  This is the key gate: a node may have justifications, but if `_retracted` is present, those justifications are not treated as active support.

- `reasons/network.py:946`  
  `if dep.metadata.get("_retracted"):`

  Dependency traversal also checks the sentinel, so a retracted dependency does not behave as a live support edge.

The API layer reinforces this interpretation:

- `reasons/api.py:1629` references nodes that “be satisfied if not for the `_retracted` flag” and creates defeaters for them.

That is exactly the preserved-justification mechanism: the justification remains as historical/structural information, but `_retracted` prevents it from making the node IN unless and until the flag is cleared.

### 4. Direct set/clear paths around propagation-related code

There is additional direct sentinel handling at `reasons/import_agent.py:464-511`. The observations do not establish the enclosing function name, but the behavior is clear:

- `reasons/import_agent.py:464-467`  
  Comment says `_retracted` is set directly instead of using `retract_after`, specifically to keep OUT-with-justifications nodes locked.  
  `network.nodes[node_id].metadata["_retracted"] = True`

- `reasons/import_agent.py:477-478`  
  Conditional set if not already retracted.

- `reasons/import_agent.py:485`  
  `node.metadata.pop("_retracted", None)`

- `reasons/import_agent.py:491-499`  
  Counts retracted beliefs and sets `_retracted = True`.

- `reasons/import_agent.py:511`  
  Returns `"beliefs_retracted": beliefs_retracted`.

`network.py` also sets/clears the flag directly:

- `reasons/network.py:163` and `reasons/network.py:169` set `_retracted = True`.
- `reasons/network.py:194` clears it with `pop("_retracted", None)`.

And `reasons/api.py:1709` also clears it.

### 5. `recompute_all` is not present in the observations

`locate_recompute_all` returned `count: 0`, so the observations do not show the `recompute_all` definition or its exact call ordering. Therefore the precise recompute path cannot be verified from the supplied data.

What can be inferred is the invariant: `recompute_all`/propagation must honor the same checks shown at `reasons/network.py:915` and `reasons/network.py:946`. If `_retracted` is set, a node with justifications should not become live support. If `_retracted` is cleared, e.g. by `reasons/import_agent.py:425-426`, `reasons/network.py:194`, or `reasons/api.py:1709`, the next propagation/recompute can re-evaluate the preserved justifications normally.

### Missing pieces

- The actual body of `_propagate` is missing from the observations.
- The actual body and caller ordering of `recompute_all` is missing.
- The full set of `_retracted` matches is 104, but only a subset is shown.

## Topics to Explore

- [function] `reasons/import_agent.py:_import_claims` — Inspect the loop around line 311 to confirm exactly which source statuses cause `_retracted=True`.
- [function] `reasons/import_agent.py:_sync_claims` — Read the full branches around lines 402-426 to verify remote OUT vs remote IN reconciliation.
- [file] `reasons/network.py` — Read lines 915 and 946 in context to see how propagation gates node justifications and dependency edges on `_retracted`.
- [general] `recompute-all-call-sites` — Locate the missing `recompute_all` definition and callers to determine when recompute runs after sync/import.
- [file] `reasons/api.py` — Inspect line 1629 and line 1709 for defeater creation and flag-clearing behavior around preserved justifications.

## Beliefs

- `_retracted-is-directly-set-by-import-claims` — `_import_claims` sets `network.nodes[node_id].metadata["_retracted"] = True` at `reasons/import_agent.py:311` and returns `claims_retracted` at line 330.
- `_sync-claims-clears-retracted-on-remote-IN` — `_sync_claims` pops `_retracted` at `reasons/import_agent.py:425-426` when the remote explicitly sends IN.
- `propagation-honors-retracted` — Propagation checks `node.justifications and not node.metadata.get("_retracted")` at `reasons/network.py:915` and checks dependency `_retracted` at `reasons/network.py:946`.
- `retracted-flag-causes-defeater-creation` — `reasons/api.py:1629` creates defeaters for nodes that would be satisfied if not for the `_retracted` flag.
- `direct-retracted-set-preserves-out-with-justifications` — The comment at `reasons/import_agent.py:464-467` states `_retracted` is set directly instead of using `retract_after` to keep OUT-with-justifications nodes locked.
