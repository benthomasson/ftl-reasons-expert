---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: The `porter unicode61 tokenchars '-_'` tokenizer, and why FTS entries are rebuilt from scratch each save.

## What `porter unicode61 tokenchars '-_'` means

`nodes_fts` is defined in two places:

- Initial schema: `reasons/storage.py:71`
  ```sql
  CREATE VIRTUAL TABLE IF NOT EXISTS nodes_fts
  USING fts5(id, text, tokenize="porter unicode61 tokenchars '-_'");
  ```
- Every `Storage.save`: `reasons/storage.py:225-226`
  ```python
  self.conn.execute("DROP TABLE IF EXISTS nodes_fts")
  self.conn.execute(
      'CREATE VIRTUAL TABLE nodes_fts USING fts5(id, text, tokenize="porter unicode61 tokenchars \'-_\'")'
  )
  ```

That tokenizer string is SQLite FTS5 tokenizer configuration:

- `unicode61`
  - Unicode-aware tokenizer.
  - Case-folds text by default.
  - Removes diacritics by default, so `café` and `cafe` can match.
  - Normally treats spaces and punctuation as separators.

- `porter`
  - Wraps the base tokenizer and applies the Porter English stemming algorithm.
  - Example: `running` is indexed/queried as something like `run`.
  - It is English-oriented, so it may be imperfect for identifiers or non-English text.

- `tokenchars '-_'`
  - Adds `-` and `_` to the set of characters considered part of a token rather than separators.
  - So `foo_bar` stays as one token instead of becoming `foo`, `bar`.
  - So `foo-bar` stays as one token instead of becoming `foo`, `bar`.
  - This is useful for code identifiers, flags, filenames, snake_case/kebab-case terms, etc.
  - Tradeoff: an exact search for `foo` will not match the token `foo_bar` unless a prefix query like `foo*` is used or the query is constructed accordingly.

So the effective tokenizer is: Unicode-aware, diacritic-insensitive, case-insensitive, English-stemmed, and configured to keep hyphens and underscores inside tokens.

## Why FTS entries are rebuilt from scratch each save

`Storage.save` is a full-snapshot persistence function. The observations show:

- It is described as: `"Persist the entire network state to SQLite."`
- It contains the comment: `# Clear and rewrite (simple strategy for small networks)`
- It clears tables such as `node_tags`, `node_sources`, `justifications`, `nodes`, `nogoods`, `repos`, `propagation_log`, and `network_meta`.
- For FTS it explicitly does:
  - `DROP TABLE IF EXISTS nodes_fts` at `reasons/storage.py:225`
  - Recreate `nodes_fts` with the current tokenizer at `reasons/storage.py:226`
  - Then insert each node into FTS at `reasons/storage.py:258`:
    ```python
    self.conn.execute(
        "INSERT INTO nodes_fts (id, text) VALUES (?, ?)",
        (node.id, node.text),
    )
    ```

Why drop/recreate instead of incremental updates?

1. **`save()` already rewrites the entire network.**
   It does not track dirty nodes or perform partial updates. Since every node is being rewritten anyway, rebuilding FTS from scratch is the simplest way to keep the index consistent.

2. **It guarantees no stale FTS rows.**
   If a node was deleted or its text changed in memory, a drop/recreate removes any old FTS entries for that node. There is no need for delete/update/insert FTS logic.

3. **It avoids FTS trigger and synchronization complexity.**
   The code does not need triggers on `nodes` or manual FTS update paths. FTS is just another projection of the current in-memory `Network`.

4. **It re-applies the tokenizer definition from code.**
   The initial schema uses `CREATE VIRTUAL TABLE IF NOT EXISTS`, which will not alter an existing table. But `Storage.save` drops and recreates `nodes_fts`, so the current tokenizer string is enforced on save.

5. **It is atomic with the rest of the save.**
   `Storage.save` runs inside `with self.conn:`, so the drop/recreate/insert sequence participates in the same transaction as the other table rewrites.

This is separate from `Network._rebuild_dependents()` in `reasons/network.py:27`. That function rebuilds dependents indexes and is called from places such as `reasons/import_agent.py:37`, `reasons/import_agent.py:84`, and `reasons/storage.py:433`. It is not the `nodes_fts` rebuild. The FTS rebuild happens directly inside `Storage.save`.

Also note: `nodes_fts` is a standalone FTS5 table, not an external-content FTS table. The tests show the external-content pattern for `chunks_fts`:

- `tests/test_ask.py:365`
- `tests/test_ask.py:367`
  ```sql
  INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')
  ```

That `VALUES('rebuild')` command is for external-content FTS tables. Here `nodes_fts` is instead dropped and recreated manually.

## What the observations do not show

The observations do not show:

- The exact start/end line range of `Storage.save`.
- How `reasons/api.py:3244` constructs the `MATCH ?` query string, which matters for escaping hyphen/underscore tokens.
- Whether any triggers or other code write to `nodes_fts` outside `Storage.save`.
- The full `load()` implementation.

## Topics to Explore

- [file] `reasons/storage.py` — Contains the FTS schema, `Storage.save`, and the full-snapshot persistence strategy.
- [function] `reasons/storage.py:Storage.save` — Shows the drop/recreate FTS flow and per-node `INSERT INTO nodes_fts`.
- [function] `reasons/network.py:_rebuild_dependents` — Separate dependents-index rebuild; useful to distinguish from the FTS rebuild.
- [file] `tests/test_dependents_integrity.py` — Tests canonical dependents rebuild behavior and stale-entry clearing.
- [general] `FTS5 external-content rebuild semantics` — Compare `nodes_fts` drop/create with the `INSERT INTO ... VALUES('rebuild')` pattern used for external-content tables in `tests/test_ask.py`.

## Beliefs

- `nodes-fts-uses-porter-unicode61-tokenchars` — `nodes_fts` is created with `tokenize="porter unicode61 tokenchars '-_'"` in both `SCHEMA` and `Storage.save`.
- `tokenchars-treats-hyphen-and-underscore-as-token-characters` — The `tokenchars '-_'` argument keeps `-` and `_` inside tokens instead of treating them as separators.
- `storage-save-rewrites-all-persisted-state` — `Storage.save` clears `nodes`, `justifications`, `nogoods`, and other tables before reinserting from the in-memory `Network`.
- `storage-save-drops-and-recreates-nodes-fts` — `Storage.save` executes `DROP TABLE IF EXISTS nodes_fts` and recreates it before inserting `(id, text)` rows.
- `fts-rebuild-is-distinct-from-rebuild-dependents` — The FTS rebuild occurs in `Storage.save`; `Network._rebuild_dependents` is a separate dependents-index rebuild called elsewhere.
