---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: How to authentically enumerate external `uses:` references (global search, org audit, dependency graph)

# Enumerating external `uses:` references

**Short answer: there is nothing to enumerate — the observations contain no `uses:` concept anywhere.** Both probes came back empty:

- The docs-scoped grep for `uses:|authentic|global search|org audit|dependency graph` returned **0 matches**. Note it's docs-scoped by design: it even missed "dependency graph," which does appear in `reasons/network.py`'s module docstring (line 5) — so code-level mentions of these terms were never probed.
- The code grep for `["']uses["']` returned **0 matches**. That pattern would have caught `metadata["uses"]`, `d.get("uses")`, or a `"uses":` key in any dict literal within the searched Python files. Nothing reads, writes, or defines a `uses` key.

The schemas corroborate:

- `Network.add_node` (`reasons/network.py:71–86`) accepts `id`, `text`, `justifications`, `source`, `source_url`, `source_hash`, `date`, `metadata`, plus five timestamps. There is **no `uses` parameter and no reference-list field**.
- `build_meta` (`reasons/metadata.py:24–55`) — which its module docstring calls the "single source of truth for field names" for JSON export, markdown export, and storage — returns exactly six keys: `schema_version`, `project_name`, `created_at`, `updated_at`, `node_count`, `generator`. No `uses`.

One conceptual distinction worth making: nodes do carry external references today — `source`/`source_url`/`source_hash` — but those record **provenance** (where a belief *came from*). A `uses:` field would record **dependency** (what a belief *relies on*), and the schema has no slot for that relationship.

So the honest answer to "how" is: the machinery doesn't exist. What I *can* give you is (a) what each of your three approaches has to work with, (b) the authenticity pattern this codebase already applies to the references it *does* track, and (c) exactly what's missing.

## What each approach has today

### 1. Global search

The only search surfaces observed:

- `search_source_chunks(query, db, top_k)` in `reasons/ask.py` (seen only via `tests/test_search_sources.py:8`). It runs FTS5 `MATCH` over a `chunks_fts` virtual table backed by `chunks(id, text, cluster, filename, section)` — see the fixture `_create_fts_db` (`tests/test_search_sources.py:11`). It returns dicts with `text`/`filename`/`section`; an empty query returns `[]`; a missing DB raises `sqlite3.OperationalError`. The CLI wrapper is `cmd_search_sources` (text or JSON output).
- `uv run reasons search "query"` — searches node text/IDs (per CLAUDE.md).

Two things matter. First, the FTS index covers **source prose** in a DB *separate* from `reasons.db` (the test builds a standalone `chunks.db`) — it indexes content, not references, and nothing observed shows who builds it. Second, the scan-everything precedent is `check_stale` (`reasons/check_stale.py:186+`, truncated at line 200 of 765): it walks **every IN node**, resolves each `source` string through `resolve_source_path` (`check_stale.py:146–183`: agent repo → `db_dir` → `repos` dict keyed on the first path component → `~/git/<repo>/` fallback), and re-hashes what it finds. That is what "global search over references" looks like in this codebase's idiom — a full pass with per-reference grounding, not an index lookup. `count_unhashed_pins` (`check_stale.py:136–143`) shows the house style for enumeration predicates over all nodes.

### 2. Org audit

`reasons/hf.py` is the org-level transport, but strictly per-repo:

- `resolve_repo_id` (`hf.py:27–46`) normalizes any identifier to `org/repo`, defaulting the org to `EEM-Hub` (`hf.py:11`) unless `REASONS_HF_ORG` overrides it.
- `download_network` (`hf.py:57–89`) GETs `{org}/{repo}/resolve/main/network.json`, with token resolution via `_resolve_token` (explicit → `HF_TOKEN` env → `~/.cache/huggingface/token`).
- `create_repo` and `upload_file` round out the write side.

The gap: **hf.py hits exactly three endpoints** (file resolve, repo create, single-file upload). There is no function that *lists* an org's repos, so an org audit has no iterator. You'd need to add a `list_repos(org)` call, loop `download_network` over it, parse each `network.json`, and aggregate references across networks.

### 3. Dependency graph

The graph is strictly internal:

- Edges arise only from `Justification.antecedents` and `.outlist`, both of which are **node IDs within the same network** — see `_rebuild_dependents` (`network.py:27–42`), declared "the single canonical implementation" of the reverse index.
- External references are **node attributes, not edges**: `source` is a string on the node (`network.py:76`). Traversal (`trace`, `explain`, propagation) terminates at node boundaries and cannot surface external references.
- The only external registry on `Network` is `self.repos: dict[str, str]` (`network.py:23`), a name→path map — and nothing observed shows who populates it.

## The authenticity pattern you'd follow

If `uses:` gets built, this codebase already demonstrates what "authentic enumeration" means, three times over — **re-derive from ground truth, then diff; never trust stored claims**:

1. `Network.verify_dependents` (`network.py:44–69`) recomputes the expected dependents index from justifications and diffs it against the live index, reporting extras/misses per node. The stored index is the *claim*; justifications are the *ground truth*.
2. `check_stale` re-hashes the actual files — whole-file SHA-256 (`hash_file`, `check_stale.py:23`) and pinned-line hashes (`hash_lines`, `check_stale.py:62`) — classifying pins as `fresh`/`moved`/`changed` via `locate_pinned_lines` (`check_stale.py:89–117`). With `upgrade_hashes=True` it even rewrites stored truncated hashes that are prefixes of fresh ones; with `git_aware=True` it consults `pinned_sha` in metadata to skip untouched files.
3. `check-integrity` (Merkle per-justification hashes, `reasons/merkle.py` per CLAUDE.md — not directly observed) does the same for stored content.

Mapped to your three approaches:

| Approach | Existing primitive | What's missing |
|---|---|---|
| Global search | `check_stale`'s full-node scan + `resolve_source_path` grounding; `search_source_chunks` FTS over prose | A `uses` field to scan for; an index over references rather than prose |
| Org audit | `resolve_repo_id` + `download_network` per repo | An org repo-listing call; cross-network aggregation |
| Dependency graph | `_rebuild_dependents`/`verify_dependents` re-derive-and-diff | External refs as edges (today: attributes only); a `verify_uses` twin |

## What's missing before this can be answered for real

- `reasons/ask.py` (only its test was observed) — may contain indexing/retrieval beyond FTS prose search.
- `reasons/cli.py`, `reasons/api.py`, `reasons/storage.py` — the SQLite schema and lossless JSON round-trip would definitively settle whether any reference field exists beyond `source`/`source_url`.
- `reasons/__init__.py` — the actual `Node` dataclass (I inferred fields from `add_node`).
- `reasons/import_beliefs.py` / `reasons/export_markdown.py` — if `uses:` is a beliefs.md serialization syntax, its grammar lives here, outside both greps' reach.
- Who populates `Network.repos` and the `chunks.db` consumed by `search_source_chunks`.
- **Disambiguation**: `uses:` plus "org audit" and "dependency graph" is GitHub Actions-native vocabulary (`uses: owner/action@ref`). If that's what you mean, none of this repo applies. A second plausible reading, given the HF org: cross-network references, where one published `network.json` declares which other EEM-Hub networks it *uses* — but no such field exists in the observed schema.

## Topics to Explore

- [file] `reasons/ask.py` — Owns `search_source_chunks` and likely the chunks.db indexer; the only global-search surface, observed solely through its tests. Settle here whether any structured-reference retrieval exists.
- [function] `reasons/network.py:verify_dependents` — The codebase's canonical authentic-enumeration pattern: re-derive from ground truth, diff against stored state. Any `uses:` audit should copy this shape.
- [file] `reasons/import_beliefs.py` — Parses beliefs.md into the network; if `uses:` exists as a serialization syntax, its grammar is defined here, and neither grep definitively covered it.
- [function] `reasons/hf.py:resolve_repo_id` — Org-qualified repo normalization (default `EEM-Hub`, `REASONS_HF_ORG` override) that an org-audit loop would build on; note the missing org-repo listing beside it.
- [general] `uses-syntax-disambiguation` — `uses:` with "org audit" and "dependency graph" is GitHub Actions vocabulary; confirm whether the question targets workflow action references in another system or a planned cross-network feature here.

## Beliefs

- `node-schema-has-no-uses-field` — `Network.add_node` (`reasons/network.py:71–86`) accepts id, text, justifications, source, source_url, source_hash, date, metadata, and five timestamps — nodes have no `uses` field or reference list.
- `no-uses-key-in-code-or-docs` — Greps for `uses:` in docs and `["']uses["']` in code both return zero matches, so no observed module defines, writes, or reads a `uses` key.
- `verify-dependents-recomputes-from-justifications` — `verify_dependents` (`reasons/network.py:44`) rebuilds the expected dependents index from justification antecedents and outlists, then diffs it against the live index; an empty return means consistent.
- `dependency-edges-are-internal-only` — Graph edges exist solely between node IDs named in justification antecedents/outlists (`network.py:27–42`); external references live as node attributes (`source`, `source_url`), so graph traversal cannot surface them.
- `hf-module-lacks-org-repo-listing` — `reasons/hf.py` provides per-repo resolve/create/download/upload but no API call that lists an org's repos, so org-wide enumeration has no iterator.
