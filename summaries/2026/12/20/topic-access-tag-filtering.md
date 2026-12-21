---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: How `visible_to` flows from CLI (`--visible-to`) through `_parse_visible_to` into `api.build_wiki` and the underlying SQL filter.

# How `--visible-to` flows into `api.build_wiki`

## TL;DR pipeline

```
reasons build-wiki --visible-to hr,finance
   │  argparse normalizes the flag → args.visible_to == "hr,finance" (raw string)
   ▼
_parse_visible_to(args)                reasons/cli.py:1365
   │  → ["hr", "finance"] (list[str]), or None if the flag was absent
   ▼
api.build_wiki(visible_to=...)         reasons/api.py:4004   ← body NOT in the observations
   │  applies the subset rule from _is_visible (reasons/api.py:36)
   │  node visible ⇔ set(node.access_tags) ⊆ set(visible_to)
   ▼
build_wiki.build_wiki(node_details, groups, output_dir, ...)   reasons/build_wiki.py:531
   │  receives a "hidden" set of node IDs — not the tags
   ▼
_format_node / _links / _used_by       hidden IDs are counted, never named
```

**The one link the observations do not contain is the SQL filter.** Every observed `visible_to` enforcement happens in *Python*, after nodes are loaded. Details — and what's confirmed vs. inferred — below.

## 1. CLI layer: the flag

`--visible-to` (metavar `TAG,TAG`) is registered on ~23 subcommands (`reasons/cli.py:3521` through `:4342`). Argparse converts the dash, so handlers read `args.visible_to` as a raw comma-joined string. The build-wiki registration is among the later ones (the "Only include/export/publish nodes whose access_tags are a subset of these tags" help texts at `3817`, `3921`, `4094`), but the matches don't identify which line belongs to which subparser. Note that the CLI help text already documents the *subset* semantics, matching `_is_visible`.

The handlers that were captured (`reasons/cli.py`, lines 1–1000) all wire the flag identically:

```python
# cmd_status
api.get_status(visible_to=_parse_visible_to(args), ...)
# cmd_show
visible_to = _parse_visible_to(args)
api.show_node(args.node_id, visible_to=visible_to, ...)
# cmd_explain, cmd_trace, cmd_trace_access_tags — same one-liner pattern
```

`cmd_build_wiki` itself sits beyond line 1000 and was **not** observed, so its wiring is inferred from this uniform pattern.

## 2. `_parse_visible_to` (`reasons/cli.py:1365`)

Only the signature was captured: `def _parse_visible_to(args):`. Its contract is inferable from both ends: it takes the argparse namespace, and every api consumer types the result as `list[str] | None`. So it converts `"hr, finance"` → `["hr", "finance"]`, and an absent flag → `None`. The exact splitting/stripping logic is unconfirmed, though `cmd_add`'s `access_tags` parsing at the top of the file (`[t.strip() for t in args.access_tags.split(",") if t.strip()]`) is the obvious template. **This is inference, not observation.**

## 3. API layer: the subset rule (`_is_visible`, `reasons/api.py:36–45`)

The docstring at line 39 is the authority: *"A node is visible if its access_tags are all contained in visible_to"* — **subset, not intersection**. Line 45 builds `visible_set = set(visible_to)`. So a node tagged `["hr", "finance"]` is *invisible* under `--visible-to hr` alone.

`None` is a **bypass, not a denial**: every call site guards with `if visible_to is not None and not _is_visible(...)` (lines 814, 957, 1118, 1141, 1146, 1165). Omitting the flag means no access control at all. (Aside: `cmd_get_metadata` calls `api.show_node` *without* `visible_to`, so it can read any node's metadata — a consequence of the None-bypass worth knowing about.)

## 4. Two enforcement styles in `api.py`

1. **Guard-and-raise** (point reads): `show_node` (957–959), `explain_node` (1118–1120), `trace_assumptions` (1141–1143), `trace_access_tags` (1165–1167) raise `PermissionError("Node 'X' requires access tags not in [...]")`, which the CLI catches and prints as `Access denied:` with exit code 1.
2. **Silent filtering** (collections): `get_status` drops invisible nodes (814); `trace_assumptions` *additionally* filters its returned premise list (1146–1147); `export_network` (1886) accepts `visible_to` and presumably filters.

There's also a recurring multi-line call whose visible tail is `visible_to=visible_to)` at lines 801, 951, 1113, 1136, 1161 — the call opening wasn't captured, so we can't tell whether that's a filtering loader, an audit log, or something else. This directly affects the SQL question.

`api.build_wiki` is a whole-network (collection-style) consumer, so by analogy with `get_status`/`export_network` it should *silently exclude* rather than raise — but its body was not read, so treat that as a hypothesis.

## 5. The `api.build_wiki` → `build_wiki.build_wiki` boundary

There are two functions named `build_wiki`:

- `api.build_wiki` (`reasons/api.py:4004`) — orchestration; **body not observed**.
- `build_wiki.build_wiki(node_details, groups, output_dir, model="", timeout=300, ...)` (`reasons/build_wiki.py:531`) — rendering; the visible portion of its signature contains **no `visible_to`**.

But the rendering layer speaks "hidden" everywhere:

- `_links(ids, node_to_page, hidden=None)` — *"Link the visible IDs; name no hidden ID, only count them"*, rendering `"N hidden node(s)"`.
- `_used_by(node_id, nodes, hidden=None)` — hidden dependents are left out entirely.
- `_format_node(..., hidden=None)` — *"hidden IDs are never named, only counted"*; `_out_reason` threads `hidden` into failure links too.

So the visibility decision is made in the **api layer** (using `_is_visible`), and crosses the boundary as a **`hidden` set of node IDs**. The rendering layer never sees tags. The security-relevant consequence: even the *graph structure* around hidden nodes is redacted — a justification depending on a hidden node renders as "depends on a, b, 1 hidden node" rather than leaking the ID. The rest of `build_wiki.build_wiki` (531–645, including how `hidden` enters its signature) was not read.

## 6. The SQL filter — what the observations actually show

The question presupposes a SQL filter, but the gathered data contains **no SQL at all**:

- `api.py` imports `sqlite3` and `Storage` from `.storage`, but `reasons/storage.py` was never read.
- Every observed `visible_to` check is Python-side, post-load (e.g. `api.py:814`).
- `build_wiki.py` imports no sqlite and never mentions `visible_to`.
- The `visible_to` grep found **243 matches but only ~35 were shown** (all in `api.py`) — storage.py hits may exist but weren't surfaced.

Two live hypotheses: **(a)** a SQL-level access_tags filter lives in `storage.py` (feasible only if tags are stored queryably — join table or JSON ops), or **(b)** there is no SQL filter and `visible_to` is purely an application-layer concern applied after a full load. Either way, `_is_visible`'s subset rule is the semantic authority; any SQL filter must implement the identical rule or the layers diverge.

Also notable: the `build_wiki_test_examples` search for `visible_to` returned **zero matches** — the `--visible-to` path for build-wiki appears untested, so behavior can't be confirmed from tests either.

## Gaps in the observations

1. Body of `_parse_visible_to` (`cli.py:1365`).
2. `cmd_build_wiki` handler (`cli.py` beyond line 1000).
3. Body of `api.build_wiki` (`api.py:4004+`).
4. Body of `build_wiki.build_wiki` (`build_wiki.py:531–645`).
5. `reasons/storage.py` — the SQL layer.
6. Body of `export_network` (`api.py:1886+`) — the nearest observed analog for whole-network filtering.
7. The untruncated 243-match `visible_to` list, and the call openings behind lines 801/951/1113/1136/1161.

## Topics to Explore

- [function] `reasons/api.py:build_wiki` — Read the body at line 4004 to confirm whether it silently filters or raises, and how it derives the `hidden` set handed to the renderer.
- [file] `reasons/storage.py` — The SQL layer; settle whether any access_tags filtering happens in queries or whether all filtering is Python-side post-load.
- [function] `reasons/cli.py:cmd_build_wiki` — Verify the handler follows the `visible_to=_parse_visible_to(args)` pattern of `cmd_show`/`cmd_trace`, and read the `_parse_visible_to` body at line 1365.
- [function] `reasons/build_wiki.py:build_wiki` — Lines 531–645: how `hidden` is threaded into `_links`/`_used_by`/`_format_node`, and whether it's a parameter or computed from `node_details`.
- [general] `access-tag-storage-format` — Whether access_tags live in a JSON column or a join table determines whether SQL-level subset filtering is even possible, and how it would be expressed.

## Beliefs

- `visible-to-none-bypasses-access-control` — When `--visible-to` is absent, the pipeline passes `None` and every visibility check is skipped (`if visible_to is not None` guards at api.py:814, 957, 1118, 1141, 1146, 1165); omitting the flag means unrestricted access, not "visible to nobody".
- `node-visible-requires-access-tags-subset` — A node is visible under `visible_to` iff every one of its `access_tags` appears in it (api.py:36–45); a node tagged both "hr" and "finance" is invisible to `--visible-to hr` alone.
- `point-reads-raise-permissionerror` — `show_node`, `explain_node`, `trace_assumptions`, and `trace_access_tags` raise `PermissionError` ("Node 'X' requires access tags not in [...]") when the target node fails `_is_visible`, while `get_status` silently drops invisible nodes and `trace_assumptions` also filters its premise list.
- `wiki-hidden-set-prevents-id-leakage` — In `build_wiki.py`, references to hidden nodes are replaced by a count ("N hidden nodes") and hidden dependents are dropped entirely, so a wiki built with `--visible-to` can leak dependency *counts* but never hidden node IDs.
- `build-wiki-visible-to-untested` — The build_wiki test suite contains zero references to `visible_to` (the grep returned 0 matches), so the flag's wiki-filtering behavior is unverified by the test suite.
