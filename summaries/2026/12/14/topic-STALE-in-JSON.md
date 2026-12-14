---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Worth checking whether JSON exports ever emit `"STALE"`; `_normalize_json` currently only treats `"OUT"` as out.

## What `_normalize_json` is and who calls it

`_normalize_json` is defined once, at `reasons/import_agent.py:131`, with signature `def _normalize_json(data, only_in=False):`. It has four call sites, all on claim-ingestion paths:

- `reasons/import_agent.py:559` and `:597` — the agent/belief import path
- `reasons/api.py:2027` and `:2115` — the functional API's JSON import entry points (imported at `api.py:2021` / `:2109`)

So this function is the single gate through which node-shaped JSON becomes `network` nodes on both the CLI and API sides. Anything it mis-reads about truth value is silently wrong everywhere.

## The actual check inside it

The only out-detection line we can see is `reasons/import_agent.py:141`:

```python
is_out = ndata.get("truth_value") == "OUT"
```

Two things matter here:

1. It reads the **`truth_value`** key, not `status`.
2. Its value domain is only `{"IN", "OUT"}`.

Compare the *other* claim path in the same file, `reasons/import_agent.py:105`:

```python
is_out = c["status"] in ("STALE", "OUT")
```

That one reads **`status`** and does treat `STALE` as out. So `import_agent.py` already contains both conventions — one that understands STALE and one that does not — and they are not shared.

## Where `"STALE"` actually comes from

STALE is not a stored truth value anywhere in the network model. The evidence:

- **Retraction writes only OUT.** `reasons/network.py:162–175` sets `node.truth_value = "OUT"` and logs `"retract"`; the same assignment appears at `import_agent.py:312`, `:415`, `:468`, and the serialized dict literal at `network.py:889` uses `"truth_value": "OUT"`. `derive.py:613` and `network.py:974` likewise only ever deal in `OUT`.
- **Markdown export *derives* STALE from metadata.** `export_markdown.py:54–55`:
  ```python
  if status == "OUT" and (node.metadata.get("stale_reason") or node.metadata.get("retract_reason")):
      status = "STALE"
  ```
  So STALE is a presentation label computed at export time from `stale_reason` / `retract_reason`, layered on top of an `OUT` node. `export_card.py` confirms the model is binary: `out_count = total - in_count` with no STALE bucket anywhere.
- **STALE is a verdict, not a state.** `verify.py:4` and `:24` define CONFIRMED/STALE/PARTIAL/INCONCLUSIVE; `api.py:4694` (`elif v == "STALE":`) and `cli.py:2583`/`:4112` turn a STALE verdict into a retraction. The node ends up `OUT`.

So for a **network JSON export**, STALE should never appear as a `truth_value` — a stale belief exports as `truth_value: "OUT"` plus a `stale_reason` in metadata.

## Why the question is still worth asking

Two gaps make the audit necessary rather than dismissible:

1. **Claim-shaped JSON is a different format.** `reasons/pg.py:2481` does `if claim["status"] in ("STALE", "OUT"):` and `reasons/import_beliefs.py:271` does the same — both consume payloads that carry `status`, including `STALE`, and both retract them. `_normalize_json` is called on payloads from the API and import-agent paths, which could plausibly carry `status` rather than `truth_value`. If they do, line 141 may not fire at all (wrong key), and even if the key were right it would still miss `"STALE"`.
2. **The asymmetry is already a bug-shaped smell.** `import_agent.py:105` accepts `(STALE, OUT)`; `import_agent.py:141` accepts only `OUT`. Same file, same concept, two answers. A payload that round-trips through the `:105` path retracts correctly; one that lands on `_normalize_json` would import as `IN` — silently *un-retracting* a belief, which is the more dangerous failure direction.

`tests/test_roundtrip.py:202` asserts `"[STALE]" in md` survives a roundtrip, but that test goes through the markdown importer, not `_normalize_json` — so it would not catch this.

## What's missing to answer definitively

- The full body of `_normalize_json` (`reasons/import_agent.py:131` onward — only line 141 is visible). We cannot tell whether it also consults a `status` key, or whether `only_in=True` is what suppresses STALE handling.
- The network JSON serializer itself. The JSON-export search returned 324 hits, but every shown match is `json.dumps` inside `reasons/mcp_server.py`, `reasons/hf.py`, or `reasons/ask.py` — i.e. tool responses, not the `network.json` writer. We need `Network.to_dict` / `to_json` / the `reasons export-json` CLI command to confirm the emitted key name and value domain.
- A sample exported `network.json` with at least one stale belief.

**Provisional conclusion:** network JSON almost certainly never emits `"truth_value": "STALE"` (only `OUT` + metadata), so line 141 is *probably* correct for network JSON — but it is fragile, because it hard-codes one key and one value while the sibling path at `:105` has already decided STALE counts as out. The safe fix is `is_out = ndata.get("truth_value") == "OUT" or ndata.get("status") in ("STALE", "OUT")`, plus a test that imports a claim JSON with `"status": "STALE"` and asserts the node lands `OUT` / retracted.

## Topics to Explore

- [function] `reasons/import_agent.py:_normalize_json` — Read the full body (lines 131–~160) to see whether it inspects a `status` key at all, and what `only_in=True` does to the out-detection branch.
- [general] `network-json-serializer` — Find the actual `network.json` writer (`Network.to_dict`/`to_json` or the `export-json` CLI) to confirm which key it emits and that its value domain is exactly `{IN, OUT}`.
- [file] `reasons/export_markdown.py` — Shows STALE being derived from `stale_reason`/`retract_reason` at export time rather than stored, which is the crux of the whole question.
- [file] `reasons/import_beliefs.py` — The markdown importer that *does* accept STALE (lines 75, 271); its asymmetry with `_normalize_json` is the likely inconsistency.
- [file] `tests/test_roundtrip.py` — Line 202 asserts `[STALE]` survives a roundtrip, but only via markdown; worth checking whether any test exercises the JSON leg with a STALE claim.

## Beliefs

- `network-truth-value-is-binary-in-out` — Node `truth_value` is only ever assigned `"IN"` or `"OUT"`; retraction sets `"OUT"` at `reasons/network.py:162–175` and never writes `"STALE"`.
- `markdown-export-derives-stale-from-metadata` — `export_markdown.py:54–55` emits `STALE` only for an `OUT` node whose metadata holds `stale_reason` or `retract_reason`.
- `normalize-json-only-checks-truth-value-out` — `_normalize_json`'s out test at `reasons/import_agent.py:141` reads `ndata["truth_value"]` and compares it to `"OUT"` alone.
- `import-agent-maps-stale-to-out` — The sibling claim path at `reasons/import_agent.py:105` treats both `"STALE"` and `"OUT"` as out, contradicting `_normalize_json`'s narrower check.
- `import-beliefs-and-pg-retract-stale-status` — `reasons/import_beliefs.py:271` and `reasons/pg.py:2481` both retract claims whose `status` is `"STALE"` or `"OUT"`, so claim JSON is a format where STALE legitimately appears.
