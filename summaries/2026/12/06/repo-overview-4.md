---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Repo Overview

# Reasons — Repository Overview

## Purpose

**ftl-reasons** is a Python implementation of **Doyle's Truth Maintenance System** (TMS, 1979). It solves a specific problem in knowledge representation: how to maintain a set of beliefs when some of them are retracted. Instead of asking callers to manually recompute which conclusions still hold after a fact is withdrawn, the TMS records *why* each belief is held (in the form of justifications) and **automatically cascades** retractions and restorations through the dependency graph.

Concretely, the library is used to:

- Model a belief network as nodes with truth values **IN** (believed) / **OUT** (retracted).
- Distinguish **premises** (assumed true) from **derived** nodes (believed because a justification holds).
- Propagate retractions when premises change, and restore dependents without rederiving them.
- Record **nogoods** (mutually inconsistent sets of nodes) and use **dependency-directed backtracking** to retract the *responsible premise* with minimal disruption.
- Support **non-monotonic reasoning** with an outlist ("believe X unless Y").
- Provide **dialectical argumentation** primitives: challenge/defend a belief and reason about the result.

In practice, the repo ships a CLI (`reasons`), a JSON/markdown import-export pipeline, a Model Context Protocol server (`reasons-mcp`), and LLM-assisted workflows for repairing beliefs and reviewing justifications.

---

## Architecture

The repository has three layers: a **persistence layer**, a **TMS engine / domain layer**, and a fleet of **front-ends** (CLI, MCP, Python API, LLM-adjacent utilities).

```
             ┌──────────────────────────────────────────────┐
             │  Front-ends                                   │
             │  cli.py · mcp_server.py · mcp_client.py ·    │
             │  api.py (Python API) · mind_service.py       │
             └──────────────────┬───────────────────────────┘
                                │
             ┌──────────────────▼───────────────────────────┐
             │  TMS engine (network, derive, verify,        │
             │  contradictions, repair, cluster, …)         │
             └──────────────────┬───────────────────────────┘
                                │
             ┌──────────────────▼───────────────────────────┐
             │  Persistence                                 │
             │  storage.py (SQLite) · pg.py (Postgres) ·    │
             │  metadata.py · merkle.py                     │
             └──────────────────────────────────────────────┘
```

Notable design choices:

- **Zero runtime dependencies.** The core package (`ftl-reasons`) has `dependencies = []`. Everything else (Postgres, LLM SDKs, sentence-transformers, MCP, Langfuse) is delivered via optional extras. This makes the library embeddable in environments where anything beyond the stdlib is unacceptable.
- **Dual front-ends over a shared engine.** The CLI and the MCP server both sit on top of the same domain layer, so behaviour stays consistent across surfaces.
- **Dual package layout.** Both `reasons/` and `reasons_lib/` are declared in `[tool.setuptools] packages`. They are almost (but not quite) mirror images. This is a strong signal of a **namespace shim / rename in progress** — `reasons_lib` is missing `check_quotes.py` and `merkle.py` relative to `reasons/`. Anybody reading or extending this code should treat `reasons/` as the canonical package and verify `reasons_lib/` before touching it.
- **Beliefs-as-data.** Nodes, justifications, nogoods, and the propagation audit log are all first-class persisted records — not in-memory objects recomputed at runtime. This is what enables `reasons check-stale`, `reasons check-quotes`, and the markdown import/export round-trip.

---

## Key Components

Grouped by responsibility:

### TMS engine
| Module | Responsibility (inferred from name + README) |
|---|---|
| `reasons/network.py` | The dependency graph: nodes, edges, justification evaluation. Almost certainly the propagation core. |
| `reasons/derive.py` | Derivation / inference helpers — the machinery behind `reasons add --sl …` and `--cp …`. |
| `reasons/contradictions.py` | Detection and handling of nogoods; drives dependency-directed backtracking. |
| `reasons/verify.py` | Verification pass over the network (assertion of invariants). |
| `reasons/derive.py`, `reasons/compact.py` | Token-budgeted summaries used for LLM context injection (`reasons compact --budget N`). |
| `reasons/cluster.py` | Semantic clustering (sentence-transformers). Optional. |
| `reasons/merkle.py` | Merkle-hashing utility for nodes / content-addressed verification. |

### Persistence
| Module | Responsibility |
|---|---|
| `reasons/storage.py` | Default SQLite backend (`reasons.db`). |
| `reasons/pg.py` | Postgres backend (`[pg]` extra) — makes the tool multi-process friendly. |
| `reasons/metadata.py` | Node metadata (source, label, timestamps, access tags). |
| `reasons/merkle.py` | Content hashing used for staleness tracking. |

### CLI and API
| Module | Responsibility |
|---|---|
| `reasons/cli.py` | `reasons` console script; dispatches to subcommands defined by the README's command table. |
| `reasons/api.py` | Programmatic Python surface — what the CLI and MCP server both call into. |

### MCP / agent integration
| Module | Responsibility |
|---|---|
| `reasons/mcp_server.py` | Entry point for `reasons-mcp`; exposes the belief network to MCP clients. |
| `reasons/mcp_client.py` | Client for talking to an MCP host. |
| `reasons/mind_service.py` | Higher-level service wrapping the belief network (used by agent workflows). |
| `reasons/import_agent.py` | Import beliefs produced by an agent. |
| `reasons/ask.py` | Query/answer style interaction with the belief network. |

### Import / export / wiki
| Module | Responsibility |
|---|---|
| `reasons/import_beliefs.py` | Imports `beliefs.md` (and auto-detects `nogoods.md`). |
| `reasons/export_markdown.py` | Writes beliefs.md-compatible output. |
| `reasons/export_card.py` | Model-card-style export of beliefs. |
| `reasons/build_wiki.py` | Generates a wiki from the belief graph. |
| `reasons/hf.py` | Hugging Face helpers (import/upload). |

### Quality / curation
| Module | Responsibility |
|---|---|
| `reasons/check_stale.py` | Detects source file hash drift for IN nodes. |
| `reasons/check_quotes.py` | Verifies that quoted text in belief bodies actually appears in the source file. |
| `reasons/review*.py` | Human/LLM review of premises and justifications. |
| `reasons/repair*.py` | Automated repair of broken justifications and premises. |
| `reasons/propose_update.py` | Propose changes to existing beliefs. |
| `reasons/report_belief.py`, `reasons/report_gated.py` | Reporting / gated reporting of beliefs (per access tags). |

### LLM
| Module | Responsibility |
|---|---|
| `reasons/llm.py` | Provider abstraction over Anthropic / Vertex / OpenAI / Langfuse. |
| `reasons/ask.py` | Natural-language query over the belief network. |

### Infra
| Module | Responsibility |
|---|---|
| `reasons/pubsub.py` | Change notifications for the network (used by `mind_service` / `network`). |

---

## Data Flow

The typical path for a user action:

```
CLI arg ─▶ cli.py dispatch ─▶ api.py / network.py (mutation + evaluation)
                                     │
                                     ▼
                               storage.py (SQLite)
                                     │
          ┌──────────────────────────┼───────────────────────────┐
          ▼                          ▼                           ▼
   cascade propagation      audit-log append             hash / source
   (retract / assert)       (`reasons log`)              (`check-stale`)
                                     │
                                     ▼
                             reads via `status`/`explain`/`show`
```

Concretely:

1. **Input** — a CLI call (`reasons add`, `reasons retract`, `reasons nogood`, `reasons import-beliefs …`) or an API call.
2. **Mutation** — `network.py` / `derive.py` writes a new node, justification, or edge. `storage.py` (or `pg.py`) persists it.
3. **Evaluation** — the engine recomputes truth values: derived nodes are IN iff some justification is *valid* (inlist IN, outlist OUT). Invalid justifications cascade to dependents.
4. **Backtracking** — on `nogood`, `contradictions.py` walks the justification graph back to responsible premises and retracts the *least disruptive* one.
5. **Output** — `status`, `explain`, `show`, `log`, `export-markdown`, `compact`, `export`.

Import paths are a second major flow: `import_beliefs.py` parses `beliefs.md`/`nogoods.md`, builds the full graph, and calls into storage directly (bypassing per-node `reasons add` for speed and fidelity).

---

## Dependencies

From `pyproject.toml`:

| Extra | Packages | Why |
|---|---|---|
| *(core)* | **none** | Keeps the TMS engine embeddable without a dependency footprint. |
| `test` | `pytest`, `pytest-cov`, `pyyaml` | Test runner + fixtures (the repo has ~2,149 tests across 73 files). |
| `pg` | `psycopg[binary]>=3.1` | Postgres backend for multi-process / shared-store deployments. |
| `cluster` | `sentence-transformers`, `scikit-learn` | Semantic clustering of nodes (`reasons/cluster.py`). |
| `mcp` | `mcp>=1.0` | Model Context Protocol server/client. |
| `api` | `langchain-anthropic>=0.3` | LLM provider for review/repair/ask flows. |
| `vertex` | `langchain-google-vertexai>=2.0` | Vertex AI LLM provider. |
| `openai` | `openai>=1.0` | OpenAI provider. |
| `langfuse` | `langfuse>=2.0` | LLM observability. |
| `llm` | (all of the above) | Bundle for LLM-backed features. |

The deliberate absence of core deps means CI can run the majority of the suite (propagation, cascade, backtracking, markdown round-trip) without network access or provider credentials.

---

## Entry Points

Declared in `[project.scripts]`:

- **`reasons`** → `reasons.cli:main` — the CLI. Handles `init`, `add`, `retract`, `assert`, `nogood`, `explain`, `trace`, `status`, `list`, `search`, `import-beliefs`, `export`, `export-markdown`, `compact`, `check-stale`, `check-quotes`, `hash-sources`, `challenge`/`defend`, `propagate`, `log`, etc.
- **`reasons-mcp`** → `reasons.mcp_server:main` — the MCP server for agent integrations.

The Python API is invoked as `import reasons.api`, and via package re-exports in `reasons/__init__.py`.

---

## Configuration

- **Runtime config** is mostly *argument driven* (CLI flags such as `--budget`, `--format json`, `--status OUT`, `--premises`, `--has-dependents`, `--challenged`, `--no-truncate`).
- **Storage backend** is chosen by extra + presumably a DSN — the default is a local `reasons.db` in the CWD; Postgres is opt-in via `psycopg`.
- **LLM providers** are selected by installing the corresponding extra; API keys come from provider-standard env vars (Anthropic, Vertex, OpenAI) and Langfuse keys for observability. There is no layered config file in the tree — this is deliberate.
- **Build/test config** is `pyproject.toml` (`[tool.setuptools]`, `[tool.pytest.ini_options] testpaths = ["tests"]`).
- **CI** is `.github/workflows/tests.yml`.
- A **Claude skill** lives at `.claude/skills/reasons/SKILL.md`, so the repo can be consumed by Claude-based agent tooling.

---

## Module Boundaries

Based on the file tree and the split into `storage.py` + `pg.py` + `api.py` + `cli.py`, the intended dependency direction is:

```
cli / mcp_server / mind_service        ← front-end
             │
             ▼
           api.py                        ← stable programmatic surface
             │
             ▼
   network / derive / contradictions /   ← engine, works over abstract storage
   verify / compact / cluster / merkle
             │
             ▼
   storage.py  ·  pg.py                 ← interchangeable backends
             │
             ▼
        (SQLite / Postgres)
```

Rules-of-thumb that hold in this layout:

1. **Storage never imports the CLI.** `storage.py` is a leaf; it may import `metadata.py` and `merkle.py` but nothing higher.
2. **The engine talks to storage through an interface**, not to a specific database. `pg.py` mirrors `storage.py` so they can be swapped.
3. **`api.py` is the single public façade** — the CLI and MCP server route through it (rather than poking `network.py` directly), which is what keeps the two front-ends consistent.
4. **Import/export, review, repair, and LLM utilities are peripheral.** They consume the engine but the engine does not depend on them.
5. **`reasons_lib/` mirrors `reasons/`** but is not identical — treat the divergence as a compatibility shim that should be verified before any refactor. Do not "fix" the duplication by deleting one unless you've confirmed no downstream import path depends on it.

The zero-dependency core is the strongest boundary in the repo: nothing in the engine layer may import `psycopg`, `sentence-transformers`, `mcp`, `langchain-*`, or provider SDKs.

---

## Extension Points

Where a developer would naturally add capability:

- **New storage backend** — implement the same interface as `storage.py` / `pg.py` and register a new extra in `pyproject.toml`.
- **New CLI subcommand** — add a handler in `reasons/cli.py` and expose the underlying operation through `reasons/api.py` so `reasons-mcp` can reuse it.
- **New MCP tool** — expose a callable from `api.py` in `reasons/mcp_server.py`.
- **New LLM provider** — implement the adapter interface in `reasons/llm.py` and add an extra to `pyproject.toml`.
- **New justifications / reasoning modes** — `network.py` + `derive.py` is where existing SL/CP/outlist logic lives; new TMS justification semantics (e.g., assumed vs. default) belong there.
- **New import formats** — mirror `import_beliefs.py` / `hf.py` / `import_agent.py`; the parse → build-graph pattern is already established.
- **New curation checks** — `check_stale.py` and `check_quotes.py` are templates for source-tracking checks; add a module next to them and wire a subcommand.

Tests are added in `tests/test_<module>.py`; `tests/conftest.py` holds shared fixtures (likely a temporary SQLite DB).

---

## Known Constraints

- **Python ≥ 3.10** (`requires-python = ">=3.10"`); relies on modern typing (`X | Y`, `match`, etc.).
- **Single-process by default.** SQLite is the default backend, so file locking applies; multi-process or shared-store usage requires the `[pg]` extra and a running Postgres.
- **Zero-dependency core**, which means anything complex (LLMs, embeddings, MCP) is opt-in and version-pinned via extras. A bare install is fully offline-capable.
- **LLM provider credentials are required** for `review*`, `repair*`, `ask`, and any LLM-assisted `propose_update`. Those code paths are unavailable without the relevant extra.
- **MCP is optional.** `reasons-mcp` requires `mcp>=1.0`.
- **Clustering requires GPU-scale libs** (`sentence-transformers`, `scikit-learn`) and is thus optional.
- **The `reasons/` and `reasons_lib/` duplication** is a live constraint: feature-level fixes must be mirrored or the two namespaces will diverge. `check_quotes.py` and `merkle.py` are the current known gaps.
- **Dual entry points share state on disk**, so invoking `reasons` and `reasons-mcp` concurrently against the same SQLite file can contend for locks — a reason the Postgres backend exists.

---

## Topics to Explore

- [file] `reasons/network.py` — The propagation engine and dependency graph; the heart of the retraction cascade and restoration logic.
- [file] `reasons/storage.py` — SQLite schema, indexing choices, and the audit-log layout that every other module depends on.
- [function] `reasons/cli.py:main` — The dispatcher that maps the README command table to `api.py` functions; where you'd add a new subcommand.
- [general] `reasons-lib-duplication` — Why both `reasons/` and `reasons_lib/` exist, how they diverge (missing `check_quotes.py`, `merkle.py`), and which is the compatibility shim versus the canonical package.
- [file] `tests/conftest.py` — The shared fixtures (temp DB, seeded network) that the 73 test modules rely on; useful before adding your own coverage.
- [file] `.github/workflows/tests.yml` — CI matrix: which extras the suite runs against, and therefore which dependency combinations are guaranteed green.

---

## Beliefs

- `ftl-reasons-has-zero-core-dependencies` — The base `dependencies` list in `pyproject.toml` is empty; all extra capability (Postgres, LLM, MCP, clustering) is opt-in via `[project.optional-dependencies]`.
- `reasons-is-a-truth-maintenance-system` — The library implements Doyle's 1979 TMS: nodes with IN/OUT truth values, justifications, retraction cascades, and dependency-directed backtracking.
- `justifications-support-sl-cp-and-outlist` — Justification kinds include SL (in-list all IN), CP (assumption list consistent), and an outlist for non-monotonic "believe X unless Y" reasoning, per the README command table.
- `reasons-lib-mirrors-reasons-but-lacks-check-quotes-and-merkle` — The `reasons_lib/` package ships every module in `reasons/` except `check_quotes.py` and `merkle.py`, indicating a partial shim rather than a full duplicate.
- `cli-and-mcp-server-are-the-two-console-scripts` — `[project.scripts]` exposes `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`; both route through the shared engine rather than each reimplementing it.
- `sqlite-is-default-storage-postgres-is-opt-in` — The README instructs `reasons init` to create `reasons.db`, while Postgres is only available via the `[pg]` extra (`psycopg[binary]>=3.1`).
