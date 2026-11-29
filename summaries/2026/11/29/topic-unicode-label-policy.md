---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Understand how non-ASCII labels collapse to `other` and whether that is acceptable for topic grouping.

## Explanation

Based on the observations, there are two separate things being conflated:

1. **A confirmed `"other"` fallback exists for wiki page names**
   - `reasons/build_wiki.py:50` returns `safe or "other"`. In other words, if the sanitized page-name value is empty/falsy, the fallback is `"other"`.
   - `tests/test_build_wiki.py:84` asserts `_page_name("!!!") == "other"`, confirming punctuation-only page names collapse to `"other"`.
   - This is a **wiki page-name fallback**, not evidence of topic grouping behavior.

2. **A separate `"other"` assignment exists in `reasons/api.py:3790`**
   - The observation shows `changed.append((nid, "other"))`, but the surrounding context is not included. It cannot be reliably tied to label normalization or topic grouping from the available information.

### Does non-ASCII collapse to `"other"`?

The observations do **not** prove that non-ASCII labels collapse to `"other"`.

- The search for non-ASCII handling found only:
  - FTS tokenizer configuration using `unicode61` in `reasons/storage.py:71` and `reasons/storage.py:226`.
  - `UnicodeDecodeError` handling in `reasons/verify.py:66`, `reasons/api.py:4733`, and `reasons/api.py:4842`.
- There is no observed `isascii()`, ASCII-encoding, or explicit non-ASCII label-normalization logic.
- The only confirmed test is `_page_name("!!!") == "other"` in `tests/test_build_wiki.py:84`, which is punctuation-only, not non-ASCII.

So the statement “non-ASCII labels collapse to `other`” is plausible only if `_page_name` internally strips non-ASCII characters and the remaining `safe` value is empty. That implementation is not shown in the observations.

### Does that matter for topic grouping?

Probably not directly, because the observed topic tests indicate topic extraction is based on **node IDs**, not labels.

`tests/test_topics.py` shows:

- `TestTopicsApi.test_extracts_words_from_ids` adds IDs like `belief-about-caching` and expects topics such as `caching`, `belief`, and `about`.
- `TestTopicsApi.test_splits_on_delimiters` verifies `module.class:method_name` becomes `module`, `class`, `method`, `name`.
- `TestTopicsApi.test_filters_stop_words` verifies words like `the` and `use` are filtered.
- `TestTopicsApi.test_filters_short_words` verifies short tokens like `ab` and `cd` are filtered.

None of these tests show labels being used for topic grouping. So if non-ASCII text appears only in labels, it likely does not affect `api.topics`. Non-ASCII **IDs**, however, are not covered by the observed tests, and their behavior is unknown.

Also note that `reasons/api.py:3259` includes `"other"` in a stop-word list. If `api.topics` uses that list, then a literal `"other"` topic would be filtered out rather than grouped. The observations do not show the `topics` implementation, so this should be confirmed.

### Is the collapse acceptable?

- For **wiki page names**, collapsing empty or unsupported names to a single `"other"` fallback is tolerable only if it is rare. It is still lossy: distinct labels all share the same page/section, which can create collisions.
- For **topic grouping**, collapsing non-ASCII topics to `"other"` would be unacceptable if it actually happened: unrelated topics would merge, frequency counts would be misleading, and the collapsed `"other"` might even be filtered as a stop word.
- A better approach for topic grouping would be to preserve Unicode, normalize with something like NFKC/casefolding, transliterate with a fallback, or generate deterministic Unicode-safe slugs with collision disambiguation.

**Bottom line:** the confirmed `"other"` collapse is in `reasons/build_wiki.py:50` for page names, not proven for topic grouping. Topic grouping appears ID-based in `tests/test_topics.py`, so non-ASCII labels likely do not affect it. Non-ASCII IDs and the actual `api.topics` implementation need to be inspected before making a final judgment.

## Topics to Explore

- [file] `reasons/build_wiki.py` — Inspect `_page_name` and confirm exactly which characters cause `safe` to become empty and fall back to `"other"`.
- [function] `reasons/api.py:topics` — Verify whether topic extraction uses node IDs, labels, or both, and whether `"other"` is filtered by the stop-word list.
- [file] `tests/test_topics.py` — Check coverage gaps for non-ASCII IDs, non-ASCII labels, emoji, punctuation-only IDs, and stop-word interactions.
- [general] `unicode-normalization-strategy` — Decide whether topic grouping should preserve Unicode, transliterate, slugify, or use a stable hash fallback.
- [file] `reasons/storage.py` — Understand the FTS `unicode61` tokenizer configuration and whether search behavior differs from topic grouping behavior.

## Beliefs

- `wiki-page-name-fallback-maps-empty-safe-names-to-other` — `reasons/build_wiki.py:50` returns `"other"` when the sanitized `safe` value is falsy.
- `punctuation-only-wiki-page-name-maps-to-other` — `tests/test_build_wiki.py:84` asserts `_page_name("!!!") == "other"`.
- `topic-tests-cover-id-tokenization-not-label-tokenization` — `tests/test_topics.py` validates topic extraction from node IDs and delimiters, with no observed label-based topic tests.
- `other-is-listed-as-a-stop-word` — `reasons/api.py:3259` includes `"other"` in a stop-word list, which may filter it from topic output if that list is used by `api.topics`.
- `non-ascii-label-sanitization-is-not-observed` — The observed code has no `isascii` or ASCII-encode label sanitizer; only FTS `unicode61` and `UnicodeDecodeError` handling appear.
