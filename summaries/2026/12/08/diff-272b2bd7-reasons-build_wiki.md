---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: reasons/build_wiki.py (272b2bd7)

Step 1: **Relevant** — the current code still contains the new manifest helpers, the `write_pages(..., remove_stale=True)` signature, and the `remove_stale=bool(groups)` call, so this diff is reflected in the current file.

The change fixes an ownership/cleanup bug: build-wiki must not treat a pre-existing user file that happens to sit at a page’s filename as tool-owned, must not delete it later, and must avoid removing any files when a build produces no topic pages. Ownership is now established by creation during the build or by matching a hash recorded in the previous manifest. The manifest also becomes tolerant of old and new hashes during an in-progress build, and removal is restricted to exact, plain, non-symlink manifest entries in the output directory.

## Beliefs

- `build-wiki-manifest-records-only-owned-pages` — `write_pages` records a page only when its path did not exist before the build or the previous manifest contains the hash of the existing plain file immediately before overwrite; otherwise the file is overwritten but omitted from the manifest and reported under `overwritten`.
- `empty-wiki-build-never-removes-stale-pages` — `build_wiki` calls `write_pages(..., remove_stale=bool(groups))`, so a build with no groups leaves earlier manifest pages in place and reports them under `left` rather than deleting them.
- `removable-manifest-entries-require-exact-plain-md-files` — `_removable_path` only permits deletion when the name is an exact entry of `os.listdir(output_dir)`, ends in `.md`, is not the manifest, is a regular non-symlink file, and is not a case variant of a page being written.
- `manifest-values-support-one-or-more-hashes` — `_read_manifest` normalizes manifest values from either a string or a list of strings into sets; `_write_manifest` serializes a singleton hash as a string and multiple hashes as a sorted list.
- `manifest-write-is-atomic-and-precedes-page-writes` — `_write_manifest` uses `tempfile.mkstemp` with exclusive creation plus `os.replace`; `write_pages` writes an interim manifest with old/new hashes before writing any page, then rewrites the final manifest after cleanup.

## Maintenance Signals

No matching existing beliefs were found via search. If present, these classes of belief are now outdated:

- `write-pages-return-contract` — Any belief that `write_pages` returns only `removed` and `kept` is outdated; it now also returns `overwritten` and `left` and accepts `remove_stale`.
- `build-wiki-manifest-schema` — Any belief that the manifest maps every filename directly to a single SHA-256 string is outdated; values may be lists during an in-progress build and are read as sets.
- `stale-pages-are-always-removed` — Any belief that stale manifest-owned pages are always deleted is outdated; when `remove_stale=False`, they are kept recorded and reported under `left`.
