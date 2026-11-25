# `friday-review`

**Status:** decided (2026-11-02) in [How does a Verifier reach a Verdict, and what does the merge step do with it?](https://github.com/somyanath/friday/issues/24). Changed (2026-11-19) in [Should a Verdict's blocking findings need a run that proves them, and do problems already on the base block a PR?](https://github.com/somyanath/friday/issues/37): a finding blocks only when the script's rerun shows it, everything else real becomes a Follow-up, and Sol's calls are walled in. Changed (2026-11-25) in [How do Fleet dispatch and friday-unattended-run start, track and finish jobs?](https://github.com/somyanath/friday/issues/26): the Contested seat runs Opus at `xhigh`, and the Decision trail is read from `~/.friday/trails/`. Nothing here is built yet.

**What it is:**

- The review half of a Verifier's check; the Live check is the other half (ADR-0004). It holds the review instructions and the Verdict command.
- **Two modes:**
  - **`pr`:** the judging inside one Verdict, on one PR's head;
  - **`graph`:** the review in a Ticket graph's final check, of the graph's merged commits.
- **Who reads it:** Sol, through Codex. On Contested work, an Opus seat reads it too. Never the session that wrote the code.
- **Who starts it:** only the Verdict command (`pr`) and the graph loop's final check (`graph`). Claude never loads it on its own (`disable-model-invocation: true`).
  - There is no manual "review this" route. `/friday check on PR 42` and Claude Code's own `/code-review` already cover that.
- **The Verdict** is ADR-0013's: script-made evidence plus Sol's judgement, given once per patch.

**Built from** (ADR-0002, [skill rulings](skill-rulings.md#friday-review)):

| Upstream | Piece | What Friday takes |
|---|---|---|
| Matt | `code-review` | Standards and spec as separate calls, never merged or reranked; Fowler's smell baseline, with repo standards overriding it; failing early on a bad ref or an empty diff; searching the repo for every standards file |
| pstack | `interrogate` | "A finding survives only when a run proves it": the break-it brief, each finding as a command, its output and the output the intent requires, a rerun of every command, and a Dropped count per seat; a seat from a second model when the design is contested (`feature` step 7) |
| pstack | `blast-radius` | Merge Danger: the one fact the change is safe because of, proven on its proof ladder; the features the change touches |
| pstack | `shipping` playbook | Only a verdict from an agent that didn't write the code counts; a verdict carries when `git patch-id` is unchanged |
| pstack | `autopilot-full` playbook | What blocks: a failing run at the head or a doc line the PR made wrong, and only a bug a user would hit, a failed gate or a wrong shipped doc. A problem the base already has doesn't block unless the PR copies it or newly reaches it. Everything else is a follow-up |
| pstack | `swarm`, `feature` | "Inconclusive" is not a pass; a gap is not a pass; one rerun after a blocked result |
| pstack | `orchestrate` playbook | The verification ledger |
| Emil | `emil-ui-review`, `review-animations` | Read by path on UI PRs; never copied |

## Frontmatter

```yaml
---
name: friday-review
description: Review one PR for its Verdict, or a merged Ticket graph for how its tickets fit. Run only by the Verdict command and the graph loop's final check.
disable-model-invocation: true
metadata:
  upstream-matt: "skills/engineering/code-review"
  upstream-pstack: "pstack/skills/interrogate, pstack/skills/blast-radius, pstack/skills/swarm, pstack/skills/poteto-mode/playbooks/shipping.md, pstack/skills/poteto-mode/playbooks/orchestrate.md, pstack/skills/poteto-mode/playbooks/autopilot-full.md"
---
```

- **Codex:** `agents/openai.yaml` sets `policy: allow_implicit_invocation: false`. No seat discovers the skill: each call's prompt names the file to read.
- **Provenance** and licence notices: plain-string `metadata` keys naming paths at the judged versions, and one `THIRD-PARTY-NOTICES.md` at the plugin root ([`friday-upstream-check.md`](friday-upstream-check.md#provenance), [#30](https://github.com/somyanath/friday/issues/30)).
- **Skill folder:**

  ```
  friday-review/
    SKILL.md            what each mode is for, pointing to its file
    pr.md               the pr mode: the brief, the calls and how findings are sorted
    graph.md            the graph mode
    schemas/            JSON Schemas for each call's answer
      axis.json
      merge-danger.json
      touched-failure.json
      graph.json
    scripts/
      verdict           the Verdict command
      graph-review      the graph mode's command
      allow-proxy       the proxy that lets Sol's Chrome reach only the listed sites
  ```

- **Locked:** managed settings deny Edit and Write on the installed plugin folder. An agent can run the commands but can't change them, or the instructions the seats read, with its normal tools. Changes go through Friday's own repo, at attended.

## The Verdict command

`friday-review/scripts/verdict <pr> [--rebuttal <file>]`

- **Who runs it:** the PR stage at its step 4 ([`friday-implement`](friday-implement.md#pr-stage-pr-stagemd)), for every Friday PR, UI work included. Nothing else asks for a Verdict. `friday-merge` only reads the `verdict` check ([`friday-merge`](friday-merge.md)).
- **Output:** JSON, and its errors say what to do instead, like every Friday command.

### Steps

1. **Check the inputs** (Matt's fail-early check). If anything is missing, it refuses, posts nothing, and its error names what to supply:
   - the PR comes from a Friday issue. A PR Friday didn't open, such as Dependabot's or Somya's own, gets "no Friday issue: Somya merges as admin";
   - the issue has a Finish condition, and either scenario words or a "no new user path" line;
   - a Decision trail exists;
   - the workspace is at the PR's head, with a clean tree;
   - CI is green on the head;
   - the diff from the merge-base is not empty.
2. **One Verdict per head.** If the head already has one, it returns that one and stops. Running the command again never re-rolls a result.
3. **Compute the patch:** the diff from the merge-base with `main` to the head, hashed with `git patch-id --stable`.
4. **Carry when the patch is unchanged.** If the Verdict ledger holds a Pass or a Fail for this PR with the same patch-id, it posts that result on the new head as "Pass, carried from abc123" or "Fail, carried from abc123", then stops. Nothing is launched and no model is called. An Inconclusive never carries.
5. **Gather the inputs** into `inputs/` in a new evidence folder. Sol reaches no outside site except the project's list, so everything it reads is written there first:
   - the issue, the spec issue it links, the PR body and the diff;
   - the Decision trail, from `~/.friday/trails/<project>/<issue>-<slug>.tsv` ([`fleet-dispatch.md`](fleet-dispatch.md#decision-trails));
   - the scenario file's diff since its first commit;
   - the list of the repo's standards files: every file that documents how code should be written, found by searching the worktree. `CODING_STANDARDS.md` and `CONTRIBUTING.md` are always on it when they exist (Matt's `code-review`, [mattpocock/skills#1208](https://github.com/mattpocock/skills/pull/1208));
   - the project's list of outside sites, read from `main` ([below](#where-sols-runs-happen)).
6. **Run the fixed steps.** Each touched app's Verification skill runs them, and no model is involved:
   1. `launch --prod`;
   2. `doctor`;
   3. the Finish condition at the head;
   4. `check` on the ticket's scenario at both sizes, with `VERIFY_OUT` set to the evidence folder.
   - A deleted scenario file, or a `skip`, `fixme` or `only` added to it, is a Fail without asking a seat.
7. **Make Sol's targets** ([where Sol's runs happen](#where-sols-runs-happen)):
   - a clean copy of the head for each call;
   - on a project with a Verification skill, Sol's own copy of the app at the head, inside the sandbox;
   - on a UI project, Sol's Chrome.
8. **Judge.** The three calls below run in parallel, and on Contested work the Opus seat's two calls run alongside them.
9. **Rerun every finding.** Each finding's command runs again in a fresh copy at the head, and again at the merge-base. The script, not a seat, then sorts each finding as Blocking, Follow-up or Dropped ([Sorting the findings](#sorting-the-findings)).
10. **Second pass.** `check` runs on the touched features' map tests, as named by the Merge Danger call. If one fails, a fourth Sol call reads that test's `result.json`, the ticket's words and the diff, and answers:
    - **intended:** the ticket changed that behaviour on purpose. The failure is noted, not a Fail, because the ticket's own scenario covers the new behaviour;
    - **regression:** a Fail;
    - **can't tell:** Inconclusive, needs Somya.
11. **`cleanup`,** for the Live check's app and for Sol's copies. The evidence stays.
12. **Check the tree again:** still clean, and still at the PR's head. If not, the result is Inconclusive (blocked).
13. **Decide, mechanically:**
    - **Fail** if any of these holds:
      - the Finish condition fails;
      - a Live check test fails at either size;
      - the scenario was weakened;
      - a touched test failed as a regression;
      - any seat has a Blocking finding.
    - **Inconclusive, needs Somya:** a seat answered "can't tell", or raised a security, auth, data or migration concern no run settled.
    - **Inconclusive, blocked:** a step couldn't run (see [When there's no Verdict](#when-theres-no-verdict)).
    - **Pass** otherwise. Follow-ups never change the outcome.
14. **Post** the `verdict` check run on the head, signed in as the App ([below](#signing-in-as-the-app)), once any test key value in the seats' text is replaced ([below](#where-sols-runs-happen)).
15. **Write the ledger line** and print the JSON.

**Time limit:** a Verdict that runs past 30 minutes counts as blocked, Sol's copies and reruns included. Like the other numbers here, it's a starting value, revisited from the usage log.

### The calls

Each call runs inside Sol's walls ([below](#where-sols-runs-happen)):

```
env -i HOME="$HOME" PATH="$PATH" \
  codex exec --ignore-user-config --disable apps --enable network_proxy \
    -m gpt-6.1-sol -c model_reasoning_effort=high --ephemeral \
    -c 'default_permissions="verdict"' -c 'permissions.verdict.filesystem={…}' \
    -c 'permissions.verdict.network={…}' \
    -C <its copy> --output-schema <schema> -o <answer file> "<prompt>" < /dev/null
```

The prompt names `pr.md` and the input files. Sol runs at `high` effort. Because `--ignore-user-config` drops Somya's Codex config, the call names the model itself.

| Call | Seats | Its copy | Reads | Answers |
|---|---|---|---|---|
| **Standards** | Sol; Opus too on Contested work | Read-only | The diff; the standards files on step 5's list, and the repo's rules, such as its comment rule; Matt's smell baseline. On UI PRs, also `emil-ui-review`, plus `review-animations` when motion changed, read by path. | Points, each with `file:line` and the standards line it cites or the smell it names. They are always Follow-ups. |
| **Spec** | Sol; Opus too on Contested work | Writable, with the brief | The diff; the issue's Finish condition and scenario words; the spec issue; the Live check's `result.json` and screenshots; the Decision trail; the scenario's diff since its first commit | Findings by the brief, aimed at the Finish condition, the scenario words and the spec issue; whether the scenario was weakened |
| **Merge Danger** | Sol | Writable, with the brief | The diff; the PR's Merge Danger line; the Feature map's index | The door and blast radius checked against the code; the one fact the change is safe because of; the touched features whose map tests prove it; findings by the brief, aimed at those features |
| **Touched failure** (only when a touched test fails) | Sol | Read-only | That test's `result.json`; the ticket's words; the diff | Intended, regression, or can't tell |

### The brief

The spec and Merge Danger calls get pstack's brief (`interrogate`, at `bf0c7cd`):

> Break this change. Prove each finding with a run against the real code, such as a failing test, a repro script, or command output that shows the wrong behavior. Keep repros in your own worktree. Report each finding with a title, the exact command, the output it printed, and the output the intent requires. Leave out anything you did not run. That covers style, naming, structure, and risks that need a future change to matter. No findings is a valid result.

Friday adds:

- **Failure text:** a short piece of the failing output that shows the problem, such as `expected 300, received 299`. The script looks for it in the rerun, so the script, not a model, tells whether the same failure shows up somewhere else.
- **From an entry point:** prove it from where a user gets in (a public export, a CLI command, a route handler or a UI action), or give the call chain from one. Where the PR adds a path to the problem, prove it through that path.
- **The intent:** cite the line that requires the expected output: the Finish condition, the scenario words, the spec issue or the ticket.
- **Docs need no run:** for a doc line the PR made wrong, cite the line, the code it contradicts and the diff hunk that made it wrong.
- **What you couldn't run** isn't left out, unlike in pstack:
  - a correctness concern no run could show is reported as `unproven`, with what running it would take (such as "needs a payment provider that isn't on the list") and the call chain;
  - a security, auth, data or migration concern is reported as `security`.

The standards call keeps one rule in place of the old lead-judgment filters: each point cites its line in a standards file, or names the smell.

### Sorting the findings

The script sorts every finding once, from facts. The same patch then gets the same result more often, whatever Sol's luck on the day.

| Place | Which findings | What happens |
|---|---|---|
| **Blocking** | A run whose failure text shows when the script reruns it at the head, and doesn't show the same way at the merge-base. A doc finding whose hunk is in the diff. | Fail |
| **Follow-up** | A run that fails the same way at the merge-base, because the base already had the problem. Every standards point. Every `unproven` concern. | Listed, and doesn't block ([below](#what-a-verdict-leaves)) |
| **Dropped** | A run whose rerun at the head doesn't show its failure text. A doc finding whose hunk isn't in the diff. | Counted per call, with the reason, in the evidence folder and the ledger |

- **The merge-base rerun judges "copies or newly reaches".** A copied bug lives in new code, and a newly reached one goes through the PR's new path, so neither fails the same way at the merge-base. When the rerun gets it wrong, it blocks too much rather than too little. Take a bug already on `main` whose repro calls a function the PR renamed: it fails differently at the merge-base, so it blocks, and the rebuttal settles it.
- **A failure that is only the sandbox refusing a site** is dropped, and the Verdict names the site, so it can be added to the list on `main`.
- **`security` concerns** work as before: one no run settled makes the Verdict Inconclusive, needs Somya.
- **What a run can't settle,** whether a user would hit it and whether the intent requires that output, goes to the [rebuttal](#when-theres-no-verdict).
- **An empty review is valid.** No lead merges or reranks findings across calls or seats, because Matt keeps the axes apart so one can't mask the other.

**The Merge Danger proof** comes from running code, never from the author's word: the second pass runs the tests it names. That is the top rung of `blast-radius`'s proof ladder.

### Where Sol's runs happen

Sol runs code it wrote to break things, right after reading text other people may have written. Its calls are walled in so a tricked Sol has nothing private to read and nowhere to send it (ADR-0013). Each wall was tested on Codex 0.163.0 ([Facts found](#facts-found-while-deciding)).

- **What Sol can read,** through a Codex permission profile passed on each call:
  - the whole disk except Somya's home folder;
  - inside the home folder, only these: the tool folders machine setup lists for this Mac, such as `~/.nvm` where Node lives ([`machine-setup.md`](machine-setup.md#what-it-applies)); the skill files its prompt names; `inputs/`; and its own copy.
  - It writes only to its copy and the temp folders.
- **Its copy:** a clean checkout of the commit, with dependencies installed outside the sandbox, so it holds no git-ignored file such as `.env`. No call reads the PR's worktree.
- **Network:** localhost and the project's listed outside sites, through Codex's network proxy, and nothing else. The proxy's rules are per host, and a port in a rule is ignored.
- **No ways around it:**
  - `--ignore-user-config` drops Somya's Codex config, with its hooks and MCP servers;
  - `--disable apps` drops `codex_apps`, Codex's link to ChatGPT's connected apps.

  Both run outside the sandbox and could reach the internet. `env -i` keeps only `HOME` and `PATH`, so no token in the environment reaches Sol's commands. The Opus seat already does the same with `--strict-mcp-config`.
- **Sol's copy of the app,** on a project with a Verification skill:
  - The command runs the project's `launch --prod --no-browser --second` from a second clean checkout, inside Codex's sandbox with a profile of its own. That profile can't read the home folder either, and reaches only the listed sites. So an app bug that returns any file it's asked for, the kind Sol hunts, can't show Sol a secret.
  - It gets the workspace's test keys, which the Verification skill allows only in test mode, in its own folder, which Sol can't read. Sol gets the seed's throwaway test password.
  - It uses the second set of ports `SKILL.md` names in the workspace's block.
  - It runs at the head while Sol judges. For the reruns, each finding that needs the app gets a fresh launch of that commit's copy, at the head and, only when needed, at the merge-base.
- **Sol's Chrome,** on a UI project. Chrome won't start inside Codex's sandbox, so the command starts it outside:
  - headless, with a fresh profile and a debugging port from the second set;
  - WebRTC switched off by a setting written into that profile before launch;
  - `--proxy-server` pointing at `allow-proxy`, a small proxy that passes only the listed sites. Loopback skips the proxy, so the app loads.
- **The list of outside sites** is in the project's Verification skill ([`verification-skill.md`](verification-skill.md#commands)) and is read from `main`, so a PR can't widen its own Verdict's sandbox.
- **Test keys:** before anything is posted, the command replaces any test key value it finds in a seat's text. It knows the exact values, so this is a plain text match.
- **When a wall stops holding:**
  - machine setup's Codex check reruns the sandbox tests on each new Codex version ([`machine-setup.md`](machine-setup.md#what-it-applies));
  - the command reruns the Chrome test whenever Chrome's version changes, which happens every few weeks;
  - if either fails, or if Sol's copy of the app or its Chrome won't start, the Verdict runs with no network at all, and says so in the check run.

### The second seat, on Contested work

- **When:** the PR's issue carries the `contested` label.
  - `friday-architect` adds it when its cross-judge recommends a different design than the one picked, and says so on the ticket.
  - The tickets that create or change that interface carry the label; tickets that only call it don't ([`friday-architect`](friday-architect.md#contested), [#28](https://github.com/somyanath/friday/issues/28)).
  - This is pstack's order: `architect` first, then `interrogate` "if the design is contested".
- **Who:** Opus 5.5 at `xhigh`, running the standards and spec calls with the same instructions and schemas as Sol's:

  ```
  claude -p --model opus --effort xhigh --restricted --tools Read,Grep,Glob \
    --strict-mcp-config --add-dir <evidence folder>/inputs \
    --json-schema "$(cat schemas/axis.json)" --output-format json \
    --no-session-persistence "<prompt>"
  ```

  It has no shell, no web and no MCP servers. It runs from its own clean copy, so its file tools reach only that copy and `inputs/`, never an app's folder with its test keys.
- **Its repros:** it can't run them, so it writes each repro's files and command into its answer. The script runs them exactly as it runs Sol's: in fresh copies at the head and at the merge-base, inside the same walls. Since it can't try its repros first, more of them will be dropped.
- **Combining:** a Blocking finding from either seat is a Fail. The check run marks each Blocking finding "raised by both reviewers" or "raised by one". Two findings are the same when their failure text and `file:line` match.
- **Disputes:** a rebuttal goes to the seat that raised the finding. A finding both raised goes to both, and it stands if either holds it.
- **Unavailable:** if either seat can't run, Claude's usage limit included, the Verdict is Inconclusive (blocked). A Contested PR never gets a one-seat Verdict, and Opus never stands in for Sol.
- **ADR-0001 still holds.** Sol judges every PR, and the Opus seat can only add Fails, never remove one.
- **Cost:** the ledger counts Opus calls beside Sol calls, so the usage log shows what the seat costs.

## When there's no Verdict

Inconclusive is never a pass. It posts `failure`, because GitHub counts `neutral` as passing a required check.

| Case | Examples | Posted | The PR stage then | Fix round? |
|---|---|---|---|---|
| **Missing input** | No Finish condition, scenario words or Decision trail; a dirty tree, or not at the head; CI not green yet | Nothing. The command refuses, and no model is called. | Supplies what the error names, then asks again | No |
| **Blocked** | A Codex or Claude limit or outage; `launch` or `doctor` failing; Chrome missing; over 30 minutes; the tree changed during the run | ✗ "Inconclusive: blocked" | One fresh run, like a CI flake. A second Blocked on the same patch stops the ticket (`stuck`). | No |
| **Undecided** | Ambiguous ticket words; a touched failure nobody can classify; a security, auth, data or migration concern | ✗ "Inconclusive: needs Somya" | Stops and asks Somya. In a graph, the ticket goes `stuck`. | No |
| **Disputed Fail** | The Builder thinks no user would hit a Blocking finding, or that the intent doesn't require its expected output | ✗ The Fail stands | Answers with the call chain or the ticket's words, then may run `verdict <pr> --rebuttal <file>` once per patch | Yes, if a seat holds |

- **`--rebuttal <file>`:** the file lists each disputed Blocking finding with the Builder's answer to one of two questions: would a user hit it, and does the intent require that output. Only those findings are judged again, by the seat that raised them, and nothing else is rerun.
  - **The run itself can't be disputed.** The script reran it, so "the command doesn't fail" is never an answer.
  - If every disputed finding is withdrawn and nothing else failed, the result is Pass.
  - Either way, the result goes up as a new `verdict` check run on the same head.
- **Sol's walls failing** never blocks a Verdict. It runs with no network at all and says so ([above](#where-sols-runs-happen)).
- **No fallback:** when Sol is out of quota, the PR waits as Blocked. It never falls back to Opus, because ADR-0004 needs the other family for a Non-UI merge.
- **No re-rolls:** a patch with a Fail is never run again in the hope of a Pass. The only reruns are the ones in this table.

## What a Verdict leaves

### On GitHub (public)

A `verdict` check run on the PR's head commit:

| Outcome | `conclusion` | `title` |
|---|---|---|
| Pass | `success` | Pass |
| Pass, carried | `success` | Pass, carried from abc123 |
| Fail | `failure` | Fail |
| Fail, carried | `failure` | Fail, carried from abc123 |
| Inconclusive | `failure` | Inconclusive: blocked, or Inconclusive: needs Somya |

- **Summary** (Markdown, at most 65,535 characters):
  - the Finish condition's command and its result;
  - each Live check test, pass or fail at both sizes, and the touched features' tests;
  - the Blocking findings, each with `file:line`, its command and failure text, and the spec or doc line it cites, and on Contested work whether one reviewer raised it or both;
  - "Follow-ups (don't block)": each with `file:line` and what it cites, marked `unproven` or "already on `main`" where that applies;
  - Merge Danger's safety fact and its rung on the proof ladder;
  - one line when Sol ran with no network, with the reason.
- **Never in it:** model names, paths, or anything that names Friday. Projects are public. Any test key value in a seat's text is replaced before posting.
- **Not attached:** the Verifier's screenshots. The Builder's are already in the PR body (`friday-pr`), and the Builder can read the evidence folder on the same machine.

### Private, in `~/.friday/verdicts/<project>/`

Beside `~/.friday/gates/`.

- **An evidence folder per Verdict,** `<pr>-<short head>/`:
  - `inputs/`: what the seats read;
  - `live/`: `result.json`, screenshots, traces and videos;
  - `seats/`: each call's raw answer, for the Builder to read;
  - `runs/`: each rerun's command, output and exit code, at the head and at the merge-base;
  - `copies/`: the clean copy each call worked in, and Sol's copies of the app. A call can read only its own copy, never an app's folder with its test keys;
  - `verdict.json`: the command's output.

  The weekly sweep deletes old evidence folders ([#35](https://github.com/somyanath/friday/issues/35)).
- **The Verdict ledger,** `ledger.jsonl`, kept for good. One line per Verdict:
  - PR, head, patch-id and outcome;
  - the head it was carried from;
  - the number of Blocking findings and Follow-ups, and the Dropped count per call with the reasons;
  - whether Sol ran with no network, and why;
  - Sol calls, Opus calls and minutes;
  - the evidence path;
  - the merge commit and time, which `friday-merge` adds after merging.

  The carry rule reads it, and it feeds the usage log (ADR-0004).

### The command's JSON

| Field | Holds |
|---|---|
| `pr`, `head`, `patch_id` | What was judged |
| `outcome` | `pass`, `fail` or `inconclusive` |
| `reason` | `blocked` or `needs-somya` when Inconclusive |
| `carried_from` | The earlier head, when carried |
| `checks` | The Finish condition, each Live check test at both sizes, the touched features' tests |
| `findings` | Every finding: call; place (`blocking`, `follow_up` or `dropped`); kind (`run`, `doc`, `unproven`, `security` or `standards`); `file:line`; what it cites; its command and failure text; the reruns at the head and the merge-base; which seats raised it; an ID for `--rebuttal` |
| `sandbox` | `walled`, or `no-network` with the reason |
| `check_run` | The check run's URL |
| `evidence` | The evidence folder |
| `next` | What the PR stage does next, in words |

A refusal returns `error` (what's missing) and `do_instead` (what to supply).

## Signing in as the App

The `verdict` check is accepted only from Friday's private GitHub App (ADR-0007). The command signs in by itself:

1. Reads the App's private key from Somya's macOS Keychain.
2. Signs a JWT with RS256: `iat` 60 seconds in the past, `exp` at most 10 minutes ahead, `iss` set to the App's client ID.
3. `GET /repos/{owner}/{repo}/installation` for the installation ID.
4. `POST /app/installations/{id}/access_tokens`, narrowed to this one repo and to `checks: write`. The token lasts one hour.
5. `POST /repos/{owner}/{repo}/check-runs`: name `verdict`, the head SHA, status `completed`, and the conclusion and output above.

- **The token** stays inside the process. It is never printed, logged or written to disk.
- **No "post this result" mode.** The command posts only what its own run produced, in the same process.
- **Agents are denied** reading the key directly, by managed settings (ADR-0007).
- **The App's permissions:** Checks (read and write) and Metadata (read), nothing else.

## Friday's own repo

- **No Verification skill,** so the command skips `launch`, `doctor`, the Live check and the second pass. The summary says `skip: Live check (no Verification skill)`. The Finish condition and the seats run as usual.
- **Posted, not required.** The repo is private on GitHub Free, where rulesets aren't available, so GitHub can't require `verdict`. The merge hook checks for `verdict` ✓ before it asks Somya, and that is the gate ([entry command](entry-command.md#fridays-own-repo)).

## `graph` mode

`friday-review/scripts/graph-review <spec issue>` runs once per graph, in the graph loop's final check, after the last ticket merges ([`friday-implement`](friday-implement.md#graph-loop-graphmd)).

1. Writes the spec issue, its tickets and the graph's merged commits into an evidence folder.
2. **One Sol call** at `high`, following `graph.md`, inside the same walls as a Verdict's ([above](#where-sols-runs-happen)). It gets a clean copy of `main` after the last merge with the brief, plus, on a project with a Verification skill, Sol's copy of the app at that commit. It judges only how the tickets fit together, not each ticket's own lines, which had their own Verdicts:
   - code duplicated or clashing across tickets;
   - two tickets solving one problem two ways;
   - whether the spec as a whole is met, including requirements no ticket covered.
3. **Reruns every defect** the way a Verdict does, with `main` after the last merge as the head and `main` before the first merge as the base. A defect stays a defect only when its failure text shows on `main` after the last merge, and doesn't show the same way before the first merge.
4. **Returns JSON:**
   - `defects`, each with its command, its failure text, its reruns and the tickets involved. They become bug tickets in the same graph, which `/friday` routes to `friday-debugging`;
   - `follow_ups`: everything else real, `unproven` concerns included, listed for Somya to choose from. The final check lists them together with each ticket's follow-ups from its Verdict.

It posts no Verdict. Fixes that come out of it don't trigger another whole-graph review.

## Dropped from the upstreams

- **`interrogate`'s lead reviewer,** who reruns each finding, merges findings that share a root cause, and weighs a lone model's finding lower. Friday's rule is mechanical: the script reruns every finding and sorts it, and the axes stay apart (Matt).
- **`interrogate`'s "Leave out anything you did not run".** Friday keeps those concerns as `unproven` follow-ups. Some bugs still can't run in Sol's sandbox, such as ones that need an outside service off the list, and Somya would want to see them.
- **The old `interrogate`'s lead judgment** (pstack at `88d4751`, deleted in [cursor/plugins#986](https://github.com/cursor/plugins/pull/986)): the buckets Act on, Consider, Noted and Dismissed, and the filters nitpick gravity, hypothetical vs actual, and "I would have done it differently". The rerun now does their job for blocking findings.
- **`interrogate`'s Grok seat.** The second seat is Opus, and only on Contested work.
- **Matt's side-by-side report for a human.** It becomes the check run's summary.
- **`shipping`'s `PASS+NOTES`.** Follow-ups are listed in the check run and the task's last reply instead.
- **`autopilot-full`'s stacked base,** "the PR below it in a stack". Friday has no stacks (ADR-0012), so the base is always the merge-base with `main`.
- **`shipping`'s partial carry,** where a result stands when the patches differ only in tests, docs or lint config, after a noise check. A new patch gets a fresh Verdict (ADR-0013).
- **`blast-radius`'s arena step** ([skill rulings](skill-rulings.md#friday-review)).
- **`swarm`'s many verifiers.** One Verifier per PR, with a second seat only on Contested work (ADR-0004).
- **Sol running `check` for a Verdict,** with network on ([Verification skill](verification-skill.md#commands), ADR-0011 amended). Sol still can when investigating.

## Facts found while deciding

- **git 2.53.0, `git patch-id`:** "A 'patch ID' is nothing but a sum of SHA-1 of the file diffs associated with a patch, with line numbers ignored." `--stable` ignores whitespace, and file order doesn't change the result.
- **codex-cli 0.163.0, `codex exec`:**
  - `-s, --sandbox`: `read-only`, `workspace-write` or `danger-full-access`;
  - `-c key=value`; `-C, --cd`; `--ephemeral`; `--ignore-user-config`; `--json`;
  - `--output-schema <FILE>`: "Path to a JSON Schema file describing the model's final response shape";
  - `-o, --output-last-message <FILE>`: "Specifies file where the last message from the agent should be written".
  - Codex's sandboxing page ([learn.chatgpt.com/docs/sandboxing](https://learn.chatgpt.com/docs/sandboxing)) doesn't state the sandbox's default network access. It says only that `danger-full-access` "removes the filesystem and network boundaries".
- **Codex 0.163.0's sandbox, tested on this Mac** (2026-11-18 and 11-19, [#37](https://github.com/somyanath/friday/issues/37)), through `codex sandbox` and real `codex exec` calls:
  - **The plain modes:** `read-only` runs commands but writes nothing, not even `/tmp`. `workspace-write` writes its own folder and `/tmp`. Neither reaches the internet or localhost. Both can read the whole disk, `~/.codex/auth.json` included.
  - **Permission profiles** (`default_permissions="<name>"`, with `permissions.<name>.filesystem` values `read`, `write` or `deny`, and special paths such as `:root`, `:workspace_roots`, `:tmpdir` and `:slash_tmp`; the more specific path wins):
    - with `:root` readable and the home folder denied, reading `~/.codex/auth.json`, `~/.ssh`, `~/.zshrc` or the `gh` config fails;
    - `node`, `node --test` and `git` run once `~/.nvm` and `~/.gitconfig` are allowed back, and writes to `/tmp` need `:tmpdir` and `:slash_tmp`;
    - a workspace root inside the home folder stays readable;
    - a profile with nothing readable but the workspace aborts every program (exit 134);
    - a real `codex exec` under the profile couldn't read `auth.json`, ran Node, had no internet, and still signed in to Codex.
  - **Environment variables** pass into Sol's commands, names containing `TOKEN` included. `env -i HOME="$HOME" PATH="$PATH"` in front of `codex exec` still runs.
  - **Somya's config loads** into every call: its hooks, its MCP servers and the built-in `codex_apps` connector. With `--ignore-user-config --disable apps`, Sol is left with its shell, wait, `request_user_input`, `clock.sleep` and the subagent tools.
  - **The network proxy** (`--enable network_proxy`, with `permissions.<name>.network`'s `enabled`, `allow_local_binding` and `domains`):
    - a listed host answers and others don't: example.com gave 200, and openai.com and the internet at large were blocked;
    - rules are per host: `"127.0.0.1:8765"="allow"` also let through port 8766, and `"127.0.0.1:8766"="deny"` blocked the whole host;
    - with `allow_local_binding` off, a program can't start a server (`EPERM`), and direct loopback is blocked. With it on, local ports are reachable directly, skipping the proxy. The config schema: it "Permits local servers and direct host-loopback connections and skips the proxy's additional private-network destination checks. Proxy domain rules still apply."
  - **A server started inside the sandbox** under the profile answers from outside, can't read the home folder (`EPERM`), and reaches only listed sites (Node with `NODE_USE_ENV_PROXY=1`).
  - **Chrome 157** won't start inside Codex's sandbox (exit 134), as [#14](https://github.com/somyanath/friday/issues/14) found. Started outside it, with a fresh profile and `--proxy-server` pointing at a proxy that passes only listed sites, it can be driven through its debugging port by a script inside the sandbox:
    - the app loads, and listed sites and their subdomains load;
    - unlisted sites and bare IP addresses are blocked, in a new private window too;
    - `--force-webrtc-ip-handling-policy=disable_non_proxied_udp` didn't stop WebRTC reaching an outside STUN server. Writing `webrtc.ip_handling_policy = "disable_non_proxied_udp"` into the profile's `Default/Preferences` before launch did, in a new private window too.
  - **Local apps on this Mac** refuse a request with no login: Superset 401, Claude Code 404, Figma's agent and AirPlay 403. Superset's login is in `~/.superset/auth-token.enc`.
- **Claude Code 2.1.314, `claude --help`:**
  - `--json-schema <schema>`: "JSON Schema for structured output validation (only works with --print)";
  - `--tools <tools...>`: "Specify the list of available tools from the built-in set";
  - `--restricted`: "removes the built-in tools that run commands or code (Bash, PowerShell and the other code-running tools) and WebFetch unless --tools names them, and ignores user, project and local settings files (managed settings and --settings still apply; add --strict-mcp-config to skip MCP servers too). Also confines the file tools to the working directories (--add-dir included)";
  - `--effort` takes low, medium, high, xhigh or max; `--no-session-persistence` works only with `--print`.
- **GitHub, required checks** ([about protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)):
  - "Required status checks must have a `successful`, `skipped`, or `neutral` status";
  - a check tied to an app as its source blocks merging when "any other person or integration" sets it.
- **GitHub, check runs** ([REST: check runs](https://docs.github.com/en/rest/checks/runs)):
  - "Write permission for the REST API to interact with checks is only available to GitHub Apps";
  - conclusions: `action_required`, `cancelled`, `failure`, `neutral`, `success`, `skipped`, `stale`, `timed_out`, and "only GitHub can set" `stale`;
  - `summary` and `text`: "Maximum length: 65535 characters". `external_id` is optional;
  - a rerequest returns 403 if the run "doesn't belong to the authenticated GitHub App".
- **GitHub, App sign-in** ([JWT](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-a-json-web-token-jwt-for-a-github-app), [installation token](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-an-installation-access-token-for-a-github-app)):
  - `exp` "must be no more than 10 minutes into the future". The JWT "must be signed using the `RS256` algorithm", and the page recommends `iat` "60 seconds in the past";
  - for `iss`, "Use of the client ID is recommended";
  - "The installation access token will expire after 1 hour". The `repositories` and `permissions` body parameters narrow it.
- **GitHub, rulesets on this repo:** `GET /repos/somyanath/friday/rulesets` returns 403, "Upgrade to GitHub Pro or make this repository public to enable this feature".
- **pstack at 88d4751:**
  - `interrogate`: "The adversarial signal comes from model diversity, not assigned personas", and "Findings two or more models raised independently are the highest signal";
  - `poteto-mode`: "Contested design → the **interrogate** skill (multi-model adversarial) before shipping", and "A second opinion is the same prompt against a different model. Agreement is high-signal";
  - `feature`: step 2 runs `architect`, and step 7 says "If the design is contested, `interrogate` before shipping". So `architect` picks a design, and `interrogate` reviews the code built from it;
  - `shipping` step 1: "Only a verdict from an agent that did not write the code counts". "Green CI and an approving bot review are not verdicts";
  - `swarm`: "A gap does not count as a pass".
- **pstack at `bf0c7cd`** ([cursor/plugins#986](https://github.com/cursor/plugins/pull/986)):
  - `interrogate`: "A finding survives only when a run proves it." "Verify each finding per arena Phase F by rerunning its command. Keep a finding when the output shows the failure and the failure breaks the intent. Drop the rest." Its report keeps "**Dropped**: for each adversary, the count of dropped findings and why";
  - `autopilot-full`: "Block a PR only for a problem you can show, with a failing run at the head or a doc line the PR made wrong. A problem the PR's base already has, whether trunk or the PR below it in a stack, doesn't block unless the PR copies it or newly reaches it. Only a bug a user would hit, a failed gate, or a wrong shipped doc blocks, and everything else goes in a follow-up."
- **Matt's `code-review` (v1.3.1):** "A bad ref or empty diff should fail here, not inside two parallel sub-agents". "Do **not** merge or rerank findings, because the two axes are deliberately separate".

## Checks to run before relying on this

- GitHub, and the merge hook, read the newest `verdict` run when a head has two, after a rebuttal.
- The `claude -p` line above refuses Bash and the web, and returns JSON that matches the schema.
- A full `codex exec` call with the proxy on still reaches the model. The proxy tests used `codex sandbox`.
- A Playwright repro can attach to Sol's Chrome from inside the sandbox. The test used a plain script on Chrome's debugging port.
- A real project's app starts under the app profile, and its test-mode sign-in works through the list. The test used a stand-in server.
- The proxy's `domains` match subdomains the way the list means them.
- How long Sol's copies and reruns add to a Verdict, against the 30-minute limit.

## Handed on

- **[How do Fleet dispatch and friday-unattended-run start, track and finish jobs?](https://github.com/somyanath/friday/issues/26)** (now in [`fleet-dispatch.md`](fleet-dispatch.md#decision-trails) and [`friday-unattended-run.md`](friday-unattended-run.md#the-end)):
  - where the Decision trail lives, since the command reads it;
  - an Unattended run's report lists each PR's follow-ups for Somya to pick from, as `autopilot-full`'s reply lists "parked follow-ups".
- **[What do friday-to-tickets, friday-architect and friday-research do, step by step?](https://github.com/somyanath/friday/issues/28):**
  - `friday-to-tickets` writes each ticket's scenario words (the user path and the expected result), or "no new user path";
  - `friday-architect` records whether its cross-judge recommended a different design, and which tickets get `contested`.
- **[What do the switch-on playbook and the machine setup script do, step by step?](https://github.com/somyanath/friday/issues/29)** (now in [`machine-setup.md`](machine-setup.md) and [`switch-on.md`](switch-on.md)):
  - register the App with Checks (read and write) and Metadata (read), and install it on every project and on Friday's own repo;
  - the Keychain item for its key;
  - the managed deny rules on the plugin folder and on reading the key;
  - the `contested` label.
- **[Which recurring jobs does Friday run, on which mechanism, and what does the weekly sweep do?](https://github.com/somyanath/friday/issues/35):** deleting old evidence folders in `~/.friday/verdicts/`, Sol's copies inside them included, and keeping the ledger.
