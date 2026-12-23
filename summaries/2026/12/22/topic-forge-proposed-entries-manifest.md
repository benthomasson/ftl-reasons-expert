---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Where `.forge/proposed-entries.json` lives at authoring time and how its entries map to belief nodes; not present in this snapshot

# `.forge/proposed-entries.json`: absent from this snapshot, and nothing in the code knows about it

## The evidence of absence

Three independent full-codebase pattern searches all returned zero matches:

| Search | Pattern | Matches |
|---|---|---|
| kebab-case filename | `proposed-entries` | 0 |
| snake_case variant | `proposed_entries` | 0 |
| parent directory | `\.forge` | 0 |

Because both naming conventions *and* the directory itself were covered, this isn't a naming or escaping artifact. There is no writer, no reader, no schema definition, and no documentation of this file anywhere in the `reasons` repo.

One caveat about using docs as evidence: CLAUDE.md's project-structure section (lines ~20–44) and its ~30-command CLI list are **not a reliable census**. They omit `reasons/propose_update.py` — which demonstrably exists (332 lines, read in the observations) — and `reasons/llm.py`, which must exist because `propose_update.py` line 10 does `from .llm import invoke_model`. So "absent from CLAUDE.md" proves nothing on its own; the zero-match pattern searches over the actual code are the authoritative evidence.

## Where it lives at authoring time — what can and can't be inferred

The honest answer: **this codebase cannot tell you**, because it has zero knowledge of the file. Whatever authors `.forge/proposed-entries.json` is an external tool — the name suggests a separate "forge" agent/CLI — operating on some other project root. The dot-prefix convention implies a tool-managed hidden directory at that root, but that's inference from the path string alone.

It would, however, fit the project's existing architecture. `reasons` is already a *consumer* of externally-authored artifacts:

- `beliefs.md` / `nogoods.md` — authored by the external "beliefs CLI," imported by `reasons/import_beliefs.py`
- `network.json` — lossless round-trip via `reasons export` / `import-json`

`.forge/proposed-entries.json` would be a plausible fourth artifact in that pattern — a staging file of draft entries pending review — but unlike the other two, **no importer exists for it here.**

## How entries *would* map to belief nodes — the two conventions the code already defines

Since the file is absent, any claim about its schema is speculation. But the codebase establishes two mapping conventions, and the semantic difference between them matters for a file named "proposed-**entries**":

### 1. ID-join convention (`reasons/propose_update.py`) — for *updates to existing nodes*

The closest analog. `PROPOSE_UPDATE_PROMPT` (line 29) demands a JSON array where every object carries `"id": "belief-id"`. The parser, `parse_update_proposals` (line ~163), enforces the join:

- It scans for the first decodable JSON array (`json.JSONDecoder.raw_decode` at each `[`), tolerating surrounding prose.
- Any item that isn't a dict or lacks an `"id"` key is **silently dropped** — `id` is the join key to an existing node.
- Fields are coerced into closed taxonomies: `action` ∈ {`update`, `retract`}; `failure_mode` must be in `FAILURE_MODES` (line 14: smuggled-premise, unsupported-superlative, false-causal-link, domain-conflation, contradicted-by-source, stale) or it's blanked; `basis` defaults to `prior-knowledge` if not in `BASES` (line 23).

### 2. Claim-header convention (`reasons/import_beliefs.py`) — for *new entries*

The module docstring (lines 5–10) documents the mapping explicitly:

- IN claims with no `depends_on` → premises
- IN claims with `depends_on` → SL-justified nodes
- STALE claims → OUT nodes (retracted)
- OUT claims → OUT nodes (retracted)
- nogoods → RMS nogoods

The claim ID comes from the header regex at line 74: `^### (\S+) \[(IN|OUT|STALE)\]\s*(.*)` — group 1 becomes the node ID, group 2 the truth value. `depends_on` / `unless` items become SL antecedents / outlist. `import_into_network` (line ~170) then topologically sorts claims so dependencies are added before dependents.

**So the fork is this:** if the forge file's entries are amendments to existing beliefs, they'd join by `id` → existing node ID (the `propose_update` convention). If they're *new* beliefs — which "entries" suggests — they'd ride the `import_beliefs`/`add` path, where IDs are minted and `depends_on`/`unless` become justification structure. Which applies is unknowable from this snapshot.

## What's missing to answer definitively

1. **The forge tool itself** — its source or docs, which would define where the file is written and its schema.
2. **Glue code** — a reasons CLI subcommand or script that reads the file. Confirmed absent by search.
3. **A sample of the file** — to see whether entries use `id`, `node_id`, or full node objects.
4. **Pipeline position** — human-reviewed staging vs. programmatic consumption.
5. **The tail of `propose_update.py`** (lines 200–332 of 332 were not read) — the batch driver and the code that *applies* proposals; the pattern search proves it never mentions `.forge`, but it's the closest existing model of an external-proposal consumer.

## Topics to Explore

- [file] `reasons/propose_update.py` — Read the unread tail (lines 200–332): contains the batch loop (`PROPOSE_UPDATE_BATCH_SIZE = 10`) and the code that applies parsed proposals to the network — the closest analog to a proposed-entries consumer.
- [function] `reasons/import_beliefs.py:import_into_network` — The node-creation path for new entries: topological sort, `depends_on` → SL antecedents, `unless` → outlist; the mapping a "new entries" file would ride.
- [file] `reasons/llm.py` — Imported at `propose_update.py` line 10 but absent from CLAUDE.md's structure; shows how LLM calls are made, relevant if forge entries are model-generated.
- [file] `reasons/api.py` — The functional API layer the CLI and LangGraph integration sit on; the natural seam for any external forge→reasons bridge.
- [repo] `forge` — The external tool that presumably authors `.forge/proposed-entries.json`; its repo/docs are the only place the file's authoring-time location and schema are defined.

## Beliefs

- `proposed-entries-absent-and-unreferenced` — Full-codebase searches for `proposed-entries`, `proposed_entries`, and `\.forge` all return zero matches; no code in this snapshot reads, writes, or documents the file.
- `propose-update-entries-join-on-node-id` — `parse_update_proposals` silently drops any JSON item that is not a dict or lacks an `id` key; that `id` is the join key to an existing belief node.
- `propose-update-uses-closed-taxonomies` — Unknown `failure_mode` values are blanked unless in `FAILURE_MODES` (propose_update.py line 14), and unknown `basis` values fall back to `prior-knowledge`.
- `import-beliefs-maps-claims-to-nodes` — `import_beliefs.py` maps IN claims without `depends_on` to premises, IN claims with `depends_on` to SL-justified nodes, and STALE/OUT claims to retracted OUT nodes (module docstring, lines 5–10).
- `claude-md-structure-omits-modules` — CLAUDE.md's project-structure section omits `reasons/propose_update.py` and `reasons/llm.py`, both of which exist; the docs are not a complete module census.
