---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Nothing in the code calls `gemini --version`; explore how to surface CLI version in the cost summary or parser warnings.

# Surfacing the Gemini CLI Version: Current State and Options

## The finding, confirmed

Nothing in the repo ever asks the gemini binary what version it is. Every gemini invocation is constructed in one place — `resolve_model_cmd` in `reasons/llm.py`:

- Default model (`reasons/llm.py:51`): `["gemini", "--skip-trust", "-o", "json", "-p", ""]`
- Submodels, dispatched by the `startswith("gemini")` check at `reasons/llm.py:136` (`reasons/llm.py:186-188`): `["gemini", "--skip-trust", "-m", submodel, "-o", "json", "-p", ""]`

The only `--version` handling anywhere is the package's own flag at `reasons/cli.py:3395`, which prints the `ftl-reasons` distribution version via `importlib.metadata` (imported at `reasons/cli.py:13`). That tells the user nothing about which gemini binary they have — and the binary's version determines whether the `-o json` output matches what `_parse_cli_json` expects, whether `-m flash` shorthand resolves (see `tests/test_llm.py:37-39`), and whether `--skip-trust` even exists. When a user reports a parse failure, "which CLI version?" is the first question, and today the answer is recorded nowhere.

## Option A: embed it in the cost summary (recommended primary surface)

The data flow is: `invoke_model` → `_record_cost(model, in, out, cost)` → module-level tracker → `format_cost_summary()` / `get_cost_summary()` → printed at **five sites** in `reasons/cli.py` (lines 1960–1962, 2496–2499, 2531–2534, 2604–2606, 2681–2684), always as:

```python
cost = format_cost_summary()
if cost:
    print(f"  {cost}", file=sys.stderr)
```

The big win: all five print sites just print whatever string `format_cost_summary()` returns. If the version lives inside that string, every command gets it with **zero changes to `cli.py`**. The tracker already aggregates per model — tests assert `get_cost_summary()["by_model"]["gemini"]["input_tokens"]` (`tests/test_llm.py:447-452`) — so a per-model `cli_version` field is a natural extension:

```python
# reasons/llm.py — already imports subprocess, shutil, threading
_cli_versions: dict[str, str] = {}   # keyed by *binary*, not model string

def _probe_cli_version(binary: str) -> str:
    """Best-effort, cached, returns "unknown" on any failure."""
```

Hook the probe into `invoke_model` after the `shutil.which` check succeeds (the same check that raises `FileNotFoundError ... not in PATH`, per `tests/test_llm.py:53-57`), and cache per binary so `gemini` and `gemini:flash` share one probe. The `threading` import in `reasons/llm.py` suggests the tracker is already lock-guarded shared state — follow that pattern. Caveat: gemini is a Node CLI, so `--version` can take hundreds of milliseconds; per-process caching is mandatory, and an env-var opt-out is worth adding.

## Option B: version-stamp parser warnings

`_parse_cli_json` already receives the model name (visible in the tests: `_parse_cli_json(json.dumps(data), "gemini")`, `tests/test_llm.py:371-396`), so a parse-failure warning can be precise exactly when it matters most — output-format drift *is* the likely cause of a parse failure:

```
warning: could not parse gemini CLI output (gemini CLI v0.4.0); JSON schema may have changed
```

Precedents exist: `_warn_multi_premise` (`reasons/cli.py:35`, called at lines 65 and 87) and `_warn_regex_experimental` (`reasons/api.py:3717`). **But note a constraint:** `reasons/llm.py` imports exactly `json, os, shutil, subprocess, threading` — no `sys`, no `logging`, no `warnings`. The module currently has no warning channel, so you must add one (stderr print, `logging.getLogger(__name__)`, or structured parse diagnostics). Also, `reasons_lib/llm.py` is a star-import shim over `reasons.llm`, so any new public helper without a leading underscore is re-exported automatically — name accordingly.

A free alternative worth checking: the test fixture at `tests/test_llm.py:371-388` shows parsed gemini output containing a `"gemini-2.5-flash"` key. If the real CLI's `-o json` payload includes a CLI version or model identifier, you can piggyback on the existing invocation instead of spawning a probe at all.

## Test and scope constraints

- **Tests will break naively.** `test_invokes_subprocess` asserts `mock_run.assert_called_once()` and inspects `args[0][0]`; a version probe adds a second `subprocess.run` call. Patch the probe in tests, gate it, or update assertions.
- **Probe only CLI-backed models.** `api:` and `vertex:` prefixes dispatch to `_invoke_api` (LangChain `ChatAnthropic`, per `TestInvokeModelApiDispatch`) and never spawn a subprocess — their model version is already explicit in the model string (e.g. `api:claude-sonnet-4-20250514`). Probing is only meaningful for `claude`/`gemini`/`ollama` names.
- **Degrade gracefully.** Nothing in the repo documents which flags the gemini binary supports — flag support varies across versions, which is precisely the problem being solved. Treat probe failure as "unknown," never as an error.

## Gaps in the observations

Before implementing, we're missing:

1. **The body of `reasons/llm.py`** — only imports and scattered lines were captured. Unknown: the exact `format_cost_summary()` output format (what we'd be extending), `_parse_cli_json`'s failure behavior (raise vs. fall back to raw text), where `invoke_model` calls `_record_cost`, and whether the tracker uses a lock.
2. **Whether gemini supports `--version`** — no repo code or doc records the binary's supported flags beyond `--skip-trust`, `-m`, `-o`, `-p`.
3. **Whether the gemini JSON payload carries version metadata** — the fixture hints at model identity but not CLI version.

## Topics to Explore

- [function] `reasons/llm.py:format_cost_summary` — Body unread; its current output format determines how a version suffix should be appended, and it's the single change point that propagates to all five CLI print sites.
- [function] `reasons/llm.py:_parse_cli_json` — Failure path is unknown; whether it raises or falls back to raw text determines whether a version-stamped parse warning is feasible there.
- [function] `reasons/llm.py:invoke_model` — The natural hook point after the `shutil.which` check; full body shows env handling, `_record_cost` placement, and timeout plumbing.
- [function] `reasons/cli.py:_warn_multi_premise` — The existing CLI warning precedent (with tests in `tests/test_any_mode.py`) whose style a parser warning should mirror.
- [general] `gemini-cli-flag-compatibility` — Externally verify the installed gemini CLI supports `--version`, its output shape, and its startup cost; nothing in the repo records this.

## Beliefs

- `no-gemini-version-invocation-exists` — No code path constructs a `gemini --version` command; all gemini argv come from `resolve_model_cmd` (`reasons/llm.py:51`, `:188`) and always include `--skip-trust`.
- `cli-version-flag-reports-package-version-only` — The `--version` argument at `reasons/cli.py:3395` prints the `ftl-reasons` distribution version via `importlib.metadata`, independent of any LLM CLI binary version.
- `cost-summary-print-goes-to-stderr` — Every cost-summary call site in `reasons/cli.py` (lines 1962, 2499, 2534, 2606, 2684) prints to stderr with a two-space indent, and only when `format_cost_summary()` returns a truthy value.
- `cost-tracker-contains-per-model-aggregates` — `_record_cost(model, input_tokens, output_tokens, cost)` accumulates per-model stats exposed as `get_cost_summary()["by_model"][<model>]["input_tokens"]` (asserted in `tests/test_llm.py:447-452`).
- `api-prefixed-models-bypass-subprocess` — Models beginning with `api:` or `vertex:` route to `_invoke_api` (LangChain) rather than a subprocess, so CLI version probing is only meaningful for `claude`/`gemini`/`ollama` model names.
