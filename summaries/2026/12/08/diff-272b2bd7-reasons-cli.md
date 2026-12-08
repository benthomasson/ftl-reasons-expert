---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: reasons/cli.py (272b2bd7)

## Step 1: Relevance Check

The diff targets `reasons/cli.py`. The current `cmd_build_wiki` body (from the observations) still contains the exact `left` and `overwritten` print blocks added by this diff:

```python
if result.get("left"):
    print(f"  No pages written, so nothing was removed: ...")
if result.get("overwritten"):
    print(f"  Overwrote {len(result['overwritten'])} file(s) no earlier build recorded: ...")
```

The added result keys (`left`, `overwritten`) are also documented in the current `api.build_wiki` docstring and are populated by `write_pages` (referenced at `reasons/build_wiki.py:642`). The change is **still relevant**.

## Step 2: Beliefs

The commit is primarily a semantic change to what the manifest *claims ownership of*, with `cli.py` exposing the two new outcome categories (`left`, `overwritten`). The motivation: a user file at a page's name was previously adopted into the manifest and then deleted by a later build; now the manifest only owns files build-wiki actually created.

## Beliefs

- `build-wiki-manifest-records-only-created-files` — The build-wiki manifest records a file only if it did not exist before the build wrote it, or if the previous manifest named it with the content hash matching just before the build; it never records files it merely overwrote.

- `build-wiki-overwrites-user-files-without-recording` — When a user file already occupies a page's name (or a case variant), build-wiki overwrites it, reports it under the `overwritten` result key, and deliberately omits it from the manifest so no later build removes it.

- `empty-build-writes-index-and-removes-nothing` — A build that finds no beliefs writes only `index.md` via `write_pages(..., remove_stale=False)`, removes nothing, and reports earlier pages it left in place under the `left` result key.

- `manifest-written-before-pages-with-old-and-new-hash` — The manifest is written before any page is written and records each page's old and new content hash, so an interrupted build never leaves a written page unrecorded.

- `build-wiki-cleanup-result-includes-removed-kept-overwritten-left` — `api.build_wiki` returns a dict whose cleanup lists are `removed`, `kept`, `overwritten`, and `left` (merged from `write_pages`), and `cmd_build_wiki` prints each when non-empty.

## Maintenance signals

No matching existing beliefs were found via search, but the following kind of stale belief should be watched for:

- Any belief of the form *"build-wiki records all files it writes in `.build-wiki-manifest` and removes stale pages"* is now outdated: the manifest records only files build-wiki *creates* (or verifiably owned before), user files at page names are overwritten but **not** recorded, and a zero-belief build removes nothing and only reports `left`. Those beliefs should be narrowed to "record only created/owned files" and to the empty-build carve-out.
