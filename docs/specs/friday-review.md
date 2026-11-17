# `friday-review`

**Status:** decided (2026-11-02) in [How does a Verifier reach a Verdict, and what does the merge step do with it?](https://github.com/somyanath/friday/issues/24). Nothing here is built yet.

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
| pstack | `interrogate` | Lead judgment's four buckets, nitpick gravity, hypothetical vs actual; a seat from a second model when the design is contested (`feature` step 7) |
| pstack | `blast-radius` | Merge Danger: the one fact the change is safe because of, proven on its proof ladder; the features the change touches |
| pstack | `shipping` playbook | Only a verdict from an agent that didn't write the code counts; a verdict carries when `git patch-id` is unchanged |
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
  upstream-pstack: "pstack/skills/interrogate, pstack/skills/blast-radius, pstack/skills/swarm, pstack/skills/poteto-mode/playbooks/shipping.md, pstack/skills/poteto-mode/playbooks/orchestrate.md"
---
```

- **Codex:** `agents/openai.yaml` sets `policy: allow_implicit_invocation: false`. No seat discovers the skill: each call's prompt names the file to read.
- **Provenance** and licence notices: plain-string `metadata` keys naming paths at the judged versions, and one `THIRD-PARTY-NOTICES.md` at the plugin root ([`friday-upstream-check.md`](friday-upstream-check.md#provenance), [#30](https://github.com/somyanath/friday/issues/30)).
- **Skill folder:**

  ```
  friday-review/
    SKILL.md            what each mode is for, pointing to its file
    pr.md               the pr mode: the calls and lead judgment
    graph.md            the graph mode
    schemas/            JSON Schemas for each call's answer
      axis.json
      merge-danger.json
      touched-failure.json
      graph.json
    scripts/
      verdict           the Verdict command
      graph-review      the graph mode's command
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
5. **Gather the inputs** into a new evidence folder. The seats have no network, so everything they read is written there first:
   - the issue, the spec issue it links, the PR body and the diff;
   - the Decision trail;
   - the scenario file's diff since its first commit;
   - the list of the repo's standards files: every file that documents how code should be written, found by searching the worktree. `CODING_STANDARDS.md` and `CONTRIBUTING.md` are always on it when they exist (Matt's `code-review`, [mattpocock/skills#1208](https://github.com/mattpocock/skills/pull/1208)).
6. **Run the fixed steps.** Each touched app's Verification skill runs them, and no model is involved:
   1. `launch --prod`;
   2. `doctor`;
   3. the Finish condition at the head;
   4. `check` on the ticket's scenario at both sizes, with `VERIFY_OUT` set to the evidence folder.
   - A deleted scenario file, or a `skip`, `fixme` or `only` added to it, is a Fail without asking a seat.
7. **Judge.** The three calls below run in parallel, and on Contested work the Opus seat's two calls run alongside them.
8. **Second pass.** `check` runs on the touched features' map tests, as named by the Merge Danger call. If one fails, a fourth Sol call reads that test's `result.json`, the ticket's words and the diff, and answers:
   - **intended:** the ticket changed that behaviour on purpose. The failure is noted, not a Fail, because the ticket's own scenario covers the new behaviour;
   - **regression:** a Fail;
   - **can't tell:** Inconclusive, needs Somya.
9. **`cleanup`.** The evidence stays.
10. **Check the tree again:** still clean, and still at the PR's head. If not, the result is Inconclusive (blocked).
11. **Decide, mechanically:**
    - **Fail** if any of these holds:
      - the Finish condition fails;
      - a Live check test fails at either size;
      - the scenario was weakened;
      - a touched test failed as a regression;
      - any seat has an Act-on finding.
    - **Inconclusive, needs Somya:** a seat answered "can't tell", or raised a security, auth, data or migration concern it couldn't settle.
    - **Inconclusive, blocked:** a step couldn't run (see [When there's no Verdict](#when-theres-no-verdict)).
    - **Pass** otherwise.
12. **Post** the `verdict` check run on the head, signed in as the App ([below](#signing-in-as-the-app)).
13. **Write the ledger line** and print the JSON.

**Time limit:** a Verdict that runs past 30 minutes counts as blocked. Like the other numbers here, it's a starting value, revisited from the usage log.

### The calls

Each call is `codex exec -s read-only -c model_reasoning_effort=high --ephemeral -C <worktree> --output-schema <schema> -o <answer file>`, with a prompt that names `pr.md` and the input files. Sol runs at `high` effort. The read-only sandbox has no network, so no seat can reach `gh`.

| Call | Seats | Reads | Answers |
|---|---|---|---|
| **Standards** | Sol; Opus too on Contested work | The diff; the standards files on step 5's list, and the repo's rules, such as its comment rule; Matt's smell baseline. On UI PRs, also `emil-ui-review`, plus `review-animations` when motion changed, read by path. | Findings in four buckets, each with `file:line` and the standard it cites |
| **Spec** | Sol; Opus too on Contested work | The diff; the issue's Finish condition and scenario words; the spec issue; the Live check's `result.json` and screenshots; the Decision trail; the scenario's diff since its first commit | Findings in four buckets, each quoting its spec line; whether the scenario was weakened |
| **Merge Danger** | Sol | The diff; the PR's Merge Danger line; the Feature map's index | The door and blast radius checked against the code; the one fact the change is safe because of; the touched features whose map tests prove it; findings in four buckets |
| **Touched failure** (only when a touched test fails) | Sol | That test's `result.json`; the ticket's words; the diff | Intended, regression, or can't tell |

**Lead judgment** (pstack `interrogate`). Each call buckets its own findings:

- **Act on:** would block a real PR. Correctness, security or maintainability, given the actual goals.
- **Consider:** legitimate, but maybe not worth fixing now.
- **Noted:** valid but not actionable.
- **Dismissed:** wrong, a nitpick, or missing context.

Its filters apply inside each call:

- **Nitpick gravity:** reviewers inflate nits to fill a review.
- **Hypothetical vs actual:** trace the caller before flagging a null.
- **"I would have done it differently"** is dismissed unless it shows a concrete problem.

An empty review is valid. Any Act-on finding is a Fail, decided by the command. No lead merges or reranks findings across calls or seats, because Matt keeps the axes apart so one can't mask the other.

**The Merge Danger proof** comes from running code, never from the author's word: the second pass runs the tests it names. That is the top rung of `blast-radius`'s proof ladder.

### The second seat, on Contested work

- **When:** the PR's issue carries the `contested` label.
  - `friday-architect` adds it when its cross-judge recommends a different design than the one picked, and says so on the ticket.
  - The tickets that create or change that interface carry the label; tickets that only call it don't ([`friday-architect`](friday-architect.md#contested), [#28](https://github.com/somyanath/friday/issues/28)).
  - This is pstack's order: `architect` first, then `interrogate` "if the design is contested".
- **Who:** Opus 5.5 at `high`, running the standards and spec calls with the same instructions and schemas as Sol's:

  ```
  claude -p --model opus --effort high --restricted --tools Read,Grep,Glob \
    --strict-mcp-config --add-dir <evidence folder> \
    --json-schema "$(cat schemas/axis.json)" --output-format json \
    --no-session-persistence "<prompt>"
  ```

  It has no shell, no web and no MCP servers.
- **Combining:** an Act-on finding from either seat is a Fail. The check run marks each Act-on finding "raised by both reviewers" or "raised by one".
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
| **Disputed Fail** | The Builder thinks a finding is false | ✗ The Fail stands | Answers with the proof, then may run `verdict <pr> --rebuttal <file>` once per patch | Yes, if a seat holds |

- **`--rebuttal <file>`:** the file lists each disputed finding with the Builder's proof. Only those findings are judged again, by the seat that raised them, and nothing else is rerun.
  - If every disputed finding is withdrawn and nothing else failed, the result is Pass.
  - Either way, the result goes up as a new `verdict` check run on the same head.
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
  - the Act-on findings, each with `file:line` and the standard or spec line it cites, and on Contested work whether one reviewer raised it or both;
  - Merge Danger's safety fact and its rung on the proof ladder.
- **Never in it:** model names, paths, or anything that names Friday. Projects are public.
- **Not attached:** the Verifier's screenshots. The Builder's are already in the PR body (`friday-pr`), and the Builder can read the evidence folder on the same machine.

### Private, in `~/.friday/verdicts/<project>/`

Beside `~/.friday/gates/`.

- **An evidence folder per Verdict,** `<pr>-<short head>/`:
  - `inputs/`: what the seats read;
  - `live/`: `result.json`, screenshots, traces and videos;
  - `seats/`: each call's raw answer, Consider and Noted findings included, for the Builder to read;
  - `verdict.json`: the command's output.

  The weekly sweep deletes old evidence folders ([#35](https://github.com/somyanath/friday/issues/35)).
- **The Verdict ledger,** `ledger.jsonl`, kept for good. One line per Verdict:
  - PR, head, patch-id and outcome;
  - the head it was carried from;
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
| `findings` | Every finding: call, bucket, `file:line`, what it cites, which seats raised it, an ID for `--rebuttal` |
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
2. **One Sol call**, read-only with no network, at `high`, following `graph.md`. It judges only how the tickets fit together, not each ticket's own lines, which had their own Verdicts:
   - code duplicated or clashing across tickets;
   - two tickets solving one problem two ways;
   - whether the spec as a whole is met, including requirements no ticket covered.
3. **Returns JSON:**
   - `defects`, each with its evidence and the tickets involved. They become bug tickets in the same graph, which `/friday` routes to `friday-debugging`;
   - `cleanup`, listed for Somya to choose from.

It posts no Verdict. Fixes that come out of it don't trigger another whole-graph review.

## Dropped from the upstreams

- **`interrogate`'s lead reviewer,** who merges findings across models and weighs a lone model's finding lower. Friday's rule is mechanical: any Act-on finding is a Fail.
- **`interrogate`'s Grok seat.** The second seat is Opus, and only on Contested work.
- **Matt's side-by-side report for a human.** It becomes the check run's summary.
- **`shipping`'s `PASS+NOTES`.** Consider and Noted findings stay in the evidence folder for the Builder.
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
- **Matt's `code-review` (v1.3.1):** "A bad ref or empty diff should fail here, not inside two parallel sub-agents". "Do **not** merge or rerank findings, because the two axes are deliberately separate".

## Checks to run before relying on this

- A `codex exec -s read-only` call has no network: the docs don't say so.
- GitHub, and the merge hook, read the newest `verdict` run when a head has two, after a rebuttal.
- The `claude -p` line above refuses Bash and the web, and returns JSON that matches the schema.

## Handed on

- **[How do Fleet dispatch and friday-unattended-run start, track and finish jobs?](https://github.com/somyanath/friday/issues/26):** where the Decision trail lives, since the command reads it.
- **[What do friday-to-tickets, friday-architect and friday-research do, step by step?](https://github.com/somyanath/friday/issues/28):**
  - `friday-to-tickets` writes each ticket's scenario words (the user path and the expected result), or "no new user path";
  - `friday-architect` records whether its cross-judge recommended a different design, and which tickets get `contested`.
- **[What do the switch-on playbook and the machine setup script do, step by step?](https://github.com/somyanath/friday/issues/29)** (now in [`machine-setup.md`](machine-setup.md) and [`switch-on.md`](switch-on.md)):
  - register the App with Checks (read and write) and Metadata (read), and install it on every project and on Friday's own repo;
  - the Keychain item for its key;
  - the managed deny rules on the plugin folder and on reading the key;
  - the `contested` label.
- **[Which recurring jobs does Friday run, on which mechanism, and what does the weekly sweep do?](https://github.com/somyanath/friday/issues/35):** deleting old evidence folders in `~/.friday/verdicts/`, keeping the ledger.
