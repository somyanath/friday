# `friday-unattended-run`

**Status:** decided (2026-11-25) in [How do Fleet dispatch and friday-unattended-run start, track and finish jobs?](https://github.com/somyanath/friday/issues/26). Nothing here is built yet.

**What it is:**

- The Playbook (ADR-0009) that runs Non-UI work to its Finish condition while Somya is away. Only `/friday` starts it ("run until done", "I'm going to bed"), or Somya typing it.
- **Two kinds of run:**
  - a **Ticket graph**, through `friday-implement`'s [graph loop](friday-implement.md#graph-loop-graphmd), one Fleet session per ticket (ADR-0012);
  - a **single task**, one issue with many tries, in the session itself, through the Playbook its Route picks.
- **What it adds to those Playbooks:**
  - the run's Finish condition, posted where Somya can see it;
  - the run's Decision trail;
  - not waiting on Somya, except where Friday's rules stop the work;
  - carrying on while only Somya can move the run;
  - the end-of-run report.
- How sessions start, get watched and restarted is [`fleet-dispatch.md`](fleet-dispatch.md).

**Built from** (ADR-0002, [skill rulings](skill-rulings.md#friday-unattended-run)):

| Upstream | Piece | What Friday takes |
|---|---|---|
| pstack | `autonomous-run` playbook | The base: a Finish condition first, the smallest change per step, and the condition never loosened to declare victory. "Pick a wake mechanism" becomes `/goal` and `watch`. "Mid-run discoveries that support the goal are yours" is narrowed to what blocks the Finish condition. |
| pstack | `orchestrate` playbook | Its brief template, which becomes `/friday #<ticket>`. Its Supervision rules ([cursor/plugins#1043](https://github.com/cursor/plugins/pull/1043)) live in [`fleet-dispatch.md`](fleet-dispatch.md). The rest is team-scale and cut. |
| pstack | `figure-it-out` | Its framing, with a Decision trail |
| pstack | `principle-never-block-on-the-human` | Don't wait on Somya. The gates, the Always-pause list and a Rule conflict still stop the work. |
| pstack | `show-me-your-work` (`pstack-decision-trail`) | The trail, and its audit, which becomes the report's Attention section |
| pstack | `ketchup` (`pstack-ketchup`), `in-your-own-words` | The catch-up, and the restate, which is never skipped before a run |
| Matt | `chief-of-staff` (in progress at v1.3.1) | "Protect your context window", and context pointers. It has no Finish condition of its own, so pstack's base wins. |
| Claude Code | `/goal`, auto mode | The backstop that keeps the session going, and approvals without prompts |

## Frontmatter

```yaml
---
name: friday-unattended-run
description: Run a Ticket graph or one Non-UI task to its Finish condition while Somya is away, stopping only where Friday's rules stop it. Started by /friday.
argument-hint: "[#issue]"
disable-model-invocation: true
metadata:
  upstream-matt: "skills/in-progress/chief-of-staff"
  upstream-pstack: "pstack/skills/poteto-mode/playbooks/autonomous-run.md, pstack/skills/poteto-mode/playbooks/orchestrate.md, and the figure-it-out, principle-never-block-on-the-human and show-me-your-work skills"
---
```

- **Provenance:** the pstack skill paths are confirmed when the copy is made, at the judged versions ([`friday-upstream-check.md`](friday-upstream-check.md#provenance)).
- **Skill folder:**

  ```
  friday-unattended-run/
    SKILL.md          the start, the single task, the graph's additions, the end
    trail-review.md   Sol's brief for reviewing the run's trail
  ```

## Where it runs

| Autonomy level | Runs? | Non-UI PRs |
|---|---|---|
| attended | Refused, with the reason (ADR-0004) | |
| unattended to PR | Yes | Somya merges them in the browser; the merge hook refuses agent merges |
| unattended to merge | Yes | `friday-merge` merges each once the merge conditions hold |

- **UI work, at any level,** stops at its gates, and Somya merges it at the Ship gate (ADR-0007). In a graph, that means a Refinement ticket.
- **Friday's own repo** is fixed at attended, so a run never starts there.
- **The session is the one Somya typed `/friday` in,** in a terminal or a Paradev workspace, on Sonnet 5.5 at `high` ([`fleet-dispatch.md`](fleet-dispatch.md#sessions-models-and-effort)).
  - **Why not a background session:** an interactive session waits out the 5-hour limit and carries on, and it's where Somya reads the catch-up and answers. A background session stops at the limit and never merges (ADR-0007). A `claude -p` process also stops at the limit, and nobody can watch it.
  - **Auto mode:** Claude Code's permission mode where a classifier approves actions instead of prompting.
  - **`caffeinate -i`**, a built-in macOS command, keeps the Mac awake. The run starts it as a background command for as long as it runs. The Mac stays plugged in with the lid open, because closing the lid pauses the run.

## What a run takes

- **Only what Somya named:** a spec issue's sub-issues, or one issue, plus any blocker issue the run files itself ([below](#a-problem-outside-the-tickets)).
  - To run several loose issues together, `/friday` first files a parent issue with them as sub-issues.
  - A Retro's project issues run only when Somya names them. Approving a Retro row approves the lesson, not running it unattended tonight.
- **A single task** goes through the Playbook its Route picks, with the run's rules on top:
  - `friday-implement`'s one-ticket branch;
  - `friday-debugging`, hillclimb included;
  - `friday-implement`'s refactor branch.
- **Never in a run:**
  - Surfaces: `frontier` lists them and never starts them;
  - a new module shape: `stuck` with "needs friday-architect", because Somya picks the shape ([`friday-architect`](friday-architect.md));
  - anything in Friday's own repo: a broken Friday skill is logged as a Sighting for the next Retro.

## Start

1. **The checks** ([entry command](entry-command.md#checks-before-routing)): a `fail` in the health report refuses, and so does a project at attended.
2. **The Route line and the restate,** in one message. The restate is never skipped before a run, and Somya's one yes covers all of it. It holds:
   - what changes: the tickets, or the task;
   - the run's Finish condition. An example: "Finish: Filter by price, Filter by brand and Saved filters merged, and the final check passing on `main`. Filter panel design left out (Surface).";
   - the blocker line: "If something outside these tickets blocks the Finish condition, I'll file it as its own issue and fix it in its own PR. Anything else goes in the report as a follow-up.";
   - the limits: nothing on the Always-pause list, no new module shape, nothing in Friday's repo;
   - what the level means for merging.
3. **The Finish condition comment.** After Somya's yes, the run posts Somya's words, the restate and the Finish condition as one comment:
   - on the spec issue, for a graph;
   - on the task's issue, for a single task, filed first if there isn't one ([entry command](entry-command.md#issue-first)).

   - The run never edits it. Only Somya changes it, with a new comment.
   - `frontier`'s JSON carries its link, and a graph run doesn't start without it.
   - Like every comment in a project repo, it names nothing of Friday, no model and no Friday path.
4. **The `/goal` line,** printed ready to paste. Only Somya can set a goal, by typing it.
   - **Graph:** `/goal The Finish condition in <comment link> is met, or the catch-up is posted and only Somya can move the run.`
   - **Single task:** `/goal The Finish condition on <issue> passes, or the run has stopped and posted its report.`
   - It's a backstop. If the session ends a turn without restarting `watch`, the goal keeps it going. Its check is skipped while `watch` runs, so it costs almost nothing.
   - Without it, a graph still runs on `watch`, but a single task has nothing to wake it.
5. **What Somya does:** pastes the `/goal` line, switches the session to auto mode, and leaves the Mac plugged in.
6. **The run** starts `caffeinate -i`, and writes `usage read` as its trail's first row ([usage log](fleet-dispatch.md#the-usage-log)).

## A single task

1. **The Route's Playbook runs in this session.**
   - No questions reach Somya. Where the Playbook would ask, the agent decides and logs it, as with seams it picks ([`friday-tdd`](friday-tdd.md)).
   - It fixes only what blocks the Finish condition ([below](#a-problem-outside-the-tickets)).
2. **Its trail is the ticket's,** `~/.friday/trails/<project>/<issue>-<slug>.tsv`, which its Verdict already reads. There's no separate run trail.
3. **At a Ready PR:**
   - **unattended to PR:** the run ends at Ready. If the PR falls behind `main` before Somya merges, `/friday <PR link>` rebases it.
   - **unattended to merge:** `friday-merge` merges it once the merge conditions hold. The merge hook allows it, because this is an interactive session (ADR-0007).
4. **The end** ([below](#the-end)), without the trail review.

## A Ticket graph

The run calls the graph loop and adds what only it needs.

1. **Read the spec issue and its tickets once,** then run `frontier`. A ticket without a Finish condition, or without scenario words or a "no new user path" line, is `unscoped` and never started.
2. **Start one ticket** with `dispatch start`. Then start `watch`. The session never ends a turn without `watch` running ([`fleet-dispatch.md`](fleet-dispatch.md#watch)).
3. **Fan out** to 3 working sessions once the first ticket's PR is Ready, meaning its Verdict passed. That proves the workspace, the build, the Live check and the Verdict before more sessions spend the week. Only sessions still working count toward the 3.
4. **On each wake,** act on `watch`'s event ([the table](fleet-dispatch.md#watch)):
   - Ready: merge by level;
   - merged: archive the workspace, recompute, and start what became ready;
   - behind `main`: send the rebase to the ticket's own session;
   - ended, hung, or dead at the usage limit: restart, at most twice;
   - waiting for an answer: `stuck`;
   - a problem outside the tickets: [below](#a-problem-outside-the-tickets).

   Every call gets a row in `run-<issue>-<date>.tsv`.
5. **Merging,** one PR at a time through `friday-merge`:
   - **unattended to PR:** Ready PRs wait for Somya's merge in the browser;
   - **unattended to merge:** merged once the merge conditions hold;
   - **a Refinement ticket** stops at its Ship gate.
6. **The checkpoint.** When nothing more can move without Somya, the run writes the catch-up and keeps watching. That happens at unattended to PR when Ready PRs wait for Somya's merge, and at either level when only a `stuck` ticket or a gate is left.
   - The catch-up goes in the session's reply and as a comment on the spec issue.
   - Somya's merge, fix or gate pick wakes the run, and it carries on.
7. **The final check** after the last merge: the graph loop's step 9.
8. **The end** ([below](#the-end)).

## A problem outside the tickets

An example: an unrelated flaky test, `checkout.spec.ts`, fails CI on every ticket's PR.

- **It blocks the Finish condition:** the run fixes it, as the restate's blocker line said.
  - An Opus 5.5 subagent at `xhigh` writes a blocker issue with its own Finish condition, such as "passes 20 runs in a row". This is the coordinating session's one planning step.
  - In a graph, it becomes a sub-issue of the spec issue, blocking the tickets it blocks, and runs through the usual steps as its own PR.
  - In a single task, the session builds it first, on its own branch and PR, and carries on with the task once it merges. At unattended to PR that merge is Somya's, so the run ends with the fix Ready and the task waiting on it.
  - It gets a row in the trail, and the report names it first.
- **It doesn't block the Finish condition:** it's a follow-up in the report.
- **The limits still hold:**
  - nothing on the Always-pause list: skipping or deleting the test is loosening a check;
  - no new module shape: `stuck` with "needs friday-architect";
  - nothing in Friday's own repo: a Sighting.

## Stops

- **What stops a piece of work:**
  - its gates, for UI work;
  - the Always-pause list;
  - a Rule conflict (ADR-0006);
  - evidence that rules out the change Somya approved ([entry command](entry-command.md#the-route-line-and-the-restate));
  - a new module shape;
  - `friday-implement`'s [stop rule](friday-implement.md#graph-loop-graphmd): two fix rounds that don't land, a second Blocked Verdict, "Inconclusive: needs Somya", or a sign from the Architecture note's Scrap if list;
  - a question, since nobody is there to answer it;
  - a session that ended twice without a result.
- **How it's reported:** a comment on the ticket with the reason and a link to the evidence, plus the `stuck` label. The run carries on with tickets that don't depend on it, and the catch-up lists every stop first.
- **In a single task,** the run itself stops, and its report leads with the evidence.

## The end

- **When:**
  - a graph ends when its Finish condition is met, or when Somya says stop;
  - a single task ends at Ready (unattended to PR), at the merge (unattended to merge), or at a stop.

  A ticket still `stuck` means the condition isn't met. The run never closes a ticket, and never loosens the condition, to get there.
- **Steps:**
  1. **The catch-up** (`pstack-ketchup`), built from live `gh pr view` and `gh pr checks` output at report time, never from memory. It accounts for every session the run started: Ready, merged, `stuck` or restarted. In order:
     - stops, with their evidence;
     - blocker fixes;
     - each ticket's state and PR, and what merged;
     - Surface tickets to start with `/friday`;
     - the final check's results;
     - follow-ups, each with its `file:line`, for Somya to pick from: the final check's and every ticket's from its Verdict, as `autopilot-full`'s reply lists "parked follow-ups".
  2. **The trail review,** for a graph only. One Sol call through Codex, at `high`, read-only, following `trail-review.md`. It reads the run's trail together with the GitHub state the catch-up was built from, and adds an **Attention** section: decisions the evidence doesn't back (`show-me-your-work`'s audit). Each ticket's own trail was already read by its Verdict.
  3. **The spec-issue comment:** ticket states and PR links only, naming nothing of Friday and no model, so Somya can read it on a phone.
  4. **The usage line** (`usage log`, [`fleet-dispatch.md`](fleet-dispatch.md#the-usage-log)).
  5. **Stop `caffeinate`.** The `/goal` is met.

## Departures from the upstreams

- **`autonomous-run`'s "Mid-run discoveries that support the goal are yours"** is narrowed to what blocks the Finish condition, and it's written into the restate, so Somya's yes covers it. Other discoveries become follow-ups. This matches `orchestrate`'s own "Keep only the fixes that block the program, and park the rest as follow-ups".
- **`orchestrate`'s "Start with one unit … before you fan out"** fans out at the first Ready PR, not the first merge. At unattended to PR that merge waits for Somya, so waiting for it would stop a run from ever fanning out overnight.
- **`orchestrate`'s retry by cause** keeps only "the same kickoff". "A different model" is dropped, because models are fixed per role (ADR-0001). "A smaller scope" is dropped, because splitting a ticket is `friday-to-tickets`' job, done with Somya.
- **`chief-of-staff`'s "All work should be done in subagents"** becomes Fleet sessions, one per ticket (ADR-0012). Its schedules belong to the recurring jobs ticket.

## Facts found while deciding

- **`/goal`** (Claude Code 2.1.330; [#25](https://github.com/somyanath/friday/issues/25) and this ticket's checks):
  - only the user can set it, by typing it;
  - while a background command runs, the check is skipped, and the command's result arrives later as a new turn;
  - a usage limit pauses a goal but doesn't clear it.
- **At the usage limit,** an interactive session waits for the 5-hour reset and carries on, up to 3 times, but not for a weekly limit more than 24 hours away. `claude --bg` and `claude -p` sessions just stop.
- **The ruling from "How does parallel work run day to day?":** "Start it and go to bed is a session with `/goal` in auto mode."

## Checks to run before relying on this

- Auto mode approves `dispatch`, `watch`, `gh` and `caffeinate` without a prompt. If the classifier blocks one, the project's allow list gets it.
- The graph `/goal` line keeps a session going when it ends a turn without `watch`, and stays quiet while `watch` runs.
- One overnight graph of two or three tickets at unattended to PR, with the trail and the usage line read the next morning.

## Handed on

- **[What do friday-debugging and friday-prototype do, step by step?](https://github.com/somyanath/friday/issues/27):** `friday-debugging`, hillclimb included, runs as a single-task Unattended run. Where it would ask Somya, it decides and logs it in the trail, and its stops are a comment plus `stuck`. Now in [`friday-debugging.md`](friday-debugging.md#in-an-unattended-run).
- **[Should Friday's other Codex calls get the Verdict's walls?](https://github.com/somyanath/friday/issues/38):** the trail review, a new read-only Sol call.
