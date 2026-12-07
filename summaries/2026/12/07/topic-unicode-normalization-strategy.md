---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Decide whether topic grouping should preserve Unicode, transliterate, slugify, or use a stable hash fallback.

## Decision

**Preserve Unicode for topic grouping keys and displayed labels; use a Unicode-aware slug plus a stable SHA-256 fallback for filenames. Do not transliterate by default.**

In practice that means:

- **Grouping:** preserve the original topic label, normalized to NFC for comparison, so `café`, `日本語`, and other Unicode topics remain distinct semantic groups.
- **Filenames:** slugify for readability, but fall back to a deterministic hash suffix when the slug is empty, reserved, or colliding.
- **Avoid transliteration:** there is no transliteration dependency in `pyproject.toml`, and transliteration would still create collisions and lose meaning for many scripts.

## Why the current behavior is insufficient

`_page_name` in `reasons/build_wiki.py:48-51` is an ASCII-only slugifier:

```python
safe = re.sub(r'[^a-z0-9]+', '-', label.lower()).strip('-')
return safe or "other"
```

That means:

- `café` becomes `caf`
- `日本語` becomes `other`
- multiple Unicode-only labels all collapse toward `other`
- the unmatched-topic bucket is already `"Other"` from `_assign_topics` at `reasons/build_wiki.py:27`, which also lowers to `other` at `_page_name`

So the current code does not preserve Unicode, and its fallback is neither unique nor descriptive.

`_assign_topics` at `reasons/build_wiki.py:24-43` also uses exact string membership:

```python
topic_set = {t["topic"] for t in topics}
...
if word in topic_set:
```

If topic labels and node-ID segments use different Unicode normalization forms, exact matching can fail even when they look identical. That argues for preserving Unicode but normalizing consistently before grouping.

`build_wiki` at `reasons/build_wiki.py:260-269` handles filename collisions with sequential suffixes:

```python
while slug in used_slugs:
    slug = f"{slug}-2"
```

That is order-dependent on `groups` iteration order. Reordering groups can change which topic gets `other.md` versus `other-2.md`. A stable hash fallback would avoid that.

A stable hash is already consistent with the repo: `reasons/cluster.py:10` imports `sha256`, and cluster cache keys use truncated SHA-256 digests. So a fallback such as `topic-<sha256(label)[:8]>` introduces no new dependency.

## Recommended shape

1. Normalize topic labels with `unicodedata.normalize("NFC", label)` before using them as grouping keys.
2. Keep the original label for display and LLM prompts.
3. Change `_page_name` to be Unicode-aware where possible, or keep an ASCII-safe slug for filesystem portability.
4. When the slug is empty, reserved (`_RESERVED_SLUGS` includes `index`), or colliding, append a deterministic SHA-256-derived suffix from the original label.
5. Add tests for Unicode labels, composed/decomposed forms, empty slugs, `"Other"` collisions, and reordered groups.

## Gaps in the observations

The actual implementation of `api.topics` is not shown, so it is unclear whether topic extraction already lowercases or normalizes labels. There are also no observed tests for `_page_name` or `build_wiki` filename stability, and `tests/test_topics.py` contains no Unicode cases.

## Topics to Explore

- [function] `reasons/build_wiki.py:_page_name` — Current ASCII-only slug function; verify Unicode behavior and add hash fallback logic here.
- [function] `reasons/build_wiki.py:build_wiki` — Assigns filenames and handles duplicate slugs; replace order-dependent `-2` suffixes with deterministic hashes.
- [function] `reasons/mcp_server.py:topics` — Topic extraction entry point; confirm whether labels are lowercased or Unicode-normalized before grouping.
- [file] `tests/test_topics.py` — Extend with Unicode topic extraction, normalization, and collision tests.
- [general] `wiki-filename-stability` — Check NFC/NFD behavior, case-insensitive filesystems, URL encoding, and rerun stability.

## Beliefs

- `page-name-is-ascii-only-slug` — `_page_name` lowercases labels and replaces every character outside `[a-z0-9]`, so non-ASCII labels collapse or become `other`.
- `topic-assignment-uses-exact-topic-string-match` — `_assign_topics` tests `word in topic_set` against ID segments without Unicode normalization.
- `wiki-filename-collisions-are-order-dependent` — `build_wiki` appends `-2` suffixes to duplicate slugs based on `groups` iteration order rather than hashing the original label.
- `stable-hash-support-exists-in-repo` — `reasons/cluster.py` already imports `sha256` and uses truncated hex digests for cache keys.
- `topic-tests-lack-unicode-coverage` — `tests/test_topics.py` covers ASCII extraction, stop words, delimiters, limits, sorting, and CLI output, but has no Unicode topic cases.
