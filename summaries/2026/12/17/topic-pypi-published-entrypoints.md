---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Inspect `entry_points.txt` inside past `ftl-reasons` wheels to establish what executables were actually installed by users.

## What the observations establish

The current repository only proves what the **latest source configuration** would generate, not what past users actually installed.

In `pyproject.toml`, `[project.scripts]` is at line 26, with two console-script definitions:

- line 27: `reasons = "reasons.cli:main"`
- line 28: `reasons-mcp = "reasons.mcp_server:main"`

Because `pyproject.toml` declares `version = "0.59.0"` at line 6, this is the entry-point configuration for the current version. Setuptools would normally render that into the wheel as a `.dist-info/entry_points.txt` file containing a `[console_scripts]` section.

However, the observations do **not** contain any wheel or built metadata:

- `wheel_entry_point_references` has `total_count: 0`; there are no matches for `.whl`, `entry_points.txt`, `python -m build`, or wheel-related content.
- `possible_wheel_artifacts_at_root` contains source directories, docs, `pyproject.toml`, and `reasons.db`, but no `dist/`, `build/`, or `.whl` files.
- `.github/workflows` contains only `tests.yml`; there is no release/build workflow in the observations that would preserve wheel artifacts.
- `all_entry_point_definitions` finds only the current `pyproject.toml` declaration at line 26.

So from this snapshot alone, we **cannot** establish what executables were installed by users of past `ftl-reasons` wheels. We can only say what the current code intends to install.

## What the changelog suggests, but does not prove

`CHANGELOG.md` line 109 says:

> Renamed from `rms` to `reasons` (CLI, library, package) based on 5pp LLM accuracy improvement in ablation study

This is under version `0.3.0`, and line 110 says:

> Published to PyPI as `ftl-reasons`

That strongly suggests pre-`0.3.0` releases may have exposed an `rms` executable, while `0.3.0` onward likely exposed `reasons`. But this is a changelog inference, not wheel metadata. The only authoritative source for “what executables were actually installed” is the `entry_points.txt` inside each released wheel.

There is another gap: `CHANGELOG.md` tops out at `0.18.0`, while `pyproject.toml` is at `0.59.0`. The current `reasons-mcp` script is not mentioned in the provided changelog excerpt, so its introduction version is unknown without inspecting historical wheels.

## How to actually inspect past wheels

To establish the historical executables, fetch the released wheels from PyPI and inspect their `.dist-info/entry_points.txt` files. For example:

```bash
mkdir -p /tmp/ftl-reasons-wheels
python -m pip index versions ftl-reasons

# For each version you care about:
python -m pip download "ftl-reasons==0.3.0" \
  --no-deps \
  --only-binary=:all: \
  -d /tmp/ftl-reasons-wheels

unzip -p /tmp/ftl-reasons-wheels/ftl_reasons-0.3.0-*.whl '*/entry_points.txt'
```

If `entry_points.txt` is absent, the wheel installed no console scripts from that project. If present, the `[console_scripts]` keys are the actual installed executable names.

You should record, per version:

- wheel filename
- presence or absence of `*.dist-info/entry_points.txt`
- full `[console_scripts]` section
- whether `rms`, `reasons`, `reasons-mcp`, or any other command appears

The most important versions to inspect are around the documented rename:

- `0.1.0` and `0.2.0` — likely pre-rename behavior
- `0.3.0` — documented rename from `rms` to `reasons`
- versions after `0.18.0` — because the changelog excerpt does not cover up to `0.59.0`, and `reasons-mcp` may have been added during that undocumented window

## Bottom line

The current `pyproject.toml` says the latest build would install `reasons` and `reasons-mcp`, but the repository snapshot contains no past wheel artifacts and no `entry_points.txt` files. Therefore, the actual historical installed executables cannot be verified from the provided observations. You need the published wheels from PyPI or stored CI/release artifacts.

## Topics to Explore

- [file] `pyproject.toml` — Current `[project.scripts]` at line 26 defines `reasons` and `reasons-mcp`, but only for version `0.59.0`.
- [file] `CHANGELOG.md` — Line 109 records the `rms` to `reasons` rename in `0.3.0`; the file stops at `0.18.0` while the package is at `0.59.0`.
- [general] `ftl-reasons-pypi-release-history` — Download every released wheel and compare `*.dist-info/entry_points.txt` contents across versions.
- [file] `.github/workflows/tests.yml` — The only observed workflow; absence of a publish/build workflow explains why no wheel artifacts are present in the snapshot.
- [general] `setuptools-entry-points-generation` — Understand how `[project.scripts]` becomes `[console_scripts]` in wheel `entry_points.txt`.

## Beliefs

- `pyproject-defines-reasons-and-reasons-mcp-console-scripts` — `pyproject.toml` lines 26–28 declare `reasons` and `reasons-mcp` as console scripts.
- `repository-omits-wheel-entry-points` — The observed root and wheel-reference searches contain no `.whl` files or `entry_points.txt` files.
- `changelog-records-rms-to-reasons-rename-at-0-3-0` — `CHANGELOG.md` line 109 states that version `0.3.0` renamed the CLI from `rms` to `reasons`.
- `changelog-is-incomplete-for-current-version` — `CHANGELOG.md` top entry is `0.18.0`, while `pyproject.toml` declares version `0.59.0`.
- `only-observed-workflow-is-tests-yml` — `.github/workflows` contains only `tests.yml`, so no build/publish workflow is observed.
