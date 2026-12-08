---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: tests/test_build_wiki.py (272b2bd7)

## Step 1: Relevance Check

The diff modifies `tests/test_build_wiki.py`, adding `_case_insensitive`, `_manifest_with`, `TestOwnership`, and `TestManifestContainment`, and altering the empty-network test. The observations confirm these effects are still present:

- `tests/test_build_wiki.py` exists (1140 lines) and test usages of `_write_manifest` appear at lines 932, 940, 944 — exactly matching the diff's `test_interruption_at_the_final_manifest_leaves_pages_recorded`.
- `reasons/build_wiki.py` contains `_write_manifest` (line 393) called at lines 500 and 526, matching the described two-phase (interim → recorded) manifest write.

The changes and their effects are still visible, so the diff is **relevant**.

## Step 2: Extraction

The change is about file *ownership* during `build-wiki` runs. Before this change, the manifest apparently treated any file written at a page name as the tool's, so a user's pre-existing file at that path (or a case variant of it) would be recorded, and then deleted when the topic was dropped. The new design records a file in the manifest only when the tool created it (it didn't exist before) or when the previous manifest already named it with the content hash that was present immediately before the build. Overwrites of user files are still allowed but are reported via `overwritten` and never recorded. A build with no beliefs now removes nothing and reports the leftover pages as `left`. Manifest handling is hardened: entries must be bare names matching actual case, regular files (not symlinks), and not case variants of pages being written; the temp manifest is created with `O_EXCL` to avoid symlink clobbering. The manifest is written *before* any page (interim then recorded), so an interrupted run cannot leave a written page unrecorded.

## Beliefs

- `build-wiki-manifest-records-only-owned-files` — The manifest records a page file only when the file did not exist before the build wrote it, or the previous manifest already named it with the content hash present just before the build.
- `build-wiki-never-removes-unrecorded-files` — Stale-page removal deletes only files present in the manifest, so a user file overwritten at a page name (or case variant) survives a later build that drops that topic.
- `overwriting-a-user-file-is-reported-not-recorded` — When a page name collides with an existing non-owned file, the build overwrites it, reports it under the `overwritten` result key, and does not add it to the manifest.
- `build-wiki-manifest-written-before-pages` — `_write_manifest` is invoked with the interim entry set before any page is written (line 500) and again with the recorded set (line 526), so an interrupted build leaves no written page unrecorded.
- `build-wiki-empty-build-removes-nothing` — A build that finds no beliefs removes no files, returns `removed == []`, and lists the earlier pages it left in place under the `left` result key.
- `manifest-entry-must-be-exact-regular-file` — A manifest entry is honored only if it is a bare filename in `DIR` with matching case, a regular file (not a symlink), and not a case variant of a page being written; the temporary manifest is created with `O_EXCL`.

## Belief Maintenance Signals

No prior beliefs were found via search (`existing_build_wiki_manifest_beliefs` returned none). Any belief that would be affected is the type asserting *"a build with an empty belief network removes all previously built pages"* — that behavior was deliberately replaced: empty builds now remove nothing and report leftovers via `left`, and the old `test_empty_network_removes_earlier_pages` test was deleted in favor of `test_build_without_pages_removes_nothing`. Any such stale-removal belief should be updated to reflect ownership-gated removal.
