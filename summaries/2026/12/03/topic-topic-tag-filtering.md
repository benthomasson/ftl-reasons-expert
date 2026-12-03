---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: How `tag={"topic": [...]}` dictionaries are consumed by `list_nodes` and `search`, as opposed to topic-frequency output.

## How `tag={"topic": [...]}` is consumed

The `tag` dictionary is a **node-tag filter**, not a request for topic-frequency statistics.

The shared matching logic is in `reasons/api.py` in `_filter_by_tags`, whose docstring gives the canonical shape:

```python
{"topic": ["networking"], "status": ["needs-review"], "tag": ["topic:networking"]}
```

See `reasons/api.py` around the `_filter_by_tags` docstring, including the example at line 75.

### 1. `list_nodes` and `search` accept the same `tag` filter shape

- `list_nodes` is defined at `reasons/api.py:3464`.
- `search` is defined at `reasons/api.py:3087`.
- The MCP wrapper `search` is at `reasons/mcp_server.py:58`, and it forwards `tag=tag or None` at `reasons/mcp_server.py:463`.

The tests exercise the public contract directly:

- `api.list_nodes(tag={"topic": ["networking"]}, ...)` — `tests/test_api.py:2264`
- `api.list_nodes(tag={"topic": ["networking", "auth"]}, ...)` — `tests/test_api.py:2275`
- `api.list_nodes(tag={"topic": ["networking"], "status": ["verified"]}, ...)` — `tests/test_api.py:2286`
- `api.search("timeout", tag={"topic": ["networking"]}, ...)` — `tests/test_api.py:2308`

So both APIs consume the same dictionary shape.

### 2. `_filter_by_tags` loads tags from the `node_tags` table

`_filter_by_tags(node_ids, tag_filters, db_path)` calls `_get_node_tags(db_path, node_ids)`.

`_get_node_tags` queries SQLite:

```sql
SELECT node_id, tag FROM node_tags WHERE node_id IN (...)
```

and returns:

```python
{node_id: [tag, ...]}
```

So `tag={"topic": ["networking"]}` is evaluated against stored tags, not against node text, node IDs, or topic word counts.

### 3. Matching semantics

For each candidate node, `_filter_by_tags` does this:

- If the filter key is exactly `"tag"`:
  - The value list is treated as full tag names.
  - Example: `{"tag": ["origin:code-review"]}` checks whether the node has the exact tag `origin:code-review`.
  - Test: `tests/test_api.py:2294`.

- For every other filter key:
  - Each value is auto-prefixed as `"{key}:{value}"`.
  - So `{"topic": ["networking"]}` becomes `["topic:networking"]`.
  - `{"status": ["verified"]}` becomes `["status:verified"]`.
  - `{"origin": ["code-review"]}` becomes `["origin:code-review"]`.
  - The node matches that group if its tag list contains the exact prefixed tag string.

- Multiple values inside one key are ORed:
  - `{"topic": ["networking", "auth"]}` means `topic:networking` OR `topic:auth`.

- Multiple filter keys are ANDed:
  - `{"topic": ["networking"], "status": ["verified"]}` means the node must have `topic:networking` AND `status:verified`.

The docstring says “contains match,” but the shown implementation checks membership in the node’s tag list:

```python
if not any(p in node_tags for p in prefixed):
    match = False
```

Because `node_tags` is a list, this is an exact membership check for the full prefixed tag string, not a substring search.

### 4. Contrast with topic-frequency output

Topic-frequency output is a different API: `api.topics`.

- `topics` returns a shape documented at `reasons/api.py:3617`:

```python
{"topics": [{"topic": str, "count": int}, ...], "total_nodes": int}
```

- The implementation builds that from `word_counts`, e.g. `reasons/api.py:3629`:

```python
"topics": [{"topic": t, "count": word_counts[t]} for t in ranked]
```

- The tests in `tests/test_topics.py` show that this is derived from words in node IDs:
  - extracts words from IDs — `tests/test_topics.py:44`
  - filters stop words and short words
  - splits on delimiters
  - sorts by frequency — `tests/test_topics.py:93`
  - supports a limit
  - reports `total_nodes`

- The CLI prints frequency rows at `reasons/cli.py:2463`:

```python
print(f"  {item['topic']} ({item['count']})")
```

So “topic” in `api.topics` means a word-derived frequency bucket. “topic” in `tag={"topic": [...]}` means a tag namespace/prefix: `topic:<value>`.

### 5. What is missing from the observations

The observations show the shared helper and the tests, but they do **not** show the bodies of:

- `reasons/api.py:3464` — `list_nodes`
- `reasons/api.py:3087` — `search`

So the exact internal order is not visible: whether `list_nodes` filters all node IDs through `_filter_by_tags`, whether `search` applies text matching before or after tag filtering, and whether either path pre-filters in SQL. The helper and tests make the intended semantics clear, but the exact call site should be confirmed by inspecting those function bodies.

## Topics to Explore

- [function] `reasons/api.py:_filter_by_tags` — Core tag-matching helper; confirm exact membership, auto-prefixing, and AND/OR behavior.
- [function] `reasons/api.py:list_nodes` — Inspect the body at line 3464 to see where `_filter_by_tags` is invoked and how tag filters combine with other filters.
- [function] `reasons/api.py:search` — Inspect the body at line 3087 to see whether text search and tag filtering happen in SQL or in memory, and in what order.
- [function] `reasons/cli.py:_parse_tag_filters` — Shows how CLI arguments become `{"topic": [...]}` dictionaries; called at `reasons/cli.py:1336` and `reasons/cli.py:2090`.
- [file] `tests/test_api.py` — Lines 2264–2345 are an executable specification for `tag={...}` behavior on `list_nodes` and `search`.

## Beliefs

- `tag-filters-use-node-tags-table` — `_filter_by_tags` loads tags from the `node_tags` table via `_get_node_tags`, not from node text or topic-frequency counts.
- `topic-prefix-filters-require-prefixed-tag` — For non-`tag` filter keys, `_filter_by_tags` maps value `v` to `"{key}:{v}"` and requires exact membership in the node’s tag list.
- `tag-filter-groups-are-anded` — Within `_filter_by_tags`, every filter key group must match, while values inside one group are ORed.
- `topics-api-produces-frequency-output` — `api.topics` returns `topics` entries with `topic` and `count` plus `total_nodes` (`reasons/api.py:3617`, `reasons/api.py:3629`), separate from tag filtering.
- `list-nodes-and-search-share-tag-filter-contract` — Tests call both `api.list_nodes` and `api.search` with `tag={"topic": [...]}` and expect tag-based narrowing (`tests/test_api.py:2264`–`2308`).
