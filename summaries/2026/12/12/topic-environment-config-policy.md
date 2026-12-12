---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Decide whether to introduce a small config helper that distinguishes absent, empty, and malformed env values.

## Decision

**Yes, introduce a small env-config helper — but keep it narrowly scoped.**

The evidence supports a helper that makes **absent vs. present-but-empty** explicit and preserves explicit empty values when a call site wants to. It **does not** support building a general “malformed env value” framework yet: the observed env vars are mostly strings such as tokens, URLs, IDs, org names, regions, and connection info, and there is no observed parsing/validation layer where “malformed” is generically meaningful.

A good target is something like:

```python
_UNSET = object()

def read_env(name: str, default=_UNSET):
    """Return a string, None if unset and no default, or default if unset."""
    if name not in os.environ:
        return None if default is _UNSET else default
    return os.environ[name]
```

Or a slightly richer `EnvValue` type with `present`, `empty`, and `value` fields. If malformed validation is needed later, pass a validator at the call site rather than trying to infer “malformed” generically.

## Why the current code justifies a helper

### 1. Empty and absent env values are already handled inconsistently

Some call sites let an empty env var override a default:

- `reasons/hf.py:45`:  
  `default_org = os.environ.get("REASONS_HF_ORG", DEFAULT_HF_ORG)`  
  If `REASONS_HF_ORG=""`, the result is `""`, not `DEFAULT_HF_ORG`.

- `reasons/llm.py:225`:  
  `location = os.environ.get("GOOGLE_CLOUD_REGION", "us-east5")`  
  If `GOOGLE_CLOUD_REGION=""`, the result is `""`, not `"us-east5"`.

Other call sites use truthiness and therefore collapse empty and absent:

- `reasons/mcp_server.py:32-33`:  
  `if os.environ.get("REASONS_DB"): return os.environ["REASONS_DB"]`  
  An empty `REASONS_DB` is treated as unset.

- `reasons/cli.py:156`, `178`, `200`, `231`, `286`, `323`, `1386`, and `1400`:  
  Repeated `getattr(args, "pg", None) or os.environ.get("REASONS_PG_CONNINFO")` logic treats empty `REASONS_PG_CONNINFO` as falsy/unset.

Still another call site deliberately preserves explicit empty:

- `reasons/embeddings.py:116`:  
  `api_key = api_key if api_key is not None else os.environ.get(ENV_API_KEY, "")`  
  Here an explicit empty string is distinct from `None`. Any helper must preserve that distinction rather than normalizing empty to absent.

That inconsistency is exactly the kind of thing a small helper can make explicit.

### 2. There is already a local precedent

`reasons/mind_service.py:9` defines `_resolve_config(...)`, which centralizes argument/env precedence for `MIND_SERVICE_URL`, `MIND_AGENT_ID`, and `MIND_API_KEY` at lines 15-17. That shows the codebase already recognizes config resolution as a helper-worthy concern, but it is local to one module.

### 3. Repetition exists

The `REASONS_PG_CONNINFO` fallback appears at eight CLI call sites: `reasons/cli.py:156`, `178`, `200`, `231`, `286`, `323`, `1386`, and `1400`. A helper would not necessarily remove all CLI-specific argument handling, but it can make the env half consistent.

### 4. Malformed values are not yet a first-class concern

The observations do not show integer, boolean, JSON, or URL parsing directly at env access. `reasons/llm.py:300` copies `os.environ.items()` for process sanitization, not config parsing. `reasons_lib/llm.py`, `reasons_lib/pg.py`, and `reasons_lib/network.py` are thin re-export modules. There is no observed generic validation helper.

So a general `ABSENT | EMPTY | MALFORMED` enum would likely be over-engineering unless each variable gets its own validation rule. The immediate problem is empty-vs-absent semantics.

## Recommended scope

Introduce something small, for example in a new `reasons/config.py`:

- `read_env(name, default=_UNSET)` for raw string reads.
- Optional `require_env(name)` for cases like `HF_TOKEN` where absence should fail early.
- Optional validator argument only where needed:
  - e.g. `read_env("REASONS_PG_CONNINFO", validate=validate_conninfo)`
  - e.g. `read_env("GOOGLE_CLOUD_REGION", default="us-east5")` with an explicit decision about `""`.

Do **not** automatically `.strip()` or coerce empty to absent unless each call site explicitly opts in. That would silently change behavior like `reasons/embeddings.py:116`.

## Migration suggestion

1. Audit each env var and decide:
   - absent means `None`, default, or error?
   - empty means default, explicit empty, or error?
   - malformed validation needed at read time or at use time?
2. Add tests for the helper itself.
3. Refactor the highest-value repeated/ambiguous sites first:
   - `reasons/cli.py` `REASONS_PG_CONNINFO`
   - `reasons/mcp_server.py:32-33` `REASONS_DB`
   - `reasons/hf.py:45` `REASONS_HF_ORG`
   - `reasons/llm.py:225` `GOOGLE_CLOUD_REGION`
4. Leave `reasons/llm.py:300` alone; it is not a config lookup pattern.
5. Preserve existing tested semantics from `tests/test_llm.py:228-231`, `tests/test_mcp_server.py:30`, `tests/test_pg_dispatch.py:65`, `tests/test_embeddings.py:184`, and `tests/test_mind_service.py:45` unless deliberately changed.

The observations are sufficient to justify the helper, but not sufficient to specify the desired empty-string behavior for every variable. Do the per-variable audit before broad refactoring.

## Topics to Explore

- [file] `reasons/mind_service.py` — Existing `_resolve_config` at line 9 is the closest local precedent for a reusable env-resolution helper.
- [file] `reasons/cli.py` — Contains eight repeated `REASONS_PG_CONNINFO` fallback sites and is the strongest refactor candidate.
- [file] `reasons/embeddings.py` — Line 116 intentionally uses `is not None` and differs from `or os.environ.get(...)` patterns.
- [general] `empty-vs-absent-env-semantics` — Audit each env var in `hf.py`, `llm.py`, `mcp_server.py`, `mind_service.py`, `cli.py`, and `embeddings.py` before normalizing behavior.
- [file] `tests/test_llm.py` — Lines 228-231 simulate absence by popping `GOOGLE_CLOUD_REGION`, which is useful for locking down absent-vs-empty semantics.

## Beliefs

- `empty-string-env-values-are-not-uniformly-treated-as-absent` — `reasons/hf.py:45` and `reasons/llm.py:225` return `""` for explicitly empty values, while `reasons/mcp_server.py:32` and `reasons/cli.py:156` treat empty as falsy/unset.
- `mind-service-contains-local-config-helper` — `reasons/mind_service.py:9` defines `_resolve_config`, which centralizes env and explicit-argument precedence for `MIND_SERVICE_*` values.
- `pg-conninfo-env-lookup-is-duplicated` — `REASONS_PG_CONNINFO` is read in `reasons/cli.py` at lines 156, 178, 200, 231, 286, 323, 1386, and 1400.
- `embeddings-api-key-distinguishes-explicit-empty-from-unset` — `reasons/embeddings.py:116` uses `api_key is not None`, so an explicit empty string suppresses env fallback.
- `no-generic-env-validation-helper-is-observed` — Existing helper search found only local/test helpers such as `reasons/mind_service.py:9`; no generic `get_env`/`require_env`/validator module is present.
