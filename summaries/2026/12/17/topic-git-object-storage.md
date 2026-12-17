---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Why `.git/objects` are compressed/hash-addressed and should be explored with Git commands rather than plain text search.

## Direct answer

Two things make `.git/objects` opaque to plain text search: each object is **content-addressed** (its path is a hash of its bytes, not its name), and each object is **compressed and often packed** (zlib-deflated loose objects, delta-encoded packfiles). `grep` searches raw bytes for literal strings, so it sees compressed blobs and meaningless hex filenames. Git commands decompress, parse, and follow the object graph, so they see what you actually mean.

**Caveat up front:** the observations do not contain any Git-object-handling code. `grep_git_objects` (pattern `.git/objects|git objects|packfile|loose object`) returned `total_count: 0`, and the `zlib|compress` alternative in `grep_hash_addressing` produced no code hits either. So the specific compression details below come from documented Git behavior, not from this repository. What the repository *does* contain is a smaller, self-contained implementation of the same design principle — Merkle content addressing — which is a good concrete analogy.

## Why `.git/objects` is hash-addressed

A Git blob's path is `SHA-1("blob <size>\0<content>")`. The filename *is* the content digest, so:

- **Identity is derived, not declared.** No path or author metadata is in the name; you cannot infer "which file" from the path. Two identical files in different directories are one object (deduplication), and one file edited twice is two objects.
- **Immutability is structural.** Changing a byte changes the hash, so a mutated object no longer lives at its own name. `git fsck` reports a hash/content mismatch.
- **Tamper evidence propagates.** Trees hash entries (mode + name + blob hash); commits hash tree + parents. A single blob change ripples up to every commit hash above it. This is exactly the recursive scheme implemented in `reasons/merkle.py` — see the `compute_content_hash` docstring at line 62: `sha256(node.text_hash | sorted(antecedent_merkle_hashes))`.

## Why `.git/objects` is compressed and packed

- **Loose objects** are zlib-deflated; source text is not present as literal bytes.
- **Packfiles** (`git gc` / clones) combine objects with index files and delta-compress similar blobs against each other, so even decompressing one object may require reconstructing it from a base plus patches.
- Net effect: literal string search over `.git/objects` can fail entirely, and can never give file paths, commit context, or history.

## The same pattern in this codebase

`reasons/merkle.py` is a miniature content-addressed store:

- `compute_text_hash` (line 12–14) returns `sha256(text.encode("utf-8")).hexdigest()`.
- `_fresh_merkle_hash` (line 17) composes that hash with the justification's content hash, and its docstring says it is **"computed from current text (never uses stored hashes)"** — the integrity property that makes Git object names trustworthy. It also has a `visiting` set (lines 19–22) to break cycles, since the structure is a DAG, just like Git's commit graph.
- `verify_node` (line 70) and `verify_justification` (line 88) recompute and compare against the stored `text_hash` / `content_hash` columns, returning `text_mutation` / `chain_mutation` findings. `verify_all` (line 110) walks every node and justification; `backfill_hashes` (line 130) is a separate, explicit migration step — verification never silently trusts or rewrites the stored digests.
- `reasons/storage.py` persists these in SQLite: `nodes.text_hash` (schema line 33) and `justifications.content_hash` (line 50), plus `embeddings.text_hash` in `EMBEDDINGS_SCHEMA`.

Crucially, when this codebase needs to *search* text, it does not scan the raw store — it maintains a full-text index: `FTS_TOKENIZE = "porter unicode61"` (line 21), `nodes_fts` virtual table (line 22), and a tokenizer migration in `Storage._init_schema` that drops and rebuilds the index if the tokenizer changed. That is the same reasoning as "use `git grep`, not `grep`": search the index/model, not the encoded storage layer.

## Why Git commands, not text search

| Plain text search | Git command |
|---|---|
| bytes are deflated / delta-encoded | `git cat-file -p <hash>` decompresses and pretty-prints |
| filenames are hashes | `git ls-tree -r <rev>`, `git rev-list --objects --all` map hashes to paths |
| no notion of history | `git log -S<string>` / `-G<regex>` finds commits that added/removed content |
| no notion of revisions | `git grep <pattern> <rev>` searches a tree at a revision |
| cannot detect corruption or dangling objects | `git fsck --full`, `git verify-pack -v` |

Hand-editing an object is the analogue of editing `text_hash` in this repo: you would need to rewrite every dependent tree/commit (or every dependent Merkle root) to stay consistent, and `git fsck` / `verify_all` would otherwise flag the mismatch.

## What's missing from the observations

- No code reads or writes `.git/objects`; no `zlib`, packfile, or Git plumbing code is present.
- `reasons/storage.py` shows only the first 200 of 516 lines, so the write/read paths for `text_hash` and `content_hash` are not visible.
- `.gitignore` excludes `*.db`, `network.json`, `logs/`, and generated markdown, so the repository tracks source only — the binary store is deliberately not part of the text-searchable tree.

## Topics to Explore

- [file] `reasons/merkle.py` — The content-addressing pattern that Git objects implement at scale; read `_fresh_merkle_hash` and `verify_all` together.
- [function] `reasons/merkle.py:_fresh_merkle_hash` — Shows how a DAG-aware hash recomputation handles cycles and never trusts stored digests.
- [file] `reasons/storage.py` — How hashes and an FTS index are persisted in SQLite; compare `nodes.text_hash` / `justifications.content_hash` with the `nodes_fts` table.
- [general] `git-object-inspection` — Practice with `git cat-file -p`, `git rev-list --objects --all`, and `git verify-pack -v` to see compression and addressing firsthand.
- [general] `git-history-search` — Compare `git grep` and `git log -S`/`-G` against raw `grep` over `.git/objects` to see the practical difference.

## Beliefs

- `git-objects-are-content-addressed` — An object's path under `.git/objects` is the hash of its type/size/content, not a logical filename.
- `merkle-py-implements-content-address-verification` — `reasons/merkle.py` recomputes SHA-256 hashes from current node text and compares them to stored `text_hash`/`content_hash` values to detect mutation.
- `verification-never-trusts-stored-hashes` — `_fresh_merkle_hash` is documented and implemented as "computed from current text (never uses stored hashes)", so verification is independent of persisted digests.
- `justification-hash-requires-antecedent-hashes` — A justification's content hash is `sha256(text_hash | sorted(antecedent_merkle_hashes))`, so any upstream text change alters all downstream hashes.
- `storage-uses-fts-index-for-text-search` — `reasons/storage.py` maintains a `nodes_fts` FTS5 table with a `porter unicode61` tokenizer rather than scanning raw node text for search.
