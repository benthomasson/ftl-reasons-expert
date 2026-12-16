---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Explore how hidden-path filtering and ignore-file filtering interact independently.

## Verdict

The observations do **not** show a "hidden-path filter" or an "ignore-file filter" at all. The search hits for `hidden` are all about **belief nodes being hidden from output** (OUT nodes, visibility-scoped nodes, summary-compressed nodes), and the hits for `gitignore|exclude|pathspec` are either a documentation mention of `reasons.db` being gitignored or the unrelated `include_out=False` query option. There is no traversal layer (no `os.walk`, no `rglob`, no `.gitignore` parser) where a path-level hidden check and an ignore-file check could meet.

So the honest answer to "how do they interact independently?" is: **they never coexist in a shared code path in this codebase, so "independence" is trivially true — not a designed interaction.** Details below.

## What "hidden" actually means in this codebase

Three distinct, non-path concepts share the word "hidden":

### 1. Hidden IDs during wiki rendering

`reasons/build_wiki.py:61` defines `_links(ids, node_to_page, hidden=None)`. Its contract (lines 62–67) is "name no hidden ID, only count them":

```python
shown = [_link(i, node_to_page) for i in ids if i not in hidden]
n_hidden = sum(1 for i in ids if i in hidden)
...
shown.append(f"{n_hidden} hidden node{'s' if n_hidden > 1 else ''}")
```

`_used_by` (`reasons/build_wiki.py:100`) skips them entirely at line 110: `if dep_id in hidden or dep_id not in nodes: continue`. `_out_reason` (`reasons/build_wiki.py:120`) forwards the same set into `_links` at line 143.

Note the asymmetry in `_format_node`: antecedents and outlists are rendered through `_links(..., hidden)`, but the `used_by` block just calls `_links(used_by['antecedent'], node_to_page)` **without** `hidden`. That's safe only because the `used_by` structure was already filtered upstream in `reasons/api.py:4075-4083`, where `hidden` is built from `visible_to` and passed into `_used_by`.

### 2. Hidden-by-visibility

`reasons/api.py:4075`: `hidden = set() if visible_to is None else {...}` — a node-visibility scope, not a filesystem concept. Line 4079 feeds that set into `_used_by`, and line 4083 into the detail renderer (`hidden=hidden`).

### 3. Hidden-by-summary / hidden-by-OUT

- `reasons/compact.py:133`: `hidden_count = len(in_nodes) - len(visible_nodes)`; `160–161` prints `"(N nodes hidden by summaries)"`.
- `reasons/api.py:3107-3109`: `_note_out_hidden` appends IDs to `out_hidden`. Called at `3206-3207` only when `not include_out and query_terms`, and at `3323-3324` only when `(regex or re.search(r"\w", query))`. That's OUT-node suppression during search, not path filtering.

## What the "ignore-file" matches actually are

Of the 21 hits for `gitignore|ignore_file|pathspec|exclude`, essentially none are ignore-file logic:

- `reasons/export_card.py:145` is a documentation string noting `reasons.db` is gitignored. No parsing.
- `reasons/api.py:3044`, `3130`, `3264` all describe `include_out` as "exclude OUT beliefs from …" — the same OUT-suppression semantics as §3 above.
- The remaining hits are test names like `tests/test_hide_out.py:20` `test_default_excludes_out`, `tests/test_embeddings.py:434`, `tests/test_pg.py:810` — again, OUT-node exclusion.
- No `pathspec` import or `.gitignore` read appears in the visible matches.

So the "ignore-file" search is a **semantic false positive**: `exclude` matched the OUT filter, and `gitignore` matched a markdown doc line.

## Why no interaction is possible

The five `os.walk|rglob|glob(|iterdir|scandir` hits are all in `tests/test_build_wiki.py` (lines 869, 872, 924, 946, 1033) and all read generated output: `sorted(p.name for p in out.glob("*.md"))`. That is enumeration of the wiki's *own* output directory in tests, not production traversal. Production code in the visible windows contains no filesystem walk.

Where a filtering layer *would* have to sit:

| Concern | Real location | Level |
|---|---|---|
| "Hidden" | `build_wiki._links` / `_used_by`, `api._note_out_hidden`, `compact` | Node/render level |
| "Ignore/exclude" | `include_out` in `api.py`, `visible_to` in `api.py:4075` | Query/visibility level |
| Filesystem paths | only test `glob("*.md")` | Test-only |

The node filter runs **after** detail dicts are built; the visibility filter runs **before** `_used_by`/`_format_node` are invoked. They compose (visibility decides what enters the dicts; hidden decides what gets named), but neither touches paths, so a "hidden *path* + ignore *file*" interaction simply does not exist here.

## What's missing

To answer the question as asked, we would need observations of:

1. A traversal function that takes a root directory (`os.walk`, `Path.rglob`, or equivalent) — not present outside tests.
2. A dotfile/skip-hidden check (`startswith('.')`, `fnmatch` on `.*`) inside that traversal.
3. A `.gitignore`/`pathspec` loader and where its matcher is consulted relative to (2).
4. The remainder of `reasons/build_wiki.py` (only lines 0–300 of 645 were read) and `reasons/cli.py` beyond line 300, in case an output-dir path is sanitized somewhere downstream.
5. Whether `visible_to` has any path or namespace semantics — `reasons/api.py:3132` and `3270` mention `out_hidden` but not path scoping.

Absent those, the claim "hidden-path filtering and ignore-file filtering interact independently" is **vacuously true**: only one of the two mechanisms (node-hidden filtering) is evidenced, and it operates on IDs, not paths.

## Topics to Explore

- [file] `reasons/build_wiki.py` — Read lines 300–645 to confirm whether `hidden` is ever derived from a filesystem/path concept when materializing pages.
- [function] `reasons/api.py:build_wiki` — Locates where `visible_to` is translated into the `hidden` set passed to `_used_by`/detail rendering; confirms the set is ID-based.
- [file] `reasons/compact.py` — Shows the third "hidden" meaning (`hidden_count = len(in_nodes) - len(visible_nodes)`) so you can distinguish it from OUT-suppression.
- [general] `include-out-filtering` — The `include_out=False` paths (`api.py:3206`, `3323`) plus `tests/test_hide_out.py` define the real "exclude" contract; worth mapping all call sites.
- [file] `reasons/cli.py` — Examine command handlers past line 300 for any output-directory sanitization that might be the intended "path" filtering.

## Beliefs

- `hidden-filtering-operates-on-node-ids` — Every `hidden` reference in the observations is a set/list of belief node IDs, never a filesystem path.
- `build-wiki-links-requires-hidden-set` — `reasons/build_wiki.py:61` `_links(ids, node_to_page, hidden)` omits hidden IDs from output and appends an "N hidden nodes" count instead.
- `used-by-filters-hidden-upstream` — `reasons/api.py:4079` pre-filters `_used_by` with the `hidden` set, which is why `_format_node` calls `_links` without `hidden` for used-by links.
- `include-out-causes-hidden-id-reporting` — `_note_out_hidden` is only invoked when `include_out` is False and a query or regex is present (`reasons/api.py:3206`, `3323`).
- `no-gitignore-parser-detected` — None of the visible `gitignore|pathspec|ignore_file` matches parse ignore files; the single `gitignore` hit is a docstring at `reasons/export_card.py:145`.
- `filesystem-traversal-is-test-only` — The five `glob(` hits are all in `tests/test_build_wiki.py` reading generated `*.md` output; no production traversal exists in the observed windows.
