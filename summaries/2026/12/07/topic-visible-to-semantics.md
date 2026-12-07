---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: None vs. `[]` vs. list behavior, subset semantics, untagged passthrough — underspecified in docstrings

# None vs. `[]` vs. list behavior, subset semantics, untagged passthrough

The access-control semantics live almost entirely in one predicate, and the docstrings around it omit the two details that actually matter for callers: **how `None` differs from `[]`**, and **why untagged nodes bypass the filter**.

## The source of truth: `_is_visible`

`reasons/api.py` (near the top of the file, around line 40):

```python
def _is_visible(node, visible_to: list[str]) -> bool:
    """Check if a node is visible given the caller's access tags.

    A node is visible if its access_tags are all contained in visible_to.
    Nodes with no access_tags are always visible.
    """
    tags = node.metadata.get("access_tags", [])
    if not tags:
        return True
    visible_set = set(visible_to)
    return all(t in visible_set for t in tags)
```

Three behaviors are baked into those six lines:

1. **Untagged passthrough.** `node.metadata.get("access_tags", [])` defaults a missing key to `[]`, then `if not tags: return True` short-circuits before any set comparison. A node with **no** `access_tags` is visible under *any* `visible_to` value — including `visible_to=["anything"]` (confirmed by `tests/test_access_tags.py:145 test_list_nodes_untagged_always_visible`).
2. **Subset semantics, not intersection.** `all(t in visible_set for t in tags)` means `node.access_tags ⊆ set(visible_to)`. All tags must be granted; overlapping is not enough. Confirmed by:
   - `tests/test_access_tags.py:151 test_list_nodes_subset_match` — `node=["finance"]`, `visible_to=["finance","hr"]` → visible (superset of the node's tags).
   - `tests/test_access_tags.py:158 test_list_nodes_multi_tag_requires_all` — `node=["finance","hr"]`, `visible_to=["finance"]` → **hidden**; only `visible_to=["finance","hr"]` makes it visible.
3. **`visible_to` must be a real list.** The type annotation is `list[str]` (not `list[str] | None`), and the body immediately does `set(visible_to)`. So `None` cannot reach `_is_visible`. That means **every call site that accepts an optional `visible_to` must resolve `None` before calling `_is_visible`** — and the docstrings do not say so.

## None vs. `[]` vs. list — what we can and cannot confirm

| value of `visible_to` | behavior we can infer | evidence |
|---|---|---|
| omitted / `None` | No filtering — all nodes returned including tagged | `tests/test_access_tags.py:141 test_list_nodes_visible_to_none_shows_all`; `test_show_node_no_filter` at line 187 |
| `[]` | **Ambiguous** — either "no filtering" (if callers use `if not visible_to`) or "empty permission set" (tagged nodes hidden, untagged visible) | Not exercised by any test in the observations; docstrings don't disambiguate |
| `["finance"]` | Only untagged nodes plus nodes whose `access_tags ⊆ {"finance"}` | `test_list_nodes_filters_by_access` at line 130 |
| `["finance","hr"]` | Union — permits nodes tagged with any combination drawn from those two | `test_list_nodes_subset_match`, `test_list_nodes_multi_tag_requires_all` |

The `[]` row is the real gap. `tests/test_access_tags.py` covers `None` (omitted kwarg) and non-empty lists, but **never `visible_to=[]`**. Because `_is_visible` would happily compute `set([])` and return `True` only for untagged nodes, `[]` behaves like "empty permission set" *if* the check reaches `_is_visible` — but a caller guard like `if not visible_to: return all_nodes` would collapse `[]` to `None`. Which one is in place is not visible from the observations; the function bodies for `list_nodes`, `show_node`, `search`, `lookup`, `check` are not included.

## Subset semantics as documented (and mis-documented)

The wording "**access_tags are a subset of visible_to**" appears in **30 places** across `reasons/api.py` and `reasons/cli.py`. The API docstrings at `reasons/api.py:947`, `:1109`, `:1131`, `:1157` all say:

> Raises PermissionError if node's access_tags are not a subset of visible_to.

The other docstrings use work-order language: `reasons/api.py:2824` ("only check nodes whose access_tags are a subset of these"), `:3080` and `:3189` ("only return nodes whose access_tags are a subset"), and the CLI help text mirrors it on dozens of `--visible-to` flags (`reasons/cli.py:3382, 3391, 3418, 3471, 3477, 3678, 3698, 3704, 3714, 3739, 3770, 3783, 3798, 3860, 3868, 3898, 3924, 3950, 3976, 4013, 4135`).

What they **do not** say:

- **Untagged passthrough.** A node with no `access_tags` satisfies "is a subset of visible_to" trivially (empty set is a subset of everything), but the *behavioral* consequence — that it is visible even when `visible_to` is unrelated to it — is only documented inside `_is_visible`'s docstring, not at any of the four `show_node` docstrings or the `list_nodes`/`search`/`lookup` entry points. The `test_review.py:443` comment (`# tagged-derived requires "secret" tag, so excluded; only 2 untagged derived remain`) shows this behavior is *load-bearing* in review output, but the public docstrings don't warn the reader.
- **`visible_to=None` bypasses the check entirely.** The `show_node` docstring at line 947 says "Raises PermissionError if..." as an unconditional rule, but `test_show_node_no_filter` (line 187) shows that omitting `visible_to` makes `show_node` return the node regardless of its tags. The docstring is technically true only for callers that pass a list.
- **`visible_to=[]`.** Not described, not tested. Under the subset reading, `[]` means "you have zero permissions, so only untagged nodes are visible" — which is *different* from `None`. If the implementation actually short-circuits on falsiness, `[]` == `None`. Either way, unspecified.

## A parallel axis: `_get_node_tags` and `_filter_by_tags`

`reasons/api.py` has a **second** None-vs-`[]` distinction on a different filtering axis (topic/status *content* tags stored in the `node_tags` table, not access-control tags stored in `metadata`):

```python
def _get_node_tags(db_path, node_ids=None):
    ...
    if node_ids is not None and len(node_ids) > 0:
        # SELECT ... WHERE node_id IN (...)
    elif node_ids is not None:
        return {}          # <-- empty list means "no nodes", not "all nodes"
    else:
        # SELECT all rows
```

So in `_get_node_tags`:
- `node_ids=None` → return **all** tags
- `node_ids=[]` → return **`{}`** (explicit empty)
- `node_ids=[...]` → filtered

And `_filter_by_tags` (also `api.py`) collapses both falsy forms:

```python
if not tag_filters:
    return node_ids    # None and {} treated identically
```

The `locate_none_tag_handling` sweep over `tags.*None|None.*tags` returned **0 hits**, which is consistent with the pattern we see: no line ever writes `if tags is None` explicitly. The code relies on `dict.get(..., [])` defaults and truthiness checks (`not tags`, `not tag_filters`, `len(node_ids) > 0`). That convention works, but every new call site gets to pick its own convention for handling `None` vs `[]`, and the docstrings don't codify one.

## What's missing from the observations

- **The bodies of `list_nodes`, `show_node`, `check`, `search`, `lookup`, `publish`, `export`, `review`.** Without these we cannot say whether `visible_to=[]` is short-circuited to "show all" (via `if not visible_to`) or passed through to `_is_visible` (which would hide all tagged nodes). The subset docstrings imply *either* is possible; only the bodies disambiguate.
- **Any test covering `visible_to=[]`.** There is none in `tests/test_access_tags.py`, so the empty-list branch is unverified — a regression trap.
- **The relationship between `node.metadata["access_tags"]` and the `node_tags` table.** `_is_visible` reads the former; `_get_node_tags` reads the latter. If those can drift (e.g. via direct `add_node` metadata writes vs. `_filter_by_tags`-style updates), the "untagged passthrough" rule silently changes meaning depending on which code path the caller took.

## Topics to Explore

- [function] `reasons/api.py:_is_visible` — Read the exact predicate; confirm whether `visible_to=[]` reaches `visible_set = set([])` or is short-circuited upstream
- [function] `reasons/api.py:list_nodes` — See whether the `visible_to=None` guard is written as `if visible_to is None:` (None ≠ `[]`) or `if not visible_to:` (`[]` behaves like `None`)
- [function] `reasons/api.py:show_node` — Where the `PermissionError` is raised; verify the None guard is exercised by `test_show_node_no_filter`
- [function] `reasons/api.py:_get_node_tags` — Compare the `node_ids=None` vs `node_ids=[]` semantics with the `visible_to` axis; they are two independent None-vs-`[]` conventions in the same module
- [general] `visible-to-none-vs-empty-audit` — Sweep every `visible_to` consumer (`check`, `search`, `lookup`, `publish`, `export`, `review`, and the CLI flag handlers in `reasons/cli.py:3382–4135`) to see whether they all agree on what `None` and `[]` mean

## Beliefs

- `untagged-nodes-bypass-visibility-filter` — In `reasons/api.py:_is_visible`, nodes without `access_tags` hit `if not tags: return True` and are visible under any `visible_to` value, including an unrelated tag.
- `visible-to-uses-subset-not-intersection` — `_is_visible` returns `all(t in set(visible_to) for t in node_tags)`, so `node.access_tags ⊆ visible_to` must hold in full; a single missing tag hides the node (tests `test_list_nodes_multi_tag_requires_all`, line 158).
- `_is_visible-requires-non-none-visible-to` — The parameter is typed `list[str]` (not Optional) and immediately calls `set(visible_to)`, so `visible_to=None` must be resolved by callers before `_is_visible` is invoked.
- `_get_node_tags-treats-empty-list-distinctly-from-none` — `_get_node_tags(node_ids=[])` returns `{}` (no rows), while `node_ids=None` returns every tag row; the two are intentionally different, unlike in `_filter_by_tags` which collapses both falsy forms to a no-op.
- `show-node-docstring-omits-none-bypass` — The `show_node` docstring at `reasons/api.py:947` states unconditionally "Raises PermissionError if node's access_tags are not a subset of visible_to", but `test_show_node_no_filter` (line 187) shows the check is skipped when `visible_to` is omitted.
