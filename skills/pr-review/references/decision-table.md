# Decision table

Open by default after building the shortlist, unless the user asked for one by one. It uses the same bucketed table as `review-triage`'s Table mode, with outgoing actions. Evidence, drafting, event, exact-preview and publication rules from `SKILL.md` still apply. The table never publishes.

## 1. Verify the whole shortlist first

- Before asking anything, verify every item with the section 2 evidence rules, in source order. Check trigger, impact, reachability (UI, API or crafted request) and counterevidence, independent of the report's conclusion. P-labels, round votes and reviewer confidence never shorten verification.
- Workers may check items in parallel:
  - **Batch:** group items by file or area, about 5 per worker, with at most about 6 workers running at once.
  - **Input:** pinned PR/head SHA, each item's `review.md` source range and the section 2 rules.
  - **Output per item:** verdict, reachability, impact, decisive `path:line` evidence, unknowns and a draft comment.
  - **Access:** read-only. Workers read code, search and read history. They never write files, run probes, check out branches or touch the PR.
  - **Failure:** if a worker crashes, times out, skips an item, or returns a verdict without `path:line` evidence, the item goes to C2 as `worker failed: <reason>`.
  - **Re-check:** before placing an item in A or B, open its cited `path:line` and confirm it supports the verdict. Otherwise the item goes to C2.
- Read `<work-area>/context/review-preferences.md` when it exists and apply its `pr-review:` rules to recommendations and buckets, citing `pref: <rule>`. Preferences shape value judgments only; they never replace evidence or omit a security, data-loss, money or mandatory-contract risk.
- Keep `covered by #M` links.
- Draft each bucket A and C1 comment with section 3 style.
- Append one dense line per item to `feedback.md`: `- <UTC> #N bucket A|B|C1|C2; rec: Keep|Omit|Investigate; evidence: <path:line>; entry: <UI|API|job path | none>; pref: <rule | none>; you decide: <question | none>`.

### Settle before C

C is for questions only the user can answer. Before placing an item in C, run every read-only settling check that applies: callers and entry points (routes, UI, jobs) for reachability; `git log`/`git blame` and the PR's own discussion for intent; installed library source, official docs or a web search for external behavior; earlier `review.md`/`feedback.md` decisions for this work. Then every C row names `you decide: <question>`: weight or tone, author intent, a real tradeoff, or evidence that needs a probe, a checkout or prod data. If the agent could answer the question itself, keep investigating.

After the first sweep, each C item blocked on missing evidence gets one focused read-only worker with higher reasoning effort that only tries to settle that unknown. If it settles the unknown, re-check its evidence and rebucket the item. Otherwise the item stays C2 with the remaining check. Run only one second pass.

## 2. Buckets

| Bucket | Put an item here when | Recommendation |
| --- | --- | --- |
| **A - Keep, sure** | A verified introduced or worsened defect with real impact, a broken contract or substantial maintenance cost, **and** a traced real entry point: a UI action, API request or job that reaches the defect with the needed state (`entry:`). A static trace of the changed function alone is not enough. The wording needs no further decision. Also a supported challenge or a gap the author must answer, drafted as a question | Keep |
| **B - Omit, sure** | Taste or cleanup nits, feedback already in a thread, disproven claims, unrelated pre-existing problems, gaps and requirements the author need not act on, out-of-touch observations, harmless misuse or very rare harmless cases under fail first (never security), a challenge where the evidence supports the author's current choice | Omit |
| **C1 - Your call, rec ready** | Evidence is settled and the recommendation is clear, but the call is the user's: weight or tone (blocking or not), whether a supported nonblocking point is worth the author's time | Keep / Omit, recommendation first |
| **C2 - Needs your input** | Reachability or a serious claim still unverified after the second pass, a real open tradeoff, or a worker failure | Item's own actions, recommendation first |

When a choice between buckets is unclear, or fail first may apply but harmlessness, documentation or reachability is uncertain after the settling checks, use C so the user checks. Every row has a concrete recommendation; recommend Investigate only with its named check. An omission never resolves a serious risk; it still constrains the event recommendation.

## 3. Present one table, ask once

Persist the table in `feedback.md`, then ask one self-contained question containing it:

```markdown
### PR feedback table - <total> items: A <n> keep, B <n> omit, C1 <n> rec ready, C2 <n> your input

**A - Keep, sure**
- #2 P1 `api/orders.rb:88` - Refund skips tenant check - "Any user can refund another tenant's order through the API, since..."
- ...

**B - Omit, sure**
- #6 P3 `ui/list.tsx:14` - Rename variable - Omit: taste
- ...

**C1 - Your call, rec ready**
- #4 P3 `ui/form.tsx:51` - Missing loading state - rec: Keep (nonblocking) - "The save button stays enabled while..."
  You decide: worth the author's time on this PR?
- ...

**C2 - Needs your input**
- #9 P2 `jobs/sync.rb:30` - Possible double sync - rec: Investigate (needs a two-worker probe)
  Two workers can pick the same row (`jobs/sync.rb:30`); no upstream lock found. You decide: probe it on a checkout, or ask the author?
- ...

Reply: `go all` · `go A B` · `walk C2` / `walk 4 9` · `explain 9` · `9 keep` · `4 omit` · `2 reword: shorter, drop the example`
```

- Each A and C1 Keep row shows the first sentence of its draft. Each B row is one line. Each C row adds at most two short sentences, ending with its `you decide:` question. When C1 or C2 has more than 15 rows, show 10 per page.
- Options, recommendation first: **Apply all recs, walk C2** (`go all`: A, B and C1 as recommended), **Apply A + B, walk C**, **Apply A + B, omit C**, **Walk everything** (Step mode for all items). A custom answer takes the reply commands.
- Log the exact reply as one decision event per named item. Unnamed items stay **pending** and are never published or silently omitted. If part of the reply is ambiguous, log Investigate for only the affected items and ask about that part.
- `explain N` shows item N's full Step card (assessment plus complete draft) with its actions plus **Back to table**. `reopen N` moves an item back to C as pending.
- Keep still means "include this wording", not "publish".

## 4. After decisions

1. Apply Reword requests. Then walk the named items Step-style, with no continuation stops between them.
2. Before the event step, check the head SHA and discussion again. A changed head or new thread can move an item back to C.
3. When the walk finishes, report `#N | Keep/Omit/pending | note` and ask about pending items: **Walk them**, **Omit all** or **Leave pending**. If the user overrode recommendations, also offer one-line `pr-review:` preference rules as a multi-select with **Save none**. Append only approved rules to `<work-area>/context/review-preferences.md`, with date and source `feedback.md` path.
4. Continue with `SKILL.md` section 4. The event recommendation, the exact full preview and the explicit publication authorization are always separate questions.

## Examples

- **Happy path:** 12 items. The table has A 2, B 9, C 1. The user replies `go A B, walk C`. Item #9 gets Investigate, then Omit. Event COMMENT, preview, authorization, then publish.
- **Robust variant:** after the table, the head moves and #2's file changes. #2 goes back to C and is re-verified before the preview.
- **Anti-pattern:** a null dereference in a changed helper goes in A because the function can receive nil, but no route, UI action or job passes nil. **Correct:** trace a real entry point first. With no entry point found, it goes to B (unreachable) or to C2 with the open caller question.
- **Anti-pattern:** a serious-sounding race ("this could double-charge") is put in A with no evidence of concurrent callers. **Correct:** a serious claim with unverified reachability goes in C with its settling check, or is drafted as an explicitly uncertain question only after the user chooses.
