---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Need to inspect CLI/API callers to determine whether topic groups are sorted before `build_wiki`, which determines real build-to-build stability.

# Are topic groups sorted before `build_wiki`?

**Short verdict: the observations cannot answer this question — several of the searches that were supposed to answer it demonstrably ran against the wrong file.** Here's what we *can* establish, why the rest is unusable, and where the answer actually lives.

## The one call path that matters

There is exactly one production path into the core builder:

```
reasons/cli.py:2645   cmd_build_wiki(args)
        │  cli.py:2651: result = api.build_wiki(...)
        ▼
reasons/api.py:4004   def build_wiki(...)
        │  api.py:4029: from .build_wiki import _assign_topics, build_wiki as _build_wiki, write_pages
        │  api.py:4072: from .build_wiki import _used_by
        │  api.py:4081: return _build_wiki(node_details, groups, output_dir, ...)
        ▼
reasons/build_wiki.py:531   def build_wiki(node_details, groups, output_dir, model="", timeout=300, ...)
```

(`reasons_lib/build_wiki.py` is a 3-line re-export shim that forwards legacy import paths to the same core.)

Three structural facts fall out of this:

1. **The CLI never constructs groups.** `cmd_build_wiki` (registered in the dispatch table at `cli.py:4455`) forwards to `api.build_wiki` at `cli.py:2651`. Whatever happens between lines 2645–2651 is arg marshalling, not grouping — unverified, but the API-bound call strongly suggests it.
2. **The API wrapper owns group construction.** `api.build_wiki` imports `_assign_topics` (api.py:4029) and passes a locally-built `groups` to the core at api.py:4081. The tests confirm: `api.build_wiki(output_dir=..., db_path=db)` (tests/test_build_wiki.py:329, 337, 343, 351) supplies no groups — it can't; the wrapper derives them. The docstring fragment at api.py:4022 ("A build that finds no beliefs writes only...") plus the `write_pages` import also indicate the wrapper handles preprocessing and edge cases itself.
3. **The core takes `groups` as a required positional parameter** (build_wiki.py:531), so ordering is decided upstream *unless* the core applies its own `sorted(...)` internally — which we have zero visibility into.

So the "CLI vs. API callers" framing collapses to a single question: **does `api.build_wiki`, between lines 4029 and 4081, sort the topics/node IDs before `_assign_topics` — and does the core at build_wiki.py:531 sort `groups` when iterating it?** Both entry points inherit whatever that one wrapper does.

## What stability actually hinges on

`_assign_topics(node_ids, topics)` returns a plain dict keyed by topic name (`groups["caching"]`, `groups["Other"]`, `groups == {}` in `TestAssignTopics`). Dicts iterate in insertion order, so if the core iterates `groups.items()` raw, page order in the index and file-write order follow (a) the order of the `topics` list and (b) the order of `node_ids`. The topics carry a `count` field (`{"topic": "caching", "count": 3}`), which *hints* the upstream derivation could sort by frequency — but nothing observed confirms that, and we don't know where topics come from inside the wrapper.

One caveat: ordering determinism is necessary but not sufficient for build-to-build stability. The core accepts `model`/`timeout` and tests patch `generate_wiki_page` (test_build_wiki.py:470–505), so page *content* is LLM-generated and nondeterministic regardless. The groups-ordering question governs *structural* stability (which pages exist, their order, index contents).

## Why the gathered evidence can't answer this

1. **The "core implementation" read hit the shim.** `read_build_wiki_core_implementation` returned `reasons_lib/build_wiki.py` (3 lines), not `reasons/build_wiki.py` where the real `build_wiki` sits at line 531. We have seen exactly zero lines of the core's body.
2. **Two searches contradict the usage listing.** `locate_build_wiki_call_in_cli` and `locate_build_wiki_call_in_api` report 0 matches for `build_wiki` — yet the usage listing found `cmd_build_wiki` at cli.py:2645, `api.build_wiki(` at cli.py:2651, and multiple matches in api.py. Both cannot be true; the searches were mis-scoped or failed.
3. **The zero-match results are provably wrong for the real module.** `trace_topic_group_sources_in_build_wiki` reports 0 matches for `[Tt]opic` — but `reasons/build_wiki.py` *must* contain "topic" text, since it defines `_assign_topics`, which tests/test_build_wiki.py:11–13 imports from `reasons.build_wiki`. That search never touched the real file. By extension, `check_internal_sorting_in_build_wiki` (0 "sort" matches) and `check_sorting_operations_in_cli` (0 matches) carry **no evidential weight** — you cannot conclude "no sorting exists" from them.

## What's missing

- The body of `api.build_wiki` (api.py ~4004–4081): how `topics` is obtained, whether it's sorted before `_assign_topics`, and where `node_ids` ordering comes from.
- The body of the core `build_wiki` (build_wiki.py:531 onward): raw `groups.items()` iteration vs. `sorted(...)` — the latter would make caller-side sorting irrelevant.
- The body of `cmd_build_wiki` (cli.py:2645–2651): confirm it's pure delegation.
- tests/test_build_wiki.py lines 250–1141 (only the first 250 were read): the calls at lines 270–351 and 470–505 may encode ordering/stability expectations.
- The origin of the `topics` list: a DB query with `ORDER BY` is potentially deterministic; LLM clustering is not, and would defeat any downstream sorting.

## Topics to Explore

- [function] `reasons/api.py:build_wiki` — Read lines 4004–4090: where `groups` is built via `_assign_topics`, and whether topics/node IDs are sorted first. This is the single choke point both CLI and API callers pass through.
- [function] `reasons/build_wiki.py:build_wiki` — The core at line 531; check whether it iterates `groups` in insertion order or applies `sorted(...)`, which would make caller-side sorting moot.
- [function] `reasons/build_wiki.py:_assign_topics` — The grouping algorithm: does it preserve topic-list order, where "Other" lands in the dict, and whether member lists are sorted.
- [file] `tests/test_build_wiki.py` — Lines 250–1141 (unseen); look for ordering or determinism assertions around the calls at lines 270–351 and 470–505.
- [general] `topic-derivation-source` — Where the `topics` list (with its `count` field) comes from — DB query vs. LLM clustering — since input-level nondeterminism would defeat any downstream sorting.

## Beliefs

- `cli-build-wiki-delegates-to-api` — `cmd_build_wiki` (reasons/cli.py:2645) calls `api.build_wiki(...)` at cli.py:2651 rather than the core builder, so all production callers share one group-construction path.
- `api-build-wiki-constructs-groups-internally` — `api.build_wiki` derives topic groups itself via `_assign_topics` (imported at api.py:4029) and passes them to the core at api.py:4081; no caller supplies groups (tests invoke it with only output_dir/db_path/status/model).
- `core-build-wiki-requires-groups-parameter` — The core `build_wiki` at reasons/build_wiki.py:531 has signature `(node_details, groups, output_dir, model="", timeout=300, ...)`, so group ordering is determined upstream unless the core sorts internally.
- `assign-topics-returns-insertion-ordered-dict` — `_assign_topics(node_ids, topics)` returns a plain dict mapping topic names to node-ID lists (unmatched nodes under "Other"), so downstream iteration order equals insertion order absent an explicit sort.
- `reasons-lib-build-wiki-is-a-re-export-shim` — reasons_lib/build_wiki.py contains no logic; its only statement is `from reasons.build_wiki import *`, so observations sourced from it say nothing about the core implementation.
