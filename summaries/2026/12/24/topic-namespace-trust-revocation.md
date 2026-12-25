---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: How a caller can turn a namespace off (`retract_node(namespace:active)` or the `:inactive` switch in `import_agent`) and what cascade it triggers.

# Turning a Namespace Off: The Kill Switch

This is a truth-maintenance system: every node is `IN` or `OUT`, and an `SL` justification succeeds when all of its **antecedents** are `IN` and all of its **outlist** members are `OUT`. "Turning a namespace off" is not a special mode — it's an ordinary `retract_node("<ns>:active")` call, and the cascade is just dependency propagation through a gate node the importer wires in.

One clarification up front: `:inactive` is **not** a caller-facing flag on `import_agent`. It's an internal *relay node* that `import_agent` creates. The caller-facing switch is always retracting `namespace:active`; the relay is what makes that single retraction cascade.

## Two gate topologies

The codebase wires the gate two different ways, depending on how the node got into the namespace:

**1. Positive gating — `add_node(namespace=...)` (api.py)**
- `api.py:218–229` ensures a premise node `<ns>:active` exists (metadata role `agent_premise`; namespaces are detected by the `:active` suffix + role at `api.py:246–257`).
- When adding a node with `namespace=`, `api.py:337–357` prefixes the node id and either **adds `ns:active` as an antecedent** to the justification (`api.py:350`) or synthesizes an `SL` justification depending on `ns:active` (`api.py:357`).
- Retracting `ns:active` makes the antecedent `OUT` → every gated justification fails → the namespace collapses.

**2. Negative gating — `import_agent` (relay via outlist)**
`import_agent` deliberately does *not* put `agent:active` in antecedents (`import_agent.py:9`; `tests/test_import_agent.py::test_import_agent_remaps_dependencies` asserts `"test-agent:active" not in j["antecedents"]`). Instead, `_ensure_agent_nodes` (`import_agent.py:41–67`) creates two infra nodes per agent:
- `agent:active` — the premise (role `agent_premise`, line 45)
- `agent:inactive` — the relay (role `agent_inactive`, lines 46, 58–64), which is **IN exactly when `active` is OUT** (`import_agent.py:533–535`)

Then `_build_justifications` (`import_agent.py:218–232`) prepends `agent:inactive` to every imported justification's outlist (line 223), and gives bare observations a synthesized `SL(antecedents=[], outlist=[inactive_id])` (line 232). So *every* imported belief — including ones that were `OUT`/superseded in the source (`test_import_agent_supersession_preserved` confirms the gated justification survives) — carries `inactive` in its outlist. The Postgres backend mirrors this exactly (`pg.py:2589`, `pg.py:2598`).

## The cascade, step by step

```
retract_node("agent:active")
  → agent:active    IN → OUT   (premise retracted)
  → agent:inactive  OUT → IN   (relay inverts)
  → every justification with inactive in its outlist now violates its outlist
  → all agent:* beliefs go OUT, recursively through their dependents
```

Concrete numbers from `tests/test_import_agent.py`:
- `test_import_agent_retract_premise_actually_cascades`: `retract_node("test-agent:active")` returns `result["changed"]` with **4 entries** — the premise itself plus `alpha-fact`, `beta-depends-alpha`, and `gamma-stale`. Note the relay's own `OUT → IN` transition is not in that list per the test comments — worth verifying in the implementation.
- `test_import_agent_retract_premise_cascades`: `api.what_if_retract(...)` (the dry-run) reports `total_affected == 3` — the beliefs, excluding the retracted node.
- `gamma-stale` (marked `STALE`, counted in `claims_retracted` at import) still participates in the cascade because it was "propagated IN after import since its justification is satisfied" — import-time retraction is not sticky across recomputes.

## Caller surfaces

`retract_node` is defined at `api.py:473` (`retract_node(node_id, reason="", db_path=DEFAULT_DB, ...)`). With `pg_conninfo`/`domain_id` it dispatches to Postgres via `_pg_dispatch(..., "retract_node", ...)` (`api.py:485` → `pg.py:357`); otherwise it operates on the SQLite db. Any of these flips the switch:

- **Python**: `api.retract_node("ns:active", reason="off", db_path=...)`
- **CLI**: `reasons/cli.py:141` — the `retract` subcommand passes `args.node_id` straight through; `--namespace` auto-creates the `ns:active` premise (`cli.py:3421`)
- **MCP**: `reasons/mcp_server.py:154` — remote/LLM clients can flip a namespace
- **Dry-run**: `api.what_if_retract("ns:active", ...)` previews the blast radius without mutating
- **Restore**: `api.assert_node("ns:active")` reverses the cascade — `test_import_agent_restore_premise_cascades` shows the beliefs returning in `result["changed"]`

## Scoping and isolation

Everything is namespaced per agent, so switches are independent: `test_import_multiple_agents` retracts `agent-a:active` and `agent-a:alpha-fact` goes `OUT` while `agent-b:alpha-fact` stays `IN`. The infra nodes cost two per agent (2 agents × (1 active + 1 inactive) + 6 beliefs = 10 nodes). `derive.py:150–151` skips `:active` nodes so the gate premises don't pollute derivation output.

## Asymmetry to keep in mind

`add_node(namespace=...)` gates **positively** (antecedent, `api.py:350`); `import_agent` gates **negatively** (outlist relay, `import_agent.py:223`). Same off-switch, different propagation edge — this matters when reading stored justifications. The `api.py:2010` docstring ("Retracting that premise cascades OUT all...") documents the behavior at the API layer.

## What the observations don't show

- The **body of `retract_node`** (`api.py:473+`): whether it deletes justifications or relies on recompute, and the full shape of its return dict beyond `changed`.
- The **justification attached to `agent:inactive`** inside `_ensure_agent_nodes` (lines ~59–63 aren't in the excerpts) — the literal that implements the inversion. Behavior is documented and tested, but the wiring line itself is missing.
- The full rationale sentence at `import_agent.py:9` ("...which would provide..." is truncated).
- The enclosing functions for internal `retract_node` calls at `api.py:4701`, `api.py:5255`, `api.py:6544`, and `cli.py:2816`/`cli.py:3015` — one of these might be a dedicated "deactivate namespace" convenience, but we can't tell from the excerpts.

---

## Topics to Explore

- [function] `reasons/api.py:retract_node` — Read the body (from line 473) to see how retraction propagates, whether it deletes justifications or triggers a recompute, and what keys the result dict carries besides `changed`.
- [function] `reasons/import_agent.py:_ensure_agent_nodes` — Find the exact justification wired onto `agent:inactive` (around lines 58–64) that implements the active↔inactive inversion.
- [function] `reasons/api.py:what_if_retract` — The dry-run cascade preview; clarifies which transitions count as "affected" vs "changed" and how simulation avoids mutation.
- [file] `reasons/pg.py` — The Postgres mirror of the namespace/import/kill-switch logic (lines 2172–2674), including `domain_id` multi-tenancy for the dispatch at `api.py:485`.
- [general] `antecedent-vs-outlist-gating` — Compare the two gating conventions (`api.py:350` vs `import_agent.py:223`) and understand why `import_agent` moved to outlist gating while `add_node` kept antecedent gating.

## Beliefs

- `active-retraction-cascades-namespace-out` — Retracting `<ns>:active` flips every namespaced belief OUT; the import test asserts `len(result["changed"]) == 4` for the premise plus three imported beliefs.
- `inactive-relay-inverts-active` — `agent:inactive` is IN exactly when `agent:active` is OUT, converting one retraction into an outlist violation on every imported belief.
- `import-agent-gates-via-outlist` — `import_agent` prepends `agent:inactive` to every imported justification's outlist (`import_agent.py:223`) and synthesizes `SL(antecedents=[], outlist=[inactive])` for bare premises (line 232), never placing `agent:active` in antecedents.
- `add-node-namespace-uses-antecedent-gating` — `add_node(namespace=...)` gates positively by adding `ns:active` as a justification antecedent (`api.py:350`), unlike `import_agent`'s negative relay gating.
- `kill-switch-is-namespaced` — Retracting one agent's `:active` premise leaves another agent's namespace untouched (`test_import_multiple_agents`), because gates and beliefs are prefixed per agent.
