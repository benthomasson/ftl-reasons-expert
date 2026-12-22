---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Verify that `reasons export` (JSON) and `reasons export-markdown` describe the same network so schema drift between the two is caught

# Verifying JSON ↔ Markdown Export Parity

## The task in one sentence

`reasons export` (JSON, documented at `CLAUDE.md:72`) and `reasons export-markdown` (beliefs.md, `CLAUDE.md:73`) are two **independent, hand-written serializers over the same `Network` object**. The verification task is to add a test that builds one network, runs both exports, and asserts they carry identical information — so that adding or changing a field in one exporter without the other fails CI instead of shipping silently.

## What the observations establish

### The markdown side is fully mapped

- The real implementation is `reasons/export_markdown.py`. `reasons_lib/export_markdown.py` is a 3-line backwards-compatibility shim whose entire behavior is `from reasons.export_markdown import *` — its own docstring says "use `from reasons.export_markdown` instead" (consistent with `CLAUDE.md:35`).
- The exporter consumes a `Network` plus `build_meta` from `metadata`, and its output schema is well-characterized by `tests/test_export_markdown.py` (131 lines):
  - Sections: `# Belief Registry`, `## Claims`, `## Nogoods` (nogood IDs like `nogood-a-b` derived from member IDs).
  - Node headers: `### <id> [IN|OUT|STALE] <TYPE>`, where TYPE is `OBSERVATION`/`DERIVED` or a `beliefs_type` override (`WARNING` in `test_beliefs_type_preserved`).
  - Bullet fields: `Source`, `Source hash`, `Source URL`, `Date`, `Accepted PR`, `Depends on` (antecedents), `Unless` (plain outlist blockers), `Defeated by` (outlist entries whose nodes carry `defeater_type`/`defeat_reason_type` metadata), `Stale reason`, `Superseded by`.
  - Presentation rules: IN nodes sort before OUT (`test_in_before_out`); fields are **omitted when empty** (`test_source_url_omitted_when_empty`, `test_accepted_pr_omitted_when_empty`); a pure-defeater outlist renders no `Unless` line (`test_defeater_in_outlist`).
- Markdown fidelity is policed by `tests/test_roundtrip.py` (277 lines): `export_markdown` → `import_into_network` → assert fields survive. Note the historical pattern: `TestSourceUrlRoundTrip` and `TestAcceptedPrRoundTrip` each ship a three-test suite (export-includes / round-trips / omitted-when-empty) — evidence that fields have been added incrementally, with tests following the markdown path only.

### The JSON side is a blank spot

The search for `def .*export` returned **zero matches**, and the CLI-wiring search for `export` also returned **zero matches** — yet `CLAUDE.md:72` documents `uv run reasons export # JSON export`. We therefore do not know the JSON export's function name, module, output shape, or whether it even emits justifications, nogoods, or computed IN/OUT status. (Inference: the CLI uses `cmd_*` handlers — `tests/test_roundtrip.py` imports `from reasons.cli import cmd_show` — so `cmd_export`/`cmd_export_markdown` almost certainly exist in `reasons/cli.py`; the zero-match searches likely had a scoping or regex problem rather than the commands being absent.)

### Nothing currently cross-checks the two formats

- `tests/test_export_markdown.py` asserts markdown strings only.
- `tests/test_roundtrip.py` asserts markdown ↔ importer fidelity only.
- No test compares the two exports against each other. That is the gap this task closes.

## Why drift slips through today

When a field is added to the node model (as `source_url` and `accepted_pr` clearly were), a developer must update four surfaces: markdown exporter, markdown importer, JSON exporter, and the `Storage` SQLite mapping (a *third* serializer, exercised by `_load_network` in the roundtrip tests). Existing tests police only the markdown pair. So "add a field to the JSON export, forget markdown" — or vice versa — passes the entire suite. A parity test makes the two exporters **mutually constrained**: touch one, and the test fails until the other matches.

## What the verification needs to do

1. **Build a maximal fixture network** covering the entire observed schema surface: a premise with all source fields; a `beliefs_type=WARNING` node; a derived node with a multi-antecedent SL justification whose outlist mixes a defeater (with `defeater_type`, `defeat_reason_type`, `defeats_node`) and a plain blocker; a retracted OUT node; a STALE node (`stale_reason`, `superseded_by`); and a nogood. Call `net.recompute_all()` before exporting (the defeater tests do this so statuses are settled). Build in-memory like `tests/test_export_markdown.py`, or through `api.add_node` + `_load_network` like the roundtrip tests if you want DB-realistic nodes.

2. **Export both ways**: `md = export_markdown(net)`, plus the JSON path (to be located, presumably in `reasons/cli.py`).

3. **Compare at the model level, not the text level.** Markdown renders `Defeated by: defeater-1 (invalid-inference, unsupported-conjunct)` and orders IN before OUT; JSON presumably stores the raw outlist plus per-node metadata. The comparison must reconstruct semantics — status, outlist membership split by defeater metadata, metadata keys — rather than diffing rendered strings. Also treat absent-and-empty as equal, to respect markdown's omit-when-empty rule.

```python
# tests/test_export_parity.py (proposed)
def test_both_exports_describe_the_same_network():
    net = build_maximal_network()
    md = export_markdown(net)
    payload = json.loads(run_json_export(net))   # ← implementation not yet located

    md_claims  = {c["id"]: c for c in parse_beliefs(md)}   # Claims section
    json_nodes = {n["id"]: n for n in payload["nodes"]}    # shape assumed
    assert set(md_claims) == set(json_nodes)
    # then, per node: source/source_hash/date/source_url/accepted_pr,
    # status, beliefs_type, justification antecedents + outlist (split by
    # defeater metadata), stale metadata — and the nogood set.
```

An alternative "triangle" strategy avoids needing a JSON parser: `import_into_network(Network(), md)`, re-export that network to JSON, and diff against the original JSON. That catches anything markdown drops, but not fields JSON itself drops — pair it with direct per-field assertions.

## What the observations are missing

- **The JSON export implementation** — the central blocker. Without its schema, the parity checklist can't be written.
- **CLI dispatch** for both commands: which DB they read, whether output goes to stdout or a file, what flags they accept.
- **The body of `reasons/export_markdown.py`** — only its imports were captured; the exact grammar beyond what tests assert is inferred.
- **`reasons/import_beliefs.py` scope** — shown to parse claims fields (`source_url`, `accepted_pr`) and SL antecedents, but whether it round-trips the Nogoods section, `Defeated by`/`Unless` lines, or stale metadata is unknown. `tests/test_roundtrip.py` is truncated at line 200 of 277, cutting off `test_stale_node_round_trip`.
- **The `Network`/`Node` model** (`reasons/network.py`) and **`metadata.build_meta`** — the ground-truth field list and header-status logic both exports must agree on.

## Topics to Explore

- [file] `reasons/cli.py` — Locate the `export`/`export-markdown` handlers (the CLI uses `cmd_*` naming per `cmd_show`); this is where the JSON serialization call site and output plumbing must be found, since both CLI searches returned zero matches.
- [function] `reasons/export_markdown.py:export_markdown` — Only its imports (`build_meta`, `Network`) were captured; reading the emission logic yields the definitive field checklist for the parity test.
- [file] `tests/test_roundtrip.py` — Lines 200–277 were truncated; the stale-node round trip and any remaining coverage may reveal additional schema fields and reusable fixture patterns (`db`, `_load_network`).
- [function] `reasons/import_beliefs.py:import_into_network` — Its parser scope (Nogoods? Defeated by/Unless? stale metadata?) determines whether a parity test can compare re-imported networks or must diff parsed structures.
- [file] `reasons/network.py` — The `Node`/`Network` model defines the canonical field list that both exporters (and `Storage`) must cover; it is the ground truth for drift detection.

## Beliefs

- `cross-export-parity-untested` — Neither `tests/test_export_markdown.py` nor `tests/test_roundtrip.py` compares JSON export output to markdown export output; every existing export test validates a single format in isolation.
- `json-export-implementation-unlocated` — Searches for `def .*export` and CLI "export" wiring returned zero matches, so the module, function, and schema behind `uv run reasons export` (CLAUDE.md:72) are unknown from these observations.
- `reasons-lib-export-markdown-reexports-reasons-export-markdown` — `reasons_lib/export_markdown.py` is a two-statement shim whose only behavior is `from reasons.export_markdown import *`; all markdown export logic lives in `reasons/export_markdown.py`.
- `defeaters-render-as-defeated-by` — In markdown output, outlist entries whose nodes carry `defeater_type` metadata render as `- Defeated by: <id> (<defeater_type>[, <defeat_reason_type>])`, while plain outlist blockers render as `- Unless: <id>` — a presentation distinction any parity comparison must normalize.
- `new-node-fields-get-markdown-roundtrip-tests-only` — Fields added over time (`source_url`, `accepted_pr`) each received a dedicated markdown round-trip test class in `tests/test_roundtrip.py` with no observed JSON-side counterpart — exactly the pattern that produces schema drift.
