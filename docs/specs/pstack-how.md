# `pstack-how`

**Status:** decided (2026-11-17) in [How are owned copies made and kept current?](https://github.com/somyanath/friday/issues/30). Nothing here is built yet.

**What it is:**

- **A Playbook** (ADR-0009) that explains code without changing it: "how does X work", "where should this live", "why is it built like this", "should we do X or Y". `/friday` routes these to it as a read-only Route ([entry command](entry-command.md#read-only-no-code-no-pr)).
- **It writes no code and opens no PR.** When the question turns out to come before a code change, it hands back to `/friday` to route the change.

**Built from** (ADR-0002, [skill rulings](skill-rulings.md#owned-copies-with-edits)). Every source is pstack, so the prefix is `pstack-`.

| Piece at `bf0c7cd` | What Friday takes |
|---|---|
| `how` | The questions it answers; "if the scope is ambiguous, state your interpretation and explore"; the brief's target, "a senior engineer unfamiliar with this area could read and walk away with a solid mental model" |
| `teach` | Decide the few things Somya should walk away understanding, from why they ask. A plain definition first, then how it works, then the reasons. The concrete mechanism, not a metaphor. No quizzes, pacing theatre or framing labels. Build a picture up one part at a time. Written through `pstack-unslop`. |
| `poteto-mode/playbooks/investigation.md` | Read-only; the write-up's headings; a trade-off table when choosing; hand back before any code change |
| `why` (a cut piece) | Its history rule: answer from the record, cite what the authors wrote, mark guesses, say what the record doesn't answer ([#36](https://github.com/somyanath/friday/issues/36)) |

**Dropped:**

- `how`'s one Task subagent that explores and explains in one pass ([#1236](https://github.com/cursor/plugins/pull/1236)). The explainer has to be the session Somya talks to, so follow-ups work.
- Cursor's `generalPurpose` type and `readonly` flag.
- `teach` running `how` and `why` as separate skills, and its generated whiteboard images.
- `teach`'s "smallest complete answer first, then stop" when Somya asks live. Somya wants the detail every time.
- `investigation`'s throughput checkpoint line.
- `why`'s confidence tiers, which stay in `friday-research`.

## Frontmatter

```yaml
---
name: pstack-how
description: Explain how code works, where something should live, or why it is built this way, from the code and its record, without changing anything. Started by /friday.
argument-hint: "<question>"
disable-model-invocation: true
metadata:
  upstream-pstack: "pstack/skills/how, pstack/skills/teach, pstack/skills/poteto-mode/playbooks/investigation.md, pstack/skills/why"
---
```

- **Codex:** `agents/openai.yaml` sets `policy: allow_implicit_invocation: false`.
- **Provenance** and licence notices: [`friday-upstream-check.md`](friday-upstream-check.md#provenance).
- **Skill folder:**

  ```
  pstack-how/
    SKILL.md        the steps and the reply
    explorer.md     the Explore subagent's brief and report headings
    history.md      the record rule and where Friday's record lives
    explaining.md   teach's explaining and style rules, and pictures
  ```

## Who does what

| Step | Who | Model |
|---|---|---|
| Scope the question, explain, answer follow-ups | the session Somya is talking to | its own |
| Explore one part of a subsystem | 2–4 of Claude Code's Explore subagents, fresh context, read-only | Haiku 5.5 |

Haiku searches and Opus judges ([#8](https://github.com/somyanath/friday/issues/8)). Subagents start with a fresh context, not a fork of the session ([#36](https://github.com/somyanath/friday/issues/36)).

## Steps

1. **Scope.** State how the question is read if it could mean two things, and go on (`how`). Decide the few things Somya should come away understanding, from why they're asking: about to change it, reviewing it, debugging it, or new to it (`teach`).
2. **Explore.**
   - **A small question,** such as one function or one module, the session reads itself.
   - **A subsystem:** the session splits the question into 2–4 parts and gives each to an Explore subagent. Each reports under fixed headings:
     - **Part:** the part of the question it took;
     - **Findings:** each with `file:line`;
     - **How it connects:** to the parts next to it;
     - **Not found:** what it looked for and couldn't find.
   - The session judges which case applies.
3. **History,** for "why is it built this way?". Answer from the record, not the code: the commits and PRs that brought the code in and changed it, the issue each PR closed, and what the authors wrote there. Friday's record also counts:
   - ADRs and Architecture notes;
   - Gate records and the Project record, in Friday's repo through `FRIDAY_CHECKOUT`;
   - the Surface's Design language.

   Cite what the authors wrote, mark a guess as a guess, and say what the record doesn't answer. No confidence tiers.
4. **Explain.** The reply is the same whether or not Somya is there:
   - **First, the direct answer,** in one or two sentences, with no label in front of it ("TL;DR", "the key insight"). For example: "It reads the project's Autonomy level; at attended it always asks you."
   - **Then the full write-up,** under Overview, Key concepts, How it works, Where things live and Gotchas, citing `file:line`. A heading with nothing to say is left out.
   - **A choice between options** ends with a trade-off table.
   - **"short"** in Somya's question, as in "how does the merge hook work, short", gives only the direct answer.
   - **Follow-ups** go deeper on the part Somya asks about.
   - **With nobody there,** such as a Fleet session whose ticket is a question, the write-up goes where the job says, usually a comment on its issue, without an offer to go deeper.
5. **Hand back** if answering showed the question comes before a code change: say so, and leave routing the change to `/friday` (`investigation`).

## How it explains

From `teach`, in `explaining.md`:

- **A plain definition first:** name the thing, say what it is in general, give its common name if it has one, then tie it to the code in front of Somya.
- **The mechanism, not a metaphor.** Walk through what happens as a user or caller does the thing when that is what makes it land. A list of functions is reference, not explanation.
- **No quizzes, and no pacing theatre** ("here is the tricky part", "pause").
- **Written through `pstack-unslop`.**

**Pictures:**

- **None generated.**
- **In a terminal reply,** ASCII, because the terminal shows Mermaid as raw text.
- **In a write-up posted to GitHub,** Mermaid, which GitHub renders.
- **For a question about layout,** a screenshot from the project's Verification skill.
- **Anything with three or more moving parts** is drawn as a short series, each picture adding one part to the last, never one picture with everything at once (`teach`).

## Handed on

- **[How does Friday prove its skills trigger when they should and improve results?](https://github.com/somyanath/friday/issues/34):** whether the reply shape and the small-or-subsystem split work, once evals exist.
