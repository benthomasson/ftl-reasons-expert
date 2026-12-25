---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Whether identifiers are hyphenated kebab-case (`ansible-is-declarative`, `prop-node-id-retract-0`) and how that maps to field names (`node_id`, `proposal_id`) needs a decision before writing the grep.

# Does the Kebab-to-Snake Identifier Question Have an Answer Yet?

## Short answer

No — and the observations raise a more basic problem than the naming convention itself: **all six greps returned zero matches**, including patterns that should hit in almost any codebase of this shape. Before you can decide kebab-vs-snake, you need to (1) establish whether the search tooling works at all, and (2) confirm whether the concepts you're grepping for — `proposal_id` in particular — even exist in this repo. CLAUDE.md's domain model says they don't.

## The all-zero problem

| Observation | Pattern | Matches |
|---|---|---|
| `node_id_kebab_examples` | `node-[a-z]+-[a-z]` | 0 |
| `proposal_id_construction` | `prop-\|proposal_id` | 0 |
| `example_human_readable_ids_in_docs` | `ansible-is-declarative` | 0 |
| `retract_proposal_examples_in_tests` | `retract-` | 0 |
| `storage_field_definitions` | `node_id\|proposal_id` | 0 |
| `id_generation_or_normalization_logic` | `replace(\|slug\|kebab\|normalize_id\|make_id\|new_id` | 0 |

Two of these zeros are informative; the rest are suspicious.

**Suspicious:** `storage_field_definitions` searched for `node_id|proposal_id` and found nothing — yet CLAUDE.md tells us `storage.py` handles SQLite persistence (line 27) and `__init__.py` defines the Node dataclass (line 24). *Something* names the node's identifier, and if it were literally `node_id`, this grep must have matched. Similarly, `replace\(` is a near-universal Python idiom, and this repo contains a markdown importer (`import_beliefs.py`, line 29), a markdown exporter (`export_markdown.py`, line 30), and a token-budgeted compactor (`compact.py`, line 33) — text-processing modules where `.replace()` would be entirely unremarkable. Six diverse patterns, all zero, looks like a scoping or tooling failure rather than six true negatives.

**Informative:** `prop-|proposal_id` returning zero is *consistent* with CLAUDE.md, not contradictory to it. The Key Concepts section (lines 6–18) lists eleven domain concepts — Node, Premise, Justification, Outlist, Retraction cascade, Restoration, Nogood, Backtracking, Challenge/Defend, Multiple justifications, Summary nodes. **There is no "proposal" anywhere in the documented domain model.** The example ID `prop-node-id-retract-0` — a `prop-` prefix with a counter suffix — reads like an auto-generated proposal identifier from an agent-workflow system, not from this Doyle-style TMS. And nothing in the documented commands generates IDs: every node-touching command takes its ID as a bare positional argument (`add NODE`, `retract NODE`, `show NODE` — lines 55–61). If IDs are user-supplied opaque strings, a `-0`-suffixed auto-generator has no documented home here.

## What this means for the mapping question

The question assumes a correspondence: kebab-case identifier *values* (`ansible-is-declarative`) ↔ snake_case *field names* (`node_id`, `proposal_id`). The observations undermine both halves:

**Are IDs kebab-case? Unknown.** `ansible-is-declarative` appears nowhere per the greps. The only plausible origin for human-readable kebab IDs in this system is `reasons/import_beliefs.py` (line 29: "Parse beliefs.md into network"), since the CLI's `add` command takes IDs verbatim from the user (lines 55–57). If beliefs.md headers become node IDs unmodified, kebab IDs are *data*, not *schema* — you'd find them in test fixtures and DB rows, not in field-name decisions.

**What are the field names? Unknown.** Zero matches for `node_id` means either the field is named something else (`id`, `name`) or the grep failed. Note that `api.py` "returns dicts, for CLI + LangGraph" (line 26) and there's a lossless JSON round-trip (`import-json`/`export`, lines 70–71, tested in `test_import_json.py` per line 44) — so a canonical field-name vocabulary definitely exists; the observations just didn't capture it.

## What's missing

To make the decision, you need evidence the observation set doesn't contain:

1. **A positive-control grep.** Search for a string guaranteed to exist — `Justification`, `Network`, or even `def `. If that returns zero, all six observations are void and the tool/scope must be fixed first.
2. **The dataclass definitions** in `reasons/__init__.py` — the actual attribute names.
3. **The SQLite schema** in `reasons/storage.py` — the actual column names.
4. **The dict keys** in `reasons/api.py` and the JSON export format (read `test_import_json.py`, or run `uv run reasons export` on a seeded DB).
5. **Concrete IDs from test fixtures** — `tests/test_storage.py` (line 37) and `tests/test_import_beliefs.py` (line 43) must contain real node IDs; 211 tests don't run on placeholders.
6. **The beliefs.md input format** — what `import_beliefs.py` accepts, and whether it slugifies text into IDs.

## The decision, restated

Yes, this needs a decision before writing the grep — but it isn't the kebab-vs-snake decision. It's:

1. **Verify the tooling** with a positive control, or every conclusion built on these six greps is built on sand.
2. **Confirm "proposal" exists at all.** Per CLAUDE.md it doesn't; if you're grepping for `prop-*` IDs, you may be importing vocabulary from a different system.
3. **Pull the real names** from the dataclasses, schema, and API dict keys — then the grep targets actual identifiers instead of assumed ones.

If it turns out IDs are opaque user strings and the field is named `id`, the correct grep isn't for `node_id` at all — it's for kebab-shaped *values* in fixtures and sample data, or for normalization logic in `import_beliefs.py`.

## Topics to Explore

- [file] `reasons/__init__.py` — Defines the Node, Justification, and Nogood dataclasses; their attribute names (`id` vs `node_id`) are the ground truth that determines which field names the grep should target.
- [file] `reasons/storage.py` — Contains the SQLite schema; the CREATE TABLE column names reveal whether the persistence layer uses `node_id` at all and whether any ID transformation happens at the storage boundary.
- [file] `reasons/import_beliefs.py` — Parses beliefs.md into the network; the most likely place kebab-case IDs could originate and where any normalization logic (slugify, replace) would live if it exists.
- [file] `tests/test_storage.py` — SQLite round-trip tests whose fixtures must contain concrete node IDs; sampling them reveals the actual identifier format in use better than any pattern grep.
- [general] `grep-positive-control` — Re-running a search for a guaranteed-present string (e.g., `Justification`) to establish whether the all-zero observation results reflect genuinely absent patterns or broken/mis-scoped grep tooling.

## Beliefs

- `proposal-concept-absent-from-domain-model` — CLAUDE.md's Key Concepts section (lines 6–18) documents eleven domain concepts and none is a "proposal," so `proposal_id` has no documented anchor anywhere in this repo.
- `observation-greps-all-return-zero` — All six observation greps — including the broad `node_id|proposal_id` and `replace(|slug|normalize_id` patterns — returned zero matches, so no identifier-naming convention can be inferred from the gathered data.
- `node-ids-are-user-supplied-cli-arguments` — CLAUDE.md's command reference (lines 54–79) shows every node-touching command taking the ID as a bare positional argument with no documented slug or ID-generation flag.
- `import-beliefs-parses-markdown-into-nodes` — `reasons/import_beliefs.py` is the only documented component that converts beliefs.md text into network nodes, making it the sole candidate source of human-readable kebab-case IDs like `ansible-is-declarative`.
- `api-dict-keys-define-field-surface` — `reasons/api.py` returns dicts consumed by the CLI and LangGraph, and the `import-json`/`export` round-trip is lossless, so a canonical field-name vocabulary exists and is discoverable from the JSON keys regardless of what the greps found.
