# `friday-architect`

**Status:** decided (2026-11-16) in [What do friday-to-tickets, friday-architect and friday-research do, step by step?](https://github.com/somyanath/friday/issues/28). Nothing here is built yet.

**What it is:**

- The Playbook (ADR-0009) that settles a new module shape or interface for Non-UI work before any code is written. Four drafts are written in parallel and scored against a rubric. A blind Cross-judge from the other family recommends one, Somya picks, and the result is an Architecture note on the job's issue. Only `/friday` or Somya starts it.
- **"Architect", not "design",** because "design" in Friday means the UI design process. The [design skill](design-skill.md) is a separate thing and this skill doesn't touch it.
- **Where it's entered from:**
  - `/friday`, for "a new module shape or interface" ([entry command](entry-command.md#non-ui-work));
  - a Builder that stops because a new module shape is outside its ticket ([`friday-implement`](friday-implement.md#who-does-what));
  - `friday-implement`'s refactor branch, when the work turns out to be a redesign;
  - multi-session planning, when the spec needs a new shape.
- **It stops at the agreed shape.** It never writes the code. Sonnet Builders do that through `friday-implement` or [`friday-to-tickets`](friday-to-tickets.md) (#8: Opus judges, Sonnet builds).
- **It never runs unattended,** because Somya picks. The session is Opus 5.5.

**Built from** (ADR-0002, [skill rulings](skill-rulings.md#friday-architect)):

| Upstream | Piece | What Friday takes |
|---|---|---|
| Matt | `codebase-design`, its `DESIGN-IT-TWICE.md` | Frame the problem for the human while the drafts run. 3 or more drafts in parallel, each with a different constraint. The five-part output. Compare on depth, locality and seam placement. "Be opinionated: the user wants a strong read, not a menu." The human picks. The vocabulary, through `matt-codebase-design`. |
| pstack | `architect`, with its `references/` | Ground first: "Naming a file isn't grounding." At least two whole-shape alternatives. The eight red flags. "Assume the next contributor is an agent that sees only the files it opened." The runner prompt, caller's usage first. The rationale template. "The synthesized sketch is the contract." The signs that a design should be scrapped. |
| pstack | `arena` | A rubric the drafts never see. All seats started at once. One cross-judge from another family, scoring by label. Read every draft before picking, criterion by criterion. Base and graft by hand. If the drafts converge, ship the consensus; if they diverge wildly, reframe. The synthesis note. |

**Dropped:**

- `architect`'s Implement and Scrap phases as steps of this skill. They become the [Contract and Scrap if](#for-the-builder) sections a Builder follows.
- The `pstack-models.mdc` runner lines and Grok seats. Sol through Codex takes the other-family seat (ADR-0001).
- Phase C's "no human checkpoint" default. Somya always picks.
- Running `interrogate` on the sketch.
- The "scaffold first" commit of empty functions. The first ticket builds the shape along with its first real caller.
- A worktree for each draft, since drafts are text.

## Frontmatter

```yaml
---
name: friday-architect
description: Design a new module shape or interface four ways in parallel, score the drafts blind, and write the Architecture note for the shape Somya picks. Started by /friday.
argument-hint: "[#issue]"
disable-model-invocation: true
metadata:
  upstream-matt: "skills/engineering/codebase-design/DESIGN-IT-TWICE.md"
  upstream-pstack: "pstack/skills/architect, pstack/skills/arena"
---
```

- **Codex:** `agents/openai.yaml` sets `policy: allow_implicit_invocation: false`. Sol's seats and the Cross-judge get the file to read named in their prompt.
- **Provenance** and licence notices: plain-string `metadata` keys naming paths at the judged versions, and one `THIRD-PARTY-NOTICES.md` at the plugin root ([`friday-upstream-check.md`](friday-upstream-check.md#provenance), [#30](https://github.com/somyanath/friday/issues/30)).
- **Skill folder:**

  ```
  friday-architect/
    SKILL.md                   the steps
    references/
      red-flags.md             pstack's eight red flags
      runner-prompt.md         pstack's runner prompt, Matt's five-part output, a slot for the seat's constraint
      rubric.md                the four fixed criteria, and how to add one or two
      judge-prompt.md          the Cross-judge's instructions
      architecture-note.md     the Architecture note template
    schemas/
      judge.json               the Cross-judge's answer
  ```

## Who does what

| Step | Who | Model |
|---|---|---|
| Ground, frame, score, recommend, graft, write the note | the session | Opus 5.5 |
| Find files and read code for the grounding | `pstack-how`, with Explore subagents | Haiku 5.5 |
| Seats 1 and 2 | background subagents | Sonnet 5.5 |
| Seats 3 and 4 | `codex exec`, read-only sandbox, no network | GPT-6.1 Sol |
| Cross-judge | one `codex exec` call, read-only sandbox, no network, answering `schemas/judge.json` | GPT-6.1 Sol |
| Pick the base and the grafts | Somya | |

## Steps

1. **Open the todo list,** one item per step, with this file's path first (ADR-0009).
2. **Ground.** Run `pstack-how` over every subsystem the new code touches. When the shape changes who owns what or how layers stack, include its "why is it built this way" history reading, so the old reasons become constraints rather than guesses (pstack `architect` Phase A).
   - The output is the architectural explanation plus the constraints: existing types to work with, callers that can't break, and invariants that cross the boundary.
   - Skip this only for greenfield work with nothing around it: `skip: ground (greenfield)`.
3. **Frame,** for Somya (Matt's step 1):
   - the constraints any interface must meet;
   - the dependencies, and which of `matt-codebase-design`'s dependency categories each falls into;
   - a rough code sketch that makes the constraints concrete. It's not a proposal.
   - the [rubric](#the-rubric).

   It shows this and goes straight on to step 4. Somya reads while the drafts run.
4. **Draft: four seats, started at once** (arena Phase B). Every seat gets the same task, the same grounding, `references/runner-prompt.md` and one constraint (Matt's):

   | Seat | Model | Constraint |
   |---|---|---|
   | 1 | Sonnet 5.5 subagent | Minimise the interface: one to three entry points, the most leverage per entry point. |
   | 2 | Sonnet 5.5 subagent | Optimise for the most common caller: make the default case trivial. |
   | 3 | Sol, `codex exec` | Maximise flexibility: support many use cases and extension. |
   | 4 | Sol, `codex exec` | Ports and adapters for dependencies that cross the seam. When nothing crosses a seam, the bare task with no constraint, which is arena's way of getting variety from the model alone. |

   - **Seats 1 and 2 start with a fresh context window,** never as a fork of the session. A fork carries the session's conversation, and with it the framing the four constraints are there to break (Matt's `codebase-design`, [mattpocock/skills#1341](https://github.com/mattpocock/skills/pull/1341)).
   - **Each draft gives Matt's five parts:**
     1. the interface: types, methods and parameters, plus invariants, ordering and error modes;
     2. a usage example;
     3. what sits behind the seam;
     4. the dependency strategy and adapters;
     5. the trade-offs.

     It writes the caller's usage first and derives the types from it (pstack's runner prompt), and adds a short rationale naming what it rejected (arena).
   - **The runner prompt keeps pstack's line:** "Converging on a safe-looking middle defeats the exploration."
   - **Where drafts go:** each is written to its own folder under `$TMPDIR/friday-architect/<issue>/`. A Sol seat's answer is saved from `codex exec`'s last message; check the flag name at build time.
   - **A seat that returns nothing:** carry on and note the dropout (arena). With fewer than two drafts, stop and tell Somya, because pstack requires two whole-shape alternatives.
5. **Screen** each draft against `references/red-flags.md`. A draft that trips a flag goes back to its seat once, with the flag named. If it still trips it, it's dropped, and the note says why.
6. **Shuffle and judge** (arena Phase C), once every draft is in:
   - The drafts get shuffled letters A–D, and anything that names a family or model is removed.
   - The mapping goes in `mapping.json` in the temp folder. The session reads it only at step 9.
   - The Cross-judge reads `references/judge-prompt.md`, the rubric and the drafts by letter. For each draft it gives a 1–5 score with a one-line reason on each criterion, then a recommended base and why.
   - It runs while the session reads the drafts.
7. **Score and recommend** (arena Phase D):
   - The session reads every draft end to end and scores each criterion, not on overall feel, then compares its scores with the Cross-judge's. Where they disagree, it reads both reasons before deciding.
   - **Drafts converge on one shape:** that's strong agreement. It recommends the shared shape, and there's nothing to graft.
   - **Drafts diverge wildly:** the framing was too loose. It reframes at step 3 and reruns step 4 rather than averaging the drafts.
   - **Otherwise:** it recommends a base, the one a future maintainer can extend most easily without breaking its invariants. When two tie, it prefers the smaller interface or the cleaner seam. It adds one or two grafts from each other draft, each named by letter.
8. **Somya picks,** blind:
   - Each draft is presented in turn, by letter.
   - They're compared in prose on depth, locality and seam placement (Matt's step 3).
   - Then the rubric table with both sets of scores, the Cross-judge's recommended base and its reason, and a firm recommendation.

   Somya picks a base and approves, drops or adds grafts. If Somya pushes back on the shape itself, that's new grounding: it goes back to step 2 (pstack `architect` Phase C).
9. **Graft and write the note:**
   - It folds each approved graft in by hand, so the result holds together as one design (arena Phase E, `redesign-from-first-principles`). It never pastes a graft in mechanically.
   - It checks that the usage and the type sketch agree. Where they differ, the sketch changes to match the usage.
   - It reads `mapping.json` and writes the [Architecture note](#the-architecture-note) as a comment on the job's issue. Its Candidates section reveals each draft's family. This is the Family reveal, as at the Variant gate (ADR-0005).
10. **Mark Contested work.** When the Cross-judge's recommended base isn't the base Somya picked, see [Contested](#contested).
11. **Domain docs:** new terms go into `GLOSSARY.md` through `matt-domain-modeling`. It offers an ADR only when the shape is hard to reverse, would surprise a later reader, and came from a real trade-off.
12. **Hand on:**
    - It deletes the temp folder.
    - It names the next Route. One session of work: `friday-implement` on the job's issue. Several sessions: `friday-to-tickets` with the note as input, after `matt-to-spec` if there's no spec yet.
    - It starts that Route on Somya's yes.

**Reply:** the picked shape in one paragraph, the note's link, Contested yes or no, the next Route, and every `skip:` line.

## The rubric

Arena's rubric, written in `references/rubric.md`. The drafts never see it; Somya sees it in the framing.

| # | Criterion | From | Scores high when |
|---|---|---|---|
| 1 | **Depth** | Matt's leverage; pstack's interface depth | A lot of behaviour sits behind a small interface. Learning the interface saves a caller from learning the implementation. |
| 2 | **Locality** | Matt | A likely future change lands in one place, not across every caller. |
| 3 | **Seam placement** | Matt | Seams sit only where something really varies. "One adapter means a hypothetical seam. Two adapters means a real one." |
| 4 | **Agent-proof** | pstack `architect` | A change that looks right from one file is right for the whole repo. An agent copying the nearest example can't pick a wrong way. |
| 5–6 | **One or two from the grounding** | arena | A constraint from step 2, such as "existing `Order` callers keep compiling". |

- **Scale:** 1 to 5 on each criterion, with a one-line reason.
- **The red flags are a screen, not a score** (step 5).

## Contested

[Contested work](../../GLOSSARY.md) gets a second seat on its Verdicts ([`friday-review`](friday-review.md#the-second-seat-on-contested-work)).

- **When:** the Cross-judge's recommended base isn't the base Somya picked. Grafts don't count: what matters is which draft the build starts from.
- **The note says** `Contested: yes`. It names the disputed interface (the modules and types under Shape) and gives the Cross-judge's reason.
- **Which tickets carry the `contested` label:** those that create or change the disputed interface, meaning its types, signatures or rules.
  - Tickets that only call it don't carry the label.
  - On the one-session path, the job's issue gets the label.
  - In a Ticket graph, `friday-to-tickets` applies it when it publishes, and shows it in its breakdown list.
- **How long:** for this job or graph only. Later work on the same module is ordinary.

## The Architecture note

Posted as a comment on the job's issue, from `references/architecture-note.md`. It follows pstack's rationale template and arena's synthesis note, plus three sections of Friday's own: Contract, Scrap if and Candidates.

```markdown
## Architecture note

Picked by Somya on <date>. Contested: yes | no.

### Problem
<what this is for, and the constraints the grounding found>

### Usage (caller's view)
<the README a caller reads, and two or three real call sites>

### Shape
<types and signatures as code; the load-bearing decisions; the invariants the types encode;
where validation lives; what the shape deliberately doesn't do; what complexity the interface hides>

### Contract
This shape is the contract. A Builder who needs something it doesn't allow for, such as a new
parameter or a type escape hatch, records it in the Decision trail and the PR. It doesn't absorb it silently.

### Scrap if
<pstack's signs, plus any specific to this shape>. A Builder who sees one stops as `stuck`,
and `/friday` sends the work back to friday-architect.

### Synthesis decision
Base: <letter> (<family>), because <reason>. Grafts: <idea> from <letter>. Rejected: <what, and why>.
Cross-judge: recommended <letter>, because <reason>. <When contested: the interface it covers.>

### Candidates
<letter> · <family> · <constraint>: <one paragraph each, including dropouts and drafts dropped at the screen>

### Trade-offs accepted
- We accept <X> in exchange for <Y>.

### Alternatives considered
<at least one other shape and why it lost, judged on interface depth>

### Open questions and risks

### Next step
<the first thing to build against the shape>
```

- **Scrap if** starts from pstack's list:
  - the same shape of workaround appearing across unrelated code;
  - several unrelated edge cases that each need a special branch;
  - types that need escape hatches (`any`, casts, optional fields that are always set) to compile;
  - a "we need a lock" moment where the shape said the state wasn't shared;
  - callers having to know the module's internal rules;
  - two or more independent deviations of the same kind.

  One edge case doesn't condemn a shape. The signal is a pattern.
- **The note is public** like the issue it's on, since projects are public. It holds only the project's own code and reasoning.
- **Drafts aren't kept.** The temp folder is deleted, and each draft lives on as its Candidates paragraph.

## For the Builder

`friday-implement` reads the note through the ticket's Architecture section.

- **Contract:** a departure from the shape goes in the Decision trail and the PR body, and the Verifier's spec call sees it there.
- **Scrap if:** a sign from the list is a stop under the [stop rule](friday-implement.md#one-ticket-branch-skillmd). The ticket stops as `stuck` with the reason "the shape doesn't hold" and a pointer to the evidence. `/friday` routes the work back here, and the next run follows pstack's scrap steps:
  1. re-run `pstack-how` over what was built;
  2. redesign as if the new constraints had been there from day one;
  3. subtract before adding, so the new sketch is smaller than the old one before it grows.
- **Unattended:** a Builder in an Unattended run, or in a graph with Somya away, that needs a new interface stops as `stuck` with "needs friday-architect". Somya starts that later with `/friday`.

## Known overlap

`matt-codebase-design` keeps Matt's own `DESIGN-IT-TWICE.md` unchanged, as ruled ("unchanged apart from names"). `friday-architect` calls it only for its vocabulary and dependency categories. If Claude ever starts that reference skill on its own to compare interfaces, it runs Matt's version: Claude-only drafts, no Cross-judge, no note. [How does Friday prove its skills trigger when they should and improve results?](https://github.com/somyanath/friday/issues/34) checks for this.

## Cost

One Opus session, two Sonnet drafts, and three Sol calls (two drafts and the Cross-judge). Not measured yet. For scale, Discover's four Opus helpers used about 5% of Claude's week ([#21](https://github.com/somyanath/friday/issues/21)), and 11 Sol runs used under 1% of a week's Codex limit ([#14](https://github.com/somyanath/friday/issues/14)). The first real run records its share of each in the Decision trail.

## Calls

`pstack-how`, `matt-codebase-design`, `matt-domain-modeling`, `pstack-principles` (`redesign-from-first-principles`, `subtract-before-you-add`, `separate-before-serializing-shared-state` and the others the runner prompt names), and Codex.

pstack's `architect` cites `exhaust-the-design-space` for "design it twice". That principle was merged into `friday-prototype` ([skill rulings](skill-rulings.md#principles-24)), so its rule lives here as step 4's four seats and step 4's two-draft minimum.
