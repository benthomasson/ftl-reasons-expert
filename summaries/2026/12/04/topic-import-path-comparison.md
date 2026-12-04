---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Compare `import_json`, `import_beliefs`, and `import_agent` to see how different importers treat idempotency, cycles, and namespacing differently.

# Comparing `import_json`, `import_beliefs`, and `import_agent`

## Quick overview

| Aspect | `import_json` | `import_beliefs` | `import_agent` |
|---|---|---|---|
| Entry points | `reasons/pg.py:2236`, `reasons/api.py:2176` | `reasons/pg.py:2391`, `reasons/api.py:1960`, `reasons/import_beliefs.py:import_into_network` | `reasons/pg.py:2532`, `reasons/api.py:1996`, `reasons/import_agent.py:522` + `:547` (JSON variant) |
| Source format | JSON export (round-trip) | `beliefs.md` / `nogoods.md` | `beliefs.md`, `nogoods.md`, or JSON |
| Namespacing | **None** — preserves original IDs | **None** — flat ID space | **`{agent_name}:` prefix** + `agent:active` / `agent:inactive` control nodes |
| Idempotency | Skip existing (from tests) | Skip existing (`if claim["id"] in network.nodes`) | Skip existing (`if node_id in network.nodes`) |
| Cycle handling | Not visible in observations (likely relies on justification ordering) | Bounded topo sort → append remaining on no progress | Same bounded topo sort in `_topo_sort_claims`, plus `_rebuild_dependents()` fix-up |
| OUT/STALE semantics | Round-trip preserves exact truth value | Retracts via `network.retract(id)` after add | Markdown OUT → retract (bare premise); JSON OUT → keep justifications + `_retracted=True` |

## Idempotency — all three are "skip if already present", but for different reasons

- **`import_beliefs`** (`reasons/import_beliefs.py:import_into_network`) does an explicit existence check inside the ordered loop:
  ```python
  if claim["id"] in network.nodes:
      skipped += 1
      continue
  ```
  Verified by `tests/test_import_beliefs.py::TestImportIntoNetwork::test_skip_duplicates`, which asserts `claims_imported == 0` and `claims_skipped == 5` on the second import.

- **`import_agent`** (`reasons/import_agent.py:_import_claims`) does the same, but against the **prefixed** node ID:
  ```python
  node_id = f"{prefix}{claim['id']}"
  if node_id in network.nodes:
      skipped += 1
      continue
  ```
  `tests/test_import_agent.py::test_import_agent_skip_duplicates` confirms `claims_imported == 0`, `claims_skipped == 3`, and crucially `created_premise is False` — the second import will not re-create `agent:active`.

- **`import_json`** — the source at `reasons/pg.py:2236` and the sqlite path in `reasons/api.py:2176` are **not shown**, only the API signature and the tests. However `tests/test_import_json.py::TestImportJson::test_skip_duplicates` shows the same "skip existing" semantics: re-importing into the same DB returns `nodes_imported == 0`. So the contract matches the other two, but the implementation detail (whether it uses `id in network.nodes`, a bulk SQL `INSERT OR IGNORE`, or a set-diff) can't be confirmed from the observations. **Flagged as insufficient.**

None of the three **update** on re-import — that's the job of the sibling `sync_agent` / `sync_agent_json` (`reasons/import_agent.py:sync_agent`) which measurably does an update path with `beliefs_updated`, `_retracted` clearing, and `_justifications_match` diffs. `import_*` is "insert-only", `sync_*` is "remote-wins".

## Cycles — both markdown importers tolerate them with a bounded topo sort

`import_beliefs` (in `import_into_network`) and `import_agent` (`_topo_sort_claims`, used by both `_import_claims` and `_sync_claims`) use nearly identical logic:

```python
max_passes = len(remaining) + 1
for _ in range(max_passes):
    ...
    if len(next_remaining) == len(remaining):
        ordered.extend(next_remaining)   # <-- no progress: just append
        break
    remaining = next_remaining
```

Behavioral consequences:

- **No exceptions on cycles.** On a cycle (or missing external dependency) neither importer raises. It simply stops making progress and appends the remaining claims in original order.
- **Truth values settle via recompute, not insertion order.** `import_beliefs` is commented: *"Add them anyway (they'll be computed as OUT if deps are missing)."* `import_agent._import_claims` follows up with `network.recompute_all()`.
- **Subtle asymmetry in justification ordering.** The topo sort is driven by the claim's justifications (antecedents in `_topo_sort_claims`) / `depends_on` (in `import_into_network`). Cycles here are inherently unsatisfiable — a mutually-recursive SL pair will still be added and will resolve to OUT.

`import_json` doesn't show a topo pass in the observations. Since it's a round-trip importer, ordering depends on insertion into `Network` and the final recompute rather than a pre-sort. **This is unverified from observations.**

## Namespacing — the key differentiator

### `import_beliefs` — flat
`reasons/import_beliefs.py` imports claims using `claim["id"]` directly. It has no prefix. Consequence: two belief registries with overlapping IDs collide; the second import skips those claims silently. It's intended to be the *one* registry you import, not a multiplexer.

### `import_json` — round-trip, no prefix
`tests/test_import_json.py::TestImportJson` treats it as a state-copy (node `a` stays `a`, justifications preserved verbatim). Because it doesn't re-key nodes, it cannot merge into a shared network without ID collisions — a re-import of a similarly-keyed export would be skipped by the idempotency check above.

### `import_agent` — namespaced + control nodes
This is the only importer that changes the ID space:

- `prefix = f"{agent_name}:"` (`reasons/import_agent.py:_import_claims`).
- IDs become `{agent}:{original_id}`, and metadata records `agent`, `original_id`, `imported_from`.
- `_ensure_agent_nodes` creates two extra nodes per agent:
  - `{agent}:active` — a premise (`role: agent_premise`) acting as the kill switch.
  - `{agent}:inactive` — a relay: `SL(antecedents=[], outlist=[active_id])`, so `inactive` goes IN exactly when `active` goes OUT.
- `_build_justifications` prepends `inactive_id` to every imported belief's outlist:
  ```python
  outlist = [inactive_id] + [f"{prefix}{o}" for o in rj["outlist"]]
  ```
  Because `active` is *not* put in the antecedents (which would make each belief "always provably IN" via the premise, defeating per-belief retraction — see `tests/test_import_agent.py::test_retracted_belief_survives_propagate` and the referenced issue #16), retracting `{agent}:active` cascades every imported belief OUT, but retracting a single belief does not touch the others.

This is validated by `tests/test_import_agent.py::test_import_multiple_agents` (two agents share `alpha-fact` with no collision; retracting `agent-a:active` leaves `agent-b:alpha-fact` IN) and `tests/test_import_agent.py::test_import_agent_retract_premise_cascades`.

## Other subtle differences

- **Outlist forward-references.** `import_agent._import_claims` ends with `_fixup_dependents(network)`, which calls `network._rebuild_dependents()` — necessary because a claim's `unless` target may not have been added yet at the time the referring node was created. `import_beliefs` does not call this, and the observations don't show a `_rebuild_dependents()` call inside `add_node`. If outlist propagation after `import_beliefs` works, it's an implementation detail of `Network.add_node`, not an explicit fix-up. `import_agent` is the only one that explicitly repairs the reverse-index.
- **OUT nodes.** `import_beliefs` retracts after add: `if claim["status"] in ("STALE","OUT"): network.retract(...)`. `import_agent._import_claims` distinguishes: markdown OUT (empty `raw_justifications`) goes through `retract_after`; JSON OUT (preserved justifications) sets `_retracted = True` and `truth_value = "OUT"` directly, so `recompute_all()` cannot resurrect an OUT node whose justification happens to be satisfied. `tests/test_import_agent.py::test_out_with_satisfied_justifications_stays_out` locks this behavior in.
- **Nogoods.** Same split: `import_beliefs.import_into_network` stores `ng["id"]` raw. `import_agent._import_nogoods` stores `f"{prefix}{ng['id']}"` so agent-scoped nogoods don't collide with each other.
- **Repo registration.** `import_agent._import_claims` records `network.repos[agent_name] = <directory>`. Neither `import_beliefs` (which only parses the `## Repos` block into `network.repos`) nor `import_json` (which keeps only whatever was in the JSON) does per-agent repo registration.

## What the observations don't tell us

- The **actual source of `import_json`** — only its signatures (`reasons/pg.py:2236`, `reasons/api.py:2176`) and its tests. Its behavior around cycles, outlist ordering, and whether it uses per-node skip or SQL-side deduplication is inferred from `tests/test_import_json.py`, not from code.
- Whether `Network.add_node` itself rebuilds dependents (which would make `import_beliefs` correct without an explicit fix-up).

## Topics to Explore

- [function] `reasons/pg.py:import_json` — Read the PostgreSQL-side `import_json` to see whether its skip-existing / round-trip logic mirrors the sqlite path, and how it handles justification cycles.
- [file] `reasons/api.py` — Locate the sqlite implementation of `import_json` (the `pg_conninfo` branch only dispatches; the default path is elsewhere in the file) to verify skip-duplicates and ordering.
- [function] `reasons/import_agent.py:_sync_claims` — Contrast "skip on import" with "remote-wins update on sync" — especially `_retracted` clearing and `assert_after` restoration.
- [function] `reasons/import_agent.py:_topo_sort_claims` — The exact bounded topo-sort used by both `_import_claims` and `_sync_claims`; useful for reasoning about ordering guarantees under cycles.
- [general] `issue-16-active-antecedent-bug` — The regression documented in `tests/test_import_agent.py::test_retracted_belief_survives_propagate` explains *why* `agent:inactive` lives in `outlist` and not `agent:active` in `antecedents`.

## Beliefs

- `import-agent-namespaces-beliefs-by-prefix` — `_import_claims` rewrites every node ID to `f"{agent_name}:{original_id}"` and records `original_id` in metadata.
- `import-agent-adds-inactive-outlist-to-every-belief` — `_build_justifications` unconditionally prepends `{agent}:inactive` to each imported justification's outlist, enabling the kill-switch cascade.
- `import-beliefs-and-import-agent-are-skip-on-idempotent` — Both `import_into_network` and `_import_claims` skip claims whose ID (prefixed for agent) already exists; neither updates content on re-import.
- `import-topo-sort-falls-back-on-cycles` — Both `_topo_sort_claims` and `import_into_network`'s sort append `next_remaining` after bounded passes and break, so cyclic or unresolvable dependencies never raise.
- `import-agent-rebuilds-dependents-after-import` — `_import_claims` calls `_fixup_dependents(network)` → `network._rebuild_dependents()` to repair outlist forward-references that `add_node` couldn't register at creation time.
