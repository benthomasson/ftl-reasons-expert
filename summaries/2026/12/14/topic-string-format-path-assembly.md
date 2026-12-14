---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Search for `%s/` / `%s.%` and `\.format\(` combos, plus f-strings without immediate separators (`f"{base}{name}"`), which the current regexes cannot catch.

## What this search is doing

This is a codebase **audit of dynamic string construction** — ways that textual content is produced at runtime rather than written literally in a single source token. The three probes target the three syntaxes Python uses for this:

| Probe | Regex used | Purpose |
|---|---|---|
| Printf-style with separator | `%s[./]` | Old `%`-interpolation, but only when the placeholder is immediately followed by `/` or `.` (e.g. `"path/%s/rest"`, `"host%s.example"`) |
| Method-style formatting | `\.format\(` | `str.format(...)` call sites |
| Adjacent f-string fields | `f"[^"]*\}\{` | f-strings where one `{…}` field is directly followed by another, e.g. `f"{base}{name}"` |

The reason these need a *separate* search from the quotation logic is that the quote extractor in `reasons/check_quotes.py` works on **literal text**: `extract_quotations` (line 149) only recognises the concrete characters `«…»`, `“…”` and `"…"`, plus the regexes `_ELLIPSIS` (line 52) and whitespace runs (`\S+` in `collapse_whitespace`, line 61, and `CollapsedText.__init__`, line 233). A quotation that only exists as the **result of interpolation** — e.g. `beliefs_text` inserted into `CONTRADICTION_PROMPT.format(beliefs=beliefs_text)` — is invisible to those regexes, because the source has the template, not the expanded string. Likewise a line-by-line regex cannot see `.format(` arguments that sit on following lines.

## Findings

### 1. `%s/` and `%s.` — zero matches

`find_percent_format_slash_or_dot_usage` returned `0` across the codebase. So old-style `%` formatting combined with `/` or `.` is **not used** in this repo; there is no gap to close for that specific shape.

Caveat: the probe was narrow. It does not tell us whether `%s`, `%d`, `%(name)s`, or `%s` followed by a *space*, comma, or newline are present. If the goal is a complete interpolation audit, this probe only rules out one sub-case.

### 2. `\.format(` — 24 matches, all prompt templates

Every hit is of the form `prompt = <NAME>_PROMPT.format(...)` or `return <NAME>_PROMPT.format(...)`. Representative sites:

- `reasons/ask.py:104, 146, 168, 327, 333` — `SIMPLE_ASK_PROMPT`, `ASK_PROMPT`, `FINAL_ASK_PROMPT`, `FTS_RAG_PROMPT`, `MERGE_PROMPT`
- `reasons/contradictions.py:168, 244` — `CONTRADICTION_PROMPT`
- `reasons/derive.py:541` — a dynamic `template.format(`
- `reasons/repair.py:173, 195, 250, 262` — `EXTRACT_PROMPT`, `MATCH_PROMPT`, `TRIAGE_PROMPT`, `SOFTEN_PROMPT`
- `reasons/api.py:4832` and `reasons/pg.py:1136` — `NEGATIVE_CLASSIFY_PROMPT.format(candidates="\n".join(lines))`
- `reasons/build_wiki.py:341`, `reasons/verify.py:135`, `reasons/review.py:120, 260`, etc.

Several of these (e.g. `ask.py:104`, `ask.py:146`, `ask.py:168`, `ask.py:333`, `derive.py:541`, `repair.py:173`, `repair.py:195`, `repair.py:250`, `repair.py:262`, `review.py:120`) are **multi-line calls** — the `(` ends the line, and the keyword arguments (`question=`, `context=`, `beliefs=…`, etc.) follow on subsequent lines. A line-oriented regex sees only `SIMPLE_ASK_PROMPT.format(` and never the arguments, so any *content* worth auditing (the string values being interpolated, and any quotes inside them) is not captured.

### 3. Adjacent f-string fields — 37 matches

The `f"[^"]*\}\{` probe hits strings where two `{expr}` fields touch with no separator, producing concatenated output. They cluster into two idioms:

**ID prefixing** — `f"{prefix}{...id...}"`:
- `reasons/import_agent.py:222, 223, 244, 246, 281, 346, 363`
- `reasons/api.py:6012`
- `reasons/check_stale.py:582, 586`
- `reasons/pg.py:2581, 2588`

**Label + summary concatenation** — `{label}{deps}{info}` style:
- `reasons/compact.py:85, 105, 150`
- `reasons/pg.py:1953, 1973, 2017`
- `reasons/cli.py:392, 405, 511, 559, 869, 1233, 1345, 1666, 1789, 2299, 3356`
- `reasons/build_wiki.py:255`

Every match reported is a **double-quoted** f-string. That matters for the next section.

## Why the current regexes cannot catch everything

These three probes are themselves the "current regexes," and each has sharp edges:

1. **`%s[./]` is a two-symbol lookahead only.** It will not see `%s` followed by any other character, nor named placeholders (`%(path)s/…`), nor `f"{x}/y"` (handled implicitly by the f-string probe but not by this one).

2. **`\.format\(` only matches the call site, not its arguments.** For multi-line calls like `SIMPLE_ASK_PROMPT.format(` at `reasons/ask.py:104`, the regex confirms the construct exists but cannot enumerate what is being spliced in. Any audit that needs the *interpolated values* (which is where quotation marks and separators actually enter the final string) must parse the full call, not the first line.

3. **`f"[^"]*\}\{` is brittle in three ways:**
   - It **requires a leading `f"`**, so single-quoted f-strings `f'…{a}{b}…'`, raw f-strings `rf"…"`, and uppercase `F"…"` are all missed.
   - `[^"]*` **stops at the first `"` inside an expression**. An f-string such as `f"{d["k"]}{name}"` (embedded double quote inside `{}`) breaks the match. The 37 found all happen to use single quotes inside braces (e.g. `f"{prefix}{ng['id']}"` at `reasons/import_agent.py:246`), so they survive — but that is luck, not coverage.
   - It captures only **zero-gap adjacency**. It deliberately does not catch `f"{a} {b}"` (space separator) — which is correct for the "no immediate separator" question, but it means the classifier cannot distinguish "adjacent by construction" from "adjacent by accident."

Net effect: a regex sweep can find the *shape* of a dynamic string, but the actual character content that a quotation checker (or any literal-content check) cares about is produced only after the `%`/`.format`/f-string expansion, and is therefore unreachable to line-based regexes over source text.

## What the observations do not show

- The definition and call sites of whatever **downstream consumer** uses these search results. The observations show `check_quotes` end-to-end (`reasons/check_quotes.py`, `reasons/api.py:2819`, `reasons/cli.py:1197`, `tests/test_check_quotes.py`), but no file that consumes the `%s[./]` / `.format(` / f-string audit output.
- Whether `%s` interpolation exists in any other form — only `%s[./]` was probed, not `%s`, `%d`, or `%(…)s`.
- The strings **around** the `.format` calls (the multi-line argument bodies at `ask.py:104`, `derive.py:541`, `repair.py:173`, etc.), which is where the injected separators and quote marks would actually live.
- Whether the 37 f-strings include single-quoted variants that the probe silently dropped.

## Topics to Explore

- [file] `reasons/check_quotes.py` — The extraction pipeline (`_ELLIPSIS`, `_typographic_spans`, `_straight_spans`, `extract_quotations`) that has no interpolation awareness; understand what it can and cannot see in a runtime-expanded string.
- [function] `reasons/check_quotes.py:extract_quotations` — The single entry point translating text to quotation spans; the place to hook if formatted strings should ever be inspected.
- [file] `reasons/ask.py` — Canonical multi-line `.format(` prompt builders at lines 104, 146, 168, 333; a good sample for testing a smarter `.format` scanner.
- [file] `reasons/import_agent.py` — Dense cluster of `f"{prefix}{…}"` ID construction (lines 222–246, 281, 346, 363); illustrates why adjacency matters for ID uniqueness.
- [general] `printf-style-format-audit` — Re-run the search with `%s`, `%d`, `%\(`, and `%(` to confirm whether old-style formatting is genuinely absent or merely absent in the `/`/`.` position.

## Beliefs

- `no-printf-format-with-slash-or-dot` — The regex `%s[./]` returns zero matches across the repository.
- `all-dot-format-calls-build-prompts` — Every one of the 24 `\.format\(` matches is a `<NAME>_PROMPT.format(...)` call assigned to a `prompt` variable or returned from a prompt-building function.
- `adjacent-fstring-braces-are-id-prefixing-or-summary-concatenation` — The 37 `f"…}\{…"` matches are dominated by `{prefix}{…id…}` patterns in `import_agent.py`/`pg.py`/`api.py`/`check_stale.py` and `{label}{deps}{info}` display patterns in `cli.py`/`compact.py`.
- `fstring-adjacency-regex-is-double-quote-only` — The pattern `f"[^"]*\}\{` requires a literal `f"` prefix and stops at any embedded `"`, so single-quoted f-strings and f-strings with double-quoted expressions are not detected.
- `dot-format-regex-captures-call-not-arguments` — `\.format\(` matches only the opening of each call, so multi-line argument bodies at sites like `reasons/ask.py:104` and `reasons/repair.py:173` are outside the regex's reach.
