# `friday-upstream-check`

**Status:** decided (2026-11-17) in [How are owned copies made and kept current?](https://github.com/somyanath/friday/issues/30). Nothing here is built yet.

**What it is:**

- **The Upstream check** (ADR-0002), a Playbook started by `/friday` in Friday's own repo for "check the upstreams" ([entry command](entry-command.md#friday-upkeep-in-fridays-own-repo)). It reads everything Matt's skills, pstack and Emil's skills changed since Friday last looked, gives each change a Ruling, and opens one PR for Somya.
- **It runs only when Somya asks.** Nothing runs it on a schedule. The health report reminds Somya when Emil's install has changed ([below](#how-a-reinstall-gets-noticed)); when a weekly reminder for Matt and pstack runs belongs to [Which recurring jobs does Friday run, on which mechanism, and what does the weekly sweep do?](https://github.com/somyanath/friday/issues/35).
- **This spec also holds the rules every owned copy follows:** how provenance is recorded, where the licence notices live, and how a copy is first made. They live here because the check is what reads them.

**Already decided elsewhere:** the check's design, buckets and tests ([#20](https://github.com/somyanath/friday/issues/20), ADR-0002); the versions judged and the first Rulings on changes, which are the worked example of this check's table ([skill rulings](skill-rulings.md#changes-ruled-when-the-versions-moved), [#36](https://github.com/somyanath/friday/issues/36)); Emil's skills used in place and how each is reached ([#10](https://github.com/somyanath/friday/issues/10), ADR-0002); agents can't run `scripts/friday` ([#29](https://github.com/somyanath/friday/issues/29)).

## Frontmatter

```yaml
---
name: friday-upstream-check
description: Review what Matt's skills, pstack and Emil's skills changed since Friday last looked, give each change a Ruling, and open one PR for Somya. Started by /friday in Friday's repo.
argument-hint: "[matt | pstack | emil]"
disable-model-invocation: true
model: opus
---
```

- **No upstream provenance:** it is Friday's own Playbook, built from ADR-0002 and no upstream piece.
- **`model: opus`,** because ruling is judging (ADR-0001, [#8](https://github.com/somyanath/friday/issues/8)).
- **Codex:** `agents/openai.yaml` sets `policy: allow_implicit_invocation: false`. No Codex seat reads it.
- **Skill folder:**

  ```
  friday-upstream-check/
    SKILL.md      the steps, who does what, the reply
    ruling.md     buckets, the two tests, the Ruling table, dropping rows
    emil.md       Emil's section
    reader.md     the Sonnet reader's brief and report shape
    scripts/
      list        what changed since the record, for each upstream (JSON)
      copy        copies upstream files unchanged and commits them (JSON)
  ```

  The scripts live in the skill folder, not under `scripts/friday`, because managed settings deny agents `scripts/friday` ([`machine-setup.md`](machine-setup.md#managed-settings)).

## The record: `upstreams.json`

One file at the root of Friday's repo holds what the check reads and moves forward. The scripts in `scripts/friday` read its `emil` entry too. It replaces the [Versions judged](skill-rulings.md#versions-judged) table once built; until then, that table is the record.

```json
{
  "matt": {
    "repo": "https://github.com/mattpocock/skills",
    "reviewedTo": "5863806dd4e15c63174bee4e7515a4256792ecfa",
    "watch": ["skills"],
    "skip": []
  },
  "pstack": {
    "repo": "https://github.com/cursor/plugins",
    "reviewedTo": "bf0c7cd80abdbf7fe47b634978a7d1b4071f71a7",
    "watch": ["pstack"],
    "skip": ["pstack/automations"]
  },
  "emil": {
    "checkedAt": "2026-10-21",
    "folders": ["~/.claude/skills", "~/.codex/skills"],
    "notEmil": ["notemaker", "superset", "synced", ".system"],
    "skills": {
      "emil-color": {
        "reached": "called",
        "flags": { "disable-model-invocation": false, "user-invocable": true },
        "files": {
          "~/.claude/skills": { "SKILL.md": "sha256:…", "contrast.md": "sha256:…" },
          "~/.codex/skills": { "SKILL.md": "sha256:…", "contrast.md": "sha256:…", "agents/openai.yaml": "sha256:…" }
        }
      },
      "emil-ask-emil": { "reached": "read", "readPaths": ["SKILL.md"], "flags": {}, "files": {} }
    }
  }
}
```

- **`reviewedTo`** is the commit the last check read up to. Merging a check's PR moves it, so a skipped change is never proposed again.
- **`watch` and `skip`:** the folders whose changes the check reads. pstack's source is `pstack/skills` and `pstack/agents`, and `pstack/docs` is read too, since a docs note was adopted once ([#36](https://github.com/somyanath/friday/issues/36)). The benny automation pack is left out.
- **`emil`** is Emil's manifest: every kept and cut skill in [the rulings' Emil table](skill-rulings.md#emil-kowalski-44), with how it is reached, the paths Friday reads, its two frontmatter flags, and one hash per file in each folder. Codex's copies hold one extra file, `agents/openai.yaml`.
- **`reached`** holds the values the rulings' Reached column holds today (called, read, Somya, off). Once this file is built, the values live only here and the column goes; the rulings keep each skill's reason and what the four values mean. `scripts/friday on` and `setup` read them from here ([`switch-on.md`](switch-on.md), [`machine-setup.md`](machine-setup.md)).

## Provenance

Every piece that draws on an upstream names, in its frontmatter, the upstream files it came from. The Agent Skills spec makes `metadata` "a map from string keys to string values", so each upstream gets one plain string:

```yaml
metadata:
  upstream-matt: "skills/engineering/implement, skills/engineering/implement-spec"
  upstream-pstack: "pstack/skills/poteto-mode/playbooks/feature.md, pstack/skills/poteto-mode/playbooks/babysit.md"
```

- **Paths are written from the upstream repo's root,** so the check can pass them straight to `git diff <reviewedTo>..<new> -- <path>`. A folder means the whole skill; a file means that file. Several paths are separated by ", ".
- **No commit in the string.** Every copy stands at its upstream's `reviewedTo` by construction: copies start there, and each check moves all of them together.
- **A source the upstream has removed** keeps the commit it was taken from, after `@`, such as `"pstack/skills/why/references/epistemics.md@88d4751"` in `friday-research`. The check skips a pinned path, since it can't change.
- **Which pieces carry it:** every `matt-`, `pstack-` and `friday-` skill built from an upstream, plus the entry command (`ask-matt`, `poteto-mode`, `poteto-help`), `friday-switch-on` (`setup-matt-pocock-skills`), the weekly sweep (`worktree-cleanup`), and the `matt-` copies' issue conventions (Matt's `setup-matt-pocock-skills/issue-tracker-github.md` and `domain.md`, [#36](https://github.com/somyanath/friday/issues/36)).
- Any other `metadata` key follows the same rule. `friday-pr`'s credit for humanlayer's `show-me` becomes one string, and `CREDITS.md` stays.

## Licence notices

- **One `THIRD-PARTY-NOTICES.md` at the plugin's root.** It is what Claude Code and Codex copy into their caches, so the notices travel with every skill. It holds:
  - Matt Pocock's skills, MIT, "Copyright (c) 2026 Matt Pocock", with the full licence text;
  - pstack, MIT, "Copyright (c) 2026 Lauren Tan", with the full licence text;
  - a pointer to `friday-pr/CREDITS.md` for humanlayer's `show-me` (Apache 2.0).
- **No LICENSE file in each copied folder.** Each copy's provenance names its upstream, and the notices file names each upstream.
- An Upstream check that keeps a piece from a new upstream adds that upstream to the file in the same PR.

## Making a copy

The `copy` script makes every owned copy's first commit: the upstream files exactly as they are at `reviewedTo` (or at a pinned commit), with nothing changed.

1. It updates the partial clone in `~/.friday/upstreams/<upstream>/` (blobless, sparse on the `watch` folders).
2. **A copy of one piece** (`matt-grilling`, `pstack-sharpen`) goes straight into its skill folder.
3. **A skill built from several pieces** (`pstack-how`, every `friday-` skill) gets its sources under `.upstream/<upstream>/<path>` in the skill folder. The skill is then written from them, and the last commit deletes `.upstream/`.
4. It commits with the message `copy <upstream> <paths> at <sha>` and reports the files and commit as JSON.

- **Friday's edits come after, in their own commits:** the `matt-`/`pstack-` name, Claude Code names, the glossary rewording, the stops, and the edits in [Owned copies with edits](skill-rulings.md#owned-copies-with-edits).
- **Friday's repo is squash-only,** so the split shows in the PR's Commits tab during review and folds into one commit on `main`. After that, the untouched upstream text can always be fetched again from the recorded commit, and that is what the next check compares against, not Friday's history.
- **A copy ticket's Finish condition includes "the first commit equals a fresh `copy` run at the same commit".** The Verifier reruns the script, so review only has to read Friday's edits.
- **When it runs:** once per owned copy while Friday is built (about 40 pieces, counting the `friday-` skills' sources), then once per new piece an Upstream check rules Keep.

## Running the check

### Who does what

| Step | Who | Model |
|---|---|---|
| Fetch, list and sort the changes; hash Emil's files and diff them against the snapshot | `scripts/list` | none |
| Read each change and its PR description, rule, make the edits, write the PR | the session Somya started in Friday's repo | Opus 5.5 |
| Read a group of upstream PRs, when there are too many for the session | Sonnet subagents, fresh context, read-only | Sonnet 5.5 |
| The PR's Verdict | `friday-review`, through Codex ([#24](https://github.com/somyanath/friday/issues/24)) | Sol |

- **Readers start only when the listed diffs and PR descriptions wouldn't fit in the session with a third of its window left** (`guard-the-context-window`). Each takes a group of PRs by piece and reports, per PR: what changed, quoting the lines; the PR's stated reason; and which Friday piece's text it touches. Readers never rule.
- **No other second-family seat.** Every PR in Friday's repo already gets Sol's Verdict.

### Steps

1. **Start.** "check the upstreams" checks all three; "check pstack" checks one. If a check PR is already open, the check resumes that PR instead (step 7) and never opens a second.
2. **List.** `scripts/list` fetches each upstream to the latest commit on `main` and lists every commit since `reviewedTo` that touches the `watch` folders, minus `skip`, grouped by the merged PR it came from, with that PR's title, description and files. Each file goes into a bucket by its path:
   - a **kept** piece, when a provenance string names it;
   - **not owned** otherwise; the session uses the rulings tables to tell a **cut** piece from a **new** one;
   - **removed or renamed** upstream;
   - **plumbing**: version bumps, generated trees, CI, Cursor-only parts, and scripts Friday doesn't use. Dropped from the table, with a count.

   For Emil, it reports which files changed, went missing or appeared ([Emil's section](#emils-section)). With nothing listed anywhere, the check says so and opens no PR.
3. **Read.** The session reads each change's diff (the upstream compared with itself, never with Friday's copies) and its PR description for the reason.
4. **Test and rule.** Each change gets two tests: **fit** (does it conflict with an ADR, the glossary or the map's Notes?) and **worth** (does it improve something Friday does? A written judgment, plus evals once [How does Friday prove its skills trigger when they should and improve results?](https://github.com/somyanath/friday/issues/34) decides them). Then a Ruling:
   - **a kept piece:** Adopt, Adapt or Skip;
   - **a cut piece:** Skip, unless the change removes the reason for the cut; then the piece gets a fresh Keep or Cut;
   - **a new piece:** Keep (as a new copy, or merged into a named Friday skill) or Cut, with its reason;
   - **removed upstream:** Friday's copy stays, and its provenance path is pinned to the last commit that had it. **Renamed upstream:** the path is updated.
5. **Edit.** Each Adopt or Adapt row is its own commit, `upstream: <ruling> <upstream>#<pr> in <piece> (row <n>)`, so dropping a row is a revert. An Adapt that needs design work beyond a text edit opens an issue instead, as a Keep does. A proposed change is tried with `--plugin-dir` from the PR branch (ADR-0002).
6. **Open the PR.** `friday-pr` opens it under the Agent account, and it goes through the PR stage like any Friday PR, which gets it a Verdict ([#24](https://github.com/somyanath/friday/issues/24)). It holds:
   - the commits from step 5;
   - `reviewedTo` moved to the commit read up to, and Emil's manifest updated;
   - a Keep or Cut row in the [rulings tables](skill-rulings.md) for each new piece, since the next check reads cut reasons there;
   - the upstream in `THIRD-PARTY-NOTICES.md`, for a piece kept from a new upstream;
   - the Ruling table as its description ([below](#the-ruling-table)).
7. **Somya reviews.** Somya drops rows with a comment such as "drop 3, 7", then runs the check again. Resuming reverts those rows' commits, marks them **Skip (dropped by Somya)** in the table, closes any issue a dropped row opened, and updates the PR.
8. **Somya merges.** Squash merging makes the PR description the commit message on `main` ([`switch-on.md`](switch-on.md)), so the Ruling table lives in git history and nowhere else. The [first move's section](skill-rulings.md#changes-ruled-when-the-versions-moved) in the rulings stays as a one-off.

### The Ruling table

One row per upstream PR and piece. A PR that touches two pieces gets two rows. These example rows are made up:

| # | Upstream PR | Piece | Change | Ruling | Where it lands |
|---|---|---|---|---|---|
| 1 | cursor/plugins#2001 | `sharpen` | Shorter skill text | Adopt | `pstack-sharpen`, `a1b2c3d` |
| 2 | mattpocock/skills#1400 | `grilling` | Asks one question at a time | Skip: Friday's rounds ask the whole frontier | |
| 3 | mattpocock/skills#1410 | **New:** `pairing` | A live pairing mode | Keep | issue "Build `matt-pairing`" |

- **Change** says what changed in plain words. **Ruling** carries the reason for a Skip or an Adapt.
- **Where it lands** names the Friday file and commit, or the issue that builds it.
- Plumbing is a count under the table, not rows.
- The table comes first. Below it go Emil's section, the commands to run after merging (see [after it merges](#after-it-merges)), and the commit read up to for each upstream.

### A new piece ruled Keep

The check doesn't build the copy. It opens an issue, "Build `<name>`", linked from the row, which goes through `/friday` like any job and starts with `scripts/copy`. If Somya drops the row, resuming closes the issue.

## Emil's section

Emil's skills are used in place and update when Somya reinstalls them (ADR-0002). Their changes take effect at once, so this section has nothing to adopt. It checks that what Friday says about each changed skill still holds.

### The snapshot

- **`~/.friday/emil-snapshot/`** holds the last install the manifest describes, in both folders. It is the one exception to ADR-0002's "never copied". It lives outside every repo, is never pushed, and is never read by a skill, only diffed by `scripts/list`.
- **`scripts/friday setup` keeps it current:** each run copies in every installed file whose hash matches the manifest. After a reinstall, the changed files no longer match, so the snapshot keeps their old text until the check's PR merges and the next setup run takes the new text.
- The first setup run after `upstreams.json` is built takes the first snapshot.

### Steps

1. **Hash.** `scripts/list` hashes every file in each folder of each skill folder, skipping `notEmil`, and compares the hashes with the manifest. If nothing changed, the section says "unchanged since `<checkedAt>`", and nothing else runs for Emil.
2. **Diff.** Each changed file is diffed against the snapshot. A new skill or file has no old text and is read whole.
3. **Check Friday's claims.** For each changed skill, the session reads the diff against everything Friday says about that skill:
   - its row and reason in the [rulings](skill-rulings.md#emil-kowalski-44);
   - every Friday skill and spec that names it, found by searching;
   - the paths Friday reads;
   - whether its frontmatter flags still allow how Friday reaches it, such as a called skill that turned user-only.

   With more changed skills than the session can read, Sonnet readers each take some, as above.
4. **Rule.** One row per skill:
   - **Adopt:** Friday's text still holds, so nothing changes;
   - **Adapt:** Friday's text is edited to match, in its own commit;
   - **Cut:** the change makes the skill unfit, so it goes off;
   - **a new skill:** Keep, with how it is reached, or Cut;
   - **a missing skill:** what breaks, and the fix.
5. **Update the manifest** with the new hashes, flags and `reached` values, in the same PR.

### After it merges

When the PR changed a `reached` value or added a skill, its description ends with the commands for Somya to run, since agents can't run `scripts/friday`:

```
! scripts/friday setup
! scripts/friday on <path>        one line per switched-on project
```

- `setup` rewrites Codex's `[[skills.config]]` and takes the new snapshot.
- A rerun of `on` rewrites the project's `skillOverrides` from the manifest ([`switch-on.md`](switch-on.md)).
- A project Somya misses shows in the health report as `needs-you`, with its command.
- Changes to the `matt-`, `pstack-` and `friday-` skills need no command: the plugin updates itself ([`machine-setup.md`](machine-setup.md#how-friday-updates-arrive)).

### How a reinstall gets noticed

The health check that `scripts/friday setup` runs compares Emil's files with the manifest in both folders ([`machine-setup.md`](machine-setup.md#what-it-only-checks)):

- **`fail`**, which stops Fleets and Unattended runs: a skill reached as called or read is missing, a path Friday reads is missing, or a flag changed so that Friday can no longer reach a skill the way the manifest says.
- **`needs-you`**, one line in `/friday`, blocking nothing: any changed file, a new skill folder, or another flag change. It says: "Emil's skills changed: say 'check the upstreams' in Friday's repo."

## Where Emil's skills reach Codex

- **Today, through `~/.codex/skills`.** Emil's installer wrote real folders there. Codex reads it as a "deprecated user skills location … kept for backward compatibility", alongside `~/.agents/skills`.
- **If a Codex version stops reading `~/.codex/skills`:** setup's per-version Codex check finds it ([`machine-setup.md`](machine-setup.md#after-upgrading-codex)). Setup then links each of Emil's skills as `~/.agents/skills/<name>` → `~/.codex/skills/<name>`, rewrites `[[skills.config]]` if it names skills by path, and says so in the report. A symlink isn't a copy, so ADR-0002 holds.
- **Until then nothing is linked,** in case Codex would list each skill twice.
- **The import cleanup** still deletes the ChatGPT app's rewritten copies in `~/.agents/skills`, and never deletes a symlink.

## Checks to run before relying on this

- Claude Code honours `model: opus` in a skill's frontmatter for the session running it.
- Codex follows a symlinked skill folder in `~/.agents/skills`, and how `[[skills.config]]` names a skill (by name or by path).
- `skills-ref validate`, or Claude Code and Codex, accept the plain-string `metadata` keys.
- `gh api repos/<owner>/<repo>/commits/<sha>/pulls` finds the merged PR for every commit `scripts/list` reads; pstack's merge commits name their PRs.

## Facts found while deciding

- **Agent Skills spec:** `metadata` is "a map from string keys to string values". Matt's own `pr` nests `metadata.credits` as a map, and both tools load it fine. Plain strings buy conformance and simpler parsing, not a fix for a breakage.
- **Emil's skills on this machine (2026-11-17):**
  - 43 real folders in each of `~/.claude/skills` and `~/.codex/skills`, 88 files, about 850 KB in all.
  - Codex's copies match the Claude Code ones except for one extra `agents/openai.yaml` each.
  - `~/.agents/skills` holds the ChatGPT app's import of `~/.claude/skills`, with `SKILL.md` rewritten on 10-14.
  - `~/.codex/skills` also holds `web-animation-design` (2026-05-02), an older Emil skill Friday hadn't ruled on, now Cut ([rulings](skill-rulings.md#emil-kowalski-44)).
  - No version or install record.
- **Codex 0.163.0** reads `$HOME/.agents/skills` and keeps `$CODEX_HOME/skills` for backward compatibility. No removal date was found ([Codex commit](https://forge.lthn.ai/core/core-agent-ide/commit/e24058b7a872054e3e76f9301d64eccccb75811d), [forum](https://community.openai.com/t/local-skills-in-agents-skills-are-no-longer-discovered-in-new-codex-sessions/1379522); secondary sources).
- **pstack's `why/references/epistemics.md`** exists at `88d4751` and is gone by `bf0c7cd`. That is why `friday-research`'s pstack path is pinned.
- **Since the judged versions:** pstack has one commit under `pstack/` ([#1249](https://github.com/cursor/plugins/pull/1249), shorter skill texts, a `worker.md`, Opus-first routing), and Matt has none. That is the first check's work.
- **Friday's repo is squash-only,** and the squash commit's message is the PR description ([`switch-on.md`](switch-on.md)).

## Handed on

- **[Which recurring jobs does Friday run, on which mechanism, and what does the weekly sweep do?](https://github.com/somyanath/friday/issues/35):** whether a weekly reminder to run the Upstream check runs, and how often the health check runs, which is how a reinstall gets noticed.
- **[How does Friday prove its skills trigger when they should and improve results?](https://github.com/somyanath/friday/issues/34):** when the worth test must also pass evals.
