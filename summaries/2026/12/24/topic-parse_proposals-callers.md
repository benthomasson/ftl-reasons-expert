---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Search the full repo for `parse_proposals(` to identify production callers beyond the test suite.

# Production callers of `parse_proposals(`

**Bottom line:** the repo-wide search turns up exactly **two production call sites**, both in `reasons/cli.py` (lines 1770 and 1975). Everything else is the definition, one docstring reference, imports, or the test suite. There is also one *format-coupled* non-caller you should know about.

## Match breakdown (26 total matches)

| Location | Matches | Nature |
|---|---|---|
| `reasons/derive.py` | 2 | Definition (line 377) + docstring mention (line 676) |
| `reasons/cli.py` | 4 | 2 imports (lines 1691, 1967) + 2 calls (lines 1770, 1975) |
| `tests/test_derive.py` | 20 | 1 import + 19 test references |
| Docs / configs | 0 | No documented surface at all |

Note that the recorded search used the broader pattern `parse_proposals` (no trailing paren) — that's actually the right call, because it also surfaced the imports and the docstring contract that a literal `parse_proposals(` search would have missed.

## The definition

There is exactly one definition: `reasons/derive.py:377` — `def parse_proposals(response):`. The symbol search confirms count = 1, so every import anywhere in the repo resolves to `reasons.derive`.

## Production call site 1 — `reasons/cli.py:1770`

```python
proposals = parse_proposals(response)
```

The name arrives via the import at `cli.py:1691` (`parse_proposals,` — the trailing comma marks it as one line of a multi-line import, almost certainly local to the enclosing command). The argument name `response` suggests this path parses a **live LLM response**.

## Production call site 2 — `reasons/cli.py:1975`

```python
proposals = parse_proposals(text)
```

with its own local import at `cli.py:1967`:

```python
from .derive import parse_proposals, validate_proposals, apply_proposals
```

Two observations:

1. The import bundles parse/validate/apply together — strong evidence this call site is one stage of a **parse → validate → apply** pipeline.
2. The argument is `text`, not `response` — consistent with parsing the contents of a proposals **file** rather than a fresh LLM response.

The ~280-line gap between the two import sites, and the fact that each command re-imports the symbol locally, indicates two distinct CLI code paths. However, the observations don't include the enclosing function/command names, so I can't tell you *which* commands these are — that's the main gap.

## A production reference that is *not* a caller — but matters anyway

`reasons/derive.py:676`:

> "Uses the same ### DERIVE / ### GATE format that parse_proposals() can read,"

This is the docstring of a **serializer** (the function that writes proposals files). It never calls the parser, but it's a hard format contract: that writer must emit exactly what `parse_proposals` consumes. The tests pin this round-trip explicitly — `tests/test_derive.py:555` ("Proposals file can be parsed back by parse_proposals") with checks at lines 568 and 590. So if you change the parser's expected format, the blast radius is `cli.py:1770`, `cli.py:1975`, **and** the serializer near `derive.py:676`, even though the serializer has no call edge to the parser.

## Look-alike that is *not* a caller

`reasons/propose_update.py` defines `parse_update_proposals` — a completely separate parser that extracts a **JSON array** from LLM prose (using `json.JSONDecoder.raw_decode` at each `[`). It neither calls nor shares code with `parse_proposals`, which handles the `### DERIVE` / `### GATE` section format. Sanity check: `"parse_proposals"` is not a substring of `"parse_update_proposals"`, so the grep result confirming zero matches in that file is meaningful, not an artifact. Similarly, `reasons_lib/propose_update.py` star-imports `reasons.propose_update` — it re-exports the *update* parser, not `parse_proposals`.

## Test suite, for contrast

`tests/test_derive.py` accounts for 20 of the 26 matches: the import at line 10, plus call sites at lines 183, 201, 216, 230, 244, 265, 277, 539, and the round-trip pair at 568/590. Coverage spans: DERIVE and GATE sections, mode `any` vs. default `all`, multiple proposals, backtick stripping, a legacy format, and file round-tripping.

## What the observations can't tell us

1. **Enclosing command names** — we have line numbers in `cli.py` but not the functions around lines 1691–1770 and 1967–1975. Reading those regions is the obvious next step.
2. **`reasons_lib` re-export surface** — only `reasons_lib/propose_update.py` was checked. Since the repo demonstrably uses `from reasons.propose_update import *`-style shims, a `reasons_lib/derive.py` doing `from reasons.derive import *` would re-export `parse_proposals` **without the name appearing in any grep**. Any in-repo *call* would still have matched, so in-repo callers are fully enumerated — but the externally visible surface could be wider than this search shows.
3. What `validate_proposals` and `apply_proposals` actually do with the line-1975 parse result.

## Topics to Explore

- [file] `reasons/cli.py` — Read the regions around lines 1680–1780 and 1960–1990 to identify the two commands owning the parse call sites and what feeds `response` vs. `text`.
- [function] `reasons/derive.py:parse_proposals` — Read the parser body at line 377 to learn the exact `### DERIVE` / `### GATE` grammar, mode semantics, and backtick handling the tests exercise.
- [general] `parse-validate-apply-pipeline` — Trace how the line-1975 parse result flows through `validate_proposals` and `apply_proposals` imported at `cli.py:1967`.
- [function] `reasons/propose_update.py:parse_update_proposals` — Compare the JSON-array sibling parser to understand why the repo maintains two distinct proposal formats.
- [general] `reasons-lib-re-export-surface` — Audit `reasons_lib/` for star-import shims (like the one in `reasons_lib/propose_update.py`) that could re-export `parse_proposals` invisibly to a name-based grep.

## Beliefs

- `parse-proposals-has-single-definition` — `parse_proposals` is defined exactly once, at `reasons/derive.py:377`; every import in the repo resolves to `reasons.derive`.
- `parse-proposals-production-callers-live-in-cli` — The only production call sites are `reasons/cli.py:1770` and `reasons/cli.py:1975`; all other callers are in `tests/test_derive.py`.
- `proposals-serializer-produces-parseable-format` — The serializer documented at `reasons/derive.py:676` emits the `### DERIVE` / `### GATE` format specifically so `parse_proposals` can read it back, a round-trip pinned by tests at `tests/test_derive.py:555–590`.
- `parse-update-proposals-is-a-separate-parser` — `reasons/propose_update.py:parse_update_proposals` parses JSON arrays from LLM prose and neither calls nor depends on `parse_proposals`.
- `cli-composes-parse-validate-apply` — `reasons/cli.py:1967` imports `parse_proposals` alongside `validate_proposals` and `apply_proposals`, so the line-1975 call site is one stage of a parse → validate → apply pipeline.
