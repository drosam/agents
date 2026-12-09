# Create Ticket Contract

- Intent: own the single source of truth for ticket files and publishing. Draft one or a few tickets from known facts as local files, check for duplicates, review each with the user, then optionally publish to todos or a user-named tracker. `feature-spec-breakdown` and `review-triage` call it in caller mode.
- Inputs: conversation facts, caller packet (Work-ID, numbering, Source/Origin, facts, which sections to run), optional public links/images, bounded code reads, optional `<work-area>/context/trackers.md`.
- Outputs: `~/.agent-work/<repo-key>/work/<work-id>/tickets/NN-<slug>.md` (local header: Type, Status, Blocked by, Source, Origin, Published; body sections by type), `tickets/index.md` `## Follow-ups` rows (or a minimal index with `Breakdown: none`), optional `tickets/assets/`, todos/tracker issues with IDs recorded back, `context/trackers.md` destination entries.
- Modes: standalone runs all sections; caller mode runs only named sections, never asks the publish question unless asked, and never edits caller artifacts.
- Identity: explicit path, session confirmation (caller's pinned Work-ID), or validated reciprocal link; otherwise ask, including New Work-ID. New Work-ID creates only `tickets/`.
- Gates: duplicate check before writing; full ticket accepted individually; publication only for accepted tickets after explicit destination and exact-preview approval. A remembered destination is a proposal, never approval.
- Boundaries: no spec/plan/ADR/review/triage edits, no implementation, no staging work artifacts, no secrets/customer data, no tracker-specific default. Bodies are outcome-focused; implementation detail only when necessary and source-backed. Local headers never published or mapped to Linear/Jira. Third-party output never mentions local paths, local artifacts (spec, plan, ADR, local review, triage) or their identifiers; a local-reference scan gates every tracker create and final-pass update.
- Recovery: stable IDs; partial publish records created IDs and searches the target before retry; forward links resolved in an approved final pass.

## Validation

- Lightweight: `skill-writer` quick validator.
- Desk checks (instruction coverage, not runtime adherence):
  1. Standalone bug with confirmed Work-ID -> next number above breakdown tickets, Follow-ups row, repro asked when missing, review, publish question, exact preview, URL recorded, destination saved.
  2. Triage follow-up (caller mode) -> sections 2-4 only, draft returned to triage, no publish question until triage's end-of-run batch, body cites public PR URL not `triage.md`.
  3. Breakdown caller mode -> breakdown owns numbering, index table, coverage and one-per-turn review; this skill supplies format and publishing; no per-ticket publish question.
  4. Partial publish failure -> `created/pending` report, target search before retry, no duplicate issue.
  5. Duplicate match -> Use existing / Update draft / Create anyway; tracker issue never edited.
  6. No confirmed work -> ask with New Work-ID option; never pick by branch or slug.
  7. Remembered destination -> proposed, still confirmed; no credentials stored.
  8. Ticket body says "flagged in local review, triage #7; see spec story 3" -> publish preview rewrites it to standalone facts plus public PR URL, reports scan rewrites; local ticket file unchanged.

## Limits

Todo persistence depends on the runtime. Tracker field mapping and duplicate search depend on the user-named tool. Runtime behavior verified by desk checks only.
