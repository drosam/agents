# Ticket File Template

Paths are relative to `<work-area>/work/<work-id>/`. Write straight to the point: every needed fact, no filler, no restating the spec, review or thread.

## `tickets/NN-<slug>.md`

```markdown
# NN: <Title>

Type: bug | feature | chore | spike
Status: draft | accepted | rejected | deferred | merged into NN
Blocked by: None | [NN](./NN-slug.md)
Source: [spec](../spec.md) <story/heading>; [plan](../plan.md) <section> | None
Origin: breakdown | follow-up: <local locator, e.g. reviews/<branch-key>/<review-id>/triage.md #7> | user request
Published: — | todo <ID> | <tracker key/URL>

## Context

Why this ticket exists and what it builds on. For a follow-up, say where it was found in public terms (PR or comment URL, release, incident), never a local path, local/agent review, triage item, or finding number; with no public source, describe the problem alone. Findings go here, labeled observed or suspected. A code location only as a quick-look hint: "From a quick look: `path` - `symbol` (read at <SHA>). A hint, not a decision." Links: [Figma <frame>](<url with node-id>), ![<what it shows>](./assets/NN-<name>.png), docs/threads.

## Description

Short prose describing the end-to-end outcome in glossary terms, plus scope limits ("not X; see [NN](./NN-slug.md)"). Use a list only when distinct requirements or constraints are clearer when scanned separately. The result, not the recipe: no implementation and no code locations. Only SKILL.md section 4 exceptions, written as constraints.

## Steps to reproduce

Bug only:
1. <step>
2. <step>
Expected: <behavior>. Actual: <behavior>.

## Questions

Spike only: the questions this spike must answer and its time box.

## Acceptance criteria

- [ ] <observable, testable outcome>
- [ ] <edge or error outcome>

## Notes for the developer

Only when the user explicitly asks to keep a suggested approach. Non-binding: the developer decides.
```

## Sections by type

| Type | Required sections | Acceptance criteria describe |
| --- | --- | --- |
| bug | Context, Description, Steps to reproduce, Acceptance criteria | the fixed behavior, including the case that used to fail |
| feature | Context, Description, Acceptance criteria | observable user or caller outcomes |
| chore | Context (why now, cost of not doing it), Description, Acceptance criteria | the end state that proves it is done |
| spike | Context, Questions, Acceptance criteria | the answers and decision record expected; follow with a build ticket |

Omit sections the type does not require, and `Notes for the developer` unless the user asked for it. Acceptance criteria never name tests, specs or files. Keep header lines short. The body never carries spec, plan, ADR, review or triage citations; record those only in `Source`/`Origin` and the index. Link every body reference to another ticket with its relative ticket-file link; publishing replaces it with the tracker URL.

## `tickets/index.md` Follow-ups section

When `index.md` exists, add or extend this section and leave every other section untouched:

```markdown
## Follow-ups

| # | Title | Type | Origin | Status | Published |
| --- | --- | --- | --- | --- | --- |
| 07 | [Retry export after timeout](./07-retry-export-timeout.md) | bug | triage.md #7 (pr-412) | accepted | INV-58 |
```

When no `index.md` exists, create a minimal one:

```markdown
# <Work title> — Tickets

**Work-ID:** <work-id>
**Spec:** [spec](../spec.md) | Not created
**Plan:** [plan](../plan.md) | Not created
**Breakdown:** none

## Follow-ups

| # | Title | Type | Origin | Status | Published |
| --- | --- | --- | --- | --- | --- |
```

Link Spec/Plan only when that file exists in the work directory; otherwise write `Not created`.
