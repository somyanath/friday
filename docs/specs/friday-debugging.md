# `friday-debugging`

**Status:** decided (2026-11-25) in [What do friday-debugging and friday-prototype do, step by step?](https://github.com/somyanath/friday/issues/27). Nothing here is built yet.

**What it is:**

- A Playbook (ADR-0009): it takes one bug or one performance problem from a failing repro to a Ready PR.
- **Who starts it:**
  - `/friday`, for "a bug" and "Performance" in Non-UI work ([route table](entry-command.md#non-ui-work));
  - the design skill's Refinement path, for a bug in UI work ([`design-skill.md`](design-skill.md#refinement-path));
  - an Unattended run, as a single task, hillclimb included ([`friday-unattended-run`](friday-unattended-run.md#what-a-run-takes));
  - `/friday` again for the bug tickets that a graph's final review files ([`friday-implement`](friday-implement.md)).
- **Three branches:** the bug branch (`SKILL.md`), the performance branch with its hillclimb mode, and the forensics step that either can enter.

**Built from** (ADR-0002, [skill rulings](skill-rulings.md#friday-debugging)):

| Upstream | Piece | What Friday takes |
|---|---|---|
| Matt | `diagnosing-bugs` at `5863806` | The redact rule. Phase 1's feedback loop that can go red, its ten ways to build one, tightening, and its completion checklist. Reproduce and minimise. 3–5 ranked, falsifiable hypotheses. One variable at a time, with tagged logs. The regression test at a correct seam, or "no correct seam" as the finding. Step 5.2's mutation diff ([mattpocock/skills#1209](https://github.com/mattpocock/skills/pull/1209)). The Phase 6 cleanup checklist. `scripts/hitl-loop.template.sh`. |
| pstack | `bug-fix` playbook | Reproduce it yourself on the running app. Binary-search the cause. Ship only what the evidence justifies, and revert what a refuted hypothesis motivated. The failing repro lands before the fix. Wrong-surface or "inconclusive" is not a pass. The reply. |
| pstack | `perf-issue` playbook | A vetted baseline, the seven performance mantras in order, a measurement after every attempt, artifacts compared, and the number cited in the PR |
| pstack | `hillclimb` playbook | One change, one measurement, keep or revert. A frozen, sensitivity-proven harness. A stop predicate with a floor on attempts. Push past the first plateau. The reply. |
| pstack | `runtime-forensics` playbook | Capture a live signal, reduce it to the smoking gun, prove the mechanism on the running process, map it to source. A diagnosis, not a fix. |
| pstack | `benchmark-checklist` | All of it: the claim written first, the seven questions, the report |
| pstack | `principle-fix-root-causes`, `principle-attack-the-premise` | Is the triggering state legitimate; ask "why" until a wrong decision; check for the pattern. After two fixes on one premise fail, write the premise down and test it. Both are read from `pstack-principles`. |
| pstack | `why` | Read the history first: `git log` and blame on the code the evidence names ([skill rulings](skill-rulings.md#workflow-skills-34)) |

**Dropped:**

- pstack's subagents for the investigation and the fix ([below](#who-does-what));
- pstack's parallel hillclimb attempts in worktrees ([below](#hillclimb-mode-hillclimbmd));
- `architect` before a fix that "crosses a function boundary". Only a new module shape goes to `friday-architect`;
- Cursor's `/loop`, the control skill (it's the Verification skill here), and the throughput checkpoint line;
- `trace-forensics`, which is cut ([skill rulings](skill-rulings.md#playbooks-23)): a trace someone hands over isn't supported.

## Frontmatter

```yaml
---
name: friday-debugging
description: Diagnose and fix a bug or a performance problem on the running app, from a failing repro to a ready PR, with a hillclimb mode for one target number and a forensics step for leaks and spins.
disable-model-invocation: true
metadata:
  upstream-matt: "skills/engineering/diagnosing-bugs"
  upstream-pstack: "pstack/skills/poteto-mode/playbooks/bug-fix.md, pstack/skills/poteto-mode/playbooks/perf-issue.md, pstack/skills/poteto-mode/playbooks/hillclimb.md, pstack/skills/poteto-mode/playbooks/runtime-forensics.md, pstack/skills/benchmark-checklist, pstack/skills/principle-fix-root-causes, pstack/skills/principle-attack-the-premise"
---
```

- **User-only,** like every Playbook. Matt's `diagnosing-bugs` was open to Claude, and the ruling's complaint, that it "fires on simple questions, worst on Sol", is fixed by this. A question about how something behaves goes to `pstack-how` instead.
- **Codex:** `agents/openai.yaml` sets `policy: allow_implicit_invocation: false`. Sol judges and never debugs, so a Verdict call can't wander into this Playbook.
- **Provenance** and licence notices: plain-string `metadata` keys naming paths at the judged versions, and one `THIRD-PARTY-NOTICES.md` at the plugin root ([`friday-upstream-check.md`](friday-upstream-check.md#provenance), [#30](https://github.com/somyanath/friday/issues/30)).
- **Skill folder:**

  ```
  friday-debugging/
    SKILL.md              the bug branch: redact, the light pass, the full process, stops, reply
    performance.md        the performance branch: one-off fix
    hillclimb.md          the hillclimb mode
    forensics.md          the forensics step
    benchmark-checklist.md  pstack's checklist, used before any number is reported
    scripts/
      measure             runs a metric N times, alternating sides; prints median, range, errors, work count
      profile             cpu | heap | trace from the running app
      reduce              shrinks an artifact to its smoking gun
      hitl-loop.template.sh  Matt's, for a loop that needs a person
  ```

## Who does what

| Step | Who | Model |
|---|---|---|
| Everything: reproduce, investigate, fix, measure, open the PR, drive it to Ready | the session that runs the Playbook | Sonnet 5.5 (`high`) |
| Find files and read code, when the area is unfamiliar | Explore subagents returning pointers, as in `friday-implement` | Haiku 5.5 |
| Shrink a trace or heap snapshot | the `reduce` script, never a model | none |
| The Verdict | the Verdict command and Sol ([`friday-review`](friday-review.md)) | GPT-6.1 Sol |

- **No subagents for the fix.** pstack hands each investigation and fix to an Opus xhigh subagent. Friday's Builders write their own code (ADR-0012), and the Verdict from the other family is the separation pstack wanted.
- **Large artifacts never enter the context whole.** `reduce` prints the top hot functions, the retaining paths or the long tasks, and the session reads that.

## Redact

Matt's rule: every secret in a command, output or artifact the skill shows becomes `<REDACTED>`. Loops read credentials from environment variables. From captured artifacts, quote only the lines that carry the signal. If the redacted output isn't enough, say so.

## The bug branch (`SKILL.md`)

By the time it starts, `/friday` has picked the Route, restated the task and created or reused the issue ([entry command](entry-command.md#issue-first)).

1. **Where it runs:** as `friday-implement`'s step 1. The branch is `<type>/<issue>-<slug>` ([entry command](entry-command.md#issue-first)), or the Refinement path's `refinement/<issue>-<slug>`.
2. **UI bugs read first** the Surface's Gate records and its Design language, so "wrong" means wrong against what was signed off. Skipped when the Refinement path called it, since its step 2 already did this.
3. **Emil first** (ADR-0008):
   - motion that feels wrong goes to `debug-animation`;
   - dropped frames in the UI go to `emil-performance`, or `animation-performance` for motion, before the performance branch.

   Their findings come back here for the repro and the fix.
4. **The light pass:**
   1. **Reproduce once** on the running app: the Verification skill's `launch --dev`, then drive the user path. Or run the failing command. Capture the exact symptom.
   2. **Read the evidence:** the stack trace or console error, the code at the line it names, and that code's recent history (`git log`, `git blame`: `why`'s "read the history first").
   3. **If the evidence names one cause in one place,** state it and go to step 6. No minimising, no hypothesis list, no instrumentation.
5. **The full process** runs when any of these is true:
   - it didn't reproduce on the first try;
   - the evidence names no cause, or more than one;
   - the light fix's repro still fails;
   - the bug is intermittent.

   It follows Matt's phases 1 to 4:
   1. **A feedback loop that can go red.** Matt's ten ways in order, his tightening (faster, sharper, deterministic) and, for a flaky bug, a higher reproduction rate rather than a clean repro. Done when one command, already run and shown, is red-capable, deterministic, fast and agent-runnable. "No theory before a loop that can fail."
   2. **Reproduce and minimise:** it's the user's symptom, not a nearby one. Cut one element at a time until every remaining one is load-bearing.
   3. **3–5 ranked hypotheses,** each with its prediction ("if X is the cause, changing Y makes it disappear"). Seeded by the history and by binary search: each pass takes the split that rules out the most.
      - **Somya present:** the list is shown, and work goes on without waiting (Matt: "don't block on it").
   4. **Instrument,** one variable at a time:
      - a debugger or REPL first;
      - in browser code, DevTools logpoints at a source line, which edit no file ([tools](#tools));
      - otherwise logs tagged `[DEBUG-<4 hex>]`, removed at cleanup by one grep.

      Never "log everything and grep".
   5. **The root cause,** checked with `principle-fix-root-causes`: the first place the system did something wrong, and whether the triggering state is legitimate. If it is, handle it where it broke. If it shouldn't exist, find what produced it, because a guard there hides the bug.
      - **Somya present:** it shows the root cause and waits for a go before writing the fix. Fixing the wrong cause is the costliest mistake here.
      - **In an Unattended run:** it decides, and writes a Decision trail row.
6. **Pin the "before"** at the base commit, as `friday-implement`'s step 3:
   1. **A bug with a user path:** the failing Live check scenario is the branch's first commit, at `.agents/scenarios/<issue>-<slug>.spec.ts`. It's the repro on the running app, and the same test [#24](https://github.com/somyanath/friday/issues/24) already requires.
   2. **A regression test at a seam,** through `friday-tdd`, only where a correct seam exists: one where the test exercises the real bug pattern as it happens at the call site. Where none exists, that's the finding (Matt), and it goes in the PR as a Follow-up.
   3. **A bug with no user path** (a CLI, a backend job): the seam test or the loop script is the repro.
   4. **Watch it fail.** If the red was forced by mutating code or a fixture, `diff` against a pristine copy to prove the mutation landed before trusting it ([mattpocock/skills#1209](https://github.com/mattpocock/skills/pull/1209)).
7. **Fix,** the smallest change the evidence justifies. Fix the pattern, not just the instance. Anything that "might help" is a hypothesis and doesn't ship. When evidence refutes a hypothesis, revert what it motivated.
   - **It fixes only what blocks the Finish condition.** Anything else becomes a Follow-up in the reply ([#26](https://github.com/somyanath/friday/issues/26)).
8. **Watch it pass,** then rerun the step 4 or step 5 loop on the original, un-minimised scenario. Wrong-surface or "inconclusive" is not a pass.
9. **Attack the premise** (`principle-attack-the-premise`): when two fixes that share a premise have failed, write the premise down in one sentence and test it before the next fix.
10. **Cleanup,** Matt's Phase 6 checklist: the repro no longer reproduces, the regression test passes or the missing seam is noted, no `[DEBUG-` left (grep) and no logpoints set, throwaway harnesses deleted.
11. **Then as `friday-implement`'s steps 7 to 10:** the Decision trail, the checks before the PR, the PR with `friday-pr` (the correct hypothesis stated in its body, Matt's Phase 6), and the PR stage to a Ready PR.

### Stops

It stops with the evidence, as a comment on the issue plus `stuck` in an Unattended run ([#26](https://github.com/somyanath/friday/issues/26)), or as a talk with Somya in a session Somya started, when:

- **no loop that can go red can be built.** It lists what it tried and asks Matt's three: access to an environment that reproduces it, a redacted captured artifact, or permission for temporary production instrumentation;
- **a second premise has also failed** after the premise attack;
- **the fix needs a new module shape:** "needs friday-architect", because Somya picks the shape;
- **the evidence rules out the change Somya approved** (`poteto-mode`'s first-message rule, [#36](https://github.com/somyanath/friday/issues/36));
- `friday-implement`'s stop rule fires after the PR opens.

### Reply

pstack's: what was broken, the root cause, the fix and how it was verified, with the failing-then-passing repro output pasted (redacted). Then the PR link, the Decision trail's decisions, every `skip:` line and any Follow-ups.

## Performance branch (`performance.md`)

For a one-off fix: "the dashboard takes 4 s to load". pstack's `perf-issue`, with Matt's "measure first, fix second".

1. **Write the claim first** in the words you'd ship ("p50 load 4.1 s → under 2 s on the seeded 5k-row account"). The checklist tests that sentence.
2. **Baseline** with `measure` on the production build (`launch --prod`), vetted with `benchmark-checklist.md`. Before anything runs, check the machine's load (`uptime`) and stop what's competing, or interleave and say so.
3. **Trace to ground hypotheses** with `profile trace` (or `profile cpu`) and `reduce`, plus DevTools' Insights for page loads ([tools](#tools)). No ceiling is claimed without running it.
4. **The mantras in order,** cheapest first: don't do it; do it but not again; do it less; do it later; do it when they're not looking; do it concurrently; do it cheaper. Stop at the first one that meets the target.
5. **One attempt at a time,** each measured before the next.
6. **Compare** the before and after artifacts, and the numbers with `measure`. The checklist again before anything is reported.
7. **The repro and PR** as the bug branch's steps 6, 10 and 11. The repro here is the scenario test plus the `measure` command that shows the number.

**Reply:** the verdict (faster, slower, no measurable difference or inconclusive), the number with its unit, run count, range and limiter (`benchmark-checklist`'s report), and the artifact paths.

## Hillclimb mode (`hillclimb.md`)

For improving one number over many rounds, such as a Lighthouse score or p95 latency. pstack's `hillclimb`.

1. **The Finish condition is the stop predicate:** the metric, which direction is better, a target, and a floor on attempts so a lucky early win can't end the run ("≥ 50% better than baseline and ≥ 10 attempts"). It's set at the restate, or read from the issue in an Unattended run.
   - **Ceiling: 20 attempts.** pstack has none, and an Unattended run needs one. It's a starting number, revised from the usage log.
2. **Ground the workload:** name what can move the number (data size, history, state, concurrency) and pick a case that reproduces the complaint. If none does, fix the repro instead of climbing.
3. **Build the harness** on `measure`, prove it can tell a hard case from an easy one, vet it with the checklist, then **freeze** it. It prints its error count and work count, so every keep-or-revert checks questions 4 and 7 for free. Record the baseline and a green run of the regression gate (the tests that must keep passing).
4. **One attempt at a time, in this session.** No parallel worktrees: each would need its own app, and parallel runs on one machine add noise to every number. Each attempt:
   1. a hypothesis that names a mechanism ("defer the chart bundle off the boot path, because it blocks first paint"), ordered by the mantras;
   2. one change;
   3. measure with the frozen harness, and run the regression gate;
   4. **keep** only if the number moves past the noise and the gate stays green. Otherwise revert it all;
   5. one commit per kept change, staging only the files changed;
   6. **a Decision trail row either way:** the hypothesis, kept or reverted, the delta against the noise, and a pointer to the measurement. No separate `decision.tsv`; the Verdict already reads the trail.
5. **Push past the first plateau:** after several rejects in a row, change category, combine near-misses or try something bolder. Correctness and simplicity outrank the number: revert a win that breaks behaviour, and keep a simplification that holds the number.
6. **Stop** when the predicate is met, when only marginal ideas remain, or at the ceiling, reporting the best so far. Never relax the predicate to meet it.
7. **One PR** with the kept commits in the order they landed. Its body gives one primary number; the runs, range and limiter go in a collapsed section, because a public PR can't link a local file.

**Reply:** the metric and target, baseline to final with the percent change, attempts run (kept and reverted), each kept change on one line, the trail path, and the best idea to try next.

## Forensics step (`forensics.md`)

pstack's `runtime-forensics`. The bug or performance branch enters it when the loop shows the symptom but logs can't explain it: a leak, a spinning process, a visual glitch.

1. **Capture the live signal** with `profile`: a CPU profile for spinning, a heap snapshot for a leak (two, before and after the repeated action), a trace for a glitch.
2. **Reduce it** with `reduce` to the smoking gun: the function on the hot path, the retaining path from the leaked object to a GC root, the loop firing without input.
3. **Prove the mechanism** before believing it: run code in the live page (`evaluate_script`), or set a logpoint, and watch the prediction come true.
4. **Map it to source:** file, symbol, the line that allocates or schedules.
5. **Back to the branch** that entered it, for the repro and the fix.

**When Somya asks only "why"** ("why does memory grow after each search?"), it stops here: the diagnosis goes on the issue as a comment, with the signal, the reduced finding, how the mechanism was proved, the source location and the artifact paths. No branch, no PR.

## Tools

Every number and artifact comes from a script, as Live checks do (ADR-0011). The model reads and judges what the scripts print.

- **The app and its Chrome** come from the project's Verification skill: `launch --prod` for anything measured, `launch --dev` while reproducing ([`verification-skill.md`](verification-skill.md#commands)).
- **Chrome DevTools CLI** (`chrome-devtools`, from the `chrome-devtools-mcp` package, Apache-2.0):
  - **what it adds:** DevTools' own trace Insights (`performance_analyze_insight`, e.g. `LCPBreakdown`, `DocumentLatency`), heap-snapshot analysis (retaining paths, dominators, `compare_heapsnapshots`), logpoints at a source line, and source-mapped console stack traces;
  - **how:** `profile` and `reduce` call it with `--output-format=json`, attached to the Verification skill's Chrome with `chrome-devtools start --browserUrl http://127.0.0.1:<port>`, always with `--no-usage-statistics`, `--no-performance-crux`, and `--workspace` set to the evidence folder;
  - **the session may call it directly while investigating,** for a logpoint or one insight. Any number reported in a PR still comes from `measure`;
  - **run through** `npx -p chrome-devtools-mcp@<pinned> chrome-devtools`, never installed globally and never in a project's dependencies. The pin moves only on purpose. Checked at v1.14.0 (2026-11-24).
  - **Not used:** its MCP server, where the model drives every step and writes the evidence (3.7× Playwright's tokens in the [browser-drivers research](https://github.com/somyanath/friday/blob/research/browser-drivers/docs/research/browser-drivers.md)), and its Claude Code plugin, which tracks `@latest` and adds skills Claude starts on its own.
- **Lighthouse** for page scores: `npx lighthouse@<pinned> --port <Chrome's port>`, never in a project's dependencies.
- **Non-web code:** the runtime's own profiler, such as `node --cpu-prof`, `node --heapsnapshot-signal` or `py-spy`.
- **Artifacts** go to the temp evidence folder, as a Live check's do. The PR carries the numbers, never the files.
- **`measure`** runs each side at least 5 times, alternating A, B, A, B, and prints the median, the range, the error count and the work count as JSON. One run is allowed only for a ballpark Somya asked for, and it says so.

## In an Unattended run

As [`friday-unattended-run`](friday-unattended-run.md) and [#26](https://github.com/somyanath/friday/issues/26) set it:

- It runs in the run's session, as a single task, hillclimb included.
- Where it would ask Somya (the root cause, a seam, a hypothesis re-ranking), it decides and writes a row in the ticket's Decision trail, `~/.friday/trails/<project>/<issue>-<slug>.tsv`, which its Verdict reads.
- Its [stops](#stops) are a comment on the issue with the evidence, plus `stuck`.

## Calls

`friday-tdd`, `friday-pr`, `friday-implement`'s PR stage, the Verification skill, `pstack-principles` (`fix-root-causes`, `attack-the-premise`), `pstack-decision-trail`, `emil-unslop-code` (as in `friday-implement`'s checks before the PR), `debug-animation`, `emil-performance`, `animation-performance`; Haiku Explore subagents.
