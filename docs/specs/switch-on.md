# Switch-on

**Status:** decided (2026-11-17) in [What do the switch-on playbook and the machine setup script do, step by step?](https://github.com/somyanath/friday/issues/29). Changed (2026-11-25) in [How do Fleet dispatch and friday-unattended-run start, track and finish jobs?](https://github.com/somyanath/friday/issues/26): the settings block gains `modelSettings` and `statusLine`. Nothing here is built yet. The machine half is in [`machine-setup.md`](machine-setup.md).

**What it is:** how a repo becomes a Friday project, how it pauses, and how it leaves. It has two halves, because the steps need two different actors:

- **`scripts/friday on <folder>`**, which Somya runs, as Somya's own GitHub login, from a session in Friday's repo. It does every mechanical step, including the GitHub admin ones the Agent account can't do.
- **`friday-switch-on`**, a Playbook that the first session in the project runs. It does the steps that need judgement: the Rule conflict scan, the Pause paths, and the offers.

**Already decided elsewhere:**

- One `friday` plugin, opt-in per project through a block in the gitignored `.claude/settings.local.json`; project rules always win, and Somya hears of a Rule conflict first (ADR-0006, [#17](https://github.com/somyanath/friday/issues/17)).
- The Agent account, the ruleset, `CODEOWNERS` for Pause paths, Friday's private App and the merge hook (ADR-0007, [#19](https://github.com/somyanath/friday/issues/19)).
- Friday's own repo is switched on at attended, for good ([#11](https://github.com/somyanath/friday/issues/11)), and takes PRs with a Verdict GitHub doesn't require ([#24](https://github.com/somyanath/friday/issues/24)).

## Where the commands run

- **Every command runs from a session in Friday's repo,** with `!`, and takes the project's folder as an argument:

  ```
  ! scripts/friday on ~/code/clients/2026/portfolio/monorepo-portfolio
  ! scripts/friday off ~/code/clients/2026/portfolio/monorepo-portfolio
  ```

- **Nothing is installed on PATH.** These commands run rarely (once per project, and `off` almost never), so a command on PATH would save one session switch and add one more thing to install.
- **Any folder inside the repo works.** The script finds the repo root with git, and resolves a worktree to its main checkout, because Claude Code reads `.claude/settings.local.json` from there in every worktree.
- **Paths with spaces need quotes,** with `~` outside them (`~/"My Projects"/portfolio`) or `"$HOME/My Projects/portfolio"`.
- **It ends by naming the repo it acted on,** such as `somyanath/monorepo-portfolio`.
- **`/friday` in a project that isn't switched on prints the exact command,** with that project's path filled in, for Somya to run in Friday's repo.
- **Agents are denied running it** by a managed deny rule ([`machine-setup.md`](machine-setup.md#managed-settings)). Somya's `!` commands aren't agent tool calls.
- **Output follows the Commands note:** JSON on stdout, one readable line per step for Somya, errors that say what to do instead, and `--dry-run` on `off`, which deletes the block.

## `scripts/friday on <folder>`

Safe to rerun: on a project that is already on, it applies only what's missing and reports the rest as `ok`. The one exception is `skillOverrides`, which every run rewrites from the Reached values, so a changed Emil Ruling reaches the project ([#30](https://github.com/somyanath/friday/issues/30)).

### Preflight

It stops, with a message saying what to do, when any of these fail:

1. The folder is inside a git repo with a GitHub remote.
2. Somya's own login is an admin of that repo.
3. The machine is ready: the Agent account's `gh` config works, the App is registered and installed on all repositories, and managed settings are installed. These are run live, not read from the last health report.
4. The repo allows squash merges. A repo that has turned them off has a Rule conflict, which Somya settles before switching on.

### Each GitHub call picks its login

- **Somya's own login** (`GH_CONFIG_DIR` and every `GIT_CONFIG_*` variable unset) does the admin steps.
- **The Agent account's login** (`GH_CONFIG_DIR=~/.friday/gh-agent`) only accepts its invite.
- So the script does the same thing whichever session runs it, including a session in a Friday project, whose environment points `gh` at the Agent account.

### Steps

1. **The settings block,** merged into `.claude/settings.local.json`. Somya's own keys there are kept, never replaced.

   ```json
   {
     "enabledPlugins": {
       "friday@friday": true,
       "mattpocock-skills@mattpocock": false
     },
     "skillOverrides": { "<each Emil skill>": "name-only | user-invocable-only | off" },
     "env": {
       "GH_CONFIG_DIR": "<home>/.friday/gh-agent",
       "GIT_CONFIG_COUNT": "4",
       "GIT_CONFIG_KEY_0": "credential.https://github.com.helper",
       "GIT_CONFIG_VALUE_0": "",
       "GIT_CONFIG_KEY_1": "credential.https://github.com.helper",
       "GIT_CONFIG_VALUE_1": "!gh auth git-credential",
       "GIT_CONFIG_KEY_2": "url.https://github.com/.pushInsteadOf",
       "GIT_CONFIG_VALUE_2": "git@github.com:",
       "GIT_CONFIG_KEY_3": "url.https://github.com/.pushInsteadOf",
       "GIT_CONFIG_VALUE_3": "ssh://git@github.com/"
     },
     "permissions": {
       "disableBypassPermissionsMode": "disable",
       "deny": ["force-push forms", "push to the default branch", "gh pr merge --admin", "gh auth", "--no-verify"]
     },
     "modelSettings": {
       "claude-opus-5-5": { "effortLevel": "xhigh" },
       "claude-sonnet-5-5": { "effortLevel": "high" }
     },
     "statusLine": { "type": "command", "command": "<Friday checkout>/scripts/statusline" }
   }
   ```

   - **Matt's plugin goes off once the `matt-` copies are built,** so no skill exists twice. Until then the script leaves it on, and the health report says so. Matt's plugin stays on everywhere that isn't a Friday project.
   - **`skillOverrides`** comes from the Reached values: the [skill rulings](skill-rulings.md#how-to-read-the-tables)' column until `upstreams.json` is built, then its `emil` entry ([`friday-upstream-check.md`](friday-upstream-check.md#the-record-upstreamsjson)). Called is `name-only`, Somya is `user-invocable-only`, off is `off`. Friday's own key, so rewriting it never touches Somya's.
   - **The `GIT_CONFIG_*` variables send agents' `git push` through the Agent account.** This machine's own credential helper is `osxkeychain` (in `/usr/local/etc/gitconfig`), which hands git Somya's saved login whatever `GH_CONFIG_DIR` says. The empty value resets the helper list, `gh auth git-credential` then follows `GH_CONFIG_DIR`, and the two `pushInsteadOf` lines send SSH remotes over HTTPS for pushes, so Somya's SSH key isn't used either. They live in the block, so they reach agent sessions only, and Somya's own terminal is untouched.
   - The deny rules are a second net for the simple forms; the merge hook does the real checking ([#19](https://github.com/somyanath/friday/issues/19)).
   - **`modelSettings`** holds the effort levels: every Opus step at `xhigh`, and Sonnet at `high`. It outranks Somya's user settings, so switching models with `/model` lands on the right level ([`fleet-dispatch.md`](fleet-dispatch.md#the-settings-block-holds-the-levels)). Friday's own keys, rewritten without touching Somya's.
   - **`statusLine`** points at Friday's `scripts/statusline`. It saves Claude's 5-hour and weekly percentages for the usage log, then runs Somya's own status line command with the same input, so what Somya sees doesn't change ([`fleet-dispatch.md`](fleet-dispatch.md#reading-claudes-meter)).
2. **Local exclusions:** `.git/info/exclude` gains Superset's local config and `.claude/worktrees/`, so nothing of Friday is committed by accident.
3. **Superset's local config** for the project: the setup script (the workspace's block of 10 ports, the `.env` copy from the main checkout, dependency install, and `npm ci` in `.agents/` when Playwright sits there), teardown and run (ADR-0003).
4. **The Agent account:** invited with write access, never admin, then the script accepts the invite as the Agent account.
5. **Labels,** created when missing. Existing labels are never renamed or deleted.
   - `ui-work` and `non-ui-work` ([#19](https://github.com/somyanath/friday/issues/19));
   - `stuck` ([#23](https://github.com/somyanath/friday/issues/23));
   - `contested` ([#24](https://github.com/somyanath/friday/issues/24));
   - `wayfinder:map`, `wayfinder:research`, `wayfinder:prototype`, `wayfinder:grilling`, `wayfinder:task`.
   - No triage labels: `triage` is cut.
6. **Repo settings:**
   - the squash commit title is the PR title and its message is the PR description, since the PR becomes the commit on `main` ([#23](https://github.com/somyanath/friday/issues/23));
   - head branches are deleted after merging.
7. **The `agent-gates` ruleset,** only where the repo can have rulesets (public, or a paid plan). It sits **beside** any ruleset or branch protection the project already has, which Friday never edits.
   - Target: the default branch.
   - A PR is required, with 0 approvals but review from code owners, and stale approvals dismissed on push. Squash is the only merge method.
   - Required checks: the project's CI, tied to GitHub Actions, and `verdict`, tied to Friday's App. The CI check names are read from the check runs on the default branch's latest commit; a project with no CI requires only `verdict`.
   - Branches must be up to date before merging.
   - Force-pushes and deletion are blocked, and history is linear.
   - Bypass: repository admins, on pull requests only.
   - The name names nothing of Friday, because public repos show it.
8. **The Project record's skeleton,** in the Friday checkout under `projects/<owner>/<repo>/`:
   - the Autonomy file, at `attended`. The script writes it because agents are denied writing any Autonomy file, from every repo ([`machine-setup.md`](machine-setup.md#managed-settings));
   - the record's notes, holding the local folder, whether the repo got `agent-gates` or the private path, and "switch-on not finished";
   - a copy of the project's other rulesets and branch protection, for the Rule conflict scan. Reading branch protection needs admin, which the Agent account lacks, so the script saves it as Somya. Rerunning `scripts/friday on` refreshes the copy.
9. **The report:** what it did, the two PRs Somya will be asked to merge, and "start a session in the project to finish switching on".

### A private repo on GitHub Free

GitHub gives it no rulesets and no code-owner review, so GitHub holds no gate there. It takes the model [#24](https://github.com/somyanath/friday/issues/24) set for Friday's own repo:

- no `agent-gates` and no `CODEOWNERS` PR;
- the Verdict is posted but can't be required, and the merge hook checks for `verdict` ✓, then asks Somya;
- the project stays at **attended** for as long as it stays private on Free.

## `friday-switch-on`: the first session

A Playbook in the plugin, with `disable-model-invocation: true` like every Playbook (ADR-0009).

### How it starts

- **Friday's SessionStart hook** sees a Project record whose notes say "switch-on not finished" and adds one line to the session: switch-on isn't finished here, and `/friday` finishes it first.
- **`/friday`'s checks before routing** run `friday-switch-on` before any task while switch-on is unfinished. Somya may also type `/friday:friday-switch-on`.
- This replaces [#17](https://github.com/somyanath/friday/issues/17)'s "the first session finds no Project record", because the script now creates the record.

### Steps

1. **Scan for Rule conflicts** and report them to Somya ([#17](https://github.com/somyanath/friday/issues/17), ADR-0006).
   - It reads the project's `CLAUDE.md`, `AGENTS.md`, `.claude/rules/`, committed `.claude/settings.json`, hooks, CI and any existing `CODEOWNERS`, plus the script's copy of the other rulesets and branch protection.
   - **Another ruleset's stricter rules bind agents too,** because GitHub applies every ruleset and "the most restrictive version of the rule applies". Each one is reported with what it blocks:
     - required approvals: the Agent account can't approve its own PRs, so Non-UI work can't merge unattended;
     - signed commits: agents' commits aren't signed, and these "can block a squash merge";
     - a merge method other than squash: no method would pass, so nothing merges;
     - a required check that agents' branches never trigger.
   - Each conflict is written to the Project record with the rule, the Friday step it stops or changes, and what happens instead. A conflict that caps the Autonomy level says so.
   - A fingerprint of the files read is stored too. When it changes, the scan reruns at the start of the next session ([#17](https://github.com/somyanath/friday/issues/17)).
2. **Propose the Pause paths as a `CODEOWNERS` PR.**
   - Paths in four groups: what a user sees, migrations, deploy config, and CI and check config. Plus `CODEOWNERS` itself and `.github/`. Every entry is owned by Somya ([#19](https://github.com/somyanath/friday/issues/19)).
   - An existing `CODEOWNERS` is added to, never rewritten: no owner is removed.
   - Somya sees the list before the PR opens.
   - It goes through `friday-pr` like any PR, with `skip: Verdict (bootstrap PR, changes no app code)`. It touches a Pause path, so it carries `ui-work` and no agent can merge it.
3. **Offer the Verification skill** if the project has an app that runs. `pstack-create-verification-skill` makes it as its own PR, which Somya reviews before any work relies on it (ADR-0006). With no app yet, it's skipped, and `/friday` makes one the first time work needs a Live check.
4. **Offer the Design language** if the project has design tokens and no Design language, using `emil-design-system-docs`, for Somya to sign off or decline ([design skill](design-skill.md#projects-whose-ui-predates-friday)).
5. **Mark switch-on finished** in the Project record, and tell Somya what's left for them: merge the two PRs, and decide any Rule conflict that needs them.

Friday writes **no `docs/agents/`** and never edits a project's `CLAUDE.md` or `AGENTS.md`. The `matt-` copies carry GitHub's issue conventions, including the wayfinding sub-issue and dependency steps, themselves. Matt's domain skill already checks for itself whether a `GLOSSARY-MAP.md` exists, and `triage`, the one skill that needed label mapping, is cut. A project's `GLOSSARY.md` and `docs/adr/` stay the project's own, written when they're used.

### The two bootstrap PRs

- **The `CODEOWNERS` PR and the Verification skill PR are the only PRs Somya merges with admin bypass.**
  - `agent-gates` is set first, so nothing reaches `main` unguarded in between.
  - The `CODEOWNERS` PR can't get a code-owner review before `CODEOWNERS` exists, and the Verification skill PR can't rely on a Live check that isn't on `main` yet.
  - Somya reviews both anyway.
- After both merge, every PR needs `verdict`, and Pause paths need Somya's review.

## What lands where

| Where | What |
|---|---|
| **The project, gitignored or excluded** | the settings block in `.claude/settings.local.json`, the `.git/info/exclude` lines, Superset's local config |
| **The project, committed through a PR** | `CODEOWNERS`, the Verification skill, and the Design language if Somya accepts it. None of them names Friday. |
| **The project on GitHub** | the Agent account as a collaborator, the labels, the squash and branch settings, `agent-gates` |
| **Friday's repo** | the Project record: the Autonomy file, the notes, the Rule conflicts and their fingerprint, and later the Surfaces and Gate records |

## Friday's own repo

Private on GitHub Free and fixed at attended, so it takes the private path.

- **Applies:**
  - the settings block;
  - the Agent account, which opens its PRs ([#24](https://github.com/somyanath/friday/issues/24));
  - the labels above plus `retro:sighting` and `retro:preference` ([#32](https://github.com/somyanath/friday/issues/32));
  - the squash and branch settings;
  - its own Project record.
- **Skipped:** `agent-gates`, `CODEOWNERS` (GitHub doesn't enforce code owners on a private Free repo), the Verification skill (no app yet), and the Design language offer.
- **Waits for the `matt-` copies:** Matt's plugin going off here. Until then this map runs on Matt's installed skills, which read this repo's `docs/agents/` and the "Agent skills" block in `AGENTS.md`. The PR that turns Matt's plugin off here also deletes both.

## `scripts/friday off <folder>`: pausing

- **Removes the settings block's keys,** keeping any of Somya's own keys in the file. `--dry-run` shows the keys first.
- **Keeps everything else:** the Project record, `agent-gates`, the Agent account, the labels and the committed files.
- **The merge hook keeps acting in the repo,** because it keys on the Project record, not the plugin switch. A paused project is still guarded, even if something flips the switch.
- With `agent-gates` still requiring `verdict`, Somya merges their own PRs with admin bypass while Friday is off.
- `scripts/friday on <folder>` turns it back on, and finds everything else already in place.

## Leaving Friday for good

There's no command for leaving, because for a solo setup it's rare: a finished project can stay switched on, since nothing runs while it's idle. The real case is someone else joining, whose PRs would need a `verdict` only Friday posts. To leave:

1. `scripts/friday off <folder>`.
2. Delete the `agent-gates` ruleset (Settings → Rules → Rulesets).
3. Remove the Agent account from the repo's collaborators.
4. Move `projects/<owner>/<repo>/` to `projects/archive/<owner>/<repo>/` in Friday's repo. The merge hook and the health report ignore `archive/`.
5. Keep or delete, as the project likes: the labels, `CODEOWNERS`, the Verification skill and Superset's config. They are the project's own by now.
6. The App needs nothing: it is installed on all repositories and posts nothing unless Friday runs.

If Somya leaves twice, a Retro may propose turning this list into a command (Sightings, [`friday-retro`](friday-retro.md)).

## Checks to run before relying on this

- `GIT_CONFIG_*` from the block reaches every git call in an agent session, Superset's and background sessions included, and a push from one shows up on GitHub as the Agent account.
- Somya's admin bypass in `agent-gates` lets the bootstrap PRs through when a project's own ruleset also applies. The rulesets page doesn't say whether one ruleset's bypass reaches another's rules.
- Two rulesets with different required merge methods block every merge, as the "most restrictive" rule suggests.
- A classic token with `repo` scope can accept a repository invitation for the Agent account.

## Facts found while deciding

- **Friday's repo was public from 2026-10-13, the day it was created, until Somya made it private on 2026-11-17.** GitHub's events show one `PublicEvent`, on 2026-10-13. It had 0 forks, stars and watchers. While public, listing its rulesets returned `[]`; private again, it returns 403: "Upgrade to GitHub Pro or make this repository public to enable this feature."
- **GitHub rulesets** ([about rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets), read 2026-11-17):
  - "Rulesets are available in public repositories with GitHub Free and GitHub Free for organizations, and in public and private repositories with GitHub Pro, GitHub Team, and GitHub Enterprise Cloud."
  - "A ruleset does not have a priority. Instead, if multiple rulesets target the same branch or tag in a repository, the rules in each of these rulesets are aggregated. If the same rule is defined in different ways across the aggregated rulesets, the most restrictive version of the rule applies." Classic branch protection rules aggregate the same way.
  - Organisation-wide rulesets are "for customers on GitHub Team or GitHub Enterprise plans" ([organisation rulesets](https://docs.github.com/en/organizations/managing-organization-settings/creating-rulesets-for-repositories-in-your-organization)), so a free organisation for Somya's projects would save only the invite step.
  - With signed commits required, "unsigned commits on the head branch can block a squash merge, even though GitHub would sign the final squash commit" ([available rules](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets)).
- **This machine's git** (2026-11-16): the credential helper is `osxkeychain`, set in `/usr/local/etc/gitconfig`; no `GH_TOKEN` or `GITHUB_TOKEN` is set; there are no `url.*` rewrites; Friday's remote is HTTPS; `~/.ssh` holds keys.
- **`monorepo-portfolio`** has no rulesets and no branch protection (2026-11-16).

## Handed on

- **[How does work carry across sessions, and does Friday need a memory store?](https://github.com/somyanath/friday/issues/31):** how Project record changes are committed to Friday's repo: the script's skeleton, the session's Rule conflicts and fingerprint, and later the Gate records.
- **Build order (map fog):** switching on Friday's own repo, and turning Matt's plugin off there, wait for the scripts and the `matt-` copies.
