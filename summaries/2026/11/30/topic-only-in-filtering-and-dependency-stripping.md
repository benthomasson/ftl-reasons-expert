---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: The `only_in=True` code path strips antecedents to OUT claims; worth checking whether any caller relies on that behavior or whether it silently weakens imported IN beliefs.

## Explanation

`only_in` is specific to the agent-import path, not the generic `import_beliefs` importer.

The flag is threaded through:

- `reasons/import_agent.py:95` — `_normalize_markdown(beliefs_text, only_in=False)`
- `reasons/import_agent.py:98` — `if only_in:`
- `reasons/import_agent.py:131` — `_normalize_json(data, only_in=False)`
- `reasons/import_agent.py:134` — `if only_in:`

The higher-level import functions accept `only_in` at `reasons/import_agent.py:527`, `551`, `569`, and `589`, and pass it into the normalizers at `542`, `559`, `580`, and `597`. The API exposes the same flag at `reasons/api.py:2000` and `reasons/api.py:2092`, forwarding it at `2058`, `2083`, `2146`, and `2171`.

Based on the described behavior, the `if only_in` blocks in `_normalize_markdown` and `_normalize_json` are where OUT claims are normalized without their antecedent lists. That means the importer does not create the SL justification edges that record why those OUT claims are OUT. They may still be added and retracted, but their causal provenance is lost.

### Caller analysis

- The only literal `only_in=True` in the repository is `tests/test_import_agent.py:140`.
- No production code in the observed matches forces `only_in=True`; all API defaults are `only_in: bool = False`.
- `only_in` is still a public API parameter, so an external client could pass `only_in=true`. Repository grep cannot rule out external reliance.
- The `only_in_db` / `only_in_file` variables at `reasons/api.py:3767-3813` are unrelated sync-diff variables, not this flag.

### Contrast with `import_beliefs.py`

`reasons/import_beliefs.py:import_into_network` does not have an `only_in` parameter. It preserves justifications for all claims: it builds `Justification(type="SL", antecedents=deps_in_network, outlist=unless_in_network, ...)` from `depends_on` and `unless`, calls `network.add_node(...)`, and then calls `network.retract(...)` only when the claim status is `STALE` or `OUT`.

So the generic importer records why an OUT claim is OUT. If `only_in=True` strips antecedents from OUT claims in the agent path, that path is lossy by comparison.

### Risk

If an imported IN belief depends on an OUT claim whose antecedents were stripped:

- the IN belief’s own direct `depends_on` list may remain intact,
- but the transitive justification graph below the OUT claim is pruned,
- the OUT claim becomes effectively a manually retracted node,
- and future RMS propagation cannot correctly reinstate that OUT claim or dependents based on its original antecedents.

If the normalizer instead removes OUT claims from IN claims’ antecedent lists, the weakening is more direct: the IN claim is imported with fewer antecedents. The observations do not show which exact mutation is performed.

### What is missing

The observations do not include the bodies of `_normalize_markdown` and `_normalize_json` after `if only_in`, nor the import helper that consumes normalized claims and sets truth values. We also do not see `Network.retract` / recomputation semantics or external API clients. Those are needed to confirm the exact blast radius.

## Topics to Explore

- [function] `reasons/import_agent.py:_normalize_markdown` — Check whether `only_in` clears `depends_on`/`unless` on OUT claims or filters OUT claims entirely.
- [function] `reasons/import_agent.py:_normalize_json` — Confirm the JSON path applies the same mutation and whether it is symmetric with markdown.
- [function] `reasons/import_beliefs.py:import_into_network` — Compare its preservation of SL justifications for STALE/OUT claims with the agent import path.
- [file] `reasons/api.py` — Inspect the import endpoints around lines 2000–2171 to see how `only_in` is exposed and documented.
- [general] `external-only-in-callers` — Search client code, logs, or API usage for `only_in=true`, since the in-repo grep finds only a test.

## Beliefs

- `only-in-true-is-only-invoked-by-test` — The only literal `only_in=True` call in the repository is `tests/test_import_agent.py:140`.
- `only-in-is-threaded-through-import-agent-normalizers` — `reasons/import_agent.py` accepts `only_in` and passes it to `_normalize_markdown`/`_normalize_json` at lines 542, 559, 580, and 597.
- `import-beliefs-preserves-out-claim-justifications` — `reasons/import_beliefs.py:import_into_network` builds SL justifications from `depends_on`/`unless` before retracting STALE/OUT claims.
- `only-in-stripping-is-lossy` — If `only_in=True` clears antecedents on OUT claims, those claims lose the imported justification edges that would allow RMS propagation to reinstate them.
- `api-exposes-only-in` — `reasons/api.py` import endpoints accept `only_in` defaulting to False and forward it to the underlying import functions.
