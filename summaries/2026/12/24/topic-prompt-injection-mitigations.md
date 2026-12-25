---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Compare patterns like randomized delimiters, untrusted-content tags, instruction hierarchy, and post-hoc validation.

# Comparing Injection-Defense Patterns in This Codebase

The four patterns you're asking about are all answers to the same problem — "the model's context contains content I didn't write" — but they differ in *where* they sit and *what they trust*:

| Pattern | Side | Trust assumption | Failure mode |
|---|---|---|---|
| **Randomized delimiters** | Input | Content can't forge a boundary it couldn't predict | Model still *obeys* injected instructions inside the sandbox |
| **Untrusted-content tags** | Input | Model respects the semantic label | Tags are predictable and forgeable; model can ignore them |
| **Instruction hierarchy** | Prompt | Model honors declared precedence among instruction sources | Jailbreaks, priority confusion — pure model compliance |
| **Post-hoc validation** | Output | Don't prevent bad output; verify it against ground truth | Only covers mechanically checkable claims; detects after the fact |

The first three are *probabilistic mitigations that live inside the model's context window*. The fourth is *deterministic verification that lives outside it*. That distinction drives everything below.

*(Line numbers below are 1-indexed approximations from the 250-line excerpt of `check_quotes.py`.)*

## What the observations actually show

### Randomized delimiters — absent

The search for `random|uuid|nonce|secrets` returned **zero matches**. The only delimiters in evidence are the *fixed* typographic marks in `reasons/check_quotes.py`'s `_PAIRS` dict (~line 54): `«` → `»` and `“` → `”`. And they aren't used to fence untrusted input — they're used to *extract claims from* belief text for verification.

There is, however, something conceptually adjacent worth noting. Instead of making delimiters unguessable, `check_quotes.py` makes them *unambiguous*: the pairing grammar in the module docstring (lines 7–20) guarantees every input has exactly one parse. Typographic spans are found first (`_typographic_spans`, ~line 89), straight quotes pair only outside them (`_straight_spans`, ~line 116), and context rules (`_can_open`/`_can_close`, ~lines 104–113) ensure a straight-quote span "can neither swallow nor hide a typographic quotation" (docstring line 13), while inch marks in `12" ruler` and dangling quotes "are ignored and shift no other pairing" (line 20). Randomized delimiters make forgery *improbable*; this grammar makes forgery *well-defined*. It's the parser-side cousin of the same concern.

### Untrusted-content tags — absent

The search for `untrusted|delimiter|injection|inject` returned **zero matches**. No tagging convention, no `<untrusted>` framing, nothing in CLAUDE.md's design notes.

### Instruction hierarchy — unverifiable from these observations

This is the big gap. The reads landed on the backwards-compat shims: `reasons_lib/llm.py`, `reasons_lib/ask.py`, and `reasons_lib/mcp_server.py` are each **3 lines** — a docstring plus `from reasons.X import *`. The actual prompt assembly lives in `reasons/llm.py`, `reasons/ask.py`, and `reasons/mcp_server.py`, none of which were read. CLAUDE.md's project-structure listing doesn't even mention these modules (nor `check_quotes.py`), so the doc won't answer it either — it's likely stale relative to these newer files.

The one hint that model-facing text is taken seriously: CLAUDE.md records that the tool was renamed from `rms` to `reasons` because an ablation showed "rms" cost 5pp of accuracy (root-mean-square beats reason-maintenance-system in the prior). That's an empirically-tuned, model-surface-aware culture — but we can't confirm hierarchy language without the prompts.

### Post-hoc validation — the load-bearing pattern

`reasons/check_quotes.py` (417 lines; first 250 read) is a fully deterministic verifier. The docstring's opening claim: **"A literal check, with no model"** (line 3). Its defense-relevant machinery:

- **Extraction** — `extract_quotations` (~line 131) pulls quoted spans using the disambiguation grammar above; only the outermost typographic quotation is checked, and straight quotes inside it are literal characters that must stand in the source verbatim.
- **Anti-substring matching** — `CollapsedText.find` (~line 200) enforces word boundaries: if a piece begins/ends with an alphanumeric, the source may not have an alphanumeric adjacent to the match. A fabricated quote can't pass by matching inside a longer word.
- **Ordered ellipsis pieces** — `split_pieces` (~line 151) plus `CollapsedText.find_sequence` (~line 231) require each elided piece to appear *after* the previous one, so `“a… b”` can't be satisfied by finding `b` first.
- **Provenance grading, not just existence** — the four statuses (~lines 44–47): `FOUND` (within pinned lines), `FOUND ELSEWHERE` (in the file, outside the pinned lines), `MISSING` (nowhere), `UNRESOLVED` (no source resolves to a file). `split_source_lines` (~line 171) parses trailing `:12-40` ranges, so *misattribution* is distinguished from *fabrication* — a distinction the other three patterns can't make at all.

And it's layered with sibling validators per CLAUDE.md: `check_stale.py` (source-hash drift), `merkle.py` (per-justification hashes detecting text mutations), exposed via `check-stale`, `check-integrity`, and `backfill-hashes` CLI commands.

## Why post-hoc fits this system

This is a Doyle-style truth maintenance system: a belief is only as good as its evidence chain, and "does this quotation literally stand in that file?" is decidable without a model. Post-hoc validation is the only one of the four patterns robust to *any cause* of bad output — injection, hallucination, and transcription error all fail the same literal check. It protects **artifact integrity** rather than **agent behavior**, which is exactly what a belief store needs.

The converse is also the caveat: the input-side patterns protect *what the model does next* (e.g., an MCP tool result steering a justification). Post-hoc quote checking can't see that. If `reasons/mcp_server.py` feeds file contents into prompts without any delimiter/tag/hierarchy treatment, then quote verification is the *only* injection backstop in the system — and it only covers quoted spans.

## Scope limits of the implemented pattern

- Only quotations ≥ `DEFAULT_MIN_LENGTH = 12` (~line 51) collapsed characters are checked; shorter quotes and short ellipsis pieces are silently dropped.
- It verifies *presence*, not *interpretation* — a belief can quote accurately and still mischaracterize the source.
- `UNRESOLVED` is a give-up state, gated by `resolve_source_path` from `check_stale.py` (imported at ~line 41).
- `_RANK` (~line 62) ranks FOUND < FOUND ELSEWHERE < MISSING and omits UNRESOLVED — presumably aggregation logic in the unread lines 251–417, where `_FileIndex` and the status-emitting entry point live.

## What the observations couldn't see

To complete the comparison, we'd need: the real `reasons/llm.py` prompt construction, `reasons/ask.py`, `reasons/mcp_server.py` (the likely untrusted-content channel), lines 250–417 of `check_quotes.py`, and `check_stale.py:resolve_source_path`. Also notable: CLAUDE.md's test list has no `test_check_quotes.py`, so either the doc is stale or the checker is untested.

---

## Topics to Explore

- [file] `reasons/llm.py` — The actual prompt-construction module behind the shim; the only place instruction-hierarchy language or untrusted-content wrapping could exist.
- [file] `reasons/mcp_server.py` — MCP tool results are the classic untrusted-content channel; check how file contents are framed before reaching the model, since post-hoc quote checking may be the only injection backstop.
- [file] `reasons/check_quotes.py` — Lines 251–417 hold `_FileIndex` and the status-emitting logic, including how `_RANK` aggregates per-quotation results into a node-level verdict.
- [function] `reasons/check_stale.py:resolve_source_path` — Determines when the quote checker reports UNRESOLVED vs. MISSING; the bridge between a belief's source string and a file on disk.
- [general] `prompt-injection-defense-layering` — How randomized delimiters, tags, hierarchy, and post-hoc checks compose in mature LLM pipelines, and which layer covers which failure mode.

## Beliefs

- `check-quotes-is-model-free` — `reasons/check_quotes.py` verifies quotations with no model in the loop; its docstring opens "A literal check, with no model," and the excerpt imports only stdlib modules plus `resolve_source_path` and `Network`.
- `codebase-lacks-input-side-injection-markers` — Searches for `untrusted|delimiter|injection|inject` and `random|uuid|nonce|secrets` both returned zero matches, so neither randomized delimiters nor untrusted-content tags appear in the codebase as observed.
- `reasons-lib-modules-re-export-reasons-modules` — `reasons_lib/llm.py`, `reasons_lib/ask.py`, and `reasons_lib/mcp_server.py` are 3-line shims whose only logic is `from reasons.X import *`; all implementation lives under `reasons/`.
- `pinned-line-ranges-enable-found-elsewhere` — `split_source_lines` parses trailing `:first-last` suffixes on source paths, letting the checker report FOUND ELSEWHERE (present in file, outside pinned lines) rather than conflating misattribution with fabrication.
- `min-length-skips-short-quotations` — With `DEFAULT_MIN_LENGTH = 12`, `extract_quotations` drops quotes shorter than 12 collapsed characters and `split_pieces` drops short ellipsis pieces, so brief fabricated quotes are never validated.
