---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Once candidate headers and constants are located, compare their numeric values manually or with a small script.

# "Compare their numeric values, manually or with a small script" — mapping this step onto `reasons`

**Start with the honest part:** this sentence reads like a step from a generic code-audit playbook — "you've located multiple candidate definitions of the same quantity (a header field, a constant); now check they agree, because divergence signals version mismatches, stale docs, or duplicated magic numbers." Nothing in this repo uses that language: the greps for `numeric` and `small script` in docs return **zero matches**, and CLAUDE.md describes no such workflow. This is a Doyle-style truth-maintenance system, not a protocol or file-format implementation.

What the observations *do* give us is a precise map of what each word actually attaches to here, one genuine in-repo analog, and a clear list of what's missing before you could perform the step.

## What "header" names here — three senses, none numeric

| Sense | Evidence | Numeric content? |
|---|---|---|
| HTTP headers | `reasons/hf.py:71–75` (builds `Authorization: Bearer`; inline dicts at 110, 150); `reasons/mind_service.py:35, 67` | No — tokens |
| Markdown claim/report headers | `reasons/import_beliefs.py:74` (`### claim-id [STATUS] TYPE`); `reasons/ask.py:261–264`; `reasons/report_belief.py:102–106, 160–164`; `reasons/contradictions.py:113–118, 159, 175, 231, 251` (a `header_written` bool guarding plan output) | No — IDs and IN/OUT status |
| LLM response headers | `reasons/derive.py:421–423` — classifies a chunk by sniffing a ±30-char window (`max(0, match.start() - 30):match.start() + 30`) for the literal string `"GATE"` | Only incidentally — the `30` window size, feeding a substring test |

The only number adjacent to a "header" anywhere in the grep results is that `30`. So the phrase's presumed object — headers carrying comparable numeric values — doesn't exist in this repo.

## What "constant" names here — three, visible only through their tests

The grep for `constant` hits production code **zero** times; all three hits are in tests:

- `tests/test_hf_default_org.py:66` — `test_default_org_constant`, pinning a default Hugging Face org (presumably defined in `reasons/hf.py`)
- `tests/test_metadata_extended.py:50` — `test_schema_version_constant`, the only candidate for a genuinely **numeric** constant with something to compare against
- `tests/test_embeddings.py:26` — a mock-embedding docstring ("counts of vocabulary words plus a constant")

None of the definitions themselves were captured. That's gap #1.

## What "candidate" names here — domain vocabulary, 184 hits

In this repo "candidate" is TMS jargon, not audit jargon:

| Location | What the candidate is | Comparison actually performed |
|---|---|---|
| `reasons/network.py:361–378` | nodes considered for retraction | **numeric** — sorted by `entrenchment` (line 377) |
| `reasons/network.py:423–425` | candidate victims | **numeric** — sorted by dependent count |
| `reasons/network.py:855–861` | justifications | boolean — `_justification_valid(candidate)` |
| `reasons/repair.py:181–200, 322–332` | IN premises an LLM matches against a smuggled claim | semantic (LLM), then membership vs `valid_ids` (line 200) |
| `reasons/mcp_server.py:36–38` | `reasons.db` file paths | existence — `os.path.exists(candidate)` |
| `reasons/llm.py:144` | a key in a token-usage dict | **numeric** — `output_tokens += tokens.get("candidates", 0)` |

## The one genuine analog: numeric comparison of candidates in backtracking

`reasons/network.py` is the only place the codebase literally compares numeric values across candidates, in two spots:

- **Lines 361–378** — candidates collected as dicts, each scored with an `entrenchment` field, then `candidates.sort(key=lambda c: c["entrenchment"])` at 377. This is almost certainly `find_culprits` or its helper (CLAUDE.md describes `tests/test_backtracking.py` as covering "Trace, find_culprits, entrenchment") — verify by opening the file. Ascending sort plus CLAUDE.md's note that "entrenchment scoring protects evidence over speculation" tells you the least-entrenched candidate is retracted first.
- **Lines 423–425** — victim selection: `candidates = [(nid, len(self.nodes[nid].dependents)) for nid in node_ids]`, sorted by count, `victim_id = candidates[0][0]`. The candidate with the *fewest* dependents loses.

To reproduce or audit these comparisons:

- **Manually** — `uv run reasons nogood A B` (triggers backtracking per CLAUDE.md's command list), cross-checked with `uv run reasons explain NODE` / `trace NODE`.
- **Small script** — `reasons/api.py` is the functional API that "returns dicts, for CLI + LangGraph" (CLAUDE.md), so a few lines can pull the same candidate records and print scores side by side.

One subtlety worth knowing while comparing: `network.py:855–861` contains **two** justification-selection loops — one forward (855–857), one `reversed(...)` (859–861) — each taking the first valid candidate. When multiple justifications are simultaneously valid, which one "wins" depends on iteration direction. If you're comparing why a node is supported by justification A rather than B, that's where to look.

Also: before hand-rolling any comparison, check whether tooling already exists. CLAUDE.md lists `uv run reasons check-stale` (source-hash comparison) and `uv run reasons check-integrity` (Merkle verification) — for hash- or staleness-type values, the repo has already automated the "compare" step.

## The most literal reading: constant vs. database header

Taking the sentence at face value — a **constant** in code vs. a numeric value in a **header** — the schema version is the only plausible pairing. SQLite has exactly such a field: `PRAGMA user_version` (bytes 60–64 of the file header). If `storage.py` writes the schema version there, the sentence's check becomes literally:

```python
import sqlite3
from reasons import storage  # exact import TBD — storage.py was never read

stored = sqlite3.connect("reasons.db").execute("PRAGMA user_version").fetchone()[0]
print(f"code={storage.SCHEMA_VERSION} db={stored}")  # equal → compatible
```

This is a hypothesis, clearly flagged: neither `storage.py` nor the constant's definition site appears in the observations. `tests/test_metadata_extended.py:50` is the thread to pull — the test will show the import path and the expected value.

## What the observations can't answer

1. **`.claude/skills/reasons/SKILL.md` was listed but never read.** If this sentence originates from a repo-specific checklist, that's where it lives — and we can't tell whether the doc greps (`numeric`, `small script` → 0 hits) covered it.
2. **The constant definitions.** `storage.py`, the metadata module implied by `test_metadata_extended.py`, and the default org in `hf.py` are all outside the observations.
3. **The method names owning `network.py:361–378` and `423–425`** — inferred from CLAUDE.md's test descriptions, not observed.
4. **Doc drift will sabotage the "locate" step.** CLAUDE.md's project structure lists ten `reasons/` modules, but the greps surface at least nine more — `llm.py`, `mcp_server.py`, `repair.py`, `ask.py`, `contradictions.py`, `derive.py`, `hf.py`, `mind_service.py`, `report_belief.py` — plus three test files (`test_hf_default_org.py`, `test_metadata_extended.py`, `test_embeddings.py`). Locating candidates via the documented structure will silently miss them; grep is the reliable locator in this repo.

## Topics to Explore

- [file] `.claude/skills/reasons/SKILL.md` — The one repo document not yet read; the most likely source of this checklist sentence and any repo-specific meaning of "candidate headers and constants."
- [file] `reasons/network.py` — Lines ~355–430 hold the entrenchment scoring (361–378) and victim selection (423–425), the only implemented numeric comparison over candidates; confirm the owning method names.
- [file] `reasons/storage.py` — Establish where the schema-version constant lives and whether it's persisted via `PRAGMA user_version` or a metadata table; this determines whether the "constant vs. header" reading is literal here.
- [file] `tests/test_metadata_extended.py` — `test_schema_version_constant` (line 50) pins the constant's expected value and import path; follow it to the definition.
- [general] `claudemd-drift` — Quantify documentation drift: nine `reasons/` modules and three test files exist that CLAUDE.md's structure omits; deciding whether to trust or repair the doc is itself a locate-and-compare exercise.

## Beliefs

- `network-backtracking-sorts-candidates-by-entrenchment` — In `reasons/network.py`, backtracking builds candidate records each carrying a numeric `entrenchment` field (lines 361–376) and returns them sorted ascending (lines 377–378), so the least-entrenched candidate is retracted first.
- `network-victim-selection-picks-min-dependent-count` — `reasons/network.py:423–425` selects the retraction victim by sorting `(node_id, dependent_count)` pairs ascending and choosing `candidates[0][0]` — the candidate with the fewest dependents.
- `claudemd-structure-is-incomplete` — CLAUDE.md's project-structure listing omits at least nine `reasons/` modules (`llm.py`, `ask.py`, `derive.py`, `repair.py`, `contradictions.py`, `hf.py`, `mind_service.py`, `report_belief.py`, `mcp_server.py`) and three test files that exist in the codebase.
- `llm-token-accounting-tolerates-missing-candidates-key` — `reasons/llm.py:144` accumulates usage via `tokens.get("candidates", 0)`, so token accounting never raises when a response omits the candidates field.
- `test-metadata-extended-pins-schema-version-constant` — `tests/test_metadata_extended.py:50` defines `test_schema_version_constant`, implying a schema-version constant exists in production code whose definition site and value are absent from the observations.
