---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Identify where the expected references actually live (`reasons.db`, `network.json`, `entries/`, `logs/`, `beliefs.md`, etc.) and search those explicitly with `--no-ignore`, `--hidden`, or SQLite queries.

# Where the "Missing" References Actually Live

## The short answer

Every name in the topic — `reasons.db`, `network.json`, `beliefs.md`, `entries/`, `logs/` — returns zero matches from a default repo-wide search **not because the references don't exist, but because every one of them is a runtime artifact that `.gitignore` deliberately excludes from version control**. Ripgrep and every gitignore-respecting tool built on it will silently skip these files. The searches that produced `total_count: 0` never opened the places where these references live.

The `.gitignore` file is effectively a map of the project's data layer. Read it as a manifest first, then search the artifacts it names with tools that can actually see them.

## 1. `.gitignore` as a manifest

The relevant entries (1-based line numbers from the observed 21-line file):

| Line | Pattern | Artifact |
|---|---|---|
| 5 | `*.db` | `reasons.db` — the SQLite database |
| 14 | `network.json` | JSON export of the `Network` object |
| 15 | `beliefs.md` | generated belief list |
| 16 | `entries/` | entry markdown files |
| 17–18 | `logs/`, `*.log` | log files |
| 19–20 | `proposed-beliefs.md`, `proposed-dedup.md` | proposal outputs |

Two conclusions follow immediately:

1. **These files exist in the working tree.** Nobody writes ignore rules for artifacts their tooling never produces. Verify with `git status --ignored` before searching. Note the `*.db` glob doesn't confirm the filename is literally `reasons.db` — check what's actually on disk.
2. **Any search honoring ignore rules is structurally incapable of finding references inside them** — including references *to* them (a node whose text mentions `network.json`, a log line naming `reasons.db`, etc.).

## 2. Why each search returned zero

- **Text artifacts** (`network.json`, `beliefs.md`, `entries/`, `logs/`): ignored, so never opened.
- **`reasons.db`**: doubly invisible — ignored via `*.db` (line 5) *and* binary. Even `--no-ignore` won't help; grep is the wrong tool for a SQLite file. You need SQL queries.
- **Hidden directories** (`.sdlc-loop/` line 10, `.code-expert/` line 12, `.venv/` line 4): require `--hidden` in addition to `--no-ignore`.
- **The most telling result** is `sqlite_connect_sites`: pattern `sqlite3\.connect` → 0 matches, yet `reasons/storage.py` line 8 visibly does `import sqlite3` and defines a complete schema in the `SCHEMA` constant (line 24). The connect call *must* exist — almost certainly in the unobserved lines 120–516 of that 516-line file. When a pattern you know must match returns zero, don't conclude "it doesn't exist" — conclude your search configuration is hiding it.

Note also what zero matches in *tracked* code means: the literal strings `network.json`, `beliefs.md`, etc. don't appear in the tracked sources we can see. The paths are presumably assembled in an unobserved CLI/config module (the comment above `EMBEDDINGS_SCHEMA` mentions a `reasons embed` command, so a CLI exists). Grepping tracked code can only find the code that *builds* these paths — never the data.

## 3. What's actually inside each artifact

The schema is fully documented in `reasons/storage.py`:

- **`reasons.db`** — the module docstring (lines 1–5) declares it the single, ACID-transactional store for "nodes, justifications, nogoods, and propagation log." The `SCHEMA` constant (line 24) defines `nodes`, `justifications`, `nogoods`, `repos` (name→path mapping for external repos!), `propagation_log`, `network_meta`, `nodes_fts` (FTS5), `node_tags`, `node_sources`; plus `node_embeddings` (`EMBEDDINGS_SCHEMA`) and `proposals` (`PROPOSALS_SCHEMA`, starting at line 120, the last line shown).
- **`network.json`** — a JSON serialization of the `Network` class (`from .network import Network`, `storage.py:14`). A derived export, not the source of truth.
- **`logs/`** — on-disk logs; but note `propagation_log` mirrors propagation history inside the DB, so the database remains queryable even if log files are rotated away.
- **`nodes.source`, `node_sources.source_ref`, `repos.path`** — this is where references to *other* files and repos live: in DB columns, invisible to grep.

## 4. The recipes

```bash
# Enumerate what's actually ignored and present in the tree:
git status --ignored --short

# Search ignored text artifacts (scope it — bare --no-ignore also trawls .venv/):
rg --no-ignore 'network\.json' network.json beliefs.md entries/ logs/ proposed-beliefs.md
rg --no-ignore --hidden -g '!*.db' -g '!.venv/**' 'reasons\.db' .

# The database: query, don't grep
sqlite3 reasons.db '.tables'
sqlite3 reasons.db "SELECT id, text FROM nodes WHERE text LIKE '%network.json%';"

# Whole-word search via the FTS index. nodes_fts uses the porter unicode61
# tokenizer (storage.py:21), which splits punctuation-joined words into parts —
# the same trick api._fts_search uses for hyphenated/underscored words
# (storage.py:17-20). So "network.json" matches as a phrase of its parts:
sqlite3 reasons.db "SELECT id FROM nodes_fts WHERE nodes_fts MATCH '\"network json\"';"

# Find nodes that cite a given source file:
sqlite3 reasons.db "SELECT node_id, source_ref, pinned_sha, pinned_lines
                     FROM node_sources WHERE source_ref LIKE '%check_stale.py%';"
```

## 5. Some references are hashes — grep can never find them

`reasons/check_stale.py` shows how the system references source files: by SHA-256 hashes stored in the DB and compared against the working tree, not by greppable strings:

- `hash_file` (line 22): full-file SHA-256 → stored in `nodes.source_hash`.
- `hash_lines` (line 61) via `_hash_slice` (line 46): SHA-256 of a pinned line range → stored as `pinned_lines` plus its hash.
- `store_source_hashes` (line 118): persists these onto the node.
- `locate_pinned_lines` (line 87): re-finds the pinned text, classifying it `fresh` / `moved` (`lines_moved`) / `changed`.

So "which nodes reference file X" is answered by running `sha256sum X` and querying `nodes`/`node_sources` for that hash. No text search, however configured, will surface it.

## 6. What the observations don't establish

- We only see lines 1–120 of the 516-line `reasons/storage.py`. The actual `sqlite3.connect` site, the `save()`/load functions, and the code that decides the DB filename are all in the unseen portion — precisely where a grep for path construction would land.
- The zero-match on `sqlite3.connect` contradicts the visible `import sqlite3` at `storage.py:8`. Either the observation tool applied ignore/scope filters of its own, or the connect call is wrapped indirectly. Treat *all* the zero-match results with that suspicion.
- No CLI module, no `reasons/api.py` (named in the FTS comment), no `reasons/network.py`, and no `reasons/metadata.py` were observed, so we cannot say where the literal path strings are built or which command writes `network.json` versus `reasons.db`.

---

## Topics to Explore

- [function] `reasons/storage.py:save` — Referenced by the embeddings comment ("save() rewrites the nodes table"); the unseen lines 120–516 likely hold the `sqlite3.connect` call and the logic that resolves the DB path — the exact code grep failed to find.
- [file] `reasons/api.py` — The FTS comment names `api._fts_search`; this is the project's own search interface over `nodes_fts` and the right tool for finding references inside node texts without raw SQL.
- [function] `reasons/check_stale.py:locate_pinned_lines` — Implements the fresh/moved/changed classification for pinned source references; explains how references survive line drift via hash matching.
- [general] `artifact-lifecycle` — Determine which CLI commands write `network.json`, `beliefs.md`, `entries/`, `logs/`, and `proposed-*.md` versus `reasons.db`, and which artifact is canonical at any given moment.
- [general] `fts-query-semantics` — How the porter unicode61 tokenizer splits compound identifiers and how to phrase-match the parts; needed to search node texts for names like `network.json` or `reasons embed`.

## Beliefs

- `gitignore-lists-runtime-artifacts` — `.gitignore` lines 5, 14–20 enumerate the working-tree artifacts (`*.db`, `network.json`, `beliefs.md`, `entries/`, `logs/`, `*.log`, `proposed-beliefs.md`, `proposed-dedup.md`) where the "missing" references actually live.
- `storage-py-defines-db-schema` — `reasons/storage.py` defines the complete `reasons.db` schema via the `SCHEMA` (line 24), `EMBEDDINGS_SCHEMA`, and `PROPOSALS_SCHEMA` constants, covering nodes, justifications, nogoods, repos, propagation_log, network_meta, nodes_fts, node_tags, node_sources, node_embeddings, and proposals.
- `source-refs-live-in-db-not-code` — A node's source references (paths, URLs, whole-file and pinned-line SHA-256 hashes) are persisted to the `nodes` and `node_sources` tables by `store_source_hashes` (`reasons/check_stale.py:118`), making them findable only via SQLite queries, never by grepping tracked code.
- `save-rewrites-nodes-table` — `save()` in `reasons/storage.py` rewrites the nodes table wholesale, which is why `node_embeddings` deliberately omits a foreign key to nodes; orphaned vectors are ignored by readers and purged by `reasons embed`.
- `nodes-fts-enables-compound-word-search` — `nodes_fts` uses the porter unicode61 tokenizer (storage.py:21), which splits hyphenated and underscored words into parts, and `api._fts_search` queries such words as a phrase of their parts so whole words remain findable.
