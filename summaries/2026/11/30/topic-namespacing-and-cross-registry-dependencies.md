---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Contrast the local-batch filter here with the namespaced cross-agent import path (`reasons/api.py:1932`, `reasons/import_agent.py`) to see how external deps *are* meant to be linked.

## What “the local-batch filter” means here

There is no literal symbol named `local_batch` / `batch_filter` in the codebase — the search in `find_local_batch_filter` returned `total_count: 0`. The behavior the prompt calls “the local‑batch filter” is realized in two places:

1. **`reasons/api.py` `import_beliefs(...)`** (around the `reasons/api.py:1932` region, right after `export_network`): a “load this registry into my network” path with no namespacing.
2. **The antecedent/outlist filter inside `reasons/import_agent.py`** (`_normalize_markdown`, `_normalize_json`): the actual rule that decides which dependencies survive the import.

Together they enforce a **closed‑world, batch‑scoped** dependency model: a claim may depend only on other claims already present in the same batch/file, and anything else is silently dropped.

```python
# _normalize_markdown
claim_ids = {c["id"] for c in claims}
...
antecedents = [d for d in c["depends_on"] if d in claim_ids]
outlist     = [o for o in c.get("unless", []) if o in claim_ids]
```

```python
# _normalize_json
node_ids = set(nodes.keys())
...
"outlist": [o for o in j.get("outlist", []) if o in node_ids],
```

That `if d in claim_ids` / `if o in node_ids` is the local‑batch filter. It works when the whole world *is* the batch (a single `beliefs.md` per project, as assumed by `import_beliefs` → `import_into_network`). It fails to link external agents, leaky refs, or cross‑repo anchors — those simply vanish.

## The namespaced cross-agent path

`reasons/api.py::import_agent(...)` (def begins in the `reasons/api.py:1932` block, right after `import_beliefs`) delegates to `reasons/import_agent.py::_import_claims` / `_sync_claims`. Instead of rejecting out‑of‑batch references, this path **rewrites them into the local ID space** before the network ever sees them.

Three mechanisms do the actual linking:

### 1. A deterministic namespace mapping

```python
prefix   = f"{agent_name}:"
node_id  = f"{prefix}{claim['id']}"
```

Every imported node becomes `agent_name:original-id`, and `metadata["original_id"]` records the pre‑mapping ID. This gives a stable, collision‑free mapping so multiple agents’ `alpha-fact` can coexist (see `test_import_multiple_agents`).

### 2. Antecedent/outlist rewriting in `_build_justifications`

```python
antecedents = [f"{prefix}{a}" for a in rj["antecedents"]]
outlist     = [inactive_id] + [f"{prefix}{o}" for o in rj["outlist"]]
```

Contrast with `_normalize_markdown`: the same `claim_ids` filter runs first (so still no leaking into undefined nodes), **but** the surviving dependents get prefixed so they point at the just‑created nodes rather than being dropped. Two ordering rules make this safe:

- `_topo_sort_claims` (multi‑pass) orders claims so antecedents are added before dependents — required because `network.add_node` registers dependency edges at creation time.
- `_fixup_dependents` calls `network._rebuild_dependents()` afterwards because `inactive_id` (a per‑agent infra node) is created by `_ensure_agent_nodes` and referenced in outlists of beliefs added later.

### 3. Per‑agent “kill‑switch” anchor

`_ensure_agent_nodes` creates:

- `agent:active` — a premise (`Justification`‑less, default IN) representing “this agent is trusted”.
- `agent:inactive` — `Justification(type="SL", antecedents=[], outlist=[active_id])`, so it’s IN exactly when `agent:active` is OUT.

`active` is deliberately **not** placed in antecedents; `inactive` is placed in the outlist of every imported belief. That makes retracting `agent:active` propagate OUT through the outlists (single agent‑level gate) rather than fallback‑in through a redundant antecedent. `test_import_agent_remaps_dependencies` asserts `"test-agent:active" not in j["antecedents"]` and `"test-agent:inactive" in j["outlist"]`. `test_retracted_belief_survives_propagate` is the regression test for the alternative (bad) design where `active` was an antecedent — that defeated per‑belief retraction on `recompute_all`.

### 4. Namespaced nogoods

`_import_nogoods` mirrors the same prefixing: `prefixed_nodes = [f"{prefix}{n}" for n in ng["nodes"]]`, and keeps only those still in `network.nodes`. So nogoods from multiple agents never collide, and a nogood referencing a dropped node is discarded rather than poisoning the network.

## The contrast

| Aspect | Local batch (`import_beliefs`) | Namespaced cross-agent (`import_agent`) |
|---|---|---|
| Identity | IDs used verbatim | `agent_name:` prefix |
| External dependency | Dropped by `if d in claim_ids` | Still dropped if missing, but rewritten `f"{prefix}{a}"` so external agents’ internals stay linked within their namespace |
| Double import | Collides / overwrites | `node_id in network.nodes` → `claims_skipped` (see `test_import_agent_skip_duplicates`) |
| Kill switch | None — each belief is retracted individually | `agent:active` ↔ `agent:inactive` outlist gives one cascade per agent |
| Cross-agent isolation | N/A — single batch | Retracting `agent-a:active` leaves `agent-b:*` IN (`test_import_multiple_agents`) |
| Sync semantics | One‑shot | `_sync_claims` (remote wins), `test_import_agent_*` covers update/retract/resurrect |

So the “local‑batch filter” is **not wrong** — it’s the correct rule inside a single self‑contained registry. The namespaced path supersedes it for the cross‑agent case by moving the question from “is this ID in my batch?” to “does this ID exist under my prefix, after I’ve rewritten it?” That keeps the closed‑world invariant (`_normalize_markdown` → `claim_ids`) while making every cross‑agent edge resolvable to a real node in the local network.

## Topics to Explore

- [function] `reasons/import_agent.py:_import_claims` — Where the namespace prefix, kill‑switch outlist, and post‑fixup `_rebuild_dependents()` all converge.
- [function] `reasons/import_agent.py:_normalize_markdown` — The origin of the local‑batch filter (`if d in claim_ids`) that the namespaced path layers on top of.
- [function] `reasons/import_agent.py:_ensure_agent_nodes` — Defines the `agent:active`/`agent:inactive` outlist cascade, the architectural invariant behind per‑agent kill switches.
- [function] `reasons/network.py:_rebuild_dependents` — Why outlist nodes created after their referrers need an explicit re‑registration pass.
- [file] `tests/test_import_agent.py` — The full behavioral spec for the cross‑agent path (duplicates, JSON vs markdown, supersession, retraction survival).

## Beliefs

- `local-batch-filter-drops-unknown-ids` — `_normalize_markdown` and `_normalize_json` drop any antecedent/outlist reference not in the batch’s own `claim_ids`/`node_ids` set.
- `import-agent-namespaces-node-ids` — `import_agent` stores every belief as `{agent_name}:{original_id}`, enabling multiple agents to share original IDs without collision.
- `agent-active-is-a-kill-switch-not-an-antecedent` — Imported beliefs put `{agent}:inactive` in the outlist (never `{agent}:active` in antecedents), so retracting `active` cascades OUT via outlist propagation.
- `cross-agent-import-requires-topo-sort-and-rebuild-dependents` — `_import_claims` must topo‑sort claims and call `_rebuild_dependents()` because outlist targets (e.g., `{agent}:inactive`) are created after their referrers.
- `import-agent-skips-existing-node-ids` — Re‑importing the same agent runs `claims_skipped` rather than overwriting, while `sync_agent` (via `_sync_claims`) is the path that updates existing nodes.
