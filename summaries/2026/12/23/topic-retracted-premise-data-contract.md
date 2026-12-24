---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Cross-layer contract between metadata writers, API record assembly, and report rendering.

# Cross-Layer Contract: Metadata Writers → API Record Assembly → Report Rendering

**Evidence caveat up front:** we never read a single implementation file. All four `reasons_lib/*.py` files we opened are 3-line re-export shims, and both caller searches returned zero matches even though the test files we *did* read import those modules directly. Everything below is therefore reconstructed from the contract tests (`tests/test_api.py`, `tests/test_report_belief.py`) — which is legitimate, since these tests are the executable spec — but implementation details are **inferred** and flagged as such. Line numbers follow the tool's 0-indexed reads; later `test_api.py` references may drift by ±2.

## 0. Package layout: `reasons_lib` is a façade

All four observed files share one pattern:

```python
# reasons_lib/report_belief.py — same shape for metadata.py, api.py, report_gated.py
"""Backwards-compatibility shim — use ``from reasons.report_belief`` instead."""
from reasons.report_belief import *  # noqa: F401,F403
```

The canonical code lives in the `reasons/` package, and every test confirms it: `from reasons import api` (tests/test_api.py:6), `from reasons.report_belief import _build_structured_report` (tests/test_report_belief.py:11), `from reasons.cli import main` (:12), `from reasons.storage import Storage` (tests/test_api.py:106). Nothing observed imports `reasons_lib`. The contract lives in `reasons/*`; the shims only keep old import paths alive.

Note on the searches: `find_report_render_callers` (`report_belief|report_gated`) found 0 matches, yet `report_belief` appears dozens of times in tests/test_report_belief.py alone. Those searches were evidently scoped to a corpus excluding the tests (or mis-scoped) — don't conclude "no callers." The tests themselves prove `reasons.cli` is a caller.

## 1. Layer 1 — Metadata writers

Two distinct metadata channels feed the reports:

**(a) Node-level provenance, written through the API.** `api.add_node` accepts free-form `source=` and `label=` strings (tests/test_api.py:141 `source="repo:file.py"`; ≈:293 `label="WARNING"`), and `api.show_node` round-trips `source` (tests/test_api.py:145). The report renders these verbatim ("chem.md" is asserted in report output, tests/test_report_belief.py:59). The contract is "opaque string in, opaque string out" — no structure is imposed at this layer.

**(b) The external sources database.** `api.report_belief` takes an optional `sources_db=` path to a *separate* SQLite file whose schema the test hand-builds (tests/test_report_belief.py:170–173):

```sql
CREATE TABLE chunks (id INTEGER PRIMARY KEY, text TEXT, cluster TEXT, filename TEXT, section TEXT);
CREATE VIRTUAL TABLE chunks_fts USING fts5(text, content=chunks, content_rowid=id);
-- then, critically, two separate inserts:
INSERT INTO chunks VALUES (1, 'PostgreSQL is …', '', 'arch.md', 'Storage Layer');
INSERT INTO chunks_fts(rowid, text) VALUES (1, 'PostgreSQL is …');
```

Two writer obligations fall out of this:

1. **Manual FTS sync.** `chunks_fts` is FTS5 *external-content* mode — the index is not auto-populated. A writer that inserts into `chunks` without the matching `chunks_fts` row produces a chunk that evidence lookup silently never finds.
2. **`cluster` is carried but never asserted in reports.** Chunk dicts include `"cluster": ""` (tests/test_report_belief.py:74), but no report assertion mentions it — presumably other consumers use it. The report depends only on `filename`, `section`, `text`.

**The biggest gap:** `reasons/metadata.py` demonstrably exists (its shim was read) but its contents weren't observed — it's the natural home of this writer (or the schema constants), and we can't confirm which. Relatedly, the *main* reasons DB has its own FTS index over node text (`_fts_search`, imported from `reasons.api` in `TestFtsSearch`), and `test_store_with_old_fts_table_is_migrated` (tests/test_api.py:≈347, truncated) shows the reader migrates stores written with an older FTS schema — writer/reader versions have already diverged once.

## 2. Layer 2 — API record assembly (`api.report_belief`)

External contract, from tests/test_report_belief.py:138–187:

- Signature: `report_belief(node_id, sources_db=None, db_path=None)` (call sites :147, :163, :177).
- **Errors:** raises `KeyError` on unknown node ids (:186–187) — same convention as `show_node` (tests/test_api.py:150) and `retract_node` (:67). No custom exception type.
- **Returns:** `{"premise_count": int, "report": str}` (:149, :160, :179–180); `report` is the finished Markdown.

Its internal job is to build the five-argument bundle the renderer consumes. Mapping each argument to its likely producer (inference — the implementation was not read):

| Renderer argument | Shape (pinned by tests) | Likely producer |
|---|---|---|
| `node_detail` | `{"text", "truth_value"}` (:34) | a `show_node`-style read of the target node |
| `explain_steps` | `[{"node", "truth_value", "reason"} + optional {"antecedents", "label", "outlist"}]` (:36–40, :123–126) | `explain_node()["steps"]` verbatim — same keys asserted in tests/test_api.py:159, :165–167 |
| `premises_data` | `[{"id", "text", "truth_value", "source"}]` (:42–47) | steps with `reason == "premise"`, enriched per-node (`source` from layer 1a metadata) |
| `source_chunks` | `{premise_id: [{"filename", "section", "text", "cluster"}]}` (:71–76) | FTS queries against the sources DB; empty unless `sources_db` is passed |

Two subtleties worth internalizing:

- **Premise selection is an assembly-time decision.** In `test_no_premises` (tests/test_report_belief.py:87–99) the steps *include* a `reason: "premise"` step, yet `premises_data=[]` and the renderer prints "Root Premises (0)" / "No root premises found." The renderer does not re-derive premises from steps — it formats whatever it's handed, so `premise_count` reflects `premises_data`. (Corroborating: `test_premise_report` :154–161 — a node that *is* a premise reports `premise_count == 1`, i.e. itself.)
- **The evidence join is best-effort.** The sources-DB test asserts `"Source Evidence:" in result["report"] or "PostgreSQL" in result["report"]` (:180) — a disjunction. The author hedged: matching premise text to chunks via stemmed FTS can miss, and an evidence-free report is a normal outcome, not an error.

The `reason` strings flowing through `explain_steps` form a de facto enum: `"premise"`, `"SL justification valid"`, `"SL justification invalid"`, `"all justifications invalid"` (asserted exactly), plus circular-detection text pinned only by substring (`assert any("circular" in r ...)`, tests/test_api.py:178). If the assembler filters on `reason == "premise"`, that string literal is load-bearing across layers.

## 3. Layer 3 — Report rendering (`_build_structured_report`)

`reasons/report_belief.py:_build_structured_report(node_id, node_detail, explain_steps, premises_data, source_chunks={})` → Markdown string (:49–52). The key architectural fact: **it is a pure function over plain dicts.** The entire `TestBuildStructuredReport` class (:31–135) drives it with hand-built inputs and no database. That purity is the seam that makes this contract testable both end-to-end and layer-by-layer.

Output contract, as pinned by assertions:

- Title: ``# Belief Report: `<node_id>` `` (:54)
- Node text plus a `status: IN`/`status: OUT` line (:117) and `[-]` markers on OUT steps (:118)
- `Root Premises (N)` heading (:60), `No root premises found.` fallback (:98–99)
- Per premise: backticked id, text, and its `source` string (:56–59)
- Per premise with chunks: a `Source Evidence:` section formatted `filename > section` followed by chunk text (:83–85)
- Invalid/gated steps render their `outlist` with backticked blocker ids (:134–135)

The renderer must tolerate **absent optional keys**: premise steps carry no `antecedents`/`label`/`outlist` (:39–40); premises may have empty `source` (:112). The rule is "absent key ⇒ omit the line," not "absent key ⇒ error."

A sibling renderer, `reasons/report_gated.py`, exists (shim observed) but is otherwise unobserved — presumably a gated-belief variant, given the `outlist`/`label` machinery already visible here.

## 4. Delivery — the CLI

`reasons.cli.main()` handles `reasons report <id> [--db path] [-o file]` (tests/test_report_belief.py:190–221, via the `run_cli` helper at :15–28). It's a thin adapter: call `api.report_belief`, then print `result["report"]` to stdout (:202–207) or write it to the `-o` file (:209–221) — same Markdown either way, exit code 0. **Not covered by any observed test:** what the CLI does with the API's `KeyError` for a missing node. Only the API-level failure is pinned (:186–187).

## 5. The contract on one page

```
sources-DB writer                 node-metadata writer
(chunks + chunks_fts,             (api.add_node source=/label=,
 FTS index manually synced)        free-form strings)
        │                                 │
        └────────────────┬────────────────┘
                         ▼
  api.report_belief(node_id, sources_db?, db_path?)   ← only layer touching both DBs
  ├─ node read        → node_detail  {text, truth_value}
  ├─ explain_node()   → explain_steps [{node, truth_value, reason, …}]
  ├─ premise filter   → premises_data [{id, text, truth_value, source}]
  └─ FTS vs sources   → source_chunks {premise_id: [{filename, section, text, cluster}]}
                         ▼
  _build_structured_report(...) → Markdown            ← pure, DB-free
                         ▼
  reasons.cli main → stdout | -o file
```

The load-bearing pieces: (1) the sources-DB schema plus the manual FTS-sync obligation, (2) the step-dict shape shared between `explain_node` and the renderer, (3) premise selection happening at assembly time, (4) renderer tolerance for missing optional keys, (5) `KeyError` as the uniform missing-node signal.

## What the observations cannot establish

- `reasons/metadata.py`'s contents — unknown whether it's the sources-DB writer, schema definitions, or something else.
- `api.report_belief`'s implementation — the premise-selection rule and the exact FTS query against `chunks_fts` are inferred from test shapes only.
- `_build_structured_report`'s implementation — exact Markdown templates; handling of `label` and `cluster`.
- `reasons/report_gated.py` — exists, unobserved.
- CLI error mapping (`KeyError` → exit code / stderr).
- The caller searches contradict the observed test imports and cannot be trusted as evidence about the caller graph.

---

## Topics to Explore

- [function] `reasons/api.py:report_belief` — The assembler itself; confirm the premise-selection rule (steps with `reason == "premise"`?) and the exact FTS query run against `chunks_fts`, both currently inferred from test shapes.
- [function] `reasons/report_belief.py:_build_structured_report` — The renderer implementation; verify the Markdown templates, whether `label` and `cluster` are rendered or ignored, and how missing optional keys are handled.
- [file] `reasons/metadata.py` — The module behind the `reasons_lib/metadata.py` shim; the most likely home of the sources-DB writer or schema definitions, and the single biggest gap in these observations.
- [file] `reasons/report_gated.py` — Sibling renderer for gated beliefs; check whether it shares the step-dict contract and `outlist` rendering with `report_belief` or duplicates them.
- [general] `fts-schema-migration` — `test_store_with_old_fts_table_is_migrated` (tests/test_api.py:≈347) shows the main DB's FTS schema has versioned; understand the migration path and whether the sources DB needs an equivalent.

## Beliefs

- `explain-node-steps-map-to-report-input` — The dict shape of `api.explain_node()["steps"]` (`node`, `truth_value`, `reason`, plus optional `antecedents`, `label`, `outlist`) is identical to the `explain_steps` argument `_build_structured_report` consumes.
- `report-belief-produces-premise-count-and-markdown` — `api.report_belief(node_id, sources_db=None, db_path=None)` returns `{"premise_count": int, "report": str}`, where `report` is the complete Markdown document.
- `missing-node-raises-keyerror` — `api.show_node`, `api.retract_node`, and `api.report_belief` signal unknown node ids by raising `KeyError`, not a custom exception.
- `sources-db-fts-requires-manual-sync` — The sources DB contract is `chunks(id, text, cluster, filename, section)` plus an external-content FTS5 index `chunks_fts`; rows inserted into `chunks` without a matching `chunks_fts` insert are invisible to evidence lookup.
- `build-structured-report-requires-no-database` — `_build_structured_report` is a pure dict-in/Markdown-out function; all storage and FTS access happens upstream in `api.report_belief`.
