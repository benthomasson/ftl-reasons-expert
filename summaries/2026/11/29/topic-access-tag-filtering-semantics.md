---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Clarifies the distinction between `visible_to=None`, `visible_to=[]`, and non-empty tag lists across API call sites.

## Clarifying `visible_to` Semantics Across the Call Sites

The observations show two visibility predicates at work — `reasons.pg.PgApi._is_visible` (implied by the guards in `reasons/pg.py`) and `reasons.api._is_visible` (defined near the top of `reasons/api.py`) — but they follow the same contract. The crucial distinction between the three argument forms is **not** truthiness; it is identity against `None`.

### The predicate (`reasons/api.py:_is_visible`)

```python
def _is_visible(node, visible_to: list[str]) -> bool:
    tags = node.metadata.get("access_tags", [])
    if not tags:
        return True                      # untagged ⇒ always visible
    visible_set = set(visible_to)
    return all(t in visible_set for t in tags)   # tags ⊆ visible_to
```

Two consequences drive everything below:

1. A node with no `access_tags` is visible **regardless** of `visible_to`.
2. A tagged node is visible only when **every** tag is present in `visible_to` (subset relationship, not intersection / not "any match").

### The three modes

| `visible_to` | Guard behavior | Predicate result for tagged node | Predicate result for untagged node | Meaning |
|---|---|---|---|---|
| `None` | `_is_visible` is **never called** (guarded by `is not None`) | n/a | n/a | **No filter at all** — full/priviledged graph view |
| `[]` | `_is_visible` **is called** | `set([])` is empty ⇒ `all(...)` is `False` ⇒ **hidden** | `not tags` ⇒ `True` ⇒ **visible** | **Public-only view** (only untagged nodes) |
| `["finance", "hr"]` | `_is_visible` **is called** | visible iff tags ⊆ {finance, hr} | visible | **Scoped caller** with a set of granted tags |

So `visible_to=[]` and `visible_to=None` are **not** interchangeable: `None` means "don't check," `[]` means "check and grant nothing." An anonymous caller that passes `[]` sees exactly the untagged/public beliefs and nothing else.

### Why every guard uses `is not None`

The grep of 35 sites (see `find_visible_to_none_checks`) shows **no** truthiness checks like `if visible_to:` or `if not visible_to`. Every gate is one of two inverse forms:

- Forward: `if visible_to is not None and not self._is_visible(...)` — `pg.py:666, 696, 775, 986, 1102, 1309, 1361, 1849, 2157, 3446, 3581`; `api.py:814, 957, 1118, 1141, 1165, 2983, 3024, 3537`
- Inverse: `if visible_to is None or _is_visible(...)` — `api.py:1941, 1954`
- Param/needs-filter: `if visible_to is not None:` — `api.py:1146, 2669, 2739, 3162, 3225`; `pg.py:1200, 1411`

That consistency is what makes `[]` a first-class, strict filter. If any site had used `if visible_to:`, an empty list would silently degrade to "no filter" and leak tagged beliefs. The code deliberately avoids that.

A related subtlety: `api.py:2976` (`needs_filter = visible_to is not None or not include_out`) shows the filter pipeline can still run when `visible_to is None` — because `include_out=False` is an orthogonal pruning condition applied during neighbor expansion. So "no access filter" does not mean "no filtering."

### Error semantics differ by function class

The same `visible_to` argument produces different failure behavior:

- **Raises `PermissionError`** — targeted reads: `show_node` (`api.py:814`), `explain_node` (`api.py:1118`), `trace_assumptions` (`api.py:1141`), `trace_access_tags` (`pg.py:2157`, `api.py:1165`). Also confirmed by `tests/test_access_tags.py::test_show_node_raises_on_forbidden` and `test_explain_raises_on_forbidden`. `pg.py:2160` interpolates `{visible_to}` into the error string, so `[]` produces `"not in []"` — a clear signal that the caller granted zero tags.
- **Filters silently** — collection reads: `list_nodes`, `search` (`pg.py:775`, `api.py:2983/3024`), `lookup` (`pg.py:986`), `get_status` (`pg.py:666`), `compact` (`pg.py:1849`), `export_network` (`pg.py:1361`), `list_negative` (`pg.py:1102`), `list_gated` (`pg.py:1309`). These simply drop invisible entries.

This means `visible_to=[]` in `list_nodes` returns a non-error empty-or-public result, while the same argument in `show_node` raises. Treat them as different contracts.

### Propagation across the PG boundary

`pg.py:1200–1207` and `pg.py:1411` show that when `visible_to is not None`, the raw list is appended to query params via `json.dumps(visible_to)`. That means:

- `[]` is transmitted as `[]` to the SQL layer — it does **not** get dropped. The "public-only" semantics survive the round-trip.
- `None` is simply not added to params, so the SQL query has no filter clause.

The same `is not None` discipline appears in nogood filtering at `pg.py:1868` (`not all(n in visible_ids for n in nodes)`) and in the recursive explain walk at `pg.py:3446`/`3581` — so restricted antecedents cannot leak out through `explain_node` even though the recursion walks the whole chain.

### Two separate tag systems in `api.py` — don't conflate them

`api.py` has a **second** tag mechanism that is unrelated to `visible_to`:

- `_is_visible` reads `node.metadata["access_tags"]` — the access-control system, with **"all tags required"** (subset) semantics.
- `_filter_by_tags` (near the top of `api.py`) reads the `node_tags` SQL table populated from `metadata["tags"]` — a **user filter** system with **"AND across filter groups, OR within values"** semantics per its docstring.

A node may appear in `node_tags` (via the `"tags"` key written at `storage.py` save time) without having `access_tags`, and vice versa. Only `access_tags` participate in `visible_to` decisions.

### What the observations do **not** cover

- `reasons/cli.py` — only 300 of 4,192 lines are shown and no `visible_to` call site appears. It's unclear whether the CLI exposes a `--as`/`--visible-to` flag or always runs with the API default (`None`). If it defaults to `None`, the CLI is effectively a privileged client.
- `reasons/mcp_server.py` — the shown tools (`search`, `show`, `explain`, `list_beliefs`, `add`, `retract`, etc.) accept **no** `visible_to` parameter, so every MCP call runs with `visible_to=None`. This is a notable architectural gap: an untrusted MCP consumer currently gets unfiltered access unless the underlying DB is themselves scoped.
- The exact body of `PgApi._is_visible` is inferred from call sites, not shown; it *should* match the `api.py` version, but the observation set doesn't include its definition.
- Whether `visible_to=[]` is treated specially anywhere in `propose_update` / LLM-backed paths (lines 3162/3225 append to params but the surrounding function is not visible).

## Topics to Explore

- [file] `reasons/api.py` — Read the full `_is_visible` definition and the `show_node`, `search`, `list_nodes`, and `explain_node` bodies to confirm the raise-vs-filter split
- [function] `reasons/api.py:_is_visible` — The single predicate that every "subset" visibility rule funnels through; verify it matches the PG-side implementation
- [function] `reasons/pg.py:_expand_neighbors` — Shows how `visible_to` interacts with `include_out` (`needs_filter`) during graph traversal
- [general] `mcp-access-control-gap` — MCP tools don't expose `visible_to`; determine whether that's intentional (DB-scoped) or a leak
- [file] `tests/test_access_tags.py` — Full test suite documents intended semantics (`visible_to=[]` behavior is not directly tested, worth checking)

## Beliefs

- `_is-visible-returns-true-for-untagged-nodes` — `_is_visible` in `reasons/api.py` returns `True` for any node without `access_tags`, regardless of the `visible_to` argument's contents.
- `visible-to-empty-list-hides-all-tagged-nodes` — Because `all(t in set([]) for t in tags)` is always `False` for non-empty `tags`, `visible_to=[]` filters out every node that has `access_tags`.
- `visibility-guards-require-identity-comparison` — Every visibility guard in `reasons/api.py` and `reasons/pg.py` uses `is not None` (or the inverse `is None`), never truthiness, so `[]` remains a strict filter rather than falling through to unfiltered access.
- `show-node-raises-on-forbidden-but-list-does-not` — `show_node`/`explain_node`/`trace_assumptions` raise `PermissionError` on invisible nodes, while `list_nodes`/`search`/`lookup`/`get_status` silently omit them.
- `pg-backend-preserves-empty-list-as-json-array` — `PgApi.list_recent`/`export_network` append `json.dumps(visible_to)` only when `visible_to is not None`, transmitting `[]` literally so the public-only semantics survive the SQL round-trip.
