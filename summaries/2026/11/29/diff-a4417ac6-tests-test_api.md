---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Diff: tests/test_api.py (a4417ac6)

## Step 1: Relevance Check

The diff adds a new test method `test_adds_dependent_beliefs_in_order` to the `TestMergeNetworks` class in `tests/test_api.py`. The current file content is truncated before reaching `TestMergeNetworks`, but the diff context (line numbers ~637+) confirms this class exists later in the same file, and nothing in the visible content suggests the class or test has been removed or renamed. The imports (`from reasons import api`) and fixture structure are consistent with the current file. This diff is **still relevant**.

## Step 2: Extract Beliefs

The commit message tells us the *why*: this test was added to verify that when `merge_networks` imports dependent beliefs from a remote network, it adds them in **topological order** (dependencies before dependents). The test constructs a chain `c → b → a`, exports from a second DB, and merges into the first DB. The critical assertion is that after merge, node `c` has `truth_value == "IN"` rather than `"OUT"` — which would only be the case if its support `b` (and transitively `a`) already existed when `c` was added. This locks in an invariant: naive insertion in arbitrary/export order would break truth propagation for supported nodes.

The test also documents the shape of the `merge_networks` return value (`result["added"]`) and confirms that `export_network` output round-trips through JSON into `merge_networks`.

## Beliefs

- `merge-networks-requires-topological-insertion` — `merge_networks` must insert imported nodes in dependency (topological) order so that SL/supported nodes are added after the nodes they depend on, otherwise their truth values would be computed as OUT.
- `merge-networks-produces-added-count` — `merge_networks` returns a result dict whose `"added"` key counts newly inserted nodes (e.g., `3` for a, b, c imported into a DB that only has the shared premise).
- `add-node-sl-produces-in-truth-value` — `add_node(id, text, sl=...)` creates a supported (SL) node whose `truth_value` is `"IN"` when its supports are IN at insertion time.
- `export-network-is-merge-networks-compatible` — `export_network` output can be JSON-serialized to a file and passed to `merge_networks(file_path, db_path=...)`, with dependency structure preserved across the round-trip.
- `merge-networks-resolves-shared-nodes` — When both networks contain the same node (e.g., `shared` premise), `merge_networks` resolves it according to strategy (e.g., `"newest"`) rather than duplicating it, and does not count it in `"added"`.

## Maintenance Signals

No maintenance signals detected. The observations tooling failed to retrieve the implementation bodies of `merge_networks`, `add_node`, or `export_network`, so no existing beliefs could be corroborated or contradicted directly. The added test is purely additive and asserts behavior (topological ordering, `added` count, IN truth value) that should remain stable unless the merge algorithm itself changes.
