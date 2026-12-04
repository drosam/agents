# Breakdown Index Template

Path is relative to `<work-area>/work/<work-id>/`. Ticket files use the `create-ticket` template; this file covers only the breakdown index.

## `tickets/index.md`

```markdown
# <Feature> — Tickets

**Work-ID:** <work-id>
**Spec:** [spec](../spec.md)
**Plan:** [plan](../plan.md) | Not created
**Breakdown:** none | proposed | agreed | reviewed

| # | Title | Summary | Blocked by | Status | Published |
| --- | --- | --- | --- | --- | --- |
| 01 | [Filter by one collection](./01-filter-one-collection.md) | Pick one collection; list shows only its items | — | accepted | — |
| 02 | [Combine collections](./02-combine-collections.md) | Several collections narrow the list together | 01 | draft | — |

## Coverage

| Source item | Ticket(s) | Note |
| --- | --- | --- |
| Spec: "Filter by collection" | 01 | |
| Plan: Query scope | 01, 02 | |
| Spec: "Saved filters" | — | deferred: not in plan |

## Open questions

- <question> — affects <ticket numbers>

## Follow-ups

Owned by `create-ticket`; keep rows unchanged.
```

`Breakdown: none` means the index holds only follow-ups. Starting a breakdown there adds the breakdown table, Coverage, and Open questions above `## Follow-ups` and changes the marker to `proposed`. Follow-up tickets never count toward coverage, the consistency check, or the blocker graph unless the user explicitly moves one into the breakdown.
