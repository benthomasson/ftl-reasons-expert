---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Whether the 15 `json.JSONDecodeError` sites should be wrapped behind a single `parse_json_text()` helper so future `json5` adoption (or BOM handling) is localized.

# Should the 15 `JSONDecodeError` sites be consolidated behind a single `parse_json_text()`?

**Short answer:** Yes for the ~14 LLM-response parsers — that is exactly the kind of cross-cutting concern a helper should own (parser identity, BOM stripping, error taxonomy). But the framing is misleading: the 15 handlers are *not* the whole surface, and at least one (`reasons/pg.py:1150`) is a persistence concern where strict JSON is arguably a feature, not a bug.

## What the data actually shows

### 1. The 15 handlers are heterogeneous, not 15 copies of the same thing

Grouping the sites by role:

- **LLM-output parsers (14 of 15).** Each handler sits directly downstream of a `json.loads(...)` inside or next to a `parse_*_response`-style function:
  - `reasons/ask.py:125` — wraps `json.loads(line)` at `:122`
  - `reasons/llm.py:130` — wraps `json.loads(output)` at `:129` inside `_parse_cli_json` (`:123`)
  - `reasons/repair.py:155, 212, 234` — inside `parse_match_response` (`:143`), `parse_triage_response` (`:204`), `parse_soften_response` (`:226`)
  - `reasons/repair.py:319, 561` — wrap `json.loads(raw) if isinstance(raw, str) else raw`
  - `reasons/repair_premises.py:89`, `reasons/review.py:192`, `reasons/review_justifications.py:75`, `reasons/review_premises.py:94`, `reasons/verify.py:102`, `reasons/propose_update.py:176`, `reasons/api.py:4846` — same pattern.
- **Persistence / row decoding (1 of 15).** `reasons/pg.py:1150` is far from every `json.loads` in that file (`:371, 416, 631, 665, 694, 708, 710, 772, 1150`), so it is almost certainly decoding stored metadata. Loosening this to `json5` would weaken a data-integrity check, not improve robustness.

### 2. The handler count badly understates the surface

The observation reports **202** `json.loads`/`json.load` call sites but only 30 are listed and only 15 have a `JSONDecodeError` handler. In other words, ~90% of JSON parsing today is *unhedged* — a swap to `json5` there either doesn't happen, or the behavior change is silent. Wrapping "the 15 sites" won't localize `json5` adoption unless you also convert the other ~187 call sites. That is a much larger change.

Additionally, several call sites are structured in ways a `parse_json_text(str)` helper cannot absorb without a sibling:

- **File objects:** `reasons/api.py:5457`, `reasons/api.py:5521` (`_json.load(f)`), `reasons/build_wiki.py:378` (`json.load(f)`) — these need `parse_json_file(path)` or a `f.read()` refactor, not a text helper.
- **Byte streams:** `reasons/mind_service.py:75` (`json.loads(resp.read().decode("utf-8"))`), `reasons/embeddings.py:135` (`json.loads(raw.decode("utf-8"))`).

### 3. BOM handling argues strongly *for* a helper — and *for* a sibling

There is currently no `utf-8-sig`, no BOM stripping, and no `parse_json_text` (`existing_json_parse_or_bom_mentions` is empty). The concrete code smell is:

- `reasons/api.py:4240` — `theirs_path.read_text()` with **no encoding** (locale-dependent).
- `reasons/api.py:4190` — `read_text(encoding="utf-8")` then `json.loads(...)`. `utf-8` does **not** strip a leading `\ufeff`, so a BOM still raises `JSONDecodeError`.

A `parse_json_text()` that does `text.removeprefix("\ufeff")` before `json.loads` fixes both string-based call sites in one place. But the file-based `json.load(f)` sites still need `utf-8-sig` on the open call — a `parse_json_file()` sibling is the cleanest fix there. **One helper is not enough; two are.**

### 4. Error-taxonomy inconsistency is a real, near-term win

The current handlers raise three different shapes: `JSONDecodeError` alone, `(JSONDecodeError, ValueError)`, and `(JSONDecodeError, TypeError)`:
- `reasons/llm.py:130` — `(json.JSONDecodeError, ValueError)`
- `reasons/repair.py:319`, `reasons/repair.py:561`, `reasons/verify.py:102` — `(json.JSONDecodeError, TypeError)` (because `raw` may be non-str at `:318`/`:560`)

A helper that normalizes input (coerce/require `str`) and raises a single `JSONParseError` would collapse those tuple-catches at four sites. This is a stronger argument than `json5` — it delivers value even if `json5` is never adopted.

### 5. `json5` introduces a dependency — and changes the contract

`pyproject.toml` currently has `dependencies = []`. Adopting `json5` adds a runtime dependency and, more importantly, changes the grammar to accept unquoted keys, single quotes, and trailing commas. For LLM output that is a feature; for export/import round-trips and DB rows it can silently mask producer bugs (like the missing `encoding="utf-8"` at `api.py:4240`). Prefer **two functions**:

- `parse_json_text(text)` — strict, BOM-stripped, raises a `JSONParseError`.
- `parse_lenient_json_text(text)` — `json5.loads` behind the same interface, used only by LLM parsers.

Then `json5` adoption is localized to a single function body and cannot leak into `import_json`/`pg` row decoding.

## Recommendation

1. Add `reasons/jsonutil.py` with `parse_json_text(str) -> Any` (BOM-strip + strict `json.loads` + domain exception) and `parse_json_file(Path)` (`utf-8-sig`).
2. Route the **14 LLM parsers** through `parse_json_text`. Start with `reasons/repair.py` (5 sites) and `reasons/llm.py:123` (`_parse_cli_json`) — once those collapse, the pattern is obvious.
3. Do **not** route `reasons/pg.py:1150` or the DB-row decoders through the lenient parser; strict parsing there is a bug-detector.
4. If/when you adopt `json5`, add `parse_lenient_json_text` and call it only from the LLM parsers. Add a test fixture reproducing a real `json5`-only failure mode (single-quoted keys, trailing comma) and one reproducing a BOM.
5. Before refactoring the ~200 loads, get the full (non-truncated) inventory — the observations only show 30 of 202 and several counts are internally inconsistent (e.g., `canonical_package_usage_in_tests` reports 0 matches, but `tests/test_import_json.py` clearly contains `from reasons import Justification` at line 5). Don't size the change from these numbers.

**Verdict:** Yes — but define the helper around **LLM output**, add a separate file-based helper for BOM, and leave persistence-layer parsing strict. Treat `json5` as an opt-in lenient variant, not a global swap.

## Topics to Explore

- [file] `reasons/repair.py` — Contains 5 of the 15 handlers and shows both `JSONDecodeError`-only and `(JSONDecodeError, TypeError)` catches; the best single file to pilot the refactor.
- [function] `reasons/llm.py:_parse_cli_json` — Closest thing to an existing canonical LLM-JSON parser; compare its error semantics before extracting a shared `parse_json_text`.
- [general] `json-loads-inventory` — Rebuild the full list of `json.loads`/`json.load` sites (the observation truncated 202 to 30) and classify each as LLM-output, byte-stream, or trusted data.
- [file] `reasons/pg.py` — Persistence layer where strict parsing is a contract; use it to decide the boundary between strict and lenient parsers.
- [file] `tests/test_import_json.py` — Existing import coverage; also reveals the `canonical_package_usage_in_tests` observation is unreliable.

## Beliefs

- `no-json5-or-bom-handling-exists-today` — The pattern `parse_json_text|json5|utf-8-sig|BOM` matches zero occurrences across the codebase.
- `json5-not-declared-dependency` — `pyproject.toml` declares `dependencies = []`; adopting `json5` requires adding a runtime dependency.
- `json-loads-sites-outnumber-decodeerror-handlers` — There are 202 `json.loads`/`json.load` matches vs. 15 `except json.JSONDecodeError` handlers, so most parsing is currently unhedged.
- `llm-parser-handlers-co-catch-valueerror-or-typeerror` — `reasons/llm.py:130` catches `(JSONDecodeError, ValueError)`; `reasons/repair.py:319`, `reasons/repair.py:561`, and `reasons/verify.py:102` catch `(JSONDecodeError, TypeError)`.
- `file-based-json-load-requires-separate-helper` — `reasons/api.py:5457`, `reasons/api.py:5521`, and `reasons/build_wiki.py:378` use `json.load(f)` and cannot be served by a text-only `parse_json_text(str)` without refactoring to `f.read()`.
- `utf8-read-does-not-strip-bom` — `reasons/api.py:4190` reads with `encoding="utf-8"` (not `utf-8-sig`), so a leading BOM would still reach `json.loads`; `reasons/api.py:4240` calls `read_text()` with no encoding at all.
