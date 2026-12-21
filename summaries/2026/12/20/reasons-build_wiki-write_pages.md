---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Function: write_pages in reasons/build_wiki.py

# `write_pages` — `reasons/build_wiki.py`

`write_pages` is the **deployment and garbage-collection step** of the wiki builder. It writes a dictionary of markdown pages into `output_dir` and deletes pages left over from *earlier builds* — while guaranteeing it never destroys files it cannot prove it owns (hand-edited pages, user files). Ownership is settled by a manifest file, `.build-wiki-manifest`, which records the sha256 of every file the tool has written. The whole function is a small crash-consistent transaction built around that manifest.

## 1. Purpose

`build_wiki` regenerates pages whose names are derived from topic labels; when topics change, old pages must go. But `output_dir` may also contain files the user wrote or edited. `write_pages` exists to make "clean up my own stale output" safe:

- **Never delete what you can't prove is yours.** Deletion requires the previous manifest to name the file *and* its current bytes to still hash to a recorded value.
- **Never lose track of what you wrote.** The manifest is rewritten *before* any page is written, so an interrupted build leaves no written page unrecorded (and thus still removable by the next build).

## 2. Contract

**Preconditions**
- `output_dir` is a path the process may create and write to.
- `pages` maps *bare* file names to text. Not enforced by the type system (see assumptions below).

**Postconditions** (on normal return)
- Every entry of `pages` is on disk as its UTF-8 encoding.
- The final manifest names exactly: owned pages written this build (one hash each — the new digest), plus `left` pages re-verified when `remove_stale=False`. Nothing else.
- No file was removed unless it was manifest-recorded, hash-verified, a plain `.md`, exactly listed in `output_dir`, and not written this build.

**Invariants** (hold at every crash point)
- Between the interim manifest write and the final one, the on-disk manifest contains the *union* of old hashes and new digests for every owned page, so whether a page on disk holds pre-build or post-build bytes, its hash is recorded.
- The sweep consults `previous` (the manifest read at entry), never the interim manifest, so removal decisions are immune to this build's own manifest rewrites.

**Assumptions not enforced by the type system**
- Page names are bare names: the code does `os.path.join(output_dir, name)` with no validation, so a key like `../x.md` escapes the directory; `sub/x.md` fails unless `sub/` exists.
- No page is named `.build-wiki-manifest` (such a page would be clobbered by the final manifest write).
- No two page names collide case-insensitively (on macOS/Windows they would clobber each other during the write loop).
- Page text is UTF-8-encodable (no lone surrogates), and all pages are `.md` (a recorded non-`.md` page can never be removed — removal requires the `.md` suffix).
- Single writer: no locking; concurrent builds on the same directory race.
- `_write_file` opens in `"wb"` and **follows pre-existing symlinks** at page paths — a symlink at a page name is written *through*, potentially outside `output_dir`. Only the manifest write is hardened against this (`mkstemp` O_EXCL + `os.replace`).
- The manifest itself is untrusted input, handled defensively (`_read_manifest` validates types; `_removable_path` requires the name to appear *exactly* as a directory entry, blocking `..`/path/case tricks stored in a tampered manifest).

## 3. Parameters

| Parameter | Meaning / edge cases |
|---|---|
| `output_dir` | Directory; created (with parents) if missing. The manifest lives inside it. If it exists as a *file*, `os.makedirs(..., exist_ok=True)` raises `FileExistsError`. |
| `pages: dict[str, str]` | `{bare filename: markdown text}`. A path that exists as a **directory** at a page name → not owned → the later `open(path, "wb")` raises `IsADirectoryError`. A **symlink** → not owned (listed `overwritten`) and written through to its target. An existing **plain file** is read and judged by the ownership predicate below. |
| `remove_stale: bool = True` | Whether recorded-but-unwritten pages are deleted. `False` keeps them (reported `left`) *and* re-records them. When no previous manifest exists, the flag is moot. |

**Ownership predicate** for each page name:

```python
owned = not os.path.lexists(path)                                  # new file
     or (is_plain_file(path)
         and (current_bytes == new_bytes                            # byte-equality adoption
              or sha256(current_bytes) in previous.get(name, ())))  # manifest proof
```

The byte-equality clause is what lets the tool take over a directory built by an older, manifest-less version in one build.

## 4. Return Value

```python
{"removed": [...], "kept": [...], "overwritten": [...], "left": [...]}
```

All values are lists of file-name strings. `removed`/`kept`/`left` come from iterating `sorted(previous)` (already sorted); `overwritten` is explicitly sorted at return.

| List | Condition | Manifest consequence |
|---|---|---|
| `removed` | Recorded, not written this build, plain `.md`, hash still matches; deleted | dropped |
| `kept` | Same, but current hash ∉ recorded hashes (hand-edited) | **dropped** — permanently exempt from future removal |
| `overwritten` | Page name existed and was not owned (user file / symlink / hand-edited page being rebuilt) | dropped; note the tool's replacement bytes are *not* recorded — the next build re-adopts it if it writes identical content (deterministic builds self-heal) |
| `left` | Would be `removed`, but `remove_stale=False` | re-recorded with the verified current hash |

Gaps to know: manifest entries that are missing on disk, non-`.md`, symlinks, or case-variants of a written page are silently dropped from the manifest and appear in **no** list. The function never encodes errors in the return value — exceptions propagate.

## 5. Algorithm

1. **Setup**: `makedirs(output_dir, exist_ok=True)`; `previous = _read_manifest(output_dir)` → `{name: set_of_hashes}`, `{}` if absent/unreadable.

2. **Plan & classify** (no writes yet): for each `(name, text)`, encode to bytes, evaluate the ownership predicate against the on-disk file and `previous`, and store `plan[name] = (data, sha256(data), owned)`. Non-owned names accumulate in `overwritten`.

3. **Interim manifest** (the crash-safety point): start from a deep copy of `previous`; for each planned page, if owned, union the *new* digest into its hash set (`setdefault(...).add(digest)` — a rebuilt page transiently has **two** hashes: before and after this build); if not owned, `pop` the name (the recorded content is about to be destroyed and the replacement isn't ours). Write the manifest **before any page**. From here on, any interruption leaves a manifest that correctly describes the disk: written pages are recorded with their written hash; unwritten old pages still match their old hash.

4. **Write pages**: each `plan` entry is written in dict order via `_write_file` (plain `open(path, "wb")`).

5. **Sweep** previous entries: build `recorded` = owned planned pages, each collapsed to `{new digest}`. Snapshot `entries = os.listdir(output_dir)` and `written_lower` (lowercased written names). For each `name` in `sorted(previous)`:
   - Skip if this build writes it exactly or case-insensitively (`written_lower` guard — on a case-insensitive filesystem, `Foo.md` and `foo.md` are the same file; without the guard the sweep could delete the just-written page, and with it, a case-sensitive system deliberately orphans the differently-cased old file rather than risk it).
   - `_removable_path` gate: must be a `.md` name ≠ manifest name, present **exactly** as a directory entry, and a plain non-symlink file. Otherwise skip (dropped from the manifest).
   - Hash the file: mismatch → `kept`; `remove_stale=False` → `left` and re-record `{digest}`; else `os.remove` → `removed`.

6. **Final manifest & report**: `_write_manifest(output_dir, recorded)` — the two-hash interim state collapses to the single new digest per owned name — then return the four lists.

## 6. Side Effects

- Creates `output_dir` (and parents) if missing.
- Reads the manifest, every plain file at a page name, and every removal candidate (full bytes, hashed).
- Writes the manifest **twice** (interim, final), each via temp file `.build-wiki-manifest.XXXX.tmp` + atomic `os.replace`.
- Overwrites every page path — including writing **through pre-existing symlinks**.
- Deletes verified stale files via `os.remove`.
- Transiently leaves the two-hash interim manifest on disk, observable by a concurrent reader.

## 7. Error Handling

- **Swallowed**: `_read_manifest` catches `OSError`, `ValueError` (bad JSON), `AttributeError` (non-dict top level) and returns `{}`. A corrupt/missing manifest degrades gracefully to "no prior ownership": nothing is removed, every existing file is judged fresh — byte-equality adoption still works.
- **Propagated**: everything else — `makedirs`/write/remove `OSError` (incl. `IsADirectoryError` for a directory at a page name), `UnicodeEncodeError` from `text.encode`, unreadable page files during the ownership check.
- `_write_manifest` catches `BaseException` only to unlink its temp file, then re-raises.
- If an exception escapes mid-sweep, the **interim manifest persists by design** — the next build sees a fully consistent ownership picture (hashes of both old and new content), and files already deleted are simply skipped next time (`name not in entries`).

## 8. Usage Patterns

The sole in-repo caller is `build_wiki`, which assembles the *complete* page set first (`index.md` + one page per group), then makes one call:

```python
cleanup = write_pages(output_dir, pages, remove_stale=bool(groups))
return {"output_dir": ..., "pages": ..., "total_nodes": ..., **cleanup}
```

`remove_stale=bool(groups)` is deliberate: a build with no groups writes only `index.md`, and deleting every topic page because *this invocation* matched nothing would be destructive — so stale pages are `left`, still recorded.

Caller obligations: supply sanitized bare names (build_wiki gets them from `_page_name` slug rules + `_RESERVED_SLUGS`); treat non-empty `overwritten`/`kept`/`left` as user-facing warnings, since they signal content the user may care about.

## 9. Dependencies

- **stdlib**: `os` (paths, `makedirs`, `lexists`, `listdir`, `remove`, `replace`), `hashlib.sha256` (via `_sha256`), `json`, `tempfile.mkstemp`.
- **module-local helpers**: `_read_manifest`, `_write_manifest`, `_write_file`, `_file_hash`, `_is_plain_file`, `_removable_path`, `_sha256`, `MANIFEST_NAME`.
- No external or LLM dependencies — the LLM synthesis path lives entirely upstream in `build_wiki`.

---

## Topics to Explore

- [function] `reasons/build_wiki.py:_read_manifest` — The tolerant manifest parser: accepts a string or list of hashes per name, validates every type, and returns `{}` on any malformation; explains how mid-build two-hash states round-trip.
- [function] `reasons/build_wiki.py:_write_manifest` — Atomic manifest replacement via `mkstemp` (O_EXCL) + `os.replace`, and why it is hardened against symlink attacks when page writes are not.
- [function] `reasons/build_wiki.py:_removable_path` — The deletion gate: bare exact-name match against `os.listdir`, plain-`.md`-only rule that blocks path traversal and case-variant removals seeded via a tampered manifest.
- [function] `reasons/build_wiki.py:build_wiki` — The only caller; shows how page names are sanitized (`_page_name`, `_RESERVED_SLUGS`) before reaching `write_pages`, and why `remove_stale=bool(groups)`.
- [file] `tests/test_build_wiki.py` — Behavioral coverage of ownership, hand-edited pages, stale removal, interrupted builds, and case collisions.

## Beliefs

- `interim-manifest-prevents-orphaned-pages` — The manifest is rewritten before any page file, recording each planned page's new digest alongside the old hashes, so a build interrupted at any point leaves no written page unrecorded.
- `stale-removal-requires-verified-ownership` — `write_pages` deletes a file only when the previous manifest names it, this build writes no page with that exact or case-insensitive name, the name appears exactly in `os.listdir(output_dir)` as a plain `.md` file, and its current sha256 matches a recorded hash.
- `byte-equality-enables-adoption` — A file whose current bytes equal the bytes this build writes is treated as owned even without a manifest record, letting the tool take over a manifest-less directory in a single build.
- `hand-edit-causes-unrecording` — A previously recorded page whose content hash no longer matches is reported under `kept` and omitted from the final manifest, so no later build will remove it.
- `remove-stale-false-preserves-ownership-records` — With `remove_stale=False`, verified stale pages are reported under `left` and re-recorded with their current hash, keeping them removable by a later build.
