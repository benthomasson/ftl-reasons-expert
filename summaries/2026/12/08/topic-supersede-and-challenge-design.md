---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: How outlist is reused for both supersession and challenge; worth checking whether they share a node shape

## Explanation

`outlist` is not a special node type. It is a field on a justification:

- `reasons/__init__.py:21` defines `outlist: list[str] = field(default_factory=list)  # must be OUT`.
- Semantics: an SL justification is valid only when all antecedents are `IN` and all IDs in `outlist` are `OUT`. This is the non-monotonic gate described in `reasons/__init__.py:12-21` and exercised in `tests/test_outlist.py`.

So the shared abstraction is **“a justification with a list of node IDs that must be OUT”**, not “a node with a particular shape.”

### Supersession path

`Network.supersede` is at `reasons/network.py:429`.

- Its docstring says: `"Mark old_id as superseded by new_id using the outlist mechanism."` (`reasons/network.py:430`).
- It records replacement metadata on the old node: `target_node.metadata["superseded_by"] = new_id` (`reasons/network.py:477`).
- It records the inverse relation on the replacement node via `metadata["supersedes"]` (`reasons/network.py:489-490`).
- It also appears to walk supersession ancestors around `reasons/network.py:456`.

The key point: supersession reuses the same negative-gate idea — make the old belief depend on the replacement being `OUT` — but it operates on existing node IDs passed as `old_id` / `new_id`.

### Challenge path

`Network.challenge` is at `reasons/network.py:539`.

It explicitly creates a new node:

- `challenge_node = Node(...)` with `metadata={"challenge_target": target_id}` (`reasons/network.py:570-574`).
- The challenge node is a premise, so it is `IN` by default (`reasons/network.py:569-576`).
- It appends the challenge ID to the target’s existing justification outlists: `j.outlist.append(challenge_id)` (`reasons/network.py:578-582`).
- If needed, it creates a fallback SL justification with `outlist=[challenge_id]` (`reasons/network.py:586-588`).
- It registers dependency: `challenge_node.dependents.add(target_id)` (`reasons/network.py:591-592`).
- It tracks challenges on the target: `target.metadata["challenges"]` (`reasons/network.py:594-596`).

So challenge is a concrete “create a premise node, then gate the target with that node in `outlist`” operation.

### Do they share a node shape?

They share the **outlist shape**: `Justification.outlist` is a list of node IDs, and both features use that list as a negative dependency.

They do **not** share a special node shape:

| Feature | Node creation | Metadata shape |
|---|---|---|
| `challenge` | Creates a new premise node, usually `challenge-<target>` | Challenge node: `metadata["challenge_target"]`; target: `metadata["challenges"]` |
| `supersede` | Uses an existing replacement node identified by `new_id` | Target: `metadata["superseded_by"]`; replacement: `metadata["supersedes"]` |

The outlist entry itself only needs to be a node ID. That ID can be a challenge node, a superseding belief, an imported-agent activity marker (`reasons/import_agent.py:62`), etc. This is why `outlist` is reusable: it is a generic negative dependency list, not a feature-specific node schema.

### Caveat

The provided supersession excerpt omits `reasons/network.py:431-476` and `478-488`, so the exact mutation parity with challenge is not visible. In particular, check whether `supersede` appends to all existing justifications like challenge does, whether it creates a fallback SL justification, and whether it updates `dependents` for cascading. The visible code confirms the shared outlist mechanism and distinct metadata shapes, but not full side-effect parity.

## Topics to Explore

- [function] `reasons/network.py:supersede` — Inspect the omitted lines `431-476` and `478-488` to confirm exactly how supersession mutates outlists and dependents.
- [function] `reasons/network.py:challenge` — Compare challenge’s “append to all justifications + fallback SL justification” pattern with supersede’s implementation.
- [file] `reasons/__init__.py` — Read the `Justification` dataclass and outlist semantics that both features reuse.
- [file] `tests/test_outlist.py` — Confirms that outlist entries gate justification validity and that retracting an outlist node can restore dependents.
- [file] `reasons/import_agent.py` — Shows another reuse of outlist for agent inactivity/import gating, reinforcing that outlist is a generic negative dependency mechanism.

## Beliefs

- `outlist-is-a-list-of-node-ids-on-justification` — `Justification.outlist` is a `list[str]` of node IDs that must be `OUT` for the justification to validate (`reasons/__init__.py:21`).
- `outlist-gates-justification-validity` — A justification with an outlist is valid only when every outlist node is `OUT`; asserting an outlist node retracts the dependent (`tests/test_outlist.py`).
- `supersede-uses-existing-node-metadata` — `Network.supersede` takes an existing `new_id` and records `superseded_by` / `supersedes` metadata while using the outlist mechanism (`reasons/network.py:429-490`).
- `challenge-creates-premise-node` — `Network.challenge` creates a new premise node with metadata `challenge_target` and appends its ID to the target’s justification outlists (`reasons/network.py:569-588`).
- `challenge-and-supersede-use-distinct-metadata-keys` — Challenge uses `challenges` / `challenge_target`, while supersession uses `superseded_by` / `supersedes`; they share outlist entries but not a node metadata contract.
