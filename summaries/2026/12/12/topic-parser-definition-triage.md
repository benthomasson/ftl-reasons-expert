---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Separate CLI argument parsers from response parsers among the 71 parser-like definitions so the audit does not over-apply numeric zero rules to irrelevant parsers.

The broad `parser-like` regex is matching several different kinds of code under one label. The key separation is **input source and purpose**:

- **CLI argument/value parsers**: consume `argparse` output, CLI flags, or raw command-line strings.
- **LLM/API response parsers**: consume model/API output and usually take `response` / `output`, call `json.loads`, and/or extract JSON from text.
- **Other format/input parsers**: parse diffs, plans, repo IDs, imported text, DB strings, etc. These are not CLI argument parsers, but they are also not automatically LLM response parsers.

The numeric-zero audit should be scoped to the **response-parser bucket** only, otherwise it will flag irrelevant CLI/plumbing parsers.

## What the observations show

The parser-like query reports `total_count: 91`, but only 30 matches are shown; the prompt mentions 71 parser-like definitions. So the excerpt is not enough to classify every one exactly. Still, the examples show the categories clearly.

### CLI argument parsers / CLI value parsers

These should be excluded from a response-parser audit:

- `reasons/cli.py:3391` — `parser = argparse.ArgumentParser(...)`
- `reasons/cli.py:3395-3436` — many `parser.add_argument(...)` / `p.add_argument(...)` calls
- `reasons/cli.py:1365` — `_parse_visible_to(args)`
- `reasons/cli.py:1372` — `_parse_tag_filters(args)`
- `reasons/cli.py:2007` — `_parse_tags(args)`
- `reasons/check_quotes.py:157` — `parse_line_range(value: str | None)`
- `reasons/check_stale.py:74` — `parse_pinned_lines(value: str | None)`

Those functions parse CLI arguments or CLI-provided string values. They are not parsing model responses. For example, `parse_line_range` and `parse_pinned_lines` take `str | None`, not a `response`, and `cli.py` helpers take `args`.

### LLM/API response parsers

These are the parsers that should remain in scope for response-specific audit rules:

- `reasons/contradictions.py:70` — `parse_contradiction_response(response, valid_ids=None)`
- `reasons/derive.py:377` — `parse_proposals(response)`
- `reasons/propose_update.py:164` — `parse_update_proposals(response)`
- `reasons/repair.py:130` — `parse_extract_response(response)`
- `reasons/repair.py:143` — `parse_match_response(response, valid_ids)`
- `reasons/repair.py:204` — `parse_triage_response(response)`
- `reasons/repair.py:226` — `parse_soften_response(response)`
- `reasons/repair_premises.py:81` — `parse_repair_response(response)`
- `reasons/review.py:180` — `parse_review_response(response)`
- `reasons/review_justifications.py:67` — `parse_justification_review(response)`
- `reasons/review_premises.py:86` — `parse_premise_review_response(response)`
- `reasons/verify.py:90` — `parse_verify_response(response)`
- `reasons/embeddings.py:143` — `parse_response(payload, expected, endpoint)`

Several of these are confirmed by the response-parsing observation: `verify.py:101` calls `json.loads`, and the response functions are called from their respective workflows, e.g. `repair.py:178`, `repair.py:201`, `repair.py:257`, `repair.py:267`, `review.py:264`, `review_justifications.py:105`, `review_premises.py:125`.

`reasons/llm.py:123` — `_parse_cli_json(output: str, model: str) -> str` is a subtle case. Despite `cli` in the name, it parses output from a CLI-backed model call (`llm.py:129` calls `json.loads(output)`). It is response/output parsing, not `argparse` argument parsing.

### Other parsers that are neither CLI argument parsers nor normal response parsers

These need a third bucket or explicit tagging:

- `reasons/import_beliefs.py:48` — `parse_repos(text: str)`
- `reasons/import_beliefs.py:68` — `parse_beliefs(text: str)`
- `reasons/import_beliefs.py:135` — `parse_nogoods(text: str)`
- `reasons/hf.py:49` — `_parse_repo_id(repo_id: str)`
- `reasons/api.py:5683` — `parse_contradiction_plan(plan_text: str)`
- `reasons/api.py:5923` — `parse_dedup_plan(plan_text: str)`
- `reasons/check_stale.py:448` — `parse_diff_hunks(diff_output: str)`
- `reasons/check_stale.py:463` — `parse_diff_hunks_full(diff_output: str)`
- `reasons/pg.py:3670` — `_parse_justifications(self, sl, cp, unless, label)`
- `tests/test_contradictions.py:86` — `class TestParseContradictionResponse` is a test class, not a production parser

`parse_contradiction_plan` and `parse_dedup_plan` may parse LLM-produced plan text, so they could plausibly be in scope if the numeric-zero rule applies to plan output. But that should be an explicit decision, not an accident of the regex.

## How to separate them

1. **Tag by module and signature**
   - Functions in `reasons/cli.py` that accept `args` should be labeled CLI.
   - `argparse.ArgumentParser` and `add_argument` should label the CLI parser construction.
   - Functions accepting `value: str | None` in CLI-related modules, like `parse_line_range` and `parse_pinned_lines`, should be labeled CLI value parsers.

2. **Tag response parsers by consumption pattern**
   - First parameter named `response`, `output`, or `payload`.
   - Body contains `json.loads`, `model_validate`, or response-extraction logic.
   - Called from model/response workflows, e.g. `repair.py`, `review.py`, `verify.py`, `contradictions.py`.

3. **Exclude tests and docs**
   - `tests/test_contradictions.py:86` is a test class.
   - `find_numeric_zero_audit_rules` includes prompt strings and docs, e.g. `contradictions.py:16`, `propose_update.py:31`, `review.py:16`, and `README.md:179`. Those are not parser definitions.

4. **Apply the numeric-zero audit only to the response-parser set**
   - The observations do not show the exact numeric-zero rule implementation. The closest matches are prompt text such as `reasons/contradictions.py:16`, runtime text in `reasons/llm.py:283` about non-zero exit, and `tests/test_llm.py:79`. Because the rule source is not shown, the audit implementation should explicitly load or reference its response-parser allowlist rather than inferring scope from every `*pars*` name.

## Caveat

The provided observations are insufficient to fully split all 71 definitions because:

- the parser-like query reports `total_count: 91`, not 71;
- only 30 matches are shown;
- the exact numeric-zero audit rule implementation is not shown.

To complete the separation, you need the full deduplicated list of parser-like definitions with file, line, function/class name, and a classification, plus the actual code that applies the numeric-zero rule.

## Topics to Explore

- [file] `reasons/cli.py` — Contains the `argparse.ArgumentParser` setup and CLI argument helper functions that should be excluded from response-parser audits.
- [function] `reasons/verify.py:parse_verify_response` — Representative response parser that calls `json.loads` and should remain in the response-parser audit scope.
- [general] `parser-inventory-deduplication` — Reconcile the 91 parser-like matches against the stated 71 definitions and filter out tests/docs/non-definitions.
- [general] `numeric-zero-audit-rule` — Locate the actual rule implementation; the observations only show prompt/doc matches and a non-zero exit check.
- [function] `reasons/llm.py:_parse_cli_json` — Ambiguous parser: it parses CLI-backed model output, not `argparse` arguments, so it should be classified as output/response parsing.

## Beliefs

- `response-parser-audit-scope` — Numeric-zero audit rules should target functions that parse LLM/API response payloads, not argparse CLI parsers.
- `cli-py-contains-argparse-parser` — `reasons/cli.py` contains `argparse.ArgumentParser` at line 3391 and many `add_argument` calls from lines 3395 onward.
- `parse-line-range-is-cli-value-parser` — `reasons/check_quotes.py:parse_line_range` and `reasons/check_stale.py:parse_pinned_lines` parse CLI string values, not model responses.
- `parse-verify-response-uses-json-loads` — `reasons/verify.py:parse_verify_response` calls `json.loads` at line 101 and is a response parser.
- `parser-like-count-discrepancy` — The parser-like query reports `total_count: 91` but only 30 matches are shown, so the full 71-definition set cannot be classified from the excerpt alone.
