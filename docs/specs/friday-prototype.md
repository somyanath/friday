# `friday-prototype`

**Status:** decided (2026-11-25) in [What do friday-debugging and friday-prototype do, step by step?](https://github.com/somyanath/friday/issues/27). Nothing here is built yet.

**What it is:**

- A Reference skill, open to Claude (ADR-0009). It settles one open decision with a Prototype: throwaway work kept on its own branch, never merged, of which only the decision moves into the real code.
- **Who starts it:**
  - `/friday`, for "an open logic question" in Non-UI work ([route table](entry-command.md#non-ui-work));
  - the design skill's Refinement path, for "which feels better?" ([`design-skill.md`](design-skill.md#refinement-path));
  - `friday-to-tickets`, for a question a spec leaves open that running something can settle ([`friday-to-tickets.md`](friday-to-tickets.md));
  - `matt-wayfinder`'s prototype tickets, in Friday's own repo;
  - Claude, when a decision in front of it fits the description.
- **Never a Surface,** which goes through the design skill's Fleet.
- **No decision, no prototype** (pstack). If it can't name the decision in one sentence, it builds nothing and says so.

**Built from** (ADR-0002, [skill rulings](skill-rulings.md#friday-prototype)):

| Upstream | Piece | What Friday takes |
|---|---|---|
| Matt | `prototype` at `5863806`, with `LOGIC.md` | Pick the branch by the question. Throwaway from day one, marked as such, next to the code it's for. Trivial to run, no persistence, no polish, the state always visible. The logic demo: one HTML file, a pure module that could lift out, free-play buttons and guided walkthrough tabs, in domain language. Capture: the prototype on a throwaway branch with a pointer from the issue, and the answer written down. |
| pstack | `prototype` playbook | "No decision means no prototype." For an empirical fork, the smallest script that exercises the question, where "the observation is the test". Variations the user didn't ask for. The reply says plainly it's throwaway. |
| pstack | `principle-exhaust-the-design-space` | 2–3 competing versions compared side by side, behind one switcher |
| Emil | `emil-prototype`, called in place | Every UI question, done entirely his way (ADR-0008) |

**Dropped:**

- Matt's `UI.md`, and pstack's visual prototypes in vanilla HTML: UI questions go to `emil-prototype` (`prototype` is off, [skill rulings](skill-rulings.md#emil-kowalski-44));
- pstack's reference gathering and moodboard: an open visual direction is a Surface;
- pstack's "present a recommendation" for feel questions: Somya decides those ([below](#who-decides)).

## Frontmatter

```yaml
---
name: friday-prototype
description: Settle one open decision with a throwaway build, kept on a prototype branch and never merged. Use when a logic or state-model question needs clicking through, when an experiment can answer an empirical fork, or when a UI question needs versions behind a live picker.
metadata:
  upstream-matt: "skills/engineering/prototype"
  upstream-pstack: "pstack/skills/poteto-mode/playbooks/prototype.md, pstack/skills/principle-exhaust-the-design-space"
---
```

- **Open to Claude,** as Matt's `prototype` is, so `friday-to-tickets` or a grilling round can start it mid-task. Its description is scoped to "one open decision" so it doesn't compete with `emil-prototype`'s long trigger list. Emil's skills never start on their own in Friday projects anyway ([skill rulings](skill-rulings.md#rules-for-emils-skills)).
- **Codex:** `agents/openai.yaml` sets `policy: allow_implicit_invocation: false`. Sol judges and never prototypes.
- **Provenance** and licence notices: plain-string `metadata` keys naming paths at the judged versions, and one `THIRD-PARTY-NOTICES.md` at the plugin root ([`friday-upstream-check.md`](friday-upstream-check.md#provenance), [#30](https://github.com/somyanath/friday/issues/30)).
- **Skill folder:**

  ```
  friday-prototype/
    SKILL.md        no decision, no prototype; pick the branch; the branch and file rules; the decision record
    demo.md         the logic demo (Matt's LOGIC.md)
    experiment.md   the experiment
  ```

## Steps

1. **Name the decision** in one sentence, with the options if they're known. None: stop ("no decision, no prototype").
2. **Pick the branch** by the question:

   | The question | Branch | Example |
   |---|---|---|
   | What should this look like, or which feels better? | **UI**: `emil-prototype` | "slide-in or scale-in for the toast?" |
   | Does this logic or state model feel right? | **Demo** (`demo.md`) | "does the refund state machine allow cancel after a partial refund?" |
   | Which approach meets a measurable bar? | **Experiment** (`experiment.md`) | "does streaming the CSV keep a 10k-row import under 2 s?" |

   When it's ambiguous and Somya isn't there, it follows Matt: a page or component means UI, a backend module means logic, and it states the assumption at the top.
3. **Build, show, decide, record,** as the branch says below.

## UI branch

`emil-prototype`, in place and unedited, entirely Emil's way (ADR-0008):

- his recon and loadout, his picker copied verbatim, and 3 variants that differ on named axes;
- every variant fully working, with real materials and the worst content;
- his table with no favourite. A recommendation only when Somya asks;
- Somya picks in the browser, never the agent;
- his written decision, rejected options included, then the prototype surface deleted (his Phase 7).

What Friday adds around it:

- **Where it runs:** on the job's own branch (the Refinement path's `refinement/<issue>-<slug>`), in Emil's throwaway `/proto` route or in-place branch. No `prototype/*` branch: Emil deletes the surface, and squash merges keep it out of `main`.
- **Screenshots** of each variant at both sizes (`desktop` 1440×900, `phone` 390×844) by a one-off Playwright script on the Chrome the Verification skill's `launch --dev` starts, since a `/proto` route isn't in the feature map. They go on the issue with the decision.
- **The written decision goes on the issue.**
- **Then** the Refinement path builds the winner (its step 3, "new behaviour").

## Demo branch (`demo.md`)

Matt's logic prototype, for a question about feel: does this state model or data shape hold up when pushed through real cases?

1. **State the question** in a visible intro at the top of the page, not only in a comment.
2. **The logic in a pure module:** a reducer, a state machine, a set of pure functions or a small class, whichever fits the question. No DOM, no `document`, no handlers reaching inside it. It sits between two marker comments:

   ```js
   // PROTOTYPE MODULE: lift from here
   …
   // PROTOTYPE MODULE: end
   ```

   - **"Which of these models?":** 2–3 modules behind one switcher in the same file (`exhaust-the-design-space`), each labelled with its name.
3. **One self-contained HTML file,** plain HTML, CSS and JS, no framework, no bundler, no server, opened by double-click. In domain language. Top to bottom:
   1. the title and the question;
   2. the current state as a readable panel, re-rendered after every click, with what just changed called out;
   3. free-play buttons, one per action;
   4. guided walkthrough tabs, one scenario each: the happy path, a tricky edge case, and an attempt at something that should be illegal. Each starts from a known state.

   Clean type, generous spacing, one accent colour, no animation.
4. **Hand it over:** the reply gives the file's full path and opens it. Somya clicks through. New actions or scenarios get added when asked.
5. **Somya decides** ([below](#who-decides)).

## Experiment branch (`experiment.md`)

pstack's smallest script, for an empirical fork that running something answers objectively.

1. **Write the bar first:** what's measured, and which result picks which option ("under 2 s at p50 on 10k rows, median of 5 runs").
2. **The smallest script** that exercises the question: one file, the real code where it can be imported, in-memory or a scratch store named `PROTOTYPE, wipe me` when the question is about persistence. No tests, no abstractions.
3. **Run it** and capture the output, the timing or the log. "The observation is the test." A timing goes through `friday-debugging`'s `benchmark-checklist.md` before it counts.
4. **The agent decides** from the evidence ([below](#who-decides)).

## Who decides

| Branch | Who decides | Why |
|---|---|---|
| UI | Somya, in the browser | ADR-0008, and the ruling |
| Demo | Somya, by clicking through | A feel question has no objective answer |
| Experiment | The agent, from the observed evidence. Somya can overrule | It's objective, as `friday-to-tickets` says: "only a product or preference call goes to Somya" |
| A `matt-wayfinder` prototype ticket, any branch | Somya | [skill rulings](skill-rulings.md#owned-copies-with-edits) |

## Branch and files (demo and experiment)

- **Branch:** `prototype/<issue>-<slug>`, cut from `main` in its own worktree, so the session's working branch never moves (as `friday-research`'s helper does).
- **Files,** next to the code they're for, named so a reader sees they're a prototype (Matt):
  - demo: `<module folder>/<slug>.prototype.html`;
  - experiment: `<module folder>/<slug>.prototype.<ext>`.

  In Friday's own repo, where a wayfinder prototype may be an outline or a rough take rather than code, the file goes beside the spec it's for.
- **Committed and pushed,** never merged and never a PR. A project's repo is public, so a prototype holds only the project's own code and made-up data, never anything of Friday's.
- **Kept:** issues link to them, so the weekly sweep leaves `prototype/*` alone, as it does `research/*` ([Which recurring jobs does Friday run, on which mechanism, and what does the weekly sweep do?](https://github.com/somyanath/friday/issues/35)).
- **Never lifted by this skill.** Its job ends with the decision. The build that follows lifts the module test-first under `friday-tdd`: `friday-implement`, or a `friday-to-tickets` ticket that carries it as a marked prototype snippet.

## The decision record

Posted on the issue, in Emil's Phase 7 shape for every branch:

```markdown
**Decided from a prototype:** <question>
- **Picked:** <the option>, by <Somya | the agent, from the evidence>
- <the values or rules that carry into the real code>
- **Rejected:** <each option, with why>
- **Evidence:** <screenshots, the walkthrough that settled it, or the observed output>
- **Prototype:** <branch@commit and path> (demo, experiment), or "deleted after the pick" (UI)
```

The rejected options are the part that saves the most time later (Emil).

## Reply

The branch taken, the variants or versions explored, the evidence, the decision (or "waiting for Somya's pick", with where to open it), the prototype's path and branch, and a plain "this is throwaway".

## Calls

`emil-prototype`; the Verification skill's `launch`; `friday-debugging`'s benchmark checklist for timings.
