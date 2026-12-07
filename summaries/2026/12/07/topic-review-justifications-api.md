---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: The API wrapper’s summary contract (`reviewed`, `convert_any`, `keep_all`, `convert_mixed`) is tested but the wrapper implementation is not shown in the observations.

## What the claim asserts

The claim is that the **API wrapper’s summary contract** — specifically the fields/parameters `reviewed`, `convert_any`, `keep_all`, `convert_mixed` — is exercised by tests, but the wrapper implementation that defines and honors those four terms is not visible in the observations.

## What the observations actually show

**The “wrapper” file is a shim.** `reasons_lib/api.py` is only 3 lines (`read_lib_api_wrapper`) and is literally:

```python
"""Backwards-compatibility shim — use ``from reasons.api`` instead."""
from reasons.api import *  # noqa: F401,F403
```

So any wrapper contract is defined by `reasons.api`, not by `reasons_lib.api`.

**The top-level `reasons/api.py` is truncated.** It is 6414 lines (`read_top_level_api_wrapper`), but only lines `0–600` were returned. The `summarize` wrapper lives at **line 1213**, i.e., outside the returned window. The only usable preview of that function is from `find_summary_symbol_definition`/`find_summary_usages`:

- `reasons/api.py:1213` — `def summarize(`
- `reasons/api.py:1226` — `return _pg_dispatch(pg_conninfo, domain_id, "summarize", …)`
- `reasons/api.py:1230` — `return net.summarize(summary_id, text, over, source=source)`

So we can see the dispatch pattern (Postgres branch vs. in-memory `Network` branch) but **not the parameter list or body** — which is exactly the region where `convert_any`, `keep_all`, or `convert_mixed` would have to live if they were part of this signature.

**Tests do exist and pin the contract terms.** `tests/test_summarize.py` (186 lines) covers four classes:
- `TestSummarizeBasic` — create/duplicate/nonexistent-node semantics, and asserts `net.nodes["s"].metadata["summarizes"] == ["a","b","c"]`.
- `TestSummarizeInCompact` — asserts compact output contains `"hidden by summaries"` and `"covers 2 nodes"`.
- `TestSummarizePersistence` — `test_round_trip` asserts `loaded.nodes["s"].metadata["summarizes"] == ["a","b"]` and `"s" in loaded.nodes["a"].metadata["summarized_by"]`, plus cascade after reload.
- `TestSummarizeAPI` — asserts the public API returns `summary_id`, `truth_value`, `over`.

**Downstream contract is visible in `compact.py`.** `reasons/compact.py:120–149` reads `node.metadata.get("summarizes")`, hides covered nodes, and emits `sum_info = f" (covers {len(summarizes)} nodes)"`. That matches the string assertions in the tests, so the *observable* summary contract is enforced here.

**Backend parity exists in both stores.**
- `reasons/network.py:768` — `def summarize(`, with the comment at 777 that “The summary is IN when ALL summarized nodes are IN (SL justification).”
- `reasons/pg.py:1726` — `def summarize(...)`, with `metadata = {"summarizes": list(over)}` at 1752 and `"summarized_by"` maintenance at 1788–1791.

**One `reviewed` site is visible.** `reasons/mcp_server.py:297` does `"reviewed": result["reviewed"]` — i.e., a passthrough of an upstream key. That confirms a `reviewed` field exists somewhere in the result envelope, but not what produces it.

## Where the claim is empirically weak

- `reviewed`: only present as `reviewed_at` timestamps (many sites, e.g. `reasons/pg.py:731`, `reasons/api.py:979`, `reasons/api.py:1936`) and as the passthrough at `reasons/mcp_server.py:297`. There is **no visible code where `reviewed` is a top-level summary-contract key**.
- `convert_any`, `keep_all`, `convert_mixed`: **zero matches** anywhere in the observations. Not in `tests/test_summarize.py`, not in `tests/test_any_mode.py`, not in the 600-line preview of `reasons/api.py`, not in `network.py`, `pg.py`, or `compact.py`. Only `any_mode` (a different, related concept) appears at `reasons/api.py` in `add_node`/`add_justification` and in `tests/test_any_mode.py`.

So the accurate statement is narrower than the claim: **the `summarize` API is tested and its backend/metadata contract is shown, but the function body at `reasons/api.py:1213` is outside the fetched window — and three of the four named terms (`convert_any`, `keep_all`, `convert_mixed`) do not appear in the observations at all.** If those tokens really are the wrapper’s contract, the observations are insufficient to confirm it; they may belong to a migration/conversion helper that wasn’t captured by the symbol searches.

## What would resolve this

- Read `reasons/api.py` from line ~1200 to ~1250 to see the actual `summarize` signature and body.
- Grep the whole repo (not just the already-run `summarize` symbol search) for `convert_any`, `keep_all`, `convert_mixed`, and for `"reviewed"` as a literal — these were not targeted by the observations.
- Read `reasons/mcp_server.py` around line 297 to see which upstream `result` dict supplies the `reviewed` key and how it is built.

## Topics to Explore

- [file] `reasons/api.py` — Open lines ~1200–1250 to read the full `summarize` signature and body at the definition at line 1213
- [function] `reasons/api.py:summarize` — Confirms the dispatch to `_pg_dispatch` vs. `net.summarize` and whether any of `convert_any`/`keep_all`/`convert_mixed` are parameters here
- [function] `reasons/network.py:summarize` — Shows how the SL justification with `label="summarizes"` and the `summarized_by` back-reference are created
- [file] `reasons/mcp_server.py` — Starting around line 297, trace how the `"reviewed"` key on the result dict is populated
- [general] `convert-any-keep-all-convert-mixed-search` — A repo-wide literal search for these three identifiers, which are not present in the current observation set

## Beliefs

- `reasons-lib-api-is-shim` — `reasons_lib/api.py` is a 3-line backwards-compatibility shim that re-exports `reasons.api`, so all wrapper behavior lives in `reasons/api.py`.
- `summarize-dispatch-to-backend` — `api.summarize` routes to `_pg_dispatch(..., "summarize", ...)` when `pg_conninfo` is provided and otherwise calls `Network.summarize` (`reasons/api.py:1226` and `1230`).
- `summarize-contract-enforced-by-metadata` — The visible summary contract is implemented via node metadata keys `summarizes` and `summarized_by`, consumed in `reasons/compact.py:120–149` to hide covered nodes and emit `" (covers N nodes)"`.
- `summarize-persists-across-reload` — `tests/test_summarize.py::TestSummarizePersistence::test_round_trip` asserts that `metadata["summarizes"]` and back-references survive `Storage.save`/`Storage.load` and continue to cascade.
- `reviewed-key-is-passthrough-in-mcp-server` — The only non-timestamp occurrence of `reviewed` in the observations is `"reviewed": result["reviewed"]` at `reasons/mcp_server.py:297`, meaning the producing code for that field was not captured.
