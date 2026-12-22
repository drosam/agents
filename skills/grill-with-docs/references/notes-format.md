# Recovery Notes Format

Use `<work-area>/work/<work-id>/notes.md` as the current record of one grill. Keep it useful after the conversation has been compacted away, and complete enough that a spec or plan can be written from it without the conversation.

```md
# <Topic> — grill notes

Work-ID: <confirmed-work-id>
Status: Grilling (working notes, not a spec or plan)
Spec: <actual relative link, or Not created>
Plan: <actual relative link, or Not created>

> Recovery: after compaction, resume, branch switch, or suspected context loss, re-read this file fully before continuing.
> Update after every state-changing turn and material research batch, before sending the next question.

## Objective and boundaries

## Sources and evidence
- [verified | user-reported | assumption] <concise fact and source pointer; link research/<topic>.md for bulk>

## Topics
- Current: <topic> - <researching | asked | discussing | awaiting user>
- Next: <open topics in order; note prerequisites>
- Parked / with others: <topic -> owner>

## Discussion log
- <topic> (<date>): facts checked; my proposal and why; user's position, idea, or challenge (short quote when useful); outcome (Dn | still open | proposal, not accepted | voided)

## Decisions log
- Dn (<date>, user's words when short): <decision>. Why: <reason>. Rejected: <alternative and why>. Consequences: <work or risk accepted>. Supersedes: <Dm or none>

## Conflicts and risks

## Open questions

## Handoff state
- Recommended next action: <spec | plan | implementation | more research>
- Blocking gaps: <items or None>
```

## Update rules

- Populate the initial file from relevant information already in the active session before substantive interviewing. Include prior research and links; do not redo work merely to fill the file.
- Record provenance and confidence. Never turn an assumption into a fact or silently resolve conflicting sources.
- Keep the current truth easy to recover. When an answer supersedes an earlier item, mark or replace the stale item and retain only the rejected alternative needed to explain the decision.
- After every state-changing turn, update `Discussion log`, `Topics`, and, when settled, `Decisions log` and `Open questions`. Update evidence after each material research batch. Keep unaccepted proposals out of `Decisions log`.
- Write each decision so it stands alone in a spec or plan: what, why, rejected alternative, consequences. When a fact a decision relied on proves wrong, mark the decision voided with the corrected fact and reopen the topic.
- Move bulky research (code maps, reader lists, source extracts) to `research/<topic>.md` beside the notes and link it; keep the conclusion in the notes.
- Link only confirmed existing spec/plan paths. Use `Not created` otherwise; notes do not establish a spec/plan relationship.
- Summarize sensitive evidence without copying secrets, customer data, full transcripts, or large command/tool output.
- Before handoff, reconcile contradictions across sections and make `Handoff state` match the final recommendation. Keep the notes file after handoff unless the user explicitly requests deletion.
