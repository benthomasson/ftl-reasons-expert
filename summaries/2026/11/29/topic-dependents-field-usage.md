---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Locate where `dependents` is defined and consumed; the current observations omit it entirely

# Where `dependents` is Defined and Consumed

The observations actually contain plenty of signal — the confusion stems from `find_symbol_dependents` returning `count: 0` (likely because `dependents` is a **dataclass field**, not a module-level symbol, so symbol lookup misses it). The `grep_all_dependents_occurrences` result (`total_count: 265`) and the two test files are the authoritative source.

## Definition — the field itself

`reasons/__init__.py:38`:
```python
dependents: set[str] = field(default_factory=set)  # reverse index
```

It is a `set[str]` field on the `Node` dataclass. The comment `# reverse index` is the key semantic hint: given a node `X`, `X.dependents` contains the IDs of every node whose justifications reference `X` (either as an antecedent or an outlist entry). It is **not** "children of X in a tree" — it captures both forward (`antecedents`) and negated (`outlist`) edges.

## Population — where the set is built

1. **Canonical rebuild** — `reasons/network.py:27`, `_rebuild_dependents()`. Lines shown:
   - `:34` — `node.dependents = set()` (clears every node first)
   - `:39` — `self.nodes[ant_id].dependents.add(node.id)` (from antecedents)
   - `:42` — `self.nodes[out_id].dependents.add(node.id)` (from outlist)

2. **Incremental maintenance** — `reasons/network.py:121, 124`, inside a mutation method (matches the incremental add pattern used in `add_justification`).

3. **Importer fixups** — `reasons/import_agent.py:31`, `_fixup_dependents()`, which calls `network._rebuild_dependents()` at `:37`. It is invoked at `:84`, `:316`, and `:481`.

4. **Storage load** — validated end-to-end by `tests/test_dependents_integrity.py::TestStorageRoundTripDependents`, which asserts a loaded network passes `verify_dependents()`.

## Verification — how integrity is checked

`reasons/network.py:45`, `verify_dependents()`:
- `:61` — `live = self.nodes[nid].dependents`
- `:66` — emits `"<id>: extra dependents {...}"` if a live entry isn't implied by justifications
- `:68` — emits `"<id>: missing dependents {...}"` if an implied entry is absent

Tests in `tests/test_dependents_integrity.py` pin this contract for **every** mutation path (`add_node`, `retract`/`assert_node`, `add_justification`, `supersede`, `challenge`/`defend`, `convert_to_premise`, `add_nogood`, `summarize`).

## Consumption — where the set is read

1. **Runtime cascade (the primary consumer)** — `reasons/network.py:177` and `:200`. Both are annotated `# Propagate to dependents`. After `retract`/`assert_node`, the propagation loop iterates each changed node's `dependents` and re-evaluates them. `tests/test_dangling_dependents.py` confirms this loop:
   - skips missing IDs and writes a `warn` log entry instead of raising `KeyError`
   - only ids present in `net.nodes` enter the `changed` list

2. **Display ordering / cardinality** — `reasons/compact.py`:
   - `:44` and `:131` — `sort(key=lambda n: len(n.dependents), reverse=True)` (prioritizes high-fan-out nodes)
   - `:146-147` — annotates output with `(N dependents)`

3. **Wiki rendering** — `reasons/build_wiki.py`:
   - `:146-149` — reads `node_detail.get("dependents", [])` and iterates sorted IDs
   - `:211-213` — renders `Supports: a, b, c`

4. **MCP tool surface** — `reasons/mcp_server.py`:
   - `:76` — the belief-detail tool includes `dependents` in its response
   - `:147`, `:161` — docstrings describing retraction/restoration cascade semantics

5. **`derive.py`** — Note: `:440, :480, :485, :499` refer to a **different** concept (`has_dependents` boolean parameter), not the `Node.dependents` field. Don't confuse the two.

## What the observations do not show

- The **body** of the propagation loop at `network.py:177`/`:200` — only the `# Propagate to dependents` comment is visible. The dangling test's behavior (skipping missing IDs, emitting `warn` entries with `target` and parent id in `value`) lets us infer the shape, but the exact code isn't in the observations.
- The full function text of `_rebuild_dependents` (we have fragments at lines 27, 28, 34, 39, 42 but not the enclosing `for` over justifications).
- The body of `has_dependents` computation in `derive.py` — only call sites are visible.

## Topics to Explore

- [file] `reasons/network.py` — Read `_rebuild_dependents`, `_propagate`, and `verify_dependents` in full to see the exact iteration/own-if-own mutation strategies.
- [function] `reasons/network.py:_propagate` — The consumer of `Node.dependents` during retraction/restoration; describes the dangling-ID handling and `changed` list construction.
- [file] `tests/test_dependents_integrity.py` — The executable contract: for each mutation path, the reverse index must remain consistent with justifications.
- [file] `reasons/compact.py` — Shows how `dependents` cardinality influences output ordering and labeling.
- [general] `reverse-index-invariant` — Design rule: `dependents` must always mirror the set of edges implied by `Justification.antecedents ∪ Justification.outlist`.

## Beliefs

- `dependents-is-a-reverse-index` — `Node.dependents` is typed `set[str]` and stores the IDs of nodes whose justifications reference this node.
- `rebuild-derives-dependents-from-justifications` — `Network._rebuild_dependents()` populates the index exclusively from `Justification.antecedents` and `Justification.outlist`.
- `retraction-consumes-dependents` — `Network.retract()` and `Network.assert_node()` use `dependents` to cascade OUT/IN state changes to downstream nodes.
- `propagation-tolerates-dangling-dependents` — When a `dependents` entry refers to a missing node ID, `_propagate` emits a `warn` log entry instead of raising `KeyError`.
- `storage-round-trip-preserves-clean-index` — Loading a network via `Storage` yields a state that passes `verify_dependents()` with no errors.
