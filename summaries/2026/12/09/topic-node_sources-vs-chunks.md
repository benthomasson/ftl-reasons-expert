---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Understand why two provenance systems exist: belief-level `node_sources` vs. document-level RAG `chunks`

# Why two provenance systems: `node_sources` vs. `chunks`

## The short version

They answer **different questions**:

- **`node_sources`** answers *"What exactly is this belief cited to?"* — an **authored, verifiable, durable citation** of a specific passage in a specific commit.
- **`chunks`** answers *"Where in the source corpus is there text that might be relevant?"* — an **ephemeral, ranked, full-text retrieval hit** used to feed an LLM or a human reader.

One is **provenance**, the other is **retrieval context**. The architecture keeps them apart so that retrieval noise never pollutes the authoritative record of what a belief rests on.

## Side by side

| | `node_sources` | `chunks` |
|---|---|---|
| Location | Belief DB, `reasons/storage.py:87-99` | Separate `rag_fts.db` (see `reasons/ask.py:389`) |
| Unit | One row **per (belief, source)** | One row **per document section** |
| Schema | `source_type, source_ref, source_url, source_hash, pinned_sha, pinned_lines, label, added_at` | `text, cluster, filename, section` (per `search_source_chunks`, `reasons/ask.py:219-249`) |
| Query style | `WHERE node_id = ?` — deterministic (`reasons/api.py:1000`) | `chunks_fts MATCH ?` — ranked (`reasons/ask.py:240-243`) |
| Lifetime | Rewritten with the whole belief store on every `save()` (`reasons/storage.py:~250-260`) | Retrieved on demand; nothing links a chunk to a belief id |
| Trust | Authoritative: pinned SHA + line range = re-verifiable | Hint: a candidate passage selected by a text query |

## Why both exist

### 1. Authority vs. plausibility

`node_sources` carries `pinned_sha` and `pinned_lines` (`reasons/storage.py:94-95`). That pair is the signature of a *verifiable* citation: given the repo state at that SHA, you can open those lines and check the belief. It's expensive to author, so it's only written where someone made a deliberate sourcing decision.

`chunks` rows have no belief id, no SHA, no line range — just a filename and a section label. They cannot ground a belief. The code even treats them that way: in `reasons/report_belief.py:97-113`, chunks are appended under a belief's "supporting chunks" heading, and if none matched the note reads `*No matching source chunks found.*` — a retrieval result, not a citation. Contrast that with the explicit design statement for a sibling feature in `reasons/embeddings.py:15-16`:

> "A similarity is a hint for a reader. It is no ground to merge, retract or justify a belief."

The same philosophy is what keeps chunks out of `node_sources`.

### 2. Granularity

`node_sources.node_id` is `REFERENCES nodes(id)` (`reasons/storage.py:89`) — provenance is attached *per belief*, and multiple sources can support one belief. That's why migration code at `reasons/storage.py:202-225` deliberately extracts the legacy singleton `nodes.source`, `nodes.source_url`, `nodes.source_hash`, and `metadata.pinned_sha/pinned_lines` into a normalized side table. Provenance moved *from* the belief *to* a many-to-one side table precisely because a belief can rest on several passages.

Chunks are chunked at the *document* level (`text, cluster, filename, section`). A single chunk has no belief; it belongs to a file and section. Many beliefs can match the same chunk. Merging the two would either explode `node_sources` with unsourced hits or lose the ability to search the whole corpus.

### 3. Storage and lifetime

`node_sources` lives **inside** the belief store schema in `reasons/storage.py`. `Storage.save()` snapshots it, clears it, and rewrites it as part of the atomic save (`reasons/storage.py:~250-260`), just like `justifications` and `nogoods`. It's a first-class part of the belief record.

`chunks` lives in a **different SQLite file**, `rag_fts.db`, opened read-only by `search_source_chunks` (`reasons/ask.py:219-249`). Nothing in `storage.save()` touches it. The belief store can exist without the RAG index; the RAG index can be rebuilt from the source corpus at any time. Keeping them physically apart is *why* the RAG index can be reingested, re-chunked, or re-embedded without ever rewriting belief provenance.

### 4. Query semantics

- Looking up a belief's sources is a deterministic join: `SELECT ... FROM node_sources WHERE node_id = ?` (`reasons/api.py:1000`), plus a bulk `SELECT node_id, source_ref, pinned_lines FROM node_sources` for export (`reasons/api.py:2874`).
- Looking up chunks is a **ranked retrieval**: `chunks_fts MATCH ?  ORDER BY chunks_fts.rank LIMIT ?` (`reasons/ask.py:240-243`). Results depend on the query string and the top-K cutoff.

If chunks were stored as provenance, then "the source of this belief" would depend on which query was run, which `top_k`, and which tokenizer — obviously not something you'd want to auto-cite.

### 5. Who populates each

- `node_sources` is written through the belief API (`reasons/api.py:1093`, `2345`) and migrated in `reasons/storage.py:202-225`. It's a curated artifact of the belief store.
- `chunks` is populated by a separate ingestion pipeline (not shown in these observations) and only **read** here: `search_source_chunks` (`reasons/ask.py:219`) is called per-proposal at report time: `source_chunks[pd["id"]] = search_source_chunks(pd["text"], sources_db, top_k=3)` (`reasons/api.py:4582-4589`). Note the key: `pd["id"]` — chunks are keyed by whatever is being reported (a proposal), implying a per-report scratch dict, **not** a persisted link.

## Where the separation actually shows up

- **Report rendering** (`reasons/report_belief.py:97-113, 156-159`): chunks are looked up in the passed-in `source_chunks` dict and rendered under the belief. The dict is ephemeral; nothing about it is written to the belief store.
- **Ask / RAG** (`reasons/ask.py:324, 443, 469`): `_search_source_chunks` is called to add document context to a *question*, alongside the belief matches. Beliefs answer *what is claimed*; chunks answer *what the corpus says*. They're injected as separate prompt sections.
- **Belief CRUD** (`reasons/api.py:1000, 1093, 1906, 2345, 2874`): every path through the belief API's provenance is `node_sources`; no chunk write exists anywhere in the belief API.

## What is missing from these observations

- The **chunking/ingestion script** that creates `chunks` and `chunks_fts` in `rag_fts.db`. Without it, we can't confirm the "rebuildable from a source corpus" claim or what `cluster` means.
- The **write path for `node_sources` at authoring time** (e.g., a CLI `add-source` command referenced in `reasons/storage.py:~245` comment: *"add_tags()/add_source() write directly to these tables"*). The migration and read paths are shown, but not the source-of-truth write.
- Any explicit **doc-comment tying the two systems together**. The strongest signal we have is the parallel design statement in `reasons/embeddings.py:15-16`.

## Topics to Explore

- [file] `reasons/ask.py` — Read the full `_search_source_chunks`/prompt assembly to see how chunks and belief matches are kept as separate prompt sections rather than fused.
- [function] `reasons/storage.py:Storage.save` — See the snapshot/clear/rewrite pattern that makes `node_sources` durable while `chunks` are entirely external.
- [function] `reasons/report_belief.py:render_belief` — Confirm at the render site that chunks are a report argument, not a stored edge.
- [general] `rag-index-ingestion` — Find the missing ingestion script that populates `chunks`/`chunks_fts` in `rag_fts.db` and inspect its chunking and `cluster` semantics.
- [general] `authoring-cli-add-source` — Locate the CLI `add_source`/`add_tags` entry point referenced in `reasons/storage.py` to see how `node_sources` gets its `pinned_sha` and `pinned_lines` set.

## Beliefs

- `node-sources-is-keyed-by-node-id` — Each `node_sources` row references exactly one `nodes.id` via the foreign key declared at `reasons/storage.py:89`.
- `node-sources-requires-pinned-sha-and-lines` — `node_sources` stores `pinned_sha` and `pinned_lines`, allowing a citation to be re-verified against an exact commit and line range (`reasons/storage.py:94-95`).
- `chunks-live-in-a-separate-database` — RAG chunks are read from a separate `rag_fts.db` (`sources_db`) via `chunks_fts MATCH`, not from the belief store (`reasons/ask.py:219-249, 389`).
- `chunks-are-retrieved-at-report-time-not-stored` — `source_chunks[pd["id"]] = search_source_chunks(pd["text"], sources_db, top_k=3)` builds an in-memory dict keyed by the reported item; no persistent belief↔chunk edge is written (`reasons/api.py:4582-4589`).
- `node-sources-survives-save` — `Storage.save` snapshots, deletes, and rewrites `node_sources` in the same transaction as `nodes` and `justifications`, so belief-level provenance is durable across save/load (`reasons/storage.py:~250-260`).
