# `friday-research`

**Status:** decided (2026-11-16) in [What do friday-to-tickets, friday-architect and friday-research do, step by step?](https://github.com/somyanath/friday/issues/28). Nothing here is built yet.

**What it is:**

- A Reference skill, open to Claude (ADR-0009). When a decision needs facts from outside the repo, such as docs, APIs, specs or another project's source code, the session writes a narrow brief. A background helper researches it and saves one cited file on a research branch while the session carries on.
- **Who starts it:**
  - `/friday`, for "research X", as a read-only Route ([entry command](entry-command.md#read-only-no-code-no-pr));
  - any session or Playbook step that needs a fact, such as a grilling round ("finding facts is your job") or a wayfinder research ticket.
- **It decides nothing.** It gathers facts for a decision that's made elsewhere.

**Built from** (ADR-0002, [skill rulings](skill-rulings.md#friday-research)):

| Upstream | Piece | What Friday takes |
|---|---|---|
| Matt | `research` | A background agent, "so you keep working while it reads". Primary sources: official docs, source code, specs, first-party APIs. "Follow every claim back to the source that owns it." One Markdown file citing each claim, saved where the repo keeps such notes. |
| pstack | `why`, its `references/epistemics.md` | Every claim sits in one confidence tier. A null result is a result, with what was searched. Confidence words only beside a citation; hedges for inferences. "The sycophancy trap": a guess built into the question is a candidate, not a conclusion. "If no gaps are mentioned, that's suspicious." Recency bias. |

**Dropped:** from `why`:

- its investigator for each connected service, and its playbooks for Linear, Notion, Slack, Datadog, Sentry and Databricks. Friday's projects have none of these;
- its synthesizer subagent;
- its five tier names, which become Friday's four below.

`why`'s git and `gh` history reading went to `pstack-how` (skill rulings).

## Frontmatter

```yaml
---
name: friday-research
description: Research a narrow question against primary sources in a background agent, and save cited findings with confidence tiers as one Markdown file on a research branch. Use when a decision needs facts from docs, APIs, specs or source code outside this repo.
metadata:
  upstream-matt: "skills/engineering/research"
  upstream-pstack: "pstack/skills/why/references/epistemics.md@88d4751"
---
```

- **Open to Claude,** as Matt's `research` is. That's why the description says "Use when".
- **Codex:** `agents/openai.yaml` sets `policy: allow_implicit_invocation: false`, where Matt's sets no policy. Sol's calls in Friday run with no network and never do research, and Codex's skill listing has a budget of 2% of its context window ([skill-evals research](https://github.com/somyanath/friday/blob/research/skill-evals/docs/research/skill-evals.md)).
- **Provenance** and licence notices: plain-string `metadata` keys naming paths at the judged versions, and one `THIRD-PARTY-NOTICES.md` at the plugin root ([`friday-upstream-check.md`](friday-upstream-check.md#provenance), [#30](https://github.com/somyanath/friday/issues/30)).
- **Skill folder:**

  ```
  friday-research/
    SKILL.md          writing the brief, starting the helper, the reply
    brief.md          the brief template
    agent-prompt.md   the helper's instructions: sources, tools, stop rule, tiers and phrasing
    file.md           the research file template
  ```

## Who does what

| Step | Who | Model |
|---|---|---|
| Write the brief, use the result | the calling session | its own |
| Read the sources, write the file, push the branch | one background subagent in its own worktree | Sonnet 5.5 |

- **Sonnet**, because sorting claims into tiers is a judgement call. Haiku is cheaper but weaker at it; Opus is stronger but uses more of the Pro week.
- **A worktree** is a second folder of the same repo, checked out on another branch (the Agent tool's worktree isolation). The helper's commit never switches the branch under the calling session.

## Steps

1. **Write the brief** from `brief.md`:

   ```markdown
   Question: <one sentence>
   Feeds: <the decision, with its issue link>
   Facts needed:
   1. <a question>
   2. …            (at most 6)
   Start from: <URLs, repos, versions, if known>
   Slug: <slug>   (the branch becomes research/<slug>)
   ```

   - **Can't list the facts:** it isn't research. Write `skip: research (no listable facts)`, and it becomes a grilling question or a `pstack-how` question.
   - **More than 6 facts, or two unrelated decisions:** the caller splits them into several briefs, one helper each, all started in one message. The caller splits, because a helper never starts another one (no nesting).
2. **Start the helper:** a background subagent on Sonnet 5.5, with worktree isolation and a fresh context window. It never starts as a fork of the calling session, which would hand it the whole conversation (Matt's `research`, [mattpocock/skills#1341](https://github.com/mattpocock/skills/pull/1341)). Its prompt is `agent-prompt.md` plus the brief. The calling session carries on.
3. **The helper:**
   1. **Branch:** creates `research/<slug>` from `main` in its worktree.
   2. **Reads only primary sources:**
      - official docs, specs and changelogs;
      - first-party APIs and source code at a named version or commit;
      - read-only commands on this machine, such as help text and versions.

      It follows each claim back to the source that owns it. A secondary write-up is only a pointer to a primary source, never a citation.
   3. **Tools:** WebSearch, WebFetch, `gh`, `git` and read-only local commands.
      - **Never** a paid connector. Firecrawl, for one, bills each request against the ₹4000 cap.
      - **Never** a command that spends model usage, such as an eval, `claude -p` or `codex exec`.
      - **Never** writes anywhere except its one file.
   4. **Stop rule:** it stops when every listed fact has an answer with a tier, or a Null. Anything else worth knowing goes in "Seen, not chased", one line each, and isn't followed up.
   5. **Writes the file** from [`file.md`](#the-file-filemd), then checks it before finishing:
      - every claim is cited, or it moves down a tier;
      - its wording matches its tier;
      - any guess built into the question was checked, not just confirmed;
      - no code is cited as evidence of its own purpose;
      - a file with no Null at all is suspicious, so it looks again.
   6. **Commits** only that file to `research/<slug>` and pushes it. Never to `main`, and never a PR.
   7. **Returns** the branch, the file path and the short answer.
4. **The caller** posts a context pointer on the issue: the short answer and a link to the file on its branch. Then it uses the facts. It never rewrites the tiers (`why`: "do not rewrite the confidence language").

## Confidence tiers

Every claim sits in exactly one tier. These are `why`'s tiers renamed and merged to the four Friday's research already used ([#33](https://github.com/somyanath/friday/issues/33)). Research reads documentation rather than an author's intent, and a pure guess doesn't belong in a research file.

| Tier | Meaning | `why`'s tier | Wording |
|---|---|---|---|
| **High** | A primary source states it, or it was seen on this machine. | Direct | Plain, present tense, with the citation beside it |
| **Medium** | It follows directly from primary sources, but none states it outright. | Supported | Names each source it rests on |
| **Low** | An inference with a gap that only a real run or a person could close. | Inferred, Speculative | Hedged ("appears to", "likely"), with the reasoning shown |
| **Null** | Looked for and not found. A null result is a result. | Unknown | Says exactly what was searched, where, and with which terms |

- **Confidence words** ("because", "fixes", "was designed to") appear only next to a citation.
- **When two sources disagree,** both are shown with their citations. The helper doesn't pick the tidier one.
- **A newer source isn't automatically right.** It says which version or date each source describes.

## The file (`file.md`)

Saved as `docs/research/<slug>.md` on `research/<slug>`, in every repo. This follows the shape of the skill-evals research.

```markdown
# <Topic>: <the question in a few words>

Research for "<issue title>" (<repo>#<n>). Read <date>. It gathers facts for <the decision> and decides nothing.

**Sources.** <each kind of source, with versions, commits and dates>

**Confidence tiers.** High, Medium, Low, Null (see friday-research).

## Short answer
- <one bullet per listed fact, with its tier and source key>

## 1. <fact 1>
…

## Seen, not chased
- <one line each>

## Sources
- [key] <URL or command>, read <date>
```

- **In a project repo,** which is public, the file cites only public sources. It never quotes Friday's files, Project records or anything else private (the map's Visibility note).
- **Research branches are kept,** because issues link to them, and are never merged. The weekly sweep must leave `research/*` alone ([Which recurring jobs does Friday run, on which mechanism, and what does the weekly sweep do?](https://github.com/somyanath/friday/issues/35)).

## Calls

None. It starts one background subagent.
