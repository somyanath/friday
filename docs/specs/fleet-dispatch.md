# Fleet dispatch

**Status:** decided (2026-11-25) in [How do Fleet dispatch and friday-unattended-run start, track and finish jobs?](https://github.com/somyanath/friday/issues/26). Nothing here is built yet.

**What it is:**

- How Friday starts, watches, messages, restarts and closes the sessions of a Fleet, and what model and effort each session runs at.
- Two scripts in `friday-implement/scripts/`, beside `frontier`:
  - `dispatch` starts, messages, restarts and archives a session;
  - `watch` waits on GitHub and Paradev with no model, and wakes the coordinating session when something needs it.
- A third script there, `usage`, reads Claude's and Codex's meters and writes the [usage log](#the-usage-log).
- **Who calls them:**
  - `friday-implement`'s [graph loop](friday-implement.md#graph-loop-graphmd), at every Autonomy level, which includes [`friday-unattended-run`](friday-unattended-run.md);
  - the design skill's Define, by path, the way it already uses `friday-implement`'s PR stage.
- Like every Friday command, each returns JSON and its errors say what to do instead.

**Paradev** is the app ADR-0003 calls Superset. It renamed itself on 2026-10-25. The installed 2.0.10 is still `Superset.app`, and its CLI is still `superset`, with `paradev` as an alias. The old specs keep the old name until the map's readiness pass.

**Built from:**

| Source | Piece | What Friday takes |
|---|---|---|
| ADR-0003 | Paradev hosts Fleets, Claude Code orchestrates | Every Fleet session starts through Paradev's CLI; `claude --bg` stays the written fallback |
| ADR-0012 | One Fleet session and one PR per ticket | A rebase goes back to the ticket's own session, because a branch has one writer |
| pstack | `orchestrate` Supervision rules ([cursor/plugins#1043](https://github.com/cursor/plugins/pull/1043)) | Start with one unit; account for every worker; retry a stalled worker by cause, at most twice; ask the user only for a real decision |
| Matt | `chief-of-staff` (in progress at v1.3.1) | "Protect your context window"; talk to workers "through context pointers", so a brief is `/friday #<ticket>` and a report is a PR link and a state |

## Sessions, models and effort

Every Opus step runs at `xhigh`, sessions and subagents alike. Sonnet runs at `high`, except a Host session, which runs at `medium`.

| Session | Started by | Model | Effort | Where the level comes from |
|---|---|---|---|---|
| Ticket session: builds one ticket to a Ready PR | `dispatch` | Sonnet 5.5 | `high` | `--effort high` |
| Define's Sonnet Variant Builder | `dispatch` | Sonnet 5.5 | `high` | `--effort high` |
| Host session for a Sol Variant: housekeeping and the Live check | `dispatch` | Sonnet 5.5, calling Sol at `high` through `codex exec` | `medium` | `--effort medium` |
| Coordinating session: the graph loop, or an Unattended run | Somya | Sonnet 5.5 | `high` | the project's settings block |
| Any Route Somya starts on Opus: a Surface, planning, `friday-architect`, a Retro, the Upstream check | Somya | Opus 5.5 | `xhigh` | the project's settings block |
| Any Route Somya starts on Sonnet, read-only Routes included | Somya | Sonnet 5.5 | `high` | the project's settings block |
| The blocker-issue subagent ([`friday-unattended-run`](friday-unattended-run.md#a-problem-outside-the-tickets)) | the coordinating session | Opus 5.5 | `xhigh` | the Agent tool's `effort` |
| Every other Opus subagent and `claude -p` call | the step that calls it | Opus 5.5 | `xhigh` | its `effort` field, or `--effort xhigh` |

The other Opus subagents and calls are:
- Discover's four Direction writers;
- Define's Critic and final check for Sol's Variants;
- the Batch Retro's judgment subagent;
- the second Verdict seat on Contested work.

### The settings block holds the levels

`scripts/friday on` writes `modelSettings` into each project's settings block, in the git-ignored `.claude/settings.local.json` ([`switch-on.md`](switch-on.md#steps)):

```json
"modelSettings": {
  "claude-opus-5-5":   { "effortLevel": "xhigh" },
  "claude-sonnet-5-5": { "effortLevel": "high" }
}
```

- **Why a file:** a level then comes with the model. Switching a session with `/model` lands on that model's level, and Somya types nothing for effort.
- **Why this file:**
  - Claude Code reads it from the main checkout in every worktree, so Paradev sessions get it too.
  - It outranks Somya's user settings, and it applies only to Friday projects.
  - The health report already checks the block's keys.
- **What outranks it** (Claude Code 2.1.330):
  1. `CLAUDE_CODE_EFFORT_LEVEL`;
  2. a level picked in the session with `/effort` or the `/model` slider;
  3. `--effort` at launch.

  So `dispatch`'s `--effort` sets the sessions it starts. The health report marks `CLAUDE_CODE_EFFORT_LEVEL` as `needs-you` wherever it's set ([`machine-setup.md`](machine-setup.md#what-it-only-checks)).
- **Subagents** on a different model from their session don't take the session's level, so each Opus subagent and `claude -p` call sets its own, as in the table above.
- **The model itself stays a choice in the terminal.** A settings file holds one `model`, and one project runs both Opus and Sonnet Routes. The Route line names the model and its level, and `/friday` asks for `/model <model>` only when the session is on a different one ([entry command](entry-command.md#session-model)).
- **`/friday` checks the level** from `CLAUDE_EFFORT`, which Claude Code sets in every Bash command to the session's level. It says something only when the level is wrong, asking Somya to type `/effort <level>`.

## `dispatch`

It calls Paradev's CLI by its full path: `~/.paradev/bin/paradev` when that exists, otherwise `~/.superset/bin/superset`. Neither is on PATH. It always passes `--local`, so nothing starts in Paradev's cloud. And it reads `ok` in Paradev's JSON, because the CLI can exit 0 when an agent fails to start.

| Subcommand | Does |
|---|---|
| `start <ticket>` | 1. Reads `~/.friday/health.json`. A `fail` refuses, with the reason in its JSON. A run marks that ticket "not started: health fail" and carries on watching the rest.<br>2. Claims the ticket by assigning it to the Agent account.<br>3. Creates the workspace: `workspaces create --local --project <id> --branch <type>/<issue>-<slug> --skip-branch-prefix --base-branch main`. The project id is the Paradev project for the repo's main checkout.<br>4. Starts the session: `agents create --local --workspace <id> --agent claude --model sonnet --effort high --prompt "/friday #<ticket>"`. |
| `start --host <variant>` and `start --variant <variant>` | Define's Variant sessions, with the design skill's Builder prompt instead of `/friday` ([entry command](entry-command.md#fleet-sessions)). A Host session gets `--effort medium`. |
| `send <ticket> <text>` | Types into the ticket session's terminal with `terminals send --text`. Used for a rebase: `/friday <PR link>`. If the session is gone, it starts a fresh one in the same workspace with that text as the prompt. |
| `restart <ticket>` | Closes the session's terminal and starts the same prompt again in the same workspace. |
| `archive <ticket>` | `workspaces archive`. Paradev has no delete. |

- **No state of its own.** A workspace's branch names its ticket, so Paradev's `snapshot` and GitHub hold everything. The coordinating session never keeps a list that can drift.
- **A restarted or rebasing session carries on without asking.** It's the same `/friday #<ticket>`, and the entry command's "carry on from the open PR?" offer is taken as yes in a Fleet session, since nobody is there to answer ([entry command](entry-command.md#fleet-sessions)).
- **A Sol Variant keeps one Codex session.** The first `codex exec` starts it, and each later step continues it with `codex exec resume <id>`: the Critic rounds' fixes, the image step, the fix after the final check. Resume has no `--sandbox` flag, so the Host sets the sandbox through `-c`. If the check below shows a resumed call leaves `workspace-write`, Define uses a fresh `codex exec` per step with a brief of pointers instead.

## `watch`

The coordinating session starts it as a background command. Claude Code wakes the session when it exits and hands over its output.

- **Every 3 minutes** it reads, with no model:
  - each ticket's PR, checks and labels from GitHub;
  - Paradev's `snapshot`;
  - each working session's screen, with `terminals read`.
- **It exits with one JSON line** on the first event below.
- **The rule:** the coordinating session never ends a turn without `watch` running, unless the run is over.
- **The numbers** (3 minutes, 45, 15) are starting values, revised from the Decision trails.
- **Between runs of `watch`,** it keeps each terminal's last screen and when it last changed in `~/.friday/watch/<project>-<issue>.json`, so restarting the watch doesn't reset the clock.

| Event | How it's seen | What the coordinating session does |
|---|---|---|
| A PR is Ready | GitHub: the [Ready PR](../../GLOSSARY.md) test, and the session's report | Merges by level ([graph loop](friday-implement.md#graph-loop-graphmd)) |
| A PR merged | GitHub | `dispatch archive`, recomputes the frontier, starts what became ready |
| A PR fell behind `main` | GitHub's merge state | `dispatch send <ticket> "/friday <PR link>"` |
| A ticket got `stuck` | The label | Nothing to the session. Its workspace stays for Somya, and tickets that depend on it wait. |
| A session ended with neither a Ready PR nor `stuck` | `snapshot`: no agent running | `dispatch restart`, at most twice per ticket; then `stuck` with "session ended twice without a result" |
| A session is waiting for an answer: a question, or a permission prompt | `snapshot`'s agent state, and the screen | `stuck`, with the question as the reason, because nobody is there to answer |
| A session is hung | Its screen hasn't changed in 45 minutes, and it isn't on the usage-limit screen | Closes it and restarts it; this counts toward the two restarts |
| A session is still on the usage-limit screen 15 minutes after the reset | The screen, and the reset time in `~/.friday/usage/claude.json` | Treated as ended: the same restart |

- **Only working sessions count toward the cap of 3.** A session at Ready or `stuck` is idle and spends nothing. A rebase request to an idle session may go over the cap briefly, because a rebase is short.
- **In Define,** the same session events apply to the four Variant sessions. A Variant's Handoff being written is its "Ready".
- **Each restart, rebase request and `stuck` call** gets a row in the run's Decision trail.

## Usage limits

- **An interactive session waits out the 5-hour reset** and carries on, up to 3 times. It doesn't wait for a weekly limit more than 24 hours away. Paradev's sessions are interactive, and so is the coordinating session.
- **No reserve.** A run may use the whole of Claude's and Codex's limits, because Friday's own work comes first for Somya. Somya uses ChatGPT for anything personal.
- **When the weekly limit stops every session,** the coordinating session included, nothing is lost. The state is on GitHub and in the trails, so `/friday #<spec>` after the reset picks the run up, with a new restate.

## Decision trails

- **Private, kept for good like the Verdict ledger,** in `~/.friday/trails/<project>/`:
  - a ticket's: `<issue>-<slug>.tsv`, kept by its Builder. The Verdict command reads it from there and copies it in for Sol ([`friday-review`](friday-review.md#steps));
  - a run's: `run-<issue>-<date>.tsv`, kept by the coordinating session.
- **Format:** `pstack-decision-trail`'s TSV, one row per decision: `ts`, `phase`, `decision`, `why`, `evidence`, `result`. An example row: `2026-11-20T01:12Z · ticket-41 · restarted the session once · it stopped at a usage limit · agents output · restarted`.
- **Never committed,** because its rows name models and Friday paths, which public files never do.

## The usage log

One line per run, so the caps and effort levels can be set from what runs really cost ("How does parallel work run day to day?").

- **Where:** `~/.friday/usage.tsv`, beside the trails and the ledger. The weekly sweep copies it into Friday's repo, which stays its lasting home ([Which recurring jobs does Friday run…?](https://github.com/somyanath/friday/issues/35)). A run never writes to Friday's repo itself.
- **One line per run:**
  - every Fleet: a graph loop at any level, and each Define;
  - every Unattended run;
  - every Retro.

  A graph's PRs overlap in the same window, so they get no lines of their own. Per-PR cost comes from the Verdict ledger's call counts.
- **Columns:**

  | Column | Holds |
  |---|---|
  | `ts`, `kind`, `project`, `ref` | When it ended; `define`, `graph`, `single` or `retro`; the repo; the spec issue, issue or Surface |
  | `level`, `hours` | The Autonomy level, and how long it ran |
  | `sessions` | Sessions per model and effort, and restarts, such as `sonnet/high:4 sonnet/medium:1 restarts:1` |
  | `counts` | What that kind counts: PRs Ready, merged and `stuck`, and Verdict calls (Sol and Opus) from the ledger; Critic rounds for Define; rows proposed and approved for a Retro ([`friday-retro`](friday-retro.md)) |
  | `claude`, `codex` | Each window before and after, with its reset time, such as `5h 12→64 · 7d 30→41`. A window that reset during the run is marked `reset`, so its difference isn't read as usage. |

- **`usage read`** prints both meters as JSON, each with how old it is. The caller keeps the reading from its start: a run puts it in its trail's first row. **`usage log`** appends the line at the end.

### Reading Claude's meter

- **Only a status line sees it.** Claude Code gives the status line script `rate_limits.five_hour` and `rate_limits.seven_day`, each with `used_percentage` and `resets_at`. This only happens on Pro, Max and Ultra plans, after the session's first reply.
- **The settings block sets `statusLine`** to Friday's `scripts/statusline`, as an absolute path into Friday's checkout:
  1. When `rate_limits` is there, it saves it with the time to `~/.friday/usage/claude.json`.
  2. It runs the `statusLine` command from Somya's user settings with the same input, and prints what that prints, so what Somya sees doesn't change.
- Every session in a Friday project keeps the file fresh, Paradev's included. The numbers are account-wide, so `claude -p` calls such as the Contested seat show up in the next reply's reading.

### Reading Codex's meter

- **The app server answers it.** `codex app-server` is Codex's local background program, the one its desktop app talks to, and it speaks JSON-RPC over stdin.
  - `usage` sends `initialize`, then `account/rateLimits/read`.
  - The reply holds each window's `usedPercent`, `windowDurationMins` and `resetsAt`.
- **On 2026-11-25 it answered in 0.8 seconds:** plan `plus`, one window of 10,080 minutes (a week) at 0%, and no 5-hour window. So the line logs whatever windows come back, labelled by length.
- **Never the other method.** The same server has `account/rateLimitResetCredit/consume`, which spends one of the account's limit-reset credits (2 on that date). `usage` sends only `initialize` and the read.
- **It's marked experimental.** The Codex smoke check gains one check that the read still returns a window ([`machine-setup.md`](machine-setup.md#what-it-applies)). Until it passes, the `codex` column is blank and says why.

## Checks to run before relying on this

ADR-0003's test, widened. One session:
- starts three or four workspaces through `dispatch` and reads them back;
- confirms `ok` is false in the JSON when an agent fails to start;
- confirms that a Paradev session at the 5-hour limit waits and carries on after the reset, and records what the usage-limit screen says, for `watch`;
- confirms what `workspaces archive` leaves on disk, for the weekly sweep;
- confirms that `terminals send` reaches an idle Claude Code session as a new prompt.

Also:
- a resumed `codex exec resume` call stays in `workspace-write` with the sandbox set through `-c`;
- `statusLine` in `.claude/settings.local.json` wins over the user's, and the chained output shows;
- `modelSettings` in that file sets a fresh Paradev session's level when `--effort` is left out, and `/effort status` agrees;
- `CLAUDE_EFFORT` holds the level in a session's Bash commands.

## Facts found while deciding

- **Paradev 2.0.10's CLI** (`superset --help`, 2026-11-25):
  - `workspaces create` takes `--local`, `--project`, `--branch`, `--base-branch`, `--skip-branch-prefix`, `--agent`, `--model`, `--effort` and `--prompt`;
  - `agents create` takes `--workspace`, `--agent`, `--model`, `--effort`, `--prompt` and `--resume-session`;
  - it also has `terminals read`, `terminals send`, `terminals close`, `snapshot`, and `workspaces archive`, but no delete;
  - with no `--local`, `--host` defaults to "the cloud if your account has cloud workspaces".
- **Claude Code effort** ([model config](https://code.claude.com/docs/en/model-config), read 2026-11-24, against 2.1.330):
  - The order is `CLAUDE_CODE_EFFORT_LEVEL`, then a level picked in the session, then `--effort`, then settings, then the model's default, which is `medium` for Opus 5.5, Sonnet 5.5 and Haiku 5.5.
  - `modelSettings.<model>.effortLevel` works in any settings file, and the highest file that sets a level for that model decides. A top-level `effortLevel` in user settings doesn't count for Opus 5.5.
  - Settings accept `low` to `xhigh`, not `max`. Typing `/effort <level>` saves it per model in user settings.
  - A subagent on another model doesn't take the session's level: "set the effort field".
  - `CLAUDE_EFFORT` is set in Bash and hook commands.
- **Claude Code status line** ([statusline](https://code.claude.com/docs/en/statusline), read 2026-11-25):
  - `rate_limits` "appears only for claude.ai Pro, Max, and Ultra subscribers … only after the first API response in the session";
  - Claude Code "drops a window once its `resets_at` time passes".
- **Codex 0.163.0:** `codex app-server generate-json-schema` lists `account/rateLimits/read` and the `account/rateLimits/updated` notification.
  - The `rate_limits` field of the `token_count` events in `~/.codex/sessions/` was empty in all 21 records on this Mac, so session logs can't be used.
  - Paradev shows both meters on screen but has no usage command.
- **This Mac's user settings** set `claude-opus-5-5` to `high` and still name `claude-sonnet-5` (Sonnet 5). The project block outranks both.

## Departures from earlier rulings

- **Effort** (Somya, in this ticket): every Opus step at `xhigh`. This changes:
  - the Direction writers, from `high` (design skill);
  - Define's Critic for Sol's Variants, from `medium` ("How does parallel work run day to day?");
  - the Contested seat, from `high` (`friday-review`);
  - Define's final check, which was unset.

  The coordinating session and the read-only Routes run at Sonnet's `high`, not `medium`, so effort comes from a file and Somya picks nothing.
- **The usage log:**
  - one line per run, not per unattended PR;
  - kept in `~/.friday/` and swept into Friday's repo, rather than written there directly.

  Both changes are from "How does parallel work run day to day?".
- **ADR-0003's "workspace delete"** is `workspaces archive`, since Paradev has no delete. ADR-0003 is amended in place.

## Handed on

- **[Which recurring jobs does Friday run, on which mechanism, and what does the weekly sweep do?](https://github.com/somyanath/friday/issues/35):**
  - copying `~/.friday/usage.tsv` into Friday's repo;
  - keeping `~/.friday/trails/`, like the ledger;
  - archived Paradev workspaces and what they leave on disk;
  - clearing `~/.friday/watch/` files of finished runs.
- **[Should Friday's other Codex calls get the Verdict's walls?](https://github.com/somyanath/friday/issues/38):**
  - the run's trail review, a new Sol call ([`friday-unattended-run`](friday-unattended-run.md#the-end));
  - `usage`'s app-server read, which calls no model but starts Codex with Somya's config;
  - Sol's resumed Variant sessions.
- **[How does work carry across sessions, and does Friday need a memory store?](https://github.com/somyanath/friday/issues/31):** if the `~/.friday` records move into the Project record, the trails and the usage log move with them.
