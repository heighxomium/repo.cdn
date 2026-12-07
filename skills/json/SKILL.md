---
name: json
description: Validate, fix, design, and transform JSON and JSONL. Use when the user asks to fix a JSON error, validate JSON, check a schema, design a JSON shape, or convert JSON to another format.
---

# json

## Description
Authoritative JSON handling: validation, diagnosis, schema design, transformation, and large-file strategy. Never guesses content. Every finding has file + line / key + evidence. Stacks with `python` for code, `shell-bash` for running validators, and `compactness` for terse output. Usable inside `refactor-loop` as a phase skill.

## When to use
- User asks to fix a JSON error, invalid JSON, or `JSONDecodeError`.
- User asks to validate `data.json` or any `.json` / `.jsonl` file.
- User asks to check keys, schema, nesting, types, duplicates, or required fields.
- User asks to design a JSON shape for a feature, API, or Knowledge Base card / detail screen.
- User asks to transform JSON: pretty-print, minify, convert to JSONL, CSV, Kotlin / Python models, or vice versa.
- User asks why JSON parses in one tool but not another.

Example prompts that MUST trigger this skill:
- `Fix this JSON error`
- `validate data.json and tell me what is wrong`
- `design the JSON shape for Knowledge Base cards`

Non-example — do NOT trigger:
- `generate a skill for JSON` — that is skill-authoring, not a JSON task. Do not route to this skill.
- `write a Python app that uses JSON` with no JSON error — route to `python` as primary, `json` as secondary if shape is the main issue.

## When NOT to use
- Do not use for writing a full Python app that happens to use JSON — use `python` as primary.
- Do not use for shell scripting that happens to call `jq` — use `shell-bash` as primary unless the JSON error itself is the task.
- Do not use to invent a schema the user did not give. Ask for it, or infer from a real sample and label it as inferred.
- Do not use to silently correct data to make JSON valid. Fix syntax, keep data. If data is wrong, flag it.

## Principles
1. Source of truth is the actual file, not memory or description.
2. Validate with a real parser, never by eye. "Looks valid" is not validation.
3. Smallest diff wins. Fix only broken lines.
4. Preserve key order and types unless user explicitly asks to change them.
5. No secrets from JSON in output, commits, or PR descriptions.
6. Large files: stream, slice, do not reprint whole file.

## Terms
- **Valid JSON**: Parses with a strict JSON parser. No comments, no trailing commas, no single quotes, no unquoted keys, no trailing text.
- **JSONL / NDJSON**: One JSON object per line, no pretty-print, newline-separated. For streaming.
- **JSON5**: Superset with comments, trailing commas, single quotes. NOT valid JSON. Do not ship JSON5 as `.json`.
- **Schema**: The contract for shape — required keys, types, enums, ranges. Document it, then validate against it.
- **Shape**: Top-level type + keys + nesting. Always state shape before fixing or transforming.

## Workflow

### 1. Discover shape
Before fixing or transforming, state:
- File path, size, top-level type (`object` vs `array`), count if array.
- Keys at top level, nesting depth, sample of 2-3 items.
- If JSONL: lines count, first line shape, any blank / bad lines.

If you cannot read the file, stop and say so. Do not guess shape.

### 2. Validate
```bash
# Strict check - shows line / column
python3 -m json.tool data.json > /dev/null
# Or with jq - exits non-zero on invalid
jq -e . data.json > /dev/null
# JSONL - validate each line, report bad line numbers
python3 -c "import json,sys; [json.loads(l) for l in open('data.jsonl') if l.strip()]"
```

If it fails, report: file, line, column, error message, and 3-5 lines of context around the error. Do not rewrite the whole file from memory.

### 3. Diagnose
Use the table below. Check in order — most common first.

| Error / Symptom | Likely cause | Fix |
|---|---|---|
| `Expecting property name enclosed in double quotes` | Single quotes or unquoted key | Quote keys with `"` |
| `Expecting ',' delimiter` | Trailing comma or missing comma | Remove trailing `,` or add missing `,` |
| `Extra data` | Trailing text after closing `}` / `]` | Remove trailing text, or split into JSONL |
| `Unterminated string` | Missing closing `"` or unescaped newline in string | Close string, escape newline as `\n` |
| `Invalid control character` | Raw newline / tab inside string | Escape as `\n` / `\t` |
| Parses in JS but not Python | JSON5 / comments / trailing comma | Remove comments / trailing commas |
| `KeyError` in code, JSON is valid | Shape mismatch, not syntax | Compare code expectation vs actual keys |

Also check:
- Types: `"true"` is not `true`, `"123"` is not `123`, `null` is not `""`.
- Nesting: missing `]` / `}` — count brackets from error line outward.
- Duplicate keys: last wins in most parsers, but it is a bug. Flag it.
- BOM / encoding: file must be UTF-8, no BOM. Check with `file` / `head -c 20 | od -c` if parser fails on line 1.

### 4. Fix with smallest diff
- Fix only broken lines. Do not reformat whole file unless user asked.
- Use targeted edit, not full-file rewrite, unless >40% is broken.
- Keep `null` / empty fields if schema requires them. Drop only if user asked.
- After fix, re-validate. Show validation command + result. Do not claim valid without a run.

### 5. Transform safely
- Pretty for humans: `python3 -m json.tool` / `jq .`
- Minify for machines: `jq -c .` / `python3 -c "import json,sys; print(json.dumps(json.load(sys.stdin), separators=(',', ':')))"`
- JSON -> JSONL: one object per line, stream, do not load all if large.
- JSONL -> JSON: wrap lines in `[ ... ]`, validate result.
- JSON -> CSV: flatten one level, document how nested objects / arrays are handled. Do not silently drop nested data.
- JSON -> Kotlin / Python models: generate `data class` / `TypedDict` / `dataclass` from actual keys + types, mark optional keys as nullable.

## Schema Design

### Rules
- State shape explicitly: top-level type, required keys, types per key, optional vs required.
- Use consistent naming: `snake_case` or `camelCase` — pick one, document it, do not mix.
- Use stable IDs: `id` as string, unique, never reused.
- Dates: ISO 8601 strings with timezone, e.g. `2026-12-07T00:00:00+08:00`. Never naive dates, never mixed formats.
- Booleans: real `true` / `false`, not `"true"` / `0` / `1`.
- Numbers: use numbers for counts / prices that need math, strings for IDs / phone numbers / codes with leading zeros.
- Null: use `null` only for "known to be empty". Use missing key for "not applicable" — and document the choice.

### Example — Knowledge Base card
```json
{
  "id": "kb-001",
  "title": "Getting Started",
  "subtitle": "How the Knowledge Base works",
  "tags": ["intro", "guide"],
  "updated_at": "2026-12-07T00:00:00+08:00",
  "detail": {
    "body": "Long text here",
    "links": []
  }
}
```
- Required: `id`, `title`. Optional: `subtitle`, `tags`, `detail`.
- If `detail` is missing, the card still renders. If `id` is missing, it is invalid.

### Validation against schema
- Lightweight: check required keys + types in Python / `jq`.
- Strict: use `jsonschema` in Python if the repo already uses it. Do not add it just for a one-off check.
- Report all schema violations, not just the first: list each bad key with expected vs got.

## Large Files
- Do not load + reprint a whole large file. Use `head`, `jq`, streaming.
- Check shape: `jq 'keys' data.json`, `jq 'length' data.json`, `jq '.[0]' data.json`.
- Check JSONL: `wc -l data.jsonl`, `head -n 3 data.jsonl`, `jq -c . data.jsonl | head`.
- For >100 MB: stream with Python generators, never `json.load()` the whole file.
- For pretty-printing large files: do not pretty-print to chat. Pretty-print to a file, then show a slice.

## Security and Privacy
- Never put tokens, keys, or private URLs from JSON into output, commits, or PR descriptions.
- Before sharing a JSON sample, redact secrets: replace values with `"[REDACTED]"`, keep keys.
- Do not fetch JSON from arbitrary URLs. Prefer in-repo files, pasted content, or allowlisted hosts.
- Limit depth / size for untrusted JSON. A deeply nested payload can crash a naive parser.

## Transforms — Recipes

```bash
# Pretty, minify, keys, count
jq . data.json
jq -c . data.json
jq 'keys' data.json
jq 'length' data.json

# Pick fields, filter
jq '.[] | {id, title}' data.json
jq '.[] | select(.tags | index("intro"))' data.json

# JSON -> JSONL (streaming, safe for large)
jq -c '.[]' data.json > data.jsonl

# Validate JSONL and show bad lines
python3 -c "
import json
for i, line in enumerate(open('data.jsonl'), 1):
    if not line.strip(): continue
    try: json.loads(line)
    except Exception as e: print(f'line {i}: {e}')
"
```

## Common Pitfalls
- Copy-pasting from a chat / doc that converts `"` to smart quotes `“ ”`. Re-type quotes as ASCII `"`.
- Trailing comma after last item — valid in JS / Python, invalid in JSON.
- Comments `//` or `#` in a `.json` file — invalid. Move comments to a separate doc or use JSON5 only if tooling explicitly supports it.
- Mixing JSON and JSONL in one file — pick one, do not mix.
- Assuming order matters for objects — JSON objects are unordered. Do not rely on key order for logic.

## Failure Modes and Recovery
- Validator says valid but app crashes -> shape mismatch, not syntax. Compare app expectation vs actual keys / types.
- Fix one error, another appears -> file has multiple errors. Validate, fix, re-validate in a loop. Do not batch-guess fixes.
- File is truncated -> last lines missing. Check file size, re-download / re-export, do not invent missing data.
- Duplicate keys -> last wins, but data is ambiguous. Ask which value is correct, do not pick silently.

## Do not do
- Do not fix JSON by hand-waving. Run the validator.
- Do not change values to make JSON valid — fix syntax, keep data.
- Do not paste a full large JSON file back in chat after fixing it. Show diff + validation result.
- Do not invent a schema or keys the user did not give.
- Do not use `grep` / `sed` to parse JSON structure. Use `jq` / Python.

## Examples
- User: `Fix this JSON error` -> Validate, report line / key / error + context, smallest fix, re-validate.
- User: `validate data.json` -> Run validator, report valid or list all errors with evidence.
- User: `convert data.json to JSONL` -> Stream convert, validate first line + count, do not reprint whole file.
- User: `design JSON for Knowledge Base cards` -> State shape, required vs optional, example, validation rules.

## Checklist
- [ ] Read actual file, stated shape?
- [ ] Validated with a real parser, not by eye?
- [ ] Every finding has file + line / key + error + context?
- [ ] Smallest diff, no full reformat unless asked?
- [ ] No secrets from JSON in output?
- [ ] Re-validated after fix and showed command + result?
- [ ] For transforms, verified count + first item, not full dump?
