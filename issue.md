# rscli / `rs.sh` — In-Depth Issue Analysis

**Script:** `rs.sh` 1.8.0-combined (the engine behind the `rscli` 1.0.0 launcher)
**Source:** `heighxomium/repo.002` · 5,918 lines of Bash · 174 functions
**Analysis date:** 2026-12-08
**Reproduction context:** skill source `affaan-m/ECC` (`skills/`, 328 skills) added on top of the 47 local skills in `./skills` → **375 discovered candidates**.

---

## 1. Summary of the issue

Running:

```sh
rscli -ai create a sample HTML homepage.
```

returns:

```json
{"command":"task","status":"no_pick","task":"create a sample HTML homepage",
 "pick":null,"note":"No matching skill found, proceeding without a skill."}
```

Internal state at the moment of failure (captured from the engine's temp files):

| Metric | Value |
| --- | --- |
| Candidates discovered | **375** (47 local + 328 remote) |
| Score distribution | **373 × score 0**, **2 × score 1**, **0 × score ≥ 2** |
| Win threshold | **score ≥ 2** (`rs.sh:2440`) |
| Top rows | `release-and-changelog` (1, "keyword only"), `issues-and-tasks` (1, "keyword only") |
| Correct semantic candidates | `frontend-design-direction`, `design-system`, `frontend-patterns` — all scored **0** |

So the picker did not "crash" — it scored everything and nothing crossed its own threshold. That outcome is produced by **five stacked defects** (A–E below), each of which would independently degrade selection quality.

---

## 2. How the pipeline works (orientation)

Every task flows through `main()` → `rs_engine_main()` (`rs.sh:3360`) in five stages:

```
task string
   │
   ▼
① parse        parse_task_fields()      rs.sh:1943   action / domain / deliverable / scope
   │
   ▼
② discover     discover_skills()        rs.sh:2223   local find ./skills + remote GitHub listing
   │                                   → candidates.txt  (name|path|desc|conf|when_snip)
   ▼
③ score        score_all() → score_one() rs.sh:2416 / 2365
   │                                   → scored.txt      (score|name|path|conf|reason|len)
   ▼
④ pick         pick_winner()            rs.sh:2433   requires score ≥ 2
   │
   ▼
⑤ fetch        fetch_skill()            rs.sh:2048   3-URL ladder → next-best → local rescue
   │
   ▼
emit one JSON line (pick / error)
```

The interactive CLI, the human CLI, and the `-ai` agent mode all funnel through this same engine. Everything below happens inside it.

---

## 3. Root causes

### Issue A — Remote skill candidates carry no description (primary)

`rs_source_remote_list()` (`rs.sh:2178`) builds one candidate row per folder found in the source's skills directory via the GitHub API, with this format (`rs.sh:2216`):

```sh
printf "%s|%s|%s|low|remote listing (%s)\n" "${n%.md}" "$path" "$repo" "$kind" >> "$out"
#     name|path|desc=repo |conf|when_snip
```

For the `affaan-m/ECC` source every row therefore looks like:

```
frontend-design-direction|skills/frontend-design-direction/SKILL.md|affaan-m/ECC|low|remote listing (custom)
```

`score_one()` matches task words **only** against `desc + when_snip` (lowercased). For remote rows that string is literally `"affaan-m/ecc remote listing (custom)"` — it contains **zero topical content**. Consequences:

1. **Content matching is structurally impossible for 328 of 375 candidates.** They can only win through `rs_name_match_count()` — the skill name (or its parts) appearing literally in the task string.
2. The listing is a single directory API call by design ("Light read only… Never cache across tasks", `rs.sh:2170`), so the rich frontmatter that *does* exist in the ECC repo is never read. Example — the real description of `frontend-design-direction`:

   > *"…Use when building or improving websites, dashboards, applications, components, **landing pages**, visual tools, or any web UI…"*

   Against the task `build a landing page hero section with CSS` that yields **3 content overlaps → score 3**, i.e. a correct pick — but the scorer never sees it because the listing replaced it with the repo name.
3. **Double penalty:** every remote row is `conf=low` *by construction*, and `rs.sh:2411` applies `−1 low-confidence` when score = 2, demoting it to 1 → below threshold. A remote skill effectively needs score ≥ 3 (three content overlaps — impossible with a stub description — or a ≥2-part name match) to win at all.

**Evidence:** score distribution for the homepage task shows *all 328 remote rows at 0*, even though at least two of them (`frontend-design-direction`, `design-system`) have descriptions that mention *websites / landing pages / HTML*.

---

### Issue B — The lexical matcher is weak, and name matching has a false-positive bug

#### B1. Threshold vs. evidence

`pick_winner()` (`rs.sh:2440`):

```sh
if [ "${sc:-0}" -lt 2 ]; then RS_WINNER=""; RS_WINNER_SCORE="$sc"; return 1; fi
```

A pick requires **score ≥ 2**, i.e. at least **two** content-word overlaps (or a ≥2-part name match, which sets score 3 directly). For `create a sample HTML homepage` the post-stopword content words are only:

```
create · sample · html · homepage
```

No local skill description contains two of them. The two score-1 hits are **false positives** on the generic verb *"create"* ("create a tag", "create an issue"). Max observed score: **1** → guaranteed `no_pick`.

#### B2. Raw substring matching, no synonyms or stems

Content matching (`rs.sh:2387-2392`) is a naive substring test:

```sh
case "$dl" in *"$w"*) matches=$((matches+1));; esac
```

There is no stemming, no word-boundary check, no synonym table. The task says *homepage*; the catalog says *landing pages / websites / web UI* — lexical overlap ≈ 0 even where the semantic match is good. Ironically the script **vendors a full fzy fuzzy matcher** (`fz_match`, `rs.sh:587`; `fz_rank`, `rs.sh:684`) that `score_one` never uses for skill scoring.

The stopword list (`rs.sh:2391`) is tiny and misses generic task verbs:

```
fix|this|that|with|from|into|about|please|make|does|what|how|the|and|for|you|your
```

`create`, `build`, `sample`, `write` all count as content words — producing both the false-positive score-1 rows above and noise elsewhere.

#### B3. Name matching: substring without word boundaries

`rs_name_match_count()` (`rs.sh:2338-2360`) splits the skill name on `-`/`_` and tests each part with a raw substring `case "$task_low" in *"$npart"*)`.

**Demonstrated false positive** for task `build a landing page hero section with CSS`:

| Skill | Name parts tested | Match | Result |
| --- | --- | --- | --- |
| `build-and-release` | `build` ✓, **`and`**, `release` | `and` matches **inside "landing"** | 2 name points → **score 3, "name match"** ← won |
| `docs-management` | content overlaps `page` + `build` in its When-to-use | true topical match | score 2 ← lost |

So for a landing-page task the picker preferred `build-and-release` (an Android release skill) over the genuinely related candidate, purely because of the `and` ⊂ `landing` coincidence. The same class of bug affects any name part ≥ 3 chars that is a substring of a common English word (`and`, `set`, `tag`, `state`, …).

#### B4. Dead parser

`parse_task_fields()` (`rs.sh:1943`) computes `RS_PARSED_ACTION / DOMAIN / DELIVERABLE / SCOPE`, but `score_one` **never references any `RS_PARSED_*` variable** (0 occurrences). Worse, the domain list (`rs.sh:1964`) is:

```
json kotlin android ci docs shell bash python javascript typescript go rust java c++ ui data repo
```

— it contains **no `html`, `web`, `css`, or `frontend`**, so even if wired in, it could not route this task.

---

### Issue C — The fetch layer drops picks that scoring got right

Even when scoring succeeds (score ≥ 2), delivery frequently fails. Four separate defects:

#### C1. The 3-URL ladder is unreachable / unusable here

`build_urls_for_repo_path()` (`rs.sh:2009-2011`):

```
1. https://raw.githubusercontent.com/<user>/<repo>/main/<path>
2. https://cdn.jsdelivr.net/gh/<user>/<repo>@main/<path>
3. https://github.com/<user>/<repo>/blob/main/<path>
```

Measured in this environment:

| URL | Result |
| --- | --- |
| `raw.githubusercontent.com` | SSL connect fails (host not reachable from sandbox) |
| `cdn.jsdelivr.net` | SSL connect fails |
| `github.com/…/blob/…` | HTTP 200 but returns **HTML**, which `is_html_content()` (`rs.sh:2026`) rejects |

Meanwhile `api.github.com` **is** reachable — it powers `rs_source_remote_list` — but the fetch ladder never uses it. Net effect: **no remote skill can ever be fetched**, while listing still works, which makes the failure look like a scoring problem.

#### C2. Local winners are not consulted unless `--local`

`fetch_skill()` (`rs.sh:2048`) only checks on-disk files inside the `if [ "$RS_LOCAL" = "1" ]` branch (`rs.sh:2065`). With default settings a winner already found at `./skills/python/SKILL.md` is rewritten into `raw.githubusercontent.com/affaan-m/ECC/main/./skills/python/SKILL.md` → 404/fail, even though the file exists locally.

Repro:

```sh
rscli --json "write a python script to parse JSON"              # ERROR: Could not fetch …
rscli --json --local "write a python script to parse JSON"      # {"pick":"shell-bash", …}  ✓
```

#### C3. The local rescue rung is broken by the default `./` prefix

After both the winner and the next-best candidate fail, the engine tries a local-file rescue (`rs.sh:5866`):

```sh
lpath="$(printf "%s" "$RS_WINNER_PATH" | sed -e 's#^skills/##' -e 's#^/##')"
case "$lpath" in *SKILL.md|*skill.md)
  if [ -f "$RS_SKILLS_DIR/$lpath" ]; then …
```

`RS_SKILLS_DIR` defaults to `./skills`, so discovered paths look like `./skills/shell-bash/SKILL.md`. The `sed` only strips a leading `skills/`, **not** `./skills/`, so nothing is stripped, and the test becomes:

```
[ -f ./skills/./skills/shell-bash/SKILL.md ]   → false
```

…even though the file is right there. Workaround confirmed: `RS_SKILLS_DIR=skills rscli --json "…"` makes the rescue fire.

#### C4. Stale `RS_WINNER_PATH` on the next-best fallback

On fallback (`rs.sh:5856-5862`) the engine updates the **name** but not the **path**:

```sh
RS_WINNER="$next"                                  # name ← candidate #2
if ui_spin … -- fetch_skill "$RS_WINNER"; then …   # no path passed; RS_WINNER_PATH still #1's
```

Observed mismatched output (pick ≠ path):

```json
{"pick":"python",                "path":"skills/shell-bash/SKILL.md"}
{"pick":"docs-management",       "path":"./skills/build-and-release/SKILL.md"}
```

Worse, the C3 rescue rung then validates candidate **#1's** file and, if it exists, hands it to the caller **labeled as candidate #2** — a silent wrong-skill delivery.

---

### Issue D — `/scores` (the diagnostic command) fails exactly when you need it

Help text (`rs.sh:2616`):

```
/scores <task>       Show scored candidates for a task (no skill fetch)
```

Implementation (`rs.sh:3853` agent handler, `rs.sh:4674` human handler):

```sh
rs_engine_main --json --show-scores "$scarg"     # full engine — parse, discover, score, pick, FETCH
```

There is no no-fetch flag. Consequences:

1. When the pick's fetch fails, the engine emits the **fetch-error JSON** (`rs.sh:5889-5893`) which contains **no `scores` array at all** — the score table you asked for is dropped precisely when the route breaks.
2. The `scores` array is only attached on the `no_pick` path (`rs.sh:5839`) or the full-success path (`rs.sh:5900`).
3. Verified: `{"command":"scores build a landing page hero section with CSS"}` returned `pick` + `error` + stale `path`, and **zero** score rows.

So the tool advertised for debugging the picker cannot show scores during a fetch failure.

---

### Issue E — Cosmetic / secondary issues

| # | Issue | Location |
| --- | --- | --- |
| E1 | `scores_json_from_file` caps the visible table at **5 rows** — fine for display, but hides the full ranking during diagnosis | `rs.sh:506` |
| E2 | Tie-break sorts by `when_snip` length (capped at 500 chars), so long boilerplate "Operating context" sections dominate ties regardless of relevance | `rs.sh:2428` |
| E3 | Remote listing runs **one GitHub API call per task** (no cache) — latency + rate-limit exposure as sources grow | `rs.sh:2289-2301` |
| E4 | `parse_task_fields` domain list missing `html web css frontend` (see B4) | `rs.sh:1964` |
| E5 | The `jsom → json` typo handler is a no-op guarded by `|| true` | `rs.sh:5844` |

---

## 4. End-to-end failure trace (your exact run)

```
$ rscli -ai create a sample HTML homepage.

① parse    action=create · domains=(none matching html/web)      [parser unused by scoring anyway]
② discover 47 local rows (real descriptions, conf=high)
           + 328 remote rows (desc="affaan-m/ECC", conf=low)     ← Issue A
③ score    task words = {create, sample, html, homepage}
           release-and-changelog  → "create" in When-to-use   → 1   ← false positive (B1/B2)
           issues-and-tasks       → "create" in When-to-use   → 1   ← false positive
           373 others (incl. all 328 ECC skills)              → 0   ← Issue A
④ pick     max score 1 < threshold 2                           ← Issue B1
           → {"pick":null,"note":"No matching skill found…"}
⑤ fetch    (never reached)
```

And for tasks that *do* score ≥ 2, the failure moves downstream instead:

```
$ rscli --json "write a python script to parse JSON"
③ score    shell-bash = 3, python = 3                          ✓ pick made
⑤ fetch    shell-bash → raw ✗ jsdelivr ✗ blob(HTML) ✗          ← Issue C1
           next-best python → same 3 URLs ✗                    ← C1 (path not passed: C4)
           local rescue: ./skills/./skills/… ✗                  ← C3
           → {"pick":"python","path":"./skills/shell-bash/SKILL.md","error":"Could not fetch…"}
                                                              ← C4 stale path, wrong label
```

---

## 5. Recommended fixes (priority order)

### P0 — correctness

1. **Fetch local files before the network, always.**
   In `fetch_skill()`, test `[ -f "$explicit_path" ]` (and `$RS_SKILLS_DIR/<name>/SKILL.md`) *before* the URL ladder, regardless of `RS_LOCAL`. One line of logic removes the largest class of spurious failures.

2. **Fix the rescue `sed`** (`rs.sh:5866`):

   ```sh
   lpath="$(printf "%s" "$RS_WINNER_PATH" | sed -e 's#^\./##' -e 's#^skills/##' -e 's#^/##')"
   ```

3. **Clear/update `RS_WINNER_PATH` on next-best fallback** (`rs.sh:5860`): set `RS_WINNER_PATH=""` when `RS_WINNER="$next"` so the error JSON and the rescue rung never mix two candidates' identities.

4. **Word-boundary name matching** in `rs_name_match_count` (`rs.sh:2354`): tokenize the task into words and compare parts against the token list (or use the already-vendored `fz_match`). Kills the `and` ⊂ `landing` false positive.

### P1 — selection quality (the "plenty of skills" problem)

5. **Give remote candidates real descriptions.** Options, cheapest first:
   - Lazy two-stage scoring: use name/fzy pre-ranking on the listing, then fetch frontmatter (`description:` + first `When to use` lines) via `api.github.com` **only for the top-K candidates** (K ≈ 10) and re-score.
   - Or shallow-clone the source once into `RS_SOURCE_ROOT` (the plumbing already exists in `fetch_skill --local`) and score against the local checkout; refresh with `git pull` on a TTL.
6. **Stop double-penalizing remote rows:** either drop the `conf=low` stamp when a real description is present, or exclude listing-derived rows from the `rs.sh:2411` penalty (they are `low` by construction, not by quality).
7. **Add synonym/stem support for content matching** — at minimum a tiny alias table (`homepage → landing page, website, web page, web ui`, `html → markup`) or lowercase stemming before the `case` test; consider scoring with `fz_match` (already vendored, `rs.sh:587`) instead of raw substring.
8. **Extend the stopword list** with generic task verbs: `create build make write add update change generate implement` (keep them out of the overlap count; they carry no routing signal).

### P2 — diagnostics & plumbing

9. **Make `/scores` honor its own help:** run the engine with fetch disabled (e.g. a `RS_NO_FETCH_PICK=1` mode that stops after `pick_winner`), and always attach `scores` to fetch-error JSON as well.
10. **Wire `RS_PARSED_DOMAIN` into `score_one`** as a bonus multiplier, and add `html web css frontend` to the domain list (`rs.sh:1964`).
11. **Replace the blob URL** in the fetch ladder with `https://api.github.com/repos/<user>/<repo>/contents/<path>` (base64) — that host is already allowlisted for listing and can never return passable HTML.
12. **Cache the remote listing** in `_rs/` with a short TTL (e.g. 15 min) to cut per-task API latency and rate-limit risk.

---

## 6. Reproduction recipes

```sh
# 1. Show the no-pick + score table (works today)
rscli --json --show-scores "create a sample HTML homepage"

# 2. Dump internal candidates/scored files (debug copy of rs.sh with cleanup disabled)
cp ~/.local/share/rscli/rs.sh /tmp/rs-dbg.sh
#    replace the cleanup rm -rf with: echo "TMPDIR=$RS_TMPDIR" > /tmp/last_tmpdir
RS_DIR=~/.local/share/rscli/_rs bash /tmp/rs-dbg.sh --json --show-scores "create a sample HTML homepage"
cat "$(cut -d= -f2 /tmp/last_tmpdir)/scored.txt"

# 3. Prove fetch ignores local files without --local
rscli --json "write a python script to parse JSON"            # fails
rscli --json --local "write a python script to parse JSON"    # succeeds

# 4. Prove the rescue-rung './' bug
RS_SKILLS_DIR=skills rscli --json "write a python script to parse JSON"   # rescue fires (but shows C4 mismatch)

# 5. Prove /scores loses the table on fetch failure
rscli -ai <<< '{"command":"scores build a landing page hero section with CSS"}'
#    → result has pick+error, no "scores" array

# 6. Network reachability of the fetch ladder
curl -fsS -o /dev/null -w '%{http_code}\n' https://raw.githubusercontent.com/…   # SSL fail
curl -fsS -o /dev/null -w '%{http_code}\n' https://cdn.jsdelivr.net/gh/…          # SSL fail
curl -fsS -o /dev/null -w '%{http_code}\n' https://github.com/…/blob/main/…       # 200 HTML → rejected
curl -fsS https://api.github.com/repos/affaan-m/ECC/contents/skills               # ✓ works (listing only)
```

---

## 7. One-line diagnosis

> **rscli doesn't lack skills — it lacks *signal*: 87 % of the catalog arrives as name-only stubs (Issue A), the matcher can't bridge vocabulary gaps and is fooled by substring coincidences (Issue B), and for the 13 % that do score, the fetch layer usually drops the pick or mislabels it (Issues C/D). The `no_pick` you see is the correct output of a scorer that was never given the descriptions of the skills you added.**

---

*Line numbers refer to `rs.sh` from `heighxomium/repo.002` @ `1.8.0-combined` (5,918 lines), verified against a fresh clone on 2026-12-08.*
