---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Explore `re.sub` replacement escaping, because `re.escape` only protects the pattern side.

## Explanation

The key distinction is that `re.sub` has **two independent escaping contexts**:

- The **pattern** argument is a regex. `re.escape(...)` is the correct tool for making literal text safe there.
- The **replacement** argument is a replacement template, not plain text. Backslashes inside it can mean group references such as `\1`, `\g<name>`, or escapes such as `\n`, `\\`, etc. `re.escape(...)` is **not** the right tool for the replacement side.

The codebase observation shows one dynamic replacement that matters:

```python
# reasons/build_wiki.py:356-357
pattern = r'(?<![a-z0-9\-])' + re.escape(nid) + r'(?![a-z0-9\-])'
content = re.sub(pattern, link, content)
```

At `reasons/build_wiki.py:356`, `re.escape(nid)` protects `nid` on the **pattern side**. If `nid` contains regex metacharacters such as `.`, `(`, `[`, etc., they are matched literally.

But at `reasons/build_wiki.py:357`, `link` is passed directly as the **replacement**. If `link` is intended to be literal text and it contains a backslash, then `re.sub` will interpret it as replacement-template syntax. Examples of possible problems:

- `link` contains `\1` → Python may treat it as a backreference or raise `invalid group reference`.
- `link` contains `\g<name>` → Python may try to resolve a named group.
- `link` contains a literal `\n` sequence → Python may convert it to a newline.
- `link` contains `\\` → Python may collapse it to a single backslash.
- Unknown escapes can also raise errors in modern Python versions.

A safe way to insert `link` literally is to use a callable replacement, which bypasses replacement-template parsing:

```python
content = re.sub(pattern, lambda _match: link, content)
```

Do **not** solve this with `re.sub(pattern, re.escape(link), content)`. `re.escape` is designed for regex patterns. Using it on the replacement can introduce unwanted backslashes before punctuation. For example, `re.escape("a-b")` produces `a\-b`, and the replacement parser can leave that backslash in the output.

The other observed `re.sub` calls are safer because their replacements are static and contain no replacement-template hazards:

- `reasons/ask.py:215`: `re.sub(r'\n{3,}', '\n\n', result)` uses a static replacement containing actual newline characters.
- `reasons/build_wiki.py:52`: `re.sub(r'[^a-z0-9]+', '-', label.lower()).strip('-')` uses the literal replacement `'-'`.

The `re.escape` use at `tests/test_derive_budget.py:56` is also on the pattern side of `re.search`, not on a replacement.

One important caveat: the observation `all_re_sub_with_re_escape` found **0 matches**, but that does not mean pattern escaping is absent. Its search regex is line-local:

```text
re\.sub\(.*re\.escape
```

It missed `reasons/build_wiki.py:356-357` because `re.escape` and `re.sub` are on separate lines. So the search is a false negative for this case.

What is missing from the observations is the code that constructs `link` before `reasons/build_wiki.py:357`. Without that, we cannot confirm whether `link` can currently contain backslashes or backreference-like text. The risk is real, but the exact exploitability depends on how `link` is built. There are also no observed tests containing `"escape"`, so replacement-escaping behavior appears untested.

## Topics to Explore

- [file] `reasons/build_wiki.py` — Contains the only dynamic `re.sub` replacement (`link`) and the split-line pattern construction at lines 356-357.
- [general] `replacement-template-escaping` — Explore how `re.sub` interprets `\1`, `\g<name>`, `\\`, and unknown escapes in replacement strings.
- [general] `reasons-build-wiki-link-generation` — Trace how `link` is constructed before `reasons/build_wiki.py:357` to determine whether it can contain backslashes or group-reference syntax.
- [general] `re-sub-literal-replacement-tests` — Add tests for replacements containing `\1`, `\g<name>`, Windows paths, and punctuation that `re.escape` would alter.
- [file] `tests/test_derive_budget.py` — Shows a safe use of `re.escape` on the search-pattern side at line 56, useful as a contrast.

## Beliefs

- `build-wiki-link-substitution-uses-dynamic-replacement` — `reasons/build_wiki.py:357` passes `link` directly as the `re.sub` replacement, while the pattern is built at line 356.
- `re-escape-uses-are-pattern-side-only` — Both `re.escape` call sites (`reasons/build_wiki.py:356` and `tests/test_derive_budget.py:56`) are used in regex pattern strings, not replacement arguments.
- `re-sub-with-re-escape-scan-cannot-detect-multiline-use` — The `all_re_sub_with_re_escape` search returns 0 because `reasons/build_wiki.py:356-357` splits `re.escape` and `re.sub` across lines.
- `no-escape-tests-observed` — The `escape_tests` search found 0 matches, so no tests containing `"escape"` were detected.
- `reasons-lib-modules-are-compatibility-shims` — `reasons_lib/export_markdown.py`, `reasons_lib/build_wiki.py`, and `reasons_lib/repair.py` are 3-line shims re-exporting from `reasons`.
