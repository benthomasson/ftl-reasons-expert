---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Pattern of searching for other module-level caches (e.g., `_path`, `_root`, `_config`) that may have the same stale-state risk.

## Pattern: module-level mutable state with process lifetime

The stale-state risk is not “every private module-level name.” The risky pattern is:

> A module-level mutable object/singleton is created once at import time, is read or mutated across calls, and is not invalidated when the thing it caches by changes — e.g. db path, project root, config, env var, or connection identity.

The existing `_network_cache` in `reasons/api.py` is the reference example, established by `tests/test_network_cache.py`: it is keyed by db path, stored with an mtime token, has `clear_network_cache(...)`, reloads fresh on writes, and avoids poisoning the cache when a write context raises. Other module-level state should be compared against that contract.

### 1. Start from private module-level assignments, but fix the scan

The observed regex is:

```text
^_[A-Za-z0-9_]+\s*=
```

That catches examples like:

- `reasons/llm.py:54` `_langfuse_handler = None`
- `reasons/llm.py:55` `_langfuse_checked = False`
- `reasons/llm.py:57` `_cost_lock = threading.Lock()`
- `reasons/llm.py:59` `_cost_tracker = {`
- `reasons/api.py:3250` `_STOP_WORDS = frozenset({`
- `reasons/api.py:3599` `_TOPIC_STOP_WORDS = {`
- `reasons/build_wiki.py:13` `_TOPIC_STOP_WORDS = {`
- `reasons/build_wiki.py:243` `_RESERVED_SLUGS = {"index"}`
- `reasons/contradictions.py:63` `_NOGOOD_PATTERN = re.compile(`
- `reasons/ask.py:18`, `19`, `50` string constants

But this regex likely misses annotated assignments such as `_network_cache: dict[...] = {}`. The tests import `_network_cache` from `reasons.api`, yet it does not appear in the 12 `module_level_private_assignments` matches. A better search is:

```text
^_[A-Za-z0-9_]+\s*(?::[^=]+)?\s*=
```

It also misses names initialized or mutated inside functions, which is why the `global` scan matters.

### 2. Classify candidates by mutability and lifecycle

Not all matches are caches:

| Candidate | Location | Classification | Stale-state risk |
|---|---|---|---|
| `_CITE_RULE`, `_CITE_RULE_NATURAL`, `_DEFAULT_TOOLS_SECTION` | `reasons/ask.py:18`, `19`, `50` | string constants | low |
| `_NOGOOD_PATTERN` | `reasons/contradictions.py:63` | compiled regex | low |
| `_RESERVED_SLUGS` | `reasons/build_wiki.py:243` | set constant | low unless mutated |
| `_STOP_WORDS`, `_TOPIC_STOP_WORDS` | `reasons/api.py:3250`, `3599`; `reasons/build_wiki.py:13` | set/frozenset constants | low unless mutated |
| `_langfuse_handler`, `_langfuse_checked` | `reasons/llm.py:54-55`, mutated at `158` | lazy singleton + init flag | high |
| `_cost_tracker` | `reasons/llm.py:59` | mutable dict guarded by `_cost_lock` | medium/high |
| `_db` | `reasons/mcp_server.py:48`, `593` | global singleton | high |
| `_network_cache` | imported in `tests/test_network_cache.py` from `reasons.api` | path-keyed cache | high but mitigated |
| `self._cache` | `reasons/cluster.py:41` | instance cache | not module-level |
| `_path` | `reasons/network.py:818-837` | local recursion parameter | false positive |
| `memo` | `reasons/derive.py:114` | local recursion memo | false positive |

The key distinction is process lifetime. `_langfuse_handler` and `_db` persist across calls, tests, and possibly config/db switches. `self._cache` in `reasons/cluster.py:41` is per instance. `_path` in `reasons/network.py:818` is a function argument reassigned locally at lines 828-837, not module state.

### 3. Search `global` declarations as a strong signal

The `global` scan found:

- `reasons/llm.py:158` `global _langfuse_handler, _langfuse_checked`
- `reasons/mcp_server.py:48` `global _db`
- `reasons/mcp_server.py:593` `global _db`
- `reasons/pubsub.py:62` is a docstring mention, not a real declaration

This is a high-signal search because it identifies module-level names being mutated from functions. `_db` is especially cache-like: a global connection/singleton that may need invalidation when `db_path`, config, or connection settings change. `_langfuse_handler` and `_langfuse_checked` are lazy-init state: once the handler is set, changing env/config will not be observed unless there is a reset path.

### 4. Search cache-like names, not just `_path`, `_root`, `_config`

The `named_cache_references` scan for `\b(_path|_root|_config)\b` only found `_path` as a local parameter in `reasons/network.py:818-837`. There were no `_root` or `_config` matches. That search is too narrow: real caches here are named `_network_cache`, `_db`, `_cost_tracker`, `_langfuse_handler`, `_langfuse_checked`, etc.

A better second-pass search is semantic and name-broadened, for example:

```text
\b(_cache|_cached|_db|_conn|_client|_handler|_checked|_tracker|_state|_session|_path|_root|_config)\b
```

Then intersect that with assignment sites, `global` declarations, and usage sites. The existing `cache_related_code` scan had 237 matches, but the first 30 shown are mostly `ClusterCache` instance state in `reasons/cluster.py:41-74` and a local `memo` in `reasons/derive.py:114`; those are not module-level stale-state risks.

### 5. For each candidate, look for invalidation and clear/reset

The network cache tests define the safety contract to look for elsewhere:

- `test_external_modification_invalidates_cache` checks mtime change via `os.utime`.
- `test_write_loads_fresh` checks `_with_network(db, write=True)` returns a different network.
- `test_write_exception_does_not_poison_cache` checks failed writes do not enter `_network_cache`.
- `test_clear_cache_specific_path` and `test_clear_cache_all` check `clear_network_cache(db)` and `clear_network_cache()`.
- `test_what_if_retract_does_not_corrupt_cache` checks mutation is on a copy, not the cached original.

For every other module-level mutable candidate, ask:

- Is it keyed by path/root/config/domain/env?
- If yes, is there an mtime, hash, version, or explicit clear/reset?
- Is it mutated inside a `global` function?
- Does a failed operation leave it partially updated?
- Do tests call a setup fixture or `clear_*` function to reset it?

`_langfuse_handler`/`_langfuse_checked` and `_db` are the strongest next candidates because they are global mutable singletons. `_cost_tracker` is also global mutable state, but it is a tracker rather than a path-keyed cache; its risk is cross-test/domain accumulation and missing reset semantics, not file mtime staleness.

### What is missing from the observations

The observations are not sufficient for a complete audit:

- The definition and implementation of `_network_cache` and `_with_network` in `reasons/api.py` are not shown, only their behavior via `tests/test_network_cache.py`.
- The `module_level_private_assignments` scan has only 12 matches and likely misses typed assignments such as annotated module-level dicts.
- `mcp_server.py` only shows `global _db` lines, not the initialization/reset logic around lines 48 and 593.
- `cache_related_code` shows only the first 30 of 237 matches, so other module-level caches may exist outside the excerpt.
- No line-level context is shown for `reasons/llm.py` beyond the assignment/global lines, so it is not clear whether a reset function exists.

## Topics to Explore

- [file] `reasons/api.py` — Inspect `_network_cache`, `_with_network`, and `clear_network_cache` as the reference implementation for invalidation, write-path isolation, and clear/reset semantics.
- [file] `reasons/llm.py` — Audit `_langfuse_handler`, `_langfuse_checked`, `_cost_tracker`, and `global` at line 158 for lazy-init staleness and missing reset behavior.
- [file] `reasons/mcp_server.py` — Inspect `global _db` around lines 48 and 593 to see whether the DB singleton is keyed or invalidated when db path/config changes.
- [general] `module-cache-search-regex` — Expand the private-assignment regex to support annotations and cache-like names, then compare results against `global` declarations and tests.
- [file] `tests/test_network_cache.py` — Reuse the cache test contract for external modification, write freshness, exception poisoning, and clear/reset behavior when auditing other module caches.

## Beliefs

- `network-cache-is-keyed-by-db-path-and-mtime` — `tests/test_network_cache.py` shows `_network_cache[db]` stores an mtime and network, and external mtime changes cause a reload.
- `network-cache-write-mode-loads-fresh` — `test_write_loads_fresh` asserts `_with_network(db, write=True)` returns a different network than the read cache.
- `network-cache-clear-enables-isolation` — `clear_network_cache(db)` removes only that db entry, while `clear_network_cache()` empties the cache.
- `llm-global-langfuse-state-is-mutated` — `reasons/llm.py:158` declares `global _langfuse_handler, _langfuse_checked`.
- `mcp-server-uses-global-db-singleton` — `reasons/mcp_server.py:48` and `reasons/mcp_server.py:593` both declare `global _db`.
