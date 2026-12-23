---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: `"STALE"` in `import_agent.py`/`export_markdown.py` vs `"IN"`/`"OUT"` truth values; keeping these domains separate while extracting one of them

# `"STALE"` vs `"IN"`/`"OUT"`: two domains, two translation points

## Two domains, one invariant

There are two status vocabularies in play, and the architecture depends on them never mixing:

1. **The engine domain** — `Node.truth_value ∈ {"IN", "OUT"}`. This is a stated design invariant in `CLAUDE.md` (Design Decisions): *"No STALE status — uses IN/OUT only; staleness triggers retraction."* Everything in the TMS core speaks this binary language: SL justification validity ("all antecedents must be IN AND all outlist must be OUT"), propagation, retraction cascades, restoration. The JSON format is the engine's own lossless serialization, which is why `_normalize_json` in `reasons/import_agent.py` (≈line 132) reads `truth_value` and never mentions STALE.

2. **The interchange domain** — beliefs.md claim `status ∈ {"IN", "OUT", "STALE"}`. STALE is a presentation/annotation meaning "OUT, and we recorded why." It exists so a beliefs.md file can distinguish "retracted because the source went stale" from other kinds of being out.

`"STALE"` exists in exactly two places in the observed code: `_normalize_markdown` in `reasons/import_agent.py` (which consumes it) and `export_markdown` in `reasons/export_markdown.py` (which produces it). These two functions are the *entire* boundary. (`reasons_lib/import_agent.py` is a 3-line `from reasons.import_agent import *` shim, so there's one implementation, not two.)

## The import boundary: extracting the binary domain

`reasons/import_agent.py:_normalize_markdown` (def at ≈line 96; the observation window covers lines 0–199 of 600) is where the three-valued status is reduced to engine terms:

```python
is_out = c["status"] in ("STALE", "OUT")        # ≈line 106
```

Two moves keep the domains separate:

- **The status string never survives the boundary.** The normalized claim dict — whose schema is documented in the comment block at ≈lines 87–93 as `{id, text, is_out, source, source_hash, date, metadata, raw_justifications}` — has no status field at all. The three-valued status is immediately *extracted* into a single boolean, `is_out`, with STALE ≡ OUT. Downstream shared logic (topo sort, ID prefixing, node creation in the unobserved lines 200–600) physically cannot see "STALE".
- **`--only-in` treats STALE as non-IN.** The filter at ≈lines 99–100 (`claims = [c for c in claims if c["status"] == "IN"]`) drops STALE claims exactly like OUT ones — consistent with the collapse: STALE is not a third truth value, it's OUT with an explanation.

Contrast `_normalize_json` (≈line 142): `is_out = ndata.get("truth_value") == "OUT"` — no STALE case needed, because JSON never carries one. Only the markdown path needs the translation.

## The export boundary: re-deriving STALE

`reasons/export_markdown.py:export_markdown` runs the inverse translation, and its structure shows the discipline:

```python
nodes = sorted(network.nodes.values(), key=lambda n: (n.truth_value != "IN", n.id))  # ≈line 48

for node in nodes:
    status = node.truth_value                                       # ≈line 52
    if status == "OUT" and (node.metadata.get("stale_reason") or node.metadata.get("retract_reason")):
        status = "STALE"                                            # ≈lines 53–54
```

- **Sorting happens in the engine domain.** The key is `(truth_value != "IN", id)` — there is no STALE sort group. STALE is computed per-node *after* ordering, so stale claims stay interleaved alphabetically inside the OUT block. It's a relabel, not a state that participates in any computation.
- **STALE is derived, never stored.** The network persists the *reason* in metadata (`stale_reason` / `retract_reason`); the exporter re-derives the label from `OUT ∧ has-reason`. Remove the metadata and the node is simply OUT.
- **The reconstruction conflates two provenances.** Both `stale_reason` (source-hash staleness, cf. `check_stale.py`) and `retract_reason` (manual `retract --reason`, per the comment at ≈line 101) trigger the STALE relabel. A beliefs.md reader can't distinguish "source went stale" from "human retracted with a reason" — and the "Stale reason:" line (≈lines 103–104) is emitted for both STALE *and* plain OUT statuses anyway (`if status in ("STALE", "OUT") and retract_reason`).

## Staleness is a transition, not a state

`reasons/check_stale.py` shows the engine handling staleness without a STALE state: `check_stale`'s docstring says "Check all IN nodes for source staleness," and `count_unhashed_pins` likewise filters `n.truth_value == "IN"`. Per CLAUDE.md, detection triggers retraction. The full lifecycle across the boundary:

```
IN --(check_stale: hash mismatch)--> OUT + stale_reason metadata
   --(export_markdown)--> "[STALE]" in beliefs.md
   --(import_agent:_normalize_markdown)--> is_out=True (an OUT node)
```

STALE exists only at rest in the interchange file and momentarily inside the two translation functions — never in the engine. The extra information it carries is pushed into *structure* instead: reason text rides in `metadata`, and even agent-level trust is modeled with binary nodes (`_ensure_agent_nodes`, ≈line 40, builds `agent:active` as a premise and `agent:inactive` with `Justification(type="SL", antecedents=[], outlist=[active_id])` at ≈line 62 — IN exactly when active is OUT — so retracting the premise cascades every imported belief OUT through outlists). Richness lives in graph structure and metadata; the truth-value enum stays two-valued.

## Round-trip asymmetries worth knowing

- For `is_out` claims, `_normalize_markdown` sets `raw_justs = []` (≈lines 111–112), dropping `depends_on`/`unless` edges — even though `export_markdown.py` *does* emit `Depends on:`/`Unless:` for OUT nodes (≈lines 92–95). So markdown import is lossy about OUT/STALE dependency structure, while `_normalize_json` keeps justifications for OUT nodes. That interacts with Doyle's restoration insight ("retracted nodes stay in DB ... enables restoration"): a re-imported retracted derived belief can't be re-derived because its justification was discarded.
- Nothing in the visible 200 lines copies a "- Stale reason:" from markdown into `metadata` — `meta` only receives `beliefs_type` (≈lines 108–110). Yet the export comment says "or imported stale_reason". Either `parse_beliefs` surfaces the reason and the unseen half of `import_agent.py` stores it, or agent-imported stale reasons are lost.

## Gaps in these observations

1. **The three regex searches returned zero matches but are contradicted by the file contents** (`"STALE"` appears in both files; `truth_value` appears throughout). The searches most likely matched the pattern text *literally* rather than as regexes (`[Ss][Tt][Aa][Ll][Ee]` as a literal string appears nowhere). This analysis rests on the file reads.
2. **`reasons/import_agent.py` lines 200–600 are unobserved** — the shared operations consuming `is_out`. Key open question: how is an imported OUT/STALE claim kept OUT? It imports with no justifications, and per CLAUDE.md a node with no justifications is a premise, "IN by default." Something must force OUT (explicit retraction, a permanently-invalid justification, or an `add_node` parameter). Also unseen: where `agent:inactive` is added to imported beliefs' outlists.
3. **`reasons/import_beliefs.py:parse_beliefs`** — which statuses it accepts, and whether it parses "Stale reason:" lines.
4. **`reasons/storage.py` / `reasons/network.py`** — confirmation that persistence and propagation are strictly IN/OUT, and where `retract_reason` metadata is attached.

## Topics to Explore

- [function] `reasons/import_beliefs.py:parse_beliefs` — Which statuses ("IN"/"OUT"/"STALE") the markdown parser recognizes and whether it extracts "Stale reason:" into claim fields; the missing half of the import translation.
- [file] `reasons/import_agent.py` — Lines 200–600 hold the shared operations that consume `is_out`; how an imported STALE/OUT claim is kept OUT despite importing with no justifications (premises default IN).
- [function] `reasons/check_stale.py:check_stale` — Whether detected staleness writes `stale_reason` metadata and triggers retraction to OUT, or merely reports; this determines what export_markdown later relabels as STALE.
- [file] `reasons/storage.py` — Confirm SQLite persists only "IN"/"OUT" truth values and where `stale_reason`/`retract_reason` metadata live (the `storage_truth_status_fields` search suspiciously returned nothing).
- [general] `markdown-round-trip-fidelity` — What a beliefs.md → import-agent → export-markdown round trip preserves vs. loses: OUT-node justifications, stale reasons, and defeater metadata.

## Beliefs

- `stale-is-interop-status-not-truth-value` — "STALE" exists only in the beliefs.md interchange format; the engine's `truth_value` domain is strictly {"IN", "OUT"} (CLAUDE.md: "No STALE status — uses IN/OUT only; staleness triggers retraction").
- `import-agent-maps-stale-to-out` — `reasons/import_agent.py:_normalize_markdown` maps statuses "STALE" and "OUT" both to `is_out=True`, so an imported STALE claim becomes an OUT node and the status string never reaches the shared import logic.
- `export-markdown-derives-stale-from-reason-metadata` — `reasons/export_markdown.py:export_markdown` relabels a node's status as "STALE" iff its `truth_value` is "OUT" and it has `stale_reason` or `retract_reason` metadata; sorting uses only `truth_value != "IN"`, so STALE nodes remain inside the OUT block.
- `out-claim-import-drops-justifications` — `_normalize_markdown` sets `raw_justifications = []` for any claim whose status is STALE or OUT, discarding its Depends on/Unless edges — unlike `_normalize_json`, which parses justifications for OUT nodes too.
- `stale-status-conflates-retraction-provenance` — Because the STALE relabel accepts either `stale_reason` (source-hash staleness) or `retract_reason` (manual `retract --reason`), the beliefs.md status cannot distinguish source-stale nodes from manually retracted ones.
