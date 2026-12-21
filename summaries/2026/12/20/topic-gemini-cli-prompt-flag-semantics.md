---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Official Gemini CLI docs on `-p` / `--prompt`, `--skip-trust`, and non-interactive stdin behavior; verify against the version pinned in your environment.

# Gemini CLI flags in `reasons`: what the docs say vs. what this repo can actually verify

There are two questions tangled together here, and they have very different answers:

1. **What does the official Gemini CLI document** for `-p`/`--prompt`, trust bypass, and non-interactive stdin?
2. **Can we verify this repo's usage against a pinned version?** No — and that's the headline finding. Nothing in this project pins or installs the Gemini CLI. "The version pinned in your environment" doesn't exist.

## The contract this repo encodes

Everything the repo "knows" about the Gemini CLI lives in two argv literals:

- `reasons/llm.py:51` — `MODEL_COMMANDS["gemini"] = ["gemini", "--skip-trust", "-o", "json", "-p", ""]`
- `reasons/llm.py:186–188` — the `gemini:<submodel>` branch of `resolve_model_cmd` inserts `-m <submodel>`: `["gemini", "--skip-trust", "-m", submodel, "-o", "json", "-p", ""]`
- `reasons/llm.py:7` (module docstring): *"CLI-based models pipe prompts to stdin and read responses from stdout."*

So the invocation pattern is:

```
argv:  gemini --skip-trust [-m model] -o json -p ""
stdin: <the entire user prompt>
```

Note the deliberate shape: the prompt **never appears in argv**. The `-p` value is an empty string, and the real prompt is piped over stdin (the same `invoke_model` plumbing the claude tests assert: `subprocess.run(..., input=prompt, timeout=...)`, verified in `test_invokes_subprocess` and `test_missing_binary_raises` in `tests/test_llm.py`). This sidesteps argv-size limits and escaping issues for the large page-generation prompts — but it depends on undocumented edge-case behavior (below).

The tests pin these literals exactly (`tests/test_llm.py:30`, `:33–34`, `:38–39`), including the short-alias case `gemini:flash` → `-m flash`, where alias resolution is delegated entirely to the CLI.

## Flag-by-flag against the official docs

| Flag (as used) | Where | Official Gemini CLI docs | Risk |
|---|---|---|---|
| `-p ""` | `reasons/llm.py:51, :188` | `-p/--prompt <prompt...>` is documented: forces **non-interactive one-shot mode** (without it, the interactive REPL starts; `-e/--prompt-interactive` is the "REPL with seed prompt" sibling). Piping stdin alongside `-p` is a documented pattern. | The **empty-string value** is an undocumented edge: does `-p ""` still count as "prompt provided," or does the version fall back to a REPL on a non-TTY stdin (hang/timeout)? |
| `-o json` | `reasons/llm.py:51, :188` | `--output-format <text\|json>` is documented; JSON mode wraps the reply in an envelope with per-model token stats. | The envelope must match what `_parse_cli_json` expects — the fixtures at `tests/test_llm.py:371–396` show a `gemini-2.5-flash`-keyed stats block (fixture bodies truncated in the observations). Envelope drift breaks silently. |
| `--skip-trust` | `reasons/llm.py:51, :188` | **I cannot attest to this flag from the official docs.** The documented trust/approval surface I know is: the per-folder trust dialog + `security.folderTrust` settings (gates loading `.gemini/` config), and `-y/--yolo` / `--approval-mode <default\|auto_edit\|yolo>` (suppresses *tool-call approval* — a different gate). | If the installed version lacks it, commander exits non-zero ("unknown option"), which `invoke_model` converts to `RuntimeError("gemini failed")`. Every gemini call dies immediately. |
| `-m <submodel>` | `reasons/llm.py:188` | `-m/--model` is documented. | Short aliases like `flash` are resolved CLI-side, version-dependent. |

The intent of `--skip-trust` is clear — headless automation must never hit a TTY trust prompt — but its *existence* is precisely what the repo can't prove. Notably, non-interactive `-p` runs may bypass the trust dialog anyway in some versions, making the flag either belt-and-suspenders or fatal, depending on the release.

## Why "verify against the pinned version" fails

- `pyproject.toml` declares `dependencies = []`. The extras (`api`, `vertex`, `llm`, …) pin the **Python** LLM stack (langchain/langfuse/openai) used by the `api:`/`vertex:` code paths — nothing installs or versions `@google/gemini-cli` (nor `claude` or `ollama`; all three are PATH-ambient).
- The CI search for "gemini" returned **0 matches** — no workflow installs it.
- The docs search for "gemini" returned **0 matches** — the CLI contract exists only in the argv literals and test fixtures.

So the effective "pin" is: whatever `npm i -g @google/gemini-cli` left on the dev machine, whenever someone last ran it, resolved by `shutil.which`. Gemini CLI is pre-1.0 with a churning flag surface; this is an unguarded external contract. The repo also doesn't handle two other ambient prerequisites: auth (`GEMINI_API_KEY` / ADC / prior `gemini` login — the observations show env manipulation only for stripping `CLAUDECODE` on the claude path) and PATH resolution order.

## How to actually verify

On the machine where this code runs:

```bash
gemini --version                        # record it; there's no pin to compare against
gemini --help | grep -E -- 'prompt|trust|output-format|approval'

# Exact reproduction of reasons/llm.py:51's argv:
echo 'Reply with exactly: pong' | gemini --skip-trust -o json -p ""
echo "exit=$?"                           # 0 expected; else invoke_model raises RuntimeError
```

Check three things: (1) exit code 0 — flags recognized, auth OK; (2) the JSON envelope matches `_parse_cli_json`'s expectations; (3) the run didn't block on a TTY, i.e. `-p ""` really is non-interactive in this version. The durable fix: pin the CLI in CI (`npm i -g @google/gemini-cli@<version>`) and add a smoke test that runs the real binary, so flag drift breaks CI instead of production.

## What the observations are missing

- **No probe of the installed CLI** (`gemini --version` / `--help` output) — the single most important missing artifact for this question.
- `reasons/llm.py` lines 121–327 were not read; `invoke_model`, `_parse_cli_json`, and `resolve_model_cmd` bodies are reconstructed here from test assertions, not read directly.
- The gemini test fixtures are truncated (`tests/test_llm.py` read stopped at line 350), so the exact expected JSON envelope can't be quoted.
- The module docstring's first lines (the `"""` header) are missing from the read.

## Topics to Explore

- [repo] `google-gemini/gemini-cli` — Upstream source of truth: docs/cli.md and the commander option definitions define `-p/--prompt`, `-o/--output-format`, and trust behavior per release; diff against the argv literals at `reasons/llm.py:51` and `:188`.
- [function] `reasons/llm.py:invoke_model` — The subprocess plumbing (stdin input, timeout, env filtering, returncode → RuntimeError) where trust/flag failures actually surface; its body was not included in the observations (file read stopped at line 120 of 327).
- [function] `reasons/llm.py:_parse_cli_json` — Per-model JSON envelope handling; compare its gemini branch against live `gemini -o json` output to catch envelope drift the mocked tests can't.
- [file] `tests/test_llm.py` — Every gemini test asserts argv literals or hand-written fixtures with `subprocess.run` mocked; nothing validates against a real binary.
- [general] `gemini-cli-pinning-strategy` — Making the ambient `gemini` contract durable: an npm version pin in CI plus a headless smoke test of the exact argv this repo builds.

## Beliefs

- `gemini-cli-is-unpinned-external-dependency` — The gemini binary is never installed or version-pinned by this repo (pyproject.toml `dependencies = []`, zero CI references), so flag validity depends entirely on whatever `gemini` is first on PATH.
- `gemini-prompt-travels-via-stdin` — For gemini invocations the user prompt never appears in argv: argv carries `-p ""` (reasons/llm.py:51, :188) and the full prompt is written to the child's stdin, matching the module docstring at reasons/llm.py:7.
- `gemini-nonzero-exit-raises-runtime-error` — Any non-zero gemini exit — including commander's "unknown option" error if the installed version lacks `--skip-trust` — surfaces as a RuntimeError from invoke_model, with no fallback or retry path.
- `gemini-cost-recorded-as-zero` — Gemini calls record token counts but always a $0.00 cost (tests/test_llm.py:447), whereas the claude path parses `total_cost_usd` from its JSON envelope.
- `gemini-tests-are-self-referential` — tests/test_llm.py pins the exact argv literals from reasons/llm.py and mocks subprocess.run for every gemini case, so it verifies internal consistency, not conformance to any real Gemini CLI version.
