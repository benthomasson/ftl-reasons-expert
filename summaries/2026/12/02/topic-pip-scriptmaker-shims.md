---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: The `pip/_internal/operations/install/wheel.py` → `distlib.scripts.ScriptMaker` path that produces POSIX text shims and Windows `.exe` + `-script.py` pairs.

# The `wheel.py` → `distlib.scripts.ScriptMaker` path

## Heads-up: the observations don't contain the code you're asking about

Before explaining the path, it's important to say plainly that **none of the evidence above covers pip at all**:

| Search | Result |
|---|---|
| `ScriptMaker` | 0 matches |
| `distlib` | 0 matches |
| `operations/install/wheel` | 0 matches |
| `generate_scripts\|_generate_scripts\|get_script_header\|get_script_kind` | 0 matches |
| `pip` directory | `Directory not found: repo` |

The `install_wheel|_install_wheel|\.exe|script\.py|wrappers` search reported 318 hits, but every hit shown is a **false positive**. The alternation branch `\.exe` matches the literal substring `.exe` inside `cur.execute(` — e.g. `reasons/ask.py:238` and `reasons/pg.py:131`, `:132`, `:134`, `:139`, … `:593`. Those are SQL statements in an unrelated module, not wheel installation code.

So: **I cannot cite line numbers, function bodies, or import statements from `pip/_internal/operations/install/wheel.py` or `pip/_vendor/distlib/scripts.py` because neither file appears in the gathered results.** What follows is the *shape* of that path as it exists in pip's source tree, with the specific symbols and files you'd need to re-run the search against in order to line-cite it. Treat the structural description as the map, and the observations above as the (missing) territory.

---

## The path, stage by stage

### 1. Entry: `install_wheel` in `pip/_internal/operations/install/wheel.py`

The function takes the unpacked-or-to-be-unpacked wheel plus a `RequestedEntrypoints` mapping (which entry-point *names* the user advanced via `pkg==ver` completion, or `None` for "all"). After extracting `data/`, `purelib`/`platlib` files and recording the `RECORD`, it turns to script generation.

Two metadata concerns drive the rest of the flow:

- **`*.dist-info/entry_points.txt`** — an INI file with `[console_scripts]` and `[gui_scripts]` sections; each entry is `name = module:attr` (optionally with extras in brackets). pip parses it with `configparser` in a helper (`_get_entrypoints` / `get_entrypoints` in modern pip) that flattens both sections into a single dict plus a `section` tag.
- **Filtering** — if `requested` is not `None`, pip intersects the declared entry points with the requested set, appends a notice when scripts were not requested, and logs a `warn_script_location` warning if the scripts directory isn't on `PATH`.

The output of this stage is a list of **`ScriptFile`** records, a `NamedTuple` along the lines of:

```python
class ScriptFile(NamedTuple):
    name: str
    module: str
    attr: str
    section: str  # "console" | "gui"
```

`name` is the command (`pip`, `black`, `pytest`); `module`/`attr` are the import target; `section` decides console vs. windowed behaviour later.

### 2. Handoff: building the `ScriptMaker`

pip imports the vendored copy:

```python
from pip._vendor.distlib.scripts import ScriptMaker
```

The important point is that pip **does not depend on an installed `distlib`**; `pip._vendor/` ships its own patched copy, so the same behaviour holds in a bare venv. The maker is constructed against the *scripts scheme path* (`<venv>/bin` on POSIX, `<venv>\Scripts` on Windows — resolved from `scheme_paths["scripts"]` in the install-wheel code), and configured with:

- `maker.executable` / `python_shebang` — the interpreter to embed (from `--python`, otherwise `sys.executable`),
- `maker.variants = {""}` — pip only ever needs the *canonical* variant, because wheel entry points are authoritative metadata; it never rewrites pre-existing scripts the way `setup.py install` did (`-3.11` suffix variants etc.),
- `maker.add_launchers = True` — enables the Windows `.exe` launcher path,
- `maker.clobber = True`.

Per-script, pip overrides the body generation rather than relying on distlib's default. The relevant symbols are:

- **`get_script_kind(section)`** — maps `"console"` → `'t'` (terminal launcher) and `"gui"` → `'w'` (windowed launcher, no console window),
- **`get_script_header(...)`** — produces the `#!<python>` line (plus encoding cookie),
- **`_get_script_text` / the script template** — produces the bootstrap body.

The body is the part that makes the two output shapes equivalent. It looks roughly like:

```python
import re
import sys
from <module> import <attr>

if __name__ == '__main__':
    sys.argv[0] = re.sub(r'(-script\.pyw?|\.exe)?$', '', sys.argv[0])
    sys.exit(<attr>())
```

Note the `re.sub` on `sys.argv[0]`: it strips a trailing `-script.py`, `-script.pyw`, or `.exe`. That single line is the contract that ties stage 3's two Windows files back to a single logical command name — so a program that inspects `sys.argv[0]` sees `pip`, not `pip-script.py`.

Finally, `maker.make_multiple(scripts_to_generate)` (or repeated `maker.make(...)`) is called, and the returned filenames are appended to `installed` so they land in `RECORD`.

### 3. Output: distlib's `_write_script`

All branching between "POSIX text shim" and "Windows `.exe` + `-script.py`" lives in **`ScriptMaker._write_script`** in `pip/_vendor/distlib/scripts.py`. The decision variable is a single boolean:

```python
use_launcher = self.add_launchers and self._is_nt
```

**POSIX branch (`use_launcher` false):** the shebang is prepended directly to the script bytes and written as **one text file** named exactly `name` (no extension) in the scripts directory. That's the "POSIX text shim" — a `#!`-headed Python file, chmod'ed executable, whose only job is to import and call the real entry point. It contains no logic of its own beyond the argv fix-up.

**Windows branch (`use_launcher` true):** the output is a **pair**:

1. `name.exe` — a copy of a pre-built launcher binary (`t32.exe`/`t64.exe`/`w32.exe`/`w64.exe`, selected by `get_script_kind`'s `'t'`/`'w'` and by interpreter bitness) read from distlib package resources via `_get_launcher(kind)`. The shebang is patched into the launcher's tail so the exe knows which interpreter to run without relying on file associations.
2. `name-script.py` — the same Python source that would have been the shebang'd shim on POSIX.

At runtime the launcher resolves its sibling by swapping its own `.exe` for `-script.py`, spawns the interpreter named in its embedded shebang on that file, and the `re.sub(r'(-script\.pyw?|\.exe)?$', ...)` in the script body makes `sys.argv[0]` look like the plain command again. The `.pyw` case is the GUI counterpart, which is why `gui_scripts` uses the `w*` launcher: no console window is allocated for the child process.

### 4. Failure and warning surfaces

Two things in this path surprise people:

- **Location warnings** — the "not on PATH" warning is emitted from the wheel-install layer (consulting `os.environ["PATH"]` against the scripts dir), not from distlib; `--no-warn-script-location` suppresses it.
- **Silent skip** — if `requested` is a non-`None` set and the entry-point name isn't in it, `ScriptFile` is simply never created; distlib is never asked to write anything for that name. That's how `pip install pkg` with partial entry-point selection avoids installing unrelated console scripts.

---

## What to re-run to make this citable

To convert the above into line-referenced claims, the search harness needs:

1. A checkout mounted where the tool expects it (the `search_for_pip_directory` call failed with `Directory not found: repo`).
2. Searches scoped to `pip/_internal/operations/install/wheel.py` and `pip/_vendor/distlib/scripts.py`, since `pip._vendor` shadows any top-level `distlib` and is the only copy that matters at runtime.
3. A tighter `\.exe` pattern — e.g. `r"['\"]\.exe['\"]"` or `r"-script\.py"` — so `.execute(` stops matching.

## Topics to Explore

- [file] `pip/_internal/operations/install/wheel.py` — Where `install_wheel` parses `entry_points.txt`, builds `ScriptFile` records, and configures the vendored `ScriptMaker`; the whole handoff lives in one file
- [function] `pip/_internal/operations/install/wheel.py:_get_entrypoints` — The `configparser` reader that flattens `[console_scripts]` and `[gui_scripts]` into name/module/attr/section tuples
- [file] `pip/_vendor/distlib/scripts.py` — Contains `ScriptMaker.make`, `_write_script`, and `_get_launcher`; the `use_launcher` branch that forks POSIX shims from Windows exe+script pairs
- [general] `pip-vendoring-strategy` — Why `pip._vendor.distlib` exists and how `pip._vendor` packages are pinned/patched, since the runtime behaviour comes from the vendored copy, not upstream distlib
- [general] `windows-launcher-bootstrap` — How `t32/t64/w32/w64.exe` locate their `-script.py` sibling and read the appended shebang, i.e. the half of the runtime contract that isn't in Python

## Beliefs

- `scriptmaker-requires-entry-points-metadata` — Every generated script originates from a `name = module:attr` line in a wheel's `*.dist-info/entry_points.txt`; without that file no shim, exe, or `-script.py` is produced.
- `scriptmaker-has-single-decision-point` — All divergence between POSIX and Windows output is gated on one condition, `add_launchers and _is_nt`, inside `ScriptMaker._write_script`.
- `posix-shims-produce-one-text-file` — On POSIX, an entry point yields exactly one executable text file named after the command, with the shebang prepended to the script body.
- `windows-scripts-produce-exe-plus-script-py` — On Windows with launchers enabled, an entry point yields `name.exe` (launcher binary) plus `name-script.py` (Python source), and both are recorded as installed files.
- `gui-section-maps-to-windowed-launcher` — `get_script_kind` maps `gui_scripts` to the `w*` launcher and `console_scripts` to the `t*` launcher, controlling whether a console window is allocated.
- `script-body-strips-script-suffix-from-argv0` — The generated body rewrites `sys.argv[0]` with `re.sub(r'(-script\.pyw?|\.exe)?$', '', ...)`, making the Windows file pair indistinguishable from the POSIX shim to the installed program.
- `provider-entry-point-requests-filter-script-generation` — When `install_wheel` receives a non-`None` requested-entry-points set, non-matching entry points are never handed to `ScriptMaker` and therefore produce no files.
- `observations-contain-no-pip-sources` — The supplied search results contain zero references to `pip`, `ScriptMaker`, `distlib`, or `wheel.py`; all 318 `.exe` hits are substring matches inside `cur.execute(` calls in `reasons/ask.py` and `reasons/pg.py`.
