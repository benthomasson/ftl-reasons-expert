---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Determine what the `visible_to` argument threads through and whether it can accidentally re-introduce matched IDs

## What `visible_to` does

`visible_to` is an access-tag allow-list checked by `_is_visible` in `reasons/api.py:36`:

- It reads `node.metadata.get("access_tags", [])`.
- A node with no `access_tags` is always visible.
- Otherwise every access tag on the node must be present in `visible_to`.

So `visible_to=None` means “do not enforce access filtering” in every observed guard, because the checks are written as:

```python
if visible_to is not None and not _is_visible(node, visible_to):
```

## What it threads through

The observed public API functions accept `visible_to` and pass it into internal helpers, then explicitly check the target node:

| Function | `visible_to` flow |
|---|---|
| `get_status` (`reasons/api.py:782`) | passed to helper at `reasons/api.py:801`; checked at `reasons/api.py:814` |
| `show_node` (`reasons/api.py:942`) | passed at `reasons/api.py:951`; checked at `957`; raises `PermissionError` at `959` |
| `explain_node` (`reasons/api.py:1104`) | passed at `1113`; checked at `1118`; raises at `1120` |
| `trace_assumptions` (`reasons/api.py:1126`) | passed at `1136`; target checked at `1141`; premises additionally filtered at `1146-1147` |
| `trace_access_tags` (`reasons/api.py:1151`) | passed at `1161`; checked at `1165`; raises at `1167` |
| `export_network` (`reasons/api.py:1886`) | accepts `visible_to`; body not shown in the observations |

`trace_assumptions` is the clearest example of threading beyond a single node check:

```python
if visible_to is not None:
    premises = [
        p for p in premises
        if p in net.nodes and _is_visible(net.nodes[p], visible_to)
    ]
```

at `reasons/api.py:1146-1147`. That means the target node is checked, and the returned premises are also filtered by visibility.

`visible_to` is not persisted and does not rewrite the network. It is a per-call read-time filter.

## Does it accidentally re-introduce matched IDs?

The observed matched-ID search pipeline in `reasons/api.py:3290-3348` does **not** show `visible_to` or `_is_visible`:

- `matched_ids` comes from `_regex_search`, `_or_search`, `_fts_search`, or `_substring_search` (`3290-3298`).
- `out_ids` is built at `3321`.
- `matched_ids` is later filtered/mutated at `3325` and by `_filter(matched_ids)` at `3328`.
- Then it is sorted, paginated, and returned via `_format_names_only(matched_ids, set())` at `3348`.

So the main issue is not that a visibility filter re-introduces IDs; the observed search pipeline appears not to apply `visible_to` at all. If a hidden node is returned by `_fts_search` or `_regex_search`, nothing in the shown matched-ID block removes it by access tag.

There is one ordering hazard worth checking: `out_ids` is computed at `reasons/api.py:3321` **before** later `matched_ids` filtering at `3325-3328`. The final return at `3348` uses `matched_ids`, not `out_ids`, so the shown return path does not obviously leak through `out_ids`. But if `out_ids` is used elsewhere after `3328`, it would bypass any later filtering. The observations do not include lines `3300-3350` in enough detail to prove that it does not.

Also, `ask()` in `reasons/ask.py` does not accept `visible_to` in its signature, and the first 400 lines show no visibility plumbing. That means any belief search performed through `ask()` cannot enforce `visible_to` unless a lower layer does so. Given the observed search pipeline, that is a real access-control gap rather than an accidental re-introduction of already-filtered IDs.

The `matched_ids` in `reasons/repair.py` are a separate mechanism: LLM-proposed IDs filtered to `valid_ids` at `reasons/repair.py:147-164` and appended to antecedents at `339-348` and `587-601`. The observations show no `visible_to` usage in `repair.py`, so visibility is not threaded into repair matching.

## Bottom line

`visible_to` threads through read/display/export API functions and is enforced by `_is_visible` against `node.metadata["access_tags"]`. It does not appear in the observed search/matched-ID pipeline or in `ask()`. The observed final search return uses the post-filtered `matched_ids`, so it does not show a re-introduction bug; the bigger risk is that search and ask paths never apply `visible_to`. The `out_ids` ordering at `reasons/api.py:3321` and the exact `_filter`/search function body should be inspected to rule out a secondary escape path.

## Topics to Explore

- [file] `reasons/api.py` — Inspect lines `3290-3350` to confirm whether the search function accepts `visible_to`, what `out_ids` is used for, and whether `_filter` is tag filtering or access filtering.
- [function] `reasons/api.py:_is_visible` — Confirms the exact access-tag subset semantics and that it reads `node.metadata`, not the `node_tags` table.
- [function] `reasons/ask.py:ask` — Check how belief search is invoked from `ask()` and whether any lower-level call can receive visibility tags.
- [file] `reasons/storage.py` — Compare how `access_tags` are stored in `metadata_json` versus the `node_tags` rows prefixed with `access:` during `Storage.save`.
- [general] `access-control-threading` — Trace every caller of `visible_to`-accepting API functions and every caller that omits it, especially CLI/ask/repair paths.

## Beliefs

- `visible-to-is-subset-allowlist` — `_is_visible` returns true only when every node `access_tags` entry is contained in `visible_to`; nodes with no access tags always pass.
- `visible-to-none-disables-access-checks` — Every observed access check is guarded by `visible_to is not None`, so omitting `visible_to` bypasses visibility filtering.
- `visible-to-threads-through-read-apis` — `get_status`, `show_node`, `explain_node`, `trace_assumptions`, `trace_access_tags`, and `export_network` accept `visible_to`; `trace_assumptions` also filters returned premises at `reasons/api.py:1146-1147`.
- `search-matched-ids-do-not-use-visible-to` — The observed `matched_ids` pipeline at `reasons/api.py:3290-3348` contains no `visible_to` or `_is_visible` reference.
- `ask-has-no-visible-to-parameter` — The `ask()` signature in `reasons/ask.py` does not accept `visible_to`, so it cannot directly pass caller access tags into belief searches.
