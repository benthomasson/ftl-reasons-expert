---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Check that every ImportError names the correct install extra: `pg`, `cluster`, `mcp`, `api`, `vertex`, `openai`.

## Verdict

Not every explicit `ImportError` message names a project install extra. Based on the observed `raise ImportError` sites, **5 of 7 name an allowed extra**, while **2 name the underlying package instead of the `ftl-reasons[...]` extra**.

`pyproject.toml` declares the relevant optional dependencies: `pg`, `cluster`, `mcp`, `api`, `vertex`, and `openai` (plus `langfuse` and `llm`).

| Raise site | Observed message text | Correct extra? | Result |
|---|---|---|---|
| `reasons/cluster.py:28` | line 30: `pip install 'ftl-reasons[cluster]'` | `[cluster]` | Pass |
| `reasons/llm.py:208` | line 210: `pip install 'ftl-reasons[api]'` | `[api]` | Pass |
| `reasons/llm.py:215` | line 217: `pip install 'ftl-reasons[vertex]'` | `[vertex]` | Pass |
| `reasons/llm.py:252` | line 254: `pip install 'ftl-reasons[openai]'` | `[openai]` | Pass |
| `reasons/mcp_client.py:23` | line 25: `pip install 'mcp>=1.0'` | `[mcp]` | Fail / needs review |
| `reasons/mcp_server.py:18` | line 20: `pip install 'ftl-reasons[mcp]'` | `[mcp]` | Pass |
| `reasons/pg.py:92` | line 94: `pip install 'psycopg[binary]>=3.1'` | `[pg]` | Fail / needs review |

The two mismatches are:

- `reasons/mcp_client.py:23` tells users to install the `mcp` package directly, not `ftl-reasons[mcp]`. This is inconsistent with `reasons/mcp_server.py:18`, which correctly names `[mcp]`.
- `reasons/pg.py:92` tells users to install `psycopg[binary]`, not `ftl-reasons[pg]`. The dependency is the same underlying package as the `pg` extra, but the message does not name the extra.

Other relevant observations:

- The docstrings in `reasons/mcp_client.py:6` and `reasons/pg.py:6` also name raw dependencies rather than project extras.
- `reasons/cli.py:1891` has `except ImportError as e:`, but the observations do not include its message/rethrow behavior, so it cannot be fully evaluated.
- Test coverage is partial: `tests/test_cluster.py:28` asserts `ftl-reasons[cluster]`, but `tests/test_llm.py:238` and `tests/test_llm.py:243` match underlying package names like `langchain-anthropic` and `langchain-google-vertexai`, not the `[api]`/`[vertex]` extras. There is no observed test asserting `ftl-reasons[mcp]` or `ftl-reasons[pg]` for the failing sites.

## Topics to Explore

- [file] `reasons/mcp_client.py` — Inspect the import guard and decide whether the error should point to `ftl-reasons[mcp]` instead of raw `mcp>=1.0`.
- [file] `reasons/pg.py` — Inspect the psycopg guard and update the message to `ftl-reasons[pg]` if the rule is meant to be literal.
- [file] `reasons/llm.py` — Verify each `except ImportError` at lines 23, 30, 37, and 44 maps to the correct `[api]`, `[vertex]`, or `[openai]` raise.
- [file] `reasons/cli.py` — Inspect `except ImportError as e` at line 1891 to see whether it emits any install-extra hint.
- [general] `import-error-extra-tests` — Add or parameterize tests that assert every ImportError names `ftl-reasons[pg|cluster|mcp|api|vertex|openai]`.

## Beliefs

- `pyproject-declares-six-checked-extras` — `pyproject.toml` defines optional dependencies named `pg`, `cluster`, `mcp`, `api`, `vertex`, and `openai`.
- `cluster-import-error-names-cluster-extra` — `reasons/cluster.py:28` raises an ImportError whose message at line 30 names `ftl-reasons[cluster]`.
- `llm-import-errors-name-api-vertex-openai-extras` — `reasons/llm.py` names `[api]`, `[vertex]`, and `[openai]` at lines 210, 217, and 254 respectively.
- `mcp-client-import-error-names-package-not-extra` — `reasons/mcp_client.py:23` tells users to install `mcp>=1.0`, not `ftl-reasons[mcp]`.
- `pg-import-error-names-package-not-extra` — `reasons/pg.py:92` tells users to install `psycopg[binary]>=3.1`, not `ftl-reasons[pg]`.
