---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: The `import-beliefs` + `convert-to-premise` workflow in this file is the whole strategy for migrating research registries; explore `reasons/import_beliefs.py` and `tests/test_import_beliefs.py` for the exact `Depends on:` parsing rules

# The `import-beliefs` + `convert-to-premise` migration workflow

The overall strategy in this codebase is: **bulk-import a legacy `beliefs.md` registry once to seed an RMS network, then use `convert-to-premise` to repair cases where the imported `Depends on:` graph was descriptive/contextual rather than logical entailment.** The parser is deliberately strict-and-silent, which is why the second half of the workflow exists.

---

## 1. The two-phase strategy

**Phase 1 — `import-beliefs`** (`reasons/import_beliefs.py:199`, dispatched at `reasons/cli.py:3595` / `4136`):

- Parses frontmatter, `## Repos`, claim headers, metadata, and nogoods.
- Topologically orders claims so that in-registry dependencies are created before dependents (so `network.add_node` sets truth values through propagation correctly on day one).
- Converts each `Depends on:` list into an **SL justification** (antecedents) and each `Unless:` list into `outlist`.
- Retracts `STALE` and `OUT` claims *after* adding them, to preserve the historical record.

**Phase 2 — `convert-to-premise`** (`reasons/network.py:692-695`, `reasons/api.py:1187`, dispatched `reasons/cli.py:3368` / `4154`):

- The parser's contract is unambiguous: any name in `Depends on:` that exists in *this* registry becomes an SL antecedent; anything else is silently dropped. That means a registered claim that *looked* dependent but whose antecedent isn't in the same registry collapses to a premise anyway, and a claim whose dependency *was* purely narrative ("this observation is related to X") gets imported with a real SL edge that will fire on retract.
- `convert-to-premise` is the "freeze" button: it strips justifications from a node that should have been an axiom, logging `convert-to-premise` with status `IN` (or `IN (unchanged)` if already a premise). The error text at `reasons/network.py:723` — `"use 'convert-to-premise' or 'retract' instead"` — is the guiding principle: if a dependency is wrong after import, either *retract* (propagate OUT) or *convert-to-premise* (isolate).

**The whole migration is this combination:** import → inspect the SL cascade → convert contextual dependencies to premises so the graph is logically sound, then re-export (`reasons/export_markdown.py:94` writes `- Depends on: …` back out, confirming round-trip fidelity via `tests/test_roundtrip.py`).

---

## 2. Exact `Depends on:` parsing rules

The only place that parses `- Depends on: ` is `reasons/import_beliefs.py:108-110`:

```python
elif line.startswith("- Depends on: "):
    deps = line[len("- Depends on: "):].strip()
    current["depends_on"] = [d.strip() for d in deps.split(",") if d.strip()]
```

Concrete rules that fall out of that snippet:

| Rule | Consequence |
|---|---|
| **Line must start literally with `- Depends on: `** (leading space after colon required) | `-  Depends on: a` (extra space) or `- Depends on:a` or `* Depends on: a` are **silently ignored** — the claim becomes a premise. |
| **Case-sensitive** | `- Depends On:` or `- depends on:` → ignored. |
| **Value is `.strip()`'d** | Leading/trailing whitespace tolerated. |
| **Comma-separated**, `.split(",")` | The only separator is the ASCII comma. Semicolons, `;`, `,` (Unicode), or newlines are *not* separators. |
| **Each token `.strip()`'d** | `a , b` → `["a", "b"]`. |
| **Empty tokens dropped** | `a,, b,` → `["a", "b"]`. `- Depends on: ` with nothing after → `[]` (empty list, no SL justification built). |
| **Last line wins** | If a claim has two `- Depends on:` lines, `current["depends_on"]` is overwritten, not appended. |
| **No quote handling** | `- Depends on: "a"` yields the antecedent `"a"` (with literal quotes) — unlikely to match any node id, so it's dropped downstream. |
| **No ID escaping** | A claim ID containing a comma cannot be expressed on this line. |

**`Unless:` mirrors it exactly** (`reasons/import_beliefs.py:~112-114`) with the same comma + strip + drop-empty rules against the prefix `- Unless: `.

**Different format used elsewhere:** the bold form `**Depends on:**` (parsed in `reasons/ask.py:197`, emitted at `reasons/build_wiki.py:134` and `reasons/api.py:3369`) is *not* what `import-beliefs` reads. It's the display/answer format. Only the markdown list-item form at `import_beliefs.py:108` and `export_markdown.py:94` is the import contract.

---

## 3. Downstream handling of parsed `depends_on`

Inside `import_into_network` (`reasons/import_beliefs.py:199`), three things happen to the parsed list:

**a) Topological ordering** — `claim_by_id` map plus an iterative pass loop; a claim is ready when every `d in c["depends_on"] if d in claim_by_id` has already been added. **External dependencies (not in `claim_by_id`) never block ordering** — they're treated as already-satisfied. If a pass makes no progress (cycle), the remaining claims are dumped in regardless and their truth values are resolved by propagation.

**b) Justification construction** — again filtered to in-registry:

```python
deps_in_network   = [d for d in claim["depends_on"] if d in claim_by_id]
unless_in_network = [u for u in claim.get("unless", []) if u in claim_by_id]
if deps_in_network or unless_in_network:
    justifications = [Justification(type="SL",
                                    antecedents=deps_in_network,
                                    outlist=unless_in_network,
                                    label=f"imported from beliefs: {claim['type']}")]
```

**c) Premise fallback** — if both filtered lists are empty, `justifications` stays `None`, so `network.add_node(...)` registers the claim **with no justifications**. This is the critical coupling to `convert-to-premise`: any claim whose `Depends on:` list was entirely external (or mistyped) is *already* a premise after import, and any claim whose list was partially external keeps only the in-registry edge.

**Status handling** (after `add_node`):
- `IN` → left as-is (truth computed by propagation from justifications).
- `STALE` / `OUT` → `network.retract(claim["id"])` is called, incrementing `claims_retracted`. This is why `test_stale_claims_retracted` and `test_retraction_cascades_from_stale` both pass: the imported node exists with `truth_value == "OUT"`, and downstream cascade still works because the SL justifications were built before retraction.

**Nogoods** (`reasons/import_beliefs.py:~283-303`) use the same comma-split for `- Affects:`, but with an additional guard: `valid_nodes = [a for a in ng["affects"] if a in network.nodes]`, and the nogood is only added if `len(valid_nodes) >= 2`. So a 3-way nogood with 2 missing nodes is **silently downgraded to a 2-way nogood**, not rejected.

---

## 4. What the tests pin down

`tests/test_import_beliefs.py` covers the contract directly:

- `TestParseBeliefs.test_parses_depends_on` — both a populated list (`["premise-a","premise-b"]`) and the empty default (`[]` for `premise-a`).
- `test_parses_unless` — `- Unless: blocker-x, blocker-y` → `["blocker-x","blocker-y"]`; `test_parses_unless_empty_default` for the default-`[]` case.
- `TestImportIntoNetwork.test_imports_premises` — asserts `justifications == []` for a claim with no in-registry deps.
- `test_imports_derived_with_justification` — asserts `set(antecedents) == {"premise-a","premise-b"}` and `type == "SL"`.
- `test_dependency_chain` — `chain-e`'s antecedents are exactly `["derived-c"]`, confirming order-of-operations.
- `test_cascading_works_after_import` — retracting `premise-a` cascades to `derived-c` **and** `chain-e` (transitive).
- `test_retraction_cascades_from_stale` — a claim with an independent justification is *not* cascaded from a stale sibling, confirming that SL edges are the only propagation channel.
- `test_skip_duplicates` — reimport produces `claims_imported == 0, claims_skipped == 5`; the guard is `if claim["id"] in network.nodes: skipped += 1`.
- `test_nogoods_without_valid_nodes_skipped` — confirms the `<2 valid nodes` guard.
- `TestImportRealRegistry` (skips if `~/git/beliefs-pi/beliefs.md` absent) — sanity harness on real data, asserting imported nodes ≥ 1 and `IN > OUT`, which is the "most claims are still valid" invariant a migration is supposed to preserve.

---

## 5. What is *not* visible in the observations

The observations **do not include** the implementation of:
- `Network.convert_to_premise` (only its log lines at `reasons/network.py:692, 695` and the hint at `:723`).
- `api.convert_to_premise` (`reasons/api.py:1187` is only the signature line).
- `cmd_convert_to_premise` / `cmd_import_beliefs` CLI bodies (`reasons/cli.py:3368`, `:3595`).

So we can *infer* the contract from the log strings and the `retract` sibling command, but the exact "does it error if dependents exist?" / "does it prune preposition antecedents?" behavior needs to be read from those files. The observation at `reasons/network.py:723` (`"use 'convert-to-premise' or 'retract' instead"`) suggests there's a guard on justification removal that forces the user into one of the two explicit paths.

---

## Topics to Explore

- [function] `reasons/network.py:convert_to_premise` — Read the actual method around line 692 to confirm whether it also prunes the node from dependents' antecedent lists, or only clears its own justifications.
- [function] `reasons/api.py:convert_to_premise` — The public API wrapper at line 1187; verifies whether it exposes a `reason`/`label` argument that shows up in the audit log.
- [function] `reasons/cli.py:cmd_import_beliefs` — Confirms whether the CLI surfaces the summary dict (`claims_imported`/`claims_retracted`/`nogoods_imported`) as JSON or text.
- [file] `reasons/export_markdown.py` — The writer side of the round-trip; line 94 is what guarantees a converted network can be re-imported without losing the `Depends on:` edges.
- [general] `round-trip-fidelity` — `tests/test_roundtrip.py` is the executable spec for "export-markdown → import-beliefs preserves all fields"; worth reading to see which metadata fields survive migration.

---

## Beliefs

- `depends-on-parsing-is-comma-and-strip` — `- Depends on:` values are parsed with `deps.split(",")` and each token `.strip()`'d with empty tokens dropped (import_beliefs.py:108-110).
- `depends-on-prefix-is-whitespace-and-case-sensitive` — The parser only matches the literal prefix `"- Depends on: "` (trailing space required, case-sensitive), so misformatted lines are silently ignored.
- `depends-on-outside-registry-dropped` — Dependencies listed in `- Depends on:` that are not present in the same registry are filtered out before SL antecedents are built, so external refs never appear in the justification.
- `claim-with-empty-filtered-deps-becomes-premise` — If both filtered `deps_in_network` and `unless_in_network` are empty, `justifications=None` and the node is inserted without an SL edge (i.e., as a premise).
- `stale-out-claims-retracted-after-add` — `STALE`/`OUT` claims are added via `network.add_node` and then immediately `network.retract`'d, incrementing `claims_retracted` and allowing cascades to propagate.
- `nogoods-require-two-existing-nodes` — Nogoods whose `- Affects:` list has fewer than two nodes present in the network are skipped at import (import_beliefs.py, `if len(valid_nodes) >= 2`).
- `import-is-idempotent-per-registry` — Reimporting an identical registry yields `claims_imported == 0` because ids already in `network.nodes` are counted as `claims_skipped` (test_skip_duplicates).
- `bold-depends-on-is-display-only` — The `**Depends on:**` bold form (ask.py:197, build_wiki.py:134, api.py:3369) is a different format from the `- Depends on: ` list-item parsed by `import-beliefs`.
