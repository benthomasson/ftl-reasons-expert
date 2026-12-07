---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Search for where "900x" originated (benchmark, docstring, comment) to determine whether it's meant as a character ratio or a token ratio.

## Findings

The observed searches do **not** find `"900x"` anywhere in the current codebase:

- `search_900x_all_files`: `"900x"` → 0 matches
- `search_900_variants_all_files`: `900\s*[xX×]` → 0 matches
- `search_900_in_markdown_docs`: `"900"` in markdown → 0 matches
- `search_900_near_ratio_terms`: `900` near `character|char|token|ratio` → 0 matches
- `search_ratio_in_compact_code`: `"ratio"` → 0 matches
- `search_benchmark_mentions`: `"benchmark"` → 0 matches

So the current-tree evidence is insufficient to determine where `"900x"` originated. It is not present in `reasons/compact.py`, `tests/test_compact.py`, or the searched markdown docs. It may come from git history, a PR/issue discussion, an external benchmark harness, generated output, or a source not included in these observations.

## What the code does define about ratio units

The only related unit conversion is in `reasons/compact.py:estimate_tokens` around lines 12-14:

```python
def estimate_tokens(text: str) -> int:
    """Token estimate using chars/4 heuristic (standard BPE approximation)."""
    return max(1, len(text) // 4)
```

This is a **character-derived token estimate**: 4 characters ≈ 1 token.

The `compact` function around line 31 documents `budget` as:

```python
budget: Maximum token budget (chars/4 BPE approximation)
```

and the internal accounting uses the same heuristic:

- `_current_tokens()` around lines 72-73 returns `max(1, _char_count // 4)`
- `_over_budget()` around lines 75-76 uses `estimate_tokens(line)`

The tests also lock this behavior in. In `tests/test_compact.py:TestEstimateTokens.test_uses_char_count_not_word_count`, around lines 9-12:

```python
assert estimate_tokens(text) == len(text) // 4
assert estimate_tokens(text) != len(text.split())
```

and `test_long_text` around lines 18-20 asserts that 400 characters estimate to 100 tokens.

## Conclusion

There is no evidence in the observations that `"900x"` originated in a benchmark, docstring, or comment. The observed codebase does not contain `"900x"`. The only ratio-like behavior in `reasons/compact.py` is the `chars/4` token approximation, so if `"900x"` is intended as a ratio, it is not defined as either a character ratio or token ratio in the observed code.

## Topics to Explore

- [file] `reasons/compact.py` — Inspect `estimate_tokens`, `_current_tokens`, and `_over_budget` to verify that the code’s only unit conversion is `chars / 4`.
- [function] `reasons/compact.py:estimate_tokens` — Confirms the token estimate is character-based, not based on a `900x` multiplier.
- [file] `tests/test_compact.py` — Tests encode the intended `chars/4` heuristic and budget behavior.
- [general] `git-history-900x` — Search commit messages, PRs, issues, and external benchmark files because current-tree file search found no `"900x"`.
- [general] `benchmark-artifacts` — The observed search found no `"benchmark"` mentions; external harnesses or configs may contain the origin.

## Beliefs

- `compact-token-estimate-is-chars-div-4` — `estimate_tokens` in `reasons/compact.py` returns `max(1, len(text) // 4)`.
- `compact-budget-is-token-budget-approximated-from-char-count` — `compact` documents `budget` as a token budget using a `chars/4` BPE approximation and computes current tokens as `_char_count // 4`.
- `compact-tests-enforce-character-based-estimate` — `tests/test_compact.py:TestEstimateTokens` asserts token estimates equal `len(text) // 4` and differ from word count.
- `compact-current-tree-has-no-900x-match` — Searches for `"900x"`, `900` variants, `"900"` in markdown, and `900` near ratio terms all returned zero matches.
- `compact-current-tree-has-no-benchmark-match` — The observed search for `"benchmark"` returned zero matches.
