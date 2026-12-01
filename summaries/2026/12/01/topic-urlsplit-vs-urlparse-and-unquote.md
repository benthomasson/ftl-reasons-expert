---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Explore `urllib.parse.urlsplit`, `unquote`, and component-wise comparison instead of raw `str.endswith`.

# Exploring `urllib.parse.urlsplit`, `unquote`, and component-wise URL comparison

## What the code currently does

The only place in the codebase that compares a URL against a `source_path` is inside `pin_source_url` in `reasons/check_stale.py`:

```python
# reasons/check_stale.py:292
def pin_source_url(url: str, sha: str, source_path: str = "") -> str:
    ...
    if source_path and url.endswith(source_path):     # line 302
        ...
```

The function is invoked from the same module where `pin_urls` is enabled, and the result is assigned back onto the node:

```python
# reasons/check_stale.py:355-356
if pin_urls and node.source_url:
    node.source_url = pin_source_url(node.source_url, sha, node.source)
```

So `str.endswith(source_path)` is the gate that decides, "does this URL actually point at this source file?" — and if so, presumably a `?sha=<sha>` style pin is appended or produced.

**Key signal from the observations:** the search for `urlsplit|urlparse|unquote` returns **zero matches across the whole codebase**. This is a brand-new primitive. There are also no tests today exercising URL shapes (`tests/test_search_sources.py` is FTS/chunks search; `tests/test_source_type.py` is about the `source_type` metadata field). So any change here is greenfield with respect to parsing.

## Why raw `str.endswith` is the wrong primitive

Suffix matching on the entire URL string conflates **three different things** that the URL grammar keeps separate:

| Concern | Example failure |
|---|---|
| **Encoding** | `url = "https://x/repo/file%20name.py"`, `source_path = "repo/file name.py"` → `endswith` returns `False` even though it "is" the same path after unquoting. |
| **Query / fragment tails** | `url = "https://x/repo/file.py?ref=main#L10"` → does not end with `repo/file.py`, so `endswith` returns `False` even though the path matches. |
| **Segment boundaries** | `source_path = "file.py"` will match `"https://evil/copied/file.py"`, and also `"repo/myfile.py"` if you named it loosely. Suffix ≠ path-segment suffix. |
| **Host identity** | `"https://cdn.example.com/vendor/repo/file.py"` ends with `repo/file.py` — false positive if you intended the origin repo. |
| **Trailing / case** | `".../repo/file.py/"` or `".../Repo/File.py"` are missed, and case-folding is host- and server-dependent (you shouldn't blindly `.lower()`). |

## The recommended shape: component-wise comparison

The idiomatic fix is to decompose, normalize, then compare only the fields that matter:

```python
from urllib.parse import urlsplit, unquote

def _path_matches_source(url: str, source_path: str) -> bool:
    parsed = urlsplit(url)
    # 1. Normalize percent-encoding; URLs routinely escape spaces and unicode.
    decoded_path = unquote(parsed.path)
    # 2. Compare at segment boundaries, not as a raw suffix.
    url_parts    = [p for p in decoded_path.split("/") if p]
    source_parts = [p for p in source_path.replace("\\", "/").split("/") if p]
    if not source_parts or len(url_parts) < len(source_parts):
        return False
    return url_parts[-len(source_parts):] == source_parts
```

Why this beats `endswith`:

1. **`urlsplit` isolates the path** from `scheme`, `netloc`, `query`, and `fragment` — so `?ref=main#L10` no longer blocks a legitimate match, and `https://evil.com/…` cannot be confused with the origin URL unless you additionally assert on `netloc`.
2. **`unquote` normalizes `%xx` escapes** so `file%20name.py` and `file name.py` are recognized as the same segment.
3. **Segment-wise comparison** eliminates the `file.py` ⊂ `myfile.py` class of false positives while still allowing a relative `source_path` (e.g. `"repo/file.py"`) to match a longer URL path.
4. **Fragment / query are preserved** on the original `url` string, so whatever the function currently does after the match (appending the sha) can still operate on the un-altered input — you only use the parsed form for *deciding*.

A few design decisions to settle before writing the change:

- **Normalize `source_path` separately.** It may come from `Node.source` (see `reasons/__init__.py:40` for `source_url`; `Node.source` parallels it), and on Windows it can arrive with `\`. Convert slashes to `/` — URL paths are POSIX.
- **Should `scheme`/`netloc` be checked?** If the function is only ever invoked against URLs like GitHub `blob` URLs, you may want an optional `expected_netloc` so a copied mirror doesn't get a pin. If you skip it, say so in a comment.
- **Don't rebuild the URL with `urlunsplit` unless you must.** Reassembling wholesale will drop the `?ref=…` the user cared about; if you only need to add/merge a query parameter, `parse_qs` + `urlencode` against only the `query` field is safer than string concatenation.

## Where to test it

None of the existing tests cover this path:

- `tests/test_search_sources.py` builds a SQLite FTS DB and exercises `search_source_chunks` — unrelated.
- `tests/test_source_type.py` exercises the `source_type` metadata field end-to-end (add → show → list → export → import) but never touches `source_url` parsing.

So a new test file (or a new class in `tests/test_source_type.py` alongside the existing fixtures) should cover at least: percent-encoded segments, a trailing `?ref=…#L10`, a `../`-style relative `source_path`, a segment-boundary false positive (`myfile.py` should not match `file.py`), and a different host that happens to share the suffix.

## Topics to Explore

- [function] `reasons/check_stale.py:pin_source_url` — The function to refactor; confirms what happens *after* the match (sha appending) so you preserve the URL-preservation contract.
- [file] `reasons/pg.py` — `source_url` is a `TEXT` column on `rms_nodes` (line 29) and round-trips through `add_node`/`get` (lines 168–268); confirms you can't change the on-disk shape lightly.
- [function] `reasons/import_agent.py:…` — Lines 377–378 do a direct `node.source_url != claim["source_url"]` comparison; the same "treat URLs as structured, not strings" argument applies there.
- [file] `tests/test_source_type.py` — The closest existing end-to-end test for source metadata round-tripping; a natural home for URL-shape tests alongside the `db` fixture.
- [general] `url-normalization-contract` — Decide once whether `scheme`, `netloc`, trailing slash, and case are normalized for comparison, so every call site (check_stale, import_agent) shares one rule.

## Beliefs

- `pin-source-url-uses-raw-endswith` — `reasons/check_stale.py:302` decides whether a URL corresponds to `source_path` using `str.endswith`, with no prior URL decomposition.
- `codebase-has-no-url-parsing` — A search for `urlsplit|urlparse|unquote` returns zero matches, so any component-wise comparison introduces a new parsing dependency.
- `source-url-persists-as-text-column` — `source_url` is stored as `TEXT DEFAULT ''` on `rms_nodes` (`reasons/pg.py:29`) and round-trips through `add_node`/`get_node` (lines 168–268).
- `source-url-is-a-node-field` — `source_url` is a first-class `Node` attribute (`reasons/__init__.py:40`) threaded through `Network.add_node` (`reasons/network.py:77`) and subsequent storage/import layers.
- `pin-source-url-gated-by-pin-urls-flag` — `pin_source_url` is only invoked when `pin_urls` is truthy and the node already has a `source_url` (`reasons/check_stale.py:355-356`).
