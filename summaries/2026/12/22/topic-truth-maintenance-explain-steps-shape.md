---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Where `explain_steps` (with `antecedents`, `label`, `outlist`) is produced, to verify the field names used here.

# Where `explain_steps` Is Produced

**Short answer:** `explain_steps` is produced by `Network.explain()` in `reasons/network.py` and passed *into* `report_belief()` as a parameter. `reasons/report_belief.py` is a pure consumer — it never constructs the list. The field names (`antecedents`, `outlist`, `label`) trace back to the `Justification` dataclass in `reasons/__init__.py`, and the serialized/dict form of justifications reuses those exact names throughout the codebase.

## The Production Chain

1. **Schema source — `Justification` dataclass** (`reasons/__init__.py:20-21`):
   - `antecedents: list[str] = field(default_factory=list)` — the "inlist" (must be IN)
   - `outlist: list[str] = field(default_factory=list)` — must be OUT
   - Plus `type` and `label` — confirmed by the equality comparison in `reasons/import_agent.py:75-76` (`a.type != b.type or a.antecedents != b.antecedents or a.outlist != b.outlist or a.label != b.label`) and construction at `import_agent.py:227` (`outlist=outlist, label=label`).

2. **Producer — `Network.explain()`** (`reasons/network.py`): This file's source is **not in the observations**, but its role is confirmed by `tests/test_outlist.py` (`TestOutlistExplain`):
   ```python
   steps = net.explain("x")
   assert steps[0]["truth_value"] == "IN"
   assert steps[0]["outlist"] == ["y"]
   # violated case:
   assert steps[0]["violated_outlist"] == ["y"]
   ```
   So `explain()` returns a **list of step dicts**, with `steps[0]` being the queried node itself, carrying justification-derived fields.

3. **Consumer — `reasons/report_belief.py`**: `report_belief(node_id, node_detail, explain_steps, premises_data, ...)` at line 179 accepts the list and forwards it to `_build_structured_report` (line 188) and `_format_data_for_prompt` (line 202). Both helpers iterate `for step in explain_steps:` (lines 58 and 132).

4. **Test fixtures** (`tests/test_report_belief.py:36, 65, 90, 104, 123`): These construct `explain_steps = [...]` literals passed to `report_belief` (lines 51, 80, 95, 114, 131) — they're the closest thing to schema documentation for the step dicts, but **their contents were not returned in the observations**.

## Field-Name Verification

| Field | Defined at | Verified in dict form |
|---|---|---|
| `antecedents` | `reasons/__init__.py:20` | `derive.py:133` (`j.get("antecedents", [])`), `derive.py:401`, `import_agent.py:115` |
| `outlist` | `reasons/__init__.py:21` | `tests/test_outlist.py` (`steps[0]["outlist"]`), `derive.py:364`, `import_agent.py:149` |
| `label` | `Justification` field | `import_agent.py:116` (`"outlist": outlist, "label": None`), `import_agent.py:227`, round-trip test (`j.label == "default unless Y"`) |

The serialized-justification dict shape `{type, antecedents, outlist, label}` is explicitly documented in the comment at `reasons/import_agent.py:90`. The names are consistent between the dataclass and all dict-form usages — there's no renaming in serialization.

## Caveats — What the Observations Don't Prove

- **`Network.explain()`'s full step schema is unobserved.** The observed tests only assert `truth_value`, `outlist`, and `violated_outlist` on steps. That `antecedents` and `label` appear on steps is *inferred* from `report_belief.py`'s usage and the existence of the test fixtures — it is not directly asserted anywhere we can see. To verify, read `reasons/network.py`'s `explain()` method.
- **The consuming loop bodies are missing.** We see `for step in explain_steps:` at `report_belief.py:58` and `:132`, but not which keys are accessed or whether access is defensive. The codebase convention for justification dicts is `.get()` with defaults (`derive.py:133, 363-364`), but `report_belief.py` could differ.
- **The wiring call site is missing.** Something (likely the CLI or `reasons/api.py`) must call `net.explain(node_id)` and pass the result to `report_belief()`. That call site wasn't captured, so the producer→consumer chain is inferred rather than observed end-to-end.
- **Don't conflate `outlist` with `violated_outlist`.** The latter is an explain-time computed field (present when an outlist node is IN, per `TestOutlistExplain`) and is *not* part of the `Justification` schema.

## Topics to Explore

- [function] `reasons/network.py:explain` — The actual producer of `explain_steps`; confirm the exact dict keys emitted per step (especially whether `antecedents` and `label` are copied in, alongside `truth_value`, `outlist`, `violated_outlist`)
- [file] `reasons/report_belief.py` — Lines ~54-70 and ~125-145 reveal which step keys are accessed and whether access is defensive (`.get()` with defaults) or direct indexing
- [file] `tests/test_report_belief.py` — The `explain_steps` literals at lines 36, 65, 90, 104, 123 act as executable schema documentation for the step dicts
- [general] `explain-steps-dataflow` — Trace the CLI/api call site that chains `Network.explain()` output into `report_belief()` to confirm the full producer→consumer path
- [file] `reasons/__init__.py` — The `Justification` dataclass definition is the single source of truth for the `antecedents`/`outlist`/`label` field names

## Beliefs

- `network-explain-produces-explain-steps` — `explain_steps` originates from `Network.explain()` in `reasons/network.py`; `reasons/report_belief.py` only receives it as a parameter (line 179) and never constructs it
- `justification-contains-antecedents-outlist-label` — The `Justification` dataclass in `reasons/__init__.py` defines `antecedents` (line 20) and `outlist` (line 21) plus `type` and `label`, and these names carry over unchanged into serialized justification dicts (`import_agent.py:90`)
- `explain-step-has-truth-value-and-outlist-keys` — Each step returned by `Network.explain()` is a dict containing at least `truth_value` and `outlist` keys, per assertions in `tests/test_outlist.py` (TestOutlistExplain)
- `violated-outlist-is-explain-computed` — `violated_outlist` appears on explain steps when an outlist node is IN, but it is not a `Justification` schema field
- `serialized-justifications-accessed-defensively` — The codebase convention for reading justification dicts is `j.get("antecedents", [])` / `j.get("outlist", [])` with defaults, as seen in `reasons/derive.py:133` and `363-364`
