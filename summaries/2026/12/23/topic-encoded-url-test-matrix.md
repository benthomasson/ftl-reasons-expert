---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Add or inspect tests for `%2F`, `%20`, `%23`, `?plain=1`, `#L10`, and trailing slashes against both Hugging Face and GitHub URL parsers.

# Testing URL Edge Cases Against the HF and GitHub Parsers

## The task in one paragraph

The codebase has **two hand-rolled URL parsers**, and you want tests pinning their behavior for six hostile inputs: `%2F` (encoded slash), `%20` (encoded space), `%23` (encoded `#`), `?plain=1` (GitHub's "render as plain text" query param), `#L10` (line-anchor fragment), and trailing slashes. That's 12 combinations (6 cases × 2 parsers). Based on what was read, **exactly one of the 12 is currently tested** — trailing slash on the HF parser.

## The two parsers

**Hugging Face — `reasons/hf.py:resolve_repo_id` (~line 27), wrapped by `_parse_repo_id` (~line 49).** The full 167-line file was read, so we know its mechanics with certainty:

```python
repo_id = repo_id.strip().rstrip("/")                    # ~line 37
if repo_id.startswith(("http://", "https://")):
    parts = repo_id.split("huggingface.co/", 1)          # ~line 39
    if len(parts) == 2:
        return parts[1]
    raise ValueError(f"Not a HuggingFace URL: {repo_id}")
```

There is **no `urllib.parse`, no `unquote`, no query/fragment awareness anywhere in the file** — just `rstrip` and a literal-substring `split`. The returned repo id is re-embedded into request URLs by `download_network` (~line 68: `f"{HF_BASE}/{parsed_id}/resolve/main/network.json"`), `upload_file`, and `create_repo`.

**GitHub — `reasons/check_stale.py:577`, inside an unidentified function:**

```python
m = re.match(r'(https://github\.com/[^/]+/[^/]+/blob/).+', url)
```

Only this one line is known. Group 1 stops at `/blob/`; the greedy `.+` swallows the entire rest of the URL — query string, fragment, and all. Critically, **we cannot see the lines after 577**, so whether `?plain=1`/`#L10` actually leak into downstream output depends on unseen code (does it slice `url[m.end(1):]`? call `urlparse`? fall back to something else on no-match?).

## What's already tested

`tests/test_import_hf.py::TestParseRepoId` (~line 39) has five tests: plain id, `https://` URL, `http://` URL, **trailing slash** (`test_trailing_slash` — passes thanks to `rstrip("/")`), and non-HF rejection. `TestDownloadNetwork::test_correct_url` and `test_url_input` assert the exact outbound `req.full_url` — that's the assertion pattern to copy for the new tests. Nothing in the file mentions percent-encoding, `?`, or `#`.

On the GitHub side, coverage is unknown: `tests/test_check_stale_pinned_lines.py` is 571 lines but only 200 were read, and the visible portion is entirely about local git repos and pinned-line hashing — no URL parsing.

> **Caveat on the grep results:** the search for `plain=1|unquote|urlparse|#L|line_anchor` returned 0 matches, but the search for `huggingface\.co|hf\.co` *also* returned 0 matches even though `reasons/hf.py` verifiably contains `HF_BASE = "https://huggingface.co"`. The search tooling evidently mishandles `|` alternation (the single-pattern `github\.com` search worked fine). Treat all "0 matches" alternation results as unreliable — the full read of `reasons/hf.py` is the trustworthy source for that file, but `check_stale.py` (1000+ lines) was never read.

## Expected behavior today (the matrix)

| Input | HF `resolve_repo_id` | GitHub regex (`check_stale.py:577`) |
|---|---|---|
| Trailing `/` | ✅ Handled by `rstrip("/")`; **tested** | `.+` captures it into the path (`main/f.md/`) |
| `?plain=1` | Leaks into repo id → download URL becomes `.../user/repo?plain=1/resolve/main/network.json` — the query swallows the whole path | Match succeeds; `.+` includes it; downstream effect unknown (unseen code) |
| `#L10` | Leaks into repo id; the `#` is baked mid-URL, so the server only sees path `/user/repo` | `.+` includes it; possibly *semantically wanted* by the pinned-lines feature |
| `%2F` | Passes through undecoded; result has no literal `/`, so `create_repo`'s `org, name = parsed_id.split("/", 1)` (~line 77) **crashes with a tuple-unpack `ValueError`** | `[^/]+` matches `%2F` inside a segment — an encoded slash is never treated as a separator |
| `%20` | Passes through undecoded (`org/my%20repo`); HF repo ids can't contain spaces, so this is silently ambiguous | Stays encoded; will mismatch local filenames like `my file.md` unless `unquote` is called somewhere (unverified) |
| `%23` | Passes through undecoded | Same as `%20` — a literal `#` would be invisible to the regex anyway since it never looks for fragments |

Two extra HF quirks worth pinning in tests while you're there:

- **Substring host-spoofing:** any `https://` URL containing `huggingface.co/` anywhere is accepted — `_parse_repo_id("https://github.com/x/huggingface.co/evil")` returns `"evil"`. The existing `test_non_hf_url_raises` only uses a GitHub URL *without* the substring, so it passes.
- **Short domain:** `https://hf.co/user/repo` raises `ValueError("Not a HuggingFace URL")` because the split looks for the literal `huggingface.co/`. Also, bare `https://huggingface.co/` raises — but only because `rstrip("/")` removes the very slash the split needs.

## Where the new tests go

Extend `TestParseRepoId` and `TestDownloadNetwork` in `tests/test_import_hf.py`, following the existing exact-URL assertion style:

```python
class TestParseRepoIdUrlEdgeCases:
    @pytest.mark.parametrize("url,expected", [
        ("https://huggingface.co/user/repo?plain=1", "user/repo"),      # FAILS today
        ("https://huggingface.co/user/repo#L10", "user/repo"),          # FAILS today
        ("https://huggingface.co/user/repo/?plain=1#L10", "user/repo"), # FAILS today
    ])
    def test_query_and_fragment_stripped(self, url, expected):
        assert _parse_repo_id(url) == expected

    def test_encoded_slash_semantics(self):
        # Pin a decision: reject, decode, or pass through?
        assert _parse_repo_id("https://huggingface.co/user%2Frepo") == "user%2Frepo"  # current behavior

    def test_create_repo_survives_slashless_id(self):
        # Today this raises ValueError from `org, name = parsed_id.split("/", 1)`
        with pytest.raises(ValueError, match="..."):   # decide the intended error
            create_repo("https://huggingface.co/user%2Frepo", token="t")
```

For GitHub, you first need the function name at `check_stale.py:577` and its existing test file (possibly in the unread lines 200–571 of `test_check_stale_pinned_lines.py`, or a separate `tests/test_check_stale*.py` that was never queried). Then parametrize over `?plain=1`, `#L10`, trailing slashes, and `%20`, deciding per case whether the parser should strip the query/fragment, unquote the path, or — for `#L10` — *extract* the line number as a pinned-lines hint.

Note that `reasons_lib/hf.py` is a 3-line `from reasons.hf import *` shim, so tests against `reasons.hf` transitively cover it.

## What the observations don't tell us

1. **The function containing `check_stale.py:577` and ~20 lines around it** — without it we don't know what consumes the regex match or what happens on no-match (e.g., `http://github.com` or `www.github.com` variants).
2. **Lines 200–571 of `tests/test_check_stale_pinned_lines.py`** — existing GitHub URL tests may already exist there.
3. **Whether `check_stale.py` uses `urlparse`/`unquote` anywhere** — the alternation grep that would answer this is demonstrably unreliable (false negative on `huggingface.co`).
4. **Whether any other GitHub URL handling exists** — the single-pattern grep found exactly one `github.com` match, but a raw-URL rewrite could reference `raw.githubusercontent.com` without the literal `github.com`.

The likely fix direction for both parsers: replace string splitting with `urllib.parse.urlparse` (verify `netloc`, take `path`, which isolates query/fragment for free), with deliberate `unquote`/re-quote discipline — decoding for local-path comparison, re-encoding when rebuilding request URLs, to avoid double-encoding hazards.

## Topics to Explore

- [file] `reasons/check_stale.py` — Read the code around line 577 to identify the enclosing function and see what the regex match feeds (raw-URL rewrite, local-path mapping, or line extraction); this determines what the GitHub-side tests must assert.
- [file] `tests/test_check_stale_pinned_lines.py` — Lines 200–571 are unread; check for existing GitHub URL tests and reusable fixtures (`repo`, `_git`, `_commit`) before writing new ones.
- [function] `reasons/hf.py:create_repo` — The `org, name = parsed_id.split("/", 1)` unpack (~line 77) is the crash sink for `%2F`-encoded and single-segment URL inputs; decide between clean validation and decoding.
- [general] `urlparse-migration` — How swapping string splits/regex for `urllib.parse.urlparse` (netloc checks, path isolation) would change both parsers, and where unquote/re-quote discipline is needed to prevent double-encoding.
- [general] `grep-alternation-reliability` — The observation greps using `|` returned false negatives (`huggingface.co` exists in `reasons/hf.py` yet matched 0); re-run searches as single patterns before concluding any handling is absent.

## Beliefs

- `resolve-repo-id-strips-trailing-slashes` — `reasons/hf.py:resolve_repo_id` handles all trailing slashes via `rstrip("/")` before parsing, and this is the only one of the six edge cases with an existing test (`tests/test_import_hf.py::TestParseRepoId::test_trailing_slash`).
- `resolve-repo-id-leaks-query-and-fragment-into-repo-id` — Because `resolve_repo_id` splits on the literal substring `"huggingface.co/"` without `urlparse`, `?plain=1` and `#L10` become part of the returned repo id and corrupt the request URL built in `download_network` (e.g., `.../user/repo?plain=1/resolve/main/network.json`).
- `create-repo-crashes-on-slashless-parsed-id` — `reasons/hf.py:create_repo` unpacks `parsed_id.split("/", 1)` into two variables, so any URL-derived repo id without a literal slash — e.g. from `https://huggingface.co/user%2Frepo` — raises a tuple-unpack `ValueError` instead of a domain error.
- `github-blob-regex-captures-query-fragment-and-trailing-slash` — The regex at `reasons/check_stale.py:577` uses a greedy `.+` after `/blob/`, so `?plain=1`, `#L10`, and trailing slashes are captured into the matched path; it also fails to match `http://` and `www.github.com` host variants.
- `hf-parser-host-check-is-substring-based` — `resolve_repo_id` accepts any `http(s)` URL containing the substring `"huggingface.co/"` regardless of actual host (a GitHub URL embedding that substring is misparsed) and rejects the `hf.co` short domain.
