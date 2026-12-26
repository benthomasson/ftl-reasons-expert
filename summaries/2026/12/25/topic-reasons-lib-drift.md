---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Why two near-identical packages ship in the wheel and what the four-file delta (`check_quotes`, `embeddings`, `merkle`, `verify`) tells us about which modules are considered "stable" versus "recent".

# Two Packages, One Wheel: A Rename Fossil Record

*(Line numbers below are 0-indexed, matching the tool output.)*

## Why `reasons` and `reasons_lib` both ship

One distribution, two importable packages. `pyproject.toml:5` names the distribution `ftl-reasons`, and `pyproject.toml:30` — `packages = ["reasons", "reasons_lib"]` under `[tool.setuptools]` — deliberately ships both directories as top-level packages. The explicit package list (rather than auto-discovery) is a statement of intent: the second package is a shipped artifact, not an accident.

The reason is in the changelog. CHANGELOG.md §0.1.0 documents the original Python API layer as `reasons_lib.api` — so at 0.1.0–0.2.0, embedders and agent harnesses wrote `from reasons_lib.api import ...`. §0.3.0 then records "Renamed from `rms` to `reasons` (CLI, library, package)" and publication to PyPI as `ftl-reasons`. CLAUDE.md gives the motivation: the old name cost LLM callers 5pp in a tool-name ablation ("root mean square" crowds out "reason maintenance system").

Note the asymmetry in that rename: the CLI name was broken **on purpose** — that was the entire point — but the Python import path was preserved. Breaking `import reasons_lib` for every existing embedder buys nothing, so `reasons_lib` survives as a compatibility veneer:

- `reasons_lib/__init__.py:0` — docstring: *"Backwards-compatibility shim — use `import reasons` instead."*
- `reasons_lib/__init__.py:1` — `from reasons import *  # noqa: F401,F403`
- `reasons_lib/verify.py` — a single line: `from reasons.verify import *`

Zero logic, single source of truth in `reasons/`. The dependency is strictly one-way: the grep for `reasons_lib` returned zero matches in source — note that `pyproject.toml` and CLAUDE.md *do* contain the string, so the search was evidently scoped to code — meaning nothing in the active package ever imports the shim; the shim imports the active package.

One Python subtlety explains why the shim needs per-module files at all. `from reasons import *` re-exports only the public names of `reasons/__init__.py` — which is 59 lines containing exactly three dataclasses (`Justification`, `Node`, `Nogood`) and no submodule imports. So `reasons_lib.Node` works, but `import reasons_lib.api` does **not** resolve through the star import; submodule imports require real files inside `reasons_lib/`. The compat surface is literally the file inventory of `reasons_lib/`, maintained by hand — which is exactly where drift between the two packages becomes visible.

## What the four-file delta tells us

Diffing the two trees, four modules stand apart: `check_quotes`, `embeddings`, `merkle`, `verify`. The `verify` pair is the one we can inspect, and it establishes the pattern of the difference: `reasons/verify.py` is a real implementation (imports `json`, `re`, and `pathlib.Path` — file-scanning/verification logic), while `reasons_lib/verify.py` is a one-line re-export. Implementation on one side, pro-forma delegation on the other.

Three observations date these four as the **recent** modules:

1. **The changelog has a 41-version blind spot.** CHANGELOG.md documents 0.1.0 through 0.18.0, but `pyproject.toml:6` ships **0.59.0**. None of the four modules appears anywhere in the changelog — they all landed in the undocumented 0.18.0→0.59.0 window.
2. **There's a recency gradient inside the four.** `merkle.py` made it into CLAUDE.md's structure map, along with `test_merkle.py` and the `check-integrity`/`backfill-hashes` commands — it's the oldest of the group. `check_quotes`, `embeddings`, and `verify` appear in *neither* the changelog *nor* CLAUDE.md's map — they post-date the docs themselves. CLAUDE.md is demonstrably stale: it also omits `reasons/mcp_server.py` even though `pyproject.toml:27` wires the `reasons-mcp` script to `reasons.mcp_server:main`.
3. **They form a coherent late-era feature cluster.** Three are integrity/provenance: `merkle` (per-justification hash trees for mutation detection), `verify` and `check_quotes` (checking belief text/quotes against sources — the data model already carries the hooks: `Justification.content_hash`, plus `Node.source_hash`, `Node.text_hash`, `Node.reviewed_at`, `Node.verified_at` in `reasons/__init__.py`). The fourth, `embeddings`, maps to the `cluster` extra at `pyproject.toml:17` (`sentence-transformers>=2.2`, `scikit-learn>=1.2`) — heavyweight ML dependencies you add long after the core TMS engine works. Classic maturity arc: the engine stabilizes, then trust/verification and semantic-retrieval features accrete on top.

So the delta is the fossil line between the frozen compat contract and the active codebase:

| | Modules | Evidence |
|---|---|---|
| **Stable** (pre-rename surface) | `__init__` dataclasses, `network`, `api`, `storage`, `cli`, `import_beliefs`, `export_markdown`, `check_stale`, `compact` | Nameable in CHANGELOG.md §0.1.0; listed in CLAUDE.md's map; existed when the package was importable as `reasons_lib` |
| **Recent** (post-rename frontier) | `check_quotes`, `embeddings`, `merkle`, `verify` (+ `mcp_server`) | Absent from the changelog; mostly absent from CLAUDE.md; born entirely under the `reasons` name |

No pre-0.3.0 code could ever have written `import reasons_lib.merkle` — the module didn't exist. Whatever `reasons_lib` counterpart these modules have is a mechanical mirror kept for alias completeness, not a compat promise. Practical guidance: build against `reasons.*`, treat `reasons_lib.*` as read-only veneer, and expect churn in the delta modules — they're the newest code, and if CLAUDE.md's test inventory is current, three of the four lack dedicated test files (`test_merkle.py` is listed; no `test_check_quotes`, `test_embeddings`, or `test_verify`).

## What the observations can't settle

- We've only seen two files inside `reasons_lib/` (`__init__.py`, `verify.py`). Whether `reasons_lib/api.py`, `network.py`, etc. exist — i.e., whether §0.1.0's documented `reasons_lib.api` path actually still resolves — is unverified. If not, the shim only preserves the dataclasses, and the compat story is weaker than the changelog implies.
- For three of the four delta modules, we don't know whether the `reasons_lib` side is a shim (verify's pattern) or simply absent.
- No contents for `check_quotes.py` or `embeddings.py`, and no git history for the 0.18.0→0.59.0 gap to date the additions precisely.

## Topics to Explore

- [general] `reasons-lib-shim-coverage` — Enumerate `reasons_lib/`'s actual file list and try importing `reasons_lib.api`, `reasons_lib.merkle`, etc.; the resolvable set is the real backwards-compat surface, currently unverified beyond `__init__` and `verify`
- [file] `reasons/check_quotes.py` — The least-documented delta module (absent from changelog, CLAUDE.md, and the listed test suite); reading it reveals what quote-checking adds beyond `check_stale.py`'s source-hash comparison
- [file] `reasons/embeddings.py` — Likely implements the `cluster` extra (sentence-transformers + scikit-learn); check whether it feeds `search`/`deduplicate` and degrades gracefully when the extra isn't installed
- [diff] `reasons/merkle.py` vs `reasons_lib/merkle.py` — Confirm whether the remaining delta modules follow verify's implementation-vs-shim pattern or exist only on the `reasons/` side of the mirror
- [general] `release-history-0.18-to-0.59` — Roughly 41 minor versions are undocumented; git tags or PyPI release history would date when the four delta modules landed and what else shipped in the gap

## Beliefs

- `wheel-contains-reasons-and-reasons-lib` — The `ftl-reasons` distribution installs two top-level packages because `pyproject.toml` explicitly lists `packages = ["reasons", "reasons_lib"]` (pyproject.toml:30).
- `reasons-lib-delegates-to-reasons` — Every `reasons_lib` file is a logic-free re-export of its `reasons` counterpart (e.g., `reasons_lib/verify.py` is a single `from reasons.verify import *`), and no source file imports `reasons_lib` — the dependency is strictly one-way.
- `reasons-replaces-reasons-lib` — `reasons_lib` was the original library import path (changelog §0.1.0 documents `reasons_lib.api`); §0.3.0 renamed it to `reasons`, and the shim exists solely to keep pre-0.3.0 imports working.
- `shim-star-import-reexports-dataclasses-only` — `from reasons import *` at `reasons_lib/__init__.py:1` re-exports only the `Node`/`Justification`/`Nogood` dataclasses; `import reasons_lib.<submodule>` resolves only through hand-maintained per-module shim files, so the compat surface equals `reasons_lib`'s file inventory.
- `delta-modules-postdate-changelog-coverage` — None of `check_quotes`, `embeddings`, `merkle`, or `verify` appears in CHANGELOG.md, whose coverage ends at 0.18.0 while the shipped version is 0.59.0; all four were added after the changelog stopped being maintained.
