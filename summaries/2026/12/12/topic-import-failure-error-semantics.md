---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Determine whether production code catches `ImportError`, `ModuleNotFoundError`, or checks `find_spec`, since the finder's raise-vs-return behaviour must match.

## Findings

Based on the provided static observations:

- **No `find_spec` usage was found anywhere.**  
  `find_find_spec_usage.total_count` is `0`, and there are no matches for `importlib.abc`, `MetaPathFinder`, `PathEntryFinder`, or `PathFinder`. So production code does not directly check a finder’s return value.

- **No `ModuleNotFoundError` usage was found anywhere.**  
  `find_module_not_found_error_usage.total_count` is `0`. No production code or tests catch or raise `ModuleNotFoundError` by name.

- **Production code does catch `ImportError`.**  
  Examples:
  - `reasons/cluster.py:17` catches `ImportError`; `reasons/cluster.py:28` raises a custom `ImportError`.
  - `reasons/llm.py:23`, `:30`, `:37`, `:44` catch `ImportError`; `:208`, `:215`, `:252` raise custom `ImportError`s.
  - `reasons/mcp_client.py:17` catches; `:23` raises.
  - `reasons/mcp_server.py:17` catches; `:18` raises.
  - `reasons/cli.py:1891` catches `ImportError as e`.
  - `reasons/pg.py:18` catches; `:92` raises.

- **Tests also use `ImportError`, not `ModuleNotFoundError`.**  
  `tests/test_cluster.py:28` and `tests/test_llm.py:238,243` use `pytest.raises(ImportError, match=...)`. Other tests catch `ImportError` in test setup.

## What this means for finder raise-vs-return behaviour

Current production code is written against the broad `ImportError` contract, not the narrower `ModuleNotFoundError` contract. Since `ModuleNotFoundError` is a subclass of `ImportError` in Python 3.6+, an `except ImportError` block will catch either one.

Therefore:

- If the finder returns `None` for a missing module, the normal import machinery will eventually raise `ModuleNotFoundError`. That is caught by existing `except ImportError` handlers.
- If the finder explicitly raises `ModuleNotFoundError`, it is also caught.
- If the finder explicitly raises `ImportError`, it is also caught.
- No code calls `find_spec` directly, so there is no current dependency on “return `None` vs raise” at the call site.
- The only incompatible behaviour would be raising a non-`ImportError` exception for a missing optional dependency, because the existing handlers would not catch it.

In short: **the current code is compatible with either idiomatic `find_spec` returning `None` or a finder explicitly raising `ModuleNotFoundError`/`ImportError`**, as long as missing imports surface as an `ImportError` subclass. Returning `None` is the more conventional finder behaviour, but both paths match the observed production handlers and tests.

## Limitations

The observations are sufficient to rule out literal `find_spec` and `ModuleNotFoundError` usage, but they do not show the full import statements inside `reasons/llm.py`, `reasons/cluster.py`, etc. They also do not include the actual custom finder implementation, if one exists. Dynamic import patterns or aliased imports are not visible from these searches.

## Topics to Explore

- [file] `reasons/llm.py` — Inspect the exact optional-dependency import blocks and custom `ImportError` messages around lines 23–44 and 208–252.
- [file] `reasons/cluster.py` — Verify how the optional cluster dependency is guarded and re-raised, especially lines 17 and 28.
- [file] `tests/test_llm.py` — See the `pytest.raises(ImportError, ...)` expectations that constrain the final error type and message.
- [general] `custom-import-finder-contract` — Determine whether the codebase actually defines a custom `find_spec` finder and whether it returns `None` or raises on missing modules.
- [general] `dynamic-import-usage` — Check for `__import__`, `importlib.import_module`, or string-based import logic that static search patterns may miss.

## Beliefs

- `production-code-catches-importerror` — Production modules catch `ImportError` around optional dependency imports in `reasons/cluster.py`, `reasons/llm.py`, `reasons/mcp_client.py`, `reasons/mcp_server.py`, `reasons/cli.py`, and `reasons/pg.py`.
- `no-modulenotfounderror-references` — No observed code references `ModuleNotFoundError`.
- `no-find-spec-checks` — No observed code references `find_spec` or importlib finder machinery such as `MetaPathFinder` or `PathFinder`.
- `importerror-catches-cover-modulenotfounderror` — Existing `except ImportError` handlers will catch `ModuleNotFoundError` because it is an `ImportError` subclass.
- `non-importerror-finder-failures-bypass-handlers` — Current `except ImportError` handlers do not catch non-`ImportError` exceptions raised by a custom finder.
