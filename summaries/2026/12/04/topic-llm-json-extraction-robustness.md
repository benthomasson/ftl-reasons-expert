---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Explores the tradeoffs of scanning for brace-delimited JSON with `raw_decode` instead of using stricter parsing or schema validation.

# Scanning for brace-delimited JSON with `raw_decode`

## What the pattern actually is

Across the reasons pipeline, the LLM is expected to emit structured JSON (arrays of update proposals, premise reviews, repair matches, etc.). But LLMs wrap that JSON in prose, markdown fences, preambles, or trailing commentary. Rather than requiring the entire response to be valid JSON, the code walks the raw string and, at each `[` (or `{`), backs up to a `json.JSONDecoder.raw_decode(response, i)` call:

- `reasons/propose_update.py:175`
- `reasons/review.py:191`
- `reasons/review_justifications.py:74`
- `reasons/review_premises.py:93`
- `reasons/repair_premises.py:88`
- `reasons/repair.py:154, 211, 233`

Two docstrings make the intent explicit:

- `reasons/propose_update.py:167` — “Uses json.JSONDecoder.raw_decode at each `[` position to handle…”
- `reasons/review.py:183` — near-identical wording
- `reasons/repair.py:146` — “Uses raw_decode to find JSON object in response text.”

So there are really two flavours of the same scanner:
- **Array scanning** (propose_update, review, review_justifications, review_premises, repair_premises) — look for the first decodable `[...]`.
- **Object scanning** (repair.py) — look for the first decodable `{...}`.

`raw_decode` is the right primitive: it returns `(value, end_index)` and does **not** require the entire buffer to be a single JSON document. The scan ignores the returned end index (`obj, _ = ...`), so trailing garbage after the object is dropped.

## Tradeoffs gained by `raw_decode` scanning

**Resilience to imperfect LLM output.** `json.loads(response)` would fail on `` ```json\n[...]\n``` `` or on prose prefixes like “Here are the proposals:”. Scanning sidesteps all of that without a regex pre-cleanup. The tests make this the accepted contract:

- `tests/test_review.py:159` — `test_parses_valid_json` confirms clean JSON is fine.
- The negative-path tests show greasy-loose recovery is desired: `tests/test_repair.py:120`, `tests/test_propose_update.py:200`, `tests/test_review_justifications.py:89`, `tests/test_review_premises.py:68`, `tests/test_repair_premises.py:78`, `tests/test_verify.py:60` all feed “no json” / “not json at all” and assert an **empty list/dict** return — the parsers are explicitly expected to degrade to “no proposals” rather than raise.

**No markdown-fence parser to maintain and no dependency.** The scanner is pure stdlib (`json.JSONDecoder`); no markdown-stripping regex, no `re`-based fence heuristics, no schema library required.

**Robust to multiple candidates.** Because it tries every `[`/`{` position, a bracketed word like “see [1]” in the preamble just raises `JSONDecodeError` inside `raw_decode` and the scan moves on until it hits the real array. This is implicitly the point of “at each `[` position.”

## Costs and risks introduced

**The first decodable value wins, regardless of shape.** `raw_decode` is not shape-aware: if the model emits `[{"premise": "..."}]` where a `[{...reviewer fields...}]` was expected, or emits a nested array whose inner element is the “real” payload, the scanner accepts the outer value silently. There is **no schema validation layer** to catch this: `find_schema_validation` finds only two hits, both in `reasons/storage.py` at lines 133/135, and both refer to the SQLite **database** schema (`_init_schema`), not to JSON payload shapes. `jsonschema`/`pydantic` are not used to validate model output anywhere the observation covers.

**Silent degradation masks drift.** Because the tests assert parsers return `[]`/`{}` on bad input, a model that starts emitting a slightly different shape (say, wrapping the array in an object, or returning a top-level object where an array was expected) can quietly produce zero proposals rather than an error. The caller has no signal distinguishing “model returned nothing” from “model returned the wrong shape and we dropped it.”

**The scanner is not grammar-aware.** A `[` inside a string value, or a nested array inside another array, will be attempted at every position. That’s cheap in the common case, but it means a genuine payload can be shadowed by an earlier, valid-but-wrong JSON document that happens to start with `[` or `{` (e.g., a model that echoes an example JSON then provides the real answer).

**Truncated payloads fail entirely, not partially.** A response cut off mid-array (`[{"a": 1, "b":`) raises inside `raw_decode` and is caught per-position; the scan finds nothing. There is no partial-recovery path.

**The mechanism is orthogonal to `_parse_cli_json`.** The CLI envelope itself is parsed *strictly* in `reasons/llm.py:123-130`: `json.loads(output)` with a `try/except (json.JSONDecodeError, ValueError)` that returns the raw output on failure. So the codebase has two parsing postures at two layers:
- `_parse_cli_json` — treat the tool’s own `--output-format json` envelope as strict JSON; if it isn’t JSON, return the raw stdout.
- `raw_decode` scanning — treat the *model content* inside that envelope as “JSON is somewhere in here.”

The `raw_decode` scanners receive text that has already been extracted from `data["result"]` (claude) or `data["response"]` (gemini) at `reasons/llm.py:143` and `:138` respectively.

## What the observations can’t settle

The snippets stop at the call site (`items, _ = decoder.raw_decode(response, i)`) and don’t show:

- Whether the surrounding loop catches `JSONDecodeError`/`ValueError` per-position or lets the first failure abort the scan.
- Whether the decoded value’s **type** is checked (e.g., `isinstance(items, list)`) before return, or only the items’ fields are validated at the caller.
- Whether callers validate the shape of the returned items (e.g., that each is a `dict` with the required keys) — no schema library appears, but `TypedDict`/`dataclass` conversion would not be caught by the grep.
- Whether alternatives like structured-output / function calling / provider JSON modes were considered and rejected.

Those would need a look at the full function bodies (e.g., `reasons/repair.py:130-160`, `reasons/review.py:180-200`) and at the downstream consumers.

## Topics to Explore

- [file] `reasons/repair.py` — Contains the object-scanning variant at line 146/154 and two additional `raw_decode` calls at 211/233; the best single place to see both flavours of scan in one module.
- [file] `reasons/propose_update.py` — Docstring at line 167 states the “scan every `[`” rationale; pair with the call at 175 to see the full loop.
- [function] `reasons/llm.py:_parse_cli_json` — The strict-envelope parsing layer at lines 123–130 that feeds the scanners; shows where the strict/loose boundary actually sits.
- [general] `schema-validation-strategy` — Only two `jsonschema`/`pydantic` hits exist and they are SQLite `_init_schema()` calls, so how item shapes are enforced (if at all) downstream is currently undocumented.
- [general] `llm-output-failure-modes` — Tests only assert empty-list/dict returns on unparseable input; an audit of what happens when the wrong-shape-but-valid JSON is returned would clarify whether silent drops are a real risk.

## Beliefs

- `raw-decode-scanning-used-across-six-modules` — `raw_decode` appears at 11 call sites across `propose_update`, `review`, `review_justifications`, `review_premises`, `repair`, and `repair_premises`.
- `no-json-schema-validation-layer` — No `jsonschema` or `pydantic` validation is applied to parsed model output; the two schema-related hits are SQLite `_init_schema()` in `reasons/storage.py`.
- `cli-envelope-parse-is-strict-json-loads` — `_parse_cli_json` calls `json.loads(output)` in a try/except and returns raw output on `JSONDecodeError`/`ValueError` (`reasons/llm.py:127-130`), unlike the permissive downstream scanners.
- `array-scanning-triggers-on-bracket-prefix` — Array-oriented scanners seed `raw_decode` at each `[` character position (`propose_update.py:175`, `review.py:191`, `review_justifications.py:74`, `review_premises.py:93`, `repair_premises.py:88`).
- `repair-scans-for-objects-not-arrays` — `reasons/repair.py:146` documents scanning for a JSON object, and its `raw_decode` calls at lines 154/211/233 target object extraction.
- `parsers-degrade-to-empty-on-unparseable-input` — Tests (`test_repair.py:120`, `test_propose_update.py:200`, `test_review_premises.py:68`, etc.) assert parsers return `[]`/`{}` rather than raising when no JSON is present.
