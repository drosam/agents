# Create Ticket Examples

## Happy path: standalone bug

User: "Create a ticket: CSV export times out for inventories over 10k rows." Session already confirmed Work-ID `inventory-export`.

1. Home: `work/inventory-export/tickets/`. Existing files 01-05 from a breakdown, so this is `06`.
2. Facts: type bug. Repro and expected/actual come from the user; ask for the observed timeout because it was not given. User: "about 30s, then a 504".
3. Duplicates: no local match; no tracker destination known yet, so state "tracker not searched".
4. Write `06-export-timeout-large-inventory.md`, `Type: bug`, `Origin: user request`, `Source: None`; add a `## Follow-ups` row in `index.md`.
5. Show full ticket -> user edits one criterion -> apply -> `accepted`.
6. Ask publish. User: "Linear, team INV, Backlog". Show exact preview, approve, create `INV-58`. Record it in the ticket and index, save the destination to `context/trackers.md`.
7. Report path, `accepted`, `INV-58`.

## Caller mode: triage follow-up

`review-triage` Table run, item #7 (`obs`, out of scope) decided **Ticket**. Triage passes: Work-ID `inventory-export`, `Origin: follow-up: reviews/feature--export/20261204T101500Z-pr-412-a1b2c3d/triage.md #7`, a findings-only packet (problem, trigger, expected versus actual, evidence), public PR comment URL. Triage says: write only, review and publish at end of run. If the packet still carries the review's `Fix:` line, drop it.

- Run sections 2-4 only. Duplicate check finds none; write `07-retry-export-after-timeout.md` as `draft`; return the path. Triage logs `#7 ticket: tickets/07-retry-export-after-timeout.md`.
- At end of run triage asks one question covering #7 and #12: review each, then publish. Accepted tickets publish through `references/publishing.md`; triage logs the returned URLs and may cite them in code-host replies.
- Context says "Found in review of PR #412 (<comment URL>)", never the local triage path.

## Robust: duplicate found

User asks for a ticket "admin can bypass archive lock". Local search finds `03-archive-lock.md` (accepted, `INV-44`) covering the same behavior under different wording. Show it; user picks **Use existing**. Create nothing; return `INV-44`. If 03 were still `draft`, **Update existing draft** would edit 03 and return it to review.

## Robust: customer data

User pastes a screenshot showing customer emails. Ask to crop/redact or describe it in text before saving to `tickets/assets/`.

## Anti-pattern -> correction

Bad follow-up ticket:

```markdown
## Context
From triage.md #7 in ~/.agent-work/shop/work/inventory-export/reviews/...: "Reviewer says the export job
should probably retry, see ExportJob#perform line 88, maybe add exponential backoff with 3 attempts."

## Acceptance criteria
- [ ] Add retry to ExportJob
```

Problems: local path and triage citation in the body, copied review prose, line number, invented solution, criterion is a coding task.

Correct:

```markdown
## Context
Found in review of PR #412 (<comment URL>). A timeout during CSV export drops the export silently.

## Description
When an export fails on a transient timeout, it should be retried before the user is told it failed. Not in scope: export speed itself; see [06](./06-export-timeout-large-inventory.md).

## Acceptance criteria
- [ ] A transient timeout during export does not end the export as failed on the first occurrence
- [ ] After retries are exhausted, the user sees a failed export with a reason
```

## Anti-pattern -> correction: prescribed fix from the conversation

The session found a race and agreed on a fix before the user asked for a ticket. Bad:

```markdown
## Description
A booking's items always end with the booking's dates. Implementation constraint, because the bug is about
concurrency: updates should take the per-booking lock in `app/services/reserve.rb` - `Reserve#call`, and dates
should come from the saved booking. Add a data migration to repair broken bookings.

## Acceptance criteria
- [ ] Item dates are read from the saved booking row, not the in-memory booking.
- [ ] A regression spec starts two concurrent updates.
```

Problems: the agreed fix (lock, data source, migration) became a requirement; "implementation constraint" is a self-granted exception; one criterion fixes where data is read, another prescribes a test.

Correct:

```markdown
## Context
Observed in production: two updates to one booking committed 40 ms apart and out of order; the booking kept its
dates, its items lost them. Suspected, not reproduced: updates take no per-booking lock while reservations do.
From a quick look: `app/services/reserve.rb` - `Reserve#call` (read at abc1234). A hint, not a decision.

## Description
A booking's items always end with the booking's saved dates, however many updates or reservations overlap.
Bookings already broken by this are repaired as part of this ticket.

## Acceptance criteria
- [ ] Two overlapping updates that each set one date leave every item with the booking's final dates.
- [ ] An item reserved while an update sets the dates gets the final dates.
- [ ] Single, non-overlapping updates behave as before.
- [ ] After release, no booking broken earlier still has items without dates.
```

A data-model criterion like "separate address records" becomes the behavior it protects: "Editing the copy's addresses leaves the original's addresses unchanged."

## Exception: the code is the subject

Chore "Remove the `bulk_export` flag": naming the flag, where it is listed and that it is deleted from the flag service is the done state, so it stays. Do not add how to restructure the code it guarded.
