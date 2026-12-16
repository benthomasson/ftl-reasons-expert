---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Locate the real curation module and call sites to determine whether a public boundary exists for a deprecation warning.

## Locating the curation module and public boundary

### 1. There is no module or symbol named “curation”

The search for `(?i)curat` returned **0 matches**:

```json
"locate_curation_terms": {
  "pattern": "(?i)curat",
  "matches": [],
  "total_count": 0
}
```

So there is no source file, function, or symbol named `curation` or `curate` in the observed search. Any “real curation module” must be inferred from review/proposal terminology rather than directory or symbol naming.

### 2. The closest real implementation is the review/proposal pipeline

The likely curation-related implementation is split across these files:

| File | Evidence | Interpretation |
|---|---|---|
| `reasons/propose_update.py` | `def propose_updates(...)` at line 291; formatting helper docstring at line 94; “Beliefs to review” at line 88 | Core proposal/review logic for beliefs |
| `reasons/review.py` | Imported by `reasons/repair.py` at line 17: `from .review import format_belief_for_review` | Contains review-formatting helper used by repair flow |
| `reasons/mcp_server.py` | `def propose_update(...)` at line 268; calls `api.propose_update(...)` at line 287 | Public MCP wrapper around the functional API |
| `reasons/api.py` | `mcp_server.py:287` calls `api.propose_update`; module docstring calls this the “Functional Python API” for callers | Likely public function boundary for the proposal/update operation |
| `reasons/repair.py` | Uses `format_belief_for_review` at lines 305 and 400 | Consumer of the review/curation helper |

Important: the broad search for `review_justifications|review_premises|propose_update|review` returned **665 matches**, but many are false positives such as `reviewed_at` fields in `reasons/__init__.py:47` and `reasons/network.py:83,111`, or generic prose like “need review” in `reasons/compact.py:27`. That search is too broad to establish the complete call graph.

### 3. Public boundaries that do exist

There are two clear public-facing package boundaries:

1. **`reasons` package**  
   - `reasons/__init__.py` defines public dataclasses: `Justification`, `Node`, and `Nogood`.
   - It does **not** export `propose_update`, `review`, or curation functions directly.
   - `reasons/api.py` describes itself as the “Functional Python API” that callers can use without storage lifecycle or argparse. That makes `reasons.api` a public functional boundary.

2. **`reasons_lib` compatibility package**  
   - `reasons_lib/__init__.py` line 1 says: “Backwards-compatibility shim — use `import reasons` instead.”
   - line 2: `from reasons import *`
   - `reasons_lib/api.py` line 1 says: “Backwards-compatibility shim — use `from reasons.api` instead.”
   - line 2: `from reasons.api import *`
   - `pyproject.toml` packages both:
     ```toml
     packages = ["reasons", "reasons_lib"]
     ```

So `reasons_lib` is explicitly a public compatibility boundary.

### 4. Existing “deprecated” matches are not runtime warnings

The deprecation-pattern search found only three matches:

- `reasons/api.py:4735`: a string literal containing `'deprecated'`, likely part of a tag vocabulary.
- `reasons/cli.py:3402`: a CLI help string: `help="(deprecated alias for --domain-id)"`.
- `reasons/cli.py:4300`: a CLI help string: `p = sub.add_parser("research", help="Alias for 'repair' (deprecated)")`.

There are **no `warnings.warn` or `DeprecationWarning` matches** in the observed results. Therefore, no existing runtime deprecation-warning mechanism was found.

### 5. Does a public boundary exist for a curation deprecation warning?

**Partially, but not conclusively for a “curation” module.**

- A public package boundary exists: `reasons_lib`, the backwards-compatibility shim.
- A public functional API boundary likely exists: `reasons.api`, which `reasons_lib/api.py` re-exports via `from reasons.api import *`.
- `reasons/mcp_server.py:propose_update` is a shipped MCP-facing entry point because `pyproject.toml` declares:
  ```toml
  reasons-mcp = "reasons.mcp_server:main"
  ```

However, the observations do **not** prove where `api.propose_update` is defined or whether it is included in `reasons.api.__all__`/public exports. Also, no module named `curation` exists, and `reasons/review.py` content is not shown. So the precise curation-specific public boundary is not established.

### Conclusion

There is no discoverable module named `curation`. The real review/proposal flow appears to live in `reasons/propose_update.py`, `reasons/review.py`, `reasons/api.py`, and `reasons/mcp_server.py`.

A public compatibility boundary exists at `reasons_lib`, and a public functional API boundary likely exists at `reasons.api` / `reasons_lib.api`. But the observations are insufficient to confirm whether a curation-specific public boundary exists for emitting a deprecation warning. Missing evidence includes the definition of `reasons.api.propose_update`, the contents of `reasons/review.py`, any `__all__` declarations, and a focused call-site search.

## Topics to Explore

- [file] `reasons/review.py` — Contains `format_belief_for_review`, imported by `reasons/repair.py:17`; inspect for actual review/curation entry points.
- [function] `reasons/api.py:propose_update` — Called by `reasons/mcp_server.py:287`; verify signature, public visibility, and whether it is the right deprecation boundary.
- [file] `reasons/propose_update.py` — Implements `propose_updates` at line 291 and belief formatting for LLM review; likely core curation logic.
- [function] `reasons/mcp_server.py:propose_update` — MCP-facing wrapper at line 268; check decorators and whether it is a public tool boundary.
- [file] `reasons_lib/api.py` — Backwards-compatibility star-import shim; determine whether curation APIs are re-exported and where to warn.

## Beliefs

- `curation-term-absent` — No source match for `(?i)curat` was found, so no observed module or symbol is named “curation”.
- `reasons-lib-is-shim` — `reasons_lib/__init__.py` and `reasons_lib/api.py` are backwards-compatibility shims that star-import from `reasons` and `reasons.api`.
- `mcp-propose-update-calls-api` — `reasons/mcp_server.py:propose_update` calls `api.propose_update` at line 287.
- `review-helper-imported-by-repair` — `reasons/repair.py` imports `format_belief_for_review` from `.review` at line 17 and uses it at lines 305 and 400.
- `deprecation-matches-are-not-runtime-warnings` — The three deprecation-pattern matches are string literals or CLI help text, not `warnings.warn` calls.
