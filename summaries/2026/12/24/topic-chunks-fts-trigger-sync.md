---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: FTS5 contentless tables need `AFTER INSERT/UPDATE/DELETE` triggers on the content table; investigate whether the missing triggers live in migration SQL, or whether callers are expected to run `INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')`.

# `chunks_fts` sync: triggers vs. `'rebuild'`

## Short answer

**Neither.** The missing triggers don't live in migration SQL — they don't exist anywhere — and no production code runs the `'rebuild'` command either. In fact, **no production code creates `chunks_fts` or its `chunks` content table at all**. Both the DDL and the index-maintenance logic live exclusively in test fixtures. The only production reference to `chunks_fts` is the read-side query in `reasons/ask.py:255-258`.

So the question's premise ("the missing triggers") assumes there's production schema for them to be missing *from*. There isn't, in this repo.

## A terminology correction that changes the question

The fixtures define `chunks_fts` as:

```sql
CREATE VIRTUAL TABLE chunks_fts USING fts5(text, content=chunks, content_rowid=id)
```

This is an **external content** table, not a contentless one:

- **Contentless** (`content=''`): FTS stores only the inverted index; original text is unrecoverable, and there's nothing to `'rebuild'` *from*.
- **External content** (`content=chunks`): FTS stores only the index but reads text on demand from `chunks` via `content_rowid=id`. This is precisely the setup where SQLite's docs prescribe `AFTER INSERT/UPDATE/DELETE` triggers on the content table — **or**, for bulk loads, the `'rebuild'` command, which discards the whole index and rebuilds it from `chunks`.

Because it's external-content, `'rebuild'` is a valid (and self-healing) sync strategy — and that's exactly what the `tests/test_ask.py` fixtures use.

## What the evidence shows

**1. Zero triggers in the entire repo.** The `TRIGGER` search returned 0 matches. The schema strings in `reasons/storage.py` (`SCHEMA` with `nodes_fts` at line 78, `EMBEDDINGS_SCHEMA`, `PROPOSALS_SCHEMA`) contain no trigger DDL, and `_init_schema` (comment at line 159: "Check which tables exist before SCHEMA creates them (for migration)") does column additions, `node_tags`/`node_sources` backfill, and one FTS tokenizer migration — nothing about `chunks_fts`. The other "migrat*" hits are the unrelated `migrate-defeaters` feature (`reasons/cli.py:285`, `reasons/api.py:1621`), a *data* migration converting `retract_reason` strings into defeater nodes.

**2. `chunks_fts` creation is test-only.** All `CREATE VIRTUAL TABLE ... chunks_fts` hits are in fixtures: `tests/test_ask.py:365, 620, 732, 785`, `tests/test_search_sources.py:23`, `tests/test_report_belief.py:172`. Production `fts5` hits are only for `nodes_fts` (`storage.py:22, 78`).

**3. The `'rebuild'` command is test-only.** Four occurrences, all in `tests/test_ask.py` (lines 367, 622, 734, 787), immediately after creating the table and populating `chunks`.

**4. The tests document two competing sync conventions — both test-only:**

- **Convention A — bulk load then `'rebuild'`** (`test_ask.py:365-367` and the three sibling sites): insert into `chunks`, then `INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')`. This is the pattern the question asks about, and the fixtures treat it as the caller's responsibility.
- **Convention B — direct index inserts** (`test_search_sources.py:40-48`, `test_report_belief.py:174`): insert straight into `chunks_fts(rowid, text)`. External-content tables accept direct inserts (the text is tokenized into the index; `chunks` is only consulted to render text at query time). This works but makes the FTS table, not `chunks`, the source of truth for the index.

**5. Red herrings:** 25 of the 29 `rebuild` matches are `Network._rebuild_dependents` (`reasons/network.py:27`; callers at `import_agent.py:37, 84` and `storage.py:467`). That maintains an in-memory dependents index for the argumentation graph — completely unrelated to FTS5.

## How this codebase maintains its *other* FTS table

`nodes_fts` (`storage.py:22, 78`) is a **plain** FTS5 table — no `content=` option, so it stores its own copy of `(id, text)` and triggers are structurally inapplicable. Its maintenance is aggressively app-managed:

- `Storage.save()` drops and recreates `nodes_fts` inside its clear-and-rewrite transaction, inserting one row per node (the "Clear and rewrite (simple strategy for small networks)" block, ~lines 259–280).
- `_init_schema` even contains a one-off FTS migration: if `nodes_fts` was built with a different tokenizer (releases ≤ 0.59.0), it drops it, re-runs `FTS_CREATE`, and repopulates from `nodes` (~lines 174–183). That's a hand-rolled rebuild-from-content — same shape as the `'rebuild'` command — confirming the philosophy: **derived indexes are disposable and rebuilt wholesale by application code, never kept in sync by triggers.**

`chunks_fts` is the odd one out: an external-content table whose owning producer never appears in production code.

## Consequences if nothing syncs

If `chunks` is mutated without triggers or a rebuild, `ask.py`'s query degrades silently:

- **New rows:** never match.
- **Updated rows:** match on the *old* text.
- **Deleted rows:** mostly masked by the inner join `JOIN chunks c ON c.id = chunks_fts.rowid` (`ask.py:256`), which filters dangling index entries — *unless* a rowid is reused, producing false positives.

## What the observations can't tell us

- **Who creates and populates `chunks` in production?** No DDL for `chunks` appeared in any result. `tests/test_build_wiki.py` (line 1117 references a rebuild/drop test) hints at a wiki-build pipeline — that's the most likely owner of the FTS sync, and it's outside these search results.
- **Does any CLI command or import path run `'rebuild'` or direct inserts?** Nothing in the observations shows a production caller.
- **Is `ask.py` purely read-only against this DB?** Lines 255–258 are a SELECT, but the surrounding function — how the DB is opened, whether a missing table is handled, whether the contract is documented — isn't shown.
- **Tokenizer inconsistency:** fixtures create `chunks_fts` *without* `tokenize=`, so it defaults to `unicode61`, while `nodes_fts` uses `'porter unicode61'` (`storage.py:20-22`). The two indexes have different stemming behavior — possibly unintentional.

## Topics to Explore

- [general] `chunks-table-provenance` — Find the production code that creates and populates the `chunks` content table; none appeared in the observations, and the wiki-build pipeline hinted at by `tests/test_build_wiki.py` is the prime suspect and natural owner of FTS sync.
- [file] `reasons/ask.py` — The only production consumer of `chunks_fts` (lines 255–258); read the surrounding function to see how the DB is opened, whether a missing table is handled, and whether the sync contract is documented.
- [file] `reasons/storage.py` — The codebase's canonical FTS maintenance pattern: `FTS_CREATE` (line 22), drop-and-recreate in `save()` (~259–280), and the tokenizer-migration rebuild in `_init_schema` (~174–183); use it as the template for what a `chunks_fts` owner should look like.
- [general] `fts5-external-content-sync` — SQLite's documented sync options for external-content tables: triggers for incremental writes, the `'rebuild'` command for bulk loads, and direct inserts — plus the contentless (`content=''`) vs. external-content distinction that determines which options even exist.
- [function] `reasons/network.py:_rebuild_dependents` — Disambiguate the 25 non-FTS "rebuild" matches; it rebuilds an in-memory dependents index for the argumentation graph and is unrelated to FTS5.

## Beliefs

- `repo-defines-zero-sqlite-triggers` — A repo-wide search for `TRIGGER` returns no matches; all derived-index sync in this codebase is application code, never trigger-based.
- `chunks-fts-exists-only-in-test-fixtures` — No production module creates `chunks_fts`, its content table `chunks`, or runs the FTS5 `'rebuild'` command; all DDL and maintenance live in tests (`tests/test_ask.py:365/620/732/785`, `tests/test_search_sources.py:23`, `tests/test_report_belief.py:172`).
- `nodes-fts-is-plain-fts5-rebuilt-on-every-save` — `nodes_fts` (`storage.py:22, 78`) uses no `content=` option, and `Storage.save()` drops, recreates, and repopulates it inside its clear-and-rewrite transaction, so trigger-based sync is structurally inapplicable to it.
- `ask-inner-join-masks-dangling-index-entries` — `ask.py:256` joins `chunks` on `chunks_fts.rowid`, so index entries for deleted chunks are silently filtered, while new or updated `chunks` rows remain invisible or match stale text until a rebuild.
- `chunks-fts-tokenizer-differs-from-nodes-fts` — Test fixtures create `chunks_fts` without `tokenize=` (default `unicode61`) while `nodes_fts` uses `'porter unicode61'` (`storage.py:20-22`), so stemming behavior differs between the two FTS indexes.
