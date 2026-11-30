---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: What the `:active` sentinel node represents semantically and whether any downstream code depends on its presence.

## What `:active` Represents Semantically

The `:active` node is a **namespace/agent premise sentinel**. It is not an ordinary belief; it marks whether a namespace or agent is active/trusted/enabled.

Supporting evidence:

- Node IDs are constructed as `f"{namespace}:active"` in `reasons/api.py:229` and `reasons/pg.py:2172`, and as `f"{agent_name}:active"` in `reasons/import_agent.py:45`, `reasons/pg.py:2541`, and `reasons/pg.py:2671`.
- The namespace creation helper explicitly says it ensures a premise node exists: `reasons/api.py:218` and `reasons/pg.py:2170`.
- Agent setup says each agent gets a premise node like `agent:active`: `reasons/import_agent.py:4` and `reasons/import_agent.py:41`.
- The node is used as a revocation/gating mechanism. `reasons/api.py:2010` says retracting `agent_name:active` cascades OUT all dependent beliefs. `reasons/import_agent.py:6` describes `agent:inactive` cascading OUT every belief.
- The code does not literally use the word “sentinel” in the observed matches, but functionally that is what this node is: a premise whose IN/OUT state controls a namespace or agent.

It is deliberately treated as special in derivation: `reasons/derive.py:150-151` skips node IDs ending in `:active`.

## Does Downstream Code Depend on Its Presence?

Yes, but with an important nuance: many APIs auto-create the active node, so callers usually do not need to pre-create it. However, once created, its presence and ID suffix are semantically load-bearing.

Key downstream dependencies:

1. **Namespace-scoped justifications depend on it**
   - `reasons/api.py:337-357` says namespace support prefixes node IDs and adds `ns:active` as an antecedent to the justification. If there is no explicit justification, it creates a support link depending on `ns:active`.
   - This means the active premise participates in truth maintenance: retracting it can cascade dependent beliefs OUT. This matches the retraction semantics documented at `reasons/api.py:2010`.

2. **Namespace discovery depends on the `:active` suffix**
   - `reasons/api.py:246-257` detects namespaces by looking for nodes ending in `:active` with metadata role `agent_premise`.
   - `reasons/pg.py:2206` queries for node IDs matching `LIKE '%%:active'`.
   - So namespace listing/detection is coupled to the naming convention and the presence of these premise nodes.

3. **API and CLI contracts expose `active_node`**
   - `reasons/api.py:224-239` returns `{"namespace": ..., "active_node": ..., "created": ...}`.
   - `reasons/import_agent.py:326` and `reasons/import_agent.py:506` return `active_node`.
   - `reasons/pg.py:2183`, `2198`, `2226`, `2653`, and `2972` also return `active_node`.
   - `reasons/cli.py:922-934` prints the created/existing premise and tells the user to revoke with `reasons retract {result['active_node']}`.
   - Tests assert the returned value, e.g. `tests/test_import_agent.py:59` and `tests/test_pg.py:1213`.

4. **Derivation explicitly skips `:active` nodes**
   - `reasons/derive.py:151` checks `if nid.endswith(":active")`.
   - This means the derivation logic depends on both the naming convention and the presence of these nodes in the graph/database.

One nuance: for agent imports, `reasons/import_agent.py:9` says the `agent:active` premise is **not** placed in antecedents. That differs from the namespace path at `reasons/api.py:350`, which explicitly adds `ns:active` as an antecedent. The full agent relay wiring is not visible in the observations, so the exact cascade mechanism for agent imports would need a closer read of `reasons/import_agent.py`.

## Topics to Explore

- [file] `reasons/api.py` — Lines 218-266 and 337-357 show namespace active-premise creation, namespace discovery, and antecedent wiring.
- [file] `reasons/import_agent.py` — Lines 4-45 and 533 document the agent `:active` / `:inactive` relay semantics and returned `active_node`.
- [file] `reasons/pg.py` — Lines 2170-2226 and 2541/2671 contain DB-backed active-node creation and namespace listing by the `:active` suffix.
- [file] `reasons/derive.py` — Lines 150-151 explain why active premise nodes are skipped during derivation.
- [general] `namespace-retraction-cascade` — Trace how retracting `ns:active` propagates OUT to namespace-scoped justifications and dependent beliefs.

## Beliefs

- `active-node-is-namespace-premise` — `<namespace>:active` nodes are created and returned as premise nodes by namespace and agent setup functions.
- `active-node-presence-gates-namespace-beliefs` — Namespace-scoped justifications add `<namespace>:active` as an antecedent, so retracting it cascades dependent beliefs OUT.
- `namespace-discovery-uses-active-suffix` — Namespace detection scans for node IDs ending in `:active` with metadata role `agent_premise` in `reasons/api.py:256-257`.
- `derive-skips-active-premise-nodes` — `reasons/derive.py:151` skips any node ID ending in `:active` during derivation.
- `active-node-retraction-revokes-agent-or-namespace` — The CLI instructs users to run `reasons retract {active_node}` to revoke all related beliefs (`reasons/cli.py:934`).
