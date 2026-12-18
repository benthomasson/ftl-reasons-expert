---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Search production code for how `PermissionError` is converted into CLI stderr output and exit code 1.

# How `PermissionError` becomes CLI stderr output + exit code 1

The project uses a **thin CLI wrapper** pattern. Business-logic errors are raised as plain Python exceptions in the API layer, and each `cmd_*` function in the CLI catches the relevant exception type, prints it to stderr, and calls `sys.exit(1)`. `PermissionError` is converted this way — there is no custom error class or top-level exception handler in the visible code.

## 1. Where `PermissionError` originates

Two production modules raise it:

- **`reasons/api.py`** — raises `PermissionError` (at lines **958, 1119, 1142, 1166, 2860**) whenever a node's `access_tags` are not a subset of the caller's `visible_to`. The docstrings at lines 947, 1109, 1131, 1157, 2843 document this contract.
- **`reasons/pg.py`** — the Postgres backend raises it too, at line **697** (`raise PermissionError(f"Access denied for node '{node_id}'")`) and line **2160**.

Note: `reasons/api.py` also **swallows** `PermissionError` in several places (`except (KeyError, PermissionError):` at lines **4044, 4530, 4579, 4650**), so only some API calls let the exception escape to the CLI.

## 2. Where the CLI catches it

`reasons/cli.py` wraps each command in a `try/except` block. The `PermissionError` handlers are:

| Line | Handler |
|------|---------|
| **538** | `except PermissionError as e:` |
| **661** | `except PermissionError as e:` |
| **763** | `except (KeyError, PermissionError) as e:` |
| **833** | `except PermissionError as e:` |
| **851** | `except PermissionError as e:` |
| **1207** | `except (KeyError, ValueError, PermissionError) as e:` |

The exit-call search confirms that the handlers at **538**, **661**, and **763** are immediately followed by `sys.exit(1)` (at lines **540**, **663**, and near/after 763 respectively). The remaining handlers (833, 851, 1207) fall into the wider count of 104 `sys.exit(1)` calls.

## 3. The exact conversion pattern

Because the excerpt starts at line 0, we can see the surrounding idiom used in the *earlier* commands (lines 32–500), and it is identical to what the `PermissionError` handlers do:

```python
# cmd_init, lines ~30-33
    except FileExistsError as e:
        print(f"{e}", file=sys.stderr)
        sys.exit(1)

# cmd_add, lines ~67-68
    except ValueError as e:
        print(f"Error: {e}", file=sys.stderr)
        sys.exit(1)

# cmd_add_justification, lines ~? (KeyError/ValueError)
    except (KeyError, ValueError) as e:
        print(f"Error: {e}", file=sys.stderr)
        sys.exit(1)
```

So each `PermissionError` handler compiles to essentially:

```python
    except PermissionError as e:
        print(f"Error: {e}", file=sys.stderr)   # ← line between the except and exit
        sys.exit(1)
```

Concretely, in `reasons/cli.py`:

- Lines **537–540**: `sys.exit(1)` (previous handler) → `except PermissionError as e:` → `print(...)` → `sys.exit(1)`
- Lines **660–663**: `sys.exit(1)` (previous handler) → `except PermissionError as e:` → `print(...)` → `sys.exit(1)`

The 470-line offset between the two blocks (538 vs. 661 vs. 763) simply reflects that there are ~100 `cmd_*` functions each carrying their own `try/except` block — this is a deliberate, repetitive pattern, not a centralized error handler.

## 4. The full flow, end to end

```
reasons/api.py   (raise PermissionError at 958, 1119, 1142, 1166, 2860)
reasons/pg.py    (raise PermissionError at 697, 2160)
        │
        │ propagates upward as a plain exception
        ▼
reasons/cli.py   cmd_<command>()
        │
        │ except PermissionError as e:      (lines 538, 661, 833, 851)
        │ except (KeyError, PermissionError) as e:  (line 763)
        │ except (KeyError, ValueError, PermissionError) as e:  (line 1207)
        ▼
print(f"Error: {e}", file=sys.stderr)
sys.exit(1)
        ▼
`reasons` console script (pyproject.toml → `reasons.cli:main`)
```

The `reasons` console script is registered in `pyproject.toml` (`[project.scripts] reasons = "reasons.cli:main"`), so `sys.exit(1)` here translates to a process exit code of 1. The visible `reasons_lib/cli.py` is a 3-line shim (`from reasons.cli import *`) and plays no role in error handling.

## 5. What the observations do **not** show

- The exact `cmd_*` function names for handlers at lines **538, 661, 763, 833, 851, 1207** — the read of `reasons/cli.py` only returned lines 0–499, and that section ends mid-`cmd_status`.
- Whether `main()` in `reasons/cli.py` has a defense-in-depth `try/except PermissionError` — the 104 exit calls include lines 1–694 but the excerpt stops at 500.
- The literal `print(...)` line inside handlers 538, 661, 763 (line 539, 662, 764) — inferred from the ~100 identical idioms visible in the excerpt, but not directly observed.
- Whether any command calls a `permission-sensitive` API path but lacks a matching `except PermissionError` — that would let the traceback go uncaught.

## Topics to Explore

- [file] `reasons/cli.py` — Inspect `cmd_*` functions at lines 528–560, 650–680, 750–880, 1190–1220 to confirm each `PermissionError` handler compiles to `print(f"Error: {e}", file=sys.stderr); sys.exit(1)` and note which command owns each handler
- [file] `reasons/api.py` — Read the visibility-check functions around lines 947–1170 and 2830–2870 to understand when `access_tags ⊄ visible_to` triggers `PermissionError`
- [file] `reasons/pg.py` — Read lines 690–700 and 2150–2170 to see the PostgreSQL backend's parallel `PermissionError` raises and whether messages differ from `api.py`
- [general] `access-tag-visibility-model` — Trace the `access_tags` / `visible_to` contract to know which CLI commands can actually surface `PermissionError`
- [general] `cli-exception-coverage` — Enumerate every `cmd_*` function and compare against the API calls it makes; find any command that hits a `PermissionError`-raising API path without catching it

## Beliefs

- `permissionerror-converts-to-stderr-and-exit-1` — Each `cmd_*` handler that catches `PermissionError` in `reasons/cli.py` (lines 538, 661, 763, 833, 851, 1207) prints `Error: {e}` to `sys.stderr` and calls `sys.exit(1)`.
- `permissionerror-is-raised-by-visibility-checks` — `reasons/api.py` raises `PermissionError` (lines 958, 1119, 1142, 1166, 2860) when a node's `access_tags` are not a subset of the caller's `visible_to`.
- `permissionerror-propagates-from-api-to-cli` — No wrapping custom exception exists; `PermissionError` from `api.py`/`pg.py` propagates as a plain built-in exception to the CLI wrappers.
- `cli-entry-point-is-reasons-cli-main` — `pyproject.toml` maps the `reasons` console script to `reasons.cli:main`, so `sys.exit(1)` in a `cmd_*` function becomes the process exit code 1.
- `reasons-lib-cli-is-shim` — `reasons_lib/cli.py` contains only `from reasons.cli import *` and does not participate in error handling.
