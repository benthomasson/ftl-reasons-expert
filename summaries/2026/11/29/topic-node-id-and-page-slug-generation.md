---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Investigate whether node IDs can collide with page slugs or contain characters unsafe for regex replacement.

# Node ID ↔ page slug collisions and regex safety

## Short answer

- **Filename collisions between node IDs and page slugs are not possible in the observed code path**, because page filenames are derived *only* from group/topic labels via `_page_name()` (`reasons/build_wiki.py:49`) and the `used_slugs` bookkeeping (`reasons/build_wiki.py:260-269`). Node IDs are never used as filenames — only as markdown anchors/fragments.
- **A real regex-replacement hazard does exist in `_linkify`** (`reasons/build_wiki.py:233-243`): the node ID is escaped for the *pattern* (`re.escape(nid)` at line 238) but inserted **raw** into the *replacement* string (line 239), so any backslash-derived escape in a node ID (`\1`, `\g<...>`, `\b`, …) is interpreted by `re.sub` instead of being literal.
- Secondary issues: the boundary class `[a-z0-9\-]` does not treat `.`, `_`, or `:` as word separators, even though `_assign_topics` splits IDs on `[-._:]` (`reasons/build_wiki.py:34`), and `derive.py:595` already does `node_id.lower().replace(":", "-")`. IDs containing those characters can produce incorrect partial-match linking.

## Where each namespace is produced

### Page slugs (filename space)

`_page_name(label)` at `reasons/build_wiki.py:49`:

```python
safe = re.sub(r'[^a-z0-9]+', '-', label.lower()).strip('-')
```

The pattern is a constant, so no user data ever enters the regex here. The result becomes a filename only through `build_wiki`:

```python
# reasons/build_wiki.py:263-269
slug = _page_name(label)
if slug in _RESERVED_SLUGS:          # {"index"} — line 245
    slug = f"{slug}-topic"
while slug in used_slugs:
    slug = f"{slug}-2"
used_slugs[slug] = label
label_to_file[label] = slug + ".md"
```

- `_RESERVED_SLUGS = {"index"}` (`reasons/build_wiki.py:245`) guards only the reserved `index.md`.
- `used_slugs` ensures two labels that sanitize to the same slug get distinct files (`-2`, `-2-2`, …) — verified by `test_index_slug_collision` and `test_duplicate_slug_collision` (`tests/test_build_wiki.py:298, 311`).
- Crucially, **only `label` feeds this path**; `nids` are grouped afterward into `node_to_page = {nid: page_file}` (around line 272-276). So a node ID cannot "become" a directory entry.

### Node IDs (anchor/link space)

Node IDs are consumed for anchors and link text:

- `_format_node` (`reasons/build_wiki.py:53`) builds `### {node_id}` and `[{nid}]({page}#{nid})` directly with f-strings.
- `_linkify` (`reasons/build_wiki.py:233`) searches page text for each node ID and wraps it in `[{nid}]({target}#{nid})`.

Because outward links are always `page_file#node_id`, a node ID like `index` or `caching` can never overwrite `index.md` or `caching.md`. The only "collision" you can get is semantic: `_linkify` runs on the whole page text *including the `# {label}` heading*, so if a page title equals a node ID defined on a *different* page, it will be linkified inside the heading. Same-page matches are skipped by `if not target or target == current_page: continue` (line 237), so a node ID does not linkify its own page title.

## The regex-replacement problem in `_linkify`

```python
# reasons/build_wiki.py:238-239
pattern = r'(?<![a-z0-9\-])' + re.escape(nid) + r'(?![a-z0-9\-])'
content = re.sub(pattern, link, content)
```

with

```python
link = "[" + nid + "](" + target + "#" + nid + ")"
```

Two distinct concerns:

1. **Pattern side is safe.** `re.escape(nid)` handles `.`, `+`, `(`, `\`, etc., so a node ID like `a.b` or `a+b` will not corrupt the pattern.
2. **Replacement side is not safe.** In `re.sub`, the replacement string has its own mini-language (`\1`, `\g<name>`, `\\`, and — in Python 3.7+ — errors on unknown ASCII-letter escapes such as `\b`). Because `link` is built from the *raw* `nid`, a node ID containing a backslash can cause:
   - `re.error: bad escape \b ...` / `invalid group reference` (crash of `build_wiki`), or
   - silent corruption if the escape happens to be valid.

   This is exactly the "unsafe characters for regex replacement" the investigation targets. A defensive equivalent would be `content = content[:m.start()] + link + content[m.end():]`, or `re.sub(pattern, lambda m: link, content)`.

3. **Boundary class mismatch.** The lookbehind/lookahead use `[a-z0-9\-]`, but `_assign_topics` (`reasons/build_wiki.py:34`) splits IDs on `[-._:]` and `derive.py:595` normalizes `:` to `-`, implying IDs may legitimately contain `.`, `_`, `:`. Those characters are *not* in the boundary class, so e.g. node ID `bar` would incorrectly match inside `foo.bar` in prose. This is a correctness bug rather than a regex crash.

## What the observations don't establish

- **Node ID validation.** `find_node_id_usage` shows 974 matches but only the first 30 (all in `check_stale.py`) are returned. We cannot confirm whether `Network.add_node` / `api.add_node` rejects backslashes, spaces, `]`, `(`, `#`, or backticks in IDs. Without that, the `re.sub` replacement hazard is a *potential* crash rather than a proven one.
- **Whether IDs can contain `]`, `(`, `)`, `#`, or spaces**, which would also break the f-string-built markdown links in `_format_node` and `_linkify` (not regex, but markdown injection).
- **Ordering effects** of the `while slug in used_slugs` loop when a *natural* label sanitizes to `foo-2` and another label is bumped to `foo-2` earlier — produces unique files, but naming becomes order-dependent.

## Topics to Explore

- [function] `reasons/network.py:Network.add_node` — Check whether node IDs are validated/sanitized; this decides whether the `re.sub` replacement hazard is reachable.
- [function] `reasons/build_wiki.py:_linkify` — Confirm the escape-vs-replacement asymmetry and evaluate switching to a callable/lambda replacement.
- [file] `reasons/api.py` — Locate `add_node`/`api.build_wiki` plumbing to see how caller-supplied IDs reach `_linkify`.
- [general] `node-id-charset` — Enumerate the actual character set permitted in IDs (split on `[-._:]` in `_assign_topics`, `:` replacement in `derive.py:595`) to validate the boundary-class fix.
- [diff] `linkify-boundary-and-replacement-hardening` — Proposed patch scope: escape replacement (or use callable), widen boundary class to `[-._:a-z0-9]`, and add a test with a backslash-containing ID.

## Beliefs

- `page-filenames-derived-from-labels-not-node-ids` — Page files are named solely from `_page_name(label)` + `used_slugs` bookkeeping (`reasons/build_wiki.py:263-269`); node IDs never appear as filenames.
- `linkify-escapes-pattern-but-not-replacement` — `_linkify` applies `re.escape(nid)` to the regex pattern (`reasons/build_wiki.py:238`) but passes the raw ID-containing `link` as the `re.sub` replacement (`reasons/build_wiki.py:239`).
- `linkify-boundary-excludes-dot-underscore-colon` — The lookbehind/lookahead `[a-z0-9\-]` omits `.`, `_`, `:`, although `_assign_topics` splits IDs on `[-._:]` (`reasons/build_wiki.py:34`).
- `reserved-slug-set-contains-only-index` — `_RESERVED_SLUGS` is `{"index"}` (`reasons/build_wiki.py:245`) and is consulted only for label-derived page slugs, never for node IDs.
- `slug-collision-handling-appends-dash-2` — Duplicate sanitized labels are disambiguated by repeatedly appending `-2` via `while slug in used_slugs` (`reasons/build_wiki.py:266-267`).
