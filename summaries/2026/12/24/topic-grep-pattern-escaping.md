---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Explore how JSON double-escaping maps to regex and why `\\\\` matches two literal backslashes.

# JSON double-escaping → regex: why `\\\\` matches two literal backslashes

**Short answer:** backslash is the escape metacharacter in *both* JSON and regex, and every layer that treats it specially doubles the count on the way in (and halves it on the way out). In a regex pattern, the two-character sequence `\\` matches exactly one literal backslash — so the four-character pattern `\\\\` is two such units and matches two literal backslashes. To store that four-character pattern inside a JSON document you must write **eight** backslashes. The full chain: 8 JSON characters → 4 pattern characters → matches 2 characters of text.

One caveat up front: the observations' line numbers are 0-indexed (matching `start_line: 0`), so "line 57" below is line 58 in a normal editor. And as I'll show, the *grep* observations in this dataset are unreliable — the *file reads* are ground truth.

## The three layers

Any "why does `\\\\` mean X" question is really "which layer am I standing in?" There are three:

1. **The searched text** — characters in memory. A path like `C:\Users` contains single backslashes.
2. **The pattern** — the string handed to `re.compile`. The regex engine interprets it, and its own escape rules apply.
3. **The pattern's encoded storage** — JSON text or a Python source literal, each of which has *its own* backslash rules.

| You want to match, in the text | 1 backslash | 2 backslashes |
|---|---|---|
| Pattern string the regex engine sees | `\\` (2 chars) | `\\\\` (4 chars) |
| Python raw literal producing it | `r"\\"` | `r"\\\\"` |
| Python plain literal producing it | `"\\\\"` | `"\\\\\\\\"` |
| JSON text storing the pattern | `"\\\\"` (4 between quotes) | `"\\\\\\\\"` (8 between quotes) |

Note the arithmetic: **each decoding layer halves the backslash count.**

```
JSON text          \\\\\\\\    8 backslashes
        │  json.loads / JSONDecoder().raw_decode   ← decode halves
        ▼
Pattern in memory  \\\\        4 backslashes
        │  re.compile                            ← each \\ pair matches one \
        ▼
Text matched       \\          2 backslashes
```

The trap: if you see `\\\\` *inside a JSON document*, you're one row higher in this chain — it decodes to `\\` and matches **one** backslash. Same four glyphs, different layer, different meaning. Most "`\\\\` doesn't work!" bugs come from standing on the wrong side of a decode.

## Why the regex layer doubles

The engine scans the pattern left to right. On `\`, it reads the next character to decide meaning: `\d`, `\s`, `\b`, `\1` are constructs; `\` before punctuation makes it literal (`\.` = literal dot); and `\` before `\` means "one literal backslash" — exactly the punctuation rule, applied to itself. A trailing lone `\` is a compile error ("bad escape"), so doubling is mandatory, not stylistic. This is why `re.escape()` exists: it does the doubling mechanically, so you never count by hand.

## Why the JSON layer doubles again

JSON's string grammar defines exactly `\"`, `\\`, `\/`, `\b`, `\f`, `\n`, `\r`, `\t`, `\uXXXX` — nothing else. A regex's `\d` cannot appear verbatim inside a JSON string (`\d` is a parse error), so *every* pattern backslash doubles under serialization, and every decode halves it back. (Python is more lenient: `"\d"` in a plain string passes through with a warning, which is why `check_quotes.py` uses raw strings to avoid relying on that accident.)

## The observations are themselves the worked example

The grep patterns in the observation blob are JSON-encoded regexes — the one place in this dataset where the mapping is actually exercised:

- `grep_quadruple_backslash_literals.pattern` is `"\\\\\\\\\\\\"` — **eight** backslashes in the JSON text. JSON-decode: 8 → 4, giving the regex `\\\\`, which (per above) matches two consecutive literal backslashes. Its `total_count: 0` therefore certifies no file contains two adjacent backslashes. Plausible: every backslash in the shown sources is single (raw-string regex escapes, plus source-level `\` line-continuations in `tests/test_check_quotes.py:run_cli`).
- `grep_regex_construction_sites.pattern` decodes to `re\.(escape|compile|search|match|sub)` — which *should* match `re.compile` at `reasons/check_quotes.py:57` and `:60`. It reports zero. This contradicts the file contents and strongly suggests an escaping bug in the observation tooling: if the JSON-encoded pattern were passed to the engine *undecoded*, it becomes `re\\.` ("re", literal backslash, any char) — which matches nothing here, producing exactly the silent zero reported. A missing decode layer doesn't error; it quietly returns wrong results.
- `grep_json_loads_dumps_sites` reporting zero is *correct*: `reasons/repair.py` uses `json.JSONDecoder()` and `json.JSONDecodeError` (lines 12, 148, 154), never `json.loads`/`json.dumps`.

## Where the layers live in this codebase

- **Regex construction** lives entirely in `reasons/check_quotes.py`: `_ELLIPSIS` (line 57), `_LINE_SUFFIX` (line 60), `collapse_whitespace`'s `re.findall(r"\S+", ...)` (line 67), `parse_line_range`'s `re.fullmatch` (line 161), and `CollapsedText.__init__`'s `re.finditer(r"\S+", ...)` (line 191). All use raw strings, so only the regex engine interprets their `\s`, `\d`, `\.` escapes. Were a pattern ever serialized to JSON (config, DB), each backslash would double — `_ELLIPSIS` would become `"\\s*[\\[(]?\\s*(?:\\.{3,}|…)\\s*[\\])]?\\s*"`.
- Line 197 is the one nuance: `re.finditer("\n", text)` is **non-raw** — Python's string parser converts `\n` to a literal newline *before* `re` sees anything. Same match as `r"\n"`, but a different layer does the decoding. It's the only observed spot where "who un-escapes this?" is a live question.
- **JSON decoding** lives in `reasons/repair.py`: `parse_match_response` (~line 142), `parse_triage_response` (~203), `parse_soften_response` (~225) all call `decoder.raw_decode(response, i)` and catch `json.JSONDecodeError`. That call is where un-escaping happens at runtime: a response containing `"C:\\temp"` becomes the single-backslash string `C:\temp` in the returned dict. A regex over the *decoded* text would need `\\` to find that backslash; over the *raw* response text, `\\\\`. The code never does either — repair.py contains no `re.` calls — so the two escaping layers never compose. That absence is why the backslash/double-escape greps return zero: nobody has had to reason about this yet.
- A cousin: the LLM prompt templates (`MATCH_PROMPT` lines 62/64, `TRIAGE_PROMPT` line 105, `SOFTEN_PROMPT` line 124) double braces as `{{...}}` because `.format()` treats single braces as replacement fields. Same principle, different metacharacter: every formatting layer charges a 2× toll for its reserved characters.

## What the observations don't contain

No code stores a regex in JSON or applies a regex to JSON-decoded text; no `re.escape` or `json.loads`/`json.dumps` anywhere; no double-backslash sequences in the shown sources; and lines 300–617 of `repair.py` and 300–417 of `check_quotes.py` were not read — though the quadruple-backslash grep's zero (if you trust it, which the `re.compile` contradiction says you shouldn't fully) suggests nothing relevant hides there. The explanation above is therefore first-principles, anchored on the layers as they appear independently: regexes in `check_quotes.py`, JSON decoding in `repair.py`, and the observation machinery's own JSON-encoded grep patterns.

## Topics to Explore

- [general] `escaping-layer-arithmetic` — Verify the chain in a REPL: `len()` the pattern at each stage, round-trip with `json.loads`/`json.dumps`, run `re.escape("\\")`, and confirm `re.fullmatch(r"\\\\", "\\\\")` matches. Builds the intuition faster than reading.
- [function] `reasons/repair.py:parse_match_response` — The runtime site where JSON un-escaping actually happens via `decoder.raw_decode`; trace what a response containing `"C:\\temp"` becomes in memory, and what regex would match its backslash before vs. after decoding.
- [file] `reasons/check_quotes.py` — The repo's entire regex inventory (lines 57, 60, 67, 161, 191, 197); contrast the raw-string escapes with the lone non-raw `"\n"` and note none matches a literal backslash.
- [general] `observation-grep-decoding-bug` — Investigate why the `re\.(compile|...)` grep returned zero despite `re.compile` at check_quotes.py:57; determine whether the tool fed JSON-encoded patterns to the regex engine undecoded, silently changing the semantics.
- [file] `tests/test_check_quotes.py` — Confirm no test exercises backslash-bearing quotations or sources; also note its `run_cli` helper's backslash line-continuations, the only other backslash use in the observed tree.

## Beliefs

- `regex-escape-pair-matches-one-backslash` — In a Python regex pattern, each two-character `\\` sequence matches exactly one literal backslash, so the four-character pattern `\\\\` matches exactly two.
- `json-serialization-doubles-pattern-backslashes` — Every backslash in a regex pattern must be written as `\\` when serialized as JSON, so the observation grep pattern with eight JSON backslashes (`\\\\\\\\\\\\`) decodes to the four-character regex `\\\\`, which matches two consecutive literal backslashes.
- `check-quotes-escapes-stay-in-regex-layer` — All regex patterns in check_quotes.py are raw strings (lines 57, 60, 67, 161, 191) whose `\s`/`\d`/`\.` escapes are interpreted only by the regex engine; the single non-raw pattern `"\n"` at line 197 is decoded by Python's string parser into a literal newline before compilation.
- `repair-never-regexes-json-decoded-text` — The three JSON-parsing functions in repair.py (`parse_match_response`, `parse_triage_response`, `parse_soften_response`) decode LLM output via `json.JSONDecoder().raw_decode` but apply no regex to either the raw or decoded text, so the JSON and regex escaping layers never compose anywhere in this codebase.
- `grep-observations-miss-re-compile-sites` — The observation grep `re\.(escape|compile|search|match|sub)` reports zero matches although check_quotes.py calls `re.compile` at lines 57 and 60, so the grep results in this dataset are unreliable and the file reads are ground truth.
