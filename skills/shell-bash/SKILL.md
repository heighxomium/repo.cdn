---
name: shell-bash
description: Write safe, portable, testable shell / bash commands and scripts. Use when the user asks for a terminal command, bash script, jq, file search, pipeline, or to fix a shell error.
---

# shell-bash

## Description
Safe shell for real work: one-liners, scripts, file search, pipelines, and checks. Prefers explicit, quoted, scoped commands. Never runs destructive commands without scope + confirmation. Stacks with `python` for logic, `json` for data, and `compactness` for terse output. Usable inside `refactor-loop` as a phase skill.

## When to use
- User asks for a shell / bash / terminal command, one-liner, or `.sh` script.
- User asks to search files, list files, check a file exists, or pipe tools together (`grep`, `find`, `jq`, `head`, `wc`).
- User asks to validate, transform, or inspect files from the terminal — e.g. `jq . data.json`, `python3 -m json.tool`.
- User asks to fix a shell error, quoting issue, exit code, or failing pipeline.
- User asks to automate a repeatable check: validate all JSON files, find TODOs, count lines.

Example prompts that MUST trigger this skill:
- `give me a bash command to find all TODOs`
- `how do I check if data.json is valid with jq?`
- `write a script to validate every .json file in this repo`

Non-example — do NOT trigger:
- `generate a skill for shell bash` — that is skill-authoring, not a shell task. Do not route to this skill.
- `write a Python app` with no shell asked — route to `python` as primary, shell only to run it.

## When NOT to use
- Do not use for writing a full Python program — use `python` instead, shell only to run it.
- Do not use for fixing JSON syntax itself — use `json` as primary, shell only to run the validator.
- Do not use to run destructive commands without confirmation. See Hard rules.
- Do not use to fetch arbitrary URLs. Prefer in-repo files, allowlisted hosts, or pasted content.

## Principles
1. Show the command before running a destructive one. Scope first, delete second.
2. Quote everything that can contain spaces or globs. Assume it will.
3. One tool, one job. No useless pipes.
4. Exit codes are signal. Check them, do not ignore them.
5. Portable over clever. If it only works on one OS / shell, say so.
6. Runner is the compiler. Never claim a command works without running it.

## Terms
- **Destructive**: Deletes, overwrites, moves, chmods, or changes state irreversibly. `rm`, `> file`, `mv`, `find -delete`, `chmod -R`.
- **Dry-run**: Show what would happen without changing anything. Always do this first for destructive work.
- **Quoting**: `"$var"` prevents word-splitting and glob expansion. `'$var'` prevents expansion entirely.
- **Exit code**: `0` success, non-zero failure. `$?` holds the last command's code. `set -e` exits on first failure.
- **Pipeline**: `a | b | c` — output of one becomes input of next. Failure in the middle is hidden unless `pipefail` is set.

## Workflow

### 1. Parse intent
- Deliverable: one-liner, script, or check?
- Target: one file, one folder, whole repo? State scope explicitly.
- Safe or destructive? If destructive, stop and confirm scope first.
- OS / shell: bash, sh, zsh? macOS vs Linux? If user did not say, write portable bash and note assumptions.

### 2. Write smallest safe command
- Use `test -f file && echo exists` over a 3-line `if`.
- Use `grep -rn "TODO" --include="*.kt" .` over unscoped `grep -r`.
- Use `find . -name "*.json" -type f` to scope file search.
- Use `jq` for JSON, never `grep` / `sed` to parse JSON structure.
- Use `python3 -m json.tool` if `jq` is not available — do not install a tool just for a one-off check unless user asked.

### 3. Dry-run for destructive work
```bash
# 1. Show what would be affected
find . -name "*.tmp" -type f
# 2. Only after confirmation, act
# find . -name "*.tmp" -type f -delete
```
Never combine show + delete in one command the user has not seen.

### 4. Verify
- Show command + output + exit code. For a script, run `bash -n script.sh` first, then run it.
- For a pipeline, show first 5-10 lines, not the whole dump.
- If it fails, read the error line, fix from the log, do not guess a second version.

## Hard rules / Invariants
- Quote variables: `"$file"`, not `$file`. Quote paths with spaces.
- No useless pipes: `jq . file.json`, not `cat file.json | jq .`.
- Never run `rm -rf`, `> file`, `chmod -R 777`, `find ... -delete`, or any destructive command without showing exact command + scope first, and waiting for confirmation if target is not clearly scoped.
- Never put tokens, keys, or private URLs in a command, script, or log. Use env vars.
- Never use `curl | bash` for untrusted URLs. Download, inspect, then run — or do not run at all.
- Never hide errors with `2>/dev/null` or `|| true` unless user asked to ignore them.
- Never use `sudo` without need. If `sudo` is needed, say why in 1 line.
- Scripts start with `#!/usr/bin/env bash` + `set -euo pipefail`. Explain if you omit it.

## Script Structure

```bash
#!/usr/bin/env bash
set -euo pipefail

# Usage: ./validate-json.sh [dir]
# Validates every .json file under dir (default: .)

dir="${1:-.}"
fail=0

while IFS= read -r -d '' f; do
  if ! jq -e . "$f" > /dev/null 2>&1; then
    echo "INVALID: $f"
    fail=1
  fi
done < <(find "$dir" -name "*.json" -type f -print0)

if [ "$fail" -eq 0 ]; then
  echo "All JSON files valid in $dir"
fi
exit "$fail"
```

Rules for scripts:
- `set -euo pipefail` at top. `set -u` catches unset vars, `pipefail` catches pipeline failures.
- Args via `"${1:-default}"`, not bare `$1`. Validate required args, show usage on error.
- Use `while IFS= read -r` for lines, `find -print0` + `read -d ''` for filenames with spaces.
- Cleanup temp files with `trap 'rm -f "$tmp"' EXIT`. Never leave temp files behind.
- Provide `--help` for any script with >1 arg. Keep help to 5 lines max.

## Quoting, Globbing, and Word Splitting — The Big Three Pitfalls

| Pitfall | Bad | Good |
|---|---|---|
| Word splitting | `rm $file` splits on spaces | `rm "$file"` |
| Glob expansion | `echo $pattern` expands `*` | `echo "$pattern"` |
| Unquoted `$@` | `$@` splits args | `"$@"` preserves args |

- Single quotes `'$var'` = literal, no expansion. Double quotes `"$var"` = expand but do not split.
- Use `--` to stop flag parsing: `rm -- "$file"`, `grep -- "$pattern"`.
- Use `printf '%s\n' "$var"` over `echo $var` for values that may start with `-`.

## Pipelines and Exit Codes
- `cmd1 | cmd2` — exit code is `cmd2`'s only, unless `pipefail` is set. Always set `pipefail` in scripts.
- Check failure explicitly: `if ! jq -e . "$f" > /dev/null; then echo "INVALID: $f"; fi`.
- Do not chain 4+ tools in one pipeline. Split at 2-3 if readability drops.
- For `grep` in a pipeline: `grep -q` for a check, `grep -rn` for results. Remember `grep` exits `1` when no match — that is not an error in a check.

```bash
# GOOD - explicit, checked
if jq -e . data.json > /dev/null 2>&1; then
  echo "valid"
else
  echo "invalid: data.json"
fi

# BAD - hidden failure, useless cat
cat data.json | jq . | head -20
```

## File Search — Recipes

```bash
# Find files
find . -name "*.json" -type f
find . -name "*.kt" -type f -not -path "*/build/*"

# Search content
grep -rn "TODO" --include="*.kt" .
grep -rn "Knowledge Base" --include="*.md" .

# Count, list, inspect
wc -l data.jsonl
head -n 20 data.json
tail -n 20 data.jsonl
ls -la

# Safe preview before destructive
find . -name "*.tmp" -type f | head -20
```

- Scope `find` / `grep` to the repo, exclude `build/`, `.git/`, `node_modules/` unless user asked for them.
- Use `--include` / `-name` to scope, never unscoped `grep -r .`.

## JSON from Shell
- Use `jq` for JSON. Never `grep` / `sed` / `awk` to parse JSON structure.
- If `jq` is missing, use `python3 -m json.tool` or `python3 -c "import json,sys; ..."`. Do not install `jq` just for a one-off unless user asked.
- Validate first, transform second. See `json` skill for full diagnosis.

```bash
jq . data.json | head -20
jq -e . data.json > /dev/null && echo valid
jq -c '.[]' data.json > data.jsonl
jq '.[] | {id, title}' data.json
```

## Permissions and Safety
- `chmod 777` is banned. Use `755` for executables, `644` for files, or the minimal permission that works.
- `rm` — prefer `rm -- "$file"` for one file, `find ... -delete` only after dry-run. Never `rm -rf /`, `rm -rf $VAR` with unquoted / unset var.
- `>` overwrites. Use `>>` to append, or write to `.tmp` + `mv` for atomic replace.
- `mv` / `cp` — use `-i` for interactive if target may exist and user did not say to overwrite.

## Portability
- Prefer POSIX / portable bash: `printf`, `test`, `find`, `grep`, `jq`, `python3`.
- Avoid GNU-only flags (`grep -P`, `sed -r` on macOS) unless user named the OS. Note the assumption in 1 line.
- macOS `sed -i` needs `''`: `sed -i '' 's/a/b/' file`. Linux `sed -i 's/a/b/' file`. Prefer Python for cross-platform edits if portability matters.
- Use `#!/usr/bin/env bash`, not `#!/bin/bash`, for portability.

## Testing Scripts
- Syntax check: `bash -n script.sh`
- Lint: `shellcheck script.sh` if available. Fix warnings, do not ignore them.
- Dry-run: run with a temp dir / sample file first, never on real data first.
- Test: happy path, missing file, file with spaces, empty input, no match.

```bash
bash -n validate-json.sh
shellcheck validate-json.sh
./validate-json.sh ./sample-dir
```

## Debugging Shell
1. Read the error line first: command + line number.
2. Run the failing command alone, with `set -x` to trace: `bash -x script.sh`.
3. Check quoting: `echo "file=[$file]"` to see splitting / spaces.
4. Check exit code: `echo $?` right after the failing command.
5. Common causes: unquoted var, missing `pipefail`, `grep` exit `1` = no match (not error), wrong cwd, `find` without `-type f` matching dirs.

## Performance
- Do not `cat` + pipe when tool takes a file arg.
- Use `grep -q` for existence, not `grep | wc -l`.
- For many files: `find ... -exec` or `xargs -0`, not a `for` loop over `ls`.
- For large files: `head` / `tail` / `jq -c` streaming, do not load whole file to chat.

## Multi-skill
- With `python`: shell runs, Python owns logic. Do not put Python logic in a shell pipeline.
- With `json`: `json` owns diagnosis, shell owns running the validator.
- With `compactness`: show command + 2-3 lines of output, not full dump.
- With `refactor-loop`: this skill can be applied inside Scan / Fix / Sweep phases.

## Do not do
- Do not use `cat file | tool` when `tool file` works.
- Do not use `chmod 777`, `sudo` without need, or `curl | bash` for untrusted URLs.
- Do not parse JSON / XML with `grep` / `sed` / `awk`.
- Do not hide errors with `2>/dev/null` or `|| true` unless user asked.
- Do not run destructive commands without showing scope + dry-run first.
- Do not use unquoted variables, unscoped `grep -r`, or `rm -rf $VAR`.

## Examples
- User: `bash command to validate data.json` -> `jq -e . data.json > /dev/null && echo valid` + run result.
- User: `find all .json files` -> `find . -name "*.json" -type f` + output list.
- User: `script to check all JSON files` -> Script with `set -euo pipefail`, `find -print0`, `jq -e`, `bash -n` + run.
- User: `fix this shell error: unary operator expected` -> Unquoted empty var, fix to `test -n "$var"` / `"$var" = ...`, re-run.

## Checklist
- [ ] Variables quoted, `"$@"` preserved?
- [ ] No useless `cat` / pipe?
- [ ] Destructive command scoped + dry-run + confirmed?
- [ ] No secrets in command or output?
- [ ] `set -euo pipefail` in scripts, `bash -n` passed?
- [ ] Ran it and showed command + output + exit code?
- [ ] Portable, or OS assumption stated in 1 line?
