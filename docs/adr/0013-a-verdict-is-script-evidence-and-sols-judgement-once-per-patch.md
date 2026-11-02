---
status: accepted
---

# A Verdict is script-made evidence plus Sol's judgement, given once per patch

One command gives every Verdict: `friday-review/scripts/verdict`. A script runs every fixed step: the production build's `launch`, `doctor`, the Finish condition at the head, the Live check, the tests of the features the diff touches, `cleanup` and the post. Sol only judges. It runs three parallel `codex exec` calls in a read-only sandbox with no network: the standards axis, the spec axis (which also reads the Live check's evidence and the Decision trail), and Merge Danger. The command, not a model, turns their answers into the result: any Act-on finding is a Fail.

A patch is the diff from the merge-base with `main` to the head, hashed with `git patch-id --stable`, and it gets one Verdict:

- an unchanged patch carries its Pass or Fail to a new head, and Sol isn't called;
- a new patch gets a fresh Verdict;
- a Fail is never rerun in the hope of a Pass.

The only reruns are one fresh run after a blocked result, and one re-judge of the findings the Builder disputes with proof.

Inconclusive is never a pass. It posts `failure`, then either waits as blocked or goes to Somya, and there is no Opus fallback when Sol is unavailable.

This takes ADR-0011's reason, that the script and not the agent writes the evidence, and applies it to the whole Verdict. Sol can't misreport whether a check passed, and a judging call with no network can't reach `gh`.

**Alternatives considered:**

- **One Sol session that runs the checks and reviews,** with network on, as the Verification skill spec first had it. Sol would report results a script can produce itself. A networked call could also reach `gh` through the Agent account's config, which is one of ADR-0007's open checks.
- **Allowing a Fail to be rerun.** Sol's judgement varies from run to run, so rerunning until green would turn the Verdict into a lottery. Somya's sampling of merged commits relies on every past Verdict meaning the same thing.
- **pstack `shipping`'s partial carry,** where a result stands when two patches differ only in tests, docs or lint config, after a check for build noise. It's subtle to get right, and a fresh Verdict costs little: 11 Sol runs used under 1% of a week (somyanath/friday#14).
- **Opus standing in when Sol is out of quota.** ADR-0004 needs the other family's Pass before a Non-UI merge.

Decided in "How does a Verifier reach a Verdict, and what does the merge step do with it?" (somyanath/friday#24, 2026-10-28 to 11-02); detailed in `docs/specs/friday-review.md` and `docs/specs/friday-merge.md`.

## Consequences

- **ADR-0011 is amended:** Sol runs `check` attached to Claude's Chrome only when investigating. For a Verdict, the command runs `check` itself.
- **The Builder writes the ticket's scenario test first,** from the ticket's words, as its first commit, and it must fail at the base commit. The Verifier compares the test at that commit with the head, and any weakening is a Fail.
- **On Contested work an Opus seat joins Sol** on the standards and spec axes. An Act-on finding from either seat is a Fail, and if either seat can't run, the result is blocked. ADR-0001 still holds: Sol judges every PR, and the Opus seat can only add Fails.
- **The `verdict` check run concludes `success` or `failure`, never `neutral`,** because GitHub counts `neutral` and `skipped` as passing a required check.
- **The merge step only reads the `verdict` check.** The PR stage asks for every Verdict, the carry after a rebase included.
- **Every Verdict gets a line in the private Verdict ledger,** and its evidence stays in `~/.friday/verdicts/`. The public check run names no model, no path and nothing of Friday.
- **Checks to run before relying on this:**
  - a read-only `codex exec` call has no network;
  - GitHub and the merge hook read the newest `verdict` run when a head has two.
