---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: tests/test_build_wiki.py (4a7b744a)

## Relevance

The diff is still relevant. The new test class `TestConvergenceWithoutManifest` and `TestUserFilesSurvive` are additions to `tests/test_build_wiki.py`; the observation data confirms these are present in the current file (e.g., `tests/test_build_wiki.py:1101` `m.setattr(bw, "_write_file", interrupt)` matches the interrupted-build test added at the end of the diff, and the file's line count is 1140). The tests exercise `build_wiki` ownership/manifest behavior that the commit message describes, so the change's effects are visible.

## Explanation

The commit fixes a convergence bug in `build-wiki`'s manifest-based cleanup. Previously, a directory whose manifest was absent (older build, deleted, or truncated) never had its pages recorded, so every page kept being reported as overwritten and stale pages were never cleaned. The change introduces a content-comparison rule: before writing a page, if the file on disk already holds exactly the bytes the build is about to write, the file is adopted as the tool's own output and recorded; only files with different bytes are overwritten, reported once, and left unrecorded. This makes a manifest-less directory converge after one build (adopt on build #1, clean on build #2).

The accompanying tests lock in the safety half of the invariant: no sequence of builds removes a file whose present content the tool did not write. They cover user edits replacing/deleting page files, user edits surviving topic removal across multiple builds, case-variant filenames on case-insensitive filesystems, symlinks at page names (reported as overwritten but never recorded, hence never removed), and interrupted builds where a page was never written. The help text is also asserted to mention that "same bytes" count as the tool's output.

## Beliefs

- `build-wiki-adopts-equal-byte-files` — Before writing a page, `build_wiki` compares the existing file's bytes to the bytes it is about to write; equal bytes cause the file to be adopted into the manifest as tool output, while differing bytes are overwritten, reported in `"overwritten"`, and not recorded.
- `manifest-less-wiki-converges-after-two-builds` — A wiki directory whose manifest is absent, deleted, or truncated converges: the first build adopts equal-byte pages (reporting no overwrites) and the second build removes pages no longer produced via `"removed"`.
- `build-wiki-preserves-files-it-did-not-write` — `build_wiki` never removes a file whose current bytes differ from the recorded tool output; such files are reported in `"kept"` and survive even after their topic is dropped from the build.
- `manifest-tracks-page-content-for-removal-verification` — The `.build-wiki-manifest` associates each page filename with the content the tool wrote, so removal of a stale page can verify the file's present bytes still match before deleting it (test `_manifest_with(out, {"Alpha.md": content})`).
- `build-wiki-symlinks-are-reported-but-not-recorded` — A symlink at a page path is reported as `"overwritten"` during the writing phase but is not recorded in the manifest, so it is not removed when its topic is later dropped.

## Maintenance Signals

No existing beliefs were found via search matching `build-wiki manifest overwritten removed equal bytes` / `kept removed convergence`. However, any pre-existing belief asserting that `build_wiki` removal is purely manifest-name-based, or that a manifest-less directory reports its pages as overwritten forever, would now be outdated — the tool adopts equal-byte files and verifies content ownership before deleting.
