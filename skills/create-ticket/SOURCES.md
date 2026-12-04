# Create Ticket Sources

## 2026-12-04 - extracted from feature-spec-breakdown

User-directed: triage sessions produced follow-up tickets, but ticket format and publishing lived only in `feature-spec-breakdown` (hidden via `disable-model-invocation`, so `review-triage` could not load it). Extract ticket writing, review and publishing into a model-invocable `create-ticket`; breakdown and triage call it in caller mode. Local file first, then ask whether to publish.

Class: workflow-process. Shape: inline workflow + routed references (template, publishing, examples). Router/subagent shapes rejected: one linear flow with two entry modes.

| Source | Trust tier | Confidence | Contribution | Usage constraints |
| --- | --- | --- | --- | --- |
| Local `feature-spec-breakdown` (pre-extraction `SKILL.md` section 3, `references/ticket-template.md`, `references/publishing.md`) | canonical local | high | Ticket shape, implementation-detail rule, links/images, code pointers, publishing, partial failure, link resolution | Breakdown keeps slicing, index/coverage, consistency check |
| Local `review-triage` Ticket action and Table mode | canonical local | high | Follow-up origin, deferral-must-cite-ticket rule, batch timing | Triage keeps decision gates and its log |
| Local `code-review` prior-decision ledger | canonical local | high | Untracked-deferral check now accepts local ticket paths | - |
| `writing-for-humans` | canonical local | high | Voice for ticket prose | Structure here wins |
| `docs/work-artifacts.md` | canonical local | high | Work area, identity, no-commit rules | Local policy wins |
| User conversation (2026-12-04) | canonical requirements | high | Same `tickets/` dir with Follow-ups section, name `create-ticket`, triage batch at end, duplicate check, ticket types, back-link URLs, remembered destination, code-review/qa-review awareness, desk checks | - |

## Decisions

| Decision | Status | Evidence |
| --- | --- | --- |
| Separate skill rather than single-ticket mode inside breakdown | adopted | Breakdown's spec/plan gates and coverage are heavy for one follow-up; trigger clarity |
| Caller mode: caller owns sequencing and publish timing | adopted | Prevents per-ticket publish questions inside breakdown review |
| Follow-ups share `tickets/` and numbering; `## Follow-ups` index section excluded from breakdown coverage | adopted | User |
| Types bug/feature/chore/spike with type-specific sections | adopted | User |
| Duplicate check local + tracker before writing | adopted | User |
| Remembered destination in `context/trackers.md`, proposal only | adopted | User; approval gate preserved |
| Tickets live in the repository | rejected | Work-artifact rules keep artifacts outside the repo |
| Model-invocation disabled | rejected | `review-triage` must be able to load it |

## Coverage

| Dimension | Status |
| --- | --- |
| Preconditions (identity, numbering, index) | complete |
| Ordered flow (home -> facts -> dedupe -> write -> review -> publish -> report) | complete |
| Safety (no commits, customer data, explicit publish, local paths) | complete |
| Failure/recovery (duplicates, partial publish, missing facts) | complete |
| Runtime adherence | partial: desk checks only |

Stop rationale: all content derives from existing local contracts plus explicit user decisions; external research would not change them.
