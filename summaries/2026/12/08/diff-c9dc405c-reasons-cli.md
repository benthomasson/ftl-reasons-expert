---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: reasons/cli.py (c9dc405c)

## Step 1: Relevance Check

The diff targets `reasons/cli.py`, which still exists in the current tree. The `cmd_build_wiki` function is still defined at line 2645 (per usages) and the `build-wiki` subcommand is still wired into `main()` (`"build-wiki": cmd_build_wiki` at line 4455). The diff hunks fall inside regions that appear intact — the `api.build_wiki(...)` call at line 2651 and the parser setup still exist. The current file is truncated before the changed lines, but there is no evidence of deletion or substantial rewrite of these functions. The change is therefore **still relevant**.

## Step 2: Beliefs

The commit solves a real correctness problem: because a build only writes pages for topics that currently exist, leftover pages from a previous build linger in the output directory and expose readers to topics not listed in the index. The fix introduces a manifest as a record of what the tool itself wrote, keyed by content hashes, and constrains deletion to a strict, safety-preserving set of conditions so that user-authored or externally-created files are never destroyed.

## Beliefs

- `build-wiki-manifest-tracks-written-files` — Each `build-wiki` run records the files it wrote, together with their hashes, in `DIR/.build-wiki-manifest`.
- `build-wiki-removal-requires-unchanged-content` — A stale page is removed only when the previous manifest names it, the current build does not write it, it is a regular `.md` file directly in `DIR`, and its content is unchanged since written.
- `build-wiki-preserves-hand-edited-files` — Files the tool did not write, pages edited by hand, and paths outside `DIR` are never removed by `build-wiki`.
- `build-wiki-result-contains-removed-and-kept` — The result dict returned by `api.build_wiki` / `reasons.build_wiki.build_wiki` includes `removed` and `kept` lists reporting cleaned-up vs. preserved prior-build pages.
- `cmd-build-wiki-reports-cleanup` — `cmd_build_wiki` prints the count and names of removed pages and kept (edited-since) pages from the build result via `result.get("removed")` / `result.get("kept")`.
- `build-wiki-empty-build-uses-cleanup-path` — The empty-network build (no beliefs) goes through the same manifest/cleanup path, so a build that writes no pages still reconciles the prior manifest.

## Maintenance Signals

No maintenance signals detected — the search queries for existing manifest/removal-safety beliefs returned no results, so there are no prior beliefs to invalidate. Any future belief asserting that `build-wiki` is purely additive (never deletes files) would need to be updated, since this change makes the command intentionally destructive within the manifest-bounded, unchanged-content safety envelope.
