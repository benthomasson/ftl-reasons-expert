---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Decide whether `output_format` string parameters on MCP tools should be treated as part of the API guarantee or as a per-tool escape hatch from JSON.

# `output_format`: API Guarantee or Per-Tool Escape Hatch?

## Verdict

Treat it as a **per-tool escape hatch**. Every signal in the observations points the same direction: the parameter has no shared default, no shared vocabulary, no shared implementation site, no documentation — and, the decisive tell, it *points in opposite directions* depending on which tool you're holding. The real API guarantee in this MCP server is each tool's **default** output shape, and for everything except `search`, `compact`, and `export_markdown`, that default is a JSON-parseable string.

## The five tools, side by side

| Tool | Line | Default | Advertised values | Formatting happens |
|---|---|---|---|---|
| `search` | 58 | `"markdown"` | markdown, json, minimal, names-only | in `api.search(format=...)` (line 70) |
| `list_beliefs` | 103 | `"json"` | json, names-only | inline `if` (line 122) |
| `compact` | 252 | `"default"` | default, names-only | in `api.compact(format=...)` (line 260) |
| `status` | 544 | `"json"` | json, names-only | inline `if` (line 551) |
| `list_gated` | 557 | `"json"` | json, names-only | inline `if` (line 566) |

## The evidence

**1. The parameter flips direction per tool.** For `list_beliefs`, `status`, and `list_gated`, `output_format` is how you *leave* JSON (default `"json"`, escape value `"names-only"`). For `search`, it's how you *enter* JSON — the default is `"markdown"` (line 58), and you must pass `output_format="json"` to get something `json.loads` can parse, which is exactly what `tests/test_mcp_server.py:80` does. For `compact`, neither pole is JSON at all. A guarantee-level parameter has uniform semantics; this one is a different knob on each tool.

**2. Three defaults, three vocabularies.** `"markdown"` vs `"json"` vs `"default"` as defaults. `search` accepts `"minimal"` (line 64) — a value no other tool accepts — and `compact` doesn't accept `"json"` at all. Only `"names-only"` is shared, and it's shared because it serves one purpose: token compression for LLM consumers. The `compact` docstring says it outright: "bare IDs (900x compression)" (line 258). That's a budget knob, not an API axis.

**3. Two implementation layers.** `search` and `compact` push formatting down into the API layer (lines 70, 260); `list_beliefs`, `status`, and `list_gated` branch inline in the server (lines 122, 551, 566). A designed cross-cutting contract would live in one place. This is accretion.

**4. It's a plain `str`, discovered via prose.** Every signature declares `output_format: str` — no `Literal`, no Enum. Valid values exist only in free-text docstrings (lines 64, 112, 258, 548, 563) that presumably flow into tool descriptions. An LLM consumer learns the vocabulary from prose, per tool, with nothing schema-enforced.

**5. Only the unbounded-output tools have it.** `output_format` appears on exactly the read-shaped tools whose output size scales with the database. Every fixed-shape tool — `add`, `retract`, `assert_belief`, `what_if`, `nogood`, `trace`, `propose_*` — has no format parameter and returns stable JSON. The parameter exists where verbosity varies, i.e., where a caller needs to manage a token budget.

**6. The test suite codifies the *default* as the contract.** Nearly every tool test does `json.loads(result)` on the default output and asserts on stable keys (`result["node_id"]`, `result["error"]`). Errors come back as `{"error": ...}` and never raise (`test_show_missing_returns_error`, `test_retract_missing_returns_error`, etc.). That's the guarantee: JSON out, errors as values. The `output_format` tests (lines 80, 611–637) exercise the deviation modes, not the contract.

**7. Zero documentation.** The docs grep for `output_format` found 0 matches; CLAUDE.md documents the CLI exhaustively and never mentions MCP output formatting. Undocumented parameters are affordances, not guarantees.

## What this means in practice

Under the escape-hatch reading: state the guarantee as "each tool's default return shape is stable and JSON-parseable; errors are `{"error": ...}` and never raise," document `output_format` per-tool as a compression knob, and treat `search`'s markdown default as either a wart to fix (flip default to `"json"` — breaking) or an explicitly blessed human-facing exception. If you instead wanted `output_format` to be a guarantee, you'd need four things the code lacks: one default, one vocabulary, one implementation site, and validation plus docs plus schema enums — currently 0-for-4.

## What the observations can't tell us

- **Function bodies.** The file read of `reasons_lib/mcp_server.py` returned only the 3-line backwards-compat shim; the grep hit the real `reasons/mcp_server.py` but we never saw full bodies. The most decision-relevant unknown: what happens on `output_format="yaml"` — a raised error (contract semantics) or silent fall-through (escape-hatch semantics)?
- **API-layer handling** of `format=` in `api.search` / `api.compact` — validated or pass-through?
- **The real client.** Only the `reasons_lib/mcp_client.py` shim was read. If the project's own `reasons/mcp_client.py` pins formats, that's internal-contract evidence.
- **Schema construction** — whether `output_format` is a bare `string` or an enum in the input_schema advertised to LLM consumers.
- **Docs grep scope** — which files the 0-match search actually covered.

## Topics to Explore

- [function] `reasons/mcp_server.py:search` — Full body: whether output_format is validated or passed through unchecked, and how the four formats differ in output
- [function] `reasons/api.py:search` — Whether `format` is a first-class API parameter or an MCP/CLI convenience; determines which layer owns the output contract
- [file] `reasons/mcp_client.py` — The real client (only the reasons_lib shim was observed); check whether any caller pins output_format or relies on defaults
- [general] `invalid-format-fallback` — Behavior on unknown output_format values across all five tools: strict errors imply contract, silent defaults imply escape hatch
- [diff] `output-format-evolution` — Commit history: whether output_format was bolted on tool-by-tool (accretion) or added in one uniform sweep (designed contract)

## Beliefs

- `output-format-has-three-conflicting-defaults` — `search` defaults `output_format` to `"markdown"`, `compact` to `"default"`, and `list_beliefs`/`status`/`list_gated` to `"json"` (reasons/mcp_server.py lines 58, 103, 252, 544, 557).
- `names-only-spans-all-format-tools` — All five tools accepting `output_format` support `"names-only"`; `search`'s `"minimal"` is unique to that tool.
- `mcp-tools-default-to-json-strings` — Every MCP tool except `search`, `compact`, and `export_markdown` returns a `json.loads`-parseable string by default; errors are returned as `{"error": ...}` and never raised.
- `search-requires-opt-in-for-json` — Producing JSON-parseable output from `search` requires explicitly passing `output_format="json"` (tests/test_mcp_server.py:80); the markdown default is not JSON.
- `output-format-formatting-spans-two-layers` — `search`/`compact` delegate formatting to `api.search`/`api.compact` via `format=` (lines 70, 260) while `list_beliefs`/`status`/`list_gated` implement `"names-only"` inline (lines 122, 551, 566).
