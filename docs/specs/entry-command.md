# Entry command

**Status:** decided (2026-10-24) in [What is Friday's single entry command and which playbooks does it route to?](https://github.com/somyanath/friday/issues/11). Changed (2026-11-25) in [How do Fleet dispatch and friday-unattended-run start, track and finish jobs?](https://github.com/somyanath/friday/issues/26): effort comes from the project's settings block, an Unattended run's Route line prints a `/goal` line, and a stop in a Fleet session or an Unattended run is a comment plus `stuck`. Nothing here is built yet.

`/friday` is the one command Somya types to start any task in a Friday project. It picks the task's Route and hands it to that Route's Playbook. It replaces `ask-matt`, `poteto-mode` and `poteto-help`, and carries what the [skill rulings](skill-rulings.md#what-other-friday-pieces-receive) give it. Playbooks never start on their own (ADR-0009).

## Input

| Somya types | What happens |
|---|---|
| `/friday <task>` | Picks a Route for the task |
| `/friday #42` or an issue URL | Works from that issue, and reuses it as the job's issue |
| `/friday <PR link>` | The PR stage or `friday-merge`, from what Somya asks |
| `/friday` alone | Lists what's in flight in this project (open Pickup notes, open PRs, frontier tickets) and asks which to pick up |
| `/friday <question about Friday>` | Answers it with a ready-to-send prompt and a link to the file the answer came from. No work starts. |

- **Name:** a plugin skill named `friday`. Claude Code accepts the bare `/friday` unless another command already uses that name, and `/friday:friday` always works. Confirm the bare name at build time.
- **Help answers** read a skill's file before describing it, and know the skills only Somya runs (below).

## How it reaches skills (ADR-0009)

- **Playbooks** set `disable-model-invocation: true`, so Claude can't start them and the Skill tool refuses them.
  - `/friday` reads the Playbook's `SKILL.md` by path under `${CLAUDE_PLUGIN_ROOT}/skills/`.
  - It opens a todo list. The first item is that path; the next items are the Playbook's steps, copied word for word. A step it doesn't do stays as `skip: <reason>`.
  - After compaction, the agent re-reads the Playbook from the first item, because a file read by path isn't re-attached.
  - Somya may type a Playbook directly, such as `/friday:friday-debugging`. It then runs without the Route line, the restate and the checks. The gates and the Always-pause list still hold, because settings enforce them (ADR-0007).
- **Reference skills** stay open to Claude. A Playbook step starts one through the Skill tool, and Claude may start one on its own when it fits.
- **Emil's skills** are reached as the rulings say: called by name or read by path, never on their own.

| Kind | Skills |
|---|---|
| Playbook | the design skill, `friday-implement`, `friday-debugging`, `friday-unattended-run`, `friday-architect`, `friday-to-tickets`, `friday-pickup-note`, `friday-retro`, `matt-grill-with-docs`, `matt-to-spec`, `matt-wayfinder`, `matt-improve-codebase-architecture`, `pstack-how`, `pstack-ketchup`, `pstack-correct`, `pstack-create-verification-skill`, `pstack-maintain-verification-skill`, `friday-merge`, `friday-switch-on` (started by `/friday` while switch-on is unfinished, [`switch-on.md`](switch-on.md)), `friday-upstream-check` ([`friday-upstream-check.md`](friday-upstream-check.md)), and the weekly sweep from the fog |
| Reference skill | `friday-tdd`, `friday-review` (closed to Claude: only the Verdict command and a graph's final check run it, through Codex, [#24](https://github.com/somyanath/friday/issues/24)), `friday-pr`, `friday-prototype`, `friday-research`, `friday-writing-for-agents`, `matt-grilling`, `matt-domain-modeling`, `matt-codebase-design`, `matt-wizard`, `pstack-principles`, `pstack-typescript-best-practices`, `pstack-technical-writing`, `pstack-unslop`, `pstack-decision-trail`, `pstack-fan-out`, `pstack-visual-parity`, `pstack-in-your-own-words` |
| Only Somya runs it | `pstack-sharpen`, `pstack-automate-me`, `matt-setup-ts-deep-modules`, `matt-wait-what`, and Emil's `emil-product-thinking` and `emil-ask-lapse`. `/friday` names them and never runs them. |

## Picking the Route

Three questions, in order:

1. **Will it change what a user sees?** Nothing changes: read-only. What a user sees changes: UI work. Otherwise: Non-UI work.
2. **UI work: Surface or Refinement?** Does the Design language, or the look already shipped where none is written down, already answer how it should look? Yes: Refinement. No: Surface.
3. **Which job, and how big?** New behaviour, a bug, performance, a refactor, or an open question. Fits one session, needs several, or is too foggy to plan.

| Case | Route |
|---|---|
| A new `/settings` page that follows the app's Design language | Refinement |
| A new hero section with a different look, the rest of the page unchanged | Surface, scoped to that section |
| Reworking a section built before Friday, keeping its look | Refinement. How its Design language gets written down is the design skill's job. |
| The pricing button is the wrong blue | Refinement, bug |
| A slow query or a failing cron job | Non-UI work, bug |

- **A bug is a job, not a kind of work.** A bug users can see waits for the Ship gate like any Refinement; one they can't see merges on its Verdict like any Non-UI work.
- **Friday guesses and shows its pick.** It asks only when it can't tell UI work from Non-UI work, or a Surface from a Refinement, because a wrong guess there changes the gates or spends a Fleet. It infers the size, and Somya corrects it.
- **A leading word overrides the guess:** `surface`, `refinement` or `non-ui`.
- **A refactor of UI code** meant to change nothing a user sees routes as Non-UI work with `pstack-visual-parity`. It still stops for Somya's merge, because it touches a Pause path, and the Route line says so.
- **Mixed work** is split when the Non-UI part can be verified and merged alone, such as a schema, an API or a job. That part goes first, and the UI job builds on it. When the Non-UI code exists only to feed this UI, such as a hook or prop used in one place, the whole job stays together as UI work.

## The Route line and the restate

```
Route: Refinement · bug · one session → design skill (Refinement path) → Ship gate · Sonnet 5.5 high
```

- **The restate** (`pstack-in-your-own-words`) runs on every Route that writes code or spends a Fan-out, a Fleet or an Unattended run. It goes in the same message as the Route line, and Somya's one yes covers both.
- **Skipped** for read-only Routes, and when Somya's message already names the exact change: `skip: restate (change named exactly)`.
- **Never skipped** before an Unattended run that Somya starts.
- **Somya's yes approves the change as restated.** If the evidence later rules that change out, the agent shows the evidence and stops, rather than building it anyway or swapping in another change on its own. For example, Somya asks to raise a cron job's timeout, and tracing shows a deadlock that a longer timeout would only delay (`poteto-mode`, [cursor/plugins#986](https://github.com/cursor/plugins/pull/986); [#36](https://github.com/somyanath/friday/issues/36)). In a Fleet session or an Unattended run, nobody is there to talk it through, so the stop is a comment on the ticket with the evidence, plus the `stuck` label ([`friday-unattended-run`](friday-unattended-run.md#stops)).
- **In a session Friday started** (a Fleet session), the Route line is printed without waiting and the restate is skipped: `skip: restate (Finish condition approved on the ticket)`.
- **Before an Unattended run,** the restate also holds the run's Finish condition, the blocker line and the limits. After Somya's yes, the Route line prints a ready-made `/goal` line for Somya to paste ([`friday-unattended-run`](friday-unattended-run.md#start)).

## Checks before routing

Each check is mentioned only when it changes what Friday will do.

| Check | When it fails |
|---|---|
| A Project record exists | Friday isn't switched on here. Print the command to run from a session in Friday's repo, with this project's path filled in (`! scripts/friday on <path>`), and stop ([`switch-on.md`](switch-on.md)). |
| Switch-on is finished | Run `friday-switch-on` first (the Rule conflict scan, the `CODEOWNERS` PR, the offers), then the task. A changed Rule conflict fingerprint reruns the scan the same way. |
| The latest health report | A `fail` blocks Fleets and Unattended runs, with the reason. Any other task gets one line and carries on; `needs-you` only ever gets one line. A missing report gets one line asking for `scripts/friday setup --check` ([`machine-setup.md`](machine-setup.md#the-health-report)). |
| The Autonomy level | Sets how far Non-UI work runs. An Unattended run is refused, with the reason, in a project at attended. |
| A Verification skill exists | The Route's first step becomes making one (`pstack-create-verification-skill`), as its own PR Somya reviews (ADR-0006), then the task. |
| Fleets already running | A Surface waits while another Fleet runs, and any Fleet waits at the caps: 4 Variant sessions in Define, 3 in other Fleets (#12). |
| A Pickup note or open PR on the same issue | Offers to carry on from it instead of starting over. |

## Issue first

- **Every job that will become a PR gets a GitHub issue** after Somya's yes. It holds Somya's words, the restate, the Finish condition and the kind of work. A task that starts from an issue reuses it.
- The branch (`<type>/<issue>-<slug>`, `refinement/<issue>-<slug>`), the PR, the Decision trail and any Pickup note all point at it.
- **`friday-pr` sets exactly one kind label** on the PR, copied from the issue, and `ui-work` whenever the diff touches a Pause path (#19).

## Route table

### Read-only: no code, no PR

| Somya types something like | Playbook |
|---|---|
| "how does X work", "why is it built like this", "should we do X or Y" | `pstack-how` ([spec](pstack-how.md)). A choice between options ends with a trade-off table. |
| "research X" (docs, APIs, anything outside the repo) | `friday-research`, run in a background subagent |
| "catch me up" | `pstack-ketchup` |
| a question about Friday | `/friday` answers it itself |

### UI work

Every UI Route goes into the design skill, which picks Emil's skills (ADR-0008).

| Task | Playbook |
|---|---|
| Surface | the design skill: Discover, Define, Deliver |
| Any Refinement: new behaviour, a bug, jank, "which layout feels better" | the design skill's Refinement path, given the job. Inside it, `friday-debugging` takes a bug and `friday-prototype` (handing off to `emil-prototype`) takes a question. The design skill's ticket decides the steps. |

### Non-UI work

| Task | Playbook |
|---|---|
| New behaviour that fits one session | `friday-implement`. It grills Somya first (`matt-grilling`) only when it can't write a Finish condition from the request. |
| New behaviour needing several sessions | `matt-grill-with-docs`, then `matt-to-spec`, then `friday-to-tickets`. The tickets then run through `friday-implement`'s graph loop, with Somya or as an Unattended run (ADR-0012). |
| Too foggy to plan | `matt-wayfinder` |
| A bug | `friday-debugging` |
| Performance | `friday-debugging`'s performance branch; its hillclimb mode for one target number |
| A refactor | `friday-implement`'s refactor branch, with `pstack-visual-parity` when UI code is touched |
| A new module shape or interface | [`friday-architect`](friday-architect.md). Somya picks the shape, so it never runs in an Unattended run. |
| An open logic question | `friday-prototype` (logic branch) |
| "Where is this codebase hurting?" | `matt-improve-codebase-architecture` |
| "Run until done", "I'm going to bed" | [`friday-unattended-run`](friday-unattended-run.md): a Ticket graph, or one Non-UI task. Refused, with the reason, in a project at attended (ADR-0004). |

### PRs and pausing

| Task | Playbook |
|---|---|
| "check on PR 42", "get it green" | `friday-implement`'s PR stage: `check` mode for one status pass, `drive` mode to a Ready PR. It never merges. |
| "merge PR 42" | [`friday-merge`](friday-merge.md): reads the `verdict` check on the head and never runs one, so a PR without ✓ goes back to the PR stage. Then `gh pr merge --squash --match-head-commit`. UI work is left for Somya to merge in the browser. At attended, the merge hook asks Somya. A background session stops and reports the PR as Ready (#19). |
| "pick up where we left off" / "pause" | `friday-pickup-note`, read side / write side |

### Friday upkeep, in Friday's own repo

| Task | Playbook |
|---|---|
| "check the upstreams", "check pstack" | `friday-upstream-check`, the Upstream check (ADR-0002, [spec](friday-upstream-check.md)) |
| writing or editing a skill or agent doc | `friday-writing-for-agents` |
| making or fixing a project's Verification skill | `pstack-create-verification-skill`, `pstack-maintain-verification-skill` |
| cleaning up worktrees | the weekly sweep |
| a retro: "since last time", or "design" for the Design look-back | `friday-retro` |

A Session Retro, of the session that just finished, runs in whichever project that session is in; the other two modes run here ([`friday-retro`](friday-retro.md#where-it-starts)). When the sweep runs stays in the map's fog.

## Session model

A skill's `model` setting lasts only one turn, so `/friday` can't switch the session's model. The Route line names the model the Route expects, and its effort. If the session is on another model, `/friday` asks Somya to type `/model <model>` before it starts.

| Route | Session model | Effort |
|---|---|---|
| Surface, `matt-wayfinder`, multi-session planning, `friday-architect`, a Retro, the Upstream check | Opus 5.5 | `xhigh` |
| Refinement, Non-UI job, bug, refactor, PR stage, Unattended run. The Verifier is Sol through Codex either way. | Sonnet 5.5 | `high` |
| Read-only | Sonnet 5.5, with Haiku subagents for searching | `high` |

- **Effort comes from a file,** not from Somya. The project's settings block sets Opus 5.5 to `xhigh` and Sonnet 5.5 to `high`, so switching models with `/model` lands on the right level ([`fleet-dispatch.md`](fleet-dispatch.md#the-settings-block-holds-the-levels)).
- **`/friday` checks it** from `CLAUDE_EFFORT`, and says something only when the level is wrong, asking for `/effort <level>`.
- **Every Opus step runs at `xhigh`,** subagents and `claude -p` calls included, which set their own level. Sessions Friday starts pass `--effort`: `high` for a ticket session, `medium` for a Host session.

## How long a Route lasts

- A Route lasts until its task ends. Follow-up questions stay inside it.
- The task's last reply makes Matt's phase-boundary call, in his order: continue, `/clear`, Pickup note, subagent, `/compact`. A new task usually means `/clear`, then `/friday` again.
- `/friday`'s text stays in the conversation, and after compaction Claude Code re-attaches its first 5,000 tokens. Every rule that must hold sits in those first 5,000 tokens.

## Reply rules

Carried from `poteto-mode` (see the [skill rulings](skill-rulings.md#what-other-friday-pieces-receive)):

- a skipped step stays visible as `skip: <reason>`;
- evidence goes in the same sentence as the claim;
- "no" is an acceptable answer;
- the gates and the Always-pause list stop a run.

Friday adds two:

- **A task's last reply lists its Verdicts' follow-ups** ([`friday-review`](friday-review.md#sorting-the-findings)), from [Should a Verdict's blocking findings need a run that proves them, and do problems already on the base block a PR?](https://github.com/somyanath/friday/issues/37):
  - each with its `file:line`, what it cites, and `unproven` or "already on `main`" where that applies;
  - Somya picks which become issues, filed through `/friday` as usual, and nothing is filed without that yes;
  - a picked follow-up's issue starts with its evidence: the command and its output, or, for an unproven one, what running it would take and the call chain;
  - in a Ticket graph they come once, in the final check's list ([`friday-implement`](friday-implement.md#graph-loop-graphmd)).
- **A task's last reply checks for Retro triggers,** from [How does Friday improve itself?](https://github.com/somyanath/friday/issues/32): Somya corrected the agent, a check or Verdict failed after the work was called done, a Ship gate "not yet", or a stop after two fix rounds that didn't land. If one fired, it logs a Sighting for each, says so in one line, and offers a Session Retro in one line with the reason ([`friday-retro`](friday-retro.md#the-offer)).

## Fleet sessions

- A session Friday starts for one job in a Fleet gets `/friday #<issue>` as its first prompt, so every job is routed the same way, whoever starts it. `dispatch` starts it ([`fleet-dispatch.md`](fleet-dispatch.md#dispatch)).
- Define's Variant Builders are the exception. They get the design skill's Builder prompt.
- **Nobody answers a Fleet session,** so the "carry on from it" offer for an open PR or Pickup note is taken as yes. A restarted session picks up from the branch and PR already there. Any other question makes the ticket `stuck`, with the question as the reason.

## Friday's own repo

- **Switched on** like any project, so `/friday` routes upkeep there. It takes the private path: no ruleset and no `CODEOWNERS`, and Matt's plugin goes off there only once the `matt-` copies are built ([`switch-on.md`](switch-on.md#fridays-own-repo)).
- **Autonomy fixed at attended,** never raised. Nearly every change there edits Friday's skills, hooks or rules, which decide how all later work is checked.
- **Surfaces** are added as they are designed, as in any project.
- **No Verification skill** until the repo has an app that runs, so that check is skipped. Proving that a skill change works is the map's **Proving skills work** fog.
- **PRs with a Verdict, but no Live check** ([#24](https://github.com/somyanath/friday/issues/24)). This replaces #19's line that this repo commits straight to `main`.
  - Changes go through PRs, as in any project. The Verdict command runs the Finish condition and the review, and skips the Live check.
  - The repo is private on GitHub Free, where asking for rulesets returns 403: "Upgrade to GitHub Pro or make this repository public to enable this feature". So `verdict` is posted but can't be required.
  - The merge hook checks for `verdict` ✓, then asks Somya, and that is the gate.

## Facts found while deciding

- **Claude Code skills** ([skills](https://code.claude.com/docs/en/skills), read 2026-10-23):
  - "`my-plugin/skills/review/SKILL.md` with `name: fancy` becomes `/my-plugin:fancy`. The bare `/fancy` also invokes the skill unless another command already uses that name."
  - `disable-model-invocation: true` "prevent[s] Claude from automatically loading this skill", "removes the skill from Claude's context entirely", and keeps Claude from invoking it through the Skill tool.
  - `model`: "The override applies for the rest of the current turn and isn't saved to settings."
  - An invoked skill "enters the conversation as a single message and stays there across later turns." After compaction, "Claude Code re-attaches the most recent invocation of each skill after the summary, keeping the first 5,000 tokens of each," within a combined 25,000 tokens.
  - "Every skill in the skill listing adds to your context on every turn." The listing's budget "scales at 1% of the model's context window", and on overflow Claude Code drops descriptions, starting with the skills invoked least.
  - "Plugin skills are not affected by `skillOverrides`", so the Playbook flag lives in each owned skill's frontmatter.
- **pstack** at `88d47514b82e7c44f00f2b2a72ff6dd12158038c`:
  - `poteto-help`: "Only `/setup-pstack` loads from the user's words. The others load when the user types them or when `/poteto-mode` runs them."
  - `poteto-mode` holds a trigger list and a playbook list. The agent matches the task against them, reads the playbook, and reads each skill a step names.
  - The Claude Code adapter (`docs/harness/claude-code.md`): "`Read` `<pstack>/skills/<name>/SKILL.md` and follow it. The `Skill` tool refuses most pstack skills."
- **Matt's skills** (v1.3.1) split the same way: `implement`, `to-spec`, `to-tickets`, `wayfinder`, `grill-with-docs`, `retro` and `handoff` are user-only; `tdd`, `grilling`, `domain-modeling`, `codebase-design`, `pr`, `prototype`, `research` and `diagnosing-bugs` are open to Claude.
