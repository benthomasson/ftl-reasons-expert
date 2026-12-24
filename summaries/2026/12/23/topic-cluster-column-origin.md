---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: The `cluster` column is written but never queried by `ask.py`; understanding who populates it will likely point at the chunker.

# The `cluster` Column: What the Observations Actually Support

## Verdict up front

The observations are **half-confirming, half-missing**:

1. **"Never queried by `ask.py`" is consistent with everything shown** — every observed read of the chunks database funnels through a single function, `search_source_chunks` in `reasons/ask.py`, and downstream consumers only touch three fields per chunk (`filename`, `section`, `text`). No `cluster` field is ever read. *Caveat:* we were shown `ask.py`'s import list, not its body, so this is consistency with the claim, not proof of it.

2. **"Who populates it" cannot be answered from these observations** — and critically, the `cluster` code we *can* see is a **red herring**: it's about clustering beliefs, not chunks.

## The `cluster` in the code is a different `cluster`

`reasons/cluster.py` (the real module — `reasons_lib/cluster.py` is a 3-line re-export shim) performs **semantic clustering of beliefs for the derive pipeline**:

- Its docstring (lines 1–4) says so explicitly: *"Semantic clustering for cross-domain belief selection... to enable cross-cluster sampling in the derive pipeline."*
- `cluster_beliefs(beliefs, budget, seed, n_clusters, ...)` (line 90) embeds **belief texts** with sentence-transformers, fits `KMeans` (line 122), builds a `clusters` dict of label → node IDs (lines 125–127), and returns `(selected_ids, cluster_stats)` where the stats hold `n_clusters`, `cluster_sizes`, and `embedding_model` (lines 103–104, 144–145).
- Supporting cast: `_require_cluster_deps()` (line 26) gating the `ftl-reasons[cluster]` extra, and `_auto_k()` (line 79) choosing k from belief count.

Nothing in these matches touches `sqlite3`. This is an **in-memory sampling step**, not a database writer. Unless some unobserved caller persists its output, `cluster.py` cannot be the writer of a chunks-table column. If you grepped "cluster" and landed here, that's a name collision, not your answer.

## How the chunks DB is actually consumed

The database in question is `rag_fts.db`, repeatedly described as an "FTS5 chunks database" (`cli.py:4024`, `cli.py:4100`). Within the `reasons` package it is treated as **read-only**:

- `search-sources` subcommand (`cli.py:4021`, documented "no LLM") → `search_source_chunks(args.query, args.db, top_k=...)` (`cli.py:1530–1531`, empty-result handling at 1533).
- Report generation: `api.py:4584–4591` builds `source_chunks[pd["id"]] = search_source_chunks(pd["text"], sources_db, top_k=3)`, then `report_belief.py:97–113, 156–165` renders each chunk's `filename` / `section` / `text`.
- `cli.py:4012` wires an "also search source document chunks from FTS5 index" flag into the ask/report path.

`ask.py` imports `sqlite3` directly (and curiously `subprocess`), so it opens the index in-process — but we don't have its SQL to verify which columns its SELECTs name.

## Where the writer must be — and what's missing

If a `cluster` column exists on the chunks table, the writer is almost certainly the **indexing/chunking step that builds `rag_fts.db`**, which is absent from the observations:

- **Truncated searches.** The "cluster" search has 382 matches but only 30 were returned — all from `reasons/cluster.py`. The "chunk" search has 117 matches, 30 returned — all *consumers* (`report_belief.py`, `cli.py`, `api.py`). An `INSERT INTO chunks(...)` or `CREATE VIRTUAL TABLE ... USING fts5` could easily be among the unshown ~350/~87 hits.
- **`reasons/storage.py` body is missing.** The observation returned the `reasons_lib/storage.py` shim instead of the real module. If the package defines the schema or owns any write path, it lives there.
- **`reasons_lib/embeddings.py` does not exist.** If you expected the chunker there, it's either named differently, moved to `reasons/embeddings.py`, or it's a standalone tool outside the package — plausible, since building `rag_fts.db` looks like preprocessing that runs *before* any `reasons` command.
- **`ask.py` body is missing.** Proving "never queried" requires its function bodies; the import list (`json, re, sqlite3, subprocess, sys`, plus `.api` and `llm.invoke_model`) can't rule out a stray `SELECT cluster`.

One connective hypothesis the observations can neither confirm nor deny: the external chunker may reuse `cluster.py`'s recipe (embed + KMeans via `_auto_k`) to label chunks at ingest time, storing the label as precomputed metadata for future diversity-aware retrieval. If so, `ask.py` ignoring it means the column is currently **write-only** — provenance for a consumer that doesn't exist yet.

## Package-structure aside

`reasons_lib/` is entirely shims: `ask.py`, `cluster.py`, and `storage.py` each contain a docstring plus `from reasons.<module> import *`. All investigation should target `reasons/*`, and the rename history may reveal where embeddings/chunker code went.

---

## Topics to Explore

- [function] `reasons/ask.py:search_source_chunks` — The sole observed read path into the FTS5 chunks DB; read its SQL to confirm exactly which columns are selected, what the `sqlite3`/`subprocess` imports do, and whether `cluster` is ever referenced.
- [file] `reasons/storage.py` — The real storage module behind the `reasons_lib/storage.py` shim; any schema definitions or write helpers for the chunks DB would live here.
- [general] `rag-fts-index-builder` — Locate the tool that creates `rag_fts.db`; grep for `CREATE VIRTUAL TABLE`, `fts5`, or `INSERT INTO` to find the `cluster` column's write site (may be a separate script or repo).
- [function] `reasons/cluster.py:cluster_beliefs` — Confirm it stays in-memory (`selected_ids`, `cluster_stats`) and is used only by the derive pipeline, definitively ruling it in or out as the column writer.
- [file] `reasons/api.py` — Around lines 4584–4591, trace how derived predicate texts are searched against `sources_db` and merged into `report_belief.py` output; this is where a future `cluster` consumer would plug in.

## Beliefs

- `reasons-lib-is-a-shim-package` — `reasons_lib/ask.py`, `reasons_lib/cluster.py`, and `reasons_lib/storage.py` each contain only a docstring and `from reasons.<module> import *`; all implementations live in the `reasons` package.
- `chunks-db-reads-flow-through-search-source-chunks` — Every observed read of the FTS5 chunks DB goes through `reasons/ask.py:search_source_chunks`, called from `cli.py:1531` and `api.py:4590` (with `top_k=3`).
- `cluster-beliefs-operates-on-beliefs-not-chunks` — `reasons/cluster.py:cluster_beliefs` KMeans-clusters sentence-transformer embeddings of belief texts and returns `(selected_ids, cluster_stats)`; it serves the derive pipeline's cross-cluster sampling, not chunk indexing.
- `report-belief-renders-only-three-chunk-fields` — `report_belief.py` (lines 102–108, 159–165) renders only `filename`, `section`, and `text` from each chunk dict, so a `cluster` field would be carried through but never surfaced in reports.
- `cluster-column-write-site-is-unobserved` — None of the 60 displayed matches (out of 382 "cluster" and 117 "chunk" hits) writes a `cluster` value to any database; the writer must be in the unshown matches or in the external builder of `rag_fts.db`.
