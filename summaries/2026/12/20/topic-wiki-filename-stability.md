---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Check NFC/NFD behavior, case-insensitive filesystems, URL encoding, and rerun stability.

# NFC/NFD, Case-Insensitivity, URL Encoding, and Rerun Stability

Short version: **the codebase does none of the classic mitigations for these four concerns** — there is no Unicode normalization, no URL encoding, case-insensitivity exists only in search (not identity), and rerun stability is partial. Here's the breakdown, with the caveats about what the observations *can't* tell us.

## 1. NFC/NFD: the "normalize" hits are a red herring

All four matches for the NFC/NFD pattern are **vector L2 normalization**, not Unicode normalization:

- `reasons/embeddings.py:183` — `def normalize(vector: list[float]) -> list[float]:`
- `reasons/embeddings.py:365` — `unit = normalize(vector)`
- `reasons/api.py:3566` — `query_vector = emb.normalize(vectors[0])`
- `tests/test_embeddings.py:260` — asserts on the same vector math

README.md:215 confirms this: *"Vectors are L2-normalised before they are stored."* There is no `import unicodedata` anywhere in the matches. **Zero Unicode normalization is applied to node IDs, text, or filenames.**

Consequences:

- **Identity is byte-exact.** `nodes.id` is `TEXT PRIMARY KEY` (`reasons/storage.py` SCHEMA), which uses SQLite's default BINARY collation. NFC `"café"` (U+00E9) and NFD `"café"` (e + U+0301) are **two different nodes**. Re-importing the "same" node from an NFD-producing source (macOS filenames, some editors) creates a duplicate rather than updating.
- **Search won't save you.** The FTS tokenizer is `porter unicode61` (`storage.py`, `FTS_TOKENIZE`). unicode61 case-folds but does *not* canonically normalize, so NFC and NFD forms are different tokens — the duplicate is also undiscoverable via search.
- **Filenames: mostly sidestepped, with one leak.** `_page_name` (`reasons/build_wiki.py:51`) strips everything non-ASCII:

  ```python
  safe = re.sub(r'[^a-z0-9]+', '-', label.lower()).strip('-')
  return safe or "other"
  ```

  This removes most Unicode filename hazards, but it has an NFC/NFD asymmetry: NFC `"café"` → `"caf"` (the composed é becomes one stripped character), while NFD `"café"` → `"cafe"` (the base `e` survives; only the combining accent is stripped). **The same label in different normalizations produces two different wiki pages.**

## 2. Case-insensitive filesystems (and case-insensitivity in general)

The system has **two case regimes**, and they don't agree:

- **Identity layer: case-sensitive.** BINARY collation on the primary key means `"Node-A"` ≠ `"node-a"`. Nogood IDs (`reasons/network.py:394-395`, duplicated in `reasons/pg.py:2052-2053`) are `"nogood-" + "-".join(sorted(node_ids))` — deterministic for a fixed node set, but case-sensitive inputs propagate into the ID.
- **Search layer: case-insensitive**, via unicode61 case-folding. This is documented at README.md:180 (*"Search nodes by text or ID (case-insensitive)"*). So search finds `"node-a"` when you type `"Node-A"`, but exact ID operations treat them as distinct nodes.
- **Generated filenames: immune to case collisions.** Because `_page_name` forces everything to lowercase ASCII, two generated wiki pages can never differ only by case — the classic macOS/Windows `Foo.md`/`foo.md` clobbering can't happen *between generated pages*. Label collisions from different-cased labels ("Caching" vs "caching") fall into the dedup at `build_wiki.py:551-559`: reserved slugs get `-topic`, further collisions get `-2` appended (note: repeatedly, so `foo-2`, then `foo-2-2` — quirky but terminating and unique).
- **Uploaded filenames: unverified risk.** `reasons/api.py:2460-2466` passes raw user-supplied filenames straight into `upload_file(parsed_id, filename, content.encode("utf-8"), resolved_token)`. Content is UTF-8 encoded, but filename sanitization isn't visible in these observations. `chunks.filename` is stored as plain TEXT (`tests/test_ask.py:358, 603-608`). If `upload_file` writes to disk or dedups by name, macOS APFS is *both* case-insensitive *and* normalization-insensitive — the lowercase-ASCII mitigation that protects wiki pages doesn't extend here.

## 3. URL encoding: absent entirely

Every urllib match is `urllib.request`/`urllib.error` — HTTP client plumbing (`reasons/embeddings.py:123-130`, `reasons/hf.py:6-7`, `reasons/mind_service.py:5-6`, plus test patches). **There is no `urllib.parse`, no `quote()`, no `urlencode()` anywhere.**

Where encoding would matter — `reasons/build_wiki.py`:

```python
def _link(nid, node_to_page):
    page = node_to_page.get(nid)
    return f"[{nid}]({page}#{nid})" if page else nid
```

and `_source_text`: `f"[{ref}]({url})"`. Node IDs and source URLs are interpolated **raw** into markdown link destinations. Node IDs are free-form TEXT with no visible validation, so an ID like `my belief (v2)` produces a syntactically broken link (spaces and parens break the `(...)` destination). Additionally, the anchor `#{raw-id}` won't match GitHub-style heading slugs — `_format_node` emits `### {node_id}`, which GitHub slugifies to lowercase-dashes, so mixed-case or punctuated IDs produce links that silently don't resolve. The system implicitly assumes kebab-case ASCII IDs (as in the tests: `"caching-strategy-redis"`), enforced nowhere. This is deterministic across reruns — just wrong.

## 4. Rerun stability

**Rerun-safe:**
- All DDL in `storage.py` uses `CREATE TABLE/INDEX IF NOT EXISTS` (nodes, justifications, nogoods, repos, `nodes_fts`, node_tags, node_sources, plus `EMBEDDINGS_SCHEMA` and `PROPOSALS_SCHEMA`) — schema creation/migration is idempotent.
- `node_embeddings` is keyed `(node_id, model)` with a `text_hash`, and the schema comment says stale vectors are *"ignored by readers and removed by `reasons embed`"* — the embed command is explicitly designed to be re-run.
- Nogood ID derivation (`network.py:394-395`) is a pure function of the node set.

**Not idempotent / diff-unstable:**
- `propagation_log` is append-only with AUTOINCREMENT rowid + timestamp — reruns append by design.
- `justifications` also uses AUTOINCREMENT rowid as its primary key. The `content_hash` column suggests dedup intent, but nothing visible enforces uniqueness — a re-import may duplicate rows unless `save()` checks the hash. Also `supporting_justification` is a positional index into a node's justifications; if a rewrite renumbers rows, that reference must be updated consistently. Both need the unseen `save()` source.
- `reasons/export_markdown.py` writes `updated_at: "{meta['updated_at']}"` into the YAML frontmatter, and `build_meta` is called *without* an `updated_at` argument — it's computed internally, almost certainly from wall-clock time. That means `export-markdown` output differs byte-wise on every rerun even with unchanged data. Verify in `reasons/metadata.py`.
- `build_wiki.py:551-559` slug allocation is **order-dependent**: which label gets `"caching"` vs `"caching-2"` depends on label iteration order. Deterministic only if that iteration is sorted — the loop isn't in the visible excerpt.
- Unknown whether `build_wiki` clears its output directory before regenerating (it imports `os` and `tempfile`, but their uses are beyond line 250). If labels change case or normalization between runs, stale pages may linger.

Docs: only two README matches for these concerns (README.md:180 case-insensitive search; README.md:215 L2 normalization). Idempotency and rerun guarantees are undocumented.

## What the observations can't tell us

1. `reasons/build_wiki.py` lines ~250-645 — the actual `build_wiki()`, `generate_wiki_page`, `_linkify` (imported in `tests/test_build_wiki.py` but never shown), output-dir handling, and label iteration order.
2. `api.upload_file` — filename sanitization for uploads.
3. `metadata.build_meta` — the source of `updated_at`.
4. Node-ID validation in `api.add_node` — whether kebab-case ASCII is enforced at creation or only assumed.
5. How `nodes_fts` stays in sync with `nodes` (triggers vs explicit rebuild) — affects import-rerun correctness.

---

## Topics to Explore

- [file] `reasons/build_wiki.py` — Lines 250-645 weren't captured; they contain `build_wiki()`, `generate_wiki_page`, `_linkify`, and the output-directory logic that determines rerun behavior (cleanup of stale pages, label iteration order behind the `used_slugs` dedup at lines 551-559).
- [function] `reasons/api.py:upload_file` — Called at api.py:2465 with raw user filenames; its sanitization (or absence) decides whether uploads can collide or corrupt on case-insensitive, normalization-insensitive filesystems.
- [function] `reasons/metadata.py:build_meta` — Computes `updated_at` for the export frontmatter; if it's wall-clock time, `reasons export-markdown` is not byte-stable across reruns with unchanged data.
- [general] `fts-vs-identity-case-semantics` — Trace how `nodes_fts` (porter unicode61) is queried in `api._fts_search` versus direct ID lookups, to pin down the case-insensitive-search / case-sensitive-identity asymmetry and where it can confuse users.
- [function] `reasons/storage.py:save` — The embeddings-schema comment says save() rewrites the nodes table; check whether justifications are deduped via `content_hash` and whether `supporting_justification` indices survive the rewrite on import reruns.

## Beliefs

- `normalize-implements-l2-vector-scaling` — Every `normalize()` in the codebase (reasons/embeddings.py:183, reasons/api.py:3566) scales embedding vectors to unit length; no code path performs Unicode NFC/NFD normalization on node IDs, text, or filenames.
- `node-ids-have-byte-exact-identity` — Node IDs are `TEXT PRIMARY KEY` under SQLite's default BINARY collation, so NFC/NFD variants and case variants are distinct nodes even though FTS search matches them case-insensitively.
- `page-name-produces-lowercase-ascii-slugs` — `_page_name` (reasons/build_wiki.py:51) lowercases and strips every non-`[a-z0-9]` character, so generated wiki filenames cannot collide case-only on case-insensitive filesystems.
- `nfc-nfd-labels-produce-distinct-wiki-slugs` — `_page_name("café")` returns `"caf"` for NFC input but `"cafe"` for NFD input, so the same label in different Unicode normalizations yields two different wiki pages.
- `build-wiki-links-omit-url-encoding` — `_link` and `_source_text` in reasons/build_wiki.py interpolate raw node IDs and source URLs into markdown link destinations with no `urllib.parse` quoting, so IDs containing spaces or parentheses render as broken links.
