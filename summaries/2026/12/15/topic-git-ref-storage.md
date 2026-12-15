---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: How Git resolves refs from loose files under `.git/refs/` and from `.git/packed-refs`.

# How Git Resolves Refs from `.git/refs/` and `.git/packed-refs`

## Important caveat about these observations

The codebase surveyed here is the **`reasons` Python package** (`reasons/`, `reasons_lib/`, `tests/` — see `list_repo_root`). It does **not** contain Git's ref-resolution implementation:

- `search_packed_refs` → `total_count: 0` — no source file in the repo parses or writes `packed-refs`.
- `search_ref_resolution_symbols` (`resolve_ref|read_ref|parse_ref|…`) → `total_count: 0` — no `resolve_ref`-style function exists anywhere in the tree.
- Every hit in `search_loose_refs_paths` is either **sample hook scripts** (`.git/hooks/pre-rebase.sample:22`, `update.sample:71-113`), **configuration** (`.git/config:8`, `:11`), or **literal on-disk ref data** (`.git/HEAD:1`, `.git/refs/remotes/origin/HEAD:1`, `.git/packed-refs:2-16`).

So the observations give us Git's *data layout* as produced by the installed Git, but **not** the code that reads it. What follows is how Git's own ref backend consumes exactly these artifacts; the observed files are cited as evidence of each storage form. What is missing is explicitly listed at the end of the main section.

---

## 1. Two storage forms on disk

Git's `files` ref backend stores refs in two places and consults them in a fixed order.

### Loose refs — one file per refname under `.git/refs/`

Path is the refname relative to `.git/`:

```
.git/refs/heads/<branch>
.git/refs/tags/<tag>
.git/refs/remotes/<remote>/<branch>
```

The observed tree confirms this layout is live: `.git/refs/remotes/origin/HEAD` exists as a real file. File contents take one of two shapes:

| Shape | Content | Meaning |
|---|---|---|
| Direct | 40-hex (SHA-1) or 64-hex (SHA-256) OID + `\n` | Ref points at an object |
| Symbolic | `ref: <refname>\n` | Ref is an alias for another ref |

Both shapes appear in the observations:

- `.git/HEAD:1` → `ref: refs/heads/main` — symbolic, pointing at the branch.
- `.git/refs/remotes/origin/HEAD:1` → `ref: refs/remotes/origin/main` — a **second** symbolic ref, one level down inside `.git/refs/`. This is the classic `origin/HEAD` remote-alias pattern.

### Packed refs — a single file `.git/packed-refs`

One line per ref, sorted by refname:

```
<hex-oid> SP <refname> LF
```

Observed directly in `.git/packed-refs:2`:

```
27e2f8f2ea5ecc918413f0aecb88c430886573dd refs/remotes/origin/258-hive-proposal-lifecycle
```

Repeated on lines 3–16 for `refs/remotes/origin/add-api-llm-providers`, `…add-contradictions-command`, `…add-deduplication-metadata`, `…add-justification-defeaters`, `…add-reasons-ask`, `…add-repair-action-metadata`, `…add-update-command`, `…add-verify-belief`, `…ask-mcp-adapters`, `…cap-derived-prompt`, `…ci/test-workflow`, `…classify-defeaters`, `…cluster-list`, `…compact-no-synth-format`.

Two format details not exercised by these lines but part of the contract:

- An optional first line `# pack-refs with: peeled fully-peeled sorted` advertises capabilities. The **`sorted`** trait is what allows the reader to binary-search instead of linear-scan.
- For annotated tags, a following line `^<peeled-oid>` records the OID the tag ultimately points at, so `git rev-parse v1.0^{}` needs no object lookup.

Note that **`packed-refs` only holds direct OIDs** — there is no syntax for `ref:` inside it. Symbolic refs are therefore *always* loose, which is exactly why `.git/HEAD` and `.git/refs/remotes/origin/HEAD` are loose files in this repo rather than entries in `.git/packed-refs`.

---

## 2. The resolution algorithm

For a lookup of, say, `refs/heads/main`:

1. **Validate the refname** — reject invalid components (`..`, `~`, `^`, `:`, control chars, trailing `.lock`, etc.) before touching disk, so user input can never escape `.git/refs/`.

2. **Read the loose file first.** `files_read_raw_ref()` opens `.git/refs/heads/main` (using `O_NOFOLLOW`-style defense — modern Git refuses to follow symlinks *inside* `.git/refs/`; symlinked refs were deprecated and then rejected due to security issues).
   - If the file exists and contains hex → **done**, return the OID with the `REF_ISPACKED` flag *unset*.
   - If the file exists and starts with `ref: ` → symbolic ref. Return the target with `REF_ISSYMREF` set; the caller (`refs_resolve_ref_unsafe`) **recurses**, with a hard depth cap (`SYMREF_MAXDEPTH`, 5) to stop loops like `a → b → a`.
   - If the file does not exist (`ENOENT`) → fall through.

3. **Fall back to `.git/packed-refs`.** `packed_read_raw_ref()` loads the packed-refs snapshot into a cached, sorted array of `(refname, oid, peeled)`:
   - The cache is keyed on the file's `stat` (mtime + size); a change triggers re-parse. There is also a "snapshot" mechanism so a concurrent `git pack-refs` rewriting the file mid-read cannot produce a torn view — the reader retries if the stat changes under it.
   - With the `sorted` trait in the header, the refname is found by binary search; otherwise the reader scans linearly (and verifies the sort).
   - Result is returned with `REF_ISPACKED` set.

4. **Loose shadows packed.** Step 2 runs before step 3, so if both a loose file and a packed entry exist for the *same* refname, **the loose file wins**. This is not incidental — it is the invariant that makes `git pack-refs` safe: it writes the packed entry *first*, then unlinks the loose file, so readers see a consistent OID at every instant. It is also why a ref update can be a single atomic `rename()` of a `.lock` file for a currently-packed ref: the new loose file immediately shadows the stale packed line.

5. **Result flags.** The value plus flags (`REF_ISSYMREF`, `REF_ISPACKED`, `REF_ISBROKEN`, plus reflog presence) are what `git rev-parse --symbolic-full-name`, `git symbolic-ref`, and `git branch -r` consult.

The indirect path this repo actually exercises:

```
.git/HEAD                              "ref: refs/heads/main"        (loose, symbolic)
   └─> .git/refs/heads/main            direct OID  (or packed entry)
```

and independently:

```
.git/refs/remotes/origin/HEAD          "ref: refs/remotes/origin/main"   (loose, symbolic)
   └─> refs/remotes/origin/main       → packed-refs lookup  (REF_ISPACKED)
   └─> .git/refs/remotes/origin/main  → loose file, if present, wins
```

Iteration over *all* refs (e.g. `git for-each-ref`, and the enumeration behind `git ls-remote`) runs both backends and merges: recurse `.git/refs/` collecting loose names, load `packed-refs`, then union with loose taking precedence — which is why a freshly packed but not-yet-deleted loose ref must never be double-reported.

---

## 3. Repo-specific context that drives ref paths

`.git/config:8`:

```
fetch = +refs/heads/*:refs/remotes/origin/*
```

This refspec is *why* the tree contains dozens of `refs/remotes/origin/*` entries — a fetch writes each remote branch either as a loose file or, after `git pack-refs --all`, into `.git/packed-refs`. `.git/config:11` (`merge = refs/heads/main`) plus `.git/HEAD:1` tell you the checked-out branch is `main`. The hook samples (`.git/hooks/update.sample:71-113`) reference `refs/heads/*`, `refs/tags/*`, `refs/remotes/*` only to demonstrate hook argument handling — they are not part of resolution.

---

## 4. What the observations are insufficient to show

These concrete pieces are **absent** and cannot be answered from the provided data:

- **Performance-relevant trait names actually present** — there is no observed header line in `.git/packed-refs` (matching began at line 2), so we cannot tell whether this file advertises `sorted`/`peeled`/`fully-peeled`. That determines binary search vs. linear scan and whether `^` lines exist further down.
- **Whether loose files shadow matching packed entries here** — no `refs/remotes/origin/main` line appears in the visible `packed-refs` excerpt (lines 2–16 are truncated at `total_count: 122` for the whole search), and no listing of `.git/refs/remotes/origin/` contents was taken. The precedence rule cannot be verified against this specific repository.
- **Any implementation code at all** — `refs/files-backend.c:files_read_raw_ref`, `refs/packed-backend.c:packed_read_raw_ref`, `refs.c:refs_resolve_ref_unsafe`, and the `.lock`/rename update path are not in this tree. If the real question is "how does *our* dependency read refs," we would need to know whether the project shells out to `git`, or uses `pygit2`/`libgit2`, `GitPython` (which shells out), or `dulwich` — none of which appear in the observed `reasons/` module list.
- **`reftable` backend** — Git ≥2.45 can use `extensions.refStorage = reftable`; `.git/config` as observed shows no such extension, so this repo is on the classic `files` backend, but that was inferred from absence rather than read at the relevant line.

## Topics to Explore

- [file] `.git/packed-refs` — Read the full file including line 1: the `# pack-refs with:` header determines `sorted`/`peeled` behavior, and any `^<oid>` lines reveal how annotated tags are peeled without object access.
- [general] `git-refs-files-backend` — `refs/files-backend.c` (`files_read_raw_ref`, `files_ref_iterator_begin`) is the canonical implementation of loose-file parsing, symbolic-ref recursion depth limits, and the symlink rejection policy.
- [general] `git-refs-packed-backend` — `refs/packed-backend.c` (`packed_read_raw_ref`, the snapshot/`stat`-based cache) shows exactly how torn reads are avoided while `git pack-refs` rewrites the file concurrently.
- [general] `git-pack-refs-precedence` — Trace `git pack-refs --all` to confirm the write-packed-then-unlink ordering that makes "loose shadows packed" a safe invariant rather than a race.
- [file] `.git/config` — The `fetch` refspec on line 8 and `merge` on line 11 are the only thing mapping `refs/heads/*` to `refs/remotes/origin/*`, explaining why this repo's packed-refs is dominated by remote-tracking refs.

## Beliefs

- `ref-resolution-not-implemented-here` — A search for `resolve_ref|read_ref|parse_ref|ref_name|loose ref|packed ref` across the tree returns zero matches, so no code in this repository reads or writes Git refs.
- `packed-refs-matches-are-data-not-code` — The `.git/packed-refs` hits in the loose-refs search are literal OID/refname lines matched by the `refs/remotes` substring, not a parser; `search_packed_refs` itself returns `total_count: 0`.
- `loose-ref-shadows-packed-ref` — In Git's files backend the loose file under `.git/refs/` is consulted before `.git/packed-refs`, so a loose refname always overrides a packed entry of the same name.
- `symbolic-refs-are-loose-only` — `.git/HEAD:1` and `.git/refs/remotes/origin/HEAD:1` both use the `ref: <refname>` syntax, consistent with `packed-refs` having no symbolic-ref representation.
- `remote-tracking-refs-are-produced-by-fetch-refspec` — Every `refs/remotes/origin/*` entry in `.git/packed-refs` traces to the `fetch = +refs/heads/*:refs/remotes/origin/*` refspec at `.git/config:8`.
