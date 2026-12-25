---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Understand the `len(valid_nodes) >= 2` rule and what happens to nogoods whose referenced nodes are missing; decide if a top-level `--nogoods` import should keep the same rule

# The `len(valid_nodes) >= 2` Rule

## The rule, decoded

Every nogood import path in this codebase applies the same two-step filter. The clearest example is `_import_nogoods` in `reasons/import_agent.py:239-259`:

```python
prefixed_nodes = [f"{prefix}{n}" for n in ng["nodes"]]     # line 244
valid_nodes = [n for n in prefixed_nodes if n in network.nodes]  # line 245
nogood_id = f"{prefix}{ng['id']}"
if len(valid_nodes) >= 2 and nogood_id not in existing_ids:      # line 247
    network.nogoods.append(Nogood(id=nogood_id, nodes=valid_nodes, ...))  # line 250
```

Two things happen before a nogood is accepted:

1. **Node filtering** — references to nodes that don't exist in the target network are silently dropped from the node list. The nogood isn't rejected for having missing references; it's *trimmed*.
2. **Threshold check** — the trimmed list must still contain at least 2 nodes, or the nogood is skipped entirely (silently — no error, no warning, no counter).

The `>= 2` floor isn't arbitrary. Per `CLAUDE.md` (Key Concepts) and `README.md:13`, a nogood is "a set of nodes that cannot all be IN simultaneously." A contradiction is inherently binary — a single node can't contradict itself in this model (that's what retraction is for). The threshold enforces that semantic minimum.

## What happens to nogoods with missing nodes

| Source nogood | After filtering | Outcome |
|---|---|---|
| `{A, B}`, both exist | 2 valid | Imported as-is |
| `{A, B}`, B missing | 1 valid | **Silently skipped** |
| `{A, B, C}`, C missing | 2 valid | **Imported as `{A, B}`** — trimmed |
| `{A, B, C}`, B and C missing | 1 valid | Silently skipped |
| `{A}`, A exists | 1 valid | Silently skipped (not a contradiction) |

Two consequences worth flagging:

**Trimming strengthens the constraint.** A nogood `{A,B,C}` forbids only the state where all three are IN. Trimmed to `{A,B}`, it forbids `A∧B` regardless of C — a strict superset of forbidden states. If A and B are both IN after import, the network now records a live contradiction the source never asserted. Whether that immediately triggers backtracking depends on whether `recompute_all()` (called at `import_agent.py` in `_import_claims`) evaluates nogood violations — not visible in the observations.

**Trimmed nogoods are sticky.** Dedup is an exact match on the prefixed source ID (`nogood_id not in existing_ids`, line 247). So if a trimmed nogood is imported on run 1, a later sync that imports the previously-missing node will *skip* the complete nogood — its ID already exists. The partial nogood is never upgraded.

Note also that import paths append `Nogood` objects directly, bypassing `add_nogood`'s content-based ID generation (`tests/test_nogood_id.py`: `add_nogood(["b","a"])` → `"nogood-a-b"`, duplicates get `-2`). Imported nogoods keep their source IDs (e.g., `nogood-010`), so after trimming, the preserved ID no longer encodes its node set — weakening the ID-as-content contract.

## Where the rule lives

The rule is duplicated across four sites, with two context variants:

- **Agent-scoped (prefixed, with ID dedup):** `reasons/import_agent.py:245-250` and `reasons/pg.py:3001-3007`
- **Top-level (unprefixed):** `reasons/import_beliefs.py:283-287` and `reasons/pg.py:2511-2521`

The skip behavior is pinned by `tests/test_import_beliefs.py:234` (`test_nogoods_without_valid_nodes_skipped`) for the top-level path.

## Decision: should a top-level `--nogoods` import keep the same rule?

**Yes — and in fact it already does.** The top-level flow (`reasons import-beliefs FILE --nogoods path/to/nogoods.md`, per `README.md:100-101` and `SKILL.md:125`) routes through `import_beliefs.py:283-287`, which applies the identical filter-then-threshold rule to unprefixed `ng["affects"]`. "Keeping" the rule is the status quo; changing it would be a behavior change with a test depending on it.

Reasons the rule is right for the top-level path:

1. **The `>= 2` floor is context-independent** — it's the definition of a contradiction, not an import-policy choice.
2. **Missing nodes are an expected drift case.** `nogoods.md` is auto-detected as a sibling of `beliefs.md`; the two files can drift out of sync, and nogoods may reference beliefs absent from the beliefs file. Hard-failing would make `import-beliefs` brittle in exactly the workflow the docs advertise.
3. **Consistency across four sites.** A fifth divergent copy is worse than the existing duplication. If anything, extract the rule into a shared helper so a future threshold change can't drift.

Recommended hardening *while keeping* the rule:

- **Observability:** `_import_nogoods` returns only an imported count. There's no `nogoods_skipped` parallel to `claims_skipped` (which `_import_claims` does report). Add a counter, and consider warning when nodes are trimmed — missing nodes are more anomalous at top level (drift) than in agent import, where `--only-in` legitimately excludes referenced nodes (see `test_import_agent_only_in`, which drops `gamma-stale` and would therefore reduce the sample `nogood-001` to one valid node).
- **Trim-vs-skip for multi-node nogoods:** consider skipping nogoods with *any* missing node at top level rather than trimming, since trimming silently strengthens the constraint.
- **Sync stickiness:** on sync, consider updating an existing nogood's node list instead of skipping on ID match.

## Gaps in the observations

- The full nogood loop in `import_beliefs.py` (only lines 283-287 visible) — unknown whether it dedups by ID the way `import_agent.py:247` and `pg.py:3003` do, or whether it counts skips.
- `reasons/pg.py` context around lines 2511 and 3001 — can't tell which commands these serve or what `all_nodes` spans.
- The body of `test_nogoods_without_valid_nodes_skipped` — likely covers the `< 2` skip; unclear whether partial trimming is tested anywhere.
- Whether `network.recompute_all()` checks nogood violations, i.e., whether a trimmed nogood can fire backtracking at import time.
- `cli.py`'s handling of the `--nogoods` flag and how counts are reported to users.

## Topics to Explore

- [function] `reasons/import_beliefs.py:import_into_network` — The top-level nogood import loop; confirm whether it dedups by ID and whether it reports skipped nogoods (only 3 lines visible in observations)
- [function] `reasons/network.py:add_nogood` — Content-based ID generation (`nogood-a-b`, duplicate suffix `-2`) that all import paths bypass by appending `Nogood` directly
- [file] `reasons/pg.py` — Two parallel copies of the rule (~lines 2511 and 3001); understand what `all_nodes` includes and the drift risk of four duplicated implementations
- [file] `tests/test_import_beliefs.py` — `test_nogoods_without_valid_nodes_skipped` (line 234) pins the skip semantics; check whether partial-trim behavior has any coverage
- [general] `nogood-trim-vs-skip-semantics` — Whether a partially-valid nogood should be trimmed (current: strengthens the constraint) or skipped; interacts with the sync-stickiness problem where trimmed nogoods block complete re-imports

## Beliefs

- `nogood-import-requires-two-valid-nodes` — All four nogood import sites (`import_beliefs.py:284`, `import_agent.py:247`, `pg.py:2512`, `pg.py:3003`) accept a nogood only when at least two of its referenced nodes exist in the target network.
- `nogood-import-trims-missing-nodes-silently` — Import filters out missing node references and persists the trimmed list; nogoods reduced below two valid nodes are dropped without error, warning, or a skipped-count.
- `nogood-dedup-matches-exact-prefixed-id` — `_import_nogoods` dedups only on exact prefixed source ID, so a trimmed nogood imported earlier blocks the complete nogood from being imported on a later sync.
- `imported-nogood-ids-bypass-content-based-generation` — Import paths append `Nogood` objects with preserved source IDs, bypassing `add_nogood`'s content-based ID scheme documented in `tests/test_nogood_id.py`.
- `only-in-import-causes-nogood-filtering` — `import_agent --only-in` excludes STALE/OUT claims, so nogoods referencing them hit the missing-node filter by design, making the filter load-bearing rather than merely defensive in the agent path.
