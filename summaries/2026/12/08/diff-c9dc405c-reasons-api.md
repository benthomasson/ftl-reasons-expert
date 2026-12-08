---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: reasons/api.py (c9dc405c)

## Step 1: Relevance Check

The diff is still relevant. The current `reasons/api.py` still contains the changed lines (observations show line 4029 `from .build_wiki import _assign_topics, build_wiki as _build_wiki, write_pages` and line 4035 `cleanup = write_pages(`), and `reasons/build_wiki.py` still defines `write_pages` (line 450) and calls it from the main build path (line 642). The refactor to route the empty-database path through `write_pages` is intact.

## Step 2: Beliefs

The change eliminates an inconsistency: previously the empty-database path in `api.build_wiki` wrote `index.md` directly with `os.makedirs`/`open` and returned early, bypassing whatever cleanup logic the normal build path used. That meant an empty build left stale topic pages from the last non-empty build in the output directory. Now both paths funnel through `write_pages`, which maintains `DIR/.build-wiki-manifest` (files + hashes) and prunes only files it can prove it wrote, that this build did not produce, that are regular `.md` files directly in `DIR`, and whose content still matches the recorded hash. This preserves user-authored files, hand-edited pages, and anything outside the output directory — a conservative "only delete what we can prove is ours and untouched" invariant. The `**cleanup` expansion also makes the "removed"/"kept" accounting uniform across both branches.

## Beliefs

- `write-pages-is-single-writer-for-build-wiki-output` — Every page write in the wiki build (including the empty-database branch of `api.build_wiki`) goes through `reasons.build_wiki.write_pages`, which is the only place that writes output files and maintains `DIR/.build-wiki-manifest`.
- `api-build-wiki-returns-removed-and-kept` — `api.build_wiki`'s return dict now contains `"removed"` and `"kept"` lists in addition to `output_dir`, `pages`, and `total_nodes`, merged from `write_pages`'s cleanup result via `**cleanup`.
- `write-pages-removes-only-manifest-tracked-unmodified-pages` — `write_pages` deletes a file only when all hold: the previous manifest names it, the current build does not write it, it is a regular `.md` file directly in the output dir, and its content hash matches the manifest.
- `write-pages-preserves-untracked-and-hand-edited-files` — Files the tool did not write, hand-edited pages (hash mismatch), and paths outside the output directory are never removed by the build cleanup.
- `empty-network-build-produces-stale-cleanup` — A build with no beliefs still writes `index.md` through `write_pages` and therefore prunes stale topic pages from an earlier build, rather than leaving them alongside a "No beliefs found" index.

## Belief Maintenance Signals

- `build-wiki-returns-only-pages-total-nodes-output-dir` (hypothetical prior belief) — Outdated: the documented return contract was previously `{"output_dir", "pages", "total_nodes"}`; it now additionally includes `"removed"` and `"kept"`.
- `api-build-wiki-empty-path-writes-index-directly` (hypothetical prior belief) — Outdated: the empty-database branch no longer does raw `os.makedirs`/`open` on `index.md`; it delegates to `write_pages`. Any belief asserting an asymmetry between empty and non-empty build paths should be revised.
- No matching existing beliefs were found via search (`No results found`), so no recorded beliefs are directly affected.
