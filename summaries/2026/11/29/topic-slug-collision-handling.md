---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Explore how `used_slugs` resolves duplicate slugs and why `_page_name` itself does not guarantee uniqueness.

The actual implementation is in `reasons/build_wiki.py`; `reasons_lib/build_wiki.py` is just a re-export shim.

`_page_name` is defined at `reasons/build_wiki.py:47`. The tests at `tests/test_build_wiki.py:75-84` show it normalizes labels:

- `"caching"` -> `"caching"`
- `"My Topic!"` -> `"my-topic"`
- `"hello world"` -> `"hello-world"`
- `"!!!"` -> `"other"`

That is a many-to-one transformation. Different labels can normalize to the same slug, e.g. `"My Topic"` and `"My-Topic!"` both become `"my-topic"`, and any label with no usable characters becomes `"other"`. `_page_name` has no memory of previous labels and no filesystem awareness, so by itself it cannot guarantee unique page filenames.

Uniqueness is enforced by `used_slugs` in `build_wiki`:

- `reasons/build_wiki.py:260` initializes `used_slugs: dict[str, str] = {}`
- `reasons/build_wiki.py:263` computes a candidate slug with `slug = _page_name(label)`
- `reasons/build_wiki.py:266` checks `while slug in used_slugs:`
- `reasons/build_wiki.py:268` records the accepted slug with `used_slugs[slug] = label`

So `used_slugs` acts as a per-build reservation registry. If `_page_name(label)` produces a slug already assigned, the `while` loop mutates the candidate until it is unused, then records it. The test `tests/test_build_wiki.py:TestBuildWiki.test_duplicate_slug_collision` confirms this behavior: labels `"My Topic"` and `"My-Topic!"` normalize to the same slug, but the build still produces `2` pages and two distinct non-`index.md` files.

The exact collision suffix algorithm is not visible in the observations because the loop body at `reasons/build_wiki.py:267` is missing. The tests also show special handling for the reserved `index.md` filename: `tests/test_build_wiki.py:TestBuildWiki.test_index_slug_collision` expects a topic label `"index"` to produce `index-topic.md` while `index.md` remains the wiki index. The exact code for that reservation is also outside the provided snippets.

## Topics to Explore

- [file] `reasons/build_wiki.py` — Inspect the full `build_wiki` implementation around lines 260-268, especially the missing collision-suffix logic at line 267.
- [function] `reasons/build_wiki.py:_page_name` — Review the exact normalization rules, including punctuation, empty fallback, and case handling.
- [function] `reasons/build_wiki.py:build_wiki` — Understand how group labels become page slugs, how `used_slugs` is consumed, and how `node_to_page` is built.
- [file] `tests/test_build_wiki.py` — Review `test_duplicate_slug_collision` and `test_index_slug_collision` for the expected slug-collision contract.
- [general] `slug-collision-suffix-policy` — Determine the exact suffix pattern used for duplicate slugs and whether it is deterministic/stable across builds.

## Beliefs

- `_page_name-is-many-to-one` — `_page_name` maps multiple distinct labels to the same normalized slug, so it cannot guarantee page-name uniqueness by itself.
- `used_slugs-tracks-assigned-page-slugs` — `used_slugs` is a per-build dict initialized at `reasons/build_wiki.py:260` and records each accepted slug via `used_slugs[slug] = label` at line 268.
- `used_slugs-enables-duplicate-slug-resolution` — The `while slug in used_slugs` loop at `reasons/build_wiki.py:266` mutates a candidate slug until it is not already registered.
- `duplicate-slug-collision-produces-distinct-pages` — `tests/test_build_wiki.py:TestBuildWiki.test_duplicate_slug_collision` expects two labels that normalize to the same slug to produce two distinct non-index wiki files.
- `index-page-name-is-reserved` — `tests/test_build_wiki.py:TestBuildWiki.test_index_slug_collision` expects a topic label `index` to produce `index-topic.md` while `index.md` remains the wiki index.
