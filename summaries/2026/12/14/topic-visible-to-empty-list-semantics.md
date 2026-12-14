---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Verify whether all API surfaces treat `visible_to=[]` consistently.

# Verifying `visible_to=[]` Consistency

## The core contract: `None` vs `[]`

The helper at `reasons/api.py:36` defines what any `visible_to` value *should* mean:

```python
def _is_visible(node, visible_to: list[str]) -> bool:
    tags = node.metadata.get("access_tags", [])
    if not tags:
        return True
    visible_set = set(visible_to)
    return all(t in visible_set for t in tags)
```

Combined with the ubiquitous guard `if visible_to is not None and not _is_visible(...)`, the intended semantics are:

| `visible_to` | Meaning |
|---|---|
| `None` | No filtering — everything visible |
| `[]` | Empty filter — **only untagged nodes** visible |
| `["finance"]` | Only nodes whose access_tags ⊆ `["finance"]` |

So `visible_to=[]` and `visible_to=None` must **not** be conflated. The guard uses `is not None`, not truthiness, precisely to keep this distinction.

## Surfaces that appear consistent

These read functions all follow the `if visible_to is not None and not _is_visible(...)` pattern from the match list:

- `get_status` — `reasons/api.py:814`
- `show_node` — `reasons/api.py:957`
- `explain_node` — `reasons/api.py:1118`
- `trace_assumptions` — `reasons/api.py:1141`, plus a second filtering pass for premises at `1146-1147`
- `trace_access_tags` — `reasons/api.py:1165`
- `export_network` — `reasons/api.py:1886`

`trace_assumptions` is a good sanity check: it filters both the top-level node (line 1141) and the returned premises (line 1147), each guarded by `is not None`. Both branches are consistent with the empty-list contract.

`test_access_tags.py:TestVisibleTo` covers `visible_to=["finance"]` style filtering thoroughly, but notably **does not include any test using `visible_to=[]`**.

## Surfaces we cannot verify from the observations

The observations only show 30 of 243 `visible_to` matches, so several surfaces that *do* accept the parameter are unverified:

1. **`check_quotes`, `build_wiki`, `embed_nodes`, `similar`** — these are the only functions the empty-list tests actually exercise (`test_check_quotes.py:300,305`, `test_build_wiki.py:704`, `test_embeddings.py:362,446`), yet none of their signatures or bodies appear in the visible match list. Critically, we cannot see whether they guard with `if visible_to is not None:` (consistent) or `if visible_to:` (inconsistent — `[]` would become "no filter"). The tests passing `visible_to=[]` to `api.check_quotes(node_id="tagged", ...)` strongly suggests they *do* expect the "empty hides tagged" semantics, but we can't confirm without their assertions.

2. **MCP server (`reasons/mcp_server.py`)** — every tool shown (`search`, `show`, `explain`, `list_beliefs`, `add`, `retract`, `trace`, `propose_*`, `list_proposals`, etc.) calls into `api.*` without ever passing `visible_to`. That means the MCP surface is implicitly `visible_to=None` for every call. This is not *inconsistent* in the sense of mixing `[]` and `None`, but it means **MCP has no way to express `visible_to=[]`** at all — a gap, not a bug.

3. **CLI (`reasons/cli.py`)** — only `cmd_status` (around line 460 in the excerpt) appears to call `api.get_status(visible_to=_parse_visible_to(args), ...)`. The other commands shown (`cmd_add`, `cmd_retract`, `cmd_assert`, `cmd_what_if`, `cmd_mark_duplicate`, `cmd_mark_superseded`, `cmd_defeat_*`, etc.) do not take a `visible_to` argument. So `visible_to` support in the CLI is narrow and depends on `_parse_visible_to`, whose behavior when the flag is absent is not shown — we can't tell whether the default is `None` or `[]`.

4. **PostgreSQL backend** — every entry point has an `if pg_conninfo: return _pg_dispatch(...)` branch (e.g. `add_node`, `show_node`, `get_status`). `PgApi`'s handling of `visible_to` is not in the observations. Since `_is_visible` is a Python-level predicate over the in-memory `Network`, it's unclear whether `PgApi.show_node(visible_to=[])` even reaches it.

## What we can conclude

- **In the SQLite code path shown**, `visible_to=[]` is consistently treated as "empty filter — only untagged nodes visible" via the `is not None` guard around `_is_visible`.
- **No test in `test_access_tags.py` exercises `visible_to=[]`**, so the empty-list branch is only covered by `test_check_quotes.py`, `test_build_wiki.py`, and `test_embeddings.py` — on functions whose bodies we cannot inspect.
- **The MCP surface and most CLI commands do not expose `visible_to` at all**, so the parameter can't be tested across those surfaces for consistency.
- **`PgApi` visibility behavior is unknown** from the given observations.

## What is missing to fully answer the question

- The bodies of `check_quotes`, `build_wiki`, `embed_nodes`, `similar`, and `_parse_visible_to`.
- The assertion lines of `test_check_quotes.py:300-305`, `test_build_wiki.py:704`, `test_embeddings.py:362,446` — to see whether they assert "tagged node hidden" or merely "untagged node included".
- The remaining ~213 `visible_to` matches in `reasons/api.py`, any in `reasons/pg.py`, and any in `reasons/cli.py`.
- Any test that specifically checks `visible_to=[]` against a tag-bearing node in `get_status`, `show_node`, `export_network`, etc.

Without those, we can confirm the **SQLite read surface shown is internally consistent**, but cannot certify the whole API surface as a whole.

## Topics to Explore

- [function] `reasons/api.py:_is_visible` — The single predicate all SQLite read paths funnel through; confirms `[]` correctly yields "only untagged."
- [function] `reasons/api.py:check_quotes` — Accepts `visible_to` per test usage, but implementation is not in the observations; check whether it guards with `is not None`.
- [function] `reasons/api.py:embed_nodes` — Same gap: tested with `visible_to=[]` but implementation unverified.
- [file] `reasons/pg.py` — Where `_pg_dispatch` sends `visible_to` when `pg_conninfo` is set; unknown whether it honors the empty-list contract.
- [general] `visible-to-empty-list-coverage` — Search for any test asserting `PermissionError` or exclusion with `visible_to=[]` against a tagged node on `get_status`/`show_node`/`export_network`.

## Beliefs

- `visible-to-none-vs-empty-is-load-bearing` — The API distinguishes `visible_to=None` (no filtering) from `visible_to=[]` (hide tagged nodes) using `if visible_to is not None`.
- `is-visible-implements-subset-semantics` — `_is_visible` returns `True` for untagged nodes and requires all of a node's `access_tags` to be in `set(visible_to)`.
- `mcp-surface-omits-visible-to` — No MCP tool in `reasons/mcp_server.py` accepts or forwards `visible_to`, so the MCP surface is effectively always `visible_to=None`.
- `cli-visible-to-support-is-narrow` — Among shown CLI commands, only `cmd_status` via `_parse_visible_to` passes `visible_to` to the API.
- `visible-to-empty-list-tests-are-indirect` — The five tests using `visible_to=[]` live in `test_check_quotes.py`, `test_build_wiki.py`, and `test_embeddings.py`, not in `test_access_tags.py`, and cover functions whose implementations are not in the observations.
