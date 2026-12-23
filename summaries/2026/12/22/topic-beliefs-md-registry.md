---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Why `grep registry` in this repo is a red herring; explains `reasons/import_beliefs.py` and `reasons/pg.py` matches

## The short version

This repo ("Reasons") is a Doyle-style truth maintenance system. Its actual domain vocabulary — per `CLAUDE.md` — is **Network / Node / Justification / Nogood / IN-OUT / retract / propagate**. There is no registry class, no registry module, no registry table. The word "registry" appears 28 times in Python because it's **borrowed vocabulary from a different tool** — the predecessor `beliefs` CLI, whose markdown files (`beliefs.md`, `nogoods.md`) are titled "# Belief Registry" and are something `reasons` can both *import* and *export* for migration compatibility.

So `grep registry` sends you chasing a component that doesn't exist. Every hit is either (a) the external file format, (b) local jargon inside the import pipeline meaning "the claims parsed from the file being imported," or (c) pure homonyms.

## Taxonomy of the matches

1. **Format-compatibility strings.** `reasons/export_markdown.py:32` emits `"# Belief Registry"` as the H1 of the exported beliefs.md. `tests/test_export_markdown.py:13` asserts it, and the ~15 hits in `tests/test_cli.py`, `tests/test_metadata.py:172`, `tests/test_metadata_extended.py:321`, and `tests/test_import_beliefs.py:12` are test fixtures embedding that heading for import round-trips. The heading is load-bearing *text*, not a concept.

2. **User-facing descriptions of the import feature.** `reasons/cli.py:3786` (`help="Import a beliefs.md registry"`), `reasons/api.py:1966` (`"""Import a beliefs.md registry into the RMS network.`), `README.md:95/185`, and `.claude/skills/reasons/SKILL.md:115–127` — which explicitly frames this as *migrating research registries from `beliefs` to `reasons`*. Note `SKILL.md:15`: "registry" is the beliefs ecosystem's word for a knowledge base; `reasons` deliberately calls its own thing a *network*.

3. **Homonyms with zero relation.** `tests/test_pubsub.py:76` (`TestSubscriberRegistry` — pub/sub listeners), `reasons/import_agent.py:82` ("dependent registrations" — node registration), `SKILL.md:215` ("since registration").

4. **The two matches that actually matter** — `reasons/import_beliefs.py:209–211` and `reasons/pg.py:2423–2424` — which are the same algorithm, and where "registry" has a precise local meaning. See below.

## `reasons/import_beliefs.py:209–211`

Inside `import_into_network()`, claims parsed from the markdown are topologically sorted so dependencies are added before dependents:

```python
claim_by_id = {c["id"]: c for c in claims}   # claims from THIS file
...
# or not present in this registry (external dependency)          # line 209
deps_in_registry = [d for d in c["depends_on"] if d in claim_by_id]  # line 210
if all(d in added for d in deps_in_registry):                   # line 211
```

Here **"registry" = the set of claims in the beliefs.md file currently being imported**. A `depends_on` ID not in `claim_by_id` is treated as an external dependency — it doesn't block the topological sort, and (see below) it's silently dropped from justifications. So the word names the *source document*, not any structure inside `reasons`.

One gotcha worth flagging: a few lines later the code builds `deps_in_network = [d for d in claim["depends_on"] if d in claim_by_id]` — the variable says "network" but the filter is still `claim_by_id`. Only in-file deps become SL antecedents; a claim whose deps are all external is imported as a **premise** (`justifications = None`). The naming inconsistency ("in_registry" vs "in_network" for the same filter) is itself evidence of how confusing this borrowed term is.

## `reasons/pg.py:2423–2424`

```python
deps_in_registry = [d for d in c["depends_on"] if d in claim_by_id]
if all(d in added_ids for d in deps_in_registry):
```

This is a **near-verbatim duplicate** of the `import_beliefs.py` topological sort — same filter expression, `added` renamed to `added_ids`, and the explanatory comment from line 209 dropped. `pg.py` is the PostgreSQL-native backend (per its module docstring: each operation is a SQL transaction, no in-memory `Network`), so it evidently carries its own copy of the beliefs-import logic so imports can run transactionally against the `rms_nodes`/`rms_justifications` tables instead of through the in-memory path.

**Caveat:** the observations only include `pg.py` lines 1–500 of 3,738, so the method enclosing line 2423 is not visible. The duplication is strongly implied by the identical code, but I can't confirm the method name, whether it re-parses the markdown itself or receives pre-parsed claims, or how `api.py`'s `import_beliefs` (line 1966) chooses between the two implementations — though `tests/test_pg_dispatch.py` shows `_pg_dispatch` routing calls like `export_markdown` to `PgApi` by name, so an analogous PG import path almost certainly exists.

## Bottom line

If someone told you "this repo has a registry," they were describing the **beliefs CLI's file format**, which `reasons` consumes (`import-beliefs`) and produces (`export-markdown`) for migration. The real data model is `Network` (`reasons/network.py`, SQLite-backed via `reasons/storage.py`) or, in the PG backend, the tables in `pg.py`'s `SCHEMA`. Better search terms: `add_node`, `Justification`, `Nogood`, `propagate`, `truth_value`. And the duplicated import logic across `import_beliefs.py` and `pg.py` is a maintenance risk worth knowing about — the two copies can drift.

## Topics to Explore

- [function] `reasons/import_beliefs.py:import_into_network` — The full import pipeline: frontmatter stripping, repos parsing, the iterative topological sort (lines ~200–227), justification construction, and STALE/OUT retraction — the clearest view of how beliefs-format data maps onto TMS primitives.
- [file] `reasons/pg.py` — Locate the method containing line 2423 and diff its import logic against `import_into_network`; the shared `deps_in_registry` filter with a renamed `added_ids` set suggests a copy-adapted PG twin that can silently drift from the SQLite path.
- [function] `reasons/api.py:import_beliefs` — The dispatch seam (docstring at line 1966) that decides whether an import goes through the in-memory `Network` or the `PgApi` backend; confirms both implementations are reachable and under what flags/env vars.
- [file] `reasons/export_markdown.py` — The inverse direction: where "# Belief Registry" is emitted and what an export→import round-trip preserves or loses.
- [general] `beliefs-cli-format` — The upstream beliefs CLI and its beliefs.md/nogoods.md grammar (`### id [STATUS] TYPE` headers, `- Depends on:` bullets, YAML frontmatter) — the actual referent of every "registry" hit in this repo.

## Beliefs

- `belief-registry-labels-external-format` — The string "# Belief Registry" is the document heading of the external `beliefs` CLI's markdown format, emitted by `reasons/export_markdown.py:32` purely for format compatibility; no internal structure in `reasons` is a registry.
- `import-beliefs-drops-external-deps-from-justifications` — In `import_into_network`, only `depends_on` IDs present in the imported file (`claim_by_id`) become SL justification antecedents; deps referencing nodes outside the file are excluded, and a claim with only external deps is imported as a premise.
- `import-toposort-treats-external-deps-as-nonblocking` — The topological sort in `import_beliefs.py:209–211` only waits on dependencies present in the imported file; missing deps never block ordering, and a no-progress pass appends the remainder anyway (circular/missing deps handled gracefully).
- `pg-import-duplicates-import-beliefs-toposort` — `reasons/pg.py` around line 2423 re-implements the same `deps_in_registry` topological sort as `reasons/import_beliefs.py` with the already-added set renamed to `added_ids`, meaning beliefs-import logic exists twice, once per storage backend.
- `stale-out-claims-import-then-retract` — STALE and OUT claims are added as nodes and then immediately retracted via `network.retract`, keeping them in the database so Doyle-style restoration remains possible rather than skipping them at import.
