---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Explore how regex boundaries interact with Markdown links, URLs, code blocks, and mixed-case IDs.

## Regex boundaries and Markdown/URL/code/ID handling

The observations do **not** show a production regex using `\b` to guard Markdown links, URLs, code blocks, or mixed-case IDs. The `word_boundary_regex_usage` bucket is noisy: it reports `total_count: 39174`, but its sample matches are ordinary lines such as `reasons/__init__.py:3` (`from dataclasses import dataclass, field`) that do not contain `\b`. So the actual `\b` usage cannot be confirmed from that bucket.

What the observations *do* show is that `reasons/build_wiki.py` handles links and IDs with explicit string construction and regexes other than `\b`:

- Link construction uses f-strings like `f"[{canonical_id}]({page}#{canonical_id})"` at `reasons/build_wiki.py:66`, `:76`, `:99`, `:131`, `:141`, and `:152`.
- `_linkify` is documented at `reasons/build_wiki.py:228` as replacing cross-page belief IDs with Markdown links.
- `_linkify` checks for an existing link with exact string matching: `if "[" + nid + "](" in content:` at `reasons/build_wiki.py:235`.
- It builds the replacement with exact casing: `link = "[" + nid + "](" + target + "#" + nid + ")"` at `reasons/build_wiki.py:237`.
- `_page_name` lowercases labels before sanitizing filenames in `reasons/build_wiki.py:48`.
- `_assign_topics` splits IDs on punctuation with `re.split(r'[-._:]', nid)` and compares words against a topic set case-sensitively.
- URL matching in `reasons/check_stale.py:298` uses `re.match(r'(https://github\.com/[^/]+/[^/]+/blob/).+', url)`, not `\b`.
- Code fences are handled as literal backtick strings in `reasons/export_card.py:127`, `:130`, `:134`, `:138`; `reasons/propose_update.py:64`, `:76`; `reasons/repair_premises.py:28`, `:37`, `:74`, `:76`; `reasons/review.py:36`, `:50`; and `reasons/verify.py:31`, `:39`, `:84`, `:86`.

### How `\b` would interact

`\b` matches between a word character (`[A-Za-z0-9_]`) and a non-word character. This matters because Markdown syntax and URLs are full of non-word characters.

**Markdown links:** In `[belief-id](page.md#belief-id)`, the characters `[`, `]`, `(`, `#`, `)`, `.`, and `-` are non-word characters. So a pattern like `\bbelief-id\b` can match the display text and also the fragment after `#`. A shorter pattern like `\bbelief\b` would match the prefix of `belief-id` because `f` and `-` form a word boundary. That is dangerous if the codebase treats `belief-id` as one ID. `_linkify` avoids regex-boundary issues by checking and replacing the exact string `"[" + nid + "]("`, but that exact check is case-sensitive and does not itself parse Markdown.

**URLs:** URL punctuation (`/`, `.`, `:`, `#`, `?`, `&`) creates many `\b` boundaries. For example, `\bgithub\b` matches inside `https://github.com` because `/` and `.` are non-word characters. `\bhttps\b` matches before `:`. `\b` is therefore not a reliable URL delimiter. The URL regex at `reasons/check_stale.py:298` uses explicit prefixes and `[^/]+` segments instead of `\b`.

**Code blocks:** Backticks are non-word characters, so `\bjson\b` matches inside ` ```json `. A regex with `\b` does not know it is inside a fenced block or inline code span. The observed code handles fences with literal strings such as `"```json"` and `"```"` in `reasons/propose_update.py:64`, `:76` and similar files. Tests also explicitly strip backticks, e.g. `tests/test_derive.py:269` (`test_parse_proposals_strips_backticks`) and `tests/test_propose_update.py:145`–`:157`. If a boundary-based replacement is added, it must strip or skip fenced blocks first; `\b` alone will not protect code.

**Mixed-case IDs:** `\b` is case-sensitive by default. `\bFoo\b` will not match `foo` unless `(?i)` or `re.IGNORECASE` is used. The observed `_linkify` uses exact `nid` strings, and `_assign_topics` uses case-sensitive set membership. `_page_name` lowercases labels for filenames. That means mixed-case IDs can be matched case-insensitively for comparison but must preserve original casing for Markdown anchors and display text. A case-insensitive boundary regex could link or replace the wrong casing, especially when `_linkify`’s exact existing-link check does not recognize a differently cased link.

### Missing information

To fully answer this, we would need the actual regexes that use `\b` in Markdown/URL/code/ID code paths. The observations only show that such usage is claimed by the search bucket, not where it occurs. The full `_linkify` body beyond `reasons/build_wiki.py:235`–`:237` and any tests for `_linkify` would also help confirm whether boundary matching is already used indirectly.

## Topics to Explore

- [file] `reasons/build_wiki.py` — Inspect `_linkify`, `_format_node`, and `_page_name` to see how Markdown links, anchors, and mixed-case labels are constructed.
- [function] `reasons/build_wiki.py:_linkify` — Determine whether exact-string link detection handles mixed-case IDs, URL fragments, and already-linkified text.
- [file] `reasons/check_stale.py` — Review the URL regex at line 298 and `pin_source_url` for delimiter handling in GitHub URLs.
- [general] `code-block-stripping` — Compare literal backtick handling in `propose_update`, `repair_premises`, `review`, and `verify` with any regex-based text replacement.
- [file] `tests/test_build_wiki.py` — Look for `_linkify` tests and cross-reference expectations around Markdown link generation and case preservation.

## Beliefs

- `build-wiki-constructs-markdown-links-with-exact-id-strings` — `reasons/build_wiki.py` builds links as `f"[{id}]({page}#{id})"` and checks existing links with `"[" + nid + "]("`, not with `\b` regexes.
- `build-wiki-linkify-is-case-sensitive` — `_linkify` uses the original `nid` string for both the existing-link check and the replacement link, so mixed-case IDs require exact casing.
- `build-wiki-assign-topics-splits-ids-on-punctuation` — `_assign_topics` uses `re.split(r'[-._:]', nid)` and case-sensitive topic membership rather than word-boundary matching.
- `check-stale-url-matching-uses-explicit-github-prefix-regex` — `reasons/check_stale.py:298` matches GitHub blob URLs with a prefix regex and path segments, not with `\b`.
- `code-block-handling-uses-literal-backtick-fences` — Code fences are emitted and handled as literal `"```json"` / `"```"` strings across multiple modules, and tests strip backticks explicitly.
