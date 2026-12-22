---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Locate the `add_tags()`/`add_source()` implementations referenced by `Storage.save` and see which API/CLI paths call them.

# Locating `add_tags()` / `add_source()` and Their Call Paths

## ⚠️ Data-quality note first

The observations contain an internal contradiction: the regex searches (`def add_tags|def add_source`, `class Storage|def save|add_tags|add_source`, etc.) all returned **0 matches**, yet the symbol-based usage searches found `def add_tags` at `reasons/api.py:1010` and `def add_source` at `reasons/api.py:1079` — either of which would match those regexes. The pipe-alternation searches clearly malfunctioned. **Treat all zero-match regex results as false negatives and rely on the symbol-based searches, which are internally consistent.**

Consequence: we have *no* view of the `Storage` class body, the `save` method body, or the context around the storage.py comment. Those gaps are called out below.

## 1. The implementations live in the API layer, not in `Storage`

There are no `add_tags`/`add_source` methods on `Storage`. Both are module-level functions in `reasons/api.py`:

| Function | Definition | PostgreSQL guard |
|---|---|---|
| `add_tags` | `reasons/api.py:1010` — `def add_tags(node_id: str, tags: list[str], db_path: str = DEFAULT_DB, ...` | `api.py:1014` — `raise NotImplementedError("add_tags is not supported with PostgreSQL yet")` |
| `add_source` | `reasons/api.py:1079` — `def add_source(node_id: str, source_ref: str, source_type: str = "", ...` (plus a `label` kwarg, per test usage at `tests/test_api.py:2327`) | `api.py:1085` — `raise NotImplementedError("add_source is not supported with PostgreSQL yet")` |

The `reasons/api.py` import list corroborates the architecture: it imports **both** `Storage` (and `PROPOSALS_SCHEMA`) from `storage` **and** stdlib `sqlite3`. The `Storage`-based path is used by the rest of the API; `add_tags`/`add_source` take the raw `sqlite3` path.

## 2. What the `Storage.save` reference actually is

The only hit in `reasons/storage.py` is a **comment**, not a call:

```python
# reasons/storage.py:244
# add_tags()/add_source() write directly to these tables,
```

This is the reference your question points at: `Storage.save` (or the schema code near it) does not invoke these functions — the comment *warns about* them. It says `add_tags()`/`add_source()` bypass the `Storage` abstraction and write raw SQL to "these tables" (almost certainly the tags and sources tables defined nearby). The trailing comma means the sentence continues on line 245+, which wasn't captured — so the exact caveat (likely something like "so schema changes must keep their SQL in sync") is unknown. Whether the comment sits inside `save` or in schema-setup code can't be confirmed because the `class Storage`/`def save` search failed.

**Inferred data flow:**

```
CLI command "add-source"  (cli.py:4389 dispatch)
  └─ cmd_add_source (cli.py:638) ──► api.add_source (api.py:1079)
CLI tags handler (cli.py:607) ─────► api.add_tags  (api.py:1010)
        both: postgres backend? ──► NotImplementedError (1014 / 1085)
        else: raw sqlite3 writes to tag/source tables
              (bypassing Storage.save — see storage.py:244)
```

## 3. Call paths

**CLI (the only production callers):**
- `reasons/cli.py:607` — inside an unnamed handler (presumably `cmd_add_tags`): `result = api.add_tags(args.node_id, args.tags, **_backend_kwargs(args))`
- `reasons/cli.py:638–640` — `def cmd_add_source(args):` calls `api.add_source(...)`
- `reasons/cli.py:4389` — the command dispatch table maps `"add-source": cmd_add_source`. The equivalent `"add-tags"` entry wasn't captured (the search was `add_source`-specific) but must exist near 4389.
- `_backend_kwargs(args)` threads backend selection (sqlite `db_path` vs. Postgres params) from CLI flags into the API functions — which is exactly why the Postgres guards at api.py:1014/1085 are reachable from the CLI.

**Tests (direct API callers):** The repo-wide symbol search found usages in exactly six files: `api.py` (definitions), `cli.py` (handlers + dispatch), `storage.py` (the comment), and three test files. There is no HTTP/web layer — "API" here means the Python function library.
- `tests/test_api.py:2191–2418` — a dense block pinning behavior: happy path (2191), **idempotency** (2198–2201), missing-node error (2204–2206), multiple tags (2210), `access:secret` filtering (2223), persistence/"survive" (2248, 2284), duplicate sources (2292), export (2312–2313), rebuild (2326–2327), and namespace-filtered queries (`topic:`/`status:`/`origin:`/`priority:`, 2354–2418).
- `tests/test_check_quotes.py:361–365` — the quote checker recognizes sources registered via `add_source`.
- `tests/test_build_wiki.py:552, 629` — `test_source_added_only_with_add_source` shows the wiki builder cares *how* a source was added; the `"cache-flush-rule"` node id at 629 hints at a cache-interaction rule.

## 4. What's missing from the observations

- The `Storage` class body and `Storage.save` implementation (regex search failed) — we can't confirm what `save` persists vs. deliberately skips.
- Line 245+ of `storage.py` — the rest of the comment that explains the coupling caveat.
- The name of the handler containing `cli.py:607` and its dispatch-table entry string.
- Full signatures (parameters after `db_path` — likely backend kwargs).
- Whether `Storage`-side *read* methods consume the tables that `add_tags`/`add_source` write.

## Topics to Explore

- [file] `reasons/storage.py` — Read around line 244 to identify "these tables" and locate `Storage.save` to confirm what it persists versus what `add_tags`/`add_source` write behind its back.
- [function] `reasons/api.py:add_tags` — The full body: the Postgres guard, the raw SQL, and how idempotency is implemented (pinned by `test_add_tags_idempotent`).
- [function] `reasons/api.py:add_source` — The full body, including `source_type`/`label` handling and the missing-node validation tested at `tests/test_api.py:2271`.
- [file] `reasons/cli.py` — Lines ~600–645 (both handlers) and the dispatch table at 4389, to find the registered tags command name and how `_backend_kwargs` selects backends.
- [general] `postgres-backend-gap` — Why tag/source writes lag behind the rest of the API: how other functions support Postgres while these raise `NotImplementedError`, and what porting them would require.

## Beliefs

- `add-tags-add-source-are-api-layer-functions` — `add_tags` and `add_source` are module-level functions in `reasons/api.py` (lines 1010 and 1079), not methods of `Storage`.
- `add-tags-add-source-bypass-storage-save` — Per the comment at `reasons/storage.py:244`, both functions write directly to the tag/source tables via raw `sqlite3`, bypassing `Storage.save`.
- `add-tags-add-source-reject-postgres` — Both functions raise `NotImplementedError` when invoked with the PostgreSQL backend (`api.py:1014`, `api.py:1085`), making tag/source annotation SQLite-only today.
- `add-tags-add-source-production-callers-are-cli-only` — The only non-test callers of either function are the CLI handlers at `cli.py:607` and `cli.py:640` (dispatched via the table at `cli.py:4389`); every other caller in the repo is a test.
- `tags-use-namespace-value-format` — Tags are plain strings in `namespace:value` form; the test suite exercises `topic:`, `access:`, `status:`, `origin:`, and `priority:` namespaces (`tests/test_api.py:2354–2418`).
