---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Decide whether callers should continue omitting `db_path` or pass `None` explicitly for readability.

## Recommendation

**Continue omitting `db_path` for normal calls that use the default database.** Do **not** pass `db_path=None` explicitly for readability unless the callee explicitly declares `db_path: ... | None = None` and documents what `None` means.

In this codebase, `None` is **not** the universal default sentinel for `db_path`. For most API functions it is a different, often invalid value.

### Evidence

- Most `reasons/api.py` public functions default to `DEFAULT_DB` with a `str` type, for example:
  - `reasons/api.py:191` — `init_db(db_path: str = DEFAULT_DB, ...)`
  - `reasons/api.py:473` — `retract_node(node_id: str, reason: str = "", db_path: str = DEFAULT_DB, ...)`
  - `reasons/api.py:755` — `assert_node(node_id: str, db_path: str = DEFAULT_DB, ...)`
  - `reasons/api.py:942` — `show_node(node_id: str, visible_to: list[str] | None = None, db_path: str = DEFAULT_DB, ...)`

- `reasons/api.py:116` defines `_with_network(db_path: str, write: bool = False)`. Its body calls `os.path.getmtime(db_path)` and `Storage(db_path)`. Passing `None` there would fail or be incorrect.

- `reasons/storage.py` defines `Storage.__init__(self, db_path: str | Path, ...)`, which does `Path(db_path)`. It does not accept `None`.

- `reasons/ask.py:383` and `reasons/derive.py:647` also default `db_path="reasons.db"`, so passing `None` to those entry points is not equivalent to omitting the argument.

- `db_path: str | None = None` appears only in selected places, such as:
  - `reasons/pubsub.py:38` — `subscribe(callback, db_path: str | None = None)`
  - `reasons/pubsub.py:50` — `unsubscribe(callback, db_path: str | None = None)`
  - `reasons/pubsub.py:61` — `has_subscribers(db_path: str | None = None)`
  - `reasons/api.py:172` — `clear_network_cache(db_path: str | None = None)`
  - `reasons/verify.py:52` — `read_source(source, db_path=None)`
  - `reasons/repair.py:361` and `reasons/repair.py:497` — `db_path=None` defaults

Those are the exception, not the rule. Even there, explicit `None` is only preferable when the `None` behavior is meaningful, e.g. `clear_network_cache(db_path=None)` means “clear all caches” per `reasons/api.py:172`.

### Practical caller guideline

| Situation | Recommendation |
|---|---|
| Calling an API that defaults to `DEFAULT_DB` | Omit `db_path` |
| Calling `ask()` or `apply_proposals()` with default DB | Omit `db_path` |
| Using a non-default database | Pass a concrete path, e.g. `db_path=path` |
| Calling a function whose signature explicitly allows `None` | Pass `None` only if you mean that function’s documented `None` semantics |
| Wanting explicit default readability | Pass `DEFAULT_DB` / `"reasons.db"` if truly desired, not `None` |

For readability, `api.retract_node(node_id)` is clearer than `api.retract_node(node_id, db_path=None)` because the latter suggests “no database” or “unspecified,” while the actual default is `"reasons.db"`.

Also note that `reasons/mcp_server.py` always passes `_get_db()` to API calls, e.g. `reasons/mcp_server.py:70`, `:82`, `:139`, etc. That is intentional runtime configuration, not a readability convention.

The observations do not show the bodies of every `repair.py` and `verify.py` helper, so their `db_path=None` behavior should be checked separately. For the main `reasons/api.py` surface, however, explicit `None` should not be used as a readability default.

## Topics to Explore

- [file] `reasons/api.py` — Review all public signatures and `_with_network` usage to confirm which functions accept `None` versus `DEFAULT_DB`.
- [function] `reasons/api.py:_with_network` — Shows that `db_path` is passed directly to `os.path.getmtime` and `Storage`, so `None` is not valid for most API paths.
- [file] `reasons/pubsub.py` — Contains several `str | None = None` signatures; verify the intended meaning of `None` there.
- [file] `reasons/repair.py` — Has `db_path=None` defaults; inspect whether `None` means auto-detect, current DB, or something else.
- [file] `reasons/mcp_server.py` — Demonstrates explicit runtime path passing with `_get_db()` rather than relying on defaults.

## Beliefs

- `api-default-db-is-not-none` — Most `reasons/api.py` functions type `db_path` as `str` and default it to `DEFAULT_DB`, not `None`.
- `api-with-network-requires-concrete-db-path` — `_with_network` requires a concrete `db_path` because it calls `os.path.getmtime` and `Storage` with it.
- `none-db-path-is-selective-sentinel` — `db_path=None` is declared only in selected helpers such as `pubsub.subscribe`, `clear_network_cache`, `verify.read_source`, and some `repair.py` functions.
- `mcp-server-passes-concrete-db-path` — `reasons/mcp_server.py` always passes `_get_db()` to API calls instead of omitting `db_path` or passing `None`.
- `test-db-path-none-is-helper-default` — The `db_path=None` occurrences in tests are `run_cli` helper defaults, not direct API calls.
