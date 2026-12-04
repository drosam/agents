# Table and Autopilot modes

Open for every triage session in **Table** (the default) or **Autopilot** mode. Evidence rules, item kinds, persistence, validation, commit and safety gates from `SKILL.md` still apply. Only the order of work and how decisions are gathered change.

## 1. Investigate the whole queue first

- Before any edit, investigate every pending item with `SKILL.md` sections 2-3, in queue order. Use the same evidence standard as Step mode. Severity labels, round counts and reviewer confidence never shorten verification.
- Workers (below) may investigate in parallel. Probe tests (below) may confirm or disprove claims.
- Read `<work-area>/context/review-preferences.md` when it exists (see `SKILL.md` section 3) and apply its `triage:` rules while bucketing.
- Keep `covered by #M` links. A covered item takes its bucket from #M's outcome.
- Append one dense line per item to `triage.md` before showing anything: `- <UTC> #N bucket A|B|C1|C2; rec: <action> - <smallest fix | residual | check>; evidence: <path:line>; probe: <cmd -> result | none>; pref: <rule | none>; you decide: <question | none>`.

### Workers

- **Batch:** group pending items by file or area, about 5 per worker, with at most about 6 workers running at once. Items sharing code go to the same worker, so it reads that code once.
- **Input:** pinned identity, target SHA, each item's `review.md` source range, the section 2-3 rules and the probe rules below.
- **Output per item:** verdict class, likelihood with its trigger, impact, smallest fix, decisive `path:line` evidence, unknowns, and the path of any drafted probe with its run command.
- **Access:** workers read code, search, read git history and run existing tests that change nothing. They write only probe drafts in the work area. They never edit repository files, run probes, change git state or commit. Use a cheap read-only worker type for reading. A worker that drafts probes needs write access to the work area.
- **Failure:** if a worker crashes, times out, skips an item, or returns a verdict without `path:line` evidence, the item goes to C2 as `worker failed: <reason>`. Never put it in A or B on a guess.
- **Re-check:** before placing an item in A or B, open its cited `path:line` and any probe result and confirm they support the verdict. Otherwise the item goes to C2.

### Probe tests

A probe is a throwaway test that checks whether a claim really happens. It never fixes anything.

1. A worker (or the main agent) drafts the probe at `<review dir>/probes/<N>-<slug>.<ext>`, beside `triage.md`, following the project's test conventions.
2. Only the main agent runs probes, **one at a time**, after recording `git status` so existing work is known.
3. To run a probe, copy it into the project's test directory under a new unique name (`triage_probe_<N>_...`). Never overwrite or edit an existing file. Run only that test, then delete the copy and confirm `git status` no longer shows it. If cleanup fails, stop and report a blocker.
4. Log `#N probe: <cmd> -> <result>`. A probe that fails to run (syntax or setup) gets one repair attempt. If it still fails, the item goes to C2 as `probe inconclusive`.
5. **Reproduces the claim** (the test fails as the claim predicts): keep the draft in `probes/` for the fix step and log its path. **Disproves the claim:** log the command and result, then remove the draft from `probes/`.
6. Never touch production, start servers, install dependencies, run migrations outside the test database, or cause network side effects. A probe that would need any of these is not run; the item goes to C2 with the needed check named.

### Settle before C

C is for questions only the user can answer. Before placing an item in C, run every permitted settling check that applies:

| Unknown | Settle it with |
| --- | --- |
| Reachability, usage | Callers, external consumers, routes, jobs, config, dynamic entry points |
| Why the code is like this | `git log`/`git blame`, linked PR, earlier `review.md`/`triage.md` decisions for this Work-ID (cite the prior decision line) |
| Library, browser, file format or API behavior | Installed library source, official docs, web search for real samples or known issues |
| Does it really happen | A probe; for browser behavior, a system/feature spec that runs inside the project's normal test command |
| Performance | Local `EXPLAIN` or a timing probe against the test/dev database |
| Production state | Cannot run: put the exact read-only query in the row so the user can paste it |

Then every C row names `you decide: <question>`: product intent, a real tradeoff, prod-only data, missing access, or approval of exact spec/plan text. If the agent could answer the question itself, the item is not ready for C: keep investigating.

### C second pass

After the first sweep, each C item whose blocker is missing evidence (not intent or tradeoff) gets one focused worker with higher reasoning effort. The worker only tries to settle that unknown with the checks above, under the same worker rules. If it settles the unknown, re-check its evidence and rebucket the item to A, B or C1. Otherwise the item stays C2 with the exact remaining check. Run only one second pass.

## 2. Buckets

| Bucket | Put an item here when | Recommendation |
| --- | --- | --- |
| **A - Fix, sure** | Confirmed defect or supported improvement. The smallest fix is clear, fits this branch's purpose and needs no further decision. Also: in-repo docs or code comments that only mirror code behavior already decided; cheap security/data/trust-boundary hardening within Autopilot's size limits (Fix here, not Ticket or Skip); a `gap`/`req` item with a permitted read-only check | Fix / Fix here / Adopt (small) / Run check |
| **B - Skip, sure** | Verified not applicable or unreachable, already resolved, AI slop, a verified rare edge with low impact, or harmless misuse under section 3's fail-first rule. Also: a `C-*` challenge where the cited code, requirement or decision clearly supports the current choice and the alternative fixes no confirmed harm; an out-of-scope `obs` too big for this branch (Ticket); a metric-only item with no concrete behavior or maintenance cost. Never security/privacy, data loss, financial integrity or a mandatory contract | Skip / Keep current / Keep spec / Keep scope / Accept gap / Ticket |
| **C1 - Your call, rec ready** | Evidence is settled and the agent has a clear recommendation, but the decision is the user's: product intent, a tradeoff where evidence leans one way, review-induced churn, Fix here versus Ticket, a spec/plan edit whose exact text fits under the row | Item's own actions, recommendation first |
| **C2 - Needs your input** | Evidence still missing after the second pass, a real open tradeoff, a serious unverified claim, a fix that needs broader work, worker failure, an inconclusive probe, or a spec/plan edit too long to show in the row | Item's own actions, recommendation first |

A confirmed serious defect goes in A even when its frequency is unknown. A serious claim that is still unverified goes in C2. When a choice between buckets is unclear, or fail first may apply but harmlessness, documentation or reachability is uncertain after the settling checks, use C so the user checks. Every row has a concrete recommendation and its residual or check; never recommend Discuss in the table.

## 3. Present one table, ask once

Persist the full table in `triage.md`, then ask one self-contained question containing it:

```markdown
### Triage table - <total> items: A <n> fix, B <n> skip, C1 <n> rec ready, C2 <n> your input
<per-kind count, e.g. 2 P1, 21 P2, 7 P3, 3 obs, 3 gap, 2 C-approach>[ + <n> fail-first skips]

**A - Fix, sure**
- #3 P2 `app/x.rb:42` - Nil total on empty cart - Fix: default to 0 - `app/x.rb:42`, `spec/x_spec.rb:10`
- ...

**B - Skip, sure**
- #5 P3 `app/y.rb:8` - Extra guard request - Skip: caller validates at `app/z.rb:20` (AI slop)
- #11 C-approach - Use job instead of polling - Keep current: polling runs every 30s for at most 5 users (`app/poll.rb:12`)
- ...

**C1 - Your call, rec ready**
- #9 P2 `app/order.rb:30` - Keep legacy status name - rec: Keep spec
  The spec names it `archived` (`spec.md:L40`). You decide: does product still want that name?
- ...

**C2 - Needs your input** (page 1 of 2)
- #14 P1 `app/sync.rb:30` - Possible double sync - rec: Defer until prod check
  No lock is visible upstream; a probe cannot model two hosts. You decide: run `SELECT ...` in prod?
- ...

Reply: `go all` · `go A B` · `walk C2` / `walk 4 9` · `explain 12` · `12 skip` · `7 fix but keep name` · `defer 3`
```

- A and B rows are one line each. Each C row adds at most two short sentences of context and verdict, ending with its `you decide:` question. Never copy original feedback into the table. `explain N` shows it.
- When C1 or C2 has more than 15 rows, show 10 per page. A and B are always shown in full.
- Options, recommendation first: **Apply all recs, walk C2** (`go all`: A, B and C1 as recommended), **Apply A + B, walk C**, **Apply A + B, defer C**, **Walk everything** (switch to Step). A custom answer takes the reply commands.
- Log the exact reply. Turn it into one decision event per named item, for example `#3 decision: Fix; input: "go A B"`. Items the reply does not name stay **pending** and are never fixed. If part of the reply is ambiguous, log Discuss for only the affected items and ask about that part.
- `explain N` shows the full Step card for item N (section 4 A format) with N's actions plus **Back to table**. Choosing **Back to table** decides nothing.
- `reopen N` moves an auto-skipped or decided item back to C as pending.

## 4. Execute approved work

1. Process approved items in queue order. Items sharing one root cause and one smallest fix form a single group with a single commit.
2. Before each group, re-check the current code, because earlier fixes may have changed it. If an item no longer applies, or its fix grows past the agreed smallest change, stop that item, return it to C as pending and give the reason.
3. Validate each group with the section 5 **Fix** rules: the regression test fails before the fix and passes after it, plus focused checks. When an item has a saved probe, start the regression test from it, renamed and placed per project conventions. If validation fails, undo only this group's uncommitted changes and keep unrelated work. Log the group as blocked and move on to the next group.
4. Commit each validated group through the `commit` skill. Log the hash once with every item number it covers: `#3 #7 fixed: <root cause>; <cmd -> result>; <hash>`.
5. Log skips and defers per item. For Ticket items, draft the ticket file per `SKILL.md` **Ticket** (no review or publish question yet). Run approved checks. If a check exposes a defect, the item returns to C with a new assessment.
6. Do not stop for continuation between items. Choosing the mode already waived those stops for this session. Logging and serial execution stay mandatory.
7. Then walk the named items Step-style: re-investigate against the updated code, use the section 4 card and section 5 decisions, with no continuation stops.
8. End with a compact report, `#N | outcome | commit | note`, with one line per item handled this run; Ticket rows note the ticket path. When tickets were drafted, review them one per turn (create-ticket section 5), then ask the single publish question from `SKILL.md` **Ticket**. Then ask about any items still pending: **Walk them**, **Defer all** or **Leave pending** (Active triage stays pinned). When the run committed fixes, add **Review fix commits** (a `code-review` of `<first-fix>^..<last-fix>` before any push or reply); with nothing pending, offer it alone. Otherwise ask nothing when none remain. If the user overrode recommendations this run, offer preference rules with the final question (see `SKILL.md` section 3).

## 5. Autopilot

Autopilot runs sections 1-2, then acts without asking on rows that pass the **Moderate bar** below. Everything else is parked as pending, never fixed.

| Row | Autopilot action |
| --- | --- |
| A, confirmed serious: P0/P1, security/privacy, data loss, financial integrity, broken mandatory requirement/contract | Auto-fix when the fix stays within the size limits below; otherwise park |
| A, confirmed defect with a `common` or `uncommon` trigger, and the smallest fix stays within the size limits | Auto-fix |
| A, `gap`/`req` with a permitted read-only check | Run it. Pass: close. Defect: bucket the result again under these rules |
| B, except Ticket rows | Auto-skip, logging the evidence and the accepted residual behavior |
| Anything else: P3 polish, `very rare`/`unknown` trigger, C rows, Ticket, docs/spec/plan edits, Adopt/Cut scope, review-induced churn, oversized fixes | Park |

- **Size limits:** about 20 changed lines excluding tests, at most 2 non-test files, no new state, flag, fallback or guard layer, no public API/schema/migration/config change, and within the branch's purpose.
- When unsure, park. Never fix "to be safe".
- Cap: at most 8 auto-fixed items per run. Once the cap is reached, park the remaining eligible rows in A for approval.
- Autopilot never pushes, replies on the code host, edits a spec/plan, creates a tracker issue, installs dependencies or starts servers.
- Log auto decisions as `#N decision: Fix (autopilot, Moderate: <criterion>); input: "<exact message requesting autopilot>"` or `Skip (autopilot, ...)`.
- Execute with section 4 steps 1-6. Then report everything auto-fixed (with commits), auto-skipped (with reasons) and checked, plus the parked items as a Table-mode table and question (section 3). Auto-skipped rows stay listed so the user can `reopen N`.

## 6. Mode lifetime

- The mode lasts for the current triage session. `step`, `table` or `autopilot` switches mode for the remaining pending items; log the switch as a session-control event.
- A fresh session starts in Table unless its request names another mode. Earlier auto decisions remain logged decisions.
- Completion, persistence-failure, Discuss and handover rules from `SKILL.md` are unchanged.

## Examples

- **Happy path:** 38 items. The table has A 14, B 16, C1 5, C2 3. The user replies `go all`. 14 fixes are grouped into 9 root-cause commits, 16 skips are logged, the 5 C1 recommendations are applied, then the 3 C2 items are walked Step-style. Report, then nothing pending.
- **Settle first:** a P2 says an upload may fail for encrypted `.docx` files. Before parking it, the agent searches for a public encrypted sample, runs a probe and sees the parser refuse it. The item goes to A with the probe as its regression test, not to C as `unverified`.
- **Robust variant:** item #7 is in A, but by execution time an earlier commit has removed its code path. Return it to C with the reason; do not invent a new fix. Group #11 fails its regression test. Undo only that group, log it blocked, continue, and list it in the report.
- **Anti-pattern:** Autopilot adds a retry fallback for a `very rare` race with unknown impact, because the change is "only 10 lines". **Correct:** a `very rare` or `unknown` trigger always parks, whatever the fix size. Only verified rare and low-impact rows auto-skip; serious unverified rows park in C with their settling check.
