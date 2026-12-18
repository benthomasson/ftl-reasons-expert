---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Sweep every `visible_to` consumer (`check`, `search`, `lookup`, `publish`, `export`, `review`, and the CLI flag handlers in `reasons/cli.py:3382–4135`) to see whether they all agree on what `None` and `[]` mean

# What `None` and `[]` mean to every `visible_to` consumer

## First, a warning about the observations

The grep results in the observations are unusable:

- `all_visible_to_in_reasons.total_count == 0`
- `all_visible_to_in_tests.total_count == 0`
- `visible_to_semantic_conditions.total_count == 0`

Yet the raw dumps of `reasons/api.py` and `reasons/cli.py` contain dozens of literal `visible_to` occurrences. Either the grep pattern was scoped wrong, ran against the wrong tree, or its output was dropped. Do not trust the "0 matches" numbers as evidence that no consumers exist — they contradict the dumps. Everything below is derived from the actual code dumps.

Also, three of the requested consumers — **`check`, `search`, `lookup`** — are **not in the supplied excerpts**:

- `api.py` is truncated at line 2000 of 6702, before `search`/`lookup`/`check_quotes` wrappers appear.
- `cli.py` shows only lines 3382–4135 (the flag *definitions*); the handler bodies that actually turn `args.visible_to` into a list live past line 4135.

So a full sweep is not possible from these observations. What follows distinguishes what is *provable* from what is *missing*.

---

## What we can prove from the dumps

### The single semantic chokepoint: `_is_visible`

`reasons/api.py` defines the only visibility predicate in the codebase:

```python
def _is_visible(node, visible_to: list[str]) -> bool:
    tags = node.metadata.get("access_tags", [])
    if not tags:
        return True                      # untagged nodes are always visible
    visible_set = set(visible_to)
    return all(t in visible_set for t in tags)
```

Note the parameter type: `list[str]`, **not** `list[str] | None`. `_is_visible` cannot accept `None` — it would crash on `set(visible_to)`. Every caller is therefore required to guard with `visible_to is not None` before invoking it. This is a convention, not enforcement.

### The `None` rule (universal across `api.py`)

Every observed consumer in `api.py` uses the same pattern:

```python
if visible_to is not None and not _is_visible(node, visible_to):
```

Used consistently in:

| Function | Behavior on `None` |
|---|---|
| `get_status(visible_to=None, ...)` | Include every node, no access filtering. |
| `show_node(node_id, visible_to=None, ...)` | No `PermissionError` check, node is returned. |
| `explain_node(node_id, visible_to=None, ...)` | No `PermissionError`, all steps emitted. |
| `trace_assumptions(node_id, visible_to=None, ...)` | No `PermissionError`, premises are *not* filtered. |
| `trace_access_tags(node_id, visible_to=None, ...)` | No `PermissionError`, full tag union returned. |
| `export_network(visible_to=None, ...)` | All nodes included; all nogoods included. |

**`None` = "filtering disabled / no caller identity asserted."** That is consistent across every observed consumer.

### The `[]` rule (also consistent — but only by convention)

`_is_visible(node, [])` returns:

- `True` for any node with no `access_tags`.
- `False` for any node that has at least one `access_tags` entry (since `all(t in set() for t in tags)` is `False` when `tags` is non-empty).

So `[]` (or any list that omits a node's tags) means:

> **"The caller holds no access tags; show only untagged/public nodes."**

Do the consumers agree on this? Yes for the ones we can see:

- `get_status` → tagged nodes silently excluded.
- `show_node` → `PermissionError` on any tagged target.
- `explain_node` → `PermissionError` on any tagged target.
- `trace_assumptions` → `PermissionError` on a tagged target; if the target is untagged but its premises are tagged, `premises` is silently reduced to the untagged subset (`premises = [p for p in premises if p in net.nodes and _is_visible(net.nodes[p], visible_to)]`).
- `trace_access_tags` → `PermissionError` on a tagged target.
- `export_network` → tagged nodes dropped; any nogood whose `nodes` list contains a tagged node is dropped entirely (`all(n in net.nodes and _is_visible(net.nodes[n], visible_to) for n in ng.nodes)`).

Two points of friction to note inside `api.py` itself:

1. **Silent drop vs. explicit error.** `get_status` and `export_network` do not signal that tagged nodes were hidden. `show_node` / `explain_node` / `trace_*` raise `PermissionError`. Same `[]` input, two very different disclosure postures — a caller cannot tell from a `get_status` result whether tagged nodes exist.
2. **Coherent but easy to miss in `trace_assumptions`/`export_network`.** Filtering is transitive into premises and nogoods. A node can pass `_is_visible` and yet appear with zero premises, or with no nogoods attached to it — because the *neighbors* are hidden, not the node.

### The `--visible-to` CLI flag surface

The `cli.py` parser block (`reasons/cli.py:3382–4135`) declares `--visible-to` identically on **more than twenty subcommands**, not just the six in the task description:

`status`, `show`, `explain`, `trace-access-tags`, `trace`, `publish`, `export`, `export-markdown`, `export-card`, `check-quotes`, `compact`, `search`, `embed`, `similar`, `lookup`, `cluster-list`, `list-gated`, `report-gated`, `list-negative`.

Every help string is the same sentence:

> "Only show nodes whose access_tags are a subset of these tags."

That is the `_is_visible` rule restated. But the parser declaration alone does **not** prove that each handler actually routes the string into `_is_visible` rather than:

- leaving it as `None` when empty-string is passed (`--visible-to ""`),
- collapsing `"a,b"` into `["a","b"]` vs. leaving the raw string,
- defaulting to `[]` rather than `None` when the flag is absent.

The handlers live past line 4135 and are **not in the observations** — this is the primary gap.

### `review.py` — has no opinion

`reasons/review.py` has no `visible_to` parameter anywhere.

```python
def review_beliefs(nodes, belief_ids=None, model="claude", timeout=300, ...):
```

It consumes whatever `nodes` dict the caller passes to it (typically the output of `export_network(...)`), and it does its own internal filtering only on `belief_ids` by *presence in `nodes`*:

```python
belief_ids = [nid for nid in belief_ids
              if nid in nodes and nodes[nid].get("justifications") ...]
```

Implications:

- **`review` cannot enforce visibility.** It inherits `None`/`[]` semantics only by the corporate discipline of the caller calling `export_network(visible_to=...)` first.
- If a caller passes an unfiltered `nodes` dict plus a `belief_ids` list that names tagged nodes, **the review will happily format and LLM-review tagged content**.
- `format_belief_for_review(node_id, nodes)` looks up antecedents and outlist entries in the same `nodes` dict, so a tagged antecedent of a visible node shows up as `(not found in network)` — which is the same string used for a *genuinely deleted* node. That masks a visibility filter as a data-integrity warning.

### `export_markdown.py` — has no opinion

`reasons/export_markdown.py`:

```python
def export_markdown(network: Network, repos: dict[str, str] | None = None) -> str:
```

It takes a fully materialized `Network` object and walks `network.nodes.values()`. It never looks at `access_tags` and never calls `_is_visible`. Therefore:

- The CLI's `export-markdown --visible-to` **must** filter `network.nodes` *before* handing the network to `export_markdown`. That wiring is in the cli handler body (not observable here).
- Any programmatic caller that does `export_markdown(store.load())` **bypasses visibility entirely**. This is the same failure mode as `review_beliefs`, but worse: `export_markdown` produces a document, not a permission error.
- The nogood section (`for ng in network.nogoods`) is **not even filterable** — `export_markdown` has no hook for it.

### `storage.py` — deliberately ignorant

`reasons/storage.py` (all 516 lines are in the dump) contains **no** occurrence of `visible_to`. `Storage.load()` reads every row from `nodes`, `justifications`, `node_tags`, `node_sources`, `nogoods`, `repos`, `propagation_log` unconditionally. The cache in `_with_network` (`_network_cache[db_path] = (mtime, self.network)`) also caches the *full* network, so every read-only path serializes on the same unfiltered object; visibility only ever enters at the `api.py` layer per call.

That is fine architecturally, but it means: **any new function added to `api.py` that forgets `visible_to is not None` has zero downstream safety net.** `storage.py` will not save you, and `review.py` / `export_markdown.py` will not save you.

### Two independent tag axes that are easy to conflate

`api.py` has two distinct tag-reading paths:

1. `_is_visible(node, visible_to)` — reads `node.metadata["access_tags"]` (a *list*).
2. `_get_node_tags(db_path, node_ids)` — reads the `node_tags` table filtered by key, and `_filter_by_tags` matches `topic:...`, `workflow-status:...` etc.

They are kept aligned only by `Storage.save()`'s sync block, which writes each `metadata["access_tags"]` entry into `node_tags` prefixed as `access:<tag>`, and each `metadata["tags"]` entry verbatim. So:

- `visible_to` filtering hinges on **`metadata["access_tags"]`**, not `node_tags`.
- `--topic`, `--workflow-status`, `--tag` etc. filtering hinges on **`node_tags`**, not metadata.

A row added directly via `add_tags(node_id, ["access:internal"])` writes to `node_tags` but **not** to `metadata["access_tags"]`, so `_is_visible` will **not** see it. That is a real divergence axis between the two "tag" systems, and it means access control and metadata provenance are coupled only through the save cycle.

---

## Verdict on "do they all agree?"

| Consumer | `None` | `[]` | Enforces visibility itself? |
|---|---|---|---|
| `api._is_visible` | N/A (caller must guard) | "deny tagged" | — |
| `api.get_status` | no filter | tagged nodes silently dropped | ✅ |
| `api.show_node` / `explain_node` / `trace_*` | no filter | `PermissionError` on tagged | ✅ |
| `api.export_network` | no filter | tagged nodes + affected nogoods dropped | ✅ |
| `api.search` / `lookup` / `check_quotes` | **(not in dump)** | **(not in dump)** | ❓ |
| `cli.py` flag definitions | untouched by handler | depends on handler parsing | declared, not shown |
| `review.review_beliefs` | no parameter | no parameter | ❌ inherits from caller |
| `export_markdown.export_markdown` | no parameter | no parameter | ❌ inherits from caller (and *only* the argument object) |
| `Storage.*` | no parameter | no parameter | ❌ by design |

**Consistent answer in `api.py`:**
- `None` → filtering disabled.
- `[]` → filtering enabled, caller has no tags, only untagged nodes pass (subsets of the empty set are only the empty set).

**Consumers with no opinion (`review`, `export_markdown`, `Storage`) are not "inconsistent" — they are silent.** The risk is not that they disagree; it is that a caller can forget to pre-filter and these layers will happily emit tagged content.

**The single biggest unresolved question** is whether the `cli.py` handlers default to `None` (correct) or to `[]` (silently hides all tagged nodes on every command without an explicit flag). The parser block does not resolve this; it lives past line 4135.

---

## What's missing from the observations

- The bodies of the `cli.py` `--visible-to` handlers (post-line 4135) that turn `"a,b"` into a list and decide the default for absent/empty flags.
- The `search`, `lookup`, `check_quotes`, `publish`, and `compact` implementations in `api.py` (dump ends at line 2000 of 6702).
- The `reasons/pg.py` (`PgApi`) implementations that receive `visible_to=...` kwargs from `api.py`; whether `PgApi.show_node(visible_to=[])` matches `_is_visible` semantics is unverified.
- Any tests — the "0 matches" from grep is suspect given the codebase grep also returned 0; if it's real, `visible_to` has zero test coverage and the `None`/`[]` split is enforced only by convention.
- The `publish` implementation (probably in a `publish.py` or `huggingface.py` module not surfaced here).
- Whether CLI `--visible-to ""` is rejected, co-erced to `[]`, or co-erced to `None`.

## Topics to Explore

- [function] `reasons/api.py:_is_visible` — The single chokepoint for `None` vs `[]` semantics; confirm every caller guards with `visible_to is not None` before invoking it (it will `TypeError` on `None`).
- [file] `reasons/cli.py` — Lines beyond 4135 contain the handlers that convert `--visible-to` from a string to a list; verify the default for absent flags is `None`, not `[]`.
- [file] `reasons/pg.py` — The Postgres backend receives `visible_to=...` kwargs from `api.py`; verify `PgApi.show_node`, `get_status`, `export_network` mirror `_is_visible`'s behavior exactly.
- [function] `reasons/api.py:export_network` — Only function in the dump that filters both nodes and nogoods; check that `review_beliefs` and `export_markdown` callers route through it.
- [general] `visible-to-test-coverage` — Grep shows zero matches in `tests/`; confirm whether any test asserts `_is_visible(node_with_tags, [])` is `False` and `_is_visible(node_without_tags, [])` is `True`.

## Beliefs

- `_is-visible-returns-true-for-untagged-nodes` — `_is_visible` in `reasons/api.py` returns `True` whenever a node has no `access_tags`, so `visible_to=[]` still admits untagged nodes but rejects every tagged node.
- `none-visible-to-disables-filtering-universally` — Every observed `api.py` consumer (`get_status`, `show_node`, `explain_node`, `trace_assumptions`, `trace_access_tags`, `export_network`) gates its `_is_visible` call on `visible_to is not None`, so `None` means "no filter" and `[]` means "caller holds no tags."
- `review-beliefs-requires-pre-filtered-nodes` — `review_beliefs(nodes, ...)` in `reasons/review.py` takes no `visible_to` parameter and does not call `_is_visible`; visibility is enforced only if the caller passes an `export_network(visible_to=...)` result.
- `export-markdown-requires-pre-filtered-network` — `export_markdown(network, repos)` in `reasons/export_markdown.py` has no `visible_to` parameter and no `access_tags` reference; a direct programmatic call leaks tagged beliefs and every nogood.
- `storage-load-does-not-filter` — `Storage.load()` in `reasons/storage.py` reads every row from `nodes`, `nogoods`, and `node_tags` unconditionally; `_network_cache` stores the full network and visibility is applied per-call in `api.py`.
- `access-tags-live-in-two-places` — `_is_visible` reads `node.metadata["access_tags"]`, while `_filter_by_tags` reads `node_tags` (with `access:` prefix); `Storage.save()` mirrors one into the other, so `add_tags(node_id, ["access:x"])` does not affect visibility until the next save.
