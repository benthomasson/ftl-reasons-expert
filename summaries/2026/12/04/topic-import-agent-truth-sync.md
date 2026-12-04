---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: How `import_agent.py` translates remote `IN`/`OUT`/`STALE` signals into local `truth_value` and `_retracted`; the best worked example of the distinction.

## How `import_agent.py` maps remote `IN` / `OUT` / `STALE` into local `truth_value` and `_retracted`

`reasons/import_agent.py` first normalizes every remote belief into a common “claim” shape with two important fields:

- `is_out`: whether the remote says the belief is not currently trusted
- `raw_justifications`: the remote justification structure, if the source format preserves it

Only after that does `_import_claims` / `_sync_claims` decide whether to set local `truth_value = "OUT"` and whether to set the local metadata flag `_retracted`.

### 1. Normalization: remote status → `is_out`

**Markdown path — `_normalize_markdown` (`reasons/import_agent.py:90-123`)**

- `is_out = c["status"] in ("STALE", "OUT")` at line 100.
- If the belief is `IN`, it builds one `SL` justification from `Depends on` and `Unless` fields, filtered to the imported claim set (`lines 107-111`).
- If the belief is `OUT` or `STALE`, it deliberately sets `raw_justs = []` (`lines 105-106`). Markdown is treated as the “bare premise” format: it records that the belief is out, but does not preserve the original justification graph for an out belief.
- With `only_in=True`, OUT/STALE claims are filtered out before import (`lines 93-94`).

**JSON path — `_normalize_json` (`reasons/import_agent.py:125-158`)**

- `is_out = ndata.get("truth_value") == "OUT"` at line 135.
- JSON preserves justifications for OUT nodes too (`lines 138-145`).
- Note: JSON only checks for `"OUT"`, not `"STALE"`. A JSON node whose `truth_value` is `"STALE"` would not be treated as `is_out` by this code path. In practice JSON exports appear to use `IN`/`OUT`; markdown is where `STALE` is normalized.

### 2. Shared import: building local nodes and the agent kill switch

`_import_claims` (`reasons/import_agent.py:257-327`) is the main import path.

It calls `_ensure_agent_nodes` (`lines 37-64`) to create:

- `agent:active` — the premise “this agent’s beliefs are trusted”
- `agent:inactive` — a relay node that is `IN` when `agent:active` is `OUT`

Every imported belief gets `agent:inactive` added to its justification outlist. That happens in `_build_justifications` at line 217:

```python
outlist = [inactive_id] + [f"{prefix}{o}" for o in rj["outlist"]]
```

If there are no raw justifications, `_build_justifications` creates a default `SL` justification with empty antecedents and `outlist=[inactive_id]` (`lines 224-228`).

This is why retracting `agent:active` cascades every imported belief OUT: `agent:active` goes OUT, `agent:inactive` goes IN, and every belief has `agent:inactive` in its outlist. The active premise is intentionally *not* put in antecedents, because that would provide an always-valid fallback and defeat per-belief retraction.

### 3. The critical branch: `is_out` with vs. without raw justifications

After adding the node, `_import_claims` does this (`lines 302-306`):

```python
if claim["is_out"] and not claim["raw_justifications"]:
    retract_after.append(node_id)
elif claim["is_out"]:
    network.nodes[node_id].metadata["_retracted"] = True
    network.nodes[node_id].truth_value = "OUT"
```

So there are two different “remote says OUT” translations:

| Remote signal | Normalized form | Local handling | Local `truth_value` | `_retracted` |
|---|---|---|---|---|
| Markdown `IN` / JSON `IN` | `is_out=False`, justifications preserved where possible | Add node, let `recompute_all()` decide | `IN` or `OUT` based on logic/outlists | Not set by the IN branch |
| Markdown `OUT` or `STALE` | `is_out=True`, `raw_justifications=[]` | Defer to `retract_after`; after recompute call `network.retract(node_id)` (`lines 313-315`) | `OUT` after retraction | Not explicitly set by this import branch |
| JSON `OUT` with no justifications | `is_out=True`, `raw_justifications=[]` | Same as markdown bare OUT: `retract_after` | `OUT` after retraction | Not explicitly set by this import branch |
| JSON `OUT` with justifications | `is_out=True`, `raw_justifications` non-empty | Set `_retracted=True` and `truth_value="OUT"` immediately before `recompute_all()` | `OUT` and protected from resurrection | Set |

`_retracted` is a metadata flag, not the truth value. It means “this node has been administratively retracted/locked OUT and must not be resurrected by propagation just because its justifications are now satisfied.” In `_sync_claims`, the code comment at `lines 394-398` explains this directly: `_retracted` is set so both `_propagate()` and `recompute_all()` skip the node; it stays OUT until the remote explicitly sends `IN`. The remote-`IN` branch clears `_retracted` (`lines 419-424`) and later re-asserts the node (`lines 477-481`).

### 4. Best worked example of the distinction

The clearest example is:

`tests/test_import_agent.py::test_out_with_satisfied_justifications_stays_out` (`lines 452-484`)

The JSON source contains:

```json
"fact-a": {
  "truth_value": "IN",
  "justifications": []
},
"derived-out": {
  "truth_value": "OUT",
  "justifications": [{
    "type": "SL",
    "antecedents": ["fact-a"],
    "label": "would be satisfied"
  }]
}
```

Importing this:

1. `_normalize_json` sees `derived-out` has `truth_value == "OUT"`, so `is_out=True` (`line 135`).
2. It preserves the raw justification with antecedent `fact-a` (`lines 138-145`).
3. `_build_justifications` prefixes it to `sat-agent:fact-a` and adds `sat-agent:inactive` to the outlist (`lines 212-222`).
4. `_import_claims` adds the node, then because `claim["is_out"]` is true and `raw_justifications` is non-empty, it takes the `elif` branch at `lines 304-306`:
   - sets `metadata["_retracted"] = True`
   - sets `truth_value = "OUT"`
5. `recompute_all()` runs at line 311. Without `_retracted`, `derived-out` would likely become `IN`, because its antecedent `fact-a` is `IN` and the only outlist entry is the inactive kill switch, which is OUT while the agent is active. But `_retracted` prevents recompute from flipping it. The test asserts it stays `OUT` (`lines 481-484`).

Contrast that with `tests/test_import_agent.py::test_import_agent_json` (`lines 260-312`), where `blocker-c` is JSON `OUT` with `"justifications": []`. In that case `_normalize_json` gives `is_out=True` and `raw_justifications=[]`, so `_import_claims` appends it to `retract_after` (`lines 302-303`) and later calls `network.retract(blocker-c)` (`lines 313-315`). That node is simply retracted as a bare premise. Because it is `OUT`, `derived-b`’s outlist containing `blocker-c` is satisfied, so `derived-b` is `IN` (`lines 299-306` in the test).

So the distinction is:

- **Remote OUT with justifications**: preserve the logical structure, but lock the node OUT with `_retracted`. It is a retracted node that still knows how it *would* be justified, and it can be resurrected when the remote later says `IN`.
- **Remote OUT/STALE without justifications** (all markdown OUT/STALE, and JSON OUT with empty justifications): treat it as a bare retracted premise. The original “why it was out” structure is not preserved; the node is retracted after propagation.

## Topics to Explore

- [file] `reasons/network.py` — Needed to see exactly how `recompute_all()`, `retract()`, `assert_node()`, and `_retracted` interact during propagation.
- [function] `reasons/import_agent.py:_sync_claims` — Shows the remote-wins update path, including clearing `_retracted` when the remote flips a belief back to `IN`.
- [file] `tests/test_import_agent.py` — Contains the regression tests that define expected OUT/STALE/JSON/markdown behavior, especially `test_out_with_satisfied_justifications_stays_out`.
- [function] `reasons/import_beliefs.py:parse_beliefs` — Explains how markdown `[IN]`, `[OUT]`, `[STALE]`, `Depends on`, and `Unless` become parser output.
- [general] `STALE-in-JSON` — Worth checking whether JSON exports ever emit `"STALE"`; `_normalize_json` currently only treats `"OUT"` as out.

## Beliefs

- `_retracted-is-metadata-lock` — `_retracted` is a metadata flag that prevents `recompute_all()`/propagation from resurrecting an administratively OUT node until a remote sync sends `IN`.
- `markdown-out-strips-justifications` — `_normalize_markdown` maps both `OUT` and `STALE` to `is_out=True` and drops raw justifications, so markdown cannot preserve why a belief was OUT.
- `json-out-preserves-justifications` — `_normalize_json` maps only `truth_value == "OUT"` to `is_out=True` and preserves raw justifications for those nodes.
- `out-with-justifications-sets-retracted-before-recompute` — `_import_claims` sets `_retracted=True` and `truth_value="OUT"` immediately for an OUT claim with raw justifications, before `recompute_all()`, to prevent resurrection.
- `active-premise-is-not-an-antecedent` — Imported beliefs use `agent:inactive` in their outlist rather than `agent:active` in antecedents, so retracting `agent:active` cascades OUT without providing an always-valid fallback.
