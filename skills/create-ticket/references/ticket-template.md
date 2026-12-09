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

Why this ticket exists and what it builds on. For a follow-up, say where it was found in public terms (PR or comment URL, release, incident), never a local path, local/agent review, triage item, or finding number; with no public source, describe the problem alone. Links: [Figma <frame>](<url with node-id>), ![<what it shows>](./assets/NN-<name>.png), docs/threads.

## Description

Short prose describing the end-to-end outcome in glossary terms, plus scope limits ("not X; see [NN](./NN-slug.md)"). Use a list only when distinct requirements or constraints are clearer when scanned separately. No implementation details unless SKILL.md section 4 makes them necessary; then state why. If a code pointer is necessary, use `path` - `symbol` (read at <commit SHA>).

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
```

## Sections by type

| Type | Required sections | Acceptance criteria describe |
| --- | --- | --- |
| bug | Context, Description, Steps to reproduce, Acceptance criteria | the fixed behavior plus a regression check |
| feature | Context, Description, Acceptance criteria | observable user or caller outcomes |
| chore | Context (why now, cost of not doing it), Description, Acceptance criteria | the end state that proves it is done |
| spike | Context, Questions, Acceptance criteria | the answers and decision record expected; follow with a build ticket |

Omit sections the type does not require. Keep header lines short. The body never carries spec, plan, ADR, review or triage citations; record those only in `Source`/`Origin` and the index. Link every body reference to another ticket with its relative ticket-file link; publishing replaces it with the tracker URL.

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
