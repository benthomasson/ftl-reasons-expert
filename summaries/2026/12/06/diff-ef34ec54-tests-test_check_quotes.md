---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Diff: tests/test_check_quotes.py (ef34ec54)

## Step 1: Relevance Check

The diff IS still relevant. The two new tests (`test_visible_to_filters_nodes` and `test_visible_to_flag`) are present verbatim in the current `tests/test_check_quotes.py` content shown. The `check_quotes` callers in `reasons/api.py` (line 2803) and `reasons/cli.py` (lines 1172–1178) confirm the function and CLI handler still exist and are the intended targets of these tests.

## Step 2: Extraction

The change adds access-tag visibility filtering to the `check-quotes` feature. Evidence from the tests:

- `api.check_quotes(visible_to=[], ...)` returns only the untagged node (`open`), excluding the `restricted`-tagged node.
- `api.check_quotes(visible_to=["restricted"], ...)` returns both `open` and `tagged`.
- `api.check_quotes(node_id="tagged", visible_to=[], ...)` raises `PermissionError` — i.e. explicitly requesting an inaccessible node is an error, not a silent omission.
- The CLI `--visible-to` flag mirrors this: filtered output when listing, and exit code 1 with an `Error` when `--node` names an inaccessible node.

This matches the existing `visible_to` convention used throughout `reasons/pg.py` and `tests/test_access_tags.py` (`visible_to=None` = no filtering; a list = only nodes whose `access_tags` are a subset of the given list). `access_tags` are inherited/propagated along justification edges in `reasons/network.py`, so filtering check-quotes by `visible_to` means it must resolve effective (possibly inherited) tags, not just directly-set ones.

## Beliefs

- `check-quotes-respects-visible-to` — `api.check_quotes` accepts a `visible_to` parameter and excludes nodes whose `access_tags` are not a subset of that list; `visible_to=[]` shows only untagged nodes.
- `explicit-inaccessible-node-raises-permission-error` — Requesting a specific `node_id` that is not visible to the caller's `visible_to` set raises `PermissionError` rather than returning an empty/skipped result.
- `cli-visible-to-flag-maps-to-api-visible-to` — The `check-quotes --visible-to` CLI option forwards its values to `api.check_quotes(visible_to=...)`, and an inaccessible `--node` yields exit code 1 with an error message on stderr.
- `check-quotes-filters-on-effective-access-tags` — Visibility filtering accounts for access tags inherited through justification dependencies (as stored in node metadata by `reasons/network.py`), consistent with other `visible_to`-aware API methods.
- `visible-to-uses-list-subset-semantics` — As elsewhere in the API, `visible_to=None` disables filtering, while a list restricts results to nodes whose tags are fully covered by the list (empty list ⇒ only untagged nodes).

## Belief Maintenance Signals

- `check-quotes-returns-all-nodes` — Any existing belief that `check_quotes` unconditionally enumerates every stored node is now outdated; results are filtered by `visible_to` (defaulting to no filter when `None`, but `[]` excludes all tagged nodes).
- `check-quotes-has-no-access-control` — Beliefs asserting check-quotes ignores access tags are invalidated; it now enforces the same access-tag visibility contract as `list_nodes`, `show_node`, and `search`.
- `api-check-quotes-signature` — Beliefs pinning the exact parameter list of `api.check_quotes` (previously `node_id`, `include_out`, `min_length`, etc.) must be updated to include `visible_to`.
