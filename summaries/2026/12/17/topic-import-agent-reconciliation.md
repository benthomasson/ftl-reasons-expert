---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: The recurring fixes across 0.14.0, 0.16.0, and 0.17.0 (`sync-agent`, outlist preservation, `_retracted` flag) suggest a subtle multi-agent sync contract worth reading alongside `reasons/import_agent.py` and `tests/test_sync_agent.py`.

# Multi-agent sync contract: `sync-agent`, outlist preservation, and `_retracted`

The three changelog entries are not three separate fixes — they are successive refinements of one invariant: **a belief imported from an agent must (a) be independently retractable, (b) reconnect when its remote source flips back to IN, and (c) never resurrect on its own during propagation**. Each version patched a different failure mode of that invariant.

---

## 1. The three versions, layered

| Version | Fix | Why it's a contract issue |
|---|---|---|
| **0.14.0** | JSON import validates outlist references (`CHANGELOG.md:52`); `supersede` via outlist (`CHANGELOG.md:101`) | Dangling outlist entries point at nodes that don't exist in the imported set; per-belief gating must survive `_normalize_json`/`_normalize_markdown` |
| **0.16.0** | Agent premise moved from antecedent → outlist (`#16`, `CHANGELOG.md:33`); `_retracted` set even when node already OUT (`CHANGELOG.md:34`); internal keys filtered from JSON export (`CHANGELOG.md:35`) | Antecedent `agent:active` was an always-true fallback defeating per-belief retraction; `OUT`-in-source beliefs were resurrecting on recompute; `_retracted` leaked into export payloads |
| **0.17.0** | `sync-agent` (remote-wins reconciliation) (`CHANGELOG.md:28`) | Sync must preserve every one of the above invariants while **also** allowing remote IN to override a prior retraction |

So `sync-agent` (0.17.0) is the last piece: it composes the earlier two fixes into a bidirectional contract.

---

## 2. The agent namespace contract

`_ensure_agent_nodes` (`reasons/import_agent.py` around lines 39–69) creates two infra nodes per agent:

- `agent:active` — a premise (`reasons/import_agent.py:50-56`) representing *"this agent is trusted"*.
- `agent:inactive` — a relay whose only justification is `SL(antecedents=[], outlist=[active_id])` (`reasons/import_agent.py:60-62`). This means inactive is IN **iff** active is OUT.

Imported beliefs get `inactive` in their **outlist**, never `active` in their **antecedents**:

```python
# reasons/import_agent.py:222-227
antecedents = [f"{prefix}{a}" for a in rj["antecedents"]]
outlist = [inactive_id] + [f"{prefix}{o}" for o in rj["outlist"]]
```

This is the crux of the 0.16.0 fix (`#16`). With `active` in antecedents, the SL condition *"antecedents IN and outlist OUT"* was satisfied by the agent kill-switch alone — retracting a single belief locally would be undone on the next `_propagate()` because the justification still evaluated true. Moving `active` to the **relay** (`inactive`) preserves the cascade behavior:

```
retract agent:active
  → agent:inactive becomes IN (SL with outlist=[active])
    → every belief whose outlist contains inactive goes OUT
```

…but removes the always-true fallback that defeated per-belief retraction.

The unit test `test_import_agent_retract_premise_cascades` and `test_import_agent_remaps_dependencies` (`tests/test_import_agent.py`) assert exactly this shape: `"test-agent:active" not in j["antecedents"]` and `"test-agent:inactive" in j["outlist"]`.

---

## 3. Why `_retracted` is mandatory (0.16.0's second fix)

Consider an imported belief that is *already OUT in the source snapshot* but still has an SL justification whose antecedent/outlist state happens to be valid locally (e.g. its only outlist entry is `inactive`, which is OUT). Without `_retracted`:

1. `add_node` computes the justification → truth_value = IN
2. A subsequent `recompute_all()` or `_propagate()` will *also* compute IN
3. The belief silently resurrects

The `_retracted` metadata key is the durable lock:

- `reasons/network.py:915` — `_propagate` skips any node with `_retracted` even when its justifications evaluate IN.
- `reasons/network.py:946` — dependents treat a `_retracted` node as OUT.
- `reasons/network.py:194` — `assert_node` clears `_retracted` (this is the *only* path that should resurrect it).

Import path sets it correctly in two cases (`reasons/import_agent.py:308-313`):

```python
if claim["is_out"] and not claim["raw_justifications"]:
    retract_after.append(node_id)         # bare premise → normal retract
elif claim["is_out"]:
    network.nodes[node_id].metadata["_retracted"] = True   # OUT-with-justif → lock
    network.nodes[node_id].truth_value = "OUT"
```

That `elif` is the 0.16.0 line 34 fix — *"`_retracted` flag now set even when node is already OUT"* (`CHANGELOG.md:34`). Test `test_import_agent_preserves_out_status` and `test_retracted_belief_survives_propagate` (`tests/test_import_agent.py`) exercise this: they call `net.recompute_all()` and assert the retracted belief stays OUT.

Line 35 also matters here — without *"Internal metadata keys filtered from JSON export"* (`CHANGELOG.md:35`), a re-imported `_retracted` would confuse the sync's changed-detection logic.

---

## 4. The sync contract (0.17.0): three-way branching in `_sync_claims`

`_sync_claims` (`reasons/import_agent.py:333+`) is the central reconciliation path. For each remote claim, the branch on `is_out` decides how the local node must be mutated so the invariants above hold *and* remote wins.

### 4a. Remote says IN — clear `_retracted`, re-assert

```python
# reasons/import_agent.py ~421-435
new_justs = _build_justifications(claim, prefix, inactive_id, agent_name)
if not _justifications_match(node.justifications, new_justs):
    _update_node_justifications(network, node_id, new_justs)
    changed = True

if node.metadata.get("_retracted"):
    node.metadata.pop("_retracted", None)
    changed = True

if node.truth_value == "OUT":
    assert_after.append(node_id)      # deferred, see 4d
    changed = True
```

`_justifications_match` (`reasons/import_agent.py:76`) compares type, antecedents, **outlist**, and label — so a remote edit that removes or adds a `unless` clause is detected as a change, not silently swallowed. Rebuilding always prefixes and re-injects `inactive_id` (line 223), so a remote author cannot accidentally drop the agent kill-switch.

### 4b. Remote says OUT *with* justifications — lock, don't retract

```python
# reasons/import_agent.py ~399-419
new_justs = _build_justifications(claim, prefix, inactive_id, agent_name)
if not _justifications_match(node.justifications, new_justs):
    _update_node_justifications(network, node_id, new_justs)
    changed = True
if not node.metadata.get("_retracted"):
    node.metadata["_retracted"] = True
    changed = True
if node.truth_value != "OUT":
    node.truth_value = "OUT"
    changed = True
```

The comment at `reasons/import_agent.py:402-404` states the contract explicitly: **justifications are preserved so the node can resurrect when the remote flips to IN; `_retracted` keeps it OUT until then.** If this branch had called `network.retract()`, `test_sync_out_to_in` (`tests/test_sync_agent.py` around line 163) would fail — after resurrection there would be no SL left to evaluate.

### 4c. Remote says OUT with no justifications — normal retract

```python
# reasons/import_agent.py ~432-436 (existing node) and ~458-462 (new node)
if is_out and not claim["raw_justifications"]:
    ...
    retract_after.append(node_id)
```

For bare OUT premises the retract_after loop at the bottom (`reasons/import_agent.py:490-499`) either calls `network.retract` (if currently IN) or just sets `_retracted = True`. The `elif` guard is what makes `test_resync_removed_no_double_count` (`tests/test_sync_agent.py`) work — a second sync finds the node already OUT *and* already `_retracted`, so `beliefs_retracted` doesn't get double-counted.

### 4d. Remote-removed beliefs and deferred re-assertion

Two operations are deliberately **deferred until after** `_fixup_dependents` (`reasons/import_agent.py:26-31`, which calls `network._rebuild_dependents()`):

```python
# reasons/import_agent.py ~483-488
for node_id in assert_after:
    node = network.nodes[node_id]
    node.metadata.pop("_retracted", None)
    if node.truth_value == "OUT":
        network.assert_node(node_id)

propagated = len(network.recompute_all())
```

Why: `assert_node` triggers propagation *immediately*. If a believer is re-asserted while outlist dependent registrations are stale (because `inactive_id` or a remote `unless` target was only just added), the assertion may not see the true gating. `_fixup_dependents` first, then assert, then recompute. This is the exact regression pinned by `TestSyncAgentRevocation.test_synced_beliefs_still_cascade_on_agent_revocation` (`tests/test_sync_agent.py` around line 443), whose docstring cites *"assert_node during sync must not detach beliefs from their justifications."*

Removed-from-remote beliefs are handled by the same lock discipline (`reasons/import_agent.py:471-479`):

```python
removed_ids = local_agent_ids - remote_ids
for node_id in sorted(removed_ids):
    node = network.nodes[node_id]
    if node.truth_value == "IN":
        network.retract(node_id)
        beliefs_removed += 1
    elif not node.metadata.get("_retracted"):
        node.metadata["_retracted"] = True
        beliefs_removed += 1
```

Counting only fires when the state *actually changes* — the idempotency tests (`TestSyncIdempotency` and `TestSyncCountingAccuracy` in `tests/test_sync_agent.py`) rely on this.

---

## 5. The contract, restated

Put together, the invariants a sync must preserve are:

1. **Prefix integrity** — every antecedent/outlist reference is `prefix`-remapped (`_build_justifications`, `reasons/import_agent.py:222-227`).
2. **Kill-switch survives** — `inactive_id` is always re-injected into the outlist, never as an antecedent (`reasons/import_agent.py:223`; asserted by `test_synced_beliefs_still_cascade_on_agent_revocation`).
3. **Justifications preserved on OUT-to-IN transitions** — so remote IN can resurrect (`reasons/import_agent.py:399-419`).
4. **`_retracted` is the sole resurrection barrier** — set on truth_value OUT with justifications, cleared only by `assert_node` (`reasons/network.py:194`) or the sync's assert_after loop (`reasons/import_agent.py:485`).
5. **Dependent registration precedes assertion** — `_fixup_dependents` must run before any `assert_node` triggered by sync (`reasons/import_agent.py:482-488`).
6. **Dangling outlist refs are dropped, not shipped** — `_normalize_markdown` (`reasons/import_agent.py:114`) and `_normalize_json` (`reasons/import_agent.py:149`) filter to `claim_ids` / `node_ids` — this is the 0.14.0 fix.
7. **`_retracted` never round-trips through JSON export** — so re-imports don't carry stale locks (0.16.0, `CHANGELOG.md:35`).

Each of the three versions patched a violation of one of these. `sync-agent` in 0.17.0 is where all six interact, and `tests/test_sync_agent.py` is effectively a spec of the points where they could break each other.

---

## Topics to Explore

- [function] `reasons/import_agent.py:_sync_claims` — The reconciliation loop; each branch (`is_out and no justs`, `is_out with justs`, `is_in`) is a distinct invariant-preserving transition.
- [function] `reasons/network.py:_propagate` — Shows the two `_retracted` checks that make the flag load-bearing (lines 915, 946); `assert_node` is the only path that clears it (line 194).
- [file] `tests/test_sync_agent.py` — Especially `TestSyncAgentRevocation`, `TestSyncTruthValueChanges`, and `TestSyncIdempotency`; these encode the sync contract more precisely than the docstring.
- [general] `agent-kill-switch-contract` — Trace `active` → `inactive` (SL, outlist=[active]) → every imported belief (outlist=[inactive]) end-to-end; verify no belief uses `active` as an antecedent.
- [diff] 0.14.0..0.17.0 on `reasons/import_agent.py` — The outlist filtering at 114/149 predates sync-agent; watching that filter interact with the sync's justification rebuild is the most fragile part of the contract.

## Beliefs

- `agent-beliefs-gate-on-inactive-outlist` — Imported beliefs from agent X always have `X:inactive` in outlist and never `X:active` in antecedents (`reasons/import_agent.py:222-227`).
- `retracting-agent-active-cascades-beliefs` — `agent:inactive` is `SL(antecedents=[], outlist=[active])` (`reasons/import_agent.py:62`), so retracting `agent:active` makes inactive IN and cascades all that agent's beliefs OUT.
- `_retracted-prevents-recompute-resurrection` — `_propagate` skips nodes with `_retracted` (`reasons/network.py:915`) and dependents treat them as OUT (`reasons/network.py:946`); only `assert_node` clears it (`reasons/network.py:194`).
- `sync-in-clears-retracted-and-defers-assert` — In `_sync_claims`, remote IN pops `_retracted` (`reasons/import_agent.py:425-426`), queues the node in `assert_after`, and only re-asserts after `_fixup_dependents` (`reasons/import_agent.py:485`).
- `sync-out-preserves-justifications` — Remote OUT with justifications rebuilds them in place and sets `_retracted`/`OUT` instead of calling `retract()` (`reasons/import_agent.py:399-419`), enabling remote-driven resurrection.
- `json-import-filters-dangling-outlist` — `_normalize_markdown`/`_normalize_json` drop outlist entries absent from the imported set (`reasons/import_agent.py:114`, `:149`) — the 0.14.0 fix.
