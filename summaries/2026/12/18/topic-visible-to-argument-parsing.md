---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Determine whether `TAG,TAG` is parsed in the CLI, API layer, or `pg.py`, and whether malformed tags are validated.

## Where `TAG,TAG` is handled

Based on the supplied observations, there is **no evidence that `TAG,TAG` is parsed as a comma-separated access-tag input in the CLI, API layer, or `pg.py`**.

- **API layer:** `reasons/api.py:288` declares `access_tags: list[str] | None = None`. `api.add_node` stores tags in metadata after `sorted(set(access_tags))` at `reasons/api.py:377-378`. That deduplicates and sorts a list; it does **not** split a comma-delimited string. The comma splits visible in `reasons/api.py` are for `sl`, `cp`, and `unless` at lines `320`, `323`, `330`, `437`, and `440`, not for access tags.
- **CLI:** the supplied `search_tags_in_cli` reports `total_count: 0` for pattern `tag`. So the observed data does not show any CLI tag parsing or validation. The CLI entry point/argument parser is missing from the observations.
- **`pg.py`:** the supplied `search_tags_in_pg` also reports `total_count: 0`. No tag-specific parsing or validation is observed in the persistence layer.
- **MCP server:** `reasons/mcp_server.py:338`, `372`, `412`, and `441` pass `tags=tags, db_path=_get_db(),` onward, but the observations do not show any comma split or validation there. It looks like forwarding, not parsing.
- **Network/API behavior:** `reasons/network.py:204-231` handles access-tag inheritance and propagation, and `reasons/api.py:39-42` checks visibility. These are access-control behaviors, not input parsing/validation.

## Malformed-tag validation

No malformed-tag validation appears in the observed code. The only normalization shown is:

```python
if access_tags:
    metadata["access_tags"] = sorted(set(access_tags))
```

at `reasons/api.py:377-378`.

That only deduplicates and sorts. It does **not** validate:

- whether `access_tags` is actually a list,
- whether tags contain commas or whitespace,
- whether tags are empty strings,
- whether a caller passed `"TAG,TAG"` as a raw string.

If a raw string `"TAG,TAG"` were passed to `access_tags`, the observed code would treat it as an iterable of characters and `sorted(set(...))` would produce character-level entries. If `["TAG,TAG"]` were passed, it would be stored as a single tag containing a comma. Neither case is rejected or normalized into `["TAG", "TAG"]`.

The search for `validate.*tag`, `malformed.*tag`, and `invalid.*tag` found no access-tag-specific validator. The observed tag-related functions are inheritance/filtering helpers such as `_inherit_access_tags`, `_propagate_access_tags`, `trace_access_tags`, `_get_node_tags`, and `_filter_by_tags`.

**Caveat:** the observations are somewhat inconsistent: `search_tags_in_api` reports zero matches for `tag`, while `search_access_tag_handling` clearly shows API matches. To definitively rule out CLI or `pg.py` parsing, we would need the actual CLI parser code and the contents of `reasons/pg.py`.

## Topics to Explore

- [file] `reasons/api.py` — Confirms `add_node` expects `access_tags` as a list and normalizes via `sorted(set(...))`.
- [file] `reasons/mcp_server.py` — Shows whether MCP `tags` is a list, string, or split before reaching the API.
- [file] `reasons/pg.py` — Check persistence/serialization for metadata and any hidden tag handling.
- [general] `cli-argument-parsing` — Locate the CLI entry point to see whether `--tags TAG,TAG` is split or validated.
- [function] `reasons/api.py:_filter_by_tags` — Distinguishes access filtering from tag input parsing/validation.

## Beliefs

- `access-tags-are-normalized-in-api-add-node` — `api.add_node` stores access tags as `sorted(set(access_tags))` in metadata at `reasons/api.py:377-378`.
- `access-tags-expect-a-list-not-a-comma-delimited-string` — The API signature is `access_tags: list[str] | None`, and observed comma splits are only for `sl`, `cp`, and `unless`.
- `access-tag-validation-is-absent` — No observed function validates malformed access tags; only dedupe/sort, inheritance, propagation, and filtering are present.
- `network-inherits-and-propagates-access-tags` — `Network._inherit_access_tags` and `_propagate_access_tags` merge parent tags into derived nodes at `reasons/network.py:204-231`.
- `pg-tag-handling-not-observed` — The provided `pg.py` search reports no tag matches, so no persistence-layer tag parsing is visible in the observations.
