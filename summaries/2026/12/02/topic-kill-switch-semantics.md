---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: How `active` / `inactive` gate every claim via outlists; the central trick of the entire agent-import/sync design.

# How `active` / `inactive` Gate Every Claim

The whole multi‑agent import design collapses to a **two‑node inverted relay** (`active` / `inactive`) plus a **mass outlist injection**. Every imported belief is only IN when its own justifications hold *and* the agent's relay is flipped the right way.

## 1. The relay: `inactive = NOT active`

`_ensure_agent_nodes` in `reasons/import_agent.py` (see `_ensure_agent_nodes` around lines 40–70, with the key line at **`import_agent.py:62`**) creates two nodes per agent:

```python
active_id   = f"{agent_name}:active"    # plain premise → defaults IN
inactive_id = f"{agent_name}:inactive"  # SL(antecedents=[], outlist=[active])
```

The `inactive` node is a Doyle “unless” justification:

```python
Justification(type="SL", antecedents=[], outlist=[active_id])
```

Because an SL justification is satisfied when **all antecedents are IN and all outlist nodes are OUT** (see `reasons/__init__.py:12`), `inactive` is literally the *logical negation* of `active`:

| `active` | `inactive` | Meaning                      |
|----------|------------|------------------------------|
| IN       | OUT        | agent is on, gate is open    |
| OUT      | IN         | agent is off, gate is closed |

That inversion is the whole trick — it turns a *positive* premise flip into a *negative* “kill” signal.

## 2. Gate injection: `inactive` goes into every claim's outlist

`_build_justifications` (`reasons/import_agent.py:215–235`) rebuilds every imported justification and **prepends** `inactive_id` to its outlist:

```python
outlist = [inactive_id] + [f"{prefix}{o}" for o in rj["outlist"]]   # line 223
```

And if a claim arrives with *no* justifications (a raw premise), it still gets a synthesized one — `import_agent.py:230–233`:

```python
justs = [Justification(
    type="SL", antecedents=[], outlist=[inactive_id],
    label=f"imported from agent: {agent_name}",
)]
```

So **every** imported claim, from premise to dependent, is evaluated as:

> `IN` iff (all its own antecedents are IN) **and** (all its own `unless` nodes are OUT) **and** (`agent:inactive` is OUT).

Because `inactive` is OUT only while `active` is IN, the master switch controls the entire namespace with a single flip:

- **`agent:active` retracted** → relay `agent:inactive` flips IN → every imported claim now has a violated outlist → all cascade OUT. Demonstrated by `tests/test_import_agent.py::test_import_agent_retract_premise_actually_cascades` (`len(result["changed"]) == 4` = `active` + 3 beliefs) and `::test_import_agent_retract_premise_cascades`.
- **`agent:active` re‑asserted** → `inactive` goes OUT → claims whose own justifications still match come back IN. `::test_import_agent_restore_premise_cascades` proves this.

The outlist-driven cascade is the same machinery the base engine already uses for ordinary `unless` reasoning: `tests/test_outlist.py::TestOutlistCascading::test_outlist_cascade_through_chain` shows that flipping an outlist node propagates downward through dependents, which is exactly what happens when the relay flips.

After the justifications are rewritten, `_import_claims` calls `_fixup_dependents` (import_agent.py:30–36, invoked at the end of import/sync), which calls `network._rebuild_dependents()`. That’s essential because the `inactive` nodes are added *after* the claims referencing them, so the reverse-dependency index has to be rebuilt for the cascade to work.

## 3. Why outlist, not antecedent — the `#16` bug

This is the subtle part and is spelled out in the module docstring (`reasons/import_agent.py:7–12`):

> “The `agent:active` premise is **NOT** placed in antecedents (which would provide an always-valid fallback defeating per-belief retraction). Instead, `agent:inactive` is placed in the **outlist** of each imported belief.”

If `active` were in the antecedents of every claim, the justification `SL(antecedents=[active, ...], outlist=[...])` would be permanently satisfiable while the agent is on — so retracting an individual claim would not stick through `recompute_all()`; the belief would be resurrected from the “active is IN” reason. The `_retracted` metadata marker (`reasons/import_agent.py` around lines 269 / 300+ in the sync path, with the comment “`_retracted` is set so both `_propagate()` and `recompute_all()` skip the node”) is precisely what preserves a locally retracted belief — but only makes sense because `active` no longer sits in the antecedent list serving as a fallback.

The regression test is `tests/test_import_agent.py::test_retracted_belief_survives_propagate` (with the docstring “This is the core bug from issue #16 — active premise as antecedent provided an always-valid fallback that defeated per-belief retraction”). Both the markdown and JSON variants (`::test_retracted_json_belief_survives_propagate`) run `net.recompute_all()` after local retraction and assert the node stays OUT.

So the design has to satisfy **two** properties simultaneously:

1. **Agent-wide kill switch** — one retract `X:active` must cascade all `X:*` claims OUT.
2. **Per-belief retraction** — retracting a single `X:some-claim` must not be overridden by the agent still being “active”.

Outlist is the only mechanism that gets both: the agent switch lives in the outlist of every claim (so its IN flipped the other way gates them all), but the switch is *not* an antecedent of any claim (so removing a claim doesn’t ride on a still-true `active`).

## 4. Multi‑agent isolation

The prefix `f"{agent_name}:"` is applied both to the claim IDs and to the injected `inactive_id` (it already carries the namespace from `_ensure_agent_nodes`). Each agent therefore gets its own `active` / `inactive` pair, and the outlist edges never cross namespaces. `tests/test_import_agent.py::test_import_multiple_agents` verifies that retracting `agent-a:active` leaves `agent-b:*` untouched.

## 5. Sync keeps the gate attached

`_sync_claims` (`reasons/import_agent.py`, the update branch starting around line 300) *rebuilds* justifications on every touched node via `_build_justifications`, and `_update_node_justifications` (lines 78–81) calls `network._rebuild_dependents()` after any change. That guarantees the `inactive` outlist edge survives add/update/retract cycles. `tests/test_sync_agent.py::test_synced_beliefs_still_cascade_on_agent_revocation` is the explicit regression: after a sync, it asserts `test-agent:inactive` still appears in the outlist of each imported belief before retracting `active` and verifying the cascade.

Persistence is symmetrical: `reasons/storage.py:20–22` stores `outlist_json` alongside `antecedents_json`, and `load()` rehydrates it into `Justification.outlist`. `tests/test_outlist.py::TestOutlistPersistence::test_round_trip` confirms the cascade survives SQLite.

## 6. Truth-table summary

For a claim `X:c` with own antecedents `A`, own unless `U`, and agent relay `active`/`inactive = NOT active`:

| `active` | `inactive` | `A` all IN? | `U` all OUT? | `X:c` |
|----------|------------|-------------|--------------|-------|
| IN       | OUT        | yes         | yes          | **IN** |
| IN       | OUT        | no          | any          | OUT   |
| IN       | OUT        | any         | no           | OUT   |
| OUT      | IN         | any         | any          | **OUT** (violated outlist) |

The last row is the “central trick”: retracting `active` alone forces the last row for *every* imported claim at once, because the injected outlist node `inactive` is now IN.

## Topics to Explore

- [file] `reasons/network.py` — The truth-table above assumes `recompute_all`, `_propagate`, and `retract` semantics; you need to read those to see exactly how `_retracted` metadata interacts with outlist violations.
- [function] `reasons/import_agent.py:_build_justifications` — Where all gating actually happens; worth tracing alongside `_normalize_markdown`/`_normalize_json` to see what survives the format hop.
- [general] `issue-16-regression` — The `test_retracted_belief_survives_propagate` pair is the concrete bug that motivated the outlist switch; reconstructing the pre-fix bug helps internalize the invariant.
- [file] `reasons/storage.py` — Confirms `outlist_json` round-trips through SQLite; check the `load()` reconstruction of `Justification` objects for edge cases on older DBs.
- [function] `reasons/network.py:_rebuild_dependents` — Called from `_fixup_dependents` and `_update_node_justifications`; without it, adding outlist nodes after their referrers would silently break the cascade.

## Beliefs

- `active-not-an-antecedent-enables-per-belief-retraction` — Because `agent:active` is never in an imported claim's antecedents, `recompute_all()` after a local retraction cannot re-derive the claim from an “active is IN” fallback.
- `inactive-node-is-negation-of-active` — `_ensure_agent_nodes` creates `agent:inactive` with `Justification(type="SL", antecedents=[], outlist=[active_id])`, so its truth value is always the logical negation of `agent:active`.
- `every-imported-claim-has-inactive-in-outlist` — `_build_justifications` prepends `inactive_id` to the outlist of every claim, and synthesizes `Justification(SL, [], [inactive_id])` for bare premises.
- `retracting-active-cascades-all-imported-beliefs` — Retracting `agent:active` flips `inactive` to IN, violating every injected outlist and forcing all `/^agent:/` claims OUT.
- `sync-rebuilds-justifications-to-preserve-gate` — `_sync_claims` re-invokes `_build_justifications` for updated nodes and calls `_rebuild_dependents`, so the `inactive` outlist edge persists across sync.
