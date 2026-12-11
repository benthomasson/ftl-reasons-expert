---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Function: export_markdown in reasons/api.py

## `export_markdown` — Explanation

### 1. Purpose

Public API entry point that renders the current belief network as `beliefs.md`-compatible markdown. It exists so CLI tools, LangGraph agents, and scripts can obtain the markdown **without dealing with `Storage` lifecycle** (open/load/save/close, cache) or knowing whether the backing store is SQLite or PostgreSQL. It is a thin adapter that:

1. Loads the network (SQLite) or reconstructs it from an `export_network` dict (PostgreSQL), and
2. Applies an optional visibility filter (`visible_to`) before delegating to the real renderer, `reasons.export_markdown.export_markdown`.

The actual markdown formatting is entirely in the imported `_export`. This wrapper only handles fetching, filtering, and backend parity.

### 2. Contract

**Preconditions**
- Either `db_path` points to a valid RMS SQLite database, **or** `pg_conninfo` is set and `domain_id`/credentials are valid.
- `visible_to`, when given, is a list of access-tag strings; a node is exposed iff all of its `metadata["access_tags"]` are subset of `visible_to` (see `_is_visible`).
- The shared `Network` object returned by `_with_network` is **read-only**. The function does not request a write lock (`_with_network(db_path)` defaults to `write=False`) and never mutates node/justification/truth state.

**Postconditions**
- Returns a `str` containing markdown valid for the `beliefs.md` format.
- DB content is unchanged; the in-process `_network_cache` may be populated (read-only path) as a side effect.
- With `visible_to` set on SQLite: only visible nodes are present in `filtered.nodes`; nogoods are kept only if **every** listed node is visible; repos/meta are carried over by reference.

**Invariants**
- `network.nodes` in the filtered view contains only nodes passing `_is_visible`.
- The nogood filter is **stricter** than the node filter: a nogood is dropped entirely if any of its nodes are hidden, even if the visible ones would be fine.
- Justification antecedents/outlists are **not** re-filtered — a visible node's justifications may still reference hidden node IDs.

**Assumptions not enforced by types**
- `net.nodes` is a `dict` keyed by `id`; `net.nogoods` is a list of `Nogood`; `net.repos` is a mapping; `net.meta` is a dict.
- Each `node.dependents` is a `set` (the code calls `.add`).
- In the PG branch, `export_network` returns dict entries whose keys align with `Node`/`Justification`/`Nogood` attribute names as used here. `supporting_justification`, `text_hash`, `created_at`, `updated_at`, `reviewed_at`, `verified_at`, `retracted_at` are **not** carried over.
- The `_export` function does not mutate its input network — otherwise it corrupts the cached `Network` reused by other calls.

### 3. Parameters

| Name | Type | Meaning | Edge cases |
|---|---|---|---|
| `visible_to` | `list[str] \| None` | Access-tag whitelist. `None` means "no filtering". | `[]` (empty list) is **not** equivalent to `None`: it hides every node that has any access tag, and keeps untagged nodes. A node needs *every* tag in its list to be in `visible_to`. |
| `db_path` | `str` | Path to SQLite DB. Ignored when `pg_conninfo` is set. Default `"reasons.db"`. | Missing DB → error raised by `Storage(...).load()` inside `_with_network`. |
| `pg_conninfo` | any (DSN-like) | If truthy, dispatch to the PG backend via `export_network(..., pg_conninfo=..., ...)`. | `visible_to` still applies — it is forwarded to `export_network` which filters server-side. |
| `domain_id` | anything | Passed through to `export_network`/PG `PgApi`. Meaningful only in PG mode. | Ignored on SQLite. |

There is no `repos` parameter here — repositories are read from `net.repos` (SQLite) or `data["repos"]` (PG), and passed down to `_export`.

### 4. Return Value

- **Always**: a `str`.
- The string is the markdown produced by `_export(net, repos=...)`. This function does not inspect or wrap it.
- The caller must handle **exceptions**, not a sentinel value — the function never returns an error indicator. All failure modes are exceptions (see §7).

### 5. Algorithm

**Step 0 — lazy import**
```python
from .export_markdown import export_markdown as _export
```
Deferred so that importing `reasons.api` does not pull in the markdown renderer at module load.

**Step 1 — fork on backend**

*PostgreSQL branch (`pg_conninfo` truthy):*
1. `data = export_network(visible_to=visible_to, pg_conninfo=..., domain_id=...)` — a dict from `PgApi.export_network`.
2. Allocate `Network()` and, for each `nid, ndata` in `data["nodes"]`:
   - Build `Node(nid, text)` and set `truth_value, source, source_url, source_hash, date, metadata`.
   - Reconstruct each `Justification(type, antecedents, outlist, label)` and append.
   - Insert into `net.nodes`.
3. **Rebuild the reverse index**: for each node, for each justification antecedent / outlist member, `net.nodes[that_id].dependents.add(nid)` — this recreates the `dependents` set that `Network` normally maintains on add/load.
4. Append `Nogood(id, nodes, discovered, resolution)` for each `data["nogoods"]`.
5. Take `repos = data.get("repos", {})`; if `data["meta"]` is truthy, set `net.meta = dict(meta)` (shallow copy).
6. `return _export(net, repos=repos)`.

*SQLite branch:*
1. `with _with_network(db_path) as net:` — loads from cache or disk, read-only.
2. If `visible_to is not None`:
   - Build `filtered = Network()`; iterate all nodes and copy those where `_is_visible(node, visible_to)` is true **by reference**.
   - Copy `nogoods` filtered by "all listed nodes present in `filtered.nodes`".
   - Copy `repos` and `meta` by reference.
   - `return _export(filtered, repos=filtered.repos)`.
3. Otherwise `return _export(net, repos=net.repos)` — delegating on the cached network object itself.

**Step 2 — delegated rendering**: all markdown generation lives in `_export`; the wrapper simply hands it a `Network` and `repos`.

Note the **duplication** with `export_card` — it performs an almost identical PG rebuild/filter dance.

### 6. Side Effects

- **No DB writes.** `_with_network(db_path)` without `write=True` only reads; if the network is not cached it caches `(mtime, network)` for later read-only calls.
- **No filesystem writes; no external calls** other than (in PG mode) the `PgApi.export_network` round trip.
- **Shared mutable state risk**: in the SQLite branch with `visible_to`, `filtered.nodes[nid] = node` shares `Node` objects with the cached `net`. If `_export` ever mutated `node.dependents` or `node.justifications`, it would silently corrupt the cached network reused by other API calls. The implementation relies on `_export` being read-only.
- **Implicit repo/meta aliasing**: `filtered.repos = net.repos` and `filtered.meta = net.meta` share the same objects — again a mutation hazard for downstream code.

### 7. Error Handling

- **No try/except inside this function.** Exceptions propagate to the caller.
- On SQLite: `Storage(db_path).load()` inside `_with_network` will raise if the DB file is missing or corrupt.
- On PG: connection/auth/query errors from `PgApi.export_network` propagate.
- If `_export` fails (e.g., rendering bug, broken invariant on a `Nogood`) the exception propagates with no wrapper context.
- If `net.nodes[...]` is missing during dependents rebuild in the PG branch (`if ant_id in net.nodes`), the missing reference is **silently skipped** — a dangling antecedent does not raise but also does not appear in any `dependents` set.

### 8. Usage Patterns

Typical callers:
- `publish_hf(...)` calls `export_markdown(visible_to=visible_to, **backend)` to write `beliefs.md` to a HuggingFace repo.
- CLI `reasons export --format markdown` style commands.
- MCP server tools that return markdown to clients.

Caller obligations:
1. **Do not mutate the returned network indirectly** — none is exposed, but if you build on this pattern, treat node objects as shared with the cache.
2. **Do not assume hidden content is fully scrubbed.** `visible_to` hides whole nodes but *does not* strip antecedent/outlist ID references from visible nodes' justifications. If leaking hidden IDs is a problem, filter at the caller or produce an `export_network` first (which includes tag metadata) and post-process.
3. **`visible_to=[]` is not "everything visible"** — it is stricter than `None`. Use `None` for "no filter".
4. Provide a working DB path or PG connection; this function does no existence checks before delegating.

### 9. Dependencies

- `reasons.export_markdown.export_markdown` — the actual renderer (`_export`).
- `reasons.api.export_network` — used only in PG mode to fetch + filter server-side.
- `reasons.Node`, `reasons.Justification`, `reasons.Nogood`, `reasons.network.Network` — lazily imported to rebuild the network from the PG dict.
- `reasons.api._with_network` — SQLite load/cache context manager.
- `reasons.api._is_visible` — the tag-based visibility predicate.

---

## Topics to Explore

- [file] `reasons/export_markdown.py` — The renderer behind `_export`; determines whether `dependents`, antecedents, and outlists are actually used, which matters for the shared-node-object hazard.
- [function] `reasons/api.py:_is_visible` — The access-tag rule (`all(tags ⊆ visible_to)`) that drives both SQLite and, indirectly, PG filtering.
- [function] `reasons/api.py:export_network` — The dict shape that the PG branch of `export_markdown` consumes; useful to see which fields (like `supporting_justification`, timestamps) are lost in the reconstruction.
- [file] `reasons/pg.py` — `PgApi.export_network` semantics: how `visible_to` filtering and `domain_id` are applied server-side.
- [general] `access-tag-filtering-parity` — Whether node-level and nogood-level filtering behave identically across the SQLite and PostgreSQL backends, and whether antecedent IDs of hidden nodes leak through the markdown output.

---

## Beliefs

- `export-markdown-is-read-only` — `export_markdown` never opens the SQLite store with `write=True` and never mutates node truth values, justifications, or nogoods.
- `export-markdown-requires-all-tags-to-be-visible` — Through `_is_visible`, a node is only exported when every tag in `metadata["access_tags"]` is present in `visible_to`; untagged nodes are always visible.
- `export-markdown-pg-path-rebuilds-dependents` — In PostgreSQL mode, the reverse `dependents` index is recomputed from justifications/outlists of the export dict rather than read from the export payload, and dangling references are silently skipped.
- `export-markdown-shallow-copies-nodes` — The SQLite `visible_to` branch inserts the same `Node` objects from the cached network into `filtered.nodes`, so `_export` must not mutate them.
- `export-markdown-drops-partitioned-nogoods` — A nogood is dropped from the filtered output if **any** of its listed nodes is not visible, rather than being partially emitted.
- `export-markdown-does-not-sanitize-antecedents` — Visible nodes retain justification antecedents/outlists that reference hidden node IDs, so `visible_to` hides nodes but can still leak their IDs through justification references.
