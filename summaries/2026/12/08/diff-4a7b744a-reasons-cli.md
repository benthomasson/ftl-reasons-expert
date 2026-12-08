---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: reasons/cli.py (4a7b744a)

## Relevance

The diff edits the `build-wiki` subparser description in `reasons/cli.py`. The observations confirm the surrounding text is still present in the current file (`reasons/cli.py` line 4137: `"records the files it creates in DIR/.build-wiki-manifest and "`, exactly the context line in the diff). Line numbers match the diff's `@@ -4132` hunk, so the change (the added "already holds the same bytes… counts as the tool's output" clause) is still live. The diff is relevant.

## Explanation

The commit is a behavioral fix in `build-wiki` whose only change *in the shown file* is to the user-facing description; the implementation lives in `reasons/build_wiki.py` (not shown). What the change reveals:

- **Problem**: a directory with no manifest (built by an older version, or from a deleted/truncated manifest) was never cleaned. Every page got classified as "overwritten" and was never recorded in the manifest, so the directory could not converge — each build kept re-reporting every page as an overwrite of a "foreign" file.
- **Design decision**: a file whose bytes *just before the build* equal exactly what the build is about to write is treated as the tool's own prior output and is *recorded* in the manifest. This lets a manifest-less directory re-establish ownership and converge after a single build.
- **Complementary rule**: a file at a page name whose bytes *differ* from what the build writes is overwritten, reported once, and *not* recorded — so the tool won't later delete user content it merely overwrote.
- **Safety invariant**: "no sequence removes a file whose present content the tool did not write." This is the property the added tests (attack cases) assert.
- The byte-equality check acts as a fallback ownership test when the manifest is absent, truncated, or unparseable (the tests write `"not json"` and truncated manifests).

## Beliefs

- `build-wiki-records-byte-matching-pages` — When a file at a page's path already holds the exact bytes the build is about to write, build-wiki records it in `.build-wiki-manifest` as its own output so a directory without a manifest converges after one build.
- `build-wiki-overwrites-foreign-bytes-without-recording` — A file at a page name whose pre-build bytes differ from the build's output is overwritten, reported once, and deliberately *not* recorded in the manifest.
- `byte-equality-serves-as-manifest-fallback` — Byte equality with the build's output is the ownership test used when the manifest is missing, deleted, truncated, or unparseable (e.g. `"not json"`), letting build-wiki attribute prior output it would otherwise report as a foreign overwrite.
- `build-wiki-never-removes-unwritten-content` — Across any sequence of builds, build-wiki never removes a file whose present content it did not write; the manifest-cleanup step only deletes files it can attribute to its own past output.
- `build-wiki-help-documents-byte-equality-rule` — The `build-wiki` CLI description states the contract that "a file that already holds the same bytes the build writes there counts as the tool's output," alongside the existing overwrite-and-report rule for differing bytes.

## Maintenance Signals

No maintenance signals detected — `reasons_search` for "build-wiki manifest overwritten recorded file removal safety", "same bytes tool output no sequence removes file present content", and "build-wiki pages manifest convergence safety" returned no existing beliefs. If a future belief is added asserting that build-wiki *only* records files it newly created (the pre-fix contract), it would now be stale: byte-identical pre-existing files are also recorded.
