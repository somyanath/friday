# `friday-merge`

**Status:** decided (2026-11-02) in [How does a Verifier reach a Verdict, and what does the merge step do with it?](https://github.com/somyanath/friday/issues/24). Nothing here is built yet.

**What it is:**

- The Playbook (ADR-0009) that runs the Merge step. It merges a Ready PR of Non-UI work as far as the project's Autonomy level lets an agent merge. Only `/friday` or Somya starts it.
- **Where it starts:**
  - `/friday merge PR 42` ([entry command](entry-command.md#prs-and-pausing));
  - the end of `friday-implement`'s one-ticket branch, once the PR is Ready;
  - the graph loop, once for each Ready PR ([`friday-implement`](friday-implement.md#graph-loop-graphmd)).
- **It never merges UI work.** Somya merges that at the Ship gate (ADR-0007).
- **It never runs a Verdict.** It reads the `verdict` check, and a PR without ✓ goes back to the PR stage. The PR stage asks for every Verdict, rebases included ([`friday-review`](friday-review.md#the-verdict-command)).
- **The name:** "merge" is the word the hook, the ruleset and ADR-0004 already use. "`friday-ship`" would clash with the Ship gate, the one place UI work merges, and this skill never touches UI work.

**Built from** (ADR-0002, [skill rulings](skill-rulings.md#friday-merge)):

| Upstream | Piece | What Friday takes |
|---|---|---|
| pstack | `shipping` playbook | Its single-PR rules: merge only what a verdict covers, one PR at a time, and read the PR back after merging |
| pstack | `autopilot-full` playbook | "If trunk would force a third rebase past merge prep, hold and report" |

## Frontmatter

```yaml
---
name: friday-merge
description: Merge a Ready PR of Non-UI work, as far as the project's Autonomy level allows. Started by /friday.
argument-hint: "<PR link | number>"
disable-model-invocation: true
metadata:
  upstream-pstack: "pstack/skills/poteto-mode/playbooks/shipping.md, pstack/skills/poteto-mode/playbooks/autopilot-full.md"
---
```

- **Codex:** `agents/openai.yaml` sets `policy: allow_implicit_invocation: false`.
- **Skill folder:** `SKILL.md` only.

## Steps

1. **Read the PR:**
   - `gh pr view` for the head SHA, base, merge state, labels and changed files;
   - `gh pr checks` for its checks;
   - the project's Autonomy level from its Project record.

   A PR Friday didn't open stops here: "no Friday issue: Somya merges as admin".
2. **Stop for UI work.** Any of these means UI work (ADR-0007):
   - a `ui-work` label;
   - a missing or doubled kind label;
   - a changed file on a Pause path in `CODEOWNERS`.

   It reports "at the Ship gate: Somya merges in the browser". **A background session also stops here.** It reports the PR as Ready, because background sessions never merge.
3. **Behind `main`, or conflicting:**
   - The PR goes back to the PR stage to rebase. In a graph, that's the ticket's own session, since a branch has one writer (ADR-0012). Otherwise, it's this session.
   - The PR stage rebases, CI reruns, and the Verdict carries or runs fresh ([`friday-review`](friday-review.md)). Then this skill starts again at step 1.
   - **The third rebase of one PR holds** and tells Somya. When `main` keeps moving faster than the PR can merge, the work that collides needs ordering, and that's Somya's call.
4. **Read the Verdict:** the `verdict` check on the head. Anything but ✓ goes back to the PR stage: Fail, Inconclusive, missing, or on an older head.
5. **Merge, by Autonomy level:**

   | Level | What it does |
   |---|---|
   | attended | `gh pr merge <pr> --squash --match-head-commit <sha>`. The merge hook asks Somya. |
   | unattended to PR | No merge call, since the hook would only deny it. It reports "Ready, Somya merges". In a graph, the loop watches for Somya's merge. |
   | unattended to merge | The same command. The hook allows it once the merge conditions hold (ADR-0004). |

   - **`--match-head-commit`** makes GitHub refuse the merge if the head moved after step 4, so what merges is the commit the Verdict covers.
   - **Never `--auto`,** which the hook denies, and never `--admin`.
6. **Read the PR back** with `gh pr view <pr> --json state,mergeCommit,baseRefName`: the state is `MERGED` and the base is `main`. A merge command can report success when it only queued the PR (pstack `shipping` step 4). Anything else is reported, not retried.
7. **Record the merge** on the Verdict's ledger line: the merge commit and the time.

**Reply:** the PR, the step it ended at, and the merge commit. If it stopped instead, why it stopped and who acts next.

## In Friday's own repo

- **Same steps.** The repo is fixed at attended, so the hook always asks Somya.
- **GitHub doesn't require `verdict` there,** because the private repo on GitHub Free has no rulesets. The hook's check for `verdict` ✓, then its ask, is the gate ([entry command](entry-command.md#fridays-own-repo)).

## Dropped from pstack's `shipping`

- **Stacks:** landing bottom-up, the contiguous verified run and its ceiling, and retargeting a base after its parent merges. Friday's PRs are never stacked (ADR-0012).
- **`--auto`** and the rule to arm it only when a verdict covers the head. `--match-head-commit` does that job on a plain merge.
- **Re-checking verdicts by `git patch-id`.** That lives in the Verdict command now, run by the PR stage.
- **Origin and forge resolution,** and its cloud-agent verifiers.
- **Its queued-stack watcher.**

## Facts found while deciding

- **gh 2.90.0, `gh pr merge --help`:**
  - `--match-head-commit SHA`: "Commit SHA that the pull request head must match to allow merge";
  - `--auto`: "Automatically merge only after necessary requirements are met";
  - `--admin`: "Use administrator privileges to merge a pull request that does not meet requirements";
  - `-s, --squash`: "Squash the commits into one commit and merge it into the base branch".
- **pstack at 88d4751:**
  - `shipping` step 4: "Read the PR back for the result … because a merge command can report success when a merge queue only queued the PR, and a requested auto-merge is not a merge";
  - `autopilot-full` step 5: "If trunk would force a third rebase past merge prep, hold and report to the root, which sequences the colliding work".

## Handed on

- **[How do Fleet dispatch and friday-unattended-run start, track and finish jobs?](https://github.com/somyanath/friday/issues/26)** (now in [`fleet-dispatch.md`](fleet-dispatch.md#watch)):
  - how a rebase request reaches a ticket's own session;
  - how the graph loop watches for Somya's merge at unattended to PR.
