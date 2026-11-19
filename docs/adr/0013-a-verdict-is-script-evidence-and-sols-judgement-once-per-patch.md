---
status: accepted
---

# A Verdict is script-made evidence plus Sol's judgement, given once per patch

One command gives every Verdict: `friday-review/scripts/verdict`. A script runs every fixed step: the production build's `launch`, `doctor`, the Finish condition at the head, the Live check, the tests of the features the diff touches, `cleanup` and the post. Sol judges in three parallel `codex exec` calls: the standards axis, the spec axis (which also reads the Live check's evidence and the Decision trail), and Merge Danger. The spec and Merge Danger calls also try to break the change, and must prove each finding with a run. The command, not a model, turns their answers into the result. It reruns every finding at the head and at the merge-base, and only a Blocking finding fails the PR: a failure the rerun shows at the head and not the same way at the merge-base, or a doc line the PR made wrong. A problem the base already has, a standards point, and a concern no run could show become follow-ups for Somya, and don't block.

A patch is the diff from the merge-base with `main` to the head, hashed with `git patch-id --stable`, and it gets one Verdict:

- an unchanged patch carries its Pass or Fail to a new head, and Sol isn't called;
- a new patch gets a fresh Verdict;
- a Fail is never rerun in the hope of a Pass.

The only reruns of a Verdict are one fresh run after a blocked result, and one re-judge of the Blocking findings the Builder disputes. That re-judge covers only whether a user would hit the bug and whether the intent requires the output, never the run itself.

Inconclusive is never a pass. It posts `failure`, then either waits as blocked or goes to Somya, and there is no Opus fallback when Sol is unavailable.

**Sol has no internet.** Its calls ignore Somya's Codex config and environment, can't read the home folder, and reach only localhost and the project's listed outside sites. The copy of the app it attacks runs in the same sandbox, and its Chrome passes only the listed sites. Sol reads text other people may have written, so it gets nothing private to read and nowhere to send it.

This takes ADR-0011's reason, that the script and not the agent writes the evidence, and applies it to the whole Verdict. Sol can't misreport whether a check passed or whether its own finding is real. A judging call that can't reach GitHub or read the Agent account's config can't reach `gh`.

**Alternatives considered:**

- **One Sol session that runs the checks and reviews,** with network on, as the Verification skill spec first had it. Sol would report results a script can produce itself. A networked call could also reach `gh` through the Agent account's config, which is one of ADR-0007's open checks.
- **Allowing a Fail to be rerun.** Sol's judgement varies from run to run, so rerunning until green would turn the Verdict into a lottery. Somya's sampling of merged commits relies on every past Verdict meaning the same thing.
- **pstack `shipping`'s partial carry,** where a result stands when two patches differ only in tests, docs or lint config, after a check for build noise. It's subtle to get right, and a fresh Verdict costs little: 11 Sol runs used under 1% of a week (somyanath/friday#14).
- **Opus standing in when Sol is out of quota.** ADR-0004 needs the other family's Pass before a Non-UI merge.
- **Sol's judgement alone failing a PR,** as the first version of this ADR had it: any Act-on finding was a Fail. A wrong finding cost a Sonnet fix round or the rebuttal, and a chance finding stood for good, because a Fail is never rerun.
- **Rerunning Sol's repros outside the sandbox,** to prove browser bugs. Code Sol wrote to break things would run as Somya, with the whole Mac and the internet.
- **Codex's sandbox with the network fully on.** It brings back the leak that the no-internet rule closes.
- **No network at all, not even localhost.** Bugs that only a running app or a browser shows, off the ticket's scenario, could never block, and would merge as follow-ups.
- **Dropping concerns no run could show,** as pstack does. Friday's sandbox still can't run some bugs, such as ones that need an outside service off the list, and those are the ones Somya would want to see.

Decided in "How does a Verifier reach a Verdict, and what does the merge step do with it?" (somyanath/friday#24, 2026-10-28 to 11-02). Changed in "Should a Verdict's blocking findings need a run that proves them, and do problems already on the base block a PR?" (somyanath/friday#37, 2026-11-18 to 11-19), which follows pstack's `interrogate` and `autopilot-full` at `bf0c7cd`. Detailed in `docs/specs/friday-review.md` and `docs/specs/friday-merge.md`.

## Consequences

- **ADR-0011 is amended:** Sol runs `check` attached to Claude's Chrome only when investigating. For a Verdict, the command runs `check` itself.
- **The Builder writes the ticket's scenario test first,** from the ticket's words, as its first commit, and it must fail at the base commit. The Verifier compares the test at that commit with the head, and any weakening is a Fail.
- **On Contested work an Opus seat joins Sol** on the standards and spec axes. It has no shell, so it writes its repros, and the script runs them as it runs Sol's. A Blocking finding from either seat is a Fail, and if either seat can't run, the result is blocked. ADR-0001 still holds: Sol judges every PR, and the Opus seat can only add Fails.
- **The `verdict` check run concludes `success` or `failure`, never `neutral`,** because GitHub counts `neutral` and `skipped` as passing a required check.
- **The merge step only reads the `verdict` check.** The PR stage asks for every Verdict, the carry after a rebase included.
- **Every Verdict gets a line in the private Verdict ledger,** and its evidence stays in `~/.friday/verdicts/`. The public check run names no model, no path and nothing of Friday, and any test key value in a seat's text is replaced before it's posted.
- **Follow-ups reach Somya** in the check run and in the task's last reply, and Somya picks which become issues. The Builder may fix only standards follow-ups on lines the PR wrote, and only in a fix round after a Fail.
- **The walls are checked.** Machine setup reruns the sandbox tests on each new Codex version, and the Verdict command reruns the Chrome test whenever Chrome's version changes. If one fails, Verdicts run with no network at all, and say so.
- **ADR-0007's open check,** that a networked `codex exec` can't reach `gh`, stays unneeded for Verdicts. Sol's calls reach only localhost and the listed sites, and can't read the Agent account's config.
- **Checks to run before relying on this:**
  - GitHub and the merge hook read the newest `verdict` run when a head has two;
  - a real project's app starts in Sol's sandbox, and a Playwright repro attaches to Sol's Chrome.
