# Machine setup

**Status:** decided (2026-11-17) in [What do the switch-on playbook and the machine setup script do, step by step?](https://github.com/somyanath/friday/issues/29). Changed (2026-11-19) in [Should a Verdict's blocking findings need a run that proves them, and do problems already on the base block a PR?](https://github.com/somyanath/friday/issues/37): the read list for Sol's Verdict calls, and the smoke check's wall tests. Changed (2026-11-25) in [How do Fleet dispatch and friday-unattended-run start, track and finish jobs?](https://github.com/somyanath/friday/issues/26): the `trails/` and `usage/` folders, the check on `CLAUDE_CODE_EFFORT_LEVEL`, and the smoke check's usage read. Nothing here is built yet. The per-project half is in [`switch-on.md`](switch-on.md).

**What it is:** everything a Mac needs before any project can be switched on, kept in two pieces:

- **`scripts/friday wizard`**, run once, walks Somya through the account steps only Somya can do. It is made with `matt-wizard`, so no secret passes through the chat.
- **`scripts/friday setup`**, safe to rerun, applies whatever is missing and writes the **health report**. With `--check` it changes nothing, so a scheduled job can run it.

**Already decided elsewhere:** the install route and the first list of steps ([#17](https://github.com/somyanath/friday/issues/17)), the managed settings, Superset and Codex rules ([#19](https://github.com/somyanath/friday/issues/19)), Codex's upgrade step ([#14](https://github.com/somyanath/friday/issues/14)), Chrome and Playwright's ffmpeg ([#22](https://github.com/somyanath/friday/issues/22)), gh 2.99 ([#23](https://github.com/somyanath/friday/issues/23)), and the App and its key ([#24](https://github.com/somyanath/friday/issues/24)).

## Where it runs

- **Everything lives in Friday's repo under `scripts/`,** not in the plugin, because `setup` is what installs the plugin. One script, `scripts/friday`, has the subcommands `wizard`, `setup`, `on` and `off`.
- **Nothing goes on PATH.** Somya runs it from a session in Friday's repo with `!`, or from a plain terminal in the checkout.
- **Two runs need a plain terminal** (Terminal or Warp, outside Claude):
  - **`scripts/friday wizard`,** because it asks questions and has Somya paste the Agent account's token, which only a real terminal can take.
  - **The first `scripts/friday setup`,** and any later run that reinstalls managed settings, because writing to `/Library/Application Support/ClaudeCode/` asks for Somya's Mac password. From `!`, that step reports `needs-you` with this instruction instead.
- **Every GitHub call picks its login explicitly,** Somya's own or the Agent account's, so the script behaves the same in any session.
- **Agents are denied running it** (see [Managed settings](#managed-settings)).
- **Output follows the Commands note:** JSON on stdout, one readable line per check for Somya, errors that say what to do instead. `setup` takes `--dry-run`, because the import cleanup deletes files. The wizard is exempt from the JSON rule, as `matt-wizard`'s scripts are.

## `scripts/friday wizard`: once per machine

1. **The Agent account.** Create a GitHub account with its own email, turn on 2FA, and keep its recovery codes in Somya's password manager. GitHub allows "no more than one free machine account in addition to your free Personal Account".
2. **Its token.** Classic, `repo` scope only, one-year expiry, with no `workflow` scope ([#19](https://github.com/somyanath/friday/issues/19)). The wizard reads it from a hidden prompt and signs `gh` in with it under `GH_CONFIG_DIR=~/.friday/gh-agent`, so it never appears in shell history or the chat.
3. **Friday's App,** registered on Somya's account:
   - permissions: Checks (read and write) and Metadata (read), nothing else;
   - no webhook;
   - installable only on this account;
   - installed on **All repositories**, so a project needs no App step at switch-on, and repos made later are covered;
   - named with nothing of Friday, because public repos show the App's name beside its `verdict` check.
4. **Its private key.** Generate it, store it as a Keychain item, then delete the downloaded `.pem`. The wizard records the App id, the installation id and the Keychain item's name, none of them secret, in `~/.friday/app.json`.
5. **Ends with:** "Now run `scripts/friday setup` in this terminal."

## `scripts/friday setup`

Each step reports `ok` (already right), `fixed` (it just set it), `needs-you` (Somya must act, with the exact command or clicks) or `fail` (something is broken, with what to do).

### What it applies

1. **Folders:** `~/.friday/` with `gh-agent/`, `gates/`, `verdicts/`, `trails/`, `usage/` and `watch/` ([`fleet-dispatch.md`](fleet-dispatch.md)).
2. **Claude Code, user scope:**
   - Friday's marketplace, from GitHub `somyanath/friday`, with auto-update on ([how](#how-friday-updates-arrive)) and the `friday` plugin **off** at user scope, since projects switch it on one by one ([#17](https://github.com/somyanath/friday/issues/17));
   - `FRIDAY_CHECKOUT` in the user settings' `env`, pointing at this checkout, which is how sessions find the Project records.
3. **Managed settings** (`/Library/Application Support/ClaudeCode/managed-settings.json`, needs the Mac password). See [Managed settings](#managed-settings).
4. **Codex.** It sets only the keys it owns in `~/.codex/config.toml`:
   - Friday's marketplace, with the `friday` plugin on and Matt's plugin off ([#17](https://github.com/somyanath/friday/issues/17)). Codex is only called from Friday sessions, so this is safe at user scope;
   - `project_doc_fallback_filenames = ["CLAUDE.md"]`;
   - the ChatGPT app's import sync off (`external-agent-import-sync-enabled = false`);
   - **`[[skills.config]]` for Emil's skills**, generated from the Reached values (the [skill rulings](skill-rulings.md#how-to-read-the-tables)' column until `upstreams.json` is built, then its `emil` entry, [#30](https://github.com/somyanath/friday/issues/30)): called is on, and read, Somya and off are `enabled = false`. That includes `web-animation-design`, which is only in `~/.codex/skills`. This is per machine, not per project, because Codex reads `[[skills.config]]` only from user config, profiles and `-c` flags ([#17](https://github.com/somyanath/friday/issues/17));
   - the rules file `~/.codex/rules/friday.rules`, marking `git push`, `gh` and `curl` to GitHub as forbidden ([#19](https://github.com/somyanath/friday/issues/19));
   - **outside `config.toml`,** `~/.friday/verdict-reads.json`: the folders inside the home folder that Sol's Verdict calls may read, which are this Mac's tool folders, such as `~/.nvm` where Node lives, and `~/.gitconfig`. The Verdict command passes them in its permission profile, because its calls ignore `config.toml` ([`friday-review`](friday-review.md#where-sols-runs-happen), [#37](https://github.com/somyanath/friday/issues/37)). Setup writes what it finds, and Somya can add a folder a project's tools need.
5. **The import cleanup** in `~/.agents/skills`, with `--dry-run` first:
   - It deletes only the copies the ChatGPT app's import made: an entry whose name matches one in `~/.claude/skills` and whose text matches it once the import's "CLAUDE.md"→"AGENTS.md" rewrite is undone. It never deletes a symlink, so the links to Emil's Codex folders below survive.
   - It never touches Superset's managed skills (`superset` and `superset-*`), or anything else that doesn't match.
   - It removes any untracked `AGENTS.md` the import wrote into a repo that Somya didn't write, after listing it ([#17](https://github.com/somyanath/friday/issues/17)).
6. **Codex's quarantine flag.** It clears `com.apple.quarantine` from the installed version's `…/Caskroom/codex/<version>/bin/codex-code-mode-host`, that one file only, and says so. Until then every Codex tool call times out ([openai/codex#38816](https://github.com/openai/codex/issues/38816)). Somya runs the script, so auto mode's refusal doesn't apply.
7. **The Codex smoke check,** once per Codex version it hasn't seen (the last one checked is kept in `~/.friday/setup-state.json`), or on request with `--check --codex`. One short `codex exec` run in a throwaway git repo confirms that:
   - the model names Friday uses still answer;
   - the rules file still forbids `git push`;
   - `.git` is still read-only under `--sandbox workspace-write`;
   - a call with network off has no network;
   - **Sol's walls for a Verdict** still hold, using the Verdict command's own flags and profiles ([`friday-review`](friday-review.md#where-sols-runs-happen)):
     - the home folder can't be read, while the folders in `verdict-reads.json` can, and `node` and `git` still run;
     - no MCP tool or connector is loaded;
     - no environment variable reaches a command except `HOME` and `PATH`;
     - through the network proxy, a listed site answers and an unlisted one doesn't;
     - a server started under the app's profile can't read the home folder.

     A failed wall check is `needs-you`. Until it passes, Verdicts run with no network at all, and say so.
   - **the usage read:** `codex app-server` still answers `account/rateLimits/read` with at least one window. A failure is `needs-you`, and the usage log's `codex` column stays blank until it passes ([`fleet-dispatch.md`](fleet-dispatch.md#reading-codexs-meter)).

   For scale, 11 test runs in [#14](https://github.com/somyanath/friday/issues/14) used under 1% of the weekly Codex limit.
8. **Superset:** its Claude command becomes `claude --permission-mode auto` and its Codex preset is switched off ([#19](https://github.com/somyanath/friday/issues/19)). When Superset's per-host store can't be edited safely, this is `needs-you`, with the clicks (Settings → Agents).
9. **Playwright's ffmpeg,** installed when missing (`npx playwright install ffmpeg`, 1.5 MiB into `~/Library/Caches/ms-playwright`), outside Codex's sandbox ([#22](https://github.com/somyanath/friday/issues/22)). It is the one thing setup installs.
10. **Emil's snapshot,** `~/.friday/emil-snapshot/`: every file in Emil's two folders whose hash matches the manifest is copied in, so after a reinstall it still holds the old text for the Upstream check to diff against. It is never pushed and no skill reads it ([`friday-upstream-check.md`](friday-upstream-check.md#the-snapshot), ADR-0002).
11. **Emil's skills in Codex,** only once a Codex version no longer reads `~/.codex/skills`: each one is linked as `~/.agents/skills/<name>` → `~/.codex/skills/<name>`, and `[[skills.config]]` is re-pointed if it names skills by path ([where Emil's skills reach Codex](friday-upstream-check.md#where-emils-skills-reach-codex)).

### What it only checks

- **Apps and versions,** never installed or upgraded by the script. Each missing or old one is `needs-you` with the exact command:
  - gh 2.99 or later, for `gh pr create --attach` ([#23](https://github.com/somyanath/friday/issues/23));
  - Codex from Homebrew's cask, on PATH. Friday never calls the ChatGPT app's own copy ([#14](https://github.com/somyanath/friday/issues/14));
  - Claude Code, Google Chrome and Superset.
- **The global git exclude** covers `.claude/settings.local.json` ([#17](https://github.com/somyanath/friday/issues/17)).
- **The Agent account:**
  - its `gh` config signs in as the Agent account;
  - its token has exactly the `repo` scope;
  - its expiry: `needs-you` within 30 days, `fail` once expired.
- **Somya's own `gh` login** exists and is Somya, for `scripts/friday on`.
- **The App:** the key's Keychain item exists (checked without reading the key), and the installation covers all repositories.
- **Emil's skills,** compared file by file with the manifest's hashes in both `~/.claude/skills` and `~/.codex/skills` ([how a reinstall gets noticed](friday-upstream-check.md#how-a-reinstall-gets-noticed)):
  - `fail` when a skill reached as called or read is missing, a path Friday reads is missing, or a flag changed so that Friday can't reach a skill the way the manifest says;
  - `needs-you` for any changed file, a new skill folder, or another flag change: "Emil's skills changed: say 'check the upstreams' in Friday's repo."
  - Codex 0.163 already calls `$CODEX_HOME/skills` deprecated. A version that stops reading it, with the links in step 11 missing, is `fail`.
- **`CLAUDE_CODE_EFFORT_LEVEL` is unset,** in the shell and in the `env` of every settings file, because it outranks the effort levels in each project's settings block. Set anywhere, it's `needs-you`, naming where ([`fleet-dispatch.md`](fleet-dispatch.md#the-settings-block-holds-the-levels)).
- **Managed settings and the hook script** match the checkout's copies. After a merged change to either, this is `needs-you`: rerun setup in a plain terminal.
- **Each switched-on project** (every Project record outside `projects/archive/`), read-only:
  - the settings block is present, with its keys, its `skillOverrides` match the Reached values, and its `modelSettings` and `statusLine` match the ones `scripts/friday on` writes, or `needs-you` with `! scripts/friday on <path>`;
  - the Agent account has write, not admin;
  - `agent-gates` is present and active, or the project is on the private path;
  - the labels and the squash and branch settings;
  - `CODEOWNERS` is on the default branch, or its PR is still open (`needs-you`);
  - the Rule conflict fingerprint is unchanged, or the next session rescans (`needs-you`).

### What it never touches

- Somya's own `gh` login and token.
- Emil's skill files, in either folder. It only checks them, and copies matching ones into its own snapshot folder (ADR-0002).
- Superset's managed skills.
- Keys it doesn't own: Figma, Warp, other plugins and marketplaces, and the MCP servers in Codex's config, or anything else in Claude Code's settings.
- Any project's files. Projects are `scripts/friday on`'s job.
- Apps: it never installs or upgrades Claude Code, Codex, gh, Chrome or Superset. Upgrading Codex in the middle of a Fleet would break running sessions.
- `allowManagedHooksOnly`, never set: it would switch off Superset's status hooks and git-ai's checkpoints ([#19](https://github.com/somyanath/friday/issues/19)).

## How Friday updates arrive

Decided in [What do Matt's and pstack's changes since the judged versions change in Friday?](https://github.com/somyanath/friday/issues/36), from a pstack docs note ([cursor/plugins#806](https://github.com/cursor/plugins/pull/806)).

- **Friday's plugin has no `version`,** in `plugin.json` or in its marketplace entry, so every commit on `main` is a new version. Claude Code hands out a new copy "only when the plugin's computed version differs", and with a version that is set but not bumped, users "don't receive" new commits ([Claude Code docs](https://code.claude.com/docs/en/plugins/host-marketplace#release-a-new-version)). Somya merges every Friday change, since Friday's repo stays at attended, so a release step would only be one more thing to remember.
- **Auto-update is on** through the entry in [managed settings](#managed-settings). It runs in the background after a session starts. The next session to start loads the new copy, and a running session keeps its version until `/reload-plugins`.
- **Codex** reads the `friday` plugin from its own copy of the marketplace. Whether that copy follows `main` is one of the [checks](#checks-to-run-before-relying-on-this) below.

## Managed settings

Installed by setup, owned by an admin, so no agent can edit or remove them. Any existing keys in the file are kept.

- **The merge hook** (PreToolUse, `"onFailure": "block"`), with its script in an admin-owned folder ([#19](https://github.com/somyanath/friday/issues/19)). Its merge decisions do nothing in a repo without a Project record.
- **Deny rules that hold in every repo,** not only in Friday projects:
  - **Edit and Write on every Project record's Autonomy file** (`$FRIDAY_CHECKOUT/projects/**/autonomy`), and the hook denies Bash commands that write to it. Per-project deny rules weren't enough: an agent in any other repo has no block and no active hook, so it could raise a project's level by editing the checkout.
  - **Edit and Write on the installed plugin's folders** (the marketplace clone and the plugin cache) ([#24](https://github.com/somyanath/friday/issues/24)).
  - **Reading the App's key directly** through `security` ([#24](https://github.com/somyanath/friday/issues/24)). The Verdict command reads it inside its own script.
  - **Running `scripts/friday`,** so agents can't run setup or switch a project on or off.
- **Auto-update for Friday's marketplace:** its `extraKnownMarketplaces` entry carries `"autoUpdate": true`. Claude Code leaves background auto-update off for a marketplace added from GitHub, `marketplace.json` has no field to turn it on, and the only other switch is the `/plugin` menu ([Claude Code docs](https://code.claude.com/docs/en/plugins/host-marketplace#turn-on-auto-update)).
- Bash patterns are a second net, easy to get around on purpose. The threat model accepts that a deliberate agent on Somya's machine can get past local rules, and GitHub is the backstop (ADR-0007).

## The health report

- **`~/.friday/health.json`,** rewritten by every `setup` and `setup --check`:

  ```json
  {
    "ran_at": "2026-11-17T10:00:00+05:30",
    "mode": "check",
    "machine": [
      { "check": "gh-version", "status": "needs-you", "detail": "2.90.0 is below 2.99", "fix": "brew upgrade gh" }
    ],
    "projects": {
      "somyanath/monorepo-portfolio": [
        { "check": "agent-gates", "status": "ok" }
      ]
    }
  }
  ```

- **`/friday` reads it before routing** ([entry command](entry-command.md#checks-before-routing)):
  - any `fail` blocks Fleets and Unattended runs, which depend on Codex, the merge hook and the Agent account, and says why;
  - any other task shows one line and carries on;
  - `needs-you` items only ever show one line;
  - a missing report shows one line asking Somya to run `scripts/friday setup --check`.
- **When it runs on a schedule,** and how old a report may get before `/friday` treats it as missing, belong to the recurring jobs ticket ([#35](https://github.com/somyanath/friday/issues/35)).

## After upgrading Codex

With nothing running:

1. `brew upgrade --cask codex`
2. `! scripts/friday setup`, from a session in Friday's repo.

Seeing a version it hasn't checked, setup:

- clears the new version's quarantine flag;
- re-applies its Codex keys, in case the upgrade or the ChatGPT app changed them (import sync back on is the likeliest);
- reruns the import cleanup;
- confirms Emil's skills are still read from `~/.codex/skills`, and links them from `~/.agents/skills` if not;
- runs the smoke check;
- reports what changed.

Nothing in projects, Claude Code or Superset needs touching: Superset only starts Claude. The ChatGPT app's own Codex may update itself whenever it likes, since Friday never calls it.

## Checks to run before relying on this

- A `!` command can't show a `sudo` password prompt, so managed settings need a plain terminal. If `!` can prompt, that exception goes away.
- Permission deny rules don't apply to Somya's `!` commands, so denying `scripts/friday` stops agents only.
- Codex clones a private Claude-format marketplace with the machine's git credentials ([#17](https://github.com/somyanath/friday/issues/17)). Fallback: symlink Friday's knowledge skills into `~/.agents/skills`.
- Codex refreshes its copy of Friday's marketplace when `main` moves, so Sol reads the same skill text as Claude. Fallback: `setup` refreshes the copy.
- Codex follows a symlinked skill folder in `~/.agents/skills`, and whether `[[skills.config]]` names a skill by name or by path ([#30](https://github.com/somyanath/friday/issues/30)).
- Superset's per-host agent command is stored where a script can edit it safely.
- An App installed on "All repositories" covers repos created after it.
- gh keeps the Agent account's token apart from Somya's when signed in under `GH_CONFIG_DIR`.
- The Agent account token's expiry can be read through the API (the `github-authentication-token-expiration` response header).

## Facts found while deciding

- **This machine, 2026-11-16:**
  - gh 2.90.0; Codex 0.163.0 at `/usr/local/bin/codex`, from Homebrew's cask; Claude Code 2.1.325; Homebrew 7.0.12.
  - No managed settings, no `~/.friday/`, no `~/.codex/rules/`.
  - `~/.config/git/ignore` holds `**/.claude/settings.local.json`.
  - Google Chrome and Superset are installed.
  - `~/Library/Caches/ms-playwright` holds `ffmpeg-1011`, plus `chromium-1243` and `chromium_headless_shell-1243`, which Live checks don't need. Setup doesn't delete them.
  - 0.163.0's `codex-code-mode-host` carries only `com.apple.provenance`, so its quarantine flag is already clear.
  - `~/.agents/skills` has 60 entries: Emil's skills, `notemaker`, `synced` and Superset's managed skills. `~/.codex/config.toml` still has `external-agent-import-sync-enabled = true`, Matt's plugin enabled, and the imported Claude Code marketplaces.
  - Claude Code's user settings have no `env` and no Friday marketplace. Matt's plugin is on at user scope.

## Handed on

- **[Which recurring jobs does Friday run, on which mechanism, and what does the weekly sweep do?](https://github.com/somyanath/friday/issues/35):** when `scripts/friday setup --check` runs, and how old a health report may be before `/friday` treats it as missing. The token reminder can read the report's expiry check.
- **[How do Fleet dispatch and friday-unattended-run start, track and finish jobs?](https://github.com/somyanath/friday/issues/26):** a Fleet or Unattended run doesn't start while the health report has a `fail`. Settled there: `dispatch` reads the report before every session it starts ([`fleet-dispatch.md`](fleet-dispatch.md#dispatch)).
