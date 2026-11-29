---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# File: tests/test_derive.py

# Explanation of `tests/test_derive.py`

## Purpose

This is the primary test suite for the **derivation subsystem** (`reasons/derive.py` + the `derive` subcommand of `reasons/cli.py`) and its adjacent deduplication workflow in `reasons/api.py`. It exercises the entire lifecycle of LLM-assisted belief derivation:

1. **Prompt construction** — `build_prompt(...)` turns an exported network into an LLM prompt with filtering (depth, topic, budget, sampling, clustering).
2. **Response parsing** — `parse_proposals(...)` converts the LLM's markdown into structured proposal dicts (tolerating both the modern and v0.9 markdown dialects).
3. **Validation** — `validate_proposals(...)` rejects proposals that reference missing antecedents, have < 2 antecedents, collide with existing IDs, or look like resurrected retracted beliefs.
4. **Application** — `apply_proposals(...)` writes nodes into the graph, respecting `mode=any` vs `mode=all` and gated (`unless`) semantics.
5. **Duplicate detection & deduplication workflow** — spanning `find_similar_out`, `_tokenize_id`, `_jaccard`, plus `api.deduplicate / write_dedup_plan / parse_dedup_plan / apply_dedup_plan`.
6. **CLI integration** — runs the real `reasons` CLI through `main()` with mocked LLM subprocess and verifies that `--auto`, `--exhaust`, `--report-dir`, `--no-report` behave correctly and that JSON reports contain expected round/budget information.
7. **Clustering integration** — optional, skipped when `sentence-transformers`/`scikit-learn` are absent (`HAS_CLUSTER_DEPS`).

It owns the contract for **every public symbol imported from `reasons.derive`**, so any change to derive's prompt format, proposal grammar, validation rules, or dedup semantics will break here first.

---

## Key Components

### Fixtures

| Fixture | What it builds |
|---|---|
| `db(tmp_path)` | Fresh `reasons.db` initialized via `api.init_db`, returns the DB path string. |
| `simple_network(db)` | 4 nodes: premises `fact-a`, `fact-b`, `fact-c`, plus derived node `derived-ab` with `sl="fact-a,fact-b"`. Total in = 4, derived = 1, max depth = 1. |
| `agent_network(db)` | Two imported agents: `agent-a` (2 beliefs + `:active`) and `agent-b` (1 belief + `:active`), all using the `agent-<name>:` ID prefix and `label="imported from agent: …"`. |

`agent_network` is the canonical fixture for testing `_detect_agents`, topic filter against namespaced IDs, and cross-agent prompt sections.

### Public functions under test

- **`build_prompt(nodes, *, domain=None, min_depth=None, max_depth_filter=None, premises_only=False, has_dependents=False, topic=None, budget=None, sample=False, seed=None, cluster=False, intra_cluster=False, round_num=0, prompt_template=None) -> (str, dict)`**
  Returns `(prompt_text, stats)`. `stats` always includes at least `total_in`, `total_derived`, `max_depth`, `agents`, `agent_names`. Additional keys appear conditionally: `min_depth`, `max_depth_filter`, `topic`, `budget`, `sample`, `cluster`, `n_clusters`, `embedding_model`, `intra_cluster`, `focus_cluster`. A custom `prompt_template` must supply *only* placeholders the function recognizes (`{total_in}`, `{max_depth}`, `{beliefs_section}`, `{derived_section}`, `{domain_context}`, `{cross_agent_task}`, `{agents_stats}`, `{total_derived}`). Passing `prompt_template=None` must be byte-identical to the default (`test_build_prompt_default_template_unchanged`).

- **`parse_proposals(text) -> list[dict]`**
  Each dict has: `kind` ∈ {`"derive"`, `"gate"`}, `id`, `text`, `antecedents` (list of str), `unless` (list of str), `label`, `mode` ∈ {`"all"`, `"any"`} (default `"all"`). Backticks around IDs and antecedents are stripped. Both modern (`### DERIVE foo`) and v0.9 (`### DERIVE: \`foo\``, `- **Antecedents**: …`) formats are accepted (`test_parse_proposals_old_format`).

- **`validate_proposals(proposals, nodes) -> (valid, skipped)`**
  `skipped[i]` is a `(proposal, reason_str)` tuple. Reasons are checked in the following order (from tests):
  1. Antecedent ID missing from `nodes` → reason contains the missing ID (`test_validate_proposals_missing_antecedent`).
  2. Fewer than 2 antecedents → reason contains `"at least 2 antecedents"` (`test_validate_proposals_min_antecedents`).
  3. Proposal ID already exists → reason contains `"already exists"` (`test_validate_proposals_already_exists`).
  4. Similar to a retracted (`truth_value=="OUT"`) belief by `find_similar_out` → reason contains `"similar to retracted"` and the matching ID (`test_validate_proposals_skips_similar_to_retracted`).

- **`apply_proposals(proposals, db_path) -> list[(proposal, result_dict)]`**
  `result_dict` has at least `truth_value` ∈ {`"IN"`, `"OUT"`}. Two behavior contracts:
  - **Gate**: `unless` entries become an outlist. If any `unless` antecedent is currently `IN`, the node is `OUT`; retracting the blocker flips it to `IN` (`test_apply_proposals_with_gate`).
  - **`mode="any"`**: the derived node gets **one justification per antecedent** (i.e., `len(node["justifications"]) == len(antecedents)`), so retracting any single antecedent leaves the node `IN` (`test_apply_proposals_any_mode`).

- **`write_proposals_file(proposals, path)`** / **`parse_proposals`** — must round-trip: whatever `write_proposals_file` emits must be re-parsable by `parse_proposals` (`test_write_proposals_file_roundtrip`, `test_accept_applies_proposals`).

- **`find_similar_out(new_id, nodes, threshold=0.5) -> list[(matched_id, score)]`**
  Only compares against nodes with `truth_value == "OUT"`. Returns `(id, jaccard_score)` tuples for matches at or above `threshold`. Ignores IN beliefs and unrelated IDs (`test_find_similar_out_ignores_in_beliefs`, `test_find_similar_out_no_match`).

### Private helpers under test

- **`_detect_agents(nodes)`** returns `{agent_name: {belief_ids}}`, excluding the `:active` marker node (verified by `len(agents["agent-a"]) == 2`).
- **`_filter_by_topic(nodes, "auth tls")`** — space-separated keywords, **OR** semantics; matches against both node ID and node text (`test_filter_by_topic_multiple_keywords`).
- **`_sample_beliefs(ids, budget, rng=None)`** — returns at most `budget` IDs; deterministic when seeded with `random.Random(42)`.
- **`_get_depth(id, nodes, derived)`** — premises have depth 0; a node whose antecedents include a depth-1 node has depth 2, etc. Used to implement `min_depth`/`max_depth_filter`.
- **`_tokenize_id(s)`** — splits on `-` and `:`; `"agent-a:gl108-disabled"` → `{"agent","a","gl108","disabled"}`.
- **`_jaccard(a,b)`** — returns `0.0` when either set is empty (`test_jaccard_empty`).
- **`_build_derived_section(nodes, derived, max_derived)`** — emits `#### …` headers for up to `max_derived` beliefs; overflow is summarized as `"N more derived conclusions omitted"` (verified by `section.count("####") == 3` and `"7 more derived conclusions omitted"`).

### Dedup workflow (via `reasons.api`)

- **`api.deduplicate(auto=False)`** returns `{"clusters": [{beliefs: [{id,text,dependents}], size, kept}], "retracted": […]}`. Selects `kept` = the belief with most dependents. `auto=True` immediately retracts the others; `auto=False` returns the plan for human review.
- **`api.write_dedup_plan(clusters, path)`** writes markdown with `[KEEP]`/`[RETRACT]` markers.
- **`api.parse_dedup_plan(text)`** returns `[{"keep": id, "retract": [id, …]}]`.
- **`api.apply_dedup_plan(plan, db_path)`** returns `{"retracted": [...], "errors": [...]}`. Rewrites both **justifications** (antecedents) and **outlists** (`unless`) in dependent beliefs to point at the kept node, then retracts the losers (`test_deduplicate_rewrites_dependents`, `test_deduplicate_rewrites_outlist`, `test_apply_dedup_plan`). Missing nodes in a plan are collected in `errors`, not raised.

### CLI test harness

- **`_run_cli(*args, db_path=…)`** — patches `sys.argv`, `sys.stdout`, `sys.stderr` and calls `main()`, capturing output and the `SystemExit` code.
- **`_mock_derive_response(proposals)`** — constructs a fake `subprocess.run` result whose `.stdout` contains `### DERIVE` blocks the parser can consume.
- LLM subprocess is patched via `patch("reasons.llm.subprocess.run", …)` and `patch("reasons.llm.shutil.which", return_value="/usr/bin/claude")`. This implies derive calls into `reasons.llm` for model invocation, and the `model` field of the report is `"claude"`.

---

## Patterns

1. **Fixture layering** — `db` → `simple_network` / `agent_network`. Every test that touches storage re-creates the DB via `tmp_path`, so tests are isolated. No shared mutable state.

2. **Round-trip / mutual-inverse testing** — `write_proposals_file` ⇄ `parse_proposals`, and `write_dedup_plan` ⇄ `parse_dedup_plan`. This is the primary guard against format drift.

3. **Simulation-with-mocks** — LLM calls are stubbed at the subprocess layer (`reasons.llm.subprocess.run`), so the CLI, prompt builder, parser, and applier all run for real. Side-effects (`side_effect=mock_run`) simulate the `--exhaust` loop terminating when the model returns no proposals.

4. **Skip markers for optional deps** — `HAS_CLUSTER_DEPS` gates clustering tests; the suite is designed to pass in a minimal install (`try/except ImportError` at module load).

5. **Reason-string assertions** — validation errors are asserted as substrings (`"at least 2 antecedents"`, `"similar to retracted"`, `"already exists"`, `"unknown placeholder"`, `"malformed braces"`). This is a **soft coupling**: callers can rely on the human-readable message; tests break if wording changes.

6. **Namespaced-ID conventions** — agent ownership is encoded as `agent-<name>:<belief>`; cross-agent detection is purely name-based, never a stored field.

7. **Statistical helpers with injectable RNG** — `_sample_beliefs(…, rng=…)` is seeded for reproducibility; production code is expected to pass the same seed to the CLI.

---

## Dependencies

### Imports (what this file pulls in)

- `reasons.api` — the storage-facing façade: `init_db`, `add_node`, `retract_node`, `show_node`, `export_network`, `get_status`, `deduplicate`, `write_dedup_plan`, `parse_dedup_plan`, `apply_dedup_plan`.
- `reasons.derive` — the module under test. **Public**: `build_prompt`, `parse_proposals`, `validate_proposals`, `apply_proposals`, `write_proposals_file`, `find_similar_out`. **Private but stable**: `_detect_agents`, `_filter_by_topic`, `_sample_beliefs`, `_get_depth`, `_tokenize_id`, `_jaccard`, `_build_derived_section`.
- `reasons.cli.main` — used by `_run_cli` for end-to-end CLI tests.
- `reasons.cluster.HAS_CLUSTER_DEPS` and `cluster_beliefs_intra` — optional-dependency boundary.
- Std-lib + testing: `pathlib.Path`, `pytest`, `random`, `json`, `sys`, `io.StringIO`, `unittest.mock.patch`, `os`.

### Imported by (reverse dependency)

This is a leaf test module — nothing imports it. But its coverage implies strong contracts on `reasons/derive.py`, `reasons/derive.py:_*` helpers, `reasons/cli.py:main` (derive subcommand), `reasons/api.py:{deduplicate, …dedup…}`, and `reasons/llm.py`.

---

## Flow

The file is organized into commented sub-sections, each one an independent contract:

1. **Prompt construction** (`test_build_prompt_*`) — iteration over `build_prompt` options. Filters are asserted via `stats["total_in"]` and substring checks against the prompt body.
2. **Proposal parsing** (`test_parse_proposals_*`) — feed strings, compare to expected dicts. There is no DB here; this is pure text → structure.
3. **Validation** (`test_validate_proposals_*`) — depends on `nodes` dict only. Rejects before applying.
4. **Application** (`test_apply_proposals*`) — full DB round-trip: build proposals → apply → `api.show_node(...)` → assert justification / truth value → sometimes `api.retract_node` to check recovery.
5. **Topic / budget / sampling / derived-section** — targeted unit tests of `_filter_by_topic`, `_sample_beliefs`, `_build_derived_section`.
6. **Accept (write + parse) round-trip** (`test_write_proposals_file_roundtrip`, `test_accept_applies_proposals`) — mirrors what the CLI's `cmd_accept` does.
7. **Duplicate detection** (`test_tokenize_id`, `test_jaccard_*`, `test_find_similar_out_*`, `test_validate_proposals_skips_similar_to_retracted`) — the "variant ID of a retracted belief" bug regression suite.
8. **Dedup planning workflow** — `deduplicate(auto=False)` → `write_dedup_plan` → `parse_dedup_plan` → `apply_dedup_plan`. Includes the dependent-rewrite and outlist-rewrite scenarios.
9. **CLI derive reports** — runs `reasons --db … derive --auto --report-dir …` with mocked LLM. Asserts report filename prefix `derive-`, `status == "complete"`, `model == "claude"`, and per-round `proposals_found`/`added` counts. `--exhaust` asserts two rounds when the second returns "No proposals."
10. **Custom templates** — default vs `None` vs custom placeholder validation.
11. **Cluster integration** — skipped unless `HAS_CLUSTER_DEPS`. Verifies `cluster=True`, `intra_cluster=True` surface stats and that round rotation changes the focus cluster.

Overall control flow: **build → parse → validate → apply** with two orthogonal axes — *who decides* (auto vs human review) and *when* dedup runs (auto vs plan file). The tests sample each axis.

---

## Invariants

- **Prompt parity**: `build_prompt(nodes)` must produce output byte-identical to `build_prompt(nodes, prompt_template=None)` (`test_build_prompt_default_template_unchanged`).
- **Template whitelist**: only the documented placeholder names are allowed; anything else raises `ValueError("unknown placeholder …")`. Unbalanced braces raise `ValueError("malformed braces …")`.
- **Antecedent minimum**: valid derivations require ≥ 2 antecedents. All single-antecedent or empty derivations are rejected (`test_validate_proposals_min_antecedents`).
- **No resurrect**: a proposal whose ID is tokenization-similar (Jaccard ≥ 0.5) to an OUT belief is rejected regardless of context (`test_validate_proposals_skips_similar_to_retracted`).
- **`mode="any"` produces N justifications** for N antecedents, so retracting one antecedent does not flip truth value. `mode="all"` (default) is a single justification.
- **Gate semantics**: a gated belief is IN only when *all* `unless` outlist members are OUT. The relationship is live — retracting a blocker re-enables the gated belief.
- **Dedup determinism**: `kept` = highest dependent-count member of a cluster, ties always break in a stable direction (`test_dedup_plan_end_to_end` asserts `kept is not None`).
- **Dedup rewrite**: after `apply_dedup_plan`, dependents of retracted beliefs (both justifications and outlists) reference the kept node; the `truth_value` of those dependents is preserved (`test_apply_dedup_plan`).
- **`--no-report` writes nothing** — the report directory must not exist (`test_derive_no_report_flag`).
- **Seed reproducibility**: two `random.Random(42)` samples produce identical output (`test_sample_beliefs_reproducible`).
- **`omitted` sentinel**: `_build_derived_section` emits exactly `"N more derived conclusions omitted"` (fixed wording) when over cap.

---

## Error Handling

- **User-facing errors raise `ValueError`** from `build_prompt` for template problems — `pytest.raises(ValueError, match="…")` is used to assert this. Nothing in `parse_proposals`, `validate_proposals`, or `apply_proposals` raises in the tested paths; invalid input is *skipped*, not thrown.
- **Validation is tuple-based**: `validate_proposals` returns `(valid, skipped)`; each `skipped` entry carries a human-readable reason string. Callers (CLI, tests) inspect the reason as a substring.
- **`apply_dedup_plan` uses `errors` collection**, not exceptions: missing nodes are reported as `result["errors"]` items containing the missing ID (`test_apply_dedup_plan_missing_node`).
- **CLI captures `SystemExit`** in `_run_cli` and returns its code, so `main()` is allowed to call `sys.exit` without breaking tests. Tests assert `code == 0` on success.
- **LLM subprocess failures aren't exercised here** — patches always return `returncode = 0`. But `_mock_derive_response` sets `stderr=""` and `returncode=0`, implying production code tolerates non-zero returns with stderr; failure-path handling lives in `reasons.llm` / `reasons/derive.py` and is untested in this file.
- **Cluster deps absent** causes a skip, not a failure — the derive module must degrade gracefully (no `ImportError`) when clustering extras are missing.

---

## Topics to Explore

- [file] `reasons/derive.py` — The implementation under test: where `build_prompt`, `parse_proposals`, `validate_proposals`, and the regex-driven markdown parser actually live.
- [file] `reasons/api.py` — `deduplicate`, `write_dedup_plan`, `parse_dedup_plan`, `apply_dedup_plan` are the storage-layer half of the dedup workflow; their math (dependent-count ranking, rewrite behavior) is what the tests lock down.
- [file] `reasons/cli.py` — The `derive` subcommand implementation: `--auto`, `--exhaust`, `--report-dir`, `--no-report`, and how the JSON report (with `rounds[*].proposals_found / added / total_added / exhaust`) is assembled.
- [file] `reasons/cluster.py` — Where `HAS_CLUSTER_DEPS`, `cluster_beliefs_intra`, and the round-rotation logic (`focus_cluster`) live; determines whether the skip-marked tests are exercised.
- [file] `reasons/llm.py` — The subprocess wrapper mocked in the CLI tests (`shutil.which`, `subprocess.run`); explains how `"claude"` becomes the report's `model` field.

---

## Beliefs

- `derive-requires-llm-subprocess` — The derive CLI routes all model invocation through `reasons.llm.shutil.which` and `reasons.llm.subprocess.run`; patching those two symbols fully isolates derive from external AI infrastructure.
- `validate-proposals-rejects-single-antecedent-derive` — `validate_proposals` rejects any proposal with fewer than 2 antecedents before any DB write occurs.
- `mode-any-produces-n-justifications` — Applying a `mode="any"` proposal with N antecedents produces exactly N justifications on the derived node, one per antecedent.
- `gate-flips-on-blocker-retraction-requires-outlist` — A `kind="gate"` proposal stores its `unless` list in the justification's outlist; the resulting truth value is `IN` iff every outlist member is `OUT`.
- `dedup-rewrites-dependents-to-kept-node` — `deduplicate(auto=True)` and `apply_dedup_plan` rewrite both antecedents and outlists of dependent beliefs to reference the cluster's `kept` node before retracting the duplicates.
- `find-similar-out-ignores-in-beliefs` — `find_similar_out` compares the candidate ID only against nodes whose `truth_value == "OUT"`; IN beliefs can never trigger the resurrect guard.
