# `friday-to-tickets`

**Status:** decided (2026-11-16) in [What do friday-to-tickets, friday-architect and friday-research do, step by step?](https://github.com/somyanath/friday/issues/28). Nothing here is built yet.

**What it is:**

- The Playbook (ADR-0009) that turns an agreed spec into a Ticket graph: GitHub sub-issues of the spec issue, each with a Finish condition, Live check words and blocking links. Only `/friday` or Somya starts it.
- Where it runs:
  - in the multi-session planning Route, after `matt-grill-with-docs` and `matt-to-spec`, on Opus 5.5 ([entry command](entry-command.md#non-ui-work));
  - after [`friday-architect`](friday-architect.md), when the shape Somya picked needs several sessions to build.
- It plans and never builds. The tickets run through `friday-implement`'s [graph loop](friday-implement.md#graph-loop-graphmd) (ADR-0012), with Somya or as an Unattended run, and only after Somya's go.

**Built from** (ADR-0002, [skill rulings](skill-rulings.md#friday-to-tickets)):

| Upstream | Piece | What Friday takes |
|---|---|---|
| Matt | `to-tickets` | Tracer-bullet slices, each sized to one fresh session. A prefactor first: "Make the change easy, then make the easy change." The numbered list with its three questions. Publishing blockers first, with native sub-issues and blocking links. Expand, migrate, contract for wide refactors. No file paths or code in tickets, except a prototype snippet that encodes a decision. |
| pstack | `multi-phase-plan` playbook | Skip the plan for a one- or two-file change. Settle open questions by prototype first. Explore in subagents that return pointers, not dumps. A verification block for every unit, cut to ADR-0004's one Live check: here the Finish condition, the Live check words and the Perf rule. The review gate, which becomes the Ship gate marker on UI tickets. Execution waits for the go. |

**Dropped:**

- **From Matt:**
  - the acceptance-criteria checkboxes: an agent ticks those itself, while the Finish condition and Live check are things commands pass or fail;
  - the "Blocked by" text, since GitHub's native links show it;
  - the `ready-for-agent` label, since the frontier script reads blockers and assignees;
  - the integration branch for migrate batches that can't stay green alone (ADR-0012).
- **From pstack:**
  - the plan file and its skeleton;
  - the ten live lanes, the cloud machines and a perf block on every unit;
  - Bugbot, Origin, `/loop 1h` ticks;
  - `check-plan.mjs`, replaced by Friday's smaller `check-tickets` for Friday's own template.

## Frontmatter

```yaml
---
name: friday-to-tickets
description: Break an agreed spec into a Ticket graph of GitHub sub-issues, each with a Finish condition, Live check words and blocking links, once Somya approves the list. Started by /friday.
argument-hint: "<#spec issue>"
disable-model-invocation: true
metadata:
  upstream-matt: "skills/engineering/to-tickets"
  upstream-pstack: "pstack/skills/poteto-mode/playbooks/multi-phase-plan.md"
---
```

- **Codex:** `agents/openai.yaml` sets `policy: allow_implicit_invocation: false`, as Matt's `to-tickets` does.
- **Provenance** and licence notices: plain-string `metadata` keys naming paths at the judged versions, and one `THIRD-PARTY-NOTICES.md` at the plugin root ([`friday-upstream-check.md`](friday-upstream-check.md#provenance), [#30](https://github.com/somyanath/friday/issues/30)).
- **Skill folder:**

  ```
  friday-to-tickets/
    SKILL.md           the steps
    ticket.md          the ticket body and the rule for each section
    wide-refactor.md   expand, migrate, contract
    scripts/
      check-tickets    checks every draft before publishing
      publish          creates the sub-issues blockers first, then wires the blocking links
  ```

## Who does what

| Step | Who | Model |
|---|---|---|
| Read the spec, slice, write the drafts, run the scripts | the planning session | Opus 5.5 |
| Find files, conventions, test commands and entry points | Explore subagents, returning pointers, never pasted dumps | Haiku 5.5 |
| Settle an open question by running something | `friday-prototype` | as that skill says |
| Approve the breakdown, then the drafts | Somya | |

## Steps

1. **Read the spec issue** in full, with its comments, and any [Architecture note](friday-architect.md#the-architecture-note) it links to. Read `GLOSSARY.md` and the ADRs in the area. Ticket text uses glossary words.
2. **Decide whether to plan.** For a one- or two-file change with an obvious approach, it says so, writes `skip: plan (one ticket)` and offers `/friday #<spec issue>`, which routes to `friday-implement`'s one-ticket branch. No tickets are written.
3. **Settle open questions first.** A question the spec leaves open that running something can settle goes to `friday-prototype`, and its written decision goes on the spec issue. Only a product or preference call goes to Somya, with options.
4. **Explore** with Haiku Explore subagents, and look for a prefactor that makes the later tickets easy.
5. **Draft the slices:**
   - **Tracer bullets:** each ticket is a narrow path that works end to end and can be demoed or verified alone, sized to one fresh Sonnet session.
   - **One kind of work per ticket.** This is the entry command's [mixed-work rule](entry-command.md#picking-the-route), applied to each ticket:
     - When a slice's Non-UI part (a schema, an API, a job) can be verified and merged alone, it becomes its own Non-UI ticket. That ticket blocks the Refinement ticket that shows the result.
     - When the Non-UI code exists only to feed this UI, such as a hook or prop used in one place, the slice stays whole as a Refinement ticket.
     - A Non-UI ticket's tracer runs through every layer up to the API or job. Its demo is a request or a command, and its Live check drives the API through Playwright Test's request calls, which keeps ADR-0011.
     - A Refinement ticket is marked for the Ship gate. The graph loop routes it through the design skill's Refinement path, and Somya merges it.
     - A Surface ticket is allowed, but only Somya starts it: the graph loop lists it under `surfaces` and never starts it. The tickets it blocks wait.
   - **Wide refactors** follow [`wide-refactor.md`](#wide-refactors-wide-refactormd).
   - **Shared files** get [blocking links](#shared-files).
   - **Contested work:** when the spec builds a shape whose Architecture note says `Contested: yes`, every ticket that creates or changes the disputed interface (its types, signatures or rules) carries `contested`. A ticket that only calls the interface doesn't. See [`friday-architect`](friday-architect.md#contested).
6. **Approve the breakdown** (approval 1 of 2), Matt's numbered list:

   ```
   1. Store reminder preferences · Non-UI work · blocked by: none
      Delivers: a user's reminder settings save and load through the API.
   2. Send the daily reminder job · Non-UI work · blocked by: 1
      Delivers: users who opted in get one email a day at their chosen hour.
   3. Reminder settings page · Refinement (Ship gate) · blocked by: 1, 2 (shared file: src/routes.ts) · contested
      Delivers: a user turns reminders on and picks the hour from settings.
   ```

   Then it asks Matt's three questions:
   - Does the size feel right: too coarse, too fine?
   - Are the blocking links right: does each ticket depend only on tickets that really gate it?
   - Should any tickets merge or split?

   It repeats until Somya says yes. A link made only by a shared file says so, and Somya can drop it here.
7. **Write the drafts** in the body from [`ticket.md`](#the-ticket-body-ticketmd), saved as `$TMPDIR/friday-to-tickets/<spec issue>/drafts.json`.
8. **Check them** with `scripts/check-tickets <drafts.json>`, and fix every failure it prints.
9. **Approve the drafts** (approval 2 of 2). Every ticket's Finish condition, Live check words, demo and seams, in one message, for one yes. This is the only time Somya sees them before an agent acts: a Fleet session started with `/friday #<ticket>` prints `skip: restate (Finish condition approved on the ticket)` ([entry command](entry-command.md#the-route-line-and-the-restate)).
10. **Publish** with `scripts/publish <spec issue> <drafts.json>`. It never edits or closes the spec issue (Matt).
11. **Reply** and stop. Execution starts only on Somya's go (pstack):
    - the spec issue, and each ticket's number, kind, blockers and `contested`;
    - the frontier: the tickets that can start now;
    - the command that runs the graph: `/friday #<spec issue>`;
    - every `skip:` line.

## The ticket body (`ticket.md`)

```markdown
## Parent
Spec: #<spec issue> · Kind: Non-UI work | Refinement (Ship gate) | Surface (Somya starts it)

## What to build
<the end-to-end behaviour, from the user's side, in glossary words, with no file paths>

## Demo
<one line: what Somya can see or run once this is done>

## Finish condition
<commands, each with the result that passes>. Fails today because <reason>.

## Live check
User path: <steps>. Expected: <result>.

## Seams
<the spec's test seams this ticket tests at>

## Shared files
<path>, also edited by #<n>.

## Perf rule
Metric: <what>. Baseline: measured at the base commit first. Fails when: <number>.

## Architecture
<link to the Architecture note>. Contested: yes | no.
```

| Section | When | Rule |
|---|---|---|
| **Parent** | always | The spec issue and exactly one kind. The issue carries the matching kind label, which `friday-pr` copies to the PR. |
| **What to build** | always | Matt's: the behaviour from the user's side, not a list of layers. No file paths or code, except a prototype snippet that encodes a decision (a state machine, a schema, a type shape), trimmed and marked as from a prototype. |
| **Demo** | always | The answer to "what can I demo when this is done?" (skill rulings). For Non-UI work, a request or command and what it returns. |
| **Finish condition** | always | Commands, each with the result that passes. Never "all tests pass" on its own, and never a duration (glossary). It says why it fails today, but the planner doesn't run it: a blocked ticket's base is `main` after its blockers merge, which doesn't exist yet. The Builder runs it at the real base ([`friday-implement`](friday-implement.md#one-ticket-branch-skillmd) step 3). |
| **Live check** | always | The words the Builder writes the scenario test from, first, failing at base ([#24](https://github.com/somyanath/friday/issues/24)). For a refactor, a tooling change or a dependency bump, it says `No new user path: <refactor \| tooling \| dependency bump>`, and the touched features' map tests stand in. In a repo with no Verification skill, such as Friday's own, it says `No Verification skill: the Finish condition's commands stand in` ([entry command](entry-command.md#fridays-own-repo)). |
| **Seams** | always | The test seams `matt-to-spec` agreed with Somya. `friday-tdd` writes tests there. |
| **Shared files** | only when a [shared-file link](#shared-files) was added | Written on the blocked ticket only. It's the one place a path appears. |
| **Perf rule** | only when the spec names a number | pstack's perf block for one unit: the metric, the base measured first, the number that fails. Both base and head must produce the metric; it never claims a ratio between unlike scenarios. |
| **Architecture** | only for tickets that build an Architecture note's shape | The link, and whether this ticket is Contested. The Builder reads the note's Contract and Scrap if sections. |

- **Labels:** exactly one kind label, plus `contested` where it applies. No triage label.
- **Blocked by** lives only in GitHub's native links.

## Shared files

Up to 3 tickets from one graph run at once, each in its own Fleet session (#12). Two that edit the same file conflict when the second one merges. Resolving that conflict risks dropping the first ticket's change, and it changes the second ticket's patch, so it needs a fresh Verdict (ADR-0013). The graph loop never guesses which tickets will collide: it trusts these links, and falls back to "the second rebases" only when a link was missed ([#23](https://github.com/somyanath/friday/issues/23), ADR-0012).

- **Found:** the Explore subagents return file pointers. The planner predicts which existing files each ticket edits. These are working notes and don't go in the body.
- **Counted:** a hand-written file that two tickets would both edit, such as a route table, a schema, a config file or a shared module.
- **Not counted:**
  - lockfiles and generated files, because the second PR regenerates them when it rebases;
  - files a ticket creates.
- **Direction:** the ticket earlier in dependency order blocks the later one.
- **Written:** a Shared files line on the blocked ticket, `<path>, also edited by #<n>`, and a "shared file" mark beside that link in the breakdown list.
- **Too serial:** when one file would chain three or more tickets, the planner proposes a prefactor ticket first that splits it, such as a route registry where each ticket adds its own file.

## Wide refactors (`wide-refactor.md`)

Matt's exception to vertical slicing, for one mechanical change whose blast radius covers the codebase, such as renaming a column or retyping a shared symbol:

1. **Expand:** add the new form beside the old one, so nothing breaks. One ticket.
2. **Migrate:** move the callers across in batches sized by blast radius (per package, per directory). Each batch is its own ticket, blocked by the expand, and stays green because the old form still exists.
3. **Contract:** delete the old form once no caller is left. One ticket, blocked by every migrate batch.

- **Batches that can't stay green alone** merge into one ticket. There's no integration branch (ADR-0012), so a whole PR always has its own Verdict.
- **Too big for one session:** when that merged ticket is too big for one session, the breakdown list says so and Somya decides. A mechanical change usually fits one session through a find-and-replace script or codemod.
- **Shared files:** migrate batches split by directory rarely share a file. Where they do, the rule above applies.

## Scripts

Both follow the Commands note: JSON output, and errors that say what to do instead.

**`check-tickets <drafts.json>`** checks each draft and prints a pass or fail per check:

- every always-present section exists and isn't empty;
- exactly one kind;
- the Live check has both `User path:` and `Expected:`, or a `No new user path:` line with its reason, or the no-Verification-skill line;
- the Finish condition names at least one command, isn't only "all tests pass", and names no duration;
- each Shared files line names a ticket that's among this ticket's blockers;
- `contested` is set only on a ticket with an Architecture section;
- no file paths outside Shared files and a marked prototype snippet. This one only warns.

**`publish <spec issue> <drafts.json> [--dry-run]`:**

1. Creates each issue as the Agent account (ADR-0007), blockers first, with its kind label and `contested` where set.
2. Links each one as a sub-issue of the spec issue, in that order. Sub-issue order is the frontier's order.
3. Wires each blocking link through GitHub's issue dependencies, using the blocker's database id, not its `#number`.
4. Prints each ticket's number, URL and blockers.

- **Rerunnable:** a rerun with the same drafts skips issues it already created under the spec issue, so a failure partway through is fixed by running it again.
- **`--dry-run`** prints what it would create and link, and writes nothing.

## Calls

`friday-prototype` for open questions; Haiku Explore subagents; `gh` through `scripts/publish`.
