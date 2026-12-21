---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Audit whether index counts, duplicate/superseded links, `used_by`, `dependents`, and `_linkify` can leak hidden IDs.

# Auditing the wiki builder for hidden-ID leaks

## Verdict up front

**Open — the observations localize the risk precisely but cannot close it.** The hidden-ID contract in this codebase is defined and tested *only* at the retrieval layer (`api.search`, `api.lookup`, `api.compact`). Nothing observed shows the wiki builder (`reasons/build_wiki.py`) enforcing that contract, and the one wiki function we can inspect — `_linkify` — is structurally incapable of enforcing it.

| Audit vector | What the observations show | Status |
|---|---|---|
| `_linkify` | Defined at `reasons/build_wiki.py:345`, called at `:638`; signature has no visibility inputs | Risk localized to its inputs; body unread |
| Index counts | `ndex` grep: 0 matches; `_assign_topics` implies topic grouping exists | No code found; no test coverage |
| `used_by` / `dependents` | 0 matches for both terms — but graph edges exist as `sl=` | Suspected naming mismatch; open |
| Duplicate/superseded links | `superseded`: 0 matches; **no `duplicate` search was ever run** | No evidence either way |

## What "hidden" means here (the ground rules, from the two fully-read test files)

- A node becomes **OUT** via `api.retract_node(...)`, setting `truth_value = "OUT"`.
- A node can also be **invisible** to a viewer via `access_tags=["secret"]` + `--visible-to public`.
- `api.search`, `api.lookup`, and `api.compact` exclude OUT nodes unless `include_out=True`; `compact` shows its "OUT (retracted)" section only with that flag (`tests/test_hide_out.py`).
- The CLI deliberately discloses a **count only**, on stderr (`HINT = "2 matching nodes are OUT; add --show-out"`), and the rules for that count are pinned by tests in `tests/test_lookup_id_and_hidden_out.py`:
  - stdout is unchanged (JSON stays valid without hidden nodes — `test_stdout_unchanged`);
  - the count equals exactly the OUT nodes returned under `--show-out` (`TestHiddenCountMatchesShowOut`);
  - ACL-invisible OUT nodes are **not counted** (`test_invisible_out_nodes_are_not_counted`);
  - even a query for an OUT node's exact ID omits the ID itself (`test_out_id_match_stays_hidden`).
- `api.search`/`api.lookup` fill a caller-supplied `out_hidden` list with the suppressed IDs (`test_api_reports_hidden_ids`) — the *sanctioned* disclosure channel.

These rules are the yardstick the wiki builder must be audited against.

## Vector 1: `_linkify` (`reasons/build_wiki.py:345`, called at `:638`)

The signature — `_linkify(content, current_page, node_to_page, all_ids)` — yields the key structural finding: **it is visibility-blind.** There is no `db_path`, no `include_out`, no `visible_to`; it cannot check `truth_value` or access tags. It links exactly what it is given: the `node_to_page` map (node → page file) and the `all_ids` linkable set — `tests/test_build_wiki.py:412` confirms the intended relationship by passing `node_to_page.keys()` as `all_ids`. `current_page` exists to suppress self-links (the tests at `tests/test_build_wiki.py:387–412` vary it across `"page-a.md"`, `"page-b.md"`, `"page-c.md"`, `"c.md"`).

Consequences:

- If `node_to_page`/`all_ids` are built from an unfiltered node list, every mention of a hidden ID in a visible page becomes a link to a hidden node's page — ID, link target, and possibly the page file all leak.
- If they *are* pre-filtered, `_linkify` itself can't leak — but residual leaks remain outside it: whether hidden nodes still get **pages written** by the loop containing line 638 (a page with no inbound links is security-by-obscurity), and whether any **counts** are computed over the unfiltered list (Vector 2).
- A subtle third case: visible nodes' text can legitimately mention hidden IDs (the pattern in `TestColonSeparatedParts`: "reg-d4 is cited here"). If the ID isn't in `all_ids`, `_linkify` leaves it as plain text — the string still appears on the page. Whether that counts as a leak is a threat-model call the retrieval layer has already made: search returns the *mentioning* note but hides the OUT node itself.

**The audit therefore reduces to one question the observations don't answer: who builds `node_to_page` and `all_ids` before the (truncated) call at line 638, and from what node query?**

## Vector 2: index counts

The `ndex` search returned 0 matches. Meanwhile `_assign_topics` and `_format_node` (imported at `tests/test_build_wiki.py:12`) imply the wiki groups nodes by topic — topic tallies ("Topic X — 14 beliefs") are exactly where a count would silently include hidden nodes. Critically, `api.list_nodes` appears to return OUT nodes **by default**: `TestHiddenCountMatchesShowOut._out_ids_with_show_out` filters `truth_value == "OUT"` from an unparameterized `api.list_nodes(db_path=db)` call, and its count-parity assertions can only pass if those OUT nodes are present. A wiki builder ingesting `list_nodes` output without re-filtering starts OUT-inclusive.

## Vector 3: `used_by` / `dependents`

Zero matches for both terms — but the data model has directed support edges: `api.add_node("derived-in", ..., sl="premise-in")` in `tests/test_hide_out.py`. Dependents *exist in the data*; the audit's grep terms likely just don't match the code's terms. Note the retrieval layer's intent here is explicit: `test_out_neighbors_not_expanded` shows search does **not** expand into OUT neighbors (searching "root premise" returns `root` but not the retracted `derived-out` pointing at it via `sl="root"`). Any wiki section rendering reverse edges needs the same suppression — nothing observed shows it has any.

## Vector 4: duplicate / superseded links

`superseded`: 0 matches, and no search for `duplicate` was run at all. This leg has essentially no evidence. Plausible referents: link deduplication inside `_linkify` (is an ID mentioned three times linked once or thrice?), or links made stale by retraction. Both live in the unread body of `_linkify` and the loop at `:638`.

## Why the zero-match searches prove little

The `hidden` search reported 0 matches, yet `tests/test_lookup_id_and_hidden_out.py` — read in full in these very observations — contains the literal string (`out_hidden=hidden`, `test_api_reports_hidden_ids`). So either:

1. The searches were scoped to the wiki files only (consistent with the `_linkify` search matching both `reasons/build_wiki.py` and `tests/test_build_wiki.py`) — in which case the zeros are informative but alarming: **the wiki module contains no "hidden"-handling logic by that name** and no `Index` identifier either; or
2. The searches were repo-wide and unreliable, making every zero meaningless.

Under reading 1, absence of matches is closer to evidence *of* a leak surface than of its absence.

## What's missing to close the audit

- The body of `_linkify` (`reasons/build_wiki.py:345+`) — matching rules (word boundaries, case, colon-namespaced IDs like `ns:reg-d4`).
- The page-generation loop around `:638` and the construction sites of `node_to_page`/`all_ids` (the 4th argument of the call is truncated in the observations).
- Any count/tally code — re-grep with `count`, `len(`, `toc`, `topic` rather than `ndex`.
- Whether `build_wiki.py` has any `include_out`/`visible_to` plumbing at all.
- `_format_beliefs_for_prompt`: the wiki build is LLM-assisted, so prompts are a *model-facing* surface — OUT beliefs in the prompt means hidden IDs can resurface in generated summaries.
- Full contents of `tests/test_build_wiki.py` — none of the observed wiki tests exercise OUT or access-restricted nodes; that coverage gap is itself a finding.

A closure test writes itself: build the wiki over the `mixed` fixture (`cache-in`, `cache-out-1`, `cache-out-2`, `unrelated-out`) plus the `secret-out` ACL node, then assert no page, link, or count contains `cache-out-*` or `secret-out` — mirroring `TestHiddenOutNote`'s stdout assertions.

## Topics to Explore

- [function] `reasons/build_wiki.py:_linkify` — Read the body behind line 345 to learn the ID-matching rules and confirm it never consults `truth_value` or access tags; the leak question then shifts entirely to its inputs.
- [file] `reasons/build_wiki.py` — The page-generation loop containing the call at line 638: how `node_to_page`/`all_ids` are built, which nodes get pages written, and where `_assign_topics` tallies could count hidden nodes.
- [function] `reasons/build_wiki.py:_format_beliefs_for_prompt` — The LLM-facing prompt builder; if OUT beliefs reach the prompt, hidden IDs flow to the model and can resurface in generated summaries.
- [function] `reasons/api.py:list_nodes` — Verify whether OUT nodes are returned by default and what visibility parameters exist; this sets the wiki builder's default ingestion exposure.
- [file] `tests/test_build_wiki.py` — The observed `_linkify` tests (lines 387–412) use hand-built maps with no OUT/hidden nodes; confirm whether the wiki's hidden-ID behavior is entirely unpinned by tests.

## Beliefs

- `linkify-lacks-visibility-inputs` — `_linkify` (`reasons/build_wiki.py:345`) receives only `content`, `current_page`, `node_to_page`, and `all_ids` — no database handle or visibility flags — so hidden-ID filtering can only happen upstream, in whatever builds `node_to_page`/`all_ids` for the call at line 638.
- `list_nodes-returns-out-nodes-by-default` — `api.list_nodes` returns retracted (OUT) nodes unless filtered; `TestHiddenCountMatchesShowOut._out_ids_with_show_out` reads `truth_value == "OUT"` from an unparameterized `list_nodes` call, and its count-parity assertions require those OUT nodes to be present.
- `search-lookup-compact-hide-out-by-default` — `api.search`, `api.lookup`, and `api.compact` exclude OUT nodes unless `include_out=True`, and `compact` shows its "OUT (retracted)" section only with that flag (`tests/test_hide_out.py`).
- `out-count-hint-excludes-acl-invisible-nodes` — The CLI's "N matching nodes are OUT; add --show-out" stderr hint counts only OUT nodes visible under `--visible-to`; access-tag-invisible OUT nodes are omitted from the count (`test_invisible_out_nodes_are_not_counted`).
- `out-hidden-parameter-discloses-suppressed-ids` — `api.search`/`api.lookup` fill a caller-supplied `out_hidden` list with the IDs of suppressed OUT matches (`test_api_reports_hidden_ids`), a sanctioned channel any caller — including the wiki builder — could use to receive hidden IDs.
