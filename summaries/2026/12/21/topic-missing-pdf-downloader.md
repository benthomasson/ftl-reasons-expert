---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Confirms there is no DOI/Elsevier/mirror code path; useful as a "not implemented" note for issue tracking.

# Finding: No DOI / Elsevier / Mirror Code Path Exists

The short version: this is a confirmed **negative result**. Four independent, case-insensitive greps over the codebase all returned zero matches, and the one search term that *did* hit ("research") turns out to be about something entirely unrelated. Anyone filing a feature request for DOI resolution, Elsevier/ScienceDirect metadata, or open-access mirror checking should know that this would be a from-scratch feature — there is no partial, hidden, or commented-out implementation to build on.

## The evidence: four empty searches

| Search | Pattern | Result |
|---|---|---|
| DOI | `[Dd][Oo][Ii]` | **0 matches** |
| Elsevier | `[Ee]lsevier` | **0 matches** |
| Mirror | `[Mm]irror` | **0 matches** |
| Scholarly APIs | `crossref\|unpaywall\|semanticscholar\|sciencedirect\|pubmed\|arxiv\|dx\.doi\|resolver` | **0 matches** |

These are substring, case-insensitive patterns, so they would have caught `doi.org`, `dx.doi.org`, `DOI`, "mirrors", ScienceDirect URLs, or a DOI *resolver* — including in comments, TODOs, or dead code. The docs grep (`[Dd][Oo][Ii]|[Mm]irror|[Ee]lsevier`) also returned zero, so the absence isn't documented anywhere either. The codebase isn't deferring this work with a stub; it simply has never touched it.

## The 47 "research" hits are a false friend

If you grep for "research" hoping to find citation lookups, you'll find 47 matches — but every one of them belongs to the **belief-repair triage system**, not scholarly retrieval:

- `reasons/repair.py:127` — `VALID_PATTERNS = {"search_and_link", "soften", "abandon", "research"}`. Here "research" is a triage outcome meaning "the claim is plausible but cannot be confirmed or denied from the available evidence" (`repair.py:99`).
- `reasons/repair.py:473–483` — the `elif pattern == "research":` branch prints a message, records `repair_research` and `repair_action` metadata via `api.set_metadata` (lines 478, 482), and sets `result["status"] = "needs_research"` (line 483). **It performs no external lookups of any kind** — it's pure bookkeeping that flags a belief for later human/LLM investigation.
- `tests/test_research.py:295–319` (`test_research_pattern`) confirms this: the test mocks the triage response and asserts only that the status is `needs_research` and the metadata (`repair_research`, `repair_action`) was written.
- The naming history compounds the confusion: the module was renamed research → repair (`reasons/cli.py:4286` — "repair (formerly research)"), with a deprecated CLI alias at `cli.py:4300` dispatched to `cmd_repair` at `cli.py:4463`, and module-level aliases `research_beliefs = repair_beliefs` (`repair.py:493`) and `research = repair` (`api.py:5568`).

So "research" in this codebase means *"I flagged this belief as unverified"*, never *"I fetched a paper."*

## The data model has no slot for citations either

`tests/test_source_type.py` shows provenance is tracked two ways, and neither accommodates scholarly sources:

1. **`source`** is free text — and every exercised value is a file path (`repo/api.py`, `repo/file.py`). Nothing validates or resolves it.
2. **`source_type`** is a closed enum: `code`, `document`, `self-description`, `derived` (`test_all_valid_types`). `api.add_node` raises `ValueError: Invalid source_type` for anything else (`test_invalid_type_raises`). There is no `paper`, `publication`, or `doi` type.

A DOI-backed citation feature would need to extend this enum, the `ValueError` validation, and the markdown round-trip grammar (`- Source type:` lines, exercised by `test_roundtrip_export_import`).

## What this means for issue tracking

- **"Not implemented" is accurate, not "undocumented."** No code, comment, TODO, or doc references these systems.
- **A natural hook already exists conceptually**: the `research` repair pattern (`repair.py:473–483`) is precisely the "this claim needs external evidence" state. An implementer could make that pattern actually fetch evidence instead of just setting `repair_action` metadata — but today it does nothing of the sort.
- **Search-term hazard**: anyone searching the repo or git history for "research" will hit the triage system and its rename history, not citation functionality.

## Caveats — what the observations don't prove

- The first three greps are explicitly scoped to Python files; the scholarly-API search's corpus isn't labeled, and the docs search covered only the three vendor terms. Dependency manifests (`requirements.txt`, lockfiles), shell scripts, and CI configs were not shown as scanned — an unused HTTP client dependency could exist, though the zero-match greps prove there are no call sites.
- The `search_and_link` pattern's implementation isn't in the observations. Its name *suggests* possible external retrieval — worth a direct read before claiming "no external I/O anywhere in repair." Given zero matches for every scholarly API, it presumably links beliefs within the network, but that's inference, not observation.

## Topics to Explore

- [file] `reasons/repair.py` — Read the full triage executor to see how `search_and_link` runs (the branch just before `research` at line 473); confirming it stays in-network would make the "no external I/O" claim airtight.
- [file] `tests/test_source_type.py` — Defines the closed `source_type` contract and the markdown export/import round-trip; any citation feature must extend this enum, the `ValueError` validation, and the `- Source type:` grammar.
- [function] `reasons/api.py:set_metadata` — The metadata write path the research pattern uses (`repair.py:478`, `:482`); a future citation-storage feature would likely reuse this mechanism for DOI/citation fields.
- [general] `dependency-inventory` — Check `requirements.txt`/lockfiles and non-Python configs for HTTP clients (requests, httpx); the greps covered source code, so an unused dependency wouldn't appear in these results.
- [general] `citation-resolution-design` — Sketch the from-scratch feature: new `source_type` values (e.g., `paper`), DOI validation for the free-text `source` field, external API clients (Crossref/Unpaywall), and whether the `research` repair pattern should trigger automated lookup rather than only flagging `needs_research`.

## Beliefs

- `doi-elsevier-mirror-identifiers-absent` — Case-insensitive searches for "doi", "elsevier", and "mirror" return zero matches across Python source and docs, so no code path — live, dead, or commented — references them.
- `scholarly-api-endpoints-absent` — No Python file references Crossref, Unpaywall, Semantic Scholar, ScienceDirect, PubMed, arXiv, or dx.doi/resolver endpoints.
- `repair-research-pattern-produces-needs-research-status` — The `research` branch in `reasons/repair.py:473–483` only writes `repair_research`/`repair_action` metadata and sets `status = "needs_research"`; it performs no external lookups.
- `add-node-rejects-source-type-outside-enum` — `api.add_node` raises `ValueError: Invalid source_type` for values outside {code, document, self-description, derived}, so the schema has no first-class representation for a paper or DOI source.
- `research-cli-alias-maps-to-repair` — The `research` CLI subcommand registered at `reasons/cli.py:4300` is a deprecated alias dispatched to `cmd_repair` (`cli.py:4463`), mirroring the module-level aliases at `repair.py:493` and `api.py:5568`.
