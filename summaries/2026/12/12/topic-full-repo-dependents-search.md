---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Search all source roots for `.dependents`, `getattr(..., "dependents")`, and local aliases, since the production-scoped greps returned zero.

## What the all-source search shows

The production-scoped zero is not evidence that `dependents` is absent. The all-Python search returned `total_count: 369` with many production matches, including `reasons/__init__.py`, `reasons/network.py`, `reasons/compact.py`, `reasons/import_agent.py`, `reasons/api.py`, `reasons/cli.py`, and `reasons/pg.py`. The exact production-scoped command/path is not included in the observations, so the cause of that zero cannot be proven here, but the broad search contradicts it.

The core definition is:

- `reasons/__init__.py:38` declares `dependents: set[str] = field(default_factory=set)  # reverse index`

So `dependents` is primarily a **`Node` dataclass field**, not a standalone function. It is the reverse index: for a node, `.dependents` contains the IDs of nodes that depend on it.

## Canonical maintenance and use

The canonical rebuild/verification logic is in `reasons/network.py`:

- `reasons/network.py:27` defines `_rebuild_dependents(self)`
- `reasons/network.py:34` clears each node with `node.dependents = set()`
- `reasons/network.py:39` adds `node.id` to antecedent nodes’ dependents
- `reasons/network.py:42` adds `node.id` to outlist nodes’ dependents
- `reasons/network.py:44` defines `verify_dependents(self)`
- `reasons/network.py:61` reads `live = self.nodes[nid].dependents`
- `reasons/network.py:66` reports `"extra dependents"` inconsistencies

This means the reverse index is **derived from justifications**, not manually maintained as a primary data structure. The observed `Storage` schema in `reasons/storage.py` has tables for `nodes`, `justifications`, `nogoods`, `propagation_log`, etc., but no `dependents` column. That is consistent with `.dependents` being rebuilt from persisted justification data at runtime.

Other production consumers:

- `reasons/compact.py:44`, `:131`, `:146`, `:147` sort or display using `len(node.dependents)`
- `reasons/import_agent.py:31` defines `_fixup_dependents(network)`
- `reasons/import_agent.py:37`, `:84` call `network._rebuild_dependents()`
- `reasons/import_agent.py:316`, `:481` invoke `_fixup_dependents(network)`
- `reasons/pg.py:564`, `:714`, `:2095` use `self._find_dependents(...)`
- `reasons/cli.py:390`, `:403`, `:868`, `:1663` format serialized `dependents` values from dicts
- `reasons/api.py:5915` reads `b['dependents']` from serialized data
- `reasons/build_wiki.py:264`, `:329` use `node_detail.get("dependents", [])`
- `reasons/propose_update.py:148` uses `node.get("dependents", [])`

## Why `getattr(..., "dependents")` returned zero

The search for `getattr\([^\n]*["']dependents["']` returned `total_count: 0`. That is useful, but narrow: the codebase does not appear to access `dependents` dynamically through `getattr`. Instead it uses:

1. Direct attribute access, e.g. `node.dependents`, `n.dependents`
2. Serialized dictionary access, e.g. `b['dependents']`, `item['dependents']`, `node.get("dependents", [])`

So an analysis that only greps for `getattr(..., "dependents")` will miss the real usage. The symbol search also returned `count: 0` for a `dependents` definition, which is expected if the symbol index is looking for named functions/classes and `dependents` is a dataclass field.

## Local aliases are noisy and direction-sensitive

The alias search found `total_count: 44`, but not every `deps` hit refers to the reverse index. In this codebase, “deps” often means antecedents/dependencies, not dependents.

Relevant examples:

- `reasons/compact.py:141`, `:144` format `deps` as antecedent display text: `" <- {', '.join(j.antecedents)}"`
- `reasons/pg.py:2009`, `:2012` similarly format antecedent display
- `reasons/import_beliefs.py:109` parses `"- Depends on: ..."` into `deps`, again dependency direction
- `reasons/import_agent.py:203` initializes `deps = set()`, likely import-side dependency tracking
- `reasons/api.py:3226`, `:3735` initialize `deps = []`, likely dependency traversal
- `reasons/export_markdown.py:77` and `reasons/api.py:2219`, `:4349` use `all_deps`, but the surrounding code is not included, so the exact semantics are not proven from the observations

More directly relevant aliases/parameters:

- `has_dependents` appears in `reasons/derive.py:440`, `:480`, `:485`, `:499`
- `has_dependents` is passed through in `reasons/cli.py:1715`, `:2257`
- `reasons/api.py:3882` passes `has_dependents=has_dependents`
- `reasons/cli.py:2291` reads `node['dependent_count']`
- `reasons/pg.py:1168` defines `list_nodes(..., has_dependents=False, ...)`

So alias searches must distinguish “dependencies/antecedents” from “dependents/reverse index.” A raw `deps` grep produces both true and false positives.

## Tests strongly confirm the production behavior

Two test files make the intended behavior explicit:

- `tests/test_dependents_integrity.py` tests `_rebuild_dependents()` and `verify_dependents()`, including:
  - empty networks
  - premises-only networks
  - single dependencies
  - outlist dependencies
  - both antecedent and outlist edges
  - clearing stale entries
  - detection of extra and missing dependents
  - mutation paths such as `add_node`, `retract`, `assert_node`, `add_justification`, `supersede`, `challenge`, `defend`, `convert_to_premise`, and `add_nogood`
- `tests/test_dangling_dependents.py` tests the dangling-dependent guard in `_propagate`:
  - it mutates `net.nodes["a"].dependents.add("nonexistent")`
  - it verifies propagation logs warnings instead of crashing with `KeyError`
  - it verifies valid dependents still propagate even when stale IDs are present

That confirms `.dependents` is a real production internal index, not a test-only artifact.

## What is still missing

The observations do not include:

- The exact production-scoped grep command or path scope, so the exact reason it returned zero is not provable
- Full contents of `reasons/api.py`, `reasons/cli.py`, and `reasons/pg.py`, so some alias semantics are inferred rather than confirmed
- The definition of `_find_dependents` in `reasons/pg.py`; only usages at `:564`, `:714`, and `:2095` are visible
- The serialization/deserialization code that turns `Node.dependents` into dicts consumed by CLI/API functions

## Topics to Explore

- [file] `reasons/network.py` — Inspect `_rebuild_dependents`, `verify_dependents`, and propagation paths to see exactly where the reverse index is mutated or validated.
- [function] `reasons/network.py:_propagate` — The dangling-dependent tests target this path; verify how stale `.dependents` entries are skipped and logged.
- [file] `reasons/__init__.py` — Confirm how `Node.dependents` is declared, serialized, and reconstructed in the dataclass model.
- [file] `reasons/pg.py` — Examine `_find_dependents` and `list_nodes(..., has_dependents=...)` to compare PostgreSQL backend behavior with the in-memory `Network` index.
- [general] `production-grep-scope` — Reproduce the zero-match production-scoped grep and identify whether the miss came from path filtering, pattern choice, or generated-file exclusion.

## Beliefs

- `node-dependents-is-dataclass-field` — `Node.dependents` is declared as a set-valued dataclass field at `reasons/__init__.py:38`.
- `dependents-is-rebuilt-from-justifications` — `Network._rebuild_dependents()` clears `.dependents` and repopulates it from antecedents and outlists at `reasons/network.py:27-42`.
- `verify-dependents-detects-extra-and-missing-edges` — `Network.verify_dependents()` compares the live reverse index against justification-implied edges and reports extra dependents at `reasons/network.py:44-66`.
- `dependents-is-not-a-storage-column-in-observed-schema` — The observed `Storage` schema in `reasons/storage.py` defines no `dependents` column, so the reverse index is derived state.
- `getattr-dependents-search-misses-real-usage` — The `getattr(... "dependents")` search found zero matches while direct attribute and serialized dict usages appear throughout production code.
