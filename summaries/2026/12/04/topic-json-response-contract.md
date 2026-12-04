---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Whether the codebase expects a single shared "lenient JSON loader" or each module re-implements tolerance locally (currently it looks per-module).

# Analysis: Is there a shared lenient JSON loader, or per-module tolerance?

## Verdict

**Per-module. There is no single shared "lenient JSON loader" in this codebase.**

Three independent signals support this:

1. **No lenient-JSON terminology exists.** The `lenient_json_terms` pattern `(?i)(lenient|loose|tolerant|robust|forgiving).{0,80}json|json.{0,80}(lenient|loose|tolerant|robust|forgiving)` returns **0 matches**. Nothing in the codebase is *named* or *documented* as a lenient/tolerant/forgiving JSON parser.

2. **No conventional shared-helper name is used.** The `json_helper_name_occurrences` pattern (`extract_json|parse_json|load_json|json_loads|loads_lenient|lenient_loads|parse_llm_json|_parse_json|_json_loads`) also returns **0 matches**. There is no `json_utils.parse_json_loose(...)` — not even a plain `parse_json` helper. Modules call `json.loads` **directly**.

3. **`json.loads` / `json.load` / `JSONDecodeError` appear 208 times across modules.** This is the signature of tolerance being re-dealt locally at each call site rather than funnelled through one helper.

## Where tolerance actually lives (and how uneven it is)

### Local try/except around LLM output — `reasons/llm.py`
```python
# reasons/llm.py:129
data = json.loads(output)
# reasons/llm.py:130
except (json.JSONDecodeError, ValueError):
```
This is the one place that clearly treats parsing as fallible *because the input is LLM output* (i.e. semi-structured text). It's local to the LLM module, not exposed as a reusable `loads_lenient`.

### Local try/except around a streamed line — `reasons/ask.py`
```python
# reasons/ask.py:122
obj = json.loads(line)
# reasons/ask.py:125
except json.JSONDecodeError:
```
Again: a single call site protecting a *streaming* source, with no shared helper extracted.

### Mostly-bare `json.loads` in `reasons/pg.py`
`reasons/pg.py` contains ~25 `json.loads(...)` calls against stored DB columns (`meta`, `metadata`, `ants`, `outs`, `outlist`, `ng_nodes`, `ids`). Only **one** of them is wrapped in `except json.JSONDecodeError` (`reasons/pg.py:1146`–`1150`, extracting an ID list from a regex match). The rest — e.g. `reasons/pg.py:371, 416, 631, 665, 694, 708, 710, 772, 829, 883, 972, 974, 983, 1101, 1248, 1281, 1295, 1304, 1306, 1360, 1390, 1392, 1410` — are bare, implicitly trusting that whatever is stored is valid JSON.

### Bare `json.loads` on an HTTP response — `reasons/mind_service.py`
```python
# reasons/mind_service.py:75
return json.loads(resp.read().decode("utf-8"))
```
No local guard in the observation; any tolerance would be the caller's responsibility.

**Net effect:** tolerance is *ad hoc*. The LLM-output path tolerates; the DB-metadata path generally does not; whether a given call is defended depends on the file and line, not on a project-wide policy.

## Comparison: the codebase already knows how to share

`llm_utility_imports` shows **30 sites** import `invoke_model` (and related symbols like `reset_cost_tracker`, `format_cost_summary`) from `.llm`. So the pattern "one central module owns the tricky bit (LLM I/O) and everyone imports it" is already established here — it's just *not* applied to JSON parsing. Similarly, `reasons_lib/llm.py`, `reasons_lib/derive.py`, `reasons_lib/propose_update.py`, `reasons_lib/ask.py` are 3-line shims that `from reasons.X import *` — a backwards-compatibility layer, not a place where parsing logic lives.

So a shared lenient loader **could** be added symmetrically to `reasons/llm.py` (or a new `reasons/json_utils.py`) with a one-line re-export in `reasons_lib/`, but as of this snapshot no such module exists.

## What's missing from the observations

- The full bodies of `reasons/pg.py` `json.loads` call sites (we only see the line text, not whether they're inside try/except higher up).
- Whether `invoke_model` returns parsed JSON or raw strings — this determines whether `reasons/llm.py:129` is the *only* LLM-parse surface or one of several.
- Whether callers of `reasons/mind_service.py:75` wrap the call in try/except (i.e. where tolerance for HTTP JSON actually lives).
- Tests or fixtures that assert acceptable malformed-JSON behaviour (none observed).

## Beliefs

- `lenient-json-loader-does-not-exist` — No function, class, or module matching `lenient|loose|tolerant|robust|forgiving` + `json` is present in the codebase (`lenient_json_terms.total_count == 0`).
- `no-conventional-json-helper-name` — There is no `parse_json`/`load_json`/`extract_json`/`loads_lenient`-style helper (`json_helper_name_occurrences.total_count == 0`); modules call `json.loads` inline.
- `json-parsing-is-inline-at-208-sites` — Direct `json.loads`/`json.load`/`JSONDecodeError` usages total 208, spread across at least 4 modules (`ask.py`, `llm.py`, `mind_service.py`, `pg.py`).
- `llm-output-parsing-tolerance-is-local-to-llm-module` — The `try/except (json.JSONDecodeError, ValueError)` around `json.loads(output)` at `reasons/llm.py:129-130` is the only guarded LLM-output JSON parse observed.
- `pg-metadata-parsing-is-mostly-unguarded` — Only one of ~25 `json.loads` calls in `reasons/pg.py` is shown with an `except json.JSONDecodeError` (line 1150); stored metadata is generally parsed with bare `json.loads`.
- `invoke-model-is-the-established-shared-utility` — 30 import sites across the package import from `.llm`, showing a shared-utility convention already exists for LLM I/O that could be mirrored for JSON.
- `reasons-lib-is-a-compatibility-shim` — Files in `reasons_lib/` are 3-line `from reasons.X import *` re-exports, so any shared loader added under `reasons/` would need a matching shim to stay importable via `reasons_lib`.
