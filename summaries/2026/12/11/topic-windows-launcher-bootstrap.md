---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: How `t32/t64/w32/w64.exe` locate their `-script.py` sibling and read the appended shebang, i.e. the half of the runtime contract that isn't in Python

## What the observations establish

The observations do **not** contain the native launcher implementation needed to answer this question. Based on the provided searches:

- `find_launcher_name_references` found only one match: `reasons/embeddings.py:175`, whose text is `"""Pack a vector as little-endian float32."""`. That is a false positive: `float32` contains the substring `t32`; it is not launcher code.
- `find_script_sibling_convention` found **zero** matches for `-script.py` or `script.py`. There is no observed code implementing the sibling lookup convention.
- `find_shebang_parsing_references` found only 14 matches, all in `.git/hooks/*.sample` files at line 1, such as `.git/hooks/applypatch-msg.sample:1` containing `#!/usr/bin/sh`. These are Git hook templates, not native launcher shebang parsers.
- `find_executable_path_resolution_logic` found **zero** matches for `GetModuleFileName`, `/proc/self/exe`, `readlink`, `argv[0]`, `execv`, or `CreateProcess`. So the observations do not show how the executable locates itself.
- `read_build_configuration` shows `pyproject.toml` declares only Python console scripts:
  - `reasons = "reasons.cli:main"`
  - `reasons-mcp = "reasons.mcp_server:main"`
  
  There is no observed `t32`, `t64`, `w32`, or `w64` entry point.
- `read_runtime_contract_docs` found no matches for `runtime contract`, `appended`, `launcher`, or `sibling`.

## Conclusion

From these observations alone, it is **not possible** to explain how `t32/t64/w32/w64.exe` locate their `-script.py` sibling or read an appended shebang. The native launcher source, build/release scripts, binary artifacts, or documentation describing that runtime contract are missing from the observed evidence.

Specifically, the observations do not show:

- how the launcher resolves its own executable path,
- whether it derives the sibling name by replacing `.exe` with `-script.py`,
- where the appended shebang is stored inside the executable,
- what marker or delimiter is used to find the appended shebang,
- how the launcher parses the shebang command line,
- any platform-specific behavior for 32-bit/64-bit Windows vs Linux executables.

To answer the question, we would need the actual native launcher source or the build script that produces `t32/t64/w32/w64.exe`.

## Topics to Explore

- [general] `native-launcher-source` — Locate the C/C++/Rust/Go source or binary artifacts for `t32/t64/w32/w64.exe`; this is the missing implementation of executable-path resolution and shebang parsing.
- [general] `launcher-build-packaging` — Find the build or release step that appends the shebang/payload and produces the `t32/t64/w32/w64.exe` files.
- [general] `launcher-runtime-tests` — Search tests or fixtures asserting how the launcher finds `-script.py` and reads the appended shebang.
- [file] `pyproject.toml` — Confirms only the Python entry points `reasons` and `reasons-mcp` are declared; compare this with how native launchers are packaged.
- [file] `reasons/embeddings.py` — Line 175 is the only `t32|t64|w32|w64` search hit and is an unrelated `float32` docstring, useful for ruling out that false positive.

## Beliefs

- `t32-t64-w32-w64-search-has-single-false-positive` — The only observed code match for `t32|t64|w32|w64` is `reasons/embeddings.py:175`, a `float32` docstring, not launcher logic.
- `script-sibling-convention-is-absent-from-observations` — The provided searches contain zero matches for `-script.py` or `script.py`.
- `shebang-matches-are-git-hook-samples-only` — All observed shebang matches are in `.git/hooks/*.sample` files at line 1, with no launcher parsing code among them.
- `executable-path-resolution-logic-is-absent-from-observations` — No observed matches exist for `GetModuleFileName`, `/proc/self/exe`, `readlink`, `argv[0]`, `execv`, or `CreateProcess`.
- `pyproject-declares-only-reasons-console-scripts` — `pyproject.toml` defines only `reasons` and `reasons-mcp` under `[project.scripts]`, with no `t32/t64/w32/w64` entry points.
