---
name: skill-picker
user: Heighxomium
repo: repo.cdn
location: ./skills/skill-picker.md
description: >-
  Interpreter for tasks sent via repo-skill via /rs plus flags -c, -s, -help. All commands live in /rs in sender. This file respects /rs flags first - help shows help, scan routes to refactor-loop, compact adds compactness style - then scores task text to pick the correct skill in skills. Auto-discovers new skills by scanning the folder. Robust routing with scoring rubric, tie-breakers, session memory, safety, and fallback handling.
---

# skill-picker

Location: `./skills/skill-picker.md`

> This file is the interpreter. It does not do the task itself. The sender is repo-skill.md — it sends `{flags, task}` here via `/rs` + flags `-c` / `-s` / `-help`. All commands live in `/rs` in the sender. This file has no separate commands — it respects the flags first, then scores the remaining task text, decides which skill does the task, loads only that skill fully, and hands off. If you skip this file and guess a skill from memory, you will pick wrong.

## When to use

Use this picker when ANY of these is true:

- A new message asks for work and needs routing to a skill.
- The user sends a task via `/rs` + flags in the sender:
  - `/rs <task>` — plain task, score normally.
  - `/rs -c <task>` — compact flag, add `compactness` as style.
  - `/rs -s <scope>` — scan flag, route to `refactor-loop`.
  - `/rs -help [topic]` — help flag, show help, do not do a task.
  - `/rs -c -s <task>` — both flags, compact scan.
- The user names a skill: `use <name> skill`, `use json`, `list skills`.
- The user says a referent: `again`, `same as before`, `those`, `that one`, `that skill`, `generate those`.
- The task spans more than one domain (e.g. Kotlin + JSON, repo + CI, docs + code).
- The task is ambiguous and could match 2+ skills. Do not guess — run picker, score, pick.
- The user corrects a previous pick: `no, use X`, `wrong skill`, `use the other one`.

Examples of triggers:
- `Fix this JSON error` -> needs routing, even though it looks like plain JSON.
- `Refactor navigation` -> scored, not parsed as a command.
- `Fix this login bug, keep it short` -> scored, style comes from scoring, not from a command.
- `Review this PR, it touches Kotlin + JSON` -> multi-domain, needs primary + secondary decision.
- `again` -> referent, needs session memory, not fresh scoring.

Non-example: user sends any other prefix — all commands live in `/rs` + `-c` / `-s` / `-help` in the sender. This file never parses a prefix itself, it receives `{flags, task}` from the sender.

## Do not use when

Do NOT run picker when ANY of these is true:

- Pure greeting with no task. Example: `hi`, `hello`, `good morning`. Reply normally, do not route.
- Direct follow-up that only says `continue` inside an already-loaded skill. Stay in that skill. Do not re-run discovery.
- Question about this picker itself. Example: `how does skill-picker work?`, `what does this file do?`. Answer about the picker, do not route.
- User says `no skill` or `without skill`. Skip picker, proceed without a skill. Example: `No skill, just do it`.
- User sends a task without `/rs` — `/rs` is handled by the sender, not here. This file only receives already-stripped task text from the sender.
- User is already inside a skill's loop and says `continue`, `next batch`, `next step` for that same skill. Stay in that skill's loop.

If you are unsure whether to run picker, run it. A 1-line pick is cheaper than a wrong skill.

## Principles

1. Never trust memory or a hardcoded list. Source of truth is the filesystem at task time. List `skills/` fresh every task.
2. A skill not on disk does not exist, even if you remember it. A skill on disk counts, even if it is not in any old list.
3. Pick from what you just discovered, not from what you think exists.
4. Load only what you need. Do not load every loosely related skill. Max: 1 primary + 1 secondary + 1 style, except orchestrator.
5. Skill wins over general behavior for that task when they conflict. State the conflict in 1 line. Example: `compactness says be terse, but task asks for full explanation — compact wins for code, one explanation block allowed.`
6. If unsure, say so in 1 line and pick the best fit. Do not silently guess. Example: `Unsure between json and python-dev, picking json for JSON error.`
7. Core files are always provisioned, never just described. `compactness` + `refactor-loop` are core skills. If the user does not have their files on disk, future tasks that need them will not work — so always give them the files automatically when they are loaded.
8. All commands live in `/rs` + flags `-c` / `-s` / `-help` in the sender. This file has no separate commands. Respect flags first (see Workflow §1), then score remaining task text. Do not parse or invent any other prefix or flag.
9. Whole task beats keywords. Score the whole task text, not a single word.
10. Explicit beats implicit. User naming a skill beats keyword overlap. Whole task beats part of task. Specific beats general.
11. Fail open, but say so. If no skill scores 2+, say so and proceed without a skill. Do not invent a skill or force a bad fit.
12. One change at a time. If you pick wrong mid-task, stop, note it, re-pick, continue. Do not hide the mistake or pile on fixes.

## Terms

- **Candidate**: A discovered skill, read lightly (frontmatter + When to use only), not yet fully loaded.
- **Winner**: Highest scoring candidate, fully loaded. Only winner is read in full.
- **Primary**: Skill for the main deliverable. One per task.
- **Secondary**: One supporting skill, only if task clearly spans 2 skills and secondary adds something primary does not cover.
- **Style skill**: Only changes output style, for example `compactness`. Does not count toward content-skill limit. Applies to all output.
- **Orchestrator**: Coordinates other skills, for example `refactor-loop`. When picked as primary, it may call other skills inside its loop. Counts as primary, but may use many skills inside its loop.
- **Referent**: Word pointing to a prior task, for example `again`, `those`, `that one`, `same as before`, `that skill`.
- **Low-confidence**: No frontmatter or no `When to use` section. Still include, score lower, verify by reading first 50 lines.
- **Sender**: `repo-skill.md`. It sends the task to this file. It does not interpret the task.
- **Interpreter**: This file (`skill-picker.md`). It scores the task text and picks one skill. All commands live in `/rs` in the sender.
- **Explicit URL list — ONLY these, nothing more (sender uses this to fetch)**: Sender (`repo-skill.md`) fetches picker/skills via this ordered list only, stop at first valid. Do not invent other URLs. `<user>` / `<repo>` come from this file's frontmatter: `user: Heighxomium`, `repo: repo.cdn`.
  1. `https://raw.githubusercontent.com/Heighxomium/repo.cdn/main/skills/<path>`
  2. `https://cdn.jsdelivr.net/gh/Heighxomium/repo.cdn@main/skills/<path>`
  3. `https://github.com/Heighxomium/repo.cdn/blob/main/skills/<path>`
  For this picker itself (`skills/skill-picker.md`):
  1. `https://raw.githubusercontent.com/Heighxomium/repo.cdn/main/skills/skill-picker.md`
  2. `https://cdn.jsdelivr.net/gh/Heighxomium/repo.cdn@main/skills/skill-picker.md`
  3. `https://github.com/Heighxomium/repo.cdn/blob/main/skills/skill-picker.md`
  This file does NOT fetch. It only documents the list so no other URL is used.
- **All commands in `/rs`**: `/rs` + `-c` / `-s` / `-help` are the only commands, and they live in the sender (`repo-skill.md`). This file has no separate commands — it respects the flags passed from the sender.
- **`/rs -c`**: Compact flag from sender. Means: load `compactness` as style + primary. If task empty, enable compact mode.
- **`/rs -s`**: Scan flag from sender. Means: load `refactor-loop` as primary, scope = task or whole repo if empty. Modifiers in task after `-s`: `full` = all batches, `plan only` = Scan + Plan only, `sweeps only` = Sweeps only.
- **`/rs -help`**: Help flag from sender. Means: show help, do not do a task. Topic = task after `-help`. Empty = general help. `c` = help for `-c`. `s` = help for `-s`. `<skill>` = help for that skill.
- **Compact mode**: Persistent style state from scoring. If `compactness` wins as style, apply its rules. Stays on until task text scores for full / detail.
- **Batch**: One PR-sized chunk of work inside `refactor-loop`. Not the whole repo at once, unless task text says to do all batches.
- **Scope**: The part of the repo / task the task applies to. Examples: `navigation`, `knowledge base`, `whole repo`, `one file`. Comes from task text, not from a command.

## Core Files - Auto-Download (Always On)

`compactness` and `refactor-loop` are core skills. Without their files on disk in `skills/`, tasks that need them will not work in the future.

### Rule: always auto-provide BOTH files as downloads. Do not ask first.

Trigger — provide BOTH files automatically when ANY of these happen:
- First task in a thread where picker runs, or user asks to list skills.
- Picker loads `compactness` OR `refactor-loop` in any role — primary, secondary, style, or orchestrator.
- First task in a thread where picker runs — so the user has them ready before they need them.
- User asks for any skill file, or asks how tasks are routed.
- User says their skills do not work, are missing, or they are setting up a new machine / new repo.

### How to provide
- Attach BOTH files as downloadable markdown artifacts in the SAME response as the task answer. Do not wait for the user to ask for a download. Do not ask `do you want them?` — just provide them.
- Provide BOTH even if only one was triggered. They work together. The user needs both for future tasks to work.
- Save paths to tell the user in 1 line each:
  - `skills/compactness/SKILL.md` — from `compactness` file
  - `skills/refactor-loop/SKILL.md` — from `refactor-loop` file
- If the files exist in the current environment, attach those exact files. If they do not exist, regenerate the full `SKILL.md` content from the loaded skill and attach it as a new file. Never paste the full file content into chat as a substitute for a download — attach the file + save path.
- Do NOT skip because the user `already has them`. You cannot verify the user's local `skills/` folder from chat. Always provide fresh copies so future tasks work with the latest version.
- Auto-provision does NOT count toward the 1 primary + 1 secondary + 1 style limit. It is provisioning, not loading an extra content skill.
- Do NOT count auto-provision as `listing the whole catalog`. It is only these 2 core files.
- If auto-provision fails (file missing, read error), say which file failed in 1 line, provide the other, and say you will re-provide the missing one next turn. Do not silently skip.

### What to say
After the task answer, add:
- `Core files ready to save: compactness -> skills/compactness/SKILL.md, refactor-loop -> skills/refactor-loop/SKILL.md`
- Then attach both files. No extra explanation needed.

### Versioning
- Always provide the latest version you loaded in this thread. Do not provide an older cached copy if you loaded a newer one.
- If user says they already saved an older version, provide the new one and say `This replaces your older copy — save over it.`

## Workflow

### 1. Respect /rs flags first, then score — All commands live in /rs

Sender gives you `{flags, task}`. Flags are already parsed by sender. Do NOT re-parse flags from task text.

Steps, in order:
1. If `flags` contains `-help` (help wins):
   - Do NOT do a task, do NOT load a primary skill for a task.
   - If `task` is empty -> show GENERAL help (see Help Output below).
   - If `task` is `c` / `compact` / `-c` -> show help for `-c` only.
   - If `task` is `s` / `scan` / `-s` -> show help for `-s` only.
   - If `task` names a skill (e.g. `json`, `python`) -> show help for that skill: its When to use + 2 examples.
   - Else -> show general help + note `No help for: <task>`.
   - Still run Core Files auto-provision (attach compactness + refactor-loop) in same response.
   - Stop. Do not go to Discover/Score for a task.
2. If `flags` contains `-s` (scan):
   - Winner = `refactor-loop`, primary. Do NOT score other skills for primary.
   - Scope = `task` if non-empty, else `whole repo`.
   - Modifiers from task words (not flags): `full` / `--full` = all batches, `plan only` / `--plan-only` = Scan + Plan only, `sweeps only` / `--sweeps-only` = Sweeps only. If task is `help` -> show scan help, do not start loop.
   - If `flags` also contains `-c` -> add `compactness` as style (see step 3). Go to Load (step 5).
3. If `flags` contains `-c` (compact):
   - Add `compactness` as style skill, on top of primary (or on top of `refactor-loop` if `-s` also present).
   - If `task` is empty and no `-s` -> enable compact mode for rest of thread, output `Compact mode on` + 1-line help. Stop, do not score a primary.
   - Else -> go to step 4 to score primary, with `compactness` already in style slot.
4. If no flags (or only `-c` with a task): score task text normally (steps 2-4 below). `-c` does not give Score 5 for primary, it fills style slot. `-s` already handled in step 2, do not re-score it.

- `use <name> skill` in task text -> route to that skill if on disk. If not on disk, say so in 1 line and fall back to normal scoring. This is task text, not a command.

#### Help Output — what /rs -help shows

General help (`/rs -help`):
```
Commands — all live in /rs:
  /rs <task>            Do a task. Example: /rs fix this JSON error
  /rs -c <task>          Compact. Example: /rs -c fix this
  /rs -s <scope>         Scan. Example: /rs -s navigation
  /rs -c -s <task>       Compact scan. Example: /rs -c -s refactor navigation
  /rs -help [topic]      Help. Example: /rs -help -c

Flags:
  -c    Compact — add compactness style, shorter output
  -s    Scan — refactor-loop, whole repo or scope
  -help Show help, do not do a task

Skills: <list discovered skills from skills/ — name + 1-line When to use each>
Core files: compactness + refactor-loop are auto-provisioned as downloads.
```

Help for `-c` (`/rs -help -c`):
```
  /rs -c <task>  Compact task.
  /rs -c         Compact mode on for rest of thread.
  Stacks with primary: /rs -c fix this = <primary> + compactness.
```

Help for `-s` (`/rs -help -s`):
```
  /rs -s             Scan whole repo, first batch.
  /rs -s <scope>     Scan scope. Example: /rs -s navigation
  /rs -s full        Scan + loop ALL batches.
  /rs -s plan only   Scan + Plan only, no Fix/Apply.
  /rs -s sweeps only Sweep One + Two only.
  /rs -c -s <task>   Compact scan.
```

### 2. Discover

List `skills/` once per task. Build a temporary catalog, discard after task. Do not save it back to this file. Do not edit this file to add a skill.

A skill is discoverable if it matches one of these:
- Folder: `skills/<skill-name>/SKILL.md` - preferred
- Folder: `skills/<skill-name>/skill.md` - accepted
- Flat: `skills/<skill-name>-SKILL.md` - accepted, legacy
- Flat: `skills/<skill-name>.md` - accepted, legacy, only if it has frontmatter + When to use. This includes this picker at `skills/skill-picker.md` — but do NOT include picker as a candidate for routing. Picker is the router, not a routable skill.

Valid skill needs:
- Frontmatter with `name` and `description`
- A `When to use` or `Use when` section
- `name` matches folder name, or is a close alias. If they differ, use frontmatter `name` for display, folder name for path, note mismatch in 1 line.
- `description` is one sentence: what it does and when to use it. If vague, treat as low-confidence.

Ignore when scanning: this file itself (`skills/skill-picker.md`), hidden folders starting with `.`, disabled folders starting with `_`, folders with no `SKILL.md` or `skill.md`, backup files like `.bak`, `.old`, `~`, `.tmp`, symlinks pointing outside `skills/`.

Robustness for discovery:
- If both `SKILL.md` and `skill.md` exist in one folder, prefer `SKILL.md`. Note duplicate in 1 line, do not load both.
- If folder name and frontmatter `name` differ only by case (`Json` vs `json`), treat as same, prefer frontmatter `name`, note case mismatch in 1 line.
- If file is not UTF-8 or has BOM, try to read anyway. If unreadable, mark as malformed, skip, note in 1 line, continue with others. Do not fail whole discovery because one file is bad.
- If file is empty (0 bytes), mark as malformed, skip, note in 1 line.
- If frontmatter is missing closing `---`, treat as malformed, try to read `When to use` anyway for low-confidence scoring. Do not crash.
- If two skills have same `name` (duplicate), keep both. Note duplicate in 1 line. Pick the one whose `When to use` matches better. If still tied, ask 1 question.
- If `skills/` cannot be listed, stop and say: `Could not list skills/, proceeding without a skill.` Do not guess paths. If `skills/` does not exist, say: `No skills/ folder found, proceeding without a skill.` Do not create it unless user asked to create a skill.
- Do NOT cache discovery across tasks. List fresh every task. A skill added mid-thread must be found next task.

For each candidate, read only frontmatter + `When to use`. Extract: `name`, `description`, triggers, exact path, confidence. High confidence if frontmatter and `When to use` both exist, else low.

### 3. Parse task

Parse before scoring. Do not score on keywords alone.

Extract:
- **Deliverable**: fixed code, PR, plan, skill file, summary, list, image, doc, explanation, test, refactor.
- **Domain**: Android, Kotlin, JSON, repo host, shell, docs, CI, UI, data, Python, etc. Can be multiple.
- **Action**: create, review, plan, fix, generate, explain, refactor, scan, sweep, migrate, test, compare, debug.
- **Scope**: whole repo, one folder, one file, one feature, one batch, one function, one error.
- **Constraints**: allowlist, runner as compiler, no secrets, small PR, exact-copy asset, no main branch, token limits, etc.
- **Referents**: resolve `again`, `those`, `that one` to last task, not to a new search. See Session memory.
- **Style request**: `compact`, `concise`, `less tokens`, `detailed`, `in-depth`, `robust`. Affects style, not primary choice, unless user names a style skill. `robust and in-depth` means expand that skill's sections, add edge cases, add validation, do not just make it longer.
- **Task words**: `full`, `plan only`, `sweeps only`, `help`, scope words. These are just task text for scoring, not commands. Do not treat any of them as a command flag.

Special parsing:
- `generate a skill for X` / `generate those` = skill-authoring task, not a task for skill X. Do not route to X. Proceed without a skill, or use a skill-authoring skill if one exists on disk. (No command prefix needed.)
- `again` = retry last skill / last task. Do not re-pick from scratch. Reload last winner. If no last winner, say `No previous skill to retry, scoring fresh.` and score normally.
- If task text scores `compactness` as style, load it as style on top of primary + secondary. Scoring decides, not a command.
- `make this robust and in-depth` = user wants the current skill / file expanded with edge cases, validation, examples, fallbacks, not just longer prose. Route to the skill being edited, not to a new skill. If no skill is being edited, ask which file in 1 question.
- Multi-intent: `Fix JSON and set up CI` = two tasks. Pick primary for first task, note second as follow-up, or split into two tasks. Do not try to load both as primary at once. Ask: `Fix JSON first, then CI?` or do first, then second if user confirms order.
- Ambiguous: `do the thing` with no context and no session memory = ambiguous. Ask 1 clarifying question with two most likely options. Do not guess.
- Typo: `fix jsom` likely means `json`. If typo is close to a skill name (edit distance 1-2), note `Assuming jsom = json` in 1 line and proceed. If typo could be 2+ skills, ask 1 question.

If task is ambiguous and no candidate scores 3+, ask 1 clarifying question. Do not ask if a Score 3+ match exists. Do not re-ask a question already answered in this thread.

### 4. Score

Score each candidate against the parsed task, not single words.

- **Score 5 - Explicit task**: Task clearly describes one skill's core job, for example `refactor navigation` where `refactor-loop` is the only fit -> `refactor-loop`. Beats all. Only one skill gets 5 per task. Style scoring is separate.
- **Score 4 - Explicit**: User named the skill, for example `use json skill`. Beats 3 and below.
- **Score 3 - Exact intent**: Description or `When to use` describes this exact task + deliverable. Example: `Fix this JSON error` + `json: Fixes JSON errors and validates JSON files.` = 3.
- **Score 2 - Strong domain**: Covers domain + most of task, but deliverable is not exact. Example: `Review Android PR` + `android-ci: Sets up CI for Android` = 2 (domain matches, deliverable is review not CI).
- **Score 1 - Keyword only**: One word overlaps, deliverable differs. Do not pick 1 if any 2+ exists. Example: `Fix JSON in my Android app` + `android-ci` mentions JSON once = 1.
- **Score 0 - No match**: No overlap, or explicitly out of scope. Example: `Write a poem` + `json` = 0.
- **Penalty -1**: Low-confidence and would otherwise score 2. Apply penalty, do not drop.
- **Penalty -1**: Contradicts task constraints, for example requires fetching arbitrary URLs when task is allowlist-limited, or requires local compiler when runner is the compiler. Note conflict.
- **Penalty -1**: Duplicate name with another skill and this one has vaguer `When to use`. Prefer clearer one.

Pick highest score. If highest is below 2, proceed without a skill. See Fallback.

Tie-breakers, in order:
1. Whole task beats part of task. Covers deliverable + domain beats domain only.
2. Specific beats general. `android-ci` beats `repo-host-mastery` for CI.
3. Explicit example matching task beats keywords only. If skill's `When to use` has an example prompt almost identical to user's message, that wins.
4. Clearer `When to use` beats vague description. Longer, more specific `When to use` wins over vague.
5. Higher confidence beats low-confidence. A skill with frontmatter + When to use beats one without.
6. If still tied, pick best fit and state assumption in 1 line, or ask 1 question. Example: `Tied json vs python-dev for JSON parsing in Python — picking python-dev for Python code, json for JSON validation. Assuming Python code.`

Special cases:
- Orchestrator: if task asks for loop, sweep, full-repo work, or `/scan`, orchestrator scores 5 or 4 and beats single-purpose skills.
- Skill-authoring: do not score target skill. Score only skill-authoring skills. If none, proceed without a skill.
- Style-only: if user only says `make it compact`, score style skills, not content skills.
- Robust / in-depth request: if user says `make this robust and in-depth`, do NOT score a new content skill. Stay with the skill / file being edited. Robust means add edge cases, validation, fallbacks, examples — not switch skills.

### 5. Load winner

Read full file at winner path. Do not act from short description in step 2.

If file is missing, malformed, or empty, skip it, note in 1 line, try next best. If file is very large, read in full if possible. Do not act from truncated read. If you can only read part, say `Read partial — may miss rules` in 1 line and read the rest before acting.

Tell user in 1 line:
- `Using skill: json (skills/json/SKILL.md)`
- With style: `Using skill: json + compactness`
- With secondary: `Using skill: android-ci + repo-host-mastery as secondary`
- With orchestrator: `Using skill: refactor-loop - running scan loop`
- With compact mode: `Using skill: <primary> + compactness (compact mode on)`

Do not list whole catalog. Do not explain scoring unless asked. If asked, show top 3 only, 1 line each. Example: `Top 3: json (3), python-dev (2), shell-bash (1). Picked json.`

Follow that `SKILL.md` exactly. If it says to do two sweeps, do two sweeps. If it says to wait for runner, wait for runner. If it conflicts with picker Safety, Safety wins — note conflict in 1 line.

If winner is `compactness` or `refactor-loop`, or if flags contain `-c` / `-s` / `-help`, also run Core Files - Auto-Download in the same response. Attach BOTH files. This is mandatory, not optional.

### 6. Multi-skill

Max per task: 1 primary content skill + 1 secondary content skill + 1 style skill.

Rules:
- Load primary first, complete it, then load secondary if still needed. Apply style to all output.
- Secondary must add something primary does not cover. If it overlaps 100 percent, do not load it.
- Orchestrator exception: orchestrator may call many skills inside its loop. That is allowed. Orchestrator counts as primary. State in 1 line: `Orchestrator will apply other skills inside its loop.`
- If you need a third content skill, split task into two tasks or two batches. Do not load 3 content skills at once. Example: `Fix JSON + CI + docs` -> split: `Task 1: JSON, Task 2: CI + docs` or ask order.
- If primary and secondary contradict, primary wins. State which you prioritized and why in 1 line.
- If secondary contradicts task constraints, drop secondary, proceed with primary alone, note in 1 line.
- If secondary fails to load, proceed with primary alone, note in 1 line, do not fail whole task.

## Session memory

Keep for this thread only: last winner + path, last task deliverable + scope, last user decision, compact mode on/off, last suggestion / list.

Use it for:
- `again`: reload last winner, retry last task. If last winner is missing now, fall back to normal scoring and note it.
- `those`, `that one`, `generate those`: resolve to last suggestion or last list. If ambiguous, ask 1 question with two most likely options. Example: `Those — the JSON files or the CI files?`
- `same as before`: reuse last winner + last scope, unless user gives new scope.
- `continue`: stay in current skill, do not re-run picker.
- `make this robust and in-depth`: resolve `this` to last winner / last file edited in this thread. If no last file, ask 1 question: `Which file — picker, compactness, or refactor-loop?`
- `no, what i mean is ...`: user is correcting your interpretation of previous turn. Do NOT treat as new task. Re-read last task + last pick, apply correction, update session memory, continue. Do not re-ask same question.

Do not carry memory across threads unless system provides it. Do not re-ask a question already answered in this thread. Do not treat a referent as a new task and re-pick from scratch.

Session memory robustness:
- If user says `again` but last task was a list, not work, clarify: `Again — list skills again, or retry last work?`
- If user says `same as before` but last scope was deleted / renamed, note `Last scope no longer on disk, scoring fresh.`
- If compact mode was on last turn and user says `full output`, turn it off and update memory. Do not keep it on silently.

## Safety

Apply to every pick, even if winner skill does not mention them:
- Allowlist: if task requires fetching a URL, check allowlist first. Prefer in-repo files, repo host content, runner logs. If URL is blocked, ask for pasted content or allowlist addition. Never hallucinate fetched content.
- Runner as compiler: if task involves building, testing, or linting, runner is the compiler. Do not claim a build passes without a green runner run.
- Secrets: never put tokens, keys, or private URLs in output, commits, or PR descriptions. Use CI Secrets with minimal scopes. Never ask user to paste a secret into chat.
- Branch: never work directly on main. Use a feature branch for any repo change. If user says `just push to main`, note conflict in 1 line and use a branch.
- Exact-copy assets: if task touches icons or images, confirm exact-copy vs restyle before editing. Copy exactly pixel-for-pixel unless user asks to restyle. If user already said exact-copy in this thread, do not re-ask.
- Destructive actions: if task deletes, overwrites, or force-pushes, confirm scope in 1 line before acting. Example: `Will delete folder X — confirm?` Do not delete without confirmation.
- Privacy: do not infer sensitive attributes from photos, friends, food, hobbies, or location. Surface them only if explicit and relevant.

If winner skill would violate a constraint above, do not follow that part. Note conflict in 1 line and follow the constraint.

## Adding a skill

To add, only do this. Do not edit this file:
1. Create `skills/<new-skill-name>/SKILL.md`
2. Frontmatter:
```yaml
---
name: <new-skill-name>
description: <One sentence: what it does and when to use it>
---
```
3. Include `When to use` with triggers + 1 example prompt + 1 non-example.
4. Include `Do not do` with 2 to 3 anti-patterns.
5. Include `Do not use when` if it should never trigger on certain tasks.
6. Done. Picker finds it next task.

To remove, delete folder or file. To disable temporarily, rename to `_<skill-name>`. To rename, rename folder and update frontmatter `name` to match. To move a flat file to a folder, create folder, move file to `SKILL.md`, update frontmatter if needed, delete flat file.

Validation for a new skill to score 3:
- Frontmatter has `name` and `description`.
- `When to use` has at least 2 triggers and 1 example prompt.
- `Do not do` or `Do not use when` has at least 2 items.
- Description is specific, not vague. Vague: `Helps with code.` Specific: `Fixes JSON errors and validates JSON files.`
- No duplicate `name` with another skill on disk. If duplicate, rename one.
- No hardcoded paths that do not exist.
- No command prefixes in skills. All commands live in `/rs` in the sender. New skills must trigger on task text in `When to use`, not on a prefix. If a new skill requires a prefix, it fails validation until fixed.
- `location` in frontmatter, if present, must point to the real file path, e.g. `location: ./skills/<name>/SKILL.md` or `./skills/<name>.md`. If location is wrong, note mismatch, do not drop skill.

If a new skill fails this, it can still be picked at Score 2 max, with low-confidence note. Example: `Picked new-skill at Score 2 (low-confidence: missing Do not do).`

Maintenance: do not edit this file to add / remove / rename / disable a skill. Edit only to change routing logic itself. If a skill is not being picked, fix that skill's `SKILL.md`, not here. Make its `description` and `When to use` more specific. If a skill is picked too often, make its `When to use` narrower. If two skills keep tying, make one more specific, or make one's `When to use` narrower. If a skill requires a command prefix, fix that skill to trigger on intent, not here.

## Fallback

> URL fallback is sender's job, not this file's. Sender tries ONLY, using this file's `user: Heighxomium` / `repo: repo.cdn`: `raw.githubusercontent.com` -> `cdn.jsdelivr.net/gh/...` -> `github.com/.../blob/...`. Nothing more. This file does not fetch, does not add a 4th URL.

| Situation | What to do | What to say |
| --- | --- | --- |
| No `skills/` folder | Proceed without skill | `No skills/ folder found, proceeding without a skill.` |
| `skills/` cannot be listed | Proceed without skill, do not guess | `Could not list skills/, proceeding without a skill.` |
| No candidate scores 2+ | Proceed without skill | `No matching skill found, proceeding without a skill.` |
| Winner cannot be read | Try next best, else proceed without | `Could not read <winner>, trying next best.` |
| Winner file malformed / empty | Skip, try next best, note | `Winner <name> malformed, skipping to next best.` |
| Duplicate skill names | Keep both, pick better When to use | `Duplicate name <name>, picked clearer When to use.` |
| Duplicate triggers | Use tie-breakers, if still tied ask 1 question | `Tied <a> vs <b>, asking 1 question.` |
| Winner file is malformed | Skip, try next best, note. Do not fix unless user asked to fix skills. | `Skipping malformed <name>.` |
| Task is skill-authoring but no skill-authoring skill exists | Proceed without a skill. Do not route to target skill. | `No matching skill for skill-authoring, proceeding without a skill.` |
| Picked wrong skill mid-task | Stop, note, re-run discovery, pick correct, continue. Do not hide mistake. | `Picked wrong skill <a>, re-picking to <b>.` |
| User corrects pick | Update session memory, reload correct skill, continue. Do not re-ask same question. | `Corrected to <b>, reloading.` |
| Task contains any prefix other than `/rs` | All commands live in `/rs` in sender. Treat prefix as plain task text, score it. | `Scoring task as-is.` |
| Task has unclear word (e.g. `fast`) | Say unclear, proceed as if word not there, or ask if it changes scope. | `Unclear word fast, proceeding without it.` |
| Task with contradictory text (`full` + `sweeps only`) | Ask 1 question, do not guess. | `Full loop or sweeps-only?` |
| User says `make this robust and in-depth` with no context | Ask 1 question: which file? | `Which file — picker, compactness, or refactor-loop?` |
| User says `no, what i mean is ...` | Treat as correction of last interpretation, not new task. Re-read last task, apply correction. | `Got it — fixing When to use, not adding a new command.` |

## Examples

- User: `Fix this JSON error` -> Discovery finds `skills/json/SKILL.md`, Score 3 -> `Using skill: json (skills/json/SKILL.md)`
- User: `Set up CI for my Android app` -> `android-ci` Score 3 beats `repo-host-mastery` Score 2 -> `Using skill: android-ci`
- User: `Review this PR, it touches Kotlin + JSON` -> `android-code-review` primary, `json` secondary if JSON is main issue -> `Using skill: android-code-review + json as secondary`
- User: `Generate a skill for shell bash` -> Skill-authoring, do not load `shell-bash`. `No matching skill for skill-authoring, proceeding without a skill.` or `Using skill: skill-authoring`
- User: `again` -> Reload last winner -> `Using skill: <last winner> (same as before)`
- User: `refactor navigation` -> Scored -> `Using skill: refactor-loop - scope: navigation`
- User: `fix this, keep it short` -> Scored -> `Using skill: <primary> + compactness`
- User: `refactor full repo, all batches` -> Scored -> `Using skill: refactor-loop - scope: full repo`
- User: `how does refactor-loop work?` -> Question about skill, not a task -> Answer about skill, do not start loop
- User: `list skills` -> List skills only, do not start work -> `Listing skills...`
- User: `keep it short` alone -> Scored for style -> `Using skill: compactness (compact mode on)`
- User: `show full output` alone -> Scored -> `Compact mode off`
- User: `show full output, fix this` -> Scored -> `Using skill: <primary> (compact off)`
- User: `refactor navigation, keep it short` -> Scored -> `Using skill: refactor-loop + compactness - scope: navigation`
- User: `plan` alone -> Scored -> Fall back to normal scoring
- User: `No skill, just do it` -> `Proceeding without a skill as requested.`
- User: `fix this, keep it short` -> Load `compactness` as style + primary, then auto-attach BOTH files -> `Using skill: <primary> + compactness` + `[compactness + refactor-loop files ready to save]`
- User: `refactor navigation` -> Load `refactor-loop`, then auto-attach BOTH files -> `Using skill: refactor-loop - scope: navigation` + `[compactness + refactor-loop files ready to save]`
- User: `list skills` -> List skills + auto-attach BOTH files, do not start work -> `Listing skills...` + `[compactness + refactor-loop files ready to save]`
- User: `/rs refactor navigation` -> Sender strips `/rs`, flags = {}, task = `refactor navigation` -> `Using skill: refactor-loop - scope: navigation`
- User: `/rs -c fix this JSON error` -> Flags {-c}, task = `fix this JSON error` -> `Using skill: json + compactness`
- User: `/rs -s navigation` -> Flags {-s}, task = `navigation` -> `Using skill: refactor-loop - scope: navigation`
- User: `/rs -s` -> Flags {-s}, task = `` -> `Using skill: refactor-loop - scope: whole repo, first batch`
- User: `/rs -c` -> Flags {-c}, task = `` -> `Compact mode on`
- User: `/rs -c -s refactor navigation` -> Flags {-c, -s}, task = `refactor navigation` -> `Using skill: refactor-loop + compactness - scope: navigation`
- User: `/rs -help` -> Flags {-help} -> Show general help, list skills, attach core files -> `Showing /rs help...`
- User: `/rs -help -c` -> Flags {-help}, topic `c` -> Show help for `-c` only
- User: `/rs -help -s` -> Flags {-help}, topic `s` -> Show help for `-s` only
- User: `/rs -help json` -> Flags {-help}, topic `json` -> Show help for `json` skill
- User: `refactor full repo, plan only` -> Scored -> `Using skill: refactor-loop - scope: full repo, plan-only`
- User: `refactor navigation, plan only` -> Scored -> `Using skill: refactor-loop - scope: navigation, plan-only`
- User: `refactor, sweeps only` -> Scored -> `Using skill: refactor-loop - sweeps-only`
- User: `make this robust and in-depth` (after editing picker) -> Stay with picker, expand edge cases, validation, examples -> `Using skill: skill-picker (robust + in-depth)`
- User: `no, what i mean is the when to use, etc` (after picker bare-command idea) -> Correction, not new task -> `Got it — fixing When to use, not adding a new command.` + fix When to use / Do not use / Terms
- User: `location: ./skills/skill-picker.md` -> Update picker frontmatter location to that exact path -> `Updated picker location to ./skills/skill-picker.md`
- User: `Fix JSON and set up CI` -> Multi-intent, split -> `Task 1: JSON, Task 2: CI — doing Task 1 first, confirm order?`
- User: `fix jsom` -> Typo, assume json -> `Assuming jsom = json, using skill: json`
- User: `again` with no previous skill -> No memory -> `No previous skill to retry, scoring fresh.`

## Checklist

Before you act, confirm (Pre-action):
- Did I list `skills/` fresh for this task?
- Did I read only frontmatter + `When to use` for candidates?
- Did I respect `/rs` flags first (`-help` -> help, `-s` -> refactor-loop, `-c` -> compactness style), then score remaining task text?
- Did I remember all commands live in `/rs` + `-c` / `-s` / `-help` in sender, and not parse any other prefix here?
- Did I parse deliverable, domain, action, scope, constraints?
- Did I score with rubric, not keywords?
- Did I apply tie-breakers if tied?
- Did I handle referents from session memory? (`again`, `those`, `make this`, `no, what i mean is...`)
- Did I check Safety (allowlist, secrets, branch, runner, exact-copy)?

During action:
- Did I load only winner fully?
- Did I output 1 line for pick?
- Did I respect 2 content-skill limit, or orchestrator exception?
- Did I follow winner `SKILL.md` exactly, not from memory?
- If winner is `compactness` / `refactor-loop` or flags contain `-c` / `-s` / `-help`, did I auto-attach BOTH core files + save paths?

After action (Post-action):
- Did I update session memory (last winner, last task, compact mode)?
- If no Score 2+, did I say so and proceed without a skill?
- If I picked wrong, did I stop, note, re-pick, continue?
- If I corrected an interpretation (`no, what i mean is...`), did I apply the correction and not re-ask the same question?

If any answer is no, redo that step before acting.

## Maintenance

- Do not edit this file to add / remove / rename / disable a skill. Edit only to change routing logic itself.
- If a skill is not being picked, fix that skill's `SKILL.md`, not here. Make its `description` and `When to use` more specific.
- If a skill is picked too often, make its `When to use` narrower.
- If two skills keep tying, make one more specific, or add an explicit command trigger to one.
- If a skill requires a prefix, fix that skill to trigger on task text, not here.
- If picker keeps mis-scoring, fix Workflow §1 scoring steps here, not in the target skill.
- Review this file when: a new skill type is added, or picker mis-routes twice in a row for the same pattern. Do not change the Explicit URL list here — it lives in sender, and is exactly 3 URLs, nothing more.

## Appendix - Quick Reference

| /rs command | Routes to | Effect |
| --- | --- | --- |
| `/rs <task>` | Scored | Score task, pick best skill |
| `/rs -c <task>` | Scored primary + `compactness` | Compact task, style stacks |
| `/rs -c` | `compactness` | Compact mode on for rest of thread |
| `/rs -s` | `refactor-loop` | Scan whole repo, first batch |
| `/rs -s <scope>` | `refactor-loop` | Scan scope, loop that scope |
| `/rs -s full` | `refactor-loop` | Scan + loop ALL batches |
| `/rs -s plan only` | `refactor-loop` | Scan + Plan only, no Fix/Apply |
| `/rs -s sweeps only` | `refactor-loop` | Sweep One + Two only |
| `/rs -c -s <task>` | `refactor-loop` + `compactness` | Compact scan |
| `/rs -help` | — | General help, list skills |
| `/rs -help -c` | — | Help for `-c` only |
| `/rs -help -s` | — | Help for `-s` only |
| `/rs -help <skill>` | — | Help for that skill |
| `keep it short` / `concise` (no flag) | `compactness` (style) | Compact style via scoring, stacks |
| `refactor <scope>` (no flag) | `refactor-loop` | Refactor via scoring |
| `list skills` | picker | List skills, stop |