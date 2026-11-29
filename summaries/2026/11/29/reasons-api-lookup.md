---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Function: lookup in reasons/api.py

# `lookup` — Explanation

## Purpose

`lookup` is a **keyword search over the belief network** that returns a human-readable, markdown-ish string of matching beliefs. It exists to give CLI users and LangGraph tools a lightweight way to grep the belief graph without needing FTS5 indexes, embeddings, or neighbor expansion — essentially a linear scan with an inclusive "all terms must appear" filter, wrapped in a readable output format. It mirrors `lookup_beliefs` on a flat `beliefs.md` file, so it is intentionally simpler than `search()` (also in this module) which offers neighbors, JSON output, ranking, regex, etc.

## Contract

- **Preconditions**
  - `db_path` must point to a loadable SQLite DB (or `pg_conninfo` must be supplied for the Postgres backend).
  - `visible_to` (when not `None`) is a list of tags; nodes whose `access_tags` are not a subset are excluded.
  - `format` is expected to be `"full"` or `"names-only"` — nothing validates this.
- **Postconditions**
  - Returns a `str`, never a dict / list.
  - If no nodes match, returns `"No beliefs found matching '<query>'"`.
  - Output is capped at the first 20 matching nodes, both for `names-only` and `full`.
  - The header reports the *total* match count, but only 20 blocks are printed — callers must be aware the header count != printed block count.
- **Invariants**
  - All matching is **case-insensitive** and **substring-based** (not tokenized/word-boundary matching on the corpus side).
  - Read-only w.r.t. the database — no nodes are added, retracted, or modified.

## Parameters

| Param | Meaning | Notes / Edge Cases |
|---|---|---|
| `query` | Free-text search string | Tokenized with `re.findall(r'\w+', query)`. Punctuation is stripped; `"foo-bar"` → `["foo","bar"]`. Empty query silently matches every eligible node (see below). |
| `visible_to` | Access-tag allowlist | If `None`, no filtering. Otherwise filter via `_is_visible` which requires **every** `access_tags` value to be a member of `visible_to`. |
| `db_path` | SQLite path | Ignored when `pg_conninfo` is set. |
| `include_out` | Whether to include `OUT` beliefs | Default `False`. Independent of visibility filtering. |
| `format` | `"full"` or `"names-only"` | Not validated. `"names-only"` returns bare IDs, newline-joined. Anything else falls through to `"full"`. **Not propagated to the Postgres backend** (see Error Handling). |
| `pg_conninfo` | Postgres connection string | If set, short-circuits to `_pg_dispatch` and never opens SQLite. |
| `domain_id` | Postgres domain identifier | Forwards to `_pg_dispatch` only. |

## Return Value

- **Always a `str`.**
- `"No beliefs found matching '<query>'"` if no matches survive filtering + relaxation.
- For `names-only`: newline-joined `node.id`s of up to 20 matches (no header, no blocks).
- For `full`:
  ```
  Found N matching belief(s):

  ### <id> [<truth_value>]
  <text>
  - Source: ...
  - Source hash: ...
  - Date: ...
  - Depends on: <antecedents>

  ### ...
  ```
  Only `N = min(len(matches), 20)` blocks are printed. Blank line at the end of each block, including the last.

Caller must handle: no structured data, no way to know total count exceeds 20 except by reading the header (or by re-calling with a different format — but there is no `limit`/`offset`).

## Algorithm (step-by-step)

1. **Backend branch.** If `pg_conninfo` truthy → `_pg_dispatch(..., "lookup", query=..., visible_to=..., include_out=...)` and return. `format` and `db_path` are *not* forwarded.
2. **Open network read-only** via `_with_network(db_path)` (no `write=True`).
3. **Tokenize query**: `re.findall(r'\w+', query)` → lowercased terms filtered by:
   - not in `_STOP_WORDS`
   - `len(t) > 1`
4. **Fallback** if filtering removed every term: use any raw token `len > 1` (stop words are re-admitted).
5. **Build search blocks** — one `(node, lowercase_concatenation)` tuple per eligible node, iterating `sorted(net.nodes.items())`:
   - Skip if `node.truth_value == "OUT"` and `not include_out`.
   - Skip if `visible_to is not None` and `not _is_visible(node, visible_to)`.
   - Concatenate **space-joined** into the block: `nid`, `node.text`, `node.source`, `node.source_hash`, `node.date`, every `j.antecedents` across all justifications, and every `dep_id` in `node.dependents`. Lowercase the result.
   - ⚠️ `node.metadata` is **not** included despite the docstring mentioning "metadata". `j.outlist` is also not included.
6. **AND-substring match**: `_match(terms)` returns nodes whose block contains *every* term as a substring (`all(t in block for t in terms)`).
7. **Initial match** on `query_terms`.
8. **Progressive relaxation** only when `len(query_terms) > 2` and initial match failed:
   - For subset size `n` from `len(terms)-1` down to `max(1, len(terms)//2)`:
     - Enumerate `combinations(query_terms, n)`.
     - Decrement a budget of `_MAX_RELAXATION = 50` per combo; break the inner loop when `budget < 0`.
     - Stop as soon as a combo yields a match, or when the budget is exhausted.
   - Terms are only ever *dropped whole*, never replaced/stemmed/reweighted.
9. **Fallback bucket**: if still no matches → return the "No beliefs found" string.
10. **Format**:
    - `names-only` → `"\n".join(node.id for node in matches[:20])`.
    - Otherwise build the header + up to 20 blocks.

## Side Effects

- **I/O**: opens (and possibly populates the in-memory cache for) the SQLite database via `_with_network`. On cache miss, reads the file (`Storage.load()`). No writes.
- **Memory**: populates `_network_cache[db_path]` with `(mtime, network)` (handled by the context manager).
- No mutation of `net.nodes`, no calls to `net.retract/assert`, no `pubsub` events.
- No logging on failure (silent "No beliefs found…").

## Error Handling

- **Swallowed**: all "not found" cases return the literal message string — the caller cannot distinguish "DB empty" from "query genuinely has no hits". No exception.
- **Not caught by `lookup`**:
  - `Storage` load / `Network` load failures will propagate as whatever `Storage` raises.
  - `_is_visible` will raise `AttributeError` if a node has `metadata is None` (the code uses `node.metadata.get(...)` directly, not `(node.metadata or {}).get(...)`).
  - `re.findall` on non-string `query` will raise `TypeError`.
- **Backend divergence**: when `pg_conninfo` is set, `format` is silently dropped. A caller requesting `"names-only"` against Postgres will receive the full block format (or whatever the Postgres `lookup` returns). This is a latent contract violation.

## Usage Patterns

Typical caller:

```python
from reasons.api import lookup

text = lookup("prompt injection", visible_to=["org:internal"], db_path="reasons.db")
print(text)                       # pretty output
```

- Used mainly by CLI (`reasons lookup <query>`) and by LangGraph tool wiring where a plain text blob is desirable.
- Callers that need structured results, JSON, or pagination should use `search()` instead — `lookup` has no `limit`/`offset`/`sort`/`regex`.
- Callers relying on `visible_to` must ensure the list is complete — `_is_visible` requires *subset*, not intersection.

## Dependencies

- **Module-internal**: `_with_network`, `_pg_dispatch`, `_is_visible`, `_STOP_WORDS`.
- **Stdlib**: `re`, `itertools.combinations`.
- **Indirect**: `Storage` (via `_with_network`), `Network`, `_network_cache`.
- **Cross-backend**: `reasons.pg.PgApi.lookup` when `pg_conninfo` is truthy.

## Assumptions Not Enforced by the Type System

1. **Empty / all-stopword query matches everything.** `_match([])` returns all nodes because `all([])` is `True`. Passing `""` or `"the"` returns up to 20 arbitrary beliefs rather than an empty result.
2. **Docstring/code divergence on metadata.** The docstring claims the search corpus includes "metadata"; it does not. Metadata is only read for `_is_visible` (via `access_tags`), never for matching.
3. **Substring, not word-boundary.** `"cat"` matches `"category"`, `"concatenate"`, etc. This is intentional per the flat-file parity goal, but is easy to misinterpret.
4. **Outlist is invisible to search and to the "Depends on" line.** Only `j.antecedents` is used both for matching and printing, even though outlist IDs are also graph edges.
5. **`format` is not forwarded to Postgres.** A backend-agnostic caller cannot rely on `names-only`.
6. **Dependents in the block create reverse matches.** A node is returned if an *outgoing* dependent ID contains the query term, which can surprise users searching for a premise.
7. **Silent 20-node cap.** The header reports the true total, but the caller receives at most 20 entries; there's no `truncated` signal in the string beyond counting `### N`.

## Topics to Explore

- [function] `reasons/api.py:search` — Richer sibling that supports FTS5, neighbors, JSON output, regex, pagination, and namespacing; the natural upgrade path from `lookup`.
- [function] `reasons/api.py:_with_network` — The caching + write-flag lifecycle that governs whether `lookup` reuses or reloads the network.
- [function] `reasons/api.py:_pg_dispatch` — How the Postgres branch is wired, and why parameters like `format` silently drop out.
- [file] `tests/test_hide_out.py` — Confirms the `include_out` semantics and interaction with visibility filtering.
- [file] `tests/test_pg_dispatch.py` — Documents what parameters actually reach the Postgres backend for `lookup` (and thus which are silently dropped).

## Beliefs

- `lookup-requires-query-tokenization` — All query terms are matched as lowercase substrings of a per-node block, so substring hits like "cat"→"category" are expected behavior.
- `lookup-empty-query-matches-all-nodes` — Because `_match([])` returns all blocks (`all([])` is truthy), an empty or stop-word-only query returns up to 20 beliefs instead of nothing.
- `lookup-omits-metadata-from-search-corpus` — The constructed `block_parts` include `id`, `text`, `source`, `source_hash`, `date`, `antecedents`, and `dependents`, but **not** `node.metadata` (contradicting its docstring).
- `lookup-drops-format-when-pg-dispatched` — `_pg_dispatch` is invoked with only `query`, `visible_to`, and `include_out`, so `format="names-only"` is not honored when `pg_conninfo` is set.
- `lookup-produces-at-most-twenty-blocks` — Regardless of the reported match count in the header, at most 20 blocks are stringified (both `full` and `names-only`).
