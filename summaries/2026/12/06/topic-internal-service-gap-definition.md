---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Clarify whether the gap means missing imports, missing dependency declarations, or missing deployment integration.

## Short answer

Based on the observations, **"gap" in this codebase does not mean missing imports, missing dependency declarations, or missing deployment integration.** It is a domain term from the Truth Maintenance System / argumentation model: a **logical/evidentiary gap in a justification chain** (a "missing-bridge" between subsystems that antecedents don't connect).

None of the three categories in your question match what the code actually calls a gap.

## Evidence

### 1. Every in-code "gap" match is domain vocabulary, not build/deploy terminology

- `reasons/review.py:77` — `"missing-bridge": gap between subsystems not connected by antecedents`
- `reasons/review.py:106` — `missing-bridge: gap between subsystems not connected by antecedents`
- `reasons/repair.py:36` — "Extract the missing piece — the gap between what the [claim asserts and evidence supports]"
- `reasons/repair.py:88` — "the justification chain has a gap that could be filled by finding an existing premise"
- `reasons/derive.py:47,58` — "gap" appears in the negative-claim vocabulary (bug / gap / issue / fragility)
- `reasons/api.py:4446,4470` — "gap" is listed alongside `'wrong', 'risk', 'lack', 'vulnerable'` as a **negative-claim marker** used for downstream triage, not for packaging.

The remaining `gap` hits are unrelated: `tests/test_backtracking.py` ("spectral gap"), `tests/test_research.py` ("gap" as a mock rationale string), `tests/test_roundtrip.py:228` ("pre-existing gap" in a docstring).

### 2. Missing imports — only one historical fix, nothing open

`CHANGELOG.md:91` records the only import-level issue: `- Missing `Path` import in cli.py `export-markdown``. That is a fixed item in the changelog, not a current gap. `reasons/cli.py:1172` still has `cmd_check_quotes`, and `reasons/api.py:2834` does `from .check_quotes import check_quotes as _check`, `reasons/api.py:2887` does `from .merkle import verify_all` — those imports resolve to real modules (`reasons/check_quotes.py`, `reasons/merkle.py`). The `reasons.*` imports scattered through `reasons/mcp_server.py:23`, `reasons/pg.py:943,1324` all target real modules in the tree. No open missing-import signal.

### 3. Missing dependency declarations — intentional, not a gap

`pyproject.toml:11` is `dependencies = []`, with optional extras for optional integrations:
- `pg = ["psycopg[binary]>=3.1"]`
- `cluster = ["sentence-transformers>=2.2", "scikit-learn>=1.2"]`
- `mcp = ["mcp>=1.0"]`
- `api`, `vertex`, `langfuse`, `openai`, `llm` — all extras too.

This is the standard "zero hard deps, feature-gated extras" packaging pattern. The only in-code "missing deps" language is `reasons/import_beliefs.py:201,217-218` — `Iterative topological sort (handles missing deps gracefully)` / `remaining claims have circular deps or missing deps` — which refers to **missing antecedent nodes in the belief graph**, not missing packages in `pyproject.toml`.

### 4. Missing deployment integration — only `tests.yml` exists, but nothing labels that a "gap"

`list_workflows` shows a single file: `.github/workflows/tests.yml`. There is no publish/release/deploy workflow. That is a real gap *if* your question is strictly about deployment automation. But note:
- `pyproject.toml` correctly declares `[project.scripts]` (`reasons = "reasons.cli:main"`, `reasons-mcp = "reasons.mcp_server:main"`), so the installable entry points are wired.
- `README.md` documents `pip install ftl-reasons` / `uv tool install ftl-reasons` / `uvx ftl-reasons`, implying PyPI publishing is intended.
- Nothing in the observations describes deployment as a "gap" — the word is never used that way in the repo.

## Verdict

Given the evidence in front of us:

- **Missing imports:** No current gap. Only the fixed historical item at `CHANGELOG.md:91`.
- **Missing dependency declarations:** Not a gap — deliberate `dependencies = []` + extras design in `pyproject.toml`.
- **Missing deployment integration:** Possibly a real workflow-level gap (`tests.yml` is the only workflow), but the observations don't show anything in code calling this a "gap," and packaging config is present.
- **What "gap" actually means here:** A **domain-level, justification-chain gap** (`missing-bridge`, "gap between subsystems not connected by antecedents", "negative claim marker"), used by `reasons/review.py`, `reasons/repair.py`, `reasons/derive.py`, and `reasons/api.py`.

If your colleague was told "there's a gap" in a code-review or triage context, the most likely intended meaning is the review/repair concept, i.e. an **evidentiary gap that could be closed by linking existing premises or adding a bridge justification** — not an import/dependency/deploy problem.

If you actually need to resolve an import/dependency/deploy question, the observations don't include a failing CI run, a `pip install` error, or a missing import error message; those would need to be gathered next.

## Topics to Explore

- [file] `pyproject.toml` — Confirms `dependencies = []` with named optional extras (`pg`, `mcp`, `cluster`, `api`, `vertex`, `langfuse`, `openai`, `llm`); the source of the packaging model
- [file] `reasons/review.py` — Defines `missing-bridge` as the intended meaning of "gap" in this codebase (lines 77 and 106)
- [function] `reasons/repair.py:extract_gap` — Implements the "extract the missing piece" logic for justification-chain gaps
- [file] `.github/workflows/tests.yml` — The only workflow present; confirms there is no publish/release/deploy automation to compare against
- [file] `reasons/import_beliefs.py` — Lines 201–218 show "missing deps" is about belief-graph nodes, not Python packages

## Beliefs

- `gap-is-evidentiary-claim` — "gap" in this repo means an evidentiary/justification gap (`missing-bridge`), not an import, dependency, or deploy problem.
- `pyproject-declares-no-runtime-dependencies` — `pyproject.toml:11` declares `dependencies = []` and gates optional integrations behind named `[project.optional-dependencies]` extras.
- `import-beliefs-missing-deps-are-graph-nodes` — `reasons/import_beliefs.py:201,217-218` uses "missing deps" for missing antecedent nodes in the belief graph, not missing Python packages.
- `reasons-lib-is-a-backwards-compat-shim` — Every `reasons_lib/*.py` module is a one-line `from reasons.X import *` shim (e.g. `reasons_lib/__init__.py:2`, `reasons_lib/cli.py:2`); the canonical package is `reasons`.
- `only-tests-workflow-present` — `.github/workflows/` contains only `tests.yml`; no publish, release, or deploy workflow exists in the repository.
