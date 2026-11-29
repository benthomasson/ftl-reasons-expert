---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Why the module contains two stop word sets and how they diverge

In `reasons/api.py`, the module has two stop word sets because they serve two different filtering policies:

- `_STOP_WORDS` is a general search/query stop word set. It is defined as a `frozenset` at `reasons/api.py:3250` and is used to remove noisy tokens from search terms before building queries. Observed usages consistently lowercase the token before membership testing and require length `> 1`:
  - `reasons/ask.py:224-227` imports `_STOP_WORDS` and filters `search_source_chunks()` terms with `w.lower() not in _STOP_WORDS and len(w) > 1`.
  - `reasons/api.py:3015` and `reasons/api.py:3277` apply the same `t.lower() not in _STOP_WORDS and len(t) > 1` filter.
  - `reasons/pg.py:943-948` imports `_STOP_WORDS` and applies the same pattern in the PostgreSQL search path.
  - `reasons/ask.py` also has a fallback: if every token is filtered as a stop word, it retries with raw words of length `> 1` so search does not become empty.

- `_TOPIC_STOP_WORDS` is a topic-extraction/topic-word stop word set. It is defined as a normal mutable `set` at `reasons/api.py:3599`. Its observed usage differs from `_STOP_WORDS`:
  - It filters topic words with `len(word) > 2` and `word not in _TOPIC_STOP_WORDS` at `reasons/api.py:3625` and `reasons/api.py:3686`.
  - `reasons/pg.py:1324-1334` imports `_TOPIC_STOP_WORDS` from `reasons.api` and applies the same `len(word) > 2` check.
  - The observed membership checks do not call `.lower()` first, unlike `_STOP_WORDS` usage.

So the divergence is not just different word lists; it is different filtering contracts:

| Set | Role | Type | Min length | Case handling in observed usage | Consumers |
|---|---|---|---|---|---|
| `_STOP_WORDS` | General search/query token filtering | `frozenset` at `reasons/api.py:3250` | `len(...) > 1` | lowercased before lookup | `reasons/ask.py`, `reasons/api.py`, `reasons/pg.py` |
| `_TOPIC_STOP_WORDS` | Topic-word filtering | `set` at `reasons/api.py:3599` | `len(...) > 2` | raw `word` lookup | `reasons/api.py`, `reasons/pg.py` |

There is also a related definition in `reasons/build_wiki.py:13`, which defines its own `_TOPIC_STOP_WORDS`. The observations show `reasons/pg.py` imports `_TOPIC_STOP_WORDS` from `reasons.api`, while `build_wiki.py` has a local definition. That means there may be two copies of topic stop word policy in the codebase, but the observations do not show whether their contents are identical.

**What the observations do not show:** the actual members of `_STOP_WORDS` or either `_TOPIC_STOP_WORDS` definition, so the exact word-level overlap cannot be confirmed. The function names surrounding `reasons/api.py:3599-3686` are also not shown, so the precise topic-extraction algorithm is inferred from the call patterns and line context.

## Topics to Explore

- [file] `reasons/api.py` — Inspect the actual contents of `_STOP_WORDS` at line 3250 and `_TOPIC_STOP_WORDS` at line 3599 to see exact overlap and word-level divergence.
- [function] `reasons/ask.py:search_source_chunks` — Shows the search-oriented stop-word filter and fallback behavior when all query terms are filtered out.
- [file] `reasons/pg.py` — Demonstrates production PostgreSQL search and topic paths importing both stop word sets from `reasons.api`.
- [file] `reasons/build_wiki.py` — Contains a separate `_TOPIC_STOP_WORDS` definition at line 13, which may duplicate or diverge from the API-level topic stop words.
- [general] `stop-word-set-contents` — Compare the actual set members to determine whether `_TOPIC_STOP_WORDS` is a superset, subset, or independently maintained list.

## Beliefs

- `two-stop-word-sets-live-in-api` — `reasons/api.py` defines `_STOP_WORDS` at line 3250 and `_TOPIC_STOP_WORDS` at line 3599.
- `search-stop-words-filter-query-terms` — Search-term filtering uses `t.lower() not in _STOP_WORDS and len(t) > 1` in `reasons/api.py`, `reasons/ask.py`, and `reasons/pg.py`.
- `topic-stop-words-filter-topic-words` — Topic-word filtering uses `len(word) > 2 and word not in _TOPIC_STOP_WORDS` in `reasons/api.py:3625`, `reasons/api.py:3686`, and `reasons/pg.py:1334`.
- `pg-imports-both-stop-word-sets-from-api` — `reasons/pg.py` imports `_STOP_WORDS` at line 943 and `_TOPIC_STOP_WORDS` at line 1324 from `reasons.api`.
- `build-wiki-defines-local-topic-stop-words` — `reasons/build_wiki.py` defines a local `_TOPIC_STOP_WORDS` at line 13 rather than importing it in the observed matches.
