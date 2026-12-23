---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Function: test_case_variant_of_a_page_is_ignored in tests/test_build_wiki.py

# `test_case_variant_of_a_page_is_ignored`

A regression test in `TestManifestContainment` (class docstring: *"Each check on a manifest entry, alone, keeps a user's file"*). It pins one specific safety check in `build_wiki`'s stale-page cleanup: manifest entries must be matched against real directory entries **exactly and case-sensitively**, so a manifest entry like `ALPHA.md` can never be used to delete the real page `alpha.md` — even on a case-insensitive filesystem where the path `out/"ALPHA.md"` resolves to that very file and the recorded digest matches its bytes.

## 1. Purpose

Background: `build_wiki` writes `index.md`, one `<slug>.md` per topic, and a manifest `.build-wiki-manifest` recording `{filename: sha256}` for everything it wrote. On the next build it uses that manifest to remove its own stale output (pages whose topic disappeared) while preserving user files: a file is removed only if a manifest entry names it *and* its current bytes still hash to the recorded digest (i.e., the user hasn't edited it — see `test_page_edited_after_the_build_is_kept`).

Because the manifest is plain JSON on disk, it is effectively **untrusted input** — it can be corrupt, hand-edited, or written by another version of the tool. `TestManifestContainment` verifies that each individual validation check causes a suspicious entry to be *ignored* rather than acted on.

This test isolates the **exact-name check**. The forged manifest lists `ALPHA.md` alongside `alpha.md`, both digesting to the real page's content. On macOS/Windows (case-insensitive by default), `open(out / "ALPHA.md")` succeeds and returns `alpha.md`'s bytes, so *every* check except exact name matching passes. A naive "digest matches → unlink" cleanup would delete `alpha.md` — a page the build just wrote — via the bogus entry. The test asserts that can't happen.

It still runs (unskipped) on Linux, where it guards against implementations that normalize case when resolving manifest entries (e.g., lowercasing a name before stat/unlink). Contrast `test_page_written_under_another_case_is_not_removed`, which covers the complementary scenario but must `pytest.skip` on case-sensitive filesystems via the `_case_insensitive` probe; this test needs no skip because it never creates a case-variant file on disk.

## 2. Contract

- **Preconditions**: pytest supplies `tmp_path`; the module-level helpers `_details` and `_manifest_with` are in scope; `build_wiki` builds deterministically (byte-identical pages across runs).
- **Behavior pinned**: during cleanup, a manifest entry may cause a removal only when the entry's name is byte-for-byte equal to the file's actual directory-entry name — in addition to the other containment checks exercised by sibling tests (plain name directly in the output dir, not `./`-prefixed, not in a subdirectory, not a symlink, not outside the dir). A case variant of a page name is treated as "no such file."
- **Postcondition asserted**: after the second build, `out/alpha.md` exists. Nothing is asserted about `ALPHA.md` — on a case-insensitive FS there is no separate file; on Linux it never existed.
- **Invariant**: *a build never removes a file through a manifest entry whose spelling differs from the file's own name* — the same "never delete what you can't prove you wrote" property protected across `TestOwnership`, `TestStalePages`, and `TestUserFilesSurvive`.

The test also leans on an ordering fact pinned elsewhere (`test_page_written_before_an_interruption_is_recorded`): pages are written **before** cleanup runs. If cleanup ran first, a buggy deletion of `alpha.md` would be masked by the rewrite, and this test would pass vacuously.

## 3. Parameters

- `self` — the `TestManifestContainment` instance; used only to reach the class helper `_build`.
- `tmp_path` — pytest's built-in per-test `pathlib.Path` to a fresh, auto-cleaned temp directory.

No DB fixture is used. The test calls the module-level `build_wiki(details, groups, out)` directly with hand-built dicts (via `_details`), bypassing `api.build_wiki` and SQLite entirely — which is what keeps the `TestManifestContainment` tests fast and hermetic.

## 4. Return Value

`None`, like every pytest test. Success means the function completes without raising; failure is either the final `AssertionError` or any exception escaping `build_wiki`. pytest ignores non-None returns, so the build result must not be returned.

## 5. Algorithm

1. `out = tmp_path / "wiki"; out.mkdir()` — create the output directory explicitly; the test forges state into it and controls its creation.
2. `page = self._build(out)` — first build: `build_wiki(_details("node-a"), {"alpha": ["node-a"]}, str(out))`. Writes `alpha.md`, `index.md`, and a manifest recording both with sha256 digests. Note the local name `page` is misleading — it holds the build **result dict** (`pages`, `removed`, `kept`, `overwritten`, `left`), and it's unused.
3. `content = (out / "alpha.md").read_bytes()` — capture the exact bytes the tool wrote, so the forged digests match what a case-insensitive lookup of `ALPHA.md` would read.
4. `_manifest_with(out, {"ALPHA.md": content, "alpha.md": content})` — overwrite the real manifest with a forged one: `{"files": {"ALPHA.md": <sha256(content)>, "alpha.md": <sha256(content)>}}`. This simulates a corrupted / hand-edited / foreign-version manifest. The `alpha.md` entry keeps the forgery realistic (it's what the tool itself would have recorded) so the *only* thing that can kill the page is the case-variant twin; the twin's digest matches, so every check except exact-name-match passes — isolating exactly one containment rule, per the class docstring. (`index.md` is dropped from the record; irrelevant to the assertion.)
5. `self._build(out)` — second build: rewrites `alpha.md` and `index.md`, then runs cleanup against the forged old manifest. Correct behavior: `alpha.md` is a page the current build just wrote; `ALPHA.md` matches no directory entry by exact name and is ignored — it must *not* be resolved through case-insensitive path lookup to `alpha.md` and unlinked.
6. `assert (out / "alpha.md").exists()` — the page survived both manifest entries.

A possible strengthening: also assert on the second build's result (e.g., that `removed` is empty), though the filesystem state is the observable that actually matters.

## 6. Side Effects

Filesystem I/O confined to `tmp_path`:

- creates `wiki/`; writes `alpha.md`, `index.md`, and `.build-wiki-manifest` twice;
- overwrites the manifest with forged JSON;
- the deletion-under-test (unlinking `alpha.md` via the `ALPHA.md` entry) is the side effect asserted **not** to occur.

No database, no network, no LLM calls (`build_wiki` is invoked without `model=`, so `generate_wiki_page` is never reached — pinned by `test_no_llm_mode_no_invoke`), and no monkeypatching.

## 7. Error Handling

The test itself has none — any exception fails it. What it pins about production error semantics: unusable manifest entries are **silently ignored**, not raised and not acted on. This fail-safe stance is consistent across the suite: `test_malformed_manifest_removes_nothing` (non-JSON manifest), `test_manifest_paths_outside_dir_are_ignored`, `test_spelling_of_a_user_file_inside_dir_is_ignored`, `test_symlink_named_by_the_manifest_survives`, `test_file_in_a_subdirectory_is_ignored`. Anything that doesn't unambiguously look like "the tool's own untouched output" is left alone.

## 8. Usage Patterns

- Run directly: `pytest tests/test_build_wiki.py::TestManifestContainment::test_case_variant_of_a_page_is_ignored`.
- Follows the class pattern: forge a manifest violating exactly **one** containment rule, rebuild via the shared `_build` helper, assert the at-risk file survives.
- Doubles as executable documentation of the manifest's on-disk schema (name → sha256 hex digest under a `files` key) and of the fact that cleanup is driven by whatever manifest is on disk at build time (pinned behaviorally by `TestConvergenceWithoutManifest`).

## 9. Dependencies

- `reasons.build_wiki.build_wiki` — the module-level builder imported at the top of the test file (not the `api` wrapper, not the CLI).
- `_details` (test-file module helper) — builds minimal node-detail dicts.
- `_manifest_with` (test-file module helper) — writes forged manifests using `hashlib.sha256` and `json`.
- pytest: collection by `test_` prefix, the `tmp_path` fixture, plain-class grouping.
- Indirectly exercises `reasons/build_wiki.py` internals (`_write_file`, `_write_manifest`, and the cleanup logic) — not imported here, but they are the subject under test.

### Assumptions not enforced by the type system

- The manifest filename (`.build-wiki-manifest`) and schema (`{"files": {name: sha256-hex}}`) are hardcoded string knowledge shared between production code and `_manifest_with`.
- Builds are deterministic: the second build must produce byte-identical `alpha.md` so the forged digest still matches. If page output ever embedded timestamps or randomness, the digest would mismatch, the file would look user-edited, and this test would silently weaken.
- The topic `"alpha"` slugs to `alpha.md` (via `_page_name`), making the case variant a one-letter change from the real name.
- Pages are written before cleanup (see Contract), which is what makes the final existence assertion meaningful.

## Topics to Explore

- [function] `reasons/build_wiki.py:build_wiki` — The production function under test; read the cleanup loop to see the full set of containment checks (exact name match, symlink, direct child, digest) and the write-then-clean ordering.
- [function] `tests/test_build_wiki.py:_manifest_with` — The manifest-forging helper that documents the on-disk schema every containment test relies on.
- [general] `case-insensitive-filesystems` — How macOS/Windows resolve `ALPHA.md` to `alpha.md` through stat/open/unlink, and why exact-name matching against directory entries — not path resolution — is the safe pattern.
- [file] `tests/test_build_wiki.py` — The surrounding `TestOwnership`, `TestStalePages`, `TestConvergenceWithoutManifest`, and `TestUserFilesSurvive` classes that jointly specify the "never delete a file the tool didn't write" invariant.
- [function] `tests/test_build_wiki.py:_case_insensitive` — The runtime probe sibling tests use to skip on case-sensitive filesystems; contrast with this test, which deliberately avoids needing it.

## Beliefs

- `manifest-entry-requires-exact-name-match` — A manifest entry can trigger removal only of a file whose directory-entry name equals the entry byte-for-byte, so `ALPHA.md` never targets `alpha.md`, even when a case-insensitive filesystem resolves the path and the sha256 digest matches.
- `build-wiki-manifest-maps-names-to-sha256` — `.build-wiki-manifest` stores `{"files": {filename: sha256-hexdigest}}` for every file a build wrote, and a later build uses it to distinguish its own stale output from user-edited files.
- `case-variant-test-runs-on-every-filesystem` — Unlike `test_page_written_under_another_case_is_not_removed`, this test has no `_case_insensitive` skip guard because it never creates a file under a case-variant name, yet it still catches case-normalizing cleanup implementations on Linux.
- `build-wiki-writes-pages-before-cleanup` — Stale-page cleanup runs after the current build writes its pages, so the final `alpha.md` existence assertion cannot be masked by a rewrite.
- `unusable-manifest-entries-are-ignored-silently` — Manifest entries failing any containment check (nonexistent file, case mismatch, `./` prefix, subdirectory path, symlink, outside path) or a wholly malformed manifest remove nothing and raise nothing.
