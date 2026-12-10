---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Understand the `## Nogoods` section syntax so you can predict what `parse_nogoods` yields.

`parse_nogoods` is defined at `reasons/import_beliefs.py:135` and is used by the markdown/knowledge import paths (`reasons/import_agent.py:174`, `reasons/import_beliefs.py:279`, `reasons/pg.py:2503`). The important thing is that the `## Nogoods` heading is not the real record delimiter — the parser scans for individual nogood entry headings and their metadata bullets.

### What the section looks like

The exporter emits a `## Nogoods` section in `reasons/export_markdown.py:117`, and compact/pg output also emits `## Nogoods` (`reasons/compact.py:80-81`, `reasons/pg.py:1948-1949`). Observed nogood entries look like this:

```md
## Nogoods

### nogood-001: gamma-stale contradicts ordering
- Discovered: 2026-03-28
- Affects: alpha-fact, gamma-stale
```

That sample shape comes from `tests/test_import_agent.py` (`SAMPLE_NOGOODS`) and `tests/test_nogood_id.py:109-114`. Note the mismatch in heading levels:

- The exported section heading is `## Nogoods`.
- Some parser/import tests use `# Nogoods` (`tests/test_nogood_id.py:109`, and the sample referenced at `tests/test_import_beliefs.py:54`).
- One observed `SAMPLE_NOGOODS` has no section heading at all and starts directly with `### nogood-001: ...`.

So the practical syntax is driven by the `### nogood-...:` entry, not by a required exact `## Nogoods` line. The parser appears to tolerate or ignore the section wrapper; you should expect it to find nogood blocks within the supplied text.

### Entry syntax

Each nogood entry is expected to use a heading of this form:

```md
### nogood-<identifier>: <label>
```

Examples from the observations:

```md
### nogood-001: gamma-stale contradicts ordering
### nogood-010: a, b
```

This is corroborated by `tests/test_roundtrip.py:226`, whose comment says:

> `parse_nogoods expects 'nogood-N: label'`

The ID portion is significant. Import tests verify that an old-format ID such as `nogood-010` is preserved during markdown import rather than being regenerated from sorted node IDs: see `tests/test_nogood_id.py` → `TestImportBeliefs.test_import_nogoods_preserves_old_format_ids`.

Below the heading, metadata bullets are parsed. The clearly observed bullet is:

```md
- Affects: a, b
```

or:

```md
- Affects: alpha-fact, gamma-stale
```

`Affects` contains a comma-separated list of node IDs and supplies the contradicting nodes for the nogood. `Discovered` is also present in samples:

```md
- Discovered: 2026-03-28
```

Other fields may exist, but the observations do not show enough to confirm them.

### Predicted `parse_nogoods` output

Given:

```md
## Nogoods

### nogood-001: gamma-stale contradicts ordering
- Discovered: 2026-03-28
- Affects: alpha-fact, gamma-stale
```

you should expect roughly:

```python
[
    {
        "id": "nogood-001",
        "label": "gamma-stale contradicts ordering",
        "nodes": ["alpha-fact", "gamma-stale"],
        "discovered": "2026-03-28",
        # possibly additional keys such as resolution/text depending on implementation
    }
]
```

However, the exact dictionary keys returned by `parse_nogoods` are not visible in the supplied observations. The function signature only tells us it returns `list[dict]`. The full implementation at `reasons/import_beliefs.py:135` and the full `TestParseNogoods` assertions at `tests/test_import_beliefs.py:127-145` are missing, so the precise key names (`nodes` vs `affects`, `label` vs `text`, presence of `resolution`, etc.) cannot be confirmed from the observations alone.

Also note that the import stage may filter parsed nogoods. `tests/test_import_beliefs.py:235` says "Nogoods referencing non-existent nodes are skipped." That may happen in `import_into_network` or a later import step rather than inside `parse_nogoods` itself. So `parse_nogoods` may yield a record that the import layer then discards because its `Affects` nodes are missing from the target network.

### What is missing

To make exact predictions, inspect:

- the body of `reasons/import_beliefs.py:parse_nogoods`
- the full `SAMPLE_NOGOODS` and `TestParseNogoods` assertions in `tests/test_import_beliefs.py`
- `tests/test_import_beliefs.py` around line 235 to see where missing-node skipping occurs

## Topics to Explore

- [function] `reasons/import_beliefs.py:parse_nogoods` — Read the actual regex/line parser to confirm accepted heading levels, exact dictionary keys, and optional bullets.
- [file] `tests/test_import_beliefs.py` — Inspect `SAMPLE_NOGOODS` and `TestParseNogoods` for exact expected outputs and edge cases.
- [file] `reasons/export_markdown.py` — See the canonical `## Nogoods` exporter formatting around line 117.
- [function] `reasons/import_beliefs.py:import_into_network` — Understand how parsed nogood dicts become `Nogood` objects, preserve old IDs, and skip missing nodes.
- [file] `tests/test_roundtrip.py` — Verify export/import round-trip behavior and the expected `nogood-N: label` entry form.

## Beliefs

- `parse-nogoods-defined-in-import-beliefs` — `parse_nogoods` is defined in `reasons/import_beliefs.py` at line 135 and returns `list[dict]`.
- `nogood-entries-use-h3-nogood-prefix` — Observed markdown nogood entries use `### nogood-<id>: <label>` headings, and `tests/test_roundtrip.py:226` notes that `parse_nogoods` expects the `nogood-N: label` form.
- `affects-bullet-supplies-contradicting-nodes` — Observed nogood samples place comma-separated node IDs on a `- Affects:` bullet, such as `- Affects: alpha-fact, gamma-stale`.
- `exported-nogoods-use-h2-heading` — `reasons/export_markdown.py:117` emits the section heading as `## Nogoods`.
- `parse-nogoods-preserves-imported-ids` — `tests/test_nogood_id.py:TestImportBeliefs.test_import_nogoods_preserves_old_format_ids` verifies that an imported markdown nogood ID like `nogood-010` survives rather than being regenerated from content-based IDs.
