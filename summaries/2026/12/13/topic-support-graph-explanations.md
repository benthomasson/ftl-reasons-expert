---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Explore adding a renderer that shows all justifications as alternative hyperedges rather than one selected chain.

# Exploring a hyperedge renderer for all justifications

## The goal in one sentence

Today the codebase stores *multiple* `Justification` objects per node (each an AND-group of antecedents plus optional `outlist`), but every consumer emphasizes *one selected* justification — the one indexed by `supporting_justification`. A hyperedge renderer would instead draw **every** `Justification` as its own hyperedge so the alternatives are visible side-by-side.

## What "one selected chain" concretely is

The term "one selected chain" maps directly to the `supporting_justification` integer on each node:

- **`reasons/derive.py:_get_depth`** (around line 115, `def _get_depth(...)`) explicitly **discards** the other justifications before recursing:
  ```python
  si = node_data.get("supporting_justification")
  if si is not None and 0 <= si < len(all_justifications):
      justifications = [all_justifications[si]]   # ← one chain only
  else:
      justifications = all_justifications
  ```
- **`reasons/build_wiki.py:_format_node`** does a softer version: it labels the designated justification as **"Depends on (active)"** and pushes every other justification's antecedents into **"Depends on (other)"**. It *does* iterate over all justifications in the `elif len(justifications) > 1:` branch, but it still privileges one as "active".
- **`reasons/mcp_server.py:89`** — `"Trace why a belief is IN or OUT by walking its justification chain."` — single-chain framing.
- **`reasons/mcp_server.py:65`** — `"depth: Hops to expand along justification chains"` — again singular walking.
- **`reasons/export_markdown.py:export_markdown`** collapses justifications entirely:
  ```python
  # Collect all antecedents across justifications as depends_on
  for j in node.justifications:
      for a in j.antecedents:
          if a not in all_deps:
              all_deps.append(a)
  ```
  That is strictly worse than "one chain" — it merges all alternatives into a single flat `Depends on:` bullet, so the AND-vs-OR structure is lost.

## What the data model already gives you

The reason a hyperedge renderer is feasible without touching the model:

- **`reasons/__init__.py:7`** — `class Justification:`. Each node carries `node.justifications` (a list), and each `Justification` has at minimum `.antecedents` (list of node IDs that must all be IN) and `.outlist` (list of node IDs that must all be OUT). This is exactly the shape of an AND-hyperedge with negative guard conditions.
- **Multiple justifications on one node are already semantically meaningful** — you can see this in `reasons/build_wiki.py:_out_reason`, which loops `for idx, j in enumerate(justifications, 1)` and reports `"justification {idx}: ..."` failures independently. That function already treats each `Justification` as a distinct alternative that can succeed or fail on its own.
- **`reasons/build_wiki.py:_used_by`** counts a node as used if it appears in *any* justification's `.antecedents` or `.outlist`, which is the correct "belongs to some hyperedge" fan-in.
- **`reasons/derive.py`** prompt vocabulary (lines 63–77 of the prompt string) makes the semantics explicit: `Mode: ALL` = "each step depends on the previous" (a single hyperedge whose tail is the full antecedent set), `Mode: ANY` = "convergent evidence" (multiple parallel hyperedges, each with its own smaller tail).

So the model is already a hypergraph: **node → list of hyperedges → each hyperedge is (antecedent set + outlist)**. There is no `Derivation` symbol (`find_derivation_symbol` returned count 0), which confirms `Justification` is the only derivation primitive.

## What a hyperedge renderer would look like

A new module — there is **no existing renderer to extend**: `find_renderer_code` returned `total_count: 0` and no `render_*` files exist. `export_markdown.py` and `build_wiki.py` are exporters, not renderers, and both assume a textual markdown output, not graph shape.

Minimal design:

1. **Load read-only** via `reasons.api._with_network(db_path)` (defined in `reasons/api.py`), which returns the cached `Network` with `.nodes`.
2. **For every node**, iterate `node.justifications` and emit one hyperedge per justification:
   - head = node ID
   - tail = that justification's `antecedents`
   - negative guard = that justification's `outlist`
   - tag = "active" if `idx == node.supporting_justification`, else "alternative"
3. **Do not flatten** — this is the key difference from `export_markdown.py`. Two justifications on the same node are drawn as two distinct edges into the same head.
4. **Pick an output format** that can actually express a hyperedge. Reasonable choices, in increasing effort:
   - **JSON hypergraph** — `{node_id: [{antecedents, outlist, active, text?}]}`. Cheapest; directly testable.
   - **Mermaid `graph TD`** — introduce a synthetic edge node `e_<node>_<idx>` whose parents are the antecedents, so it reads as an AND junction. `outlist` renders as a dashed edge with `-.->|unless|` style.
   - **Graphviz DOT** — same trick with a `shape=point` intermediate node; `outlist` → `style=dashed, arrowhead=tee`.
5. **Wire it into the CLI alongside `export-markdown`** — likely a new `reasons render-hyperedges` subcommand. The `_with_network` helper already gives you load/save/dirty-signaling for free.

A rough skeleton that reflects the data model:

```python
# reasons/render_hyperedges.py
from .api import _with_network, DEFAULT_DB
from .network import Network

def render_hyperedges(db_path: str = DEFAULT_DB) -> dict:
    with _with_network(db_path) as net:
        edges = []
        for nid, node in net.nodes.items():
            si = node.supporting_justification
            for idx, j in enumerate(node.justifications):
                edges.append({
                    "head": nid,
                    "antecedents": list(j.antecedents),
                    "outlist": list(j.outlist),
                    "active": (si == idx),
                    "index": idx,
                })
        return {"nodes": list(net.nodes), "hyperedges": edges}
```

That dict is then trivially fed to whichever emitter you choose. The important contracts it preserves that `export_markdown` does not:

- `head` appears multiple times → alternatives (OR at the node level)
- `antecedents` is a *set* → conjunctive within one justification (AND at the edge level)
- `outlist` is kept as a **negative guard**, not appended to `Depends on:` (which is what `export_markdown` currently does for "Unless")

## What's missing from the observations

Before committing to an implementation, three things are **not** visible in the snippets above:

- **`Justification` field list** — only `antecedents` and `outlist` are inferred from usage; the class body at `reasons/__init__.py:7` is not shown. There may also be a `mode` (`ALL`/`ANY`) field, a `label`, or a `weight`.
- **How `supporting_justification` is assigned** — it is read by `derive.py:_get_depth` and `build_wiki.py:_format_node`, but the code that *sets* it (likely inside `propagate` or a verdict-selection step) is not in the observations. The renderer should treat "active" as advisory and never filter on it.
- **CLI registration point** — the `argparse` dispatch that wires `export-markdown` and `build-wiki` isn't shown, so the exact insertion point for `render-hyperedges` needs discovery.

## Topics to Explore

- [file] `reasons/__init__.py` — The `Justification` dataclass at line 7; confirm its full field list (`mode`, `label`, etc.) before designing the emitter schema.
- [function] `reasons/derive.py:_get_depth` — The clearest example of the "drop all but the supporting justification" pattern you'd be replacing.
- [function] `reasons/build_wiki.py:_format_node` — Existing partial multi-justification rendering ("active" vs "other"); a good baseline/regression reference.
- [file] `reasons/mcp_server.py` — `trace` (line 89) and `explore` (line 65) both promise single-chain traversal; candidates to point at the new renderer.
- [general] `supporting-justification-assignment` — Where in the propagation/verdict pipeline the "selected" index is written, so the renderer can label it without coupling to that logic.

## Beliefs

- `justification-is-a-hyperedge` — Each `Justification` (defined at `reasons/__init__.py:7`) models one AND-hyperedge with `.antecedents` as the tail and `.outlist` as negative guard conditions.
- `node-justifications-list-encodes-alternatives` — A node's `justifications` list is semantically an OR-of-ANDs: any single justification can make the node IN.
- `supporting-justification-selects-one-chain` — `derive.py:_get_depth` replaces `node.justifications` with `[all_justifications[si]]` when `supporting_justification` is set, discarding the alternative hyperedges.
- `export-markdown-flattens-hyperedges` — `reasons/export_markdown.py:export_markdown` merges antecendants across all justifications into one `Depends on:` list, losing the alternative-hyperedge structure.
- `no-renderer-module-exists` — The repository currently has zero `render`/`renderer` symbols; the new renderer would be an additive module, not a modification of an existing one.
- `build-wiki-renders-multi-justifications-as-text` — `build_wiki.py:_format_node` already emits one textual bullet per justification when a node has more than one, but classifies one as "active" and the rest as "other".
