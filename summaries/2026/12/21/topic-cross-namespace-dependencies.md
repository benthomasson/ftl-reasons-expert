---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Investigate how `_resolve_namespace`’s “skip prefix if `:` present” rule affects dependencies on another namespace’s active gate.

# How `_resolve_namespace`'s "skip prefix if `:` present" rule affects cross-namespace gate dependencies

## TL;DR

The rule is the *only* mechanism that lets a belief in one namespace depend on a gate in another. Any ID already containing a colon is treated as fully qualified and passes through `_resolve_namespace` untouched; any ID without a colon gets the active namespace prepended. Consequences: cross-namespace gating is strictly opt-in via explicit qualified IDs, those references are **idempotent** under re-resolution, and — because the network is one flat ID space — another namespace's *active* (IN) gate suppresses local beliefs exactly like a local one, with `Network._propagate` cascading the remote retraction to flip them back IN.

## The rule and its choke points

`_resolve_namespace` is defined at `reasons/api.py:105` (`def _resolve_namespace(node_id: str, namespace: str | None) -> str:`). **The observations did not capture its body** — the `colon_presence_checks` grep returned 0 matches, but its pattern `["']:\s*in` cannot match the idiomatic `":" in node_id` (the closing quote breaks it), so that's a false negative, not evidence. The analysis below rests on the rule as stated plus the call-site behavior.

It's called at two clusters, both resolving three things uniformly:

- `reasons/api.py:339` (node_id), `:367` (`j.antecedents`), `:368` (`j.outlist`) — a path that rewrites an existing node's justifications (likely an import/sync path; the enclosing function name wasn't captured).
- `reasons/api.py:453-455` (node_id, antecedents, outlist) — the belief-creation path, almost certainly backing `api.add_node(..., sl=..., unless=...)`, given `tests/test_report_gated.py`'s fixture calls `api.add_node("gated-conclusion", ..., sl="support-for-gated", unless="blocker-x", ...)`.

**Gates get no special treatment**: outlist entries flow through the identical resolution as antecedents.

## Effect 1: `:` is the opt-in for crossing namespaces

Suppose you're operating in namespace `agent-a` and add a belief with `unless="agent-b:known-bug"`:

- `agent-b:known-bug` contains a colon → returned verbatim (`api.py:455`) → the justification's outlist literally stores `agent-b:known-bug`.
- `unless="known-bug"` (unqualified) → becomes `agent-a:known-bug`, **never** agent-b's node.

So the dependency edge to another namespace's gate exists *iff* you write the qualified form. This is both a guard-rail (you cannot *accidentally* couple namespaces) and a foot-gun (forget the prefix and you've silently gated on a local node — or a dangling reference — instead). Note also there's no namespace *validation*: a typo like `agent-b-typo:known-bug` passes through verbatim too. Whether unknown outlist IDs are rejected downstream isn't visible in these observations.

## Effect 2: what "active gate" then means downstream

Per the semantics documented in `reasons/derive.py:34-35`: a gated conclusion is OUT while its outlist node is IN, and flips IN when that node goes OUT. `reasons/mcp_server.py:557-558` (`list_gated`) confirms the terminology: "Find OUT beliefs that are blocked by active outlist gates."

Because the outlist entry is stored as the flat qualified ID in storage.py's `justifications` table (`antecedents_json`/`outlist_json`), and all namespaces live in one SQLite DB keyed by full ID, the remote gate is just… a node:

- While `agent-b:known-bug` is IN (an *active* gate), `agent-a`'s gated belief is OUT — a remote namespace's active state suppresses a local belief.
- When agent B retracts it, `mark_out` → `_propagate` (`reasons/network.py:149`, `:177-178`; also `:485`, `:529`) walks dependents — including the cross-namespace edge — and the local belief flips IN via the restoration path (`network.py:182`, `:200-201`).
- The reverse holds too: asserting the remote gate IN *after* the belief exists drives recomputation (`network.py:599`: "Recompute target truth value and propagate") and pushes the local belief OUT.

Nothing downstream of resolution ever looks at namespaces again — the skip rule forms the edge, and the flat ID space makes it behave identically to a local one.

## Effect 3: idempotency under re-resolution

The `api.py:367-368` cluster re-resolves justifications that *already exist*. Because qualified IDs are skipped, a stored `agent-b:known-bug` outlist entry survives a second pass unchanged. If the rule always prefixed, re-syncing would corrupt cross-namespace references into `agent-a:agent-b:known-bug`. This idempotency is arguably the rule's main reason to exist beyond opt-in semantics.

## Effect 4: derive's cross-agent gates depend on this rule

`reasons/derive.py` explicitly encourages cross-agent derivations (`CROSS_AGENT_TASK`, ~line 108: "A cross-agent belief is IN only when ALL contributing agents agree") and GATE proposals (parsed at `derive.py:423`: `kind = "gate" if "GATE" in header_start else "derive"`). The beliefs shown to the LLM carry full qualified IDs (`_build_beliefs_section`: `` - `agent-name:belief-id`: text ``; `_build_derived_section` prints `- Unless: ...` verbatim), and the prompt demands antecedents be "existing belief IDs from the list below" — i.e., qualified. When those proposals are applied through the `api.py:453-455` path, the skip rule is what preserves the cross-agent gate references.

## Effect 5: the `<agent>:active` wrinkle

There's a second reading of "active gate": `_detect_agents` (`reasons/derive.py:~141-155`) reveals per-agent `<agent>:active` premise nodes, deliberately excluded from agent grouping, and `reasons/import_agent.py:402`'s comment ("remote flips it to IN. `_retracted` is set so both `_propagate()`…") suggests these are remotely-controlled activation switches. Since `agent-b:active` contains a colon, a local belief can name it in antecedents or outlist and the skip rule resolves it to agent B's switch, not a local node — so local beliefs can be tied to another namespace's activation state. The exact wiring isn't in the observations.

## What the observations don't establish

- The body of `_resolve_namespace` (`api.py:105+`): the exact condition, `namespace=None` handling, any special-casing of `:active` or leading-colon IDs.
- The names of the functions containing the `api.py:339` and `api.py:453` call sites.
- The outlist evaluation in `network.py`'s truth-value recompute (we see propagation call sites, not the gate check itself).
- Whether add/sync paths validate that resolved antecedent/outlist IDs exist.
- Cross-namespace gating appears untested in what we've seen: `tests/test_report_gated.py`'s `db` fixture uses only unqualified local IDs and never passes a `namespace` argument.

## Topics to Explore

- [function] `reasons/api.py:_resolve_namespace` — Read the implementation (api.py:105+) to confirm the exact branch logic, `namespace=None` behavior, and whether `:active` or leading-colon IDs are special-cased.
- [file] `reasons/network.py` — The outlist evaluation in the truth-value recompute and `_propagate`'s dependent discovery; this is where a remote gate's IN/OUT flip actually reaches a local gated belief.
- [file] `reasons/import_agent.py` — Lifecycle of `<agent>:active` nodes (see the comment at line 402 about remote flipping to IN) and how imported beliefs' justifications reference them.
- [general] `cross-namespace-gate-validation` — Whether the add/sync paths (api.py:453-455) reject antecedent/outlist IDs that don't resolve to existing nodes, and what a dangling qualified reference does to propagation.
- [function] `reasons/derive.py:parse_proposals` — How GATE proposals (derive.py:423) carry qualified IDs from the LLM into the API layer, completing the cross-agent gating pipeline.

## Beliefs

- `colon-in-id-prevents-namespace-prefixing` — A node ID containing `:` passes through `_resolve_namespace` (reasons/api.py:105) unchanged, so a qualified outlist entry like `agent-b:known-bug` is stored verbatim at api.py:368/455.
- `unqualified-ref-maps-to-active-namespace` — Antecedent and outlist IDs without `:` are prefixed with the active namespace, so an unqualified gate reference can never point into another namespace's node.
- `outlist-json-preserves-qualified-ids` — storage.py's `justifications` table persists resolved antecedent/outlist IDs in `antecedents_json`/`outlist_json`, so cross-namespace gate edges survive save/load as flat fully-qualified IDs in the single shared database.
- `remote-gate-in-causes-gated-belief-out` — Per the semantics in derive.py:34-35, a belief whose outlist names another namespace's IN gate is OUT and flips IN on that gate's retraction; propagation (network.py:177-178, 200-201) is namespace-blind because the graph is keyed by full ID.
- `skip-rule-enables-idempotent-rejustification` — The api.py:367-368 path re-resolves already-stored justifications; the skip rule keeps qualified IDs stable so re-import cannot stack prefixes like `agent-a:agent-b:gate`.
