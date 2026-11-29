---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Measure real chars/token ratios for this repo's code, test_roundtrip URLs, and emitted markdown to quantify the divergence empirically

# Measuring Real chars/token Ratios — Where We Stand and How to Close the Gap

## What already exists

Three pieces of token-related machinery are in the repo, but none of them actually *measure* a chars/token ratio on our own corpora:

1. **`reasons/compact.py:13` — `estimate_tokens(text)`**. Its docstring at line 32 explicitly says *"Maximum token budget (chars/4 BPE approximation)"*. This is the only place in the codebase that commits to a chars/token assumption, and it is a hard-coded `chars / 4`. Every budgeted line in the compaction path flows through this:
   - `compact.py:64` sizes the footer via `estimate_tokens(...)`
   - `compact.py:65` tracks running char count to derive tokens in O(1)
   - `compact.py:77` uses the derived token total to enforce the budget
   - `compact.py:164` writes `Token count: ~{_current_tokens()} / {budget} budget`

2. **`reasons/llm.py` — real token ground truth, but only at call level.** `_record_cost` (and its callers in `_parse_cli_json` and `_invoke_api` / `_invoke_openai`) parses `usage.input_tokens` / `usage.output_tokens` from the provider response and accumulates them in `_cost_tracker`. This is the *only* place where real tokenizer output is observed — but it is aggregated across whole prompts/responses, never attributed to a corpus (repo source, URLs, or exported markdown), and never converted into a chars/token ratio.

3. **`pyproject.toml`** has `dependencies = []` and a `test` extra of `["pytest", "pytest-cov", "pyyaml"]`. There is no `tiktoken`, no `transformers`, no `anthropic` token-count helper, and no other tokenizer library available.

**The gap:** the codebase *asserts* `chars / 4`, never *validates* it. There is no test, script, or utility that produces a real ratio for (a) `reasons/` + `reasons_lib/` Python source, (b) the URL literals in `tests/test_roundtrip.py`, or (c) `export_markdown(network)` output. The `locate_chars_per_token_assumptions` search returning zero matches is misleading — the assumption is embedded as literal `4` inside `compact.py:32` and inside `_current_tokens`'s arithmetic at `compact.py:65–77`, not named as a constant.

## How to actually measure it

The measurement harness needs to do three things per corpus, using the *same* tokenizer the consumers of this code will use:

### 1. Build the three corpora

- **Repo code corpus.** Walk `reasons/` and `reasons_lib/` (both listed in `pyproject.toml` under `[tool.setuptools] packages`), concatenate each `.py` file. This is what `compact.py` will realistically feed when an agent summarizes source. Include a per-file breakdown so you can see outliers (e.g. `reasons/llm.py`, `reasons/export_markdown.py`, `reasons/derive.py` — the longest files in the observations).
- **`test_roundtrip` URL corpus.** Extract every `https://...` literal from `tests/test_roundtrip.py`. From the observations these are:
  - `https://github.com/org/repo/blob/main/file.py`
  - `https://github.com/org/repo/blob/main/api.py`
  - `https://github.com/org/repo/blob/main/config.yaml`
  - `https://github.com/org/repo/pull/10`, `/11`, `/42`, `/99`
  - `https://example.com/api.py`
  
  Also pull `- Source URL: ...` and `- Accepted PR: ...` lines as they actually appear in the emitted markdown (see below), because URLs tokenize differently in isolation vs. surrounded by the `- Source URL: ` prefix.
- **Emitted markdown corpus.** Instantiate a `Network`, add nodes mirroring `TestFullRoundTrip.test_all_fields_survive` (`tests/test_roundtrip.py`), call `export_markdown(net)` from `reasons/export_markdown.py`, and slice the result by line prefix:
  - YAML frontmatter block (`export_markdown.py:19–29`)
  - `### <id> [IN|OUT|STALE] <TYPE>` header lines (`export_markdown.py:~55`)
  - Metadata bullet lines (`- Source:`, `- Source URL:`, `- Source type:`, `- Source hash:`, `- Date:`, `- Depends on:`, `- Unless:`, `- Defeated by:`, `- Accepted PR:`, `- Stale reason:`, `- Duplicate of:`, `- Superseded by:` — `export_markdown.py:~60–115`)
  - Body text lines (raw `node.text`)
  - `## Nogoods` block (`export_markdown.py:~118–127`)

  Break the ratio down by these line categories — a single aggregate ratio hides the fact that `### obs-1 [IN] OBSERVATION` and `- Accepted PR: https://...` are pathological.

### 2. Tokenize with the real tokenizer

Add a dev-only extra (do **not** put it in `dependencies`, which is currently empty and should stay lean):

```
[project.optional-dependencies]
measure = ["tiktoken>=0.7"]
```

Use `tiktoken.get_encoding("cl100k_base")` (and `o200k_base` for newer OpenAI models) for a reproducible baseline. If the primary consumer is Claude, use `anthropic.Client().messages.count_tokens(...)` — but note that requires network/credentials, so `tiktoken` is the practical default for a repeatable CI check. Document which tokenizer any number is for, because `chars/token` is not tokenizer-independent.

### 3. Compute and report the divergence

For each corpus and each line category, print:

```
chars / tokens_real            # the measured ratio
chars / tokens_estimate        # = 4.0, from compact.py:32
error = (tokens_real - tokens_estimate) / tokens_real
```

The last column is the *budget error* that `compact.py:77` already incurs silently. Concretely:

```python
from reasons.compact import estimate_tokens
import tiktoken

enc = tiktoken.get_encoding("cl100k_base")
real = len(enc.encode(text))
est  = estimate_tokens(text)      # == len(text) // 4 (or ceil, per line 13 impl)
```

## What divergence to expect (and why)

The `compact.py:32` constant of 4 is a reasonable *prose* average; it is a poor fit for three things this repo actually emits:

- **Python source** (`reasons/*.py`, `reasons_lib/*.py`) contains `def`, `self.`, `_`, `:`, `=`, `(`, `)`, and 4-space indentation. Indentation and punctuation consume tokens without contributing much character count, so real Python is typically **~3.2–3.8 chars/token** on `cl100k_base`. With `chars/4` you will **under-count** by roughly 15–25%.
- **URLs and file paths** are the worst case. `/`, `.`, `-`, `_`, and `:` inside `https://github.com/org/repo/blob/main/file.py` get split into many small tokens; `https://github.com/org/repo/pull/42` often runs **~2–3 chars/token**. `chars/4` **badly under-counts** here — each `- Source URL:` / `- Accepted PR:` line in `export_markdown.py:60–115` is routinely 1.5–2× more expensive in tokens than `estimate_tokens` predicts.
- **Markdown structure lines** (`### obs-1 [IN] OBSERVATION`, `- Defeated by: defeater-1 (invalid-inference, unsupported-conjunct)`) mix header vocab, brackets, colons, and hyphens — again **below 4 chars/token**, especially the `[IN]`/`[OUT]`/`[STALE]` bracket tokens and the parenthesized defeater labels.

The overall effect on `compact.py`: because `_current_tokens()` at `compact.py:77` is derived from `chars / 4`, budgets will systematically overflow — markdown exports and code-bearing nodes will consume more tokens than the budget predicts, and the footer at `compact.py:164` (which itself embeds URLs and numbers) is the first thing to be under-budgeted.

## What's missing to ship this

The observations do **not** include:
- The full body of `reasons/compact.py`, so the exact rounding of `estimate_tokens` at line 13 (floor vs. ceil vs. `(len+3)//4`) is unknown — confirm this before comparing.
- Any existing measurement script or test fixture beyond the round-trip tests.
- The `reasons_lib/` contents, so a per-file source breakdown can't be produced from the observations alone.
- Which tokenizer the primary consumer uses (Claude → Anthropic tokenizer; OpenAI → tiktoken). Pick one and label it.

If the goal is a regression guard, add `tests/test_chars_per_token.py` that builds the three corpora, asserts `real_ratio >= 3.0` for prose markdown and `>= 2.0` for URL lines (catching future issues with the exporter emitting more path-like strings), and prints the measured vs. estimated budget error so drift is visible in CI output.

## Topics to Explore

- [file] `reasons/compact.py` — Read the full `estimate_tokens` implementation at line 13 and the `_current_tokens` closure at line 73 to confirm the exact rounding and whether a single constant `4` can be extracted and parameterized.
- [function] `reasons/llm.py:_record_cost` — The only place that records real token counts; a measurement harness could reuse its `input_tokens`/`output_tokens` accumulation pattern when calling a live tokenizer.
- [file] `tests/test_roundtrip.py` — Source of the ground-truth URL corpus (`https://github.com/org/repo/...` literals) and the `TestFullRoundTrip.test_all_fields_survive` fixture that can drive the markdown corpus.
- [file] `reasons/export_markdown.py` — Defines every line shape (`### id [STATUS] TYPE`, `- Source URL:`, `- Defeated by:`, `## Nogoods`, `- Affects:`) that the markdown corpus must be sliced by.
- [general] `tokenizer-baseline-selection` — Decide whether the measured ratio should be reported against `cl100k_base`, `o200k_base`, or Anthropic's `count_tokens`, since `chars/token` is not tokenizer-independent and the choice determines which model's budget error you're actually quantifying.

## Beliefs

- `compact-estimates-tokens-via-chars-div-4` — `estimate_tokens` in `reasons/compact.py:13` derives a token count from `len(text)` using a chars/4 constant documented at `compact.py:32`; no real tokenizer is invoked.
- `compact-token-budget-is-derived-not-measured` — `_current_tokens()` at `reasons/compact.py:73–77` enforces the budget using the chars/4 estimate, so both the per-line gate at line 77 and the footer at line 164 can be wrong by the real chars/token ratio.
- `llm-records-real-token-counts-only-at-call-granularity` — `reasons/llm.py` parses `usage.input_tokens` / `usage.output_tokens` in `_parse_cli_json` and `_invoke_api`, but stores them only in aggregate `_cost_tracker`, never per corpus or as a ratio.
- `repo-has-no-tokenizer-dependency` — `pyproject.toml` declares `dependencies = []` and only `pytest`, `pytest-cov`, `pyyaml` under the `test` extra; no `tiktoken`, `transformers`, or Anthropic token-count library is present.
- `export-markdown-emits-url-bearing-lines` — `reasons/export_markdown.py` writes `- Source URL: {url}` and `- Accepted PR: {url}` lines directly from node fields, so those URL strings appear verbatim in the emitted markdown that `compact.py` may later tokenize.
- `roundtrip-tests-contain-url-literals` — `tests/test_roundtrip.py` hardcodes all `https://github.com/org/repo/...` URL fixtures, providing a stable, committed corpus for the URL token-ratio measurement.
