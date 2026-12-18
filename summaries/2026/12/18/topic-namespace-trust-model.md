---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: How `namespace:*` prefixing + `namespace:active` gate implements per-agent trust, and how `list_namespaces` / `ensure_namespace` fit into that model.

# How namespace prefixing + `namespace:active` implements per-agent trust

The observations point to a **sentinel/registry-style namespace model**, not a cryptographic trust system:

- A namespace is a string prefix used to partition node IDs, e.g. `agent1:<local-node-id>`.
- `agent1:active` is a special premise node that marks the namespace as initialized or active.
- `ensure_namespace` creates/ensures that active premise before a namespace is used.
- `list_namespaces` discovers the active namespaces.
- Namespace-aware reads filter by prefix, e.g. “show me nodes under `agent1:`”.

## 1. Namespace prefixing partitions agents

`reasons/api.py:105` defines `_resolve_namespace(node_id: str, namespace: str | None)`, which is the likely central place where a local node ID is combined with an optional namespace prefix. The API and MCP docs consistently describe `namespace` as a **prefix filter**:

- `reasons/mcp_server.py:101-109` — `list_beliefs(..., namespace: str = "")` with “Filter by namespace prefix”.
- `reasons/mcp_server.py:269-281` — stale-belief filtering likewise accepts a namespace prefix.
- `reasons/api.py:3266` — API documentation describes `namespace` as “filter results to a namespace prefix”.

So an agent’s beliefs are logically scoped by prefix. For example, an agent named `agent1` works under `agent1:*`, while `agent2` works under `agent2:*`. This gives per-agent isolation at the ID/filtering layer.

## 2. `namespace:active` is the activation/trust sentinel

`ensure_namespace` is defined at:

- `reasons/api.py:216`
- with docstring at `reasons/api.py:218`: *“Ensure a namespace premise node exists (namespace:active).”*
- backend implementation at `reasons/pg.py:2171-2172`, with the same docstring.

That means `ensure_namespace("agent1")` ensures a premise node like `agent1:active` exists. Because it is a **premise**, it is a root belief: there is no justification required for it. In this model it acts as the namespace’s activation marker or gate: the namespace is not just a string label; it has an explicit active premise inside the network.

The write path auto-creates this sentinel:

- `reasons/pg.py:225-228` — under `if namespace:`, calls `self.ensure_namespace(namespace)`.
- `reasons/pg.py:2546` and `reasons/pg.py:2676` — call `self.ensure_namespace(agent_name)`, tying an agent name directly to a namespace.
- `reasons/api.py:305` — `add_node` documents `namespace` as “Optional namespace prefix (auto-creates ns:active premise)”.
- `reasons/api.py:338` — implementation branch under `if namespace:`.

So when a caller writes as `agent1`, the system first ensures `agent1:active` exists. That makes namespace activation part of the write lifecycle.

## 3. `ensure_namespace` is the namespace lifecycle/registration operation

The public API delegates to the PG backend:

- `reasons/api.py:227` — `_pg_dispatch(..., "ensure_namespace", ...)`.
- `reasons/pg.py:2171` — backend `ensure_namespace`.

The test observations also show the expected usage pattern:

- `tests/test_pg.py:1233` — `pg_api.ensure_namespace("agent1")`.
- `tests/test_pg.py:1244-1245` — `ensure_namespace("agent1")` called twice, consistent with idempotent “ensure” semantics.
- `tests/test_pg.py:1250-1251` — `ensure_namespace("alice")` and `ensure_namespace("bob")`.

Thus `ensure_namespace` is the operation that says: “make this agent/namespace active and usable.” It is the registration step for a per-agent trust boundary.

## 4. `list_namespaces` discovers active namespaces

`list_namespaces` is defined at `reasons/api.py:242` and dispatches to the PG backend at `reasons/api.py:252`. The backend implementation is at `reasons/pg.py:2202`.

It is exposed through the CLI:

- `reasons/cli.py:3380` — `result = api.list_namespaces(...)`.

The tests show the intended flow:

- `tests/test_pg.py:1250-1251` — ensure `alice` and `bob`.
- `tests/test_pg.py:1261`, `1268`, `1280` — call `list_namespaces()` afterward.

So `list_namespaces` is the discovery side of the model: after namespaces are ensured, callers can enumerate them. Given the `namespace:active` sentinel, the natural implementation is to find namespaces that have an active premise, e.g. nodes matching `*:active`. The observations do not include the exact SQL, so that last point is an inference from the docstrings and call pattern.

## 5. How the model fits together

The per-agent trust model is therefore:

1. **Prefix defines the agent’s data partition**  
   Agent `agent1` owns nodes under `agent1:*`.

2. **`agent1:active` defines namespace activation**  
   The namespace is explicitly initialized by creating a premise node at `agent1:active`.

3. **`ensure_namespace` is the write-side registration gate**  
   Before adding or operating under a namespace, the namespace is ensured/activated.

4. **`list_namespaces` is the discovery/registry read**  
   Callers can enumerate namespaces that have been activated.

5. **Namespace-aware reads filter by prefix**  
   `list_beliefs(namespace="agent1")`, stale-belief queries, and API listing functions restrict results to the `agent1:` prefix. An empty namespace means unfiltered across all namespaces.

In short: **prefixing gives isolation; `namespace:active` gives an explicit activation marker; `ensure_namespace` creates the marker; `list_namespaces` enumerates marked namespaces.** Together they implement a lightweight per-agent trust/registration model.

## Important caveat: access tags are a separate mechanism

The `tests/test_access_tags.py` file covers a different access-control model based on `access_tags` and `visible_to`:

- `test_list_nodes_filters_by_access`
- `test_show_node_raises_on_forbidden`
- `test_explain_inherits_restriction_from_antecedent`

Those tests do not demonstrate namespace integration. The observations do not show `namespace:*` and `visible_to` interacting. So namespace prefixing/active-gate trust should be treated as separate from the access-tag provenance-based visibility system unless additional code shows otherwise.

## What the observations do not show

The exact implementations are missing:

- the body of `_resolve_namespace` in `reasons/api.py:105`;
- the SQL/body of `reasons/pg.py:2171 ensure_namespace`;
- the SQL/body of `reasons/pg.py:2202 list_namespaces`;
- whether reads explicitly reject inactive namespaces or merely treat `namespace:active` as a registry marker.

So the high-level model is clear, but the precise enforcement semantics need source inspection.

## Topics to Explore

- [function] `reasons/pg.py:ensure_namespace` — Shows the exact SQL/DDL used to create or verify the `namespace:active` premise and whether it is idempotent.
- [function] `reasons/pg.py:list_namespaces` — Reveals how namespaces are enumerated, likely by querying active premise nodes.
- [function] `reasons/api.py:_resolve_namespace` — Confirms how local node IDs are combined with namespace prefixes and how prefixes are normalized.
- [file] `reasons/mcp_server.py` — Shows how namespace-prefix filtering is exposed to MCP callers for beliefs and stale-belief queries.
- [general] `namespace-access-integration` — Determines whether namespace trust composes with `access_tags`/`visible_to` or remains an orthogonal partition mechanism.

## Beliefs

- `ensure-namespace-creates-active-premise` — Both `api.ensure_namespace` and `pg.ensure_namespace` document that they ensure a namespace premise node exists as `namespace:active` (`reasons/api.py:216-218`, `reasons/pg.py:2171-2172`).
- `api-namespace-helpers-dispatch-to-pg` — `api.ensure_namespace` and `api.list_namespaces` delegate to the PostgreSQL backend via `_pg_dispatch` (`reasons/api.py:227`, `reasons/api.py:252`).
- `namespace-write-path-auto-creates-active-premise` — Namespace-aware write paths call `ensure_namespace` when a namespace is supplied (`reasons/pg.py:228`, `reasons/pg.py:2546`, `reasons/pg.py:2676`; docs at `reasons/api.py:305`).
- `namespace-filtering-is-prefix-based` — API and MCP documentation describe namespace filters as prefix filters (`reasons/api.py:3266`, `reasons/mcp_server.py:109`, `reasons/mcp_server.py:281`).
- `list-namespaces-is-exposed-via-cli` — The CLI calls `api.list_namespaces` through `reasons/cli.py:3380`.
