---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: How and where `Network` objects are written back to disk after CLI mutations (e.g., `save_network` or equivalent not visible in the excerpts)

# How `Network` Objects Are Persisted to Disk

## The short answer

There is **no `save_network` function**. Persistence is performed by `Storage.save(network)` defined at `reasons/storage.py:223`. The only non-test call site visible in the observations is `reasons/api.py:149`, where `self.store.save(self.network)` is invoked. The CLI (`reasons/cli.py`, imports only `api` from the local package) therefore mutates a `Network` through the API layer, and that API layer is responsible for invoking `Storage.save`.

The `Network` class itself (`reasons/network.py:17`) has **no I/O methods** — it is a pure in-memory data structure holding `nodes`, `nogoods`, `repos`, `log`, and `meta`.

## The call chain (as far as the observations show)

```
reasons/cli.py  ──►  reasons/api.py  ──►  reasons/storage.py:Storage.save(network)
     (argparse)            (line 149:                    (line 223)
                            self.store.save(self.network))
```

1. **CLI layer** — `reasons/cli.py` imports `argparse`, `json`, `os`, `sys`, `pathlib.Path`, `importlib.metadata.version`, and `api`. It does **not** import `Network`, `Storage`, or any persistence primitive directly. All mutations flow through the `api` module.

2. **API layer** — `reasons/api.py:149` contains `self.store.save(self.network)`. This is the persistence hook. The exact enclosing method name is **not visible** in the excerpts, but the pattern (`self.store.save(self.network)`) shows an `Api` (or similar) object holds a `Storage` instance (`self.store`) and an in-memory `Network` (`self.network`), and calls save after a mutation.

3. **Storage layer** — `reasons/storage.py:223` `def save(self, network: Network) -> None:` is the actual disk-write implementation.

## What `Storage.save()` actually does (`reasons/storage.py:223`)

The strategy is a **full clear-and-rewrite inside a single SQLite transaction**:

- The whole method is wrapped in `with self.conn:` (line 226), so a mid-write exception rolls the database back to its prior state.
- **External-table snapshot first** (lines 228–235): the method reads the current `node_tags` and `node_sources` rows into Python lists. These two tables can be written *directly* by `add_tags()` / `add_source()` without going through the in-memory `Network`, so the snapshot preserves any rows the in-memory graph doesn't know about. The comment on line 227–230 states exactly this.
- **Clear phase** (lines 237–249): deletes from `node_tags`, `node_sources`, `justifications`, drops `nodes_fts` and recreates it, then empties `nodes`, `nogoods`, `repos`, `propagation_log`, and `network_meta`.
- **Repopulate phase** (starting line 251): iterates `network.nodes.values()` and inserts each node (id, text, truth_value, supporting_justification, source fields, hashes, dates, `json.dumps(node.metadata)`), inserts its FTS row, then inserts each `Justification` in `node.justifications` with JSON-encoded antecedents/outlist and `content_hash`.
- **Sync secondary tables** (around line 279+): derived `node_tags` (from `metadata["access_tags"]` and `metadata["tags"]`) and `node_sources` (from `node.source` / `node.source_url` / `node.source_hash` and metadata) are re-inserted from the in-memory graph.

The excerpt cuts off partway through the `node_sources` insertion (line 300 of a 499-line file), so how `nogoods`, `repos`, `propagation_log`, and `network_meta` get repopulated is not directly visible — but the symmetry with the DELETE phase makes it near-certain that they follow the same pattern from `network.nogoods`, `network.repos`, `network.log`, and `network.meta`.

## What the observations do *not* show

- **Which API method contains line 149.** We can't tell whether save is invoked per-mutation (e.g., at the end of `add_node`, `retract`, `accept_proposal`), or via a single `commit()`/`save()` entry that the CLI calls explicitly.
- **Whether CLI calls an API getter that triggers save lazily**, or whether save is synchronous inside each mutating API method. The line `self.store.save(self.network)` is the only evidence of *where* save is called, not *when*.
- **The remainder of `Storage.save`** (lines 300–~350 of the file) — specifically the writes for `nogoods`, `repos`, `propagation_log`, and `network_meta`, including how `network.meta` (schema_version, project_name, updated_at) is persisted.
- **`Storage.load`** (referenced by the excerpt at line 464: *"Load network metadata — persisted counter takes priority"*) — needed to understand the round-trip, but not shown.
- **`find_storage_save_load_functions` returned 0 matches**, which is inconsistent with the visible `def save(...)` in the raw content. That search appears to have been misconfigured; rely on the raw `read_storage_persistence_layer` output instead.

In short: the *where* is `reasons/storage.py:223` via `reasons/api.py:149`; the *mechanism* is a full, atomic, snapshot-preserving clear-and-rewrite; the *trigger* (which API method calls line 149, and on which mutations) is **not** visible in the excerpts.

## Topics to Explore

- [file] `reasons/api.py` — Locate the enclosing method of line 149 (`self.store.save(self.network)`); this is the actual "commit point" every CLI mutation must reach, and it determines whether saves are per-mutation or batched.
- [function] `reasons/storage.py:Storage.save` — Read past line 300 to see how `nogoods`, `repos`, `propagation_log`, and `network_meta` are rewritten from `network.nogoods`, `network.repos`, `network.log`, `network.meta`.
- [function] `reasons/storage.py:Storage.load` — The inverse of `save`; needed to understand round-trip fidelity (node IDs, justification rowids, meta precedence at ~line 464).
- [file] `reasons/cli.py` — Confirm which argparse subcommands map to which API mutations and whether any subcommand can mutate state without eventually calling `api.py:149`.
- [file] `reasons/storage.py` — Inspect `add_tags()` / `add_source()` (the methods the save comment says write around the in-memory `Network`); they explain why the snapshot/restore dance in `save` exists.

## Beliefs

- `network-is-in-memory-only` — The `Network` class in `reasons/network.py:17` defines only in-memory collections (`nodes`, `nogoods`, `repos`, `log`, `meta`) and no file or SQLite I/O methods.
- `storage-save-implements-full-rewrite` — `Storage.save` (`reasons/storage.py:223`) does not do incremental updates; it deletes and rewrites every node, justification, FTS row, and secondary-table row inside one `with self.conn:` transaction.
- `api-line-149-is-the-persistence-hook` — The only non-test site that calls `Storage.save` is `reasons/api.py:149` (`self.store.save(self.network)`); the CLI therefore reaches persistence only through the API layer.
- `storage-save-preserves-external-tags-and-sources` — `Storage.save` snapshots `node_tags` and `node_sources` into Python lists before clearing them, specifically because `add_tags()`/`add_source()` write those tables without touching the in-memory `Network`.
- `cli-has-no-direct-persistence-imports` — `reasons/cli.py` imports only stdlib plus `api`; it does not import `Network`, `Storage`, or a `save_network` symbol, so CLI mutations cannot bypass the API's save hook.
