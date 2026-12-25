---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: the code path invoked by `api.add_justification(..., cp="a")` (`tests/test_add_justification.py:176–183`); Doyle's conditional-proof rule is not visible in the supplied scratch and is the remaining piece of the TMS to understand.

# The code path behind `api.add_justification("b", cp="a")`

## 1. The call site

`tests/test_add_justification.py:176–183` (`TestAPIAddJustification.test_add_cp_justification`):

```python
api.add_node("a", "Premise A", db_path=db)
api.add_node("b", "Derived B", sl="a", db_path=db)

result = api.add_justification("b", cp="a", db_path=db)
assert result["new_truth_value"] == "IN"

node = api.show_node("b", db_path=db)
assert len(node["justifications"]) == 2
assert node["justifications"][1]["type"] == "CP"
```

Setup: `a` is a premise (IN by default). `b` gets its **first** justification at creation time — `sl="a"` builds an `SL` justification with `a` as antecedent — so `b` derives IN. The call under study appends a **second** justification built from `cp="a"`. The `db` fixture calls `api.init_db(db_path=str(tmp_path / "reasons.db"))`, so the API layer is sqlite-backed, unlike the in-memory `Network` tests in the same file.

## 2. Which `add_justification` runs

There are two definitions, and they are *not* the same surface:

- `reasons/api.py:406` — `def add_justification(` (multi-line signature, parameters not visible in the scratch). This is the one the test hits: the test imports `api` from `reasons`.
- `reasons/mcp_server.py:204` — `def add_justification(node_id: str, sl: str = "", unless: str = "", label: str = "") -> str:` — a FastMCP tool wrapper (`@mcp.tool()` at line 203). **Its signature has no `cp` parameter** and it returns a `str`, not a dict. So CP justifications are, per the visible signature, creatable only through the Python API — the MCP tool surface is SL-only. (It also has a `label` param that never appears in the API tests — the two layers' vocabularies have drifted.)

## 3. The API-layer contract, reconstructed from the test class

Even without the body of `api.py:406`, the sibling tests pin down its contract:

- Accepts `sl`, `unless`, `cp`, `namespace`, `db_path` keywords; raises `ValueError` matching `"Must provide"` when none of sl/unless/cp is given (`test_add_justification_no_args_raises`).
- Namespaces prefix node ids: `result["node_id"] == "ns:b"` (`test_add_justification_with_namespace`).
- Returns a change report dict with at least `node_id`, `old_truth_value`, `new_truth_value` (and `changed`, per the Network-layer tests).
- Persists justifications so `api.show_node` reads them back (`test_add_justification_persists`; the CP test's `justifications[1]["type"] == "CP"` proves round-trip serialization).

So the function almost certainly: validates kwargs → builds a `Justification` → loads/rebuilds a `Network` from the DB → calls `Network.add_justification` → persists the new justification row plus updated truth values → returns the change report. That's inference, but every piece is corroborated by a test.

The field mapping is strongly suggested by the `Justification(type="SL", antecedents=[...], outlist=[...])` constructions in the Network tests, cross-referenced with Doyle's vocabulary (see §6): `sl` → `antecedents` (Doyle's *inlist*), `unless` → `outlist`, and `cp` → most plausibly the **consequent** slot of a CP justification. On that reading, `cp="a"` alone produces `CP(consequent="a", antecedents=[], outlist=[])`, and `cp` might compose with `sl`/`unless` to fill the other slots. The test can't confirm this — that's the gap.

## 4. What it hands off to: `Network.add_justification`

The Network-layer tests (`TestNetworkAddJustification`) establish what the API is delegating to:

- Appends the justification and **registers the target as a dependent on every antecedent and outlist node** (`test_add_justification_registers_dependents`: `"b" in net.nodes["a"].dependents`, `"b" in net.nodes["e"].dependents`). That registration is what makes later retractions re-derive `b` (`test_added_justification_keeps_node_in_after_retract`, `test_add_justification_with_outlist`).
- Re-derivation **cascades to dependents**, reported via `result["changed"]` (`test_add_justification_cascades`).
- SL validity rule: valid iff **all antecedents are IN and all outlist nodes are OUT**.
- Unknown node → `KeyError` matching `"not found"`.
- Retracted nodes stay in the DB — CLAUDE.md:95 calls this "Doyle's insight: enables restoration without rederivation."

The CP validity rule would live in this layer (or in the `Justification` model, imported from the `reasons` package root) — and **none of that code is in the scratch**.

## 5. Why the CP rule is invisible here — including a search artifact

Two greps explain the blind spot:

- `"conditional"` → **0 matches in code and 0 in docs**. Nobody in this repo ever writes "conditional proof"; the concept exists only as the bare token `"CP"`.
- `"cp"` → 254 matches, but the surfaced ones are all the substring **"mcp"** — `mcp_client.py:14` (`from mcp import ClientSession...`), `mcp_server.py:57` (`@mcp.tool()`), etc. The genuine CP handling in `reasons/api.py` and `reasons/network.py` is buried among the undisplayed matches. Re-search with word boundaries (`cp=`, `"CP"`, `type="CP"`) to surface it.

**The observations are therefore insufficient to answer the core question.** What's missing: the body of `reasons/api.py:406`; the `Justification` model definition; `reasons/network.py`'s labeling/validity routine; the DB schema for justification rows; and any test in which CP validity is decisive.

## 6. Doyle's CP rule — what to look for in the missing code

The repo anchors itself to Doyle's 1979 TMS (README.md:3, CLAUDE.md:5; citation at README.md:243). In that paper, justifications come in two forms:

- **SL(inlist, outlist)** — valid iff every inlist node is IN and every outlist node is OUT. That's exactly what the Network tests demonstrate.
- **CP(consequent, inlist, outlist)** — records a *conditional proof*: "were the inlist nodes IN and the outlist nodes OUT, the consequent would be IN." A CP justification for node N is valid iff the consequent is IN, the inlist is all IN, the outlist is all OUT, **and the consequent's support is well-founded with respect to N** — N's own belief must not be part of what keeps the consequent IN (no support cycle through N).

The motivation: a single-context TMS can't hold hypothetical worlds, so "assume H, derive C, conclude H→C" gets flattened into a justification that is re-checked against current labels whenever relevant nodes change. Doyle himself treats CP as the fiddly part of the paper (restricted checking, possible conversion into SL justifications), and many later TMS implementations dropped it entirely — which is why it feels like the odd piece here.

Mapping onto this call, `cp="a"` on node `b` most plausibly means: `b` is IN as long as `a` (the consequent) is IN, with `a`'s support not running through `b`. In this specific test that behaves identically to another `SL([a], [])` — which leads to the sharpest observation:

## 7. The catch: this test doesn't actually test CP semantics

Look at what the assertions pin down. `b` is IN **before** the call via its `SL(a)` justification, and `a` never leaves IN in this test. So `result["new_truth_value"] == "IN"` holds *no matter how CP validity is evaluated* — the test would pass even if CP justifications were treated as never-valid. The only things genuinely verified: (1) the call accepts `cp=` without raising, (2) a second justification row persists, (3) its serialized type is `"CP"`. The CP rule — "the remaining piece of the TMS" — is untested in this file. A discriminating test would give `b` *only* the CP justification and then retract or manipulate the `cp` node, checking whether `b` follows it.

## 8. Summary of the path

```
test_add_cp_justification (tests/test_add_justification.py:176–183)
  └─ api.add_justification("b", cp="a", db_path=db)      # reasons/api.py:406
       ├─ validate kwargs (ValueError "Must provide" if sl/unless/cp all empty)
       ├─ namespace-prefix ids
       ├─ build Justification(type="CP", …)              # field mapping unverified
       ├─ load Network from sqlite → Network.add_justification (reasons/network.py)
       │    ├─ append justification; register dependents
       │    ├─ re-derive node + cascade → {node_id, old/new truth_value, changed}
       │    └─ CP validity rule lives here — NOT visible in scratch
       └─ persist justification + truth values → return change report
```

---

## Topics to Explore

- [function] `reasons/api.py:add_justification` — The line-406 definition is the actual entry point; its body reveals which slot `cp="a"` fills in the `Justification` (consequent vs. antecedent), whether `cp` composes with `sl`/`unless`, and the order of DB write vs. Network delegation.
- [file] `reasons/network.py` — Home of the truth-maintenance loop: `add_justification`, dependent registration, and the re-derivation routine where justification validity — both the proven SL rule and the elusive CP rule — is evaluated.
- [function] `reasons/mcp_server.py:add_justification` — The FastMCP wrapper whose signature omits `cp`; read it to confirm CP is API-only and to see how change-report dicts are stringified for MCP clients.
- [general] `doyle-1979-cp-rule` — The paper cited at README.md:243 defines CP(consequent, inlist, outlist) validity and its well-foundedness condition; it is the reference against which to judge whether this repo's simplification is faithful.
- [repo] `tests/` — Grep with word boundaries (`cp=`, `type="CP"`) for any test where CP validity is load-bearing (e.g., a node supported *only* by a CP justification whose cp-node changes status); `test_add_cp_justification` isn't one, so the CP rule may be entirely untested.

## Beliefs

- `api-add-justification-requires-sl-unless-or-cp` — Calling `api.add_justification` with none of `sl`, `unless`, or `cp` raises a `ValueError` matching "Must provide".
- `mcp-add-justification-omits-cp` — The MCP tool at `reasons/mcp_server.py:204` accepts only `node_id`, `sl`, `unless`, and `label`, so CP justifications cannot be created through the MCP interface.
- `cp-justification-persists-with-type-cp` — `api.add_justification(..., cp="a")` persists a justification that `api.show_node` returns as the second entry of the node's justification list with `"type": "CP"`.
- `cp-test-outcome-independent-of-cp-validity` — `test_add_cp_justification` passes even if CP justifications were never valid, because node `b` stays IN through its pre-existing SL(a) justification; the test pins storage and type labeling only.
- `sl-justification-valid-iff-antecedents-in-and-outlist-out` — In the Network layer, a justification is valid exactly when every antecedent node is IN and every outlist node is OUT.
