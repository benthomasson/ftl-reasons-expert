---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Function: _write_manifest in reasons/build_wiki.py

# `_write_manifest` — `reasons/build_wiki.py`

`_write_manifest` is the writer half of the build-wiki manifest system. It serializes a `{file name: set of SHA-256 digests}` mapping into `<output_dir>/.build-wiki-manifest`, replacing any previous manifest **atomically**. The manifest is the coordination point between successive `reasons build-wiki` runs: the next build reads it (via `_read_manifest`) to decide which `.md` files it owns, which stale ones it may delete, and which hand-edited ones it must leave alone. All *policy* lives in `write_pages`; this function is a pure, policy-free serialization + atomic-publish helper.

## 1. Purpose

- Persist the tool's file-ownership record so the *next* build can clean up after itself (remove pages it no longer writes, keep files that were hand-edited).
- Guarantee that the manifest on disk is never partially written — an interrupted or concurrent read always sees a complete JSON document.
- Never write "through" a file or symlink a user left at a predictable temp name (a classic symlink-attack mitigation).

## 2. Contract

**Preconditions**
- `output_dir` exists and is writable. Not enforced here — `write_pages` does `os.makedirs(output_dir, exist_ok=True)` first; if the dir is missing, `mkstemp(dir=...)` raises `FileNotFoundError`.
- `files` is `{str: set[str]}` — bare file names (no path separators) mapped to sets of SHA-256 hex digests.

**Postconditions**
- Success: `<output_dir>/<MANIFEST_NAME>` is a complete JSON document with keys `"about"` and `"files"`; the temp file no longer exists under its temp name (it was renamed into place).
- Failure: the previous manifest is **untouched** (the rename never ran), no `.build-wiki-manifest.*.tmp` file remains, and the original exception propagates.

**Invariants**
- At every instant, the manifest path holds either the complete old manifest or the complete new one — guaranteed by same-directory `mkstemp` + `os.replace` (a `rename(2)`, atomic within one filesystem).
- Deterministic output bytes: same `files` input → byte-identical manifest (keys sorted, multi-hash lists sorted), apart from the random temp name.

## 3. Parameters

**`output_dir: str`** — directory that receives the wiki pages; the manifest is placed directly inside it. Must exist.

**`files: dict[str, set[str]]`** — name → digests of every byte-content state that counts as "the tool's own output" for that file. Normally each set has exactly one element (the content just written). The two-hash case occurs only in the **interim** manifest `write_pages` writes mid-build: a name carries both the pre-build and post-build digests, so a crash at any point leaves the on-disk file still recognized as owned (this is why `_read_manifest`'s docstring mentions "while a build runs it may have two").

Edge cases:
- `{}` → manifest with `"files": {}`; the tool owns nothing, so the next build removes nothing.
- An *empty set* value serializes as `[]`, but `_read_manifest` drops such entries (`if kept:`) — a silent no-op callers never produce.
- **Type-system footgun:** passing a bare `str` instead of a set is not rejected. `len(h)` becomes the string's length, `next(iter(h))` yields a *character*, and `sorted(h)` yields a list of characters — garbage hashes written without any exception. Similarly, `bytes` digests or mixed-type keys raise `TypeError` only later, inside `sorted`/`json.dump`.

## 4. Return Value

`None`. There is no partial-success mode: either `os.replace` returned (the new manifest is live) or an exception propagates and aborts the whole build. Callers must handle `OSError` (and the unlikely `TypeError`).

## 5. Algorithm

1. **Build the payload.** `"about"` is a fixed human-readable note for anyone who finds the dotfile. `"files"` is a comprehension over `sorted(files.items())` (deterministic byte order): a one-element set collapses to its single digest as a JSON string (`next(iter(h))`); otherwise `sorted(h)` is emitted as a JSON array. This asymmetric compact encoding is exactly mirrored by `_read_manifest`, which accepts a `str` or a list of `str` per name.

   ```json
   {
     "about": "Files written by 'reasons build-wiki'; ...",
     "files": {
       "index.md": "a3f9…",
       "topic-x.md": ["0d11…", "c7aa…"]
     }
   }
   ```

2. **Create the temp file.** `tempfile.mkstemp(dir=output_dir, prefix=MANIFEST_NAME + ".", suffix=".tmp")` returns `(fd, tmp)`. Two properties matter:
   - **Same directory** → the subsequent `os.replace` is a same-filesystem rename, i.e. atomic. (A cross-device `os.replace` would raise; keeping the temp file in `output_dir` precludes that.)
   - **`O_CREAT|O_EXCL`** → the file is *always newly created* at a random, non-existent name. It can never open a file or symlink a user left under a similar name — the guarantee the docstring describes. The file is created mode `0600` (mkstemp default), which the final manifest inherits after the rename.

3. **Write.** `os.fdopen(fd, "w")` wraps the raw descriptor in a text-mode handle — the `with` ensures the fd is closed even if `json.dump` raises. `indent=2` pretty-prints; json's default `ensure_ascii=True` makes the output pure ASCII regardless of file names, which is what makes the *locale-dependent* text encoding harmless. A trailing `"\n"` is appended for POSIX-tool friendliness.

4. **Publish.** `os.replace(tmp, os.path.join(output_dir, MANIFEST_NAME))` atomically swaps the new file in. If the destination were a symlink, `rename` replaces the *link itself*, not its target. There is no code after this line — success cannot subsequently fail.

5. **Clean up on failure.** `except BaseException` (deliberately wider than `Exception`, so Ctrl-C and `SystemExit` also trigger cleanup): unlink `tmp` if it still exists (`os.path.lexists` is lstat-based and doesn't follow links — the defensive choice), then `raise` to re-raise the original exception.

## 6. Side Effects

- Creates and renames a file; **wholly replaces** `<output_dir>/.build-wiki-manifest`. Note the resulting file has `0600` permissions (from `mkstemp`), not the usual `0644` — relevant if the output directory is shared.
- The manifest is a *persistent delete permit list*: the next build's `write_pages`/`_removable_path` deletes files based on what this function wrote. Treat it as load-bearing state.
- **No `fsync`** anywhere: `close()` flushes to the OS, so atomicity holds against exceptions and concurrent readers, but not against power loss. The manifest-before-pages ordering in `write_pages` is a best-effort crash-recovery story, not a durability guarantee.
- No network calls, no global state, no logging.

## 7. Error Handling

- Nothing is swallowed. The only "handling" is temp-file cleanup followed by re-raise.
- Possible exceptions: `FileNotFoundError`/`PermissionError`/other `OSError` from `mkstemp`, the write, `os.replace`, or the cleanup `unlink`; `TypeError` from `sorted` (mixed key types) or `json.dump` (non-serializable values).
- The cleanup `os.unlink` itself could fail and mask the original exception — remote, since `mkstemp` just created the file in a writable directory.
- A SIGKILL between `mkstemp` and `os.replace` leaves a stray `.build-wiki-manifest.<random>.tmp`. This is inert: the removal logic only ever considers names ending in `.md`, and the temp name ends in `.tmp`. The prefix/suffix at least make strays identifiable to a human.
- `mkstemp` sits *outside* the `try` because it cleans up after itself on failure; the try begins only once `tmp` exists and needs unlinking.

## 8. Usage Patterns

Called exactly twice from `write_pages`, which owns all policy:

1. **Interim**, *before any page is written*: `interim` = previous manifest's hashes ∪ the new digest for each *owned* planned page (a name may then carry two hashes), minus pages that will overwrite non-owned files (`interim.pop`). This is the crash-safety ordering: an interrupted build leaves no written page unrecorded.
2. **Final**, after pages are written and stale files handled: `recorded` = one digest per owned page, plus re-recorded "left" files (`remove_stale=False`). Hand-edited "kept" files are deliberately *dropped* here.

Caller obligations: create `output_dir`, compute digests with `_sha256`, decide ownership, and keep the manifest consistent with the bytes actually on disk. There is **no locking** — two concurrent builds race on the manifest (last rename wins) and on the pages themselves.

## 9. Dependencies

- **stdlib:** `tempfile.mkstemp`, `os.fdopen`, `os.replace`, `os.path.lexists`, `os.unlink`, `os.path.join`, `json.dump`.
- **module-local:** the constant `MANIFEST_NAME` (`.build-wiki-manifest`); the reader counterpart `_read_manifest`; digests come from `_sha256`. Indirectly serves `write_pages` → `build_wiki` → the `reasons build-wiki` CLI.

**Assumptions not enforced by the type system:** values are sized collections of `str` (never `str` themselves); digests are well-formed SHA-256 hex; names are bare filenames; `output_dir` exists; tmp and target share a filesystem (guaranteed by construction); manifest keys round-trip through `_read_manifest`'s tolerant parsing.

---

## Topics to Explore

- [function] `reasons/build_wiki.py:_read_manifest` — The tolerant reader whose parsing must stay in lockstep with this writer's singleton-string / sorted-array encoding.
- [function] `reasons/build_wiki.py:write_pages` — Owns all the policy: ownership rules, the interim-manifest crash-safety ordering, and the removed/kept/left classification driven by this manifest.
- [function] `reasons/build_wiki.py:_removable_path` — The guard constraining what a later build may delete based on manifest entries (bare `.md` names, plain files, exact directory entries only).
- [general] `atomic-write-patterns` — mkstemp + same-directory rename vs. fsync-based durability; why this function is atomic against exceptions and concurrent readers but not power loss.
- [file] `tests/test_build_wiki.py` — Tests covering manifest round-trips, interrupted builds, hand-edited files, and stale-page removal.

## Beliefs

- `write-manifest-publishes-atomically` — The new manifest becomes visible via a single same-filesystem `os.replace` of a `mkstemp` file, so a reader can never observe partially written JSON at `.build-wiki-manifest`.
- `write-manifest-prevents-symlink-write-through` — `mkstemp`'s `O_EXCL` creation guarantees the temp file is always newly created, so the tool never writes through a file or symlink a user left under a similar name.
- `write-manifest-maps-singleton-set-to-json-string` — A one-element hash set serializes as a JSON string while a multi-element set serializes as a sorted JSON array, and `_read_manifest` parses both forms back into sets.
- `write-pages-writes-manifest-before-pages` — `write_pages` calls `_write_manifest` before writing any page (with merged old-and-new hashes) and again at the end, so an interrupted build leaves no written page unrecorded.
- `write-manifest-catches-baseexception-for-cleanup` — The `except BaseException` block unlinks the temp file before re-raising, so even a KeyboardInterrupt mid-write leaves no stray `.build-wiki-manifest.*.tmp` file.
