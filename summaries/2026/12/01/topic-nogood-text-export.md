---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Search the codebase for the exporter that writes nogoods markdown/text, likely near round-trip or export tests.

## Where the nogoods markdown exporter lives

The exporter that writes the nogoods markdown/text is in **`reasons/export_markdown.py`**, inside the `export_markdown` function, in the section labeled `# Nogoods section` (lines ~115–126 of that file).

From the observed file contents:

```python
# Nogoods section                          # reasons/export_markdown.py:115
if network.nogoods:                          # :116
    lines.append("## Nogoods")               # :117
    lines.append("")                         # :118
    for ng in network.nogoods:               # :119
        lines.append(f"### {ng.id}")         # :120
        if ng.discovered:                    # :121
            lines.append(f"- Discovered: {ng.discovered}")
        if ng.resolution:                    # :123
            lines.append(f"- Resolution: {ng.resolution}")
        lines.append(f"- Affects: {', '.join(ng.nodes)}")  # :125
        lines.append("")                     # :126
```

So the output format per nogood is a `### <id>` heading with optional `- Discovered:` / `- Resolution:` bullets and a required `- Affects: <node ids>` bullet, all under a `## Nogoods` section.

### How it is wired up

- **`reasons/api.py:2616`** defines `api.export_markdown(...)`, delegating to `reasons.export_markdown.export_markdown` (imported at `reasons/api.py:2622`).
- **`reasons/cli.py:1087`** `cmd_export_markdown` calls `api.export_markdown(...)`, and is registered as the `"export-markdown"` subcommand at `reasons/cli.py:4144`.
- **`reasons/mcp_server.py:577`** exposes `export_markdown()` over MCP, wrapping `api.export_markdown(db_path=_get_db())`.
- **`reasons_lib/export_markdown.py`** is just a backwards-compatibility shim re-exporting from `reasons.export_markdown`.

### The round-trip / export tests that pin this behavior

- **`tests/test_export_markdown.py:test_nogoods_section`** builds a network with two nodes and a nogood, then asserts `"## Nogoods"` and `"nogood-a-b"` appear in the output.
- **`tests/test_roundtrip.py:test_nogoods_export_format`** is the key round-trip test. Its docstring explicitly documents a **known, pre-existing gap**: the export writes `nogood-NNN` without a colon, but the importer (`parse_nogoods`) expects a `nogood-N: label` format — so a full nogood round-trip via markdown does not yet work and would require a format fix.

This matches the import-side handler **`reasons/import_agent.py:167`** `_normalize_nogoods_markdown(nogoods_text)`, which is where the markdown → network direction for nogoods is parsed.

### Caveat about the first search result

The `find_nogood_references` search (`pattern: "(?i)nogood"`) returned **0 matches**, but that is clearly a false negative: `reasons/export_markdown.py` literally contains `# Nogoods section` (line 115) and `"## Nogoods"` (line 117), and there are matching tests. The search was likely scoped/globbed in a way that excluded the relevant files (or excluded the `Nogoods` spelling via case handling on the tool side). Do not trust that first result as evidence that nogoods handling is absent — the markdown exporter, the importer, and the tests all reference it.

**Bottom line:** start at `reasons/export_markdown.py` (`# Nogoods section`, ~lines 115–126), verify behavior via `tests/test_export_markdown.py:test_nogoods_section` and `tests/test_roundtrip.py:test_nogoods_export_format`, and check the import counterpart at `reasons/import_agent.py:167` for the documented format mismatch.

## Topics to Explore

- [file] `reasons/import_agent.py` — Contains `_normalize_nogoods_markdown` (line 167); the read side of the nogood markdown round-trip and where the `nogood-N: label` expectation lives.
- [function] `reasons/import_beliefs.py:parse_nogoods` — The parser the round-trip test references; confirm its expected line format and whether the colon gap is real.
- [diff] `nogood-export-format-fix` — Hypothetical change to `export_markdown.py` lines 115–126 to emit `nogood-N: label` so `tests/test_roundtrip.py:test_nogoods_export_format` can be upgraded from "documents gap" to asserting full fidelity.
- [file] `tests/test_roundtrip.py` — Home of the end-to-end export→import fidelity tests; shows which fields are already round-tripped and which are still skipped.
- [general] `search-tool-scoping` — Why the `(?i)nogood` search returned zero matches despite clear references; worth auditing the tool's file globs.

## Beliefs

- `export-markdown-owns-nogood-output` — The nogoods markdown section is produced solely by `export_markdown` in `reasons/export_markdown.py` (lines ~115–126).
- `nogood-export-format-mismatches-importer` — The exporter writes `### nogood-NNN` without a colon, while `parse_nogoods` expects a `nogood-N: label` form, per `tests/test_roundtrip.py:test_nogoods_export_format`.
- `api-export-markdown-delegates-to-export-markdown-module` — `reasons/api.py:export_markdown` (line 2616) imports and delegates to `reasons.export_markdown.export_markdown`.
- `cli-export-markdown-uses-api` — The `export-markdown` CLI command (`reasons/cli.py:cmd_export_markdown`, line 1087) calls `api.export_markdown`, registered at line 4144.
- `reasons-lib-export-markdown-is-a-shim` — `reasons_lib/export_markdown.py` only re-exports from `reasons.export_markdown` for backwards compatibility.
