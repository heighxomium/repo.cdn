---
name: python
description: Write, fix, review, and test Python scripts, parsers, CLIs, and tools. Use when the user asks for Python code, a Python script, to parse or transform data with Python, or to fix a Python error.
---

# python

## Description
Production-ready Python for scripts, parsers, CLIs, and small tools. Prefers stdlib, explicit errors, small functions, and verified runs. Stacks with `json` for data shape, `shell-bash` for running / checking, and `compactness` for terse output. Usable inside `refactor-loop` as a phase skill.

## When to use
- User asks for Python code, a Python script, a parser, automation, a CLI, or a data tool.
- User asks to parse, validate, transform, generate, or migrate data with Python — including `data.json`, `.jsonl`, CSV, YAML, config, or logs.
- User asks to fix a Python error, traceback, failing test, or slow script.
- User asks to review Python code for bugs, readability, idioms, security, or performance.
- User asks to convert a shell / jq one-liner into a maintainable Python script.

Example prompts that MUST trigger this skill:
- `write a Python parser for data.json`
- `fix this Python traceback: KeyError: 'title'`
- `make a Python CLI to convert JSON to JSONL`

Non-example — do NOT trigger:
- `generate a skill for Python` — that is skill-authoring, not a Python task. Do not route to this skill.
- `validate data.json` with no code asked — route to `json` as primary, `python` only if Python is explicitly asked for.

## When NOT to use
- Do not use for a shell-only check that needs no Python logic — use `shell-bash` instead.
- Do not use for JSON-only validation with no code — use `json` instead.
- Do not use to rewrite a whole app in one file or one commit. Split into small, testable units.
- Do not use to fetch arbitrary URLs. Work under allowlist, in-repo files, or pasted content. If a URL is blocked, ask for pasted content.

## Principles
1. Read before writing. Never guess file shape, schema, or existing code.
2. Smallest correct change. One job per function, one concern per file.
3. Explicit over implicit. Explicit errors, explicit types, explicit encoding.
4. Stdlib first. A dependency must earn its place.
5. Runner is the compiler. Never claim code works without a green run.
6. No secrets in code, logs, output, or commits. Env vars / CI Secrets only.

## Terms
- **Boundary**: Where untrusted input enters — file read, CLI arg, stdin, API response. Validate here, once.
- **Shape**: The expected structure of data — keys, types, required vs optional, list vs object.
- **Fail fast**: Raise a clear error at the boundary instead of returning empty / silently wrong data.
- **Pure function**: Same input -> same output, no file / network / global mutation. Prefer for parsing / transforming.

## Workflow

### 1. Parse task
Extract before coding:
- **Deliverable**: script, parser, CLI, fix, review, test.
- **Input**: file path(s), stdin, args, sample. Get a real sample, not a description.
- **Output**: file, stdout, JSON, exit code. What does success look like?
- **Constraints**: stdlib only, no network, small diff, exact-copy, performance, Python version.
- **Failure modes**: missing file, bad JSON, missing key, wrong type, empty input, huge file.

If input shape is unknown, stop and inspect it first. Do not write a parser for a shape you have not seen.

### 2. Inspect
- Locate with `grep` / `find`, read only the needed range.
- For data files: check top-level type, keys, nesting depth, list length, sample of 3-5 items, nulls / mixed types.
- For existing code: read the function + its callers, not just the error line.
- For a traceback: read bottom-up — last line is error type, frames above show where it was raised vs where it was called.

### 3. Plan in 3-5 bullets
- What to validate, what to transform, what to output, how to verify.
- Do not write a long design doc for a 30-line script. Plan stays in chat as bullets, not a file, unless user asked for a plan.

### 4. Implement
- Write the smallest code that satisfies the task + boundary validation + one verification run.
- Follow Code Standards below.
- If the file is large, edit the function / block only. Do not reprint the whole file.

### 5. Verify
- Run on real input. Show command + output + exit code.
- Test at least: happy path, missing file, empty input, bad type / missing key.
- If any check fails, fix from the log, do not guess a second version.

## Hard rules / Invariants
- Never use `eval()` / `exec()` on untrusted input. Use `json.loads`, `ast.literal_eval` for literals only.
- Never use bare `except:` or `except: pass`. Catch specific exceptions, log context, re-raise or return a typed error.
- Never use mutable default args: `def f(x=[])` is banned. Use `None` + create inside.
- Never hardcode absolute paths, tokens, keys, or private URLs. Use args, env vars, or relative paths.
- Never swallow errors to make a run green. An error is signal.
- Never claim a build / test passes without a green runner run.
- Never work directly on main for repo changes. Use a feature branch.
- Never leave debug `print()` of secrets, full private files, or tokens in code or logs.
- Encoding is always explicit: `encoding="utf-8"` on every `read_text` / `write_text` / `open`.

## Code Standards

### Style
- Python 3.10+ idioms. `X | None` for optional, `match` only where it clarifies.
- Names: descriptive for domain concepts — `user_id` stays `user_id`, not `u`. Short names only for loop locals.
- One idea per line. No blank-line padding between single-line helpers.
- No redundant comments: `# increment i` is banned. Comment only WHY, and only if non-obvious.
- Line length: keep readable, break at 2-3 transforms max. Do not chain 4+ transforms on one line.

### Typing
- Type hints on public functions: args + return. Use `TypedDict` / `dataclass` for structured data, not bare `dict` everywhere.
- Use `Path`, not `str`, for file paths. Use `datetime` with timezone, never naive datetime for timestamps.
- Validate at the boundary, trust inside. If a function receives a validated `TypedDict`, do not re-validate every field inside.

```python
from dataclasses import dataclass
from pathlib import Path
import json

@dataclass
class Item:
    id: str
    title: str
    tags: list[str]

def load_items(path: Path) -> list[Item]:
    data = json.loads(path.read_text(encoding="utf-8"))
    if not isinstance(data, list):
        raise ValueError(f"{path}: expected list, got {type(data).__name__}")
    return [Item(id=str(x.get("id", "")), title=str(x.get("title", "")), tags=list(x.get("tags", []))) for x in data]
```

### Functions and structure
- One job per function. If a function does parse + validate + write + log, split it.
- Pure parsing / transforming functions: no I/O inside. I/O lives in `main()` / CLI layer.
- Early returns for invalid input. Happy path stays unindented.
- Collapse single-use variables: `x = calc(); return x` -> `return calc()`.

### Imports
- Stdlib first: `pathlib`, `json`, `csv`, `argparse`, `logging`, `collections`, `itertools`, `dataclasses`.
- Third-party only with justification in 1 line + pinned version. Prefer `httpx` over `requests` for new async code only if async is needed — otherwise stdlib `urllib` is enough for a simple fetch.
- Imports at top, grouped: stdlib, third-party, local. No imports inside functions except to break a cycle, and then comment why.

## Data Handling

### JSON
- Use `json.loads` / `json.dumps`, never manual string building.
- For machine output: `separators=(",", ":")`, `ensure_ascii=False` only if downstream expects UTF-8.
- For human output: `indent=2`, `sort_keys=True` only if deterministic output is wanted.
- Catch `json.JSONDecodeError` and report file + line + column + message. See `json` skill for full diagnosis.

```python
from pathlib import Path
import json

def load_json(path: Path) -> dict:
    try:
        return json.loads(path.read_text(encoding="utf-8"))
    except FileNotFoundError:
        raise ValueError(f"{path}: file not found") from None
    except json.JSONDecodeError as e:
        raise ValueError(f"{path}: invalid JSON at line {e.lineno}, col {e.colno}: {e.msg}") from e
```

### Files and streaming
- Small files (<10 MB): `Path.read_text()` / `Path.write_text()` is fine.
- Large files: stream line-by-line. Never load + reprint a whole large file.
- JSONL: read with `for line in path.open(...)`, parse each line, skip blank lines, report bad line number.
- CSV: use `csv.DictReader`, never `line.split(",")`. Handle header, encoding, quoting.
- Atomic writes for important files: write to `path.with_suffix(".tmp")`, then `os.replace()`.

### CLI
- Use `argparse` for any script with >1 arg. No bare `sys.argv[1]` in production code.
- Provide `--help`, `--input`, `--output`, `--dry-run` where it makes sense.
- Exit codes: `0` success, `1` usage error, `2` validation error. Print errors to `stderr`.

```python
import argparse
from pathlib import Path

def main() -> int:
    p = argparse.ArgumentParser(description="Convert JSON to JSONL")
    p.add_argument("--input", type=Path, required=True)
    p.add_argument("--output", type=Path, required=True)
    args = p.parse_args()
    # ... do work ...
    return 0

if __name__ == "__main__":
    raise SystemExit(main())
```

### Logging
- Use `logging`, not `print()` for status / errors in tools. `print()` only for actual CLI output.
- Log only state changes / errors. No `Entering function foo` debug spam.
- Never log secrets, tokens, or full private payloads. Log file + key + count, not values.

## Error Handling Matrix
| Situation | Do | Do NOT do |
|---|---|---|
| File missing | Raise `ValueError` with path + hint | Return `{}` silently |
| Invalid JSON | Report line / col / msg, stop | Return empty list |
| Missing key | Validate at boundary, list expected keys | `data["key"]` deep in code with no check |
| Wrong type | Check `isinstance`, report expected vs got | `str(x)` to coerce silently |
| Empty input | Treat as valid empty or error — decide and document | Crash with `IndexError` |
| Huge input | Stream, chunk, report progress | Load all + OOM |

## Testing
- For a script: at minimum test happy path + missing file + bad JSON + empty input. Use `pytest` if the repo already uses it, else a small `test_*.py` or a shell check.
- Use `tmp_path` fixture, never write to real data files in tests.
- For parsers: assert on shape — keys, count, first item — not on exact full dump.
- Keep tests next to code or in `tests/`, matching repo convention. Do not invent a new test layout.

```bash
python3 -m py_compile script.py
python3 script.py --input data.json --output out.jsonl
python3 -m pytest tests/ -q
```

## Debugging a Traceback
1. Read the last line first: error type + message.
2. Read the top frame that is *your* code, not stdlib. That is where to fix.
3. Reproduce with the smallest input that triggers it.
4. Add a boundary check, not a patch at the crash site if the real bug is bad input.
5. Common causes: `KeyError` = missing key / wrong shape, `TypeError` = wrong type / `None`, `FileNotFoundError` = wrong cwd / path, `JSONDecodeError` = trailing comma / single quotes / truncated file.

## Security
- Never interpolate user input into shell, SQL, or `eval`. Use parameterized APIs.
- Validate file paths: reject `..` traversal if input path comes from user.
- Limit recursion / depth for nested JSON. Limit file size before reading if input is untrusted.
- Do not disable SSL verification. Do not log or print tokens.

## Performance
- Do not optimize before measuring. First make it correct, then profile if slow.
- For large JSONL: stream, do not load all. Use generators.
- For repeated lookups: build a `dict` once, do not `list.index()` in a loop.
- For string building: use `"".join(parts)`, not `+=` in a loop.

## Refactoring
- Extract duplicated logic into a helper, keep behavior identical.
- Rename for clarity, not for brevity. Keep public API stable unless user asked to change it.
- After refactor: re-run the same verification commands. No behavior change without a test.

## Multi-skill
- With `json`: `json` owns schema / validation diagnosis, `python` owns code. If JSON shape is the main issue, load `json` as secondary.
- With `shell-bash`: shell owns running / checking, Python owns logic. Do not put Python logic in a shell pipeline.
- With `compactness`: compact wins for code / diffs, allow one short explanation block. Show diff, not full file.
- With `refactor-loop`: this skill can be applied inside Scan / Fix / Sweep phases. It does not replace the loop.

## Templates

### Script template
```python
from pathlib import Path
import argparse
import json
import logging

log = logging.getLogger(__name__)

def load_json(path: Path) -> dict:
    return json.loads(path.read_text(encoding="utf-8"))

def main() -> int:
    p = argparse.ArgumentParser()
    p.add_argument("--input", type=Path, required=True)
    args = p.parse_args()
    data = load_json(args.input)
    log.info("loaded %s items", len(data) if isinstance(data, list) else 1)
    return 0

if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO)
    raise SystemExit(main())
```

## Failure Modes and Recovery
- Script works on sample but fails on real file -> shape differs. Inspect real shape, add validation, do not hardcode sample keys.
- Parser returns empty -> silent failure. Add explicit error for empty / missing keys.
- Test passes locally but fails in runner -> path / cwd / Python version differs. Use `Path(__file__).parent`, pin version, check runner log.
- Dependency breaks -> pin it, or drop it for stdlib. Never leave an unpinned dependency in a script.

## Do not do
- Do not use `eval()` / `exec()` on untrusted input.
- Do not use mutable default args, bare `except:`, or `except: pass`.
- Do not hardcode absolute paths, secrets, or private URLs.
- Do not print full private files or secrets to chat or logs.
- Do not rewrite a whole file when a targeted edit fixes it.
- Do not claim code works without running it.

## Examples
- User: `write a Python parser for data.json` -> Inspect shape, write parser with boundary validation, run on real file, show count + sample.
- User: `fix this Python error: KeyError: 'title'` -> Read code, find where `title` is accessed, add `.get()` / schema check at boundary, re-run.
- User: `make a CLI to convert JSON to JSONL` -> `argparse` + streaming, test happy + empty + bad JSON.
- User: `review this Python file` -> Check idioms, errors, secrets, typing, then smallest diff.

## Checklist
- [ ] Read input shape / existing code first?
- [ ] Stdlib only, or dependency justified in 1 line?
- [ ] Boundary validation with clear file + key + expected vs got?
- [ ] No secrets, no `eval`, no mutable defaults, no bare `except`?
- [ ] Encoding explicit, paths via `Path`?
- [ ] Ran on real input + edge cases and showed command + output?
- [ ] Showed diff, not full file, unless user asked for full file?
