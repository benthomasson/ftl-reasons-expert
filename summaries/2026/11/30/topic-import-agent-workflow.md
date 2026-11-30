---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Where the `agent-name:belief-id` and `:active` conventions originate (likely in an importer module or CLI subcommand).

# Where `agent-name:belief-id` and `:active` Originate

## Primary origin: `reasons/import_agent.py`

The convention is **defined and produced by the `import_agent` module**, not by the generic `import_beliefs` layer. `import_beliefs.py` parses raw beliefs.md files (see `parse_beliefs` around line 82) and imports them **without any namespacing** — the sample in `tests/test_import_beliefs.py` asserts nodes like `premise-a` land directly in the network. The `agent-name:belief-id` and `agent-name:active` shapes are only introduced when `import_agent` wraps that data for multi-agent coexistence.

Four specific pieces of `import_agent.py` establish the convention:

1. **Module docstring (lines 1–17)** declares it as a design contract:
   > "Creates namespaced nodes (`agent:belief-id`) so beliefs from multiple agents can coexist without collision. Each agent gets a premise node (`agent:active`) and a relay node (`agent:inactive`) that provides a kill switch…"

2. **`_ensure_agent_nodes(network, agent_name, source_path)` (around lines 41–62)** is where the actual IDs are minted:
   - `active_id = f"{agent_name}:active"` — **line 45**
   - `inactive_id = f"{agent_name}:inactive"`
   The `:active` node is created as a **premise** (`metadata={"agent": agent_name, "role": "agent_premise"}`), while `:inactive` is created with a `Justification(type="SL", antecedents=[], outlist=[active_id])` so that retracting `agent:active` pushes `agent:inactive` IN and cascades.

3. **`_build_justifications(claim, prefix, inactive_id, agent_name)`** is where each belief is prefixed to `agent-name:belief-id`:
   - `antecedents = [f"{prefix}{a}" for a in rj["antecedents"]]`
   - `outlist = [inactive_id] + [f"{prefix}{o}" for o in rj["outlist"]]`
   The `prefix` value (constructed elsewhere in the same module as `f"{agent_name}:"`) is what makes the namespaced belief IDs. This is also why the test asserts `prefix == "test-agent:"` and `active_node == "test-agent:active"` (`tests/test_import_agent.py`, `test_import_agent_basic`).

4. **Line 533** reiterates the contract in a later function docstring: *"A premise node 'agent_name:active' is created along with a relay node…"*

The design comment at lines 4–9 also explains the *why*: the `agent:active` premise is **not** placed in antecedents (that would be an always-valid fallback defeating per-belief retraction); instead `agent:inactive` is added to the outlist of every imported belief.

## Generalized to arbitrary namespaces in `reasons/pg.py` and `reasons/api.py`

The same `X:active` shape reappears as a **namespace** primitive after the agent-specific importer was generalized:

- **`reasons/pg.py`**
  - Line 227: `node_id = f"{namespace}:{node_id}"` (prefixed node creation)
  - Lines 241–248: `active_id = f"{namespace}:active"` and prefixing of antecedents/outlist with `if ":" not in a`
  - Function around **line 2170** (`"Ensure a namespace premise node exists (namespace:active)"`), with `active_id = f"{namespace}:active"` at **line 2172**
  - Discovery path at **line 2206**: `"WHERE domain_id = %s AND id LIKE '%%:active' "` — the `:active` suffix is used as a namespace detection marker
  - **Lines 2541, 2671**: agent-flavoured re-use of `f"{agent_name}:active"`

- **`reasons/api.py`**
  - Line 112: `return f"{namespace}:{node_id}"`
  - Lines 218–229: `_ensure_namespace_premise`-style helper with `active_id = f"{namespace}:active"`
  - Lines 246–257: namespace detection logic — `if nid.endswith(":active") and node.metadata.get("role") == "agent_premise": ns = nid[:-len(":active")]`
  - Lines 305, 337–357: `namespace` parameter docs and `add_node` / `add_justification` support, which auto-creates `ns:active` and adds it as an antecedent when namespacing is requested

## Consumers of the convention

- **`reasons/derive.py` lines 143–151** - the evaluator's docstring/documentation explicitly describes imported agent nodes as `agent-name:belief-id` and skips premise-side suffixes: `if nid.endswith(":active"): continue`.
- **`reasons/cli.py` line 3230** - the `--namespace` arg help string literally says *"auto-creates ns:active premise"*, exposing the generalized form in the CLI.
- The module docstring's own Usage block references `reasons import-agent …` and `reasons sync-agent …`, which are the CLI subcommands that route into `import_agent`.

## What is *not* shown (missing)

- The exact **CLI subcommand registration** for `import-agent` / `sync-agent` (the search `search_cli_import_active_logic` returned zero matches, so wiring in `cli.py` isn't visible in the observations). The module docstring proves the subcommands exist; the concrete `add_parser("import-agent")` line isn't captured.
- The exact call site inside `import_agent.py` that builds `prefix = f"{agent_name}:"` before calling `_build_justifications` — we see the consumer but not the constructor (it's past the 250-line cutoff).
- Whether `reasons/import_agent.py::import_agent` or `api.import_agent` is the inner function — the tests call `api.import_agent`, implying `api.py` wraps a pg-layer implementation. The api.py line 2010 docstring references `agent_name:active` retraction, but the exact wrapper chain isn't shown.

## Summary

| Concept | Origin | Function |
|---|---|---|
| `agent-name:active` premise | `reasons/import_agent.py` line 45 | `_ensure_agent_nodes` |
| `agent-name:inactive` kill switch | `reasons/import_agent.py` (same function) | `_ensure_agent_nodes` |
| `agent-name:belief-id` partitioning | `reasons/import_agent.py` (`prefix` arg) | `_build_justifications` |
| Generic `namespace:active` form | `reasons/pg.py` line 2172 / `reasons/api.py` line 229 | `ensure_namespace_premise`-style helper |
| `:active` suffix as detection marker | `reasons/api.py` line 256, `reasons/pg.py` line 2206 | namespace discovery |

The agent-specific convention was **first introduced in `import_agent.py`** and later **generalized into a `namespace` primitive** in `pg.py`/`api.py`.

## Topics to Explore

- [function] `reasons/import_agent.py:_ensure_agent_nodes` — The exact function that mints `agent:active` / `agent:inactive` and tags the premise with `role="agent_premise"`
- [function] `reasons/import_agent.py:_build_justifications` — Shows how `prefix` (`"{agent_name}:"`) transforms belief antecedents and injects `inactive_id` into the outlist
- [file] `reasons/import_agent.py` — The remaining ~350 lines (past the 250-line cutoff) contain the `import_agent` / `sync_agent` orchestration and the `prefix` construction site
- [function] `reasons/api.py:_ensure_namespace_premise` — The generalized `namespace:active` premise creation used by `add_node`/`add_justification`
- [general] `import-agent-cli-wiring` — How `reasons import-agent` and `reasons sync-agent` subcommands in `cli.py` route into `import_agent`; the search for this wiring returned no matches, so it must be inspected directly

## Beliefs

- `import-agent-module-defines-agent-active-convention` — The `agent-name:active` and `agent-name:belief-id` conventions are introduced by `reasons/import_agent.py`, not by `reasons/import_beliefs.py`.
- `agent-active-node-is-a-premise` — `agent:active` nodes are created as premises with `metadata.role == "agent_premise"` and no justifications.
- `agent-inactive-node-is-a-kill-switch` — `agent:inactive` is an SL-justified relay whose only outlist entry is `agent:active`, so retracting `agent:active` cascades through every imported belief.
- `agent-active-is-not-an-antecedent` — Per the module docstring (lines 4–9), `agent:active` is deliberately omitted from antecedents to preserve per-belief retraction; the kill switch lives only in the outlist.
- `namespace-active-generalizes-agent-active` — The `ns:active` prefixing in `reasons/pg.py` (line 2172) and `reasons/api.py` (line 229) is the generalized form of the agent-specific `agent:active` premise.
