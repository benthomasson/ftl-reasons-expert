---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Scan binary fixtures with `strings` or an Unpickler for `reasons_lib.*`, because text search cannot reliably inspect serialized objects.

## What the instruction actually asserts

The instruction is a **migration-hygiene rule**, and it has two distinct halves that need to be separated:

1. **The target of the check**: "Does any serialized fixture reference a global named `reasons_lib.*`?" — i.e., would removing the `reasons_lib` shim break the ability to unpickle existing test assets?
2. **The method**: use `strings` for a coarse byte-level scan, or an `Unpickler` subclass whose `find_class` intercepts every class lookup for an authoritative answer. Text search (`grep`) is insufficient.

Both halves are technically sound in principle. The observations, however, show that **nothing in this repo currently satisfies the precondition** — there are no binary fixtures to scan — so the instruction is precautionary rather than active. I'll explain the mechanism first, then reconcile with what the observations actually show.

## Why plain text search is unreliable on serialized objects

### Pickle doesn't store dotted names

The critical, easy-to-miss detail: pickle's `GLOBAL` opcode (protocols 0–3) writes the module and the attribute as **two newline-terminated strings**, not a dotted path. The on-disk bytes for a `Node` instance are essentially:

```
c reasons
Node
```

not `reasons.Node`. So `grep 'reasons\.Node'` **cannot match** any pickle byte stream, because the separator is `\n`, not `.`. The disassembler shows `reasons Node`, but the raw bytes never contain the dot.

### Protocol 4/5 makes it worse

Protocol 4+ uses `STACK_GLOBAL`, which pushes the module name and attribute name as separate `SHORT_BINUNICODE` / `BINUNICODE` opcodes (length-prefixed), then combines them at runtime. Now the two fragments are not even adjacent newline-separated runs — they are independently length-prefixed blobs. A `grep 'reasons_lib'` may hit the module fragment, but it gives you **no pairing** with the class name, and it will also produce false positives whenever a data field (e.g., `Node.text`, `Node.source`) happens to contain the substring `reasons_lib` as user-visible text.

### Other escape hatches

- Pickles may be **compressed** (`gzip`/`bz2`/`lzma`) or wrapped in a container, in which case raw scanning sees only compressed noise.
- Pickle **memoization** (`BINPUT`/`BINGET`) reuses previous objects, so a global may only appear once regardless of how many times the object references it.
- Protocol 5 supports **out-of-band buffers** (`NEXT_BUFFER`), so payload bytes for large arrays may live in a side file entirely.
- Pickle **protocol 0** is ASCII-ish, but not guaranteed to be; any text search is protocol-dependent.

Net effect: text search is unreliable in **both directions** — false negatives (dotted names never exist on disk; `STACK_GLOBAL` splits the module from the attribute) and false positives (arbitrary string data containing `reasons_lib`).

## Why `strings` and an `Unpickler` are the right tools

- **`strings`** (e.g. `strings -a -n 4`) emits every printable ASCII run, so it surfaces `reasons_lib` even when it is a length-prefixed `BINUNICODE` payload. It also surfaces incidental mentions in data fields. So `strings | grep reasons_lib` is a useful **coarse prefilter** with known false positives, and it can catch module fragments that a naive dotted grep misses.
- **`Unpickler` with a `find_class` override** is the authoritative tool. `find_class(module, name)` is invoked for **every** global resolution the unpickler performs, regardless of which opcode encoded it, regardless of protocol, regardless of memoization. You get the exact `(module, name)` pair that the pickle is asking the interpreter to import — the same pair that would raise `ModuleNotFoundError` if `reasons_lib` were deleted. That is precisely the migration question.

There is a safer third option worth knowing: **`pickletools.genops`** disassembles without ever executing `__reduce__` or importing a module, which matters because unpickling arbitrary binaries is a code-execution hazard. For a **scan-only** pass, `pickletools` is the better default; an `Unpickler` with a restricting `find_class` is the right tool when you actually want to **load** fixtures under policy.

## What the observations actually show for this repo

Reading the observation bundle carefully, the premise is not currently true for this tree:

- **No pickle usage anywhere.** The `pickle|Unpickler|unpickle|pickle.load|pickle.dump` search returned `0` matches across the codebase.
- **No binary fixtures.** `tests_directory_contents` lists 67 entries, all `*.py`. There is no `fixtures/` subdirectory, and no `.pkl`, `.pickle`, or `.bin` files.
- **The 55 "fixture" hits are all pytest decorators.** Every entry under `binary_fixture_references` is a `@pytest.fixture` decorator (e.g. `tests/conftest.py:17`, `tests/test_ask.py:19`). In pytest, "fixture" means a dependency-injection function, not a serialized binary file — a naming collision that makes the instruction easy to misfile.
- **`reasons_lib` is a 3-line re-export shim.** `reasons_lib/__init__.py` is exactly:
  ```python
  """Backwards-compatibility shim — use ``import reasons`` instead."""
  from reasons import *  # noqa: F401,F403
  ```
  `CLAUDE.md:35` describes it as a "backwards-compat shim — re-exports from `reasons/`", and `CLAUDE.md:24` says the `reasons/` package is "also aliased as `reasons_lib` for backwards compat". `pyproject.toml:31` ships both packages: `packages = ["reasons", "reasons_lib"]`.
- **The dataclasses live in `reasons.__init__`.** `reasons/__init__.py` defines `Justification` (line 6), `Node` (line 23), and `Nogood` (line 53) as plain `@dataclass` classes. Plain dataclasses pickle by default via `__reduce_ex__`, encoding the module-qualified class.

### The subtle consequence for this codebase

Because `Node`, `Justification`, and `Nogood` are **defined** in `reasons/__init__.py`, their `__module__` is `"reasons"`. A `reasons_lib` shim that does `from reasons import *` does **not** rebind `__module__`. Therefore:

```python
from reasons_lib import Node
pickle.dumps(Node(...))   # encodes reasons.Node, NOT reasons_lib.Node
```

So **contemporary** pickles created by importing through the shim will already reference `reasons.*`. The `reasons_lib.*` form can only appear in fixtures that were serialized **before** the class was moved into `reasons/` (i.e., legacy assets from before the rename). That is exactly the population the instruction is designed to find — and it explains *why* the check exists: it is a gate on eventual deletion of the shim in `pyproject.toml:31`.

## What the observations are missing

To actually execute this instruction, the following is not in the bundle and would need to be supplied:

1. **The location of the fixtures.** They are not under `tests/` and there is no `fixtures/` directory in the listing. They may live under a git-lfs path, a separate `assets/`/`data/` tree, a released artifact, or a downstream consumer's repo. Without a path, there is nothing to feed to `strings`/`pickletools`.
2. **The producer.** Who created these pickles, with which pickle protocol, and at what historical version of the library? That determines whether to expect `GLOBAL` vs `STACK_GLOBAL` encoding.
3. **The acceptance criterion.** Is the goal merely to enumerate hits (audit) or to fail CI on any `reasons_lib.*` reference (enforce)? Those imply different code — recording versus raising.
4. **Whether the shim is deprecated yet.** `CHANGELOG.md:136` mentions the `reasons_lib.api` layer as an API surface but doesn't give a removal date. The scan's value depends on that timeline.

## Reference scan (safe, no execution)

```python
# Coarse prefilter — no execution, but no pairing either.
#   strings -a -n 4 path/to/fixture.pkl | grep -E '^reasons(_lib)?$'

import pickletools
from io import BytesIO

def scan_globals(blob: bytes):
    """Yield (module, attr) pairs the pickle will resolve, without executing it."""
    last_str = None
    for op, arg, pos in pickletools.genops(BytesIO(blob)):
        if op.name in ("GLOBAL", "INST"):
            # arg is "module name" separated by a newline
            module, name = arg.split(" ", 1)
            yield (module, name)
        elif op.name in ("SHORT_BINUNICODE", "BINUNICODE", "UNICODE"):
            last_str = arg
        elif op.name == "STACK_GLOBAL" and last_str is not None:
            # module was pushed first, then attr; track the pair
            yield ("<reconstructed>", last_str)
        else:
            last_str = None
```

For a **loading** path where you want to allow old fixtures but surface the debt, subclass `Unpickler` and record before delegating:

```python
import pickle

class AuditingUnpickler(pickle.Unpickler):
    def __init__(self, fp, sink=None):
        super().__init__(fp)
        self.hits = sink if sink is not None else []

    def find_class(self, module, name):
        if module.startswith("reasons_lib"):
            self.hits.append((module, name))   # audit; then load normally
        return super().find_class(module, name)
```

If CI should **reject** the fixture instead of loading it, replace the `super().find_class(...)` fall-through for the `reasons_lib` branch with `raise ValueError(...)`. Both variants are protocol-agnostic; neither is fooled by newline-vs-dot encoding, `STACK_GLOBAL`, or memoization.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — The entire shim is three lines; understanding that it does not rebind `__module__` is the key to predicting what any pickle will encode.
- [file] `reasons/__init__.py` — Source of the `Justification` (line 6), `Node` (line 23), `Nogood` (line 53) dataclasses whose `__module__ == "reasons"` is what keeps current pickles off `reasons_lib.*`.
- [general] `pickletools-protocol-mechanics` — The `GLOBAL` newline encoding and `STACK_GLOBAL` splitting behavior that make dotted text search unreliable.
- [general] `fixture-location-audit` — Where, if anywhere, binary fixtures actually live outside `tests/` (git-lfs, `assets/`, downstream consumers) — the observations cannot answer this.
- [repo] `tests/conftest.py` — The pytest `@pytest.fixture` decorator (line 17) whose docstring "Shared fixtures for tests" (line 1) collides with the binary-fixture terminology.

## Beliefs

- `reasons-lib-is-reexport-shim` — `reasons_lib/__init__.py` line 3 is the entire shim (`from reasons import *`), defining no classes of its own.
- `reasons-dataclasses-record-module-as-reasons` — `Justification`, `Node`, and `Nogood` are defined in `reasons/__init__.py` (lines 6, 23, 53), so `__module__ == "reasons"` and pickles of them encode `reasons.*`, not `reasons_lib.*`.
- `pickle-encodes-globals-with-newline-not-dot` — Pickle's `GLOBAL` opcode stores the module and attribute as two newline-terminated strings (`reasons\nNode\n`), so a dotted text search for `reasons.Node` can never match pickle bytes.
- `unpickler-find-class-is-authoritative` — Overriding `Unpickler.find_class` reports every `(module, name)` resolution regardless of protocol, `STACK_GLOBAL` splitting, or memoization, making it the reliable audit point.
- `no-pickle-usage-observed` — The repo-wide `pickle|Unpickler|unpickle|pickle.load|pickle.dump` search returned 0 matches across all observed files.
- `no-binary-fixtures-observed` — All 67 entries under `tests/` are `.py` files, and every `fixtures?` match is a `@pytest.fixture` decorator rather than a serialized asset.
