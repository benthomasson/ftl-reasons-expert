---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: reasons/api.py (272b2bd7)

Relevant — the current code still shows `build_wiki` calling `write_pages(..., remove_stale=False)` when no beliefs are found, and the broader manifest/removal logic is present in `reasons/build_wiki.py`.

## Beliefs

- `build-wiki-empty-run-preserves-existing-pages` — When `build_wiki` finds no beliefs, it writes only the index and calls `write_pages` with `remove_stale=False`, so earlier pages are left in place and reported under `"left"`.
- `manifest-ownership-controls-stale-removal` — A file is recorded as build-wiki-owned only if it did not exist before the build wrote it, or if the previous manifest named it with the hash of its content immediately before the build.
- `build-wiki-overwrites-but-does-not-own-foreign-page-files` — A non-owned file at a page’s name, or a case variant of it, may still be overwritten and reported under `"overwritten"`, but it is not recorded in the manifest for later removal.
- `manifest-entry-validation-requires-exact-real-file` — Manifest entries are honored only for exact bare names with actual case, regular files, and non-symlinks; case variants of pages being written are excluded.
- `manifest-written-before-pages-for-interruption-safety` — The manifest is written before any page and records each page’s old and new hash, so an interrupted build leaves no written page unrecorded.

## Maintenance Signals

No maintenance signals detected.
