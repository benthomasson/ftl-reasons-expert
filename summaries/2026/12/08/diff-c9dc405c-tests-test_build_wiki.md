---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: tests/test_build_wiki.py (c9dc405c)

The diff is still relevant: the current test file contains the modified `test_duplicate_slug_collision` assertion and the added `TestStalePages` coverage, which exercise the new manifest-based stale-page cleanup behavior.

## Beliefs

- `build-wiki-writes-build-wiki-manifest` — `build_wiki` writes `.build-wiki-manifest` in the output directory, recording generated filenames and their content hashes; the manifest test expects `alpha.md` and `index.md` to be listed.
- `stale-page-cleanup-requires-all-removal-guards` — A previous page is removed only when it is named in the prior manifest, absent from the current build output, a regular top-level `.md` file directly in the output directory, and unchanged since the hash recorded in that manifest.
- `build-wiki-preserves-unmanaged-and-modified-files` — Files not written by the tool, non-Markdown files, hand-edited generated pages, subdirectory files, absolute paths, and `..` paths outside the output directory survive cleanup.
- `malformed-manifest-disables-stale-cleanup` — A malformed `.build-wiki-manifest` causes the build to remove no old files.
- `build-wiki-empty-network-uses-same-cleanup-path` — An empty-network build still performs stale cleanup, leaving only `index.md` from a previous generated wiki and reporting removed pages through the result and CLI output.

## Maintenance Signals

No maintenance signals detected.
