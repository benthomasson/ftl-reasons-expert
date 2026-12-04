---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Enumerate all `reasons_lib/` modules to see which canonical modules have compatibility shims and which do not.

## Summary

`reasons_lib/` is a backward-compatibility facade over the canonical `reasons/` package. The directory enumeration shows:

- `reasons/` has **34 entries**
- `reasons_lib/` has **33 entries**
- The only canonical module with **no corresponding `reasons_lib/` file** is:
  - `reasons/merkle.py`
- There are **no extra `reasons_lib/` modules** that lack a canonical counterpart.

For the sampled files, the shim pattern is consistent: a 3-line module containing a “Backwards-compatibility shim” docstring and a `from reasons... import *` re-export. For example:

- `reasons_lib/__init__.py` has `total_lines: 3` and contains `from reasons import *`
- `reasons_lib/api.py` has `total_lines: 3` and contains `from reasons.api import *`
- `reasons_lib/cli.py` has `total_lines: 3` and contains `from reasons.cli import *`
- `reasons_lib/metadata.py` has `total_lines: 3` and contains `from reasons.metadata import *`

One caveat: the recorded grep results are internally inconsistent with the sampled file contents. Both `find_shim_imports_in_reasons_lib` and `find_shim_documentation_in_reasons_lib` returned zero matches, even though the sampled shims clearly contain `from reasons... import *` and the word “compatibility”. So those zero-count grep results should not be treated as proof that shims are absent.

## Enumerated `reasons_lib/` modules

| `reasons_lib` file | Canonical target | Status |
|---|---|---|
| `reasons_lib/__init__.py` | `reasons/__init__.py` | Shim observed: `from reasons import *` |
| `reasons_lib/api.py` | `reasons/api.py` | Shim observed: `from reasons.api import *` |
| `reasons_lib/ask.py` | `reasons/ask.py` | Counterpart exists; content not sampled |
| `reasons_lib/build_wiki.py` | `reasons/build_wiki.py` | Counterpart exists; content not sampled |
| `reasons_lib/check_stale.py` | `reasons/check_stale.py` | Counterpart exists; content not sampled |
| `reasons_lib/cli.py` | `reasons/cli.py` | Shim observed: `from reasons.cli import *` |
| `reasons_lib/cluster.py` | `reasons/cluster.py` | Counterpart exists; content not sampled |
| `reasons_lib/compact.py` | `reasons/compact.py` | Counterpart exists; content not sampled |
| `reasons_lib/contradictions.py` | `reasons/contradictions.py` | Counterpart exists; content not sampled |
| `reasons_lib/derive.py` | `reasons/derive.py` | Counterpart exists; content not sampled |
| `reasons_lib/export_card.py` | `reasons/export_card.py` | Counterpart exists; content not sampled |
| `reasons_lib/export_markdown.py` | `reasons/export_markdown.py` | Counterpart exists; content not sampled |
| `reasons_lib/hf.py` | `reasons/hf.py` | Counterpart exists; content not sampled |
| `reasons_lib/import_agent.py` | `reasons/import_agent.py` | Counterpart exists; content not sampled |
| `reasons_lib/import_beliefs.py` | `reasons/import_beliefs.py` | Counterpart exists; content not sampled |
| `reasons_lib/llm.py` | `reasons/llm.py` | Counterpart exists; content not sampled |
| `reasons_lib/mcp_client.py` | `reasons/mcp_client.py` | Counterpart exists; content not sampled |
| `reasons_lib/mcp_server.py` | `reasons/mcp_server.py` | Counterpart exists; content not sampled |
| `reasons_lib/metadata.py` | `reasons/metadata.py` | Shim observed: `from reasons.metadata import *` |
| `reasons_lib/mind_service.py` | `reasons/mind_service.py` | Counterpart exists; content not sampled |
| `reasons_lib/network.py` | `reasons/network.py` | Counterpart exists; content not sampled |
| `reasons_lib/pg.py` | `reasons/pg.py` | Counterpart exists; content not sampled |
| `reasons_lib/propose_update.py` | `reasons/propose_update.py` | Counterpart exists; content not sampled |
| `reasons_lib/pubsub.py` | `reasons/pubsub.py` | Counterpart exists; content not sampled |
| `reasons_lib/repair.py` | `reasons/repair.py` | Counterpart exists; content not sampled |
| `reasons_lib/repair_premises.py` | `reasons/repair_premises.py` | Counterpart exists; content not sampled |
| `reasons_lib/report_belief.py` | `reasons/report_belief.py` | Counterpart exists; content not sampled |
| `reasons_lib/report_gated.py` | `reasons/report_gated.py` | Counterpart exists; content not sampled |
| `reasons_lib/review.py` | `reasons/review.py` | Counterpart exists; content not sampled |
| `reasons_lib/review_justifications.py` | `reasons/review_justifications.py` | Counterpart exists; content not sampled |
| `reasons_lib/review_premises.py` | `reasons/review_premises.py` | Counterpart exists; content not sampled |
| `reasons_lib/storage.py` | `reasons/storage.py` | Counterpart exists; content not sampled |
| `reasons_lib/verify.py` | `reasons/verify.py` | Counterpart exists; content not sampled |

## Missing shim

The canonical module without a `reasons_lib/` compatibility shim is:

- `reasons/merkle.py`

There is no `reasons_lib/merkle.py` entry in the `reasons_lib` enumeration. All other canonical `reasons/` entries, including the package `__init__.py`, have a corresponding `reasons_lib/` file.

## Topics to Explore

- [file] `reasons_lib/merkle.py` — Verify whether the missing shim is intentional or an omission.
- [file] `reasons/merkle.py` — Understand what canonical functionality is not exposed through `reasons_lib`.
- [repo] `reasons_lib` — Compare every shim file to confirm the uniform 3-line `from reasons... import *` pattern.
- [general] `backwards-compatibility-shim-policy` — Determine whether `reasons_lib` is expected to mirror every canonical module or only selected modules.
- [general] `search-tool-regex-discrepancy` — Investigate why the recorded grep searches returned zero despite sampled shim files containing matching strings.

## Beliefs

- `reasons-lib-is-a-backwards-compatibility-package` — `reasons_lib/__init__.py` re-exports from `reasons` via `from reasons import *`.
- `api-shim-imports-canonical-api` — `reasons_lib/api.py` contains `from reasons.api import *`.
- `cli-shim-imports-canonical-cli` — `reasons_lib/cli.py` contains `from reasons.cli import *`.
- `metadata-shim-imports-canonical-metadata` — `reasons_lib/metadata.py` contains `from reasons.metadata import *`.
- `merkle-lacks-reasons-lib-shim` — Canonical `reasons/merkle.py` exists, but there is no `reasons_lib/merkle.py` entry.
