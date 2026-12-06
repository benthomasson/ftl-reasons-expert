---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Repo Overview

# Reasons — Repository Overview

An implementation of John Doyle's 1979 Truth Maintenance System (TMS). Beliefs are nodes in a dependency network with automatic retraction propagation, restoration, contradiction detection, and dependency-directed backtracking. The repo also layers on a substantial operational stack: CLI, MCP server, optional Postgres, optional LLM providers, HuggingFace import/export, quote/staleness auditing, and semantic clustering.

---

## 1. Purpose

`ftl-reasons` (package name `ftl-reasons`, top-level module `reasons`) models a **belief set** as a graph where:

- Each node is a belief with a truth value `IN` or `OUT`.
- Nodes are either **premises** (believed by default) or **derived** (believed through a justification).
- Justifications come in SL/CP flavors with inlist and outlist (non-monotonic "believe X unless Y") semantics.
- When a node goes `OUT`, dependents are recomputed — cascading retraction.
- When restored, dependents come back automatically.
- **Nogoods** record contradictions; **dependency-directed backtracking** traces the justification graph to retract the responsible premise with minimal disruption.
- **Dialectical argumentation** is supported via `challenge`/`defend` commands.

The higher-level use case is *belief-base maintenance for AI agents and research notes*: import a `beliefs.md` registry, verify that quoted material actually appears in source files, flag stale source files by hash, and expose the whole graph as MCP tools or an LLM-ready compact summary.

---

## 2. Architecture

The project is a single Python distribution exposing two importable packages:

```
reasons/        ← primary package (33 modules)
reasons_lib/    ← near-identical mirror (31 modules; missing check_quotes.py, merkle.py)
```

Both are declared under `[tool.setuptools] packages`, and both are installable. The `reasons` package is the one wired to entry points (`reasons = "reasons.cli:main"`, `reasons-mcp = "reasons.mcp_server:main"`). `reasons_lib` appears to be a curated public-library mirror that trails the primary package — an important maintenance fact.

### Rough layering

| Layer | Modules | Responsibility |
|---|---|---|
| **Core TMS engine** | `network.py`, `storage.py`, `verify.py`, `contradictions.py`, `derive.py`, `metadata.py` | Node/justification storage, propagation, truth recomputation, nogood backtracking, source metadata |
| **Programmatic API** | `api.py` | Stable interface between CLI/MCP/LLM layers and the core engine |
| **CLI** | `cli.py` | Argparse-style dispatch for all `reasons <cmd>` subcommands |
| **MCP bridge** | `mcp_server.py`, `mcp_client.py` | Expose the reasoning engine over the Model Context Protocol |
| **Optional backends** | `pg.py`, `pubsub.py`, `mind_service.py` | Postgres persistence, event transport, service façade |
| **LLM-assisted workflows** | `llm.py`, `ask.py`, `propose_update.py`, `review*.py`, `repair*.py`, `report*.py`, `import_agent.py` | Natural-language Q&A, belief proposal, review/repair cycles |
| **Content integrity** | `check_stale.py`, `check_quotes.py`, `merkle.py` | Source-file hash drift, quote provenance, Merkle-based integrity checks |
| **Import/export** | `import_beliefs.py`, `export_markdown.py`, `export_card.py`, `build_wiki.py`, `hf.py` | Round trips with `beliefs.md`, model cards, wikis, HuggingFace |
| **Analysis/summarization** | `cluster.py`, `compact.py`, `contradictions.py` | Semantic grouping (sentence-transformers), token-budgeted summaries, contradiction scans |

### Design patterns worth noting

- **Feature-as-extra**: heavy deps (Postgres, sentence-transformers, MCP, LangChain family) are all optional extras in `pyproject.toml`; the core parser/engine has zero required third-party dependencies.
- **API module as boundary**: `api.py` exists so CLI, MCP, and LLM code can call into the engine without reaching into `network.py`/`storage.py` directly.
- **Dual package mirror**: `reasons` + `reasons_lib`, likely for backward compatibility or for exposing a "clean" library namespace distinct from the CLI distribution.

---

## 3. Key Components

### Engine
- **`reasons/storage.py`** — persistence layer. Default backing store is SQLite (`reasons.db`, per README); `reasons/pg.py` provides the Postgres alternative gated on the `[pg]` extra.
- **`reasons/network.py`** — dependency network: nodes, justifications, dependents, propagation of IN/OUT.
- **`reasons/verify.py`** — truth-value verification / recomputation of nodes against their justifications (the "why is X IN?" logic).
- **`reasons/contradictions.py`** — nogood records and dependency-directed backtracking to identify the premise to retract.
- **`reasons/derive.py`** — creates new derived nodes from justification structures.
- **`reasons/metadata.py`** — source refs, labels, hashes attached to nodes (`--source`, `--label`).

### Interfaces
- **`reasons/cli.py`** — all `reasons …` subcommands (`init`, `add`, `retract`, `assert`, `status`, `show`, `explain`, `challenge`, `defend`, `nogood`, `trace`, `hash-sources`, `propagate`, `log`, `search`, `list`, `import-beliefs`, `export`, `export-markdown`, `check-stale`, `check-quotes`, `compact`).
- **`reasons/api.py`** — Python-facing API (what tests exercise in `tests/test_api.py`).
- **`reasons/mcp_server.py` / `reasons/mcp_client.py`** — MCP server exposing the graph as tools, plus a client so external agents can drive it. `tests/test_ask_mcp.py` and `test_mcp_server.py` cover this surface.

### Content integrity
- **`reasons/check_stale.py`** — re-hashes source files listed on premises and flags any whose hash drifted (README: "5 fresh, 14 STALE").
- **`reasons/check_quotes.py`** — verifies that quoted material in belief text (`«…»`, `“…”`, `"…"`) actually appears in the referenced source files; exits non-zero on failure. Notably **only present in `reasons/`**, not `reasons_lib/`.
- **`reasons/merkle.py`** — supporting hashing helper; **also only in `reasons/`**.

### LLM workflows (optional extras)
- **`reasons/llm.py`** — provider wrapper (Anthropic, Vertex, OpenAI, Langfuse via extras).
- **`reasons/ask.py`** — natural-language Q&A backed by the belief graph.
- **`reasons/propose_update.py`**, **`review.py`**, **`review_justifications.py`**, **`review_premises.py`**, **`repair.py`**, **`repair_premises.py`** — an LLM-in-the-loop curation loop: propose, review, repair.
- **`reasons/report_belief.py`**, **`reasons/report_gated.py`** — reporting with quality gating.

### Import/export/summary
- **`reasons/import_beliefs.py`** — parses a `beliefs.md`-style registry (auto-detects adjacent `nogoods.md`).
- **`reasons/import_agent.py`** — imports a belief state from an external agent.
- **`reasons/export_markdown.py`**, **`export_card.py`**, **`build_wiki.py`**, **`hf.py`** — serialization targets (markdown, model cards, wiki, HuggingFace dataset).
- **`reasons/compact.py`** — token-budgeted summary of the current IN set for context injection.

### Distribution / analysis
- **`reasons/cluster.py`** — semantic clustering (`sentence-transformers`, `scikit-learn` extras).
- **`reasons/pubsub.py`**, **`reasons/mind_service.py`** — service/event layer for multi-process use.

---

## 4. Data Flow

**Typical write path (`add` / `retract` / `assert`)**

```
argv → cli.py → api.py → storage.py (SQLite or pg.py)
                        → network.py (mutate nodes/justifications)
                        → verify.py (recompute truth values)
                        → propagate: dependents re-evaluated, results logged
```

**Nogood path**

```
reasons nogood A B C → contradictions.py records nogood
                     → backtrack through justification graph
                     → identify minimal premise to retract
                     → same propagation cascade as retract
```

**Import path**

```
beliefs.md (+ auto-detected nogoods.md)
 → import_beliefs.py → api.py → nodes + justifications + nogoods
 → propagation → status reflects imported IN/OUT set
```

**Audit paths**

- `check-stale`: metadata source paths → filesystem stat + hash → compare to stored hash (`merkle.py`) → per-node fresh/stale verdict.
- `check-quotes`: parse quotes from each node's text → grep for them in referenced source files → exit non-zero on any miss.
- `compact`: read all IN nodes → truncate to `--budget` tokens → emit summary for LLM context.

**Query paths**

- `explain ID` / `trace ID`: walk the justification graph backward to premises.
- `search`: substring match over ID/text.
- `list`: filter by status / premises / has-dependents / challenged.
- `ask`: LLM + graph retrieval (optional extras required).

**Export paths**

- `export` → JSON dump of the network.
- `export-markdown` → beliefs.md-compatible file (`-o FILE`).
- `export_card` / `build_wiki` / `hf` → alternate serializations.

Audit logging throughout is stored with nodes so `reasons log` can replay a propagation trail.

---

## 5. Dependencies

`dependencies = []` — **the core has zero required third-party packages**; SQLite is stdlib.

Optional extras, and why each exists:

| Extra | Packages | Reason |
|---|---|---|
| `test` | `pytest`, `pytest-cov`, `pyyaml` | Unit test suite |
| `pg` / `test-pg` | `psycopg[binary]>=3.1` | Postgres backend (`pg.py`) |
| `cluster` | `sentence-transformers>=2.2`, `scikit-learn>=1.2` | Semantic clustering (`cluster.py`) |
| `mcp` | `mcp>=1.0` | MCP server/client (`mcp_server.py`, `mcp_client.py`) |
| `api` | `langchain-anthropic>=0.3` | Anthropic LLM provider |
| `vertex` | `langchain-google-vertexai>=2.0` | Google Vertex LLM provider |
| `langfuse` | `langfuse>=2.0` | LLM observability/tracing |
| `openai` | `openai>=1.0` | OpenAI LLM provider |
| `llm` | Anthropic + Vertex + Langfuse | Meta-extra pulling in all three |

The pattern: **everything non-stdlib is appended only when the corresponding module is loaded.** This keeps `pip install ftl-reasons` cheap and imposes no AI/DB couplings on callers who just want the TMS engine.

Test-only extra also includes `pyyaml`, suggesting the test fixtures read YAML (e.g., the `.github/workflows/tests.yml` may parametrize).

---

## 6. Entry Points

Declared in `pyproject.toml`:

```toml
[project.scripts]
reasons     = "reasons.cli:main"
reasons-mcp = "reasons.mcp_server:main"
```

- `reasons` — the full CLI (README section "Commands" enumerates 22+ subcommands).
- `reasons-mcp` — dedicated process exposing the belief network over MCP so external agents (e.g., Claude) can call `add`, `retract`, `explain`, etc.

Also importable as a library:

```python
import reasons          # primary package
import reasons_lib      # mirror (currently missing check_quotes.py, merkle.py)
```

`uv tool install ftl-reasons` / `uvx ftl-reasons <command>` are the recommended run-without-install paths.

---

## 7. Configuration

- **`pyproject.toml`** — package metadata (v`0.59.0`, MIT, Python `>=3.10`), optional-extras matrix, console scripts, `[tool.pytest.ini_options] testpaths = ["tests"]`.
- **Data store** — default `reasons.db` (SQLite) created by `reasons init`. Postgres selectable via `pg.py` + `[pg]` extra (connection details via environment at runtime; not declared in `pyproject.toml`).
- **Per-node config** — `--source` (relative file path used for staleness/hash and quote checks), `--label` (freeform note).
- **CLI flags as config** — `--budget`, `--no-truncate`, `--all`, `--node ID`, `--format json`, `--strict`, `--visible-to`, `--force`.
- **Skill manifest** — `.claude/skills/reasons/SKILL.md` ships a Claude skill descriptor, implying the project is *meant* to be driven from LLM clients (verifying quotes, importing agent belief states, etc.).
- **CI** — `.github/workflows/tests.yml`; contributor docs in `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `CHANGELOG.md`, `CLAUDE.md`.

---

## 8. Module Boundaries

Observed (and inferred) rules, worth codifying:

1. **CLI ↔ core**: `cli.py` should reach the engine only through `api.py`. Tests such as `tests/test_cli.py` and `tests/test_api.py` exercise those separately, which only works if the CLI is a thin adapter.
2. **Optional-dep containment**: modules gated behind extras must **guard their imports** so `import reasons` never fails without them. This is why `pg.py`, `cluster.py`, `llm.py`, `mcp_server.py`, `mcp_client.py` are separate — importing them requires the extra; nothing else may require them.
3. **Core is dependency-free**: `network.py`, `storage.py`, `verify.py`, `contradictions.py`, `api.py` must import only stdlib and each other. If `verify.py` started importing `llm.py`, the "zero required deps" guarantee would break.
4. **`reasons` vs `reasons_lib`**: whichever is the canonical source, changes must be mirrored. Currently they diverge (see below).
5. **No reverse imports** — `api.py` must not import `cli.py`; `cli.py` must not import `mcp_server.py`.

---

## 9. Extension Points

Where to hook new behavior:

| Goal | Where |
|---|---|
| New CLI subcommand | `reasons/cli.py` (register subparser, call into `api.py`) |
| New persistence backend | New `reasons/<backend>.py` alongside `pg.py`; wire a `--backend` flag |
| New importer (e.g., Notion, Obsidian) | New `reasons/import_<name>.py` mirroring `import_beliefs.py` / `import_agent.py` |
| New exporter | `export_<format>.py` pattern (`export_markdown.py`, `export_card.py`, `build_wiki.py` are precedents) |
| New LLM provider | Extend `llm.py`; add a new extra in `pyproject.toml` (mirror `api`/`openai`/`vertex`) |
| New MCP tool | `mcp_server.py` (register tool → dispatch → `api.py`) |
| New validation rule | `verify.py` (truth rules), `contradictions.py` (nogood rules), `check_quotes.py` / `check_stale.py` (integrity rules) |
| New review/repair workflow | New `review_<x>.py` / `repair_<x>.py`, following `review_justifications.py` |
| New automation target | `mind_service.py` / `pubsub.py` for event-driven use |

**Note:** if you extend anything in `reasons/`, also update `reasons_lib/` (see constraint below) — otherwise the two packages drift.

---

## 10. Known Constraints

1. **`reasons_lib` is out of sync with `reasons`.** Both packages are installed, but `reasons_lib/` lacks `check_quotes.py` and `merkle.py` — so `reasons_lib.check_quotes` will `ImportError`. Any feature added to `reasons/` must be mirrored (or `reasons_lib` deprecation must be completed).
2. **Single-process, file-backed by default.** The README's examples all assume one `reasons.db` file. Postgres via `pg.py` is the only multi-process story, and it requires the `[pg]` extra.
3. **Python `>=3.10`.** `requires-python = ">=3.10"` — 3.9 and earlier are unsupported.
4. **Zero core third-party deps is a hard invariant.** Breaking it (importing `openai`, `psycopg`, etc. at module top-level in a core module) would make the "install with no extras" claim false.
5. **Content-integrity features depend on the filesystem.** `check-stale` and `check-quotes` require the referenced source files to be present relative to the working directory; there's no remote-fetch fallback shown in the tree.
6. **Test surface is large relative to code.** 68 test files under `tests/`, README claims 2,149 tests — the behavioral contracts are pinned tightly (`test_dialectical.py`, `test_backtracking.py`, `test_nogood_id.py`, `test_roundtrip.py`, `test_migrate_defeaters.py`, …). Any change to propagation semantics is expected to be caught by CI.
7. **AI-driven workflows are optional and additive.** `ask`, `propose_update`, `review*`, `repair*`, `report*` all sit behind extras; the TMS core does not depend on any model.

---

## Topics to Explore

- [file] `reasons/cli.py` — The dispatcher for every subcommand; the single best place to understand what the project actually does end-to-end.
- [file] `reasons/api.py` — The stable programmatic surface; reveals which invariants are contractual vs. incidental.
- [file] `reasons/storage.py` — Persistence layer; how nodes, justifications, nogoods, and audit log are serialized.
- [file] `reasons/mcp_server.py` — How the TMS is exposed as MCP tools for external agents.
- [general] `reasons-vs-reasons-lib-divergence` — Why two near-identical packages are shipped, whether mirroring is automated, and what `check_quotes.py` / `merkle.py` being absent from `reasons_lib` implies about the release process.

---

## Beliefs

- `reasons-has-zero-required-runtime-dependencies` — `pyproject.toml` sets `dependencies = []`; SQLite, MCP, Postgres, LLM, and clustering support are all gated behind optional extras.
- `reasons-lib-omits-check-quotes-and-merkle` — `reasons/` contains 33 modules while `reasons_lib/` contains 31; `check_quotes.py` and `merkle.py` exist only under `reasons/`.
- `reasons-cli-resolves-to-cli-main` — The `reasons` console script maps to `reasons.cli:main`, making `reasons/cli.py` the primary CLI entry point.
- `reasons-mcp-resolves-to-mcp-server-main` — The `reasons-mcp` console script maps to `reasons.mcp_server:main`, exposing the engine as a separate MCP process.
- `reasons-requires-python-3-10` — `requires-python = ">=3.10"` in `pyproject.toml`; earlier Python versions are unsupported.
