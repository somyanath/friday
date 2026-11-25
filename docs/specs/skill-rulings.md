# Skill rulings

**Status:** decided (2026-10-23) in [Which installed skills does Friday keep, cut, merge or replace?](https://github.com/somyanath/friday/issues/10). Nothing here is built yet.

A Ruling for every piece of the three upstreams Friday draws on, and a must-do list for every new skill the rulings create. The entry command ([#11](https://github.com/somyanath/friday/issues/11), specified in [`entry-command.md`](entry-command.md)) decides when each skill runs and how playbooks are wired; the design skill ([#15](https://github.com/somyanath/friday/issues/15)) decides what it does in each phase. Full specs for the new skills stay in the map's **New skills beyond the design skill** fog until they are written; long sections here move to their own spec files then.

## Versions judged

These are the reviewed-to points for the Upstream check and the baseline for its Emil section (ADR-0002). Once built, they live in `upstreams.json` and this table points there ([`friday-upstream-check.md`](friday-upstream-check.md#the-record-upstreamsjson)).

| Upstream | Version | Pieces |
|---|---|---|
| Matt Pocock's skills | `github.com/mattpocock/skills` at `5863806dd4e15c63174bee4e7515a4256792ecfa` (2026-11-12, after v1.3.2) | 39: 20 engineering, 7 productivity, 8 in-progress, 4 misc |
| pstack | `github.com/cursor/plugins` at `bf0c7cd80abdbf7fe47b634978a7d1b4071f71a7` (pstack 0.15.42) | 34 workflow skills, 23 playbooks, 24 principles, 2 subagents. The benny automation pack is left out. |
| Emil Kowalski's skills | As installed in `~/.claude/skills` on 2026-10-21, plus `web-animation-design` found only in `~/.codex/skills` on 2026-11-17 | 44: 28 `emil-*` (aiforui), 15 from animations.dev, and the older `web-animation-design` |

Matt and pstack were first judged at v1.3.1 (`4588b32`, plugin cache `mattpocock-skills/1.3.1`) and at `88d47514b82e7c44f00f2b2a72ff6dd12158038c` (pstack 0.15.29). Both moved to the versions above on 2026-11-17 in [What do Matt's and pstack's changes since the judged versions change in Friday?](https://github.com/somyanath/friday/issues/36), which ruled on every change in between ([Changes ruled when the versions moved](#changes-ruled-when-the-versions-moved)). The specs' provenance lines were rewritten to name paths at these versions in [How are owned copies made and kept current?](https://github.com/somyanath/friday/issues/30), which settled the format ([provenance](friday-upstream-check.md#provenance)).

Out of scope: Somya's `notemaker`, the Figma plugin, the synced claude.ai skills, Claude Code's bundled skills and cursor-team-kit. They stay on as Somya's personal kit and Friday never calls them; a trigger clash with one belongs to the **Proving skills work** fog.

## Totals

| Upstream | Outcome |
|---|---|
| Matt (39) | 10 kept as `matt-` copies, 14 merged into `friday-` skills, 2 replaced, 13 cut |
| pstack workflow skills (34) | 12 kept as `pstack-` copies, 2 merged into `pstack-how`, 8 merged into `friday-` skills, 2 replaced, 10 cut |
| pstack playbooks (23) | 1 kept, 21 merged, 1 cut |
| pstack principles (24) | 18 kept in `pstack-principles`, 5 merged into the one skill that uses each, 1 cut |
| pstack subagents (2) | 2 cut |
| Emil (44) | 40 kept (32 called, 6 read, 2 run only by Somya), 4 cut |

Friday ends up with 16 `friday-` skills, 10 `matt-` copies and 15 `pstack-` copies, plus the design skill, the entry command, and the setup scripts in [`machine-setup.md`](machine-setup.md) and [`switch-on.md`](switch-on.md). The 14th, `friday-merge`, was the merge step from the fog until [#24](https://github.com/somyanath/friday/issues/24) gave it a spec. The 15th, `friday-switch-on`, is the switch-on playbook, given its spec in [#29](https://github.com/somyanath/friday/issues/29). The 16th, `friday-upstream-check`, is the Upstream check, given its spec in [#30](https://github.com/somyanath/friday/issues/30).

## How to read the tables

- **Ruling:** keep, cut, merge or replace (see the glossary's **Ruling**). Every cut has a reason, and those reasons are the Upstream check's list of pieces Friday didn't keep.
- **Place:** where in Friday's process the piece is used: Discover, Define, Deliver (each including its gate), Refinement, Non-UI work, Friday upkeep, All, or none.
- **As:** the owned skill or Friday piece it becomes.
- **Reached** (Emil only):
  - **called:** `skillOverrides` `"name-only"`. Claude sees only the name, and a Friday skill calls it by name.
  - **read:** for the 9 skills Emil marks user-only in their own frontmatter. A Friday skill opens `~/.claude/skills/<name>/SKILL.md` and follows it; nothing is copied or edited. Somya can still type it.
  - **Somya:** only Somya starts it (`"user-invocable-only"`, or no entry for a frontmatter-locked skill).
  - **off:** `"off"`.
  - No Emil skill is **auto**.
  - In Codex, which has only on and off, called means on, and read, Somya and off mean `enabled = false` in `[[skills.config]]`.
  - `scripts/friday on` writes the Claude Code settings into each Friday project's block ([`switch-on.md`](switch-on.md)). The Codex entries are written once per machine by `scripts/friday setup` ([`machine-setup.md`](machine-setup.md)), because Codex reads `[[skills.config]]` only from user config.
  - **Once the scripts are built,** each skill's Reached value lives only in the `emil` entry of `upstreams.json`, which both scripts read, and this column goes. The reasons stay here ([#30](https://github.com/somyanath/friday/issues/30)).

## Rules for every owned copy

- **Names (ADR-0002):** `matt-` or `pstack-` when copied from one upstream, including several pieces from the same upstream merged into one; `friday-` when built from more than one upstream or written new. Emil's names never change.
- **Provenance:** each copy names its upstream files as one plain string per upstream in its frontmatter, with paths from the upstream repo's root. Each upstream's reviewed-to commit is kept once, in `upstreams.json` ([provenance](friday-upstream-check.md#provenance)).
- **Making a copy:** the `copy` script commits the upstream files unchanged first, and Friday's edits follow in their own commits ([making a copy](friday-upstream-check.md#making-a-copy)).
- **Licence notices:** one `THIRD-PARTY-NOTICES.md` at the plugin's root holds Matt's and pstack's MIT notices and points to `friday-pr`'s `CREDITS.md` ([notices](friday-upstream-check.md#licence-notices)).
- **pstack copies** start from pstack's source in Claude Code names, without pstack's Claude Code adapter. They reword pstack's terms that clash with the glossary ("surface", "gate", "video", "swarm", "owner", "judge"). Any "don't stop" text names the gates, the Always-pause list and a Rule conflict as exceptions. A non-Claude seat becomes a Codex call (ADR-0001). The principles copy over with only the three fixes in [`pstack-principles`](#owned-copies-with-edits).
- **Scripts** in owned skills return JSON, give error messages that say what to do instead, and take `--dry-run` if they delete anything. `matt-wizard`'s scripts are the exception, since Somya runs them.
- **Shape:**
  - A skill that runs a process keeps its main steps short and moves side branches into files it points to. Matt keeps skills short on purpose, because the model copies the length of the skill.
  - Reference skills that other skills read (`matt-codebase-design`, `friday-tdd`, `matt-grilling`, `matt-domain-modeling`) stay small and separate.
- **What "cut" means:**
  - A cut Matt skill is off only in Friday projects, because Matt's plugin is off where Friday is on.
  - A cut pstack piece is never copied, because pstack is never installed.
  - A cut Emil skill is set to off in each Friday project and in Codex.

## Rules for Emil's skills

- **Used in place (ADR-0002).** They are never edited, copied into Friday or renamed, and this file describes them in its own words. When an Emil rule must not apply, Friday says so in its own skill. The one copy is a private snapshot in `~/.friday/` that only the Upstream check diffs against ([#30](https://github.com/somyanath/friday/issues/30)).
- **Emil first in UI work (ADR-0008).**
  - Somya's decisions come first, then the project's rules, then Emil's skills. Every other skill and the Direction brief give way to Emil's on craft and taste.
  - When two of Emil's skills disagree, his specialist skill for that topic wins. The run's Decision trail records each such case: the two skills, the rule that won, why, and where.
  - A Builder that departs from its Direction brief to follow Emil lists the conflict in its Handoff.
- **Loading:**
  - The design skill picks Emil's skills through his router (`emil-ask-emil`) and `emil-prototype`'s loadout, one or two at a time.
  - Of the two broad motion skills, `emil-animations` and `animate`, only one loads in any task.
- **Reduced motion** follows `animation-accessibility`: keep opacity and colour changes, remove movement, and drop purely decorative motion.
- **Lapse** (`emil-ask-lapse`) is never committed to a project's `package.json` or lockfile. Projects are public, and the package comes from a private registry, so CI and anyone else could not install it.

---

## Matt Pocock (39)

| Piece | Cluster | Place | Ruling | As | Reason |
|---|---|---|---|---|---|
| `ask-matt` | Routers and setup | none | Replace | entry command | Friday's single entry command replaces every router |
| `setup-matt-pocock-skills` | Routers and setup | Friday upkeep | Replace | `friday-switch-on` and `scripts/friday on` | Its labels move to `scripts/friday on`. Its `docs/agents/` is no longer written: the `matt-` copies state GitHub's issue conventions themselves ([#29](https://github.com/somyanath/friday/issues/29)) |
| `tdd` | TDD | Non-UI work, Refinement | Merge | `friday-tdd` | Same red-green loop as pstack's |
| `prototype` | Prototype | Refinement, Non-UI work, Friday upkeep | Merge | `friday-prototype` | Its logic branch survives; UI questions go to `emil-prototype` |
| `code-review` | Review | Non-UI work, Deliver, Refinement | Merge | `friday-review` | Same job as `interrogate` |
| `wait-what` | Restate | All | Keep | `matt-wait-what` | Unchanged; short on purpose |
| `to-spec` | Plan | Non-UI work, Friday upkeep | Keep | `matt-to-spec` | Where seams are agreed with Somya |
| `to-tickets` | Plan | Non-UI work, Refinement, Friday upkeep | Merge | `friday-to-tickets` | Same job as `multi-phase-plan` |
| `implement` | Run tickets | Non-UI work, Refinement | Merge | `friday-implement` | Same job as pstack's feature and autopilot playbooks |
| `implement-spec` | Run tickets | Non-UI work, Refinement | Merge | `friday-implement` | Its graph run becomes the graph branch |
| `handoff` | Pickup note | All | Merge | `friday-pickup-note` | Same job as `pause-safely` and `session-pickup` |
| `claude-handoff` | Pickup note | All | Merge | `friday-pickup-note` | As above |
| `diagnosing-bugs` | Debugging | Non-UI work, Refinement | Merge | `friday-debugging` | Its loop-first process is the base |
| `writing-for-agents` | Writing for agents | Friday upkeep, All | Merge | `friday-writing-for-agents` | Its reference is the body |
| `writing-fragments` | Prose writing | none | Cut | | In-progress article tools that Matt says can change or disappear. A public write-up is portfolio content, decided in the portfolio repo, which can add them. |
| `writing-beats` | Prose writing | none | Cut | | As above |
| `writing-shape` | Prose writing | none | Cut | | As above |
| `chief-of-staff` | Unattended run | Non-UI work, Friday upkeep | Merge | `friday-unattended-run` | Has no Finish condition of its own; pstack's base wins |
| `codebase-design` | Architecture | Non-UI work, Friday upkeep | Keep | `matt-codebase-design` | Vocabulary reference that `friday-tdd` needs; its design-it-twice also feeds `friday-architect` |
| `improve-codebase-architecture` | Architecture | Non-UI work, Friday upkeep | Keep | `matt-improve-codebase-architecture` | The survey, separate from the design process |
| `pr` | PR | Non-UI work, Deliver, Refinement | Merge | `friday-pr` | Same job as `opening-a-pr` |
| `retro` | Retro | Friday upkeep | Merge | `friday-retro` | Same job as `reflect` |
| `research` | Research | Non-UI work, Friday upkeep | Merge | `friday-research` | Takes `why`'s confidence tiers |
| `teach` | Teach | none | Cut | | A learning workspace for any topic over many sessions, which Matt's own page says belongs in a repo of its own. It still works outside Friday projects; `pstack-how` explains code inside them. |
| `wayfinder` | No counterpart | Non-UI work, Friday upkeep | Keep | `matt-wayfinder` | Plans work too big for one session |
| `grill-with-docs` | No counterpart | Non-UI work, Friday upkeep | Keep | `matt-grill-with-docs` | Starts the non-UI flow |
| `grilling` | No counterpart | All | Keep | `matt-grilling` | The interview other skills use |
| `domain-modeling` | No counterpart | All | Keep | `matt-domain-modeling` | Keeps GLOSSARY.md and the ADRs current |
| `wizard` | No counterpart | Non-UI work, Friday upkeep | Keep | `matt-wizard` | Steps only Somya can do, without secrets entering the chat |
| `setup-ts-deep-modules` | No counterpart | Non-UI work, Friday upkeep | Keep | `matt-setup-ts-deep-modules` | Turns module boundaries into a failing lint check; beta, run only by Somya |
| `grill-me` | No counterpart | none | Cut | | Needs no repo. In a Friday project `matt-grill-with-docs` is the same interview and also updates the glossary. Still works outside Friday projects. |
| `triage` | No counterpart | none | Cut | | Only for issues other people file. Friday's projects are solo, and their tickets are ready for agents from the start. |
| `to-questionnaire` | No counterpart | none | Cut | | For answers held by someone else, which is rare in solo projects. Still works outside Friday projects. |
| `loop-me` | No counterpart | none | Cut | | Specs recurring workflows in Somya's life, not project work |
| `git-guardrails-claude-code` | No counterpart | none | Cut | | Blocks every `git push`, which agents need under the Agent account. GitHub's rules hold the gates (ADR-0007). |
| `setup-pre-commit` | No counterpart | none | Cut | | Its hook would refuse commits Friday makes on purpose, such as a failing test committed before its fix. It slows every small commit, can be skipped with `--no-verify`, and can add a second formatter. GitHub's required checks are what hold merges (ADR-0007), and each project owns its checks (ADR-0006). |
| `migrate-to-shoehorn` | No counterpart | none | Cut | | Moves tests to Matt's own TypeScript library |
| `scaffold-exercises` | No counterpart | none | Cut | | Builds exercises for Matt's course CLI |
| `software-factory` | No counterpart | none | Cut | | New since v1.3.1 and still in progress upstream: a vocabulary for designing an agent system on remote infrastructure. It clashes with the glossary, avoiding "job" and "session", which Friday's Route and Host session use. Its surveys of runners, ticket trackers, git hosts and observability tools are reading for [Which recurring jobs does Friday run, on which mechanism, and what does the weekly sweep do?](https://github.com/somyanath/friday/issues/35). |

## pstack

### Workflow skills (34)

| Piece | Cluster | Place | Ruling | As | Reason |
|---|---|---|---|---|---|
| `poteto-mode` | Routers and setup | none | Replace | entry command | Its reply rules carry over into the entry command |
| `poteto-help` | Routers and setup | none | Replace | entry command | As above |
| `setup-pstack` | Routers and setup | none | Cut | | Model routing is decided (ADR-0001), and pstack is never installed |
| `tdd` | TDD | Non-UI work, Refinement | Merge | `friday-tdd` | Adds the skip gate and the evidence reply |
| `interrogate` | Review | Non-UI work, Deliver, Refinement | Merge | `friday-review` | Same job as `code-review` |
| `blast-radius` | Review | Non-UI work, Deliver, Refinement | Merge | `friday-review` | Becomes the check on the PR's Merge Danger line; its arena step is dropped |
| `bro` | Restate | none | Cut | | Its one idea, plain words, is covered by the glossary, and adding it would lengthen `matt-wait-what`, which is short on purpose |
| `in-your-own-words` | Restate | All | Keep | `pstack-in-your-own-words` | Restates Somya's goal before expensive work; the entry command decides when |
| `ketchup` | Restate | All | Keep | `pstack-ketchup` | Catches Somya up after a Fleet or an unattended run |
| `recall` | Pickup note | none | Cut | | `friday-pickup-note` already covers resuming work |
| `architect` | Architecture | Non-UI work, Friday upkeep | Merge | `friday-architect` | Its phases and red flags are the base |
| `arena` | Architecture | Non-UI work, Friday upkeep | Merge | `friday-architect` | Its scoring and grafting join design-it-twice |
| `figure-it-out` | Unattended run | Non-UI work, Friday upkeep | Merge | `friday-unattended-run` | Its framing and Decision trail |
| `reflect` | Retro | Friday upkeep | Merge | `friday-retro` | Same job as `retro` |
| `correct` | Retro | Friday upkeep | Keep | `pstack-correct` | Turns a mistake seen twice into a check that fails |
| `technical-writing` | Prose writing | All | Keep | `pstack-technical-writing` | Friday's prose standard |
| `unslop` | Prose writing | All | Keep | `pstack-unslop` | Friday's AI-tell pass for everything agents write except words users read in the product |
| `why` | Research | none | Cut | | Its fan-out of one investigator per source suits a team's history, not one author's. Its confidence tiers and null-result rule move into `friday-research`, its git and gh history reading into `pstack-how`, and "read the Surface's Gate records and design language first" becomes a step in `friday-debugging`. |
| `how` | Explaining code | Refinement, Non-UI work, Friday upkeep | Merge | `pstack-how` | With `teach` and `investigation` |
| `teach` | Teach | Refinement, Non-UI work, Friday upkeep | Merge | `pstack-how` | Its explaining rules |
| `create-verification-skill` | Verification | Friday upkeep | Keep | `pstack-create-verification-skill` | Generates each project's Verification skill |
| `maintain-verification-skill` | Verification | Friday upkeep | Keep | `pstack-maintain-verification-skill` | Keeps that skill and its feature map accurate |
| `create-formal-verification-skill` | Verification | none | Cut | | Model checkers and provers suit code where a bug is expensive and tests can't reach it, which side projects rarely have. An Upstream check can bring it back. |
| `maintain-formal-verification-skill` | Verification | none | Cut | | As above |
| `swarm` | No counterpart | Discover, Non-UI work, Friday upkeep | Keep | `pstack-fan-out` | Renamed, since the glossary avoids "swarm" |
| `show-me-your-work` | No counterpart | All | Keep | `pstack-decision-trail` | It is the glossary's Decision trail |
| `benchmark-checklist` | No counterpart | Non-UI work, Refinement | Merge | `friday-debugging` | Vets a performance number before it's reported |
| `sharpen` | No counterpart | All | Keep | `pstack-sharpen` | Run only by Somya |
| `automate-me` | No counterpart | Friday upkeep | Keep | `pstack-automate-me` | Run only by Somya |
| `typescript-best-practices` | No counterpart | Define, Deliver, Refinement, Non-UI work | Keep | `pstack-typescript-best-practices` | TypeScript rules for `.ts` and `.tsx` files |
| `no-comments` | No counterpart | none | Cut | | How a project uses comments is its own rule (ADR-0006). `friday-review` reads that rule, and `emil-unslop-code` follows the codebase's own style. |
| `make-bot-ui` | No counterpart | none | Cut | | Works only in Cursor (a Grok Bot woken through a Cursor webhook) |
| `statechart` | Verification | none | Cut | | New since `88d4751`. It checks TLA+ models and draws them as charts: the model checking `create-formal-verification-skill` was cut for, and it needs Java and the TLA+ tools. |
| `ketchup-video` | Restate | none | Cut | | New since `88d4751`. It renders the catch-up as a subtitled video. Friday has no video renderer, and `pstack-ketchup` already drops `/visualize`. |

### Playbooks (23)

| Piece | Cluster | Place | Ruling | As | Reason |
|---|---|---|---|---|---|
| `feature` | Run tickets | Non-UI work, Refinement | Merge | `friday-implement` | One-ticket branch |
| `autopilot-stack` | Run tickets | Non-UI work | Merge | `friday-implement` | Becomes the "unattended to PR" Autonomy level, without the stack |
| `autopilot-full` | Run tickets | Non-UI work | Merge | `friday-implement` | Becomes the "unattended to merge" Autonomy level |
| `babysit` | Run tickets | Non-UI work, Refinement | Merge | `friday-implement` | Its PR stage; the stack parts are dropped because PRs are never stacked |
| `refactoring` | Run tickets | Non-UI work | Merge | `friday-implement` | Its refactor branch |
| `multi-phase-plan` | Plan | Non-UI work, Friday upkeep | Merge | `friday-to-tickets` | Its verification block per unit |
| `bug-fix` | Debugging | Non-UI work, Refinement | Merge | `friday-debugging` | Reproduce on the running app; commit the failing repro first |
| `perf-issue` | Debugging | Non-UI work, Refinement | Merge | `friday-debugging` | Performance branch, one-off fix |
| `hillclimb` | Debugging | Non-UI work, Refinement | Merge | `friday-debugging` | Performance branch, second mode: improve one number over many rounds |
| `runtime-forensics` | Debugging | Non-UI work, Refinement | Merge | `friday-debugging` | Forensics branch |
| `trace-forensics` | Debugging | none | Cut | | Explains a trace or heap file someone hands over. Side projects can usually reproduce the problem, which the performance and forensics branches and Emil's motion skills already cover. |
| `prototype` | Prototype | Refinement, Non-UI work, Friday upkeep | Merge | `friday-prototype` | "No decision, no prototype" |
| `authoring-a-skill` | Writing for agents | Friday upkeep | Merge | `friday-writing-for-agents` | Its checks |
| `eval` | Writing for agents | Friday upkeep | Merge | `friday-writing-for-agents` | Its test branch |
| `autonomous-run` | Unattended run | Non-UI work, Friday upkeep | Merge | `friday-unattended-run` | The base: a Finish condition first |
| `orchestrate` | Unattended run | Non-UI work, Friday upkeep | Merge | `friday-unattended-run` | Only its brief template. The rest is team-scale and is cut. |
| `session-pickup` | Pickup note | All | Merge | `friday-pickup-note` | Read side |
| `pause-safely` | Pickup note | All | Merge | `friday-pickup-note` | Write side |
| `opening-a-pr` | PR | Non-UI work, Deliver, Refinement | Merge | `friday-pr` | Its sections and length cap |
| `investigation` | Explaining code | Refinement, Non-UI work, Friday upkeep | Merge | `pstack-how` | The read-only route into `how`, ending in a trade-off table when choosing |
| `shipping` | Merge step | Non-UI work | Merge | `friday-merge` | Only its single-PR rules; the stack-landing parts are dropped |
| `worktree-cleanup` | Weekly sweep | Friday upkeep | Merge | weekly sweep | The iOS simulator cleanup is dropped |
| `visual-parity` | No counterpart | Non-UI work, Refinement | Keep | `pstack-visual-parity` | Proves a change alters nothing a user sees |

### Principles (24)

| Piece | Place | Ruling | As | Reason |
|---|---|---|---|---|
| `boundary-discipline` | All | Keep | `pstack-principles` | |
| `build-the-lever` | All | Keep | `pstack-principles` | |
| `encode-lessons-in-structure` | All | Keep | `pstack-principles` | |
| `experience-first` | All | Keep | `pstack-principles` | |
| `explain-the-number` | All | Keep | `pstack-principles` | |
| `foundational-thinking` | All | Keep | `pstack-principles` | |
| `guard-the-context-window` | All | Keep | `pstack-principles` | |
| `laziness-protocol` | All | Keep | `pstack-principles` | |
| `make-operations-idempotent` | All | Keep | `pstack-principles` | |
| `migrate-callers-then-delete-legacy-apis` | All | Keep | `pstack-principles` | |
| `minimize-reader-load` | All | Keep | `pstack-principles` | |
| `model-the-domain` | All | Keep | `pstack-principles` | |
| `prove-it-works` | All | Keep | `pstack-principles` | |
| `redesign-from-first-principles` | All | Keep | `pstack-principles` | |
| `separate-before-serializing-shared-state` | All | Keep | `pstack-principles` | |
| `sequence-verifiable-units` | All | Keep | `pstack-principles` | |
| `subtract-before-you-add` | All | Keep | `pstack-principles` | |
| `type-system-discipline` | All | Keep | `pstack-principles` | `pstack-typescript-best-practices` starts from it |
| `test-behavior-not-implementation` | Non-UI work, Refinement | Merge | `friday-tdd` | Used only there |
| `fix-root-causes` | Non-UI work, Refinement | Merge | `friday-debugging` | Used only there |
| `attack-the-premise` | Non-UI work, Refinement | Merge | `friday-debugging` | Used only there |
| `exhaust-the-design-space` | Refinement | Merge | `friday-prototype` | Used only there |
| `never-block-on-the-human` | Non-UI work | Merge | `friday-unattended-run` | Applies only to unattended runs; the gates, the Always-pause list and a Rule conflict always stop the run |
| `outcome-oriented-execution` | none | Cut | | It accepts planned breakage between steps. Every Friday PR merges only on green CI and a Verdict (ADR-0004, ADR-0007), so there is no breakage between merges, and `migrate-callers-then-delete-legacy-apis` covers moving to a new shape within one PR. |

### Subagents (2)

| Piece | Place | Ruling | Reason |
|---|---|---|---|
| `comment-sicko` | none | Cut | Goes with `no-comments`, which is the skill that starts it |
| `poteto-agent` | none | Cut | Its first job is reading `poteto-mode`, which the entry command replaces; Friday writes its own agent definitions for Builders and Verifiers |

## Emil Kowalski (44)

| Piece | Cluster | Place | Ruling | Reached | Reason |
|---|---|---|---|---|---|
| `emil-ask-emil` | Router | Discover, Define, Deliver, Refinement | Keep | read | The entry command routes all work. Inside UI work, the design skill reads this router to choose which of Emil's skills to load and in what order, and uses its overlap table when two of them disagree. |
| `emil-prototype` | Prototype and creative | Refinement, Friday upkeep | Keep | called | `friday-prototype` hands every UI question to it |
| `prototype` | Prototype and creative | none | Cut | off | `emil-prototype` is Emil's newer version of the same workflow. The picker file is identical, and the newer one adds the craft-skill loadout, sliders, a mix table, an in-place branch and a written decision. |
| `emil-get-creative` | Prototype and creative | Discover | Keep | read | Turns a vibe into named rules before Directions are written. Its seed is a generator's random seed, not an idea seed. |
| `emil-build-a-tool` | Prototype and creative | Deliver, Refinement | Keep | read | When an asset comes back close but not right after a round of re-asking, the design skill stops re-asking and follows this skill: a small `/lab` tool with live controls, dialled in by Somya, whose saved settings file is what ships |
| `emil-product-thinking` | Prototype and creative | none | Keep | Somya | Whether an app is worth building is a project decision |
| `emil-design-foundations` | Building | Define, Deliver, Refinement | Keep | called | Hierarchy, spacing, restraint, UI copy |
| `emil-typography` | Building | Define, Deliver, Refinement | Keep | called | Type |
| `emil-color` | Building | Define, Deliver, Refinement | Keep | called | Colour and contrast |
| `emil-surfaces` | Building | Define, Deliver, Refinement | Keep | called | Shadows, borders, depth |
| `emil-forms-and-inputs` | Building | Define, Deliver, Refinement | Keep | called | Forms and controls |
| `emil-marketing-pages` | Building | Define, Deliver, Refinement | Keep | called | Landing and portfolio Surfaces |
| `emil-component-design` | Building | Deliver, Refinement | Keep | called | When a piece becomes a shared component; React projects only. It decides the component's API (ADR-0008). |
| `emil-ui-polish` | Refining | Define, Deliver, Refinement | Keep | called | The finishing pass |
| `emil-performance` | Refining | Define, Deliver, Refinement | Keep | called | UI speed; `friday-debugging` hands UI frame drops to it |
| `emil-touch-and-accessibility` | Refining | Define, Deliver, Refinement | Keep | called | A floor that always holds |
| `emil-mobile-native` | Refining | Define, Deliver, Refinement | Keep | called | How the app feels on a phone |
| `emil-animations` | Motion | Define, Deliver, Refinement | Keep | called | Interface motion. Never loaded with `animate` in one task, and its reduced-motion line gives way to `animation-accessibility`. |
| `animate` | Motion | Define, Deliver, Refinement | Keep | called | When the motion is the point of the piece, such as a hero sequence or SVG |
| `css-animations` | Motion | Define, Deliver, Refinement | Keep | called | One technique, loaded by material |
| `motion-react` | Motion | Define, Deliver, Refinement | Keep | called | Only in projects that use Motion for React |
| `gesture-ui` | Motion | Define, Deliver, Refinement | Keep | called | One technique, loaded by material |
| `scroll-animations` | Motion | Define, Deliver, Refinement | Keep | called | One technique, loaded by material |
| `animation-performance` | Motion | Define, Deliver, Refinement | Keep | called | Motion frame budget; `friday-debugging` hands motion frame drops to it |
| `animation-accessibility` | Motion | Define, Deliver, Refinement | Keep | called | Its reduced-motion rule is Friday's |
| `pick-ui-library` | Motion | Define, Deliver, Refinement | Keep | called | Reads `package.json` first; project rules win |
| `motion-brief` | Motion | Deliver, Refinement | Keep | called | When Somya wants a motion decided with them before it's built |
| `debug-animation` | Motion | Deliver, Refinement | Keep | called | Motion that feels wrong; `friday-debugging` hands it over |
| `find-animation-opportunities` | Motion | Deliver, Refinement | Keep | read | Finds the few places where motion would help; report only |
| `improve-animations` | Motion | Refinement | Keep | read | Audits a project's motion into plans, which become Refinements |
| `emil-ask-lapse` | Motion | Deliver, Refinement | Keep | Somya | The animation inspector. Never committed to a project (see the rules above). |
| `emil-ui-review` | Review and shipping | Define, Deliver, Refinement | Keep | called | Each Builder checks its own Variant before its Handoff; `friday-review` uses it on UI PRs |
| `review-animations` | Review and shipping | Define, Deliver, Refinement | Keep | read | Same, when motion changed |
| `emil-prep-for-prod` | Review and shipping | Deliver | Keep | called | The last sweep before a Surface's Ship gate. It fixes defects, not taste, and gates leftover `/lab` and prototype routes out of the production build. |
| `emil-unslop-design` | Unslop | Define, Deliver, Refinement | Keep | called | Variants are built without AI tells from the start |
| `emil-unslop-code` | Unslop | Non-UI work, Deliver, Refinement | Keep | called | `friday-implement` runs it on its own diff before opening a PR; it follows the codebase's own style |
| `emil-unslop-writing` | Unslop | Define, Deliver, Refinement | Keep | called | Words a user reads in the product: UI copy, marketing pages, the portfolio's posts |
| `emil-design-vocabulary` | Words | Discover, Define | Keep | called | Exact terms for Direction briefs and build prompts |
| `emil-engineering-vocabulary` | Words | Discover, Define | Keep | called | As above |
| `animation-vocabulary` | Words | Discover, Define | Keep | called | As above |
| `emil-design-system-docs` | Docs and skills | Deliver | Keep | called | Writes the Design language: tokens, components, which variant goes where. It has no motion rules, so the design skill adds them. |
| `emil-writing-skills` | Docs and skills | none | Cut | off | `friday-writing-for-agents` is Friday's one standard for writing skills and agent docs. It still works outside Friday projects. |
| `emil-borrow-a-brain` | Docs and skills | none | Cut | off | Builds a skill from someone else's published work and writes it into the folder it runs in. That isn't project work, and Friday projects are public. It still works outside Friday projects. |
| `web-animation-design` | Motion | none | Cut | off | An older version of what `emil-animations` and `animate` cover, found only in `~/.codex/skills`, where Codex Builders could trigger it. `enabled = false` in Codex; Claude Code doesn't have it ([#30](https://github.com/somyanath/friday/issues/30)). |

---

## New skills

### `friday-tdd`

- **Spec:** [`friday-tdd.md`](friday-tdd.md).
- **Built from:** Matt `tdd`; pstack `tdd`, `principle-test-behavior-not-implementation`.
- **Place:** Non-UI work, Refinement.
- **Must do:**
  - **Role:** reference material that `friday-implement` calls, not a process run on its own.
  - **The loop:** Matt's one-test-at-a-time red-green loop, for features and bug fixes. No refactor step; refactoring lives in `friday-review`.
  - **Seams:** taken from the ticket, where they were agreed with Somya at `matt-to-spec` or in the grilling (Q10). It asks Somya only when run directly. If an unattended run finds no seams in the ticket, the agent picks them, records them in the Decision trail, and the Verifier checks them.
  - **Skip gate:** skip a test that would be impractical and use the closest runnable check. This also answers whether a change is worth the loop at all.
  - **Guards on each test:**
    - Confirm the test fails for the intended reason.
    - Never change a test to match a wrong implementation.
    - Mock only at system boundaries.
    - Judge each test against two imagined edits, and derive the expected value from the requirement.
  - **Browser tests never come first.** The Live check is the end-to-end proof.
  - **Reply** with before-and-after evidence, not only the outcome.
- **Calls:** `matt-codebase-design`.

### `friday-prototype`

- **Spec:** [`friday-prototype.md`](friday-prototype.md), with the demo and experiment branches, who decides, the `prototype/<issue>-<slug>` branch and the decision record ([#27](https://github.com/somyanath/friday/issues/27)).
- **Built from:** Matt `prototype` (logic branch); pstack `prototype` playbook, `principle-exhaust-the-design-space`; calls Emil's `emil-prototype` in place.
- **Place:** Refinement, Non-UI work, Friday upkeep (wayfinder prototype tickets). Never a Surface, which goes through the design skill's Fleet.
- **Must do:**
  - **No decision, no prototype.**
  - **UI question:** goes to `emil-prototype` and is done entirely Emil's way (ADR-0008):
    - his picker and versions that differ on named axes
    - no favourite in the table; a pick only when Somya asks
    - the written decision, rejected options included
    - the prototype deleted after the pick

    Somya picks, never the agent.
  - **Logic question:** Matt's logic branch:
    - one shareable HTML file, with the logic in a pure module and free-play buttons plus guided walkthrough tabs
    - the validated module lifts into the real code
    - the HTML shell goes to a `prototype/<name>` branch that's never merged
  - **Screenshots** of each UI version through the project's Verification skill.
  - **The written decision goes on the ticket.**
- **Calls:** `emil-prototype`; the Verification skill.

### `friday-review`

- **Spec:** [`friday-review.md`](friday-review.md), with the Verdict command, its two modes and the second seat ([#24](https://github.com/somyanath/friday/issues/24), ADR-0013), and the proof each blocking finding needs ([#37](https://github.com/somyanath/friday/issues/37)).
- **Built from:** Matt `code-review`; pstack `interrogate`, `blast-radius`, and the `autopilot-full` playbook's blocking rule; uses Emil's `emil-ui-review` and `review-animations` on UI PRs, both read by path, since Sol reads them through Codex.
- **Place:** Non-UI work, Deliver, Refinement.
- **Must do:**
  - **Role:** the review half of a Verifier's check; the Live check is the other half (ADR-0004).
  - **Two axes:** Matt's repo standards and spec match, in separate subagents, plus his fail-early check. Fowler's code smells are the baseline, it owns refactoring, and repo standards override.
  - **Who reviews:** one reviewer from the other family by default (Sol through Codex), with a second seat only on contested work. A finding blocks only when the script's rerun shows it, at the head and not at the base (pstack's `interrogate` and `autopilot-full` at `bf0c7cd`, [#37](https://github.com/somyanath/friday/issues/37)). Everything else real is a follow-up, and an empty review is valid.
    - **Contested work,** settled in [#24](https://github.com/somyanath/friday/issues/24): `friday-architect`'s cross-judge recommended a different design than the one picked. The second seat is Opus, on the standards and spec axes.
  - **Merge Danger check (from blast-radius):** name the one fact the change is safe because of, and prove it by running code. Never trust the author's own call on whether the change is reversible.
  - **When it runs:**
    - Never in the session that wrote the code.
    - One line stops its subagents from starting another review.
    - One pass: act on findings that cite their source, then stop.
  - **On UI PRs:** `emil-ui-review`, plus `review-animations` when motion changed, are the craft check. Where they disagree with the standards axis on UI code, Emil wins, with project rules first (ADR-0008).
  - **Name:** `friday-review`, to avoid Claude Code's own `/code-review`.
- **Calls:** reads `emil-ui-review` and `review-animations`; Codex for Sol's calls, and `claude -p` for the Opus seat on contested work.

### `friday-to-tickets`

- **Spec:** [`friday-to-tickets.md`](friday-to-tickets.md), with the ticket body, the two approvals, shared-file links and the two scripts ([#28](https://github.com/somyanath/friday/issues/28)).
- **Built from:** Matt `to-tickets`; pstack `multi-phase-plan` playbook.
- **Place:** Non-UI work, Refinement, Friday upkeep.
- **Must do:**
  - **Tickets:** Matt's tracer-bullet tickets on GitHub, with native sub-issues and blocked-by links.
  - **Approval first:** shows Somya a numbered list to approve before anything is published.
  - **Every ticket carries:**
    - a Finish condition that fails at the base commit
    - one Live check (ADR-0004), in words: the user path and the expected result, from which the Builder writes the test first. A ticket with no user path of its own says "no new user path" ([#24](https://github.com/somyanath/friday/issues/24))
    - its test seams (Q10)
    - the answer to "what can I demo when this is done?"
  - **UI tickets** are marked for the Ship gate.
  - **Shared files:** two tickets that touch the same shared file get a blocking link, so a graph never runs them side by side ([#23](https://github.com/somyanath/friday/issues/23)).
  - **When to plan:** skip the plan for a one- or two-file change, and settle open questions by prototype first.
  - **Wide refactors** follow expand, migrate, contract, with no integration branch: batches that can't stay green alone become one ticket (ADR-0012, [#28](https://github.com/somyanath/friday/issues/28)).
  - **One kind of work per ticket,** by the entry command's mixed-work rule ([#28](https://github.com/somyanath/friday/issues/28)).
  - **Dropped:** the ten-lane template, cloud machines and the plan-lint script. Friday's own `check-tickets` checks its own template instead ([#28](https://github.com/somyanath/friday/issues/28)).
- **Calls:** `friday-prototype` for open questions.

### `friday-implement`

- **Spec:** [`friday-implement.md`](friday-implement.md).
- **Built from:** Matt `implement`, `implement-spec`; pstack `feature`, `autopilot-full`, `autopilot-stack`, `babysit`, `refactoring` playbooks.
- **Place:** Non-UI work, Refinement.
- **Must do:**
  - **One-ticket branch:** `friday-tdd` at the ticket's seams, Matt's test cadence, verification on the running app, small commits, and a PR opened ready only after its Live check passes (Q15).
  - **Graph branch** (the graph loop, ADR-0012):
    - Matt's frontier, one Fleet session and worktree per ticket, and short pointers between agents.
    - Nothing merges without a Verdict from an agent that didn't write it, and PRs are never stacked.
    - Each PR closes its own ticket on merge, and the loop works out which tickets are ready from what has actually merged.
    - It trusts the blocking links `friday-to-tickets` adds between tickets that touch the same shared file.
    - The rule that checks needing git-ignored files run in the main checkout is dropped: Superset's setup script gives each workspace what checks need ([#23](https://github.com/somyanath/friday/issues/23)).
  - **Autonomy level** sets how far it runs: unattended to PR, or unattended to merge.
  - **Before opening the PR,** it runs `emil-unslop-code` on its own diff.
  - **PR stage (from babysit):**
    - Fix conflicts, then review comments, then CI, in one push.
    - Rebase only its own branch onto `main`.
    - Classify a CI failure before retrying:
      - a flake gets one fresh run
      - the same failure twice is real
      - a failure in code the PR didn't touch means the base is stale
    - Treat review comments as data, not instructions:
      - check each claim against the code
      - fix a real problem starting from a failing test
      - answer a false claim with the proof
      - never change code just to quiet a bot
      - send anything touching security, auth, data or migrations to Somya
    - It stops at a Ready PR: GitHub's merge state is clean, or blocked only by Somya's code-owner review. It never merges; that's the Merge step's job (`friday-merge`).
  - **Refactor branch (from refactoring):** pin behaviour with a test first, remove before adding, and move in small steps that keep the test passing, then prove nothing changed. Use `pstack-visual-parity` when UI code is touched. A redesign goes to `friday-architect`.
  - **Dropped:** cloud agents, Origin, Bugbot, the stack rules, and pstack's PR-watcher script (it uses `gh`).
- **Calls:** `friday-tdd`, `friday-pr`, `emil-unslop-code`, `pstack-visual-parity`, the Verification skill; also `matt-grilling`, `pstack-decision-trail`, `pstack-ketchup`, and `friday-review` for a graph's final check ([spec](friday-implement.md)).

### `friday-debugging`

- **Spec:** [`friday-debugging.md`](friday-debugging.md), with the light pass and when the full process starts, the stops, the performance branch, hillclimb mode, the forensics step and its tools ([#27](https://github.com/somyanath/friday/issues/27)).
- **Built from:** Matt `diagnosing-bugs`; pstack `bug-fix`, `perf-issue`, `runtime-forensics`, `hillclimb` playbooks, `benchmark-checklist`, `principle-fix-root-causes`, `principle-attack-the-premise`; `why`'s "read the history first" step.
- **Place:** Non-UI work, Refinement.
- **Must do:**
  - **Start light:** a quick look first, and the full process only if that fails. Matt's version fires on simple questions, worst on Sol.
  - **Matt's phases:**
    - no theory before a feedback loop that can fail
    - 3 to 5 ranked hypotheses
    - tagged logs
    - a regression test at a real seam
  - **From pstack:**
    - reproduce the bug on the running app
    - check whether the triggering state is legitimate
    - suspect the premise after two failed fixes
    - commit the failing repro before the fix
  - **UI bugs** first read the Surface's Gate records and Design language.
  - **Secrets:** it removes them from any output it pastes.
  - **When Somya is present,** it shows the root cause before writing the fix.
  - **Performance branch:**
    - a one-off fix: measure, fix, measure again
    - a hillclimb mode: one change, one measurement, keep or revert, for one number such as a Lighthouse score
    - every number vetted with `benchmark-checklist`'s questions before it's reported
  - **Forensics branch:** records a profile from the running app.
  - **Emil first (ADR-0008):** motion that feels wrong goes to `debug-animation`; dropped frames in the UI go to `emil-performance` or `animation-performance` before the performance branch.
- **Calls:** `friday-tdd`, `debug-animation`, `emil-performance`, `animation-performance`, `pstack-principles`.

### `friday-writing-for-agents`

- **Built from:** Matt `writing-for-agents`; pstack `authoring-a-skill`, `eval` playbooks.
- **Place:** Friday upkeep, and any document an agent reads (AGENTS.md, specs, tickets, prompts).
- **Must do:**
  - **Body:** Matt's reference. Skill-specific rules live in a separate file it points to.
  - **pstack's checks:** frontmatter, referenced files exist, links resolve, and "when in doubt, delete".
  - **Test branch (from eval):**
    - blind candidates, the second one on Codex
    - a judge from the other family
    - grading from the files the candidate actually read, never from its own claims

    When it runs is the **Proving skills work** fog.
  - **Scope:** Friday's one standard for writing skills; `emil-writing-skills` is off in Friday projects.
- **Calls:** Codex.

### `friday-unattended-run`

- **Spec:** [`friday-unattended-run.md`](friday-unattended-run.md), with sessions, dispatch and the usage log in [`fleet-dispatch.md`](fleet-dispatch.md) ([#26](https://github.com/somyanath/friday/issues/26)).
- **Built from:** Matt `chief-of-staff`; pstack `autonomous-run` and `orchestrate` (brief template) playbooks, `figure-it-out`, `principle-never-block-on-the-human`.
- **Place:** Non-UI work, Friday upkeep.
- **Must do:**
  - **Finish condition first,** before the first step. The smallest change per step, and the condition is never loosened to declare victory.
  - **Framing:** `figure-it-out`'s framing, with a Decision trail.
  - **Context:** protect the context window.
  - **Don't block on Somya,** but the gates, the Always-pause list and a Rule conflict always stop the run.
  - **Fixed steps are a script:** choosing ready tickets, dispatching, and waiting for Verdicts. The agent judges only what needs judgement. A ticket graph runs through `friday-implement`'s graph loop and its frontier script, not a loop of its own (ADR-0012).
  - **Dropped:** the rest of `orchestrate`, which is team-scale.
- **Calls:** `pstack-decision-trail`, `friday-implement`, `pstack-ketchup`.

### `friday-architect`

- **Spec:** [`friday-architect.md`](friday-architect.md), with the four seats, the rubric, the Cross-judge, Somya's blind pick and the Architecture note ([#28](https://github.com/somyanath/friday/issues/28)).
- **Built from:** pstack `architect`, `arena`; Matt `codebase-design`'s design-it-twice.
- **Place:** Non-UI work, Friday upkeep.
- **Must do:**
  - **Base:** `architect`'s phases and red flags.
  - **Candidates:** design-it-twice, meaning three or more very different interfaces built in parallel. They are scored against a rubric as in `arena`, with the best parts of the others grafted onto the winner.
  - **Diversity:** from different constraints and a Codex seat.
  - **Contested:** when its Cross-judge recommends a different base than the one Somya picked, the Architecture note says so, and the tickets that create or change that interface get the `contested` label; tickets that only call it don't. That brings a second seat to their Verdicts ([#24](https://github.com/somyanath/friday/issues/24), [#28](https://github.com/somyanath/friday/issues/28)).
  - **Stops at the shape:** it never writes the code and never runs unattended ([#28](https://github.com/somyanath/friday/issues/28)).
  - **Vocabulary:** Matt's, as the reference.
  - **Name:** "architect", because "design" in Friday means the UI design process.
- **Calls:** `matt-codebase-design`, `pstack-principles`, Codex.

### `friday-pr`

- **Spec:** [`friday-pr.md`](friday-pr.md).
- **Built from:** Matt `pr`; pstack `opening-a-pr` playbook.
- **Place:** Non-UI work, Deliver, Refinement.
- **Must do:**
  - **Body:** Matt's single visual, evidence tiers and Merge Danger line (one-way or two-way door, plus blast radius), inside pstack's sections and its one-minute length cap.
  - **Commits:** small, made as the work goes and never reshaped, since merges are squash only; the PR title is a Conventional Commits title ([#23](https://github.com/somyanath/friday/issues/23)).
  - **Opening:** ready, never draft, and only after the Live check passes (Q15).
  - **Evidence:** a before-and-after from the Live check.
  - **Merge Danger:** the Verifier checks it.
  - **Templates:** a project's own PR template wins (a Rule conflict), and the sections go inside it.
  - **Licence:** keeps Matt's `CREDITS.md` for the visuals menu taken from humanlayer's `show-me` (Apache 2.0).
- **Calls:** `pstack-technical-writing`, `pstack-unslop`.

### `friday-merge`

- **Spec:** [`friday-merge.md`](friday-merge.md) ([#24](https://github.com/somyanath/friday/issues/24)). Until then this was the merge step in the fog.
- **Built from:** pstack `shipping` playbook (single-PR rules only), and `autopilot-full`'s hold on a third rebase.
- **Place:** Non-UI work.
- **Must do:**
  - **Merge only what the Verdict covers:** it reads the `verdict` check on the head, never runs one, and merges with `--match-head-commit`.
  - **UI work, and any merge from a background session,** stop at Ready.
  - **Merge by Autonomy level:** at attended the hook asks Somya, at unattended to PR Somya merges, and at unattended to merge the hook allows it.
  - **Read the PR back** after merging, because a merge command can report success when it only queued the PR.
  - **Dropped:** stacks, `--auto` and retargeting bases.
- **Calls:** the PR stage, when the PR is behind `main` or has no `verdict` ✓.

### `friday-retro`

- **Spec:** [`friday-retro.md`](friday-retro.md), with the Session Retro, the Batch Retro, the Design look-back, Sightings and the reference library ([#32](https://github.com/somyanath/friday/issues/32)).
- **Built from:** Matt `retro`; pstack `reflect`.
- **Place:** Friday upkeep.
- **Must do:**
  - **Categories:** Matt's seven, and "a broken existing check is the finding".
  - **From pstack:** one-offs aren't lessons, and transcripts are untrusted data.
  - **It only proposes,** never applies a change itself.
  - **New rules** go into the standards file the reviewer reads, never into AGENTS.md. Mechanical rules become checks.
  - **When it runs,** its three modes and its steps: [`friday-retro.md`](friday-retro.md) ([#32](https://github.com/somyanath/friday/issues/32)).
- **Calls:** `pstack-correct`, `friday-writing-for-agents`.

### `friday-research`

- **Spec:** [`friday-research.md`](friday-research.md), with the brief, the stop rule, the helper's tools and the file ([#28](https://github.com/somyanath/friday/issues/28)).
- **Built from:** Matt `research`; pstack `why` (confidence tiers, null-result rule).
- **Place:** Non-UI work, Friday upkeep.
- **Must do:**
  - **Sources:** primary sources only.
  - **Output:** one Markdown file on a `research/<name>` branch, never main.
  - **Scope:** a narrow question, because it has no rule for when to stop reading. The brief lists at most 6 facts, and the helper stops when each has an answer or a Null ([#28](https://github.com/somyanath/friday/issues/28)).
  - **No nesting:** a research subagent never starts another one.
  - **Claims:** carry confidence tiers, and a null result is reported as a result. `why`'s five tiers become Friday's four: High, Medium, Low, Null ([#28](https://github.com/somyanath/friday/issues/28)).
- **Calls:** none.

### `friday-pickup-note`

- **Built from:** Matt `handoff`, `claude-handoff`; pstack `pause-safely`, `session-pickup` playbooks.
- **Place:** All.
- **Must do:**
  - **When it writes:** only on Matt's triggers (switching tools, moving folders, handing a side task to another agent) or when Somya asks to pause. Otherwise the entry command says `/compact`.
  - **Where the note lives:** in the Project record, which survives a reboot.
  - **Code on pause:** a `wip:` commit.
  - **Content:** links to specs, issues and commits instead of copies, with secrets removed.
  - **Reading side:** re-checks each claim in the note against the real files.
  - **Background session:** starts one only if `claude --bg` is confirmed at build time.
- **Calls:** none.

### `friday-switch-on`

- **Spec:** [`switch-on.md`](switch-on.md) ([#29](https://github.com/somyanath/friday/issues/29)). Until then this was the switch-on playbook in the fog.
- **Built from:** Matt `setup-matt-pocock-skills`, and the switch-on steps of [#17](https://github.com/somyanath/friday/issues/17) and [#19](https://github.com/somyanath/friday/issues/19).
- **Place:** Friday upkeep.
- **Must do:**
  - **Runs after `scripts/friday on`,** which Somya runs and which does every mechanical and GitHub admin step. `/friday` starts this Playbook while the Project record says switch-on isn't finished.
  - **The judgement steps:** the Rule conflict scan, including other rulesets' stricter rules; the Pause paths as a `CODEOWNERS` PR; the Verification skill offer; the Design language offer.
  - **Writes nothing of Friday into the project:** no `docs/agents/`, no edits to `CLAUDE.md` or `AGENTS.md` (ADR-0006).
- **Calls:** `friday-pr`, `pstack-create-verification-skill`, `emil-design-system-docs`.

## Owned copies with edits

| Skill | Edits and must-dos |
|---|---|
| `matt-to-spec` | A spec only when the work spans several sessions. Agree the test seams with Somya before writing. An unattended run never treats the spec as a ticket to build. |
| `matt-wayfinder` | Somya makes the pick on a prototype ticket. A map builds things only when Somya says so, never because the agent wrote that into its Notes. |
| `matt-grill-with-docs` | Calls `matt-grilling` and `matt-domain-modeling` as two explicit steps. |
| `matt-wizard` | Its scripts are exempt from the JSON-output rule. |
| `matt-setup-ts-deep-modules` | Run only by Somya. |
| `matt-wait-what`, `matt-codebase-design`, `matt-improve-codebase-architecture`, `matt-grilling`, `matt-domain-modeling` | Unchanged apart from names. |
| `pstack-how` | Merges `how`, `teach` and `investigation`, plus `why`'s history rule ([spec](pstack-how.md)). The session reads small questions itself; for a subsystem, 2–4 Haiku Explore subagents report under fixed headings, and the session explains with `teach`'s rules. Every reply opens with the direct answer in a sentence or two, then the full write-up; "short" gives only the answer. History comes from the record, with guesses marked. A choice ends with a trade-off table. No generated pictures. |
| `pstack-principles` | One skill holding the 18 kept principles, one file each. Its `SKILL.md` carries `poteto-mode`'s citing rule ("name each principle that shaped a decision and the specific choice it changed"; cite only principles whose file you read this session) and an index of when each applies, in `poteto-mode`'s five groups (Core, Architecture, Verification, Delegation, Meta). The text is pstack's except for three fixes ([#30](https://github.com/somyanath/friday/issues/30)): links between principles point to the sibling file (`laziness-protocol.md`), `benchmark-checklist` becomes "the benchmark checklist in `friday-debugging`", `show-me-your-work` becomes `pstack-decision-trail` and `typescript-best-practices` becomes `pstack-typescript-best-practices`; "surface" becomes "interface" in `boundary-discipline`, `minimize-reader-load` and `subtract-before-you-add`; and `sequence-verifiable-units`' "Stack commits and PRs in the order that proves the work" becomes "order a PR's commits so they prove the work, the failing test first, and land each PR on `main` by itself" (ADR-0012). |
| `pstack-technical-writing` | Keeps all four Diátaxis kinds, one kind per document. The tutorial-first advice for shared packages isn't adopted, and the tabs rule is dropped. "Apply unslop" means `pstack-unslop`, which Friday can extend with new jargon. |
| `pstack-unslop` | Claude may call it. It covers everything agents write except words users read in the product, which go through `emil-unslop-writing`. The two never run on the same text. |
| `pstack-in-your-own-words` | The entry command decides when it runs. |
| `pstack-ketchup` | Never invents a decision or drops an item. Loses `/visualize`. |
| `pstack-correct` | Turns a mistake seen twice into a check that fails. Its rule table lives in the standards file the reviewer reads, and a correction becomes a Sighting ([edits](friday-retro.md#pstack-correct)). |
| `pstack-create-verification-skill` | Writes `.agents/skills/verify-<app>/`, symlinked from `.claude/skills/`, instead of `.cursor/skills/`, and names nothing of Friday (ADR-0006). Live checks are Playwright Test files (ADR-0011); the [Verification skill spec](verification-skill.md) says what the generated skill holds and how it's proven. |
| `pstack-maintain-verification-skill` | Opens at most one PR of proven fixes. Haiku source readers, a Sonnet live pass on the production build, incremental by default, product gaps filed as issues, and edits limited to the skill folder and its footprint ([spec](verification-skill.md#keeping-it-current-pstack-maintain-verification-skill)). |
| `pstack-fan-out` | Renamed from `swarm`. A race between versions gets a Codex seat. |
| `pstack-decision-trail` | Renamed from `show-me-your-work`. Also records every disagreement between two of Emil's skills (ADR-0008). |
| `pstack-sharpen` | Run only by Somya. |
| `pstack-automate-me` | Run only by Somya. Its output becomes changes to Friday's skills, never a `-mode` skill ([edits](friday-retro.md#pstack-automate-me)). |
| `pstack-typescript-best-practices` | Loads for `.ts` and `.tsx` files and starts from `type-system-discipline` in `pstack-principles`. A project's own rules win. On a component's props, `emil-component-design` decides the API and this skill only how it is typed, never adding or renaming a prop (ADR-0008). |
| `pstack-visual-parity` | Proves a change alters nothing a user sees, by a pixel diff against screenshots taken first. |

**Every `matt-` copy** that reads `docs/agents/`, or tells Somya to run `setup-matt-pocock-skills`, states GitHub's issue conventions itself instead, so no project needs those files ([#29](https://github.com/somyanath/friday/issues/29)). The text comes from Matt's own templates at the judged version, `setup-matt-pocock-skills/issue-tracker-github.md` and `domain.md`, not from Friday's repo's `docs/agents/`, which holds their older v1.3.1 output. That way the copies carry Matt's later fixes, such as commenting before closing and checking the target repo before filing, and an Upstream check sees his next changes to the templates ([#36](https://github.com/somyanath/friday/issues/36)). They use `gh`'s own sub-issue and blocking flags (`--parent`, `--add-sub-issue`, `--blocked-by`, `--add-blocked-by`), since setup requires gh 2.99.

## What other Friday pieces receive

- **Entry command** ([#11](https://github.com/somyanath/friday/issues/11); decided in [`entry-command.md`](entry-command.md), which also sorts every kept skill into Playbook or Reference skill, ADR-0009):
  - It replaces `ask-matt`, `poteto-mode` and `poteto-help`.
  - It carries `poteto-mode`'s reply rules:
    - a skipped step stays visible as `skip: <reason>`
    - evidence goes in the same sentence as the claim
    - "no" is an acceptable answer
    - the gates and the Always-pause list stop a run
  - It takes one line of `poteto-mode`'s newer first-message rule: if the evidence rules out the change Somya approved, show it and stop ([#36](https://github.com/somyanath/friday/issues/36)). The restate and the other specs already cover the rest of that rule, except "don't wait for confirmation", which Friday's one yes overrides.
  - It follows Matt's order at a phase boundary: continue, `/clear`, Pickup note, subagent, `/compact`.
  - It knows the user-only skills exist, and reads a skill's file before describing it.
  - It routes all work; inside UI work, the design skill picks Emil's skills.
- **Design skill** ([#15](https://github.com/somyanath/friday/issues/15)):
  - **Calls and reads** every kept Emil skill in the table above, picked through `emil-ask-emil` and `emil-prototype`'s loadout.
  - **Rules it states:**
    - Emil first (ADR-0008).
    - Reduced motion follows `animation-accessibility`.
    - Lapse is never committed.
    - Only one of `emil-animations` and `animate` loads per task.
    - Words users read go through `emil-unslop-writing`.
  - **What it adds:**
    - The Critic uses Emil's review standards as its craft bar.
    - Builders list conflicts with their brief in the Handoff.
    - Every disagreement between two Emil skills goes into the Decision trail.
    - The Design language is written with `emil-design-system-docs`, plus motion rules the design skill supplies.
- **Switch-on playbook** (`friday-switch-on`, with `scripts/friday on`; decided in [`switch-on.md`](switch-on.md), [#29](https://github.com/somyanath/friday/issues/29)):
  - It replaces `setup-matt-pocock-skills`. `scripts/friday on` creates the issue labels, including wayfinder's, and writes the `skillOverrides` block for Emil's skills.
  - It writes no `docs/agents/` and never edits a project's `CLAUDE.md` or `AGENTS.md` (ADR-0006). The `matt-` copies carry GitHub's issue conventions, including wayfinder's sub-issue and dependency steps, so they need no per-project file.
  - Codex's `[[skills.config]]` entries are written once per machine by `scripts/friday setup` ([`machine-setup.md`](machine-setup.md)).
  - In Friday's own repo, `docs/agents/` and the "Agent skills" block in `AGENTS.md` stay while Matt's installed skills read them, and go in the PR that turns Matt's plugin off there.
- **Weekly sweep** (fog), from `worktree-cleanup`: list old worktrees, show any uncommitted work before deleting, and take `--dry-run`.
- **The Upstream check's Emil section** ([`friday-upstream-check.md`](friday-upstream-check.md#emils-section)): its manifest holds every kept and cut Emil skill above, including the paths of the six read by path.

## Changes ruled when the versions moved

Decided (2026-11-17) in [What do Matt's and pstack's changes since the judged versions change in Friday?](https://github.com/somyanath/friday/issues/36). One row per change between the first and the current [versions judged](#versions-judged). An **Adopt** row on a `matt-` or `pstack-` copy needs no edit, because the copy is built from the current version. Version bumps, pstack's generated Claude Code tree, CI, and fixes to scripts Friday doesn't use are plumbing and aren't listed.

### Matt: `4588b32` (v1.3.1) to `5863806`

| Change | Ruling | Where it lands |
|---|---|---|
| Start every subagent with a fresh context window, not a fork of the parent's conversation ([#1341](https://github.com/mattpocock/skills/pull/1341)) | Adopt | The `matt-` copies of `codebase-design`, `improve-codebase-architecture`, `wayfinder` and `grilling`; the helper in [`friday-research`](friday-research.md) and seats 1 and 2 in [`friday-architect`](friday-architect.md) |
| `grilling` words each question so "yes" accepts the recommendation ([#1193](https://github.com/mattpocock/skills/pull/1193)) | Adopt | `matt-grilling` |
| `tdd` gives each proposed seam a one-line note on what it catches and what it misses ([#1192](https://github.com/mattpocock/skills/pull/1192)) | Adopt | [`friday-tdd`](friday-tdd.md#seams) |
| `code-review` searches the repo for every standards file; `CODING_STANDARDS.md` and `CONTRIBUTING.md` must be on the list when they exist ([#1208](https://github.com/mattpocock/skills/pull/1208)) | Adopt | [`friday-review`](friday-review.md)'s inputs |
| `wayfinder`: only `wayfinder:` labels, no placeholder references, research branches pushed with no PR ([#1181](https://github.com/mattpocock/skills/pull/1181)) | Adopt | `matt-wayfinder` |
| `wizard`: template fixes, including single-quoted `.env` values so secrets with `$`, `#` or quotes survive ([#1198](https://github.com/mattpocock/skills/pull/1198), [#1237](https://github.com/mattpocock/skills/pull/1237)) | Adopt | `matt-wizard`, which `scripts/friday wizard` is built with |
| The GitHub tracker template: comment, then close, because `gh issue close --comment` drops the comment on a closed issue; check the target repo before filing; read issues with `--json`; `gh`'s own sub-issue and blocking flags ([#1228](https://github.com/mattpocock/skills/pull/1228), [#1197](https://github.com/mattpocock/skills/pull/1197), [#1187](https://github.com/mattpocock/skills/pull/1187), [#1169](https://github.com/mattpocock/skills/pull/1169)) | Adopt | The `matt-` copies' issue conventions, now taken from Matt's template ([above](#owned-copies-with-edits)) |
| `setup-matt-pocock-skills` wires a git remote first and creates missing labels ([#1228](https://github.com/mattpocock/skills/pull/1228), [#1197](https://github.com/mattpocock/skills/pull/1197)) | Already covered | [`switch-on.md`](switch-on.md): its first check needs a GitHub remote, and step 5 creates missing labels |
| `diagnosing-bugs` diffs a forced mutation against a pristine copy before trusting the red ([#1209](https://github.com/mattpocock/skills/pull/1209)) | Adopt | `friday-debugging`'s "watch it fail" step, handed to and decided in [What do friday-debugging and friday-prototype do, step by step?](https://github.com/somyanath/friday/issues/27) ([spec](friday-debugging.md#the-bug-branch-skillmd)) |
| `claude-handoff` saves the summary to a file and passes it as `-- "$(cat <file>)"`, so the shell expands nothing in it ([#1185](https://github.com/mattpocock/skills/pull/1185)) | Hand off | [How does work carry across sessions, and does Friday need a memory store?](https://github.com/somyanath/friday/issues/31) |
| `chief-of-staff` keeps its memory in a dated, commit-cited wiki ([#1304](https://github.com/mattpocock/skills/pull/1304), [#1363](https://github.com/mattpocock/skills/pull/1363)) | Hand off | The same ticket. Its "decide yourself which candidates are worth pursuing, then pursue them" after a retro is skipped: Friday improves only by proposal ([`friday-retro`](friday-retro.md)). |
| `implement` fetches the ticket and states its title ([#1196](https://github.com/mattpocock/skills/pull/1196)); `implement-spec` starts a fresh implementer per ticket ([#1342](https://github.com/mattpocock/skills/pull/1342)); `to-tickets` files sub-issues ([#1188](https://github.com/mattpocock/skills/pull/1188)); `ask-matt` reads a skill before describing it ([#1194](https://github.com/mattpocock/skills/pull/1194)) | Already covered | [`friday-implement`](friday-implement.md), where each ticket is its own Fleet session (ADR-0012); [`friday-to-tickets`](friday-to-tickets.md); the entry command |
| `handoff` resolves the temp folder the same way every run ([#1184](https://github.com/mattpocock/skills/pull/1184)) | Skip | `friday-pickup-note` keeps the note in the Project record |
| `teach` | Skip | A cut piece |
| **New:** `software-factory` ([#1316](https://github.com/mattpocock/skills/pull/1316)) | Cut | [Matt's table](#matt-pocock-39) |

### pstack: `88d4751` to `bf0c7cd`

| Change | Ruling | Where it lands |
|---|---|---|
| `interrogate` keeps only findings a run proves, and `autopilot-full` blocks a PR only for a problem shown at its head, not one its base already has ([#986](https://github.com/cursor/plugins/pull/986)) | Adapt, ruled in [Should a Verdict's blocking findings need a run that proves them, and do problems already on the base block a PR?](https://github.com/somyanath/friday/issues/37) | [`friday-review`](friday-review.md#sorting-the-findings) and ADR-0013. Concerns no run could show stay as follow-ups, and the base is always the merge-base with `main` |
| `how` becomes one subagent that explores and explains, and its explorer and explainer prompts are deleted ([#1236](https://github.com/cursor/plugins/pull/1236)) | Skip | `pstack-how` is Friday's own merge, designed in [How are owned copies made and kept current?](https://github.com/somyanath/friday/issues/30). The headings it took from those prompts become Friday's own text. |
| `why` shrinks to one short file without its confidence tiers ([#1236](https://github.com/cursor/plugins/pull/1236)) | Skip | A cut piece. `friday-research` keeps the tiers, and its new history rule goes to the same ticket. |
| `poteto-mode`'s first-message rule: restate the goal, the problem and the smallest expected change; don't wait; stop if the evidence rules out the change; restate the goal in briefs, PRs and final reports ([#986](https://github.com/cursor/plugins/pull/986)) | Adapt | Only the stop rule, in the [entry command](entry-command.md#the-route-line-and-the-restate). The restate, the Builder prompt, the ticket, `friday-pr`'s `## Why` and the Pickup note already cover the rest. Friday waits for Somya's yes, and a guessed change before tracing would anchor a bug fix. |
| `orchestrate` deletes its brief template, ledger and scripts, and adds Topology and Supervision rules ([#1043](https://github.com/cursor/plugins/pull/1043)) | Skip the deletions; hand off the rules | [How do Fleet dispatch and friday-unattended-run start, track and finish jobs?](https://github.com/somyanath/friday/issues/26): adopted in [`fleet-dispatch.md`](fleet-dispatch.md) and `frontier`'s `unscoped` |
| `autonomous-run`: "Mid-run discoveries that support the goal are yours" ([#986](https://github.com/cursor/plugins/pull/986)) | Hand off | The same ticket: narrowed to what blocks the Finish condition, stated in the restate ([`friday-unattended-run`](friday-unattended-run.md#a-problem-outside-the-tickets)) |
| Explain the Number: name the result that would change a decision, and the noise floor, before the run ([#986](https://github.com/cursor/plugins/pull/986)) | Adopt | `pstack-principles`; also told to [How does Friday prove its skills trigger when they should and improve results?](https://github.com/somyanath/friday/issues/34) |
| `sharpen`'s rewritten prompt asks the agent to prototype any choice an experiment can settle ([#1236](https://github.com/cursor/plugins/pull/1236)) | Adopt | `pstack-sharpen` |
| `swarm` renumbers Phase A and fixes a dangling reference ([#807](https://github.com/cursor/plugins/pull/807)); `blast-radius` and `teach` drop their references to `why` ([#1236](https://github.com/cursor/plugins/pull/1236)) | Adopt | `pstack-fan-out`, `friday-review`, `pstack-how` |
| `autopilot-stack` becomes `autopilot-full` without the merge ([#986](https://github.com/cursor/plugins/pull/986)); `reflect` never edits the plugin cache and never pushes ([#800](https://github.com/cursor/plugins/pull/800)); `arena`'s judge never comes from the parent's vendor ([#986](https://github.com/cursor/plugins/pull/986)) | Already covered | `friday-implement`, `friday-retro`, `friday-architect` |
| Fix-round tweaks: rebase when a known concurrent change to the same files lands, push each finished unit before the next, no verifier for a wording-only change ([#986](https://github.com/cursor/plugins/pull/986)) | Skip | GitHub's ruleset requires up-to-date branches, and every PR gets a Verdict |
| New default models: Fable 5.2, Opus 5.5 and Gemini 4 Carbon, with Grok removed ([#1236](https://github.com/cursor/plugins/pull/1236)) | Plumbing | ADR-0001 sets Friday's models |
| A docs note that Claude Code leaves auto-update off for third-party marketplaces ([#806](https://github.com/cursor/plugins/pull/806)) | Adopt | [`machine-setup.md`](machine-setup.md#how-friday-updates-arrive): `autoUpdate` in managed settings, and no `version` in Friday's plugin |
| Changes to cut pieces: `create-formal-verification-skill`, `recall`, `no-comments`, `comment-sicko`, `setup-pstack`, `poteto-help` | Skip | None removes the reason for the cut |
| **New:** `statechart`, `ketchup-video` | Cut | [pstack's table](#workflow-skills-34) |
