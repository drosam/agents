# Publishing Tickets

Read before creating todos or tracker issues. Only `accepted` tickets publish. Create blockers first so dependents reference real IDs.

## Before any create

1. Re-read `tickets/index.md` and each ticket file in the publish set.
2. Skip tickets whose `Published` line already has the target ID. List existing items in the target to catch duplicates from earlier runs (match title, Work-ID, ticket number).
3. Inventory every relative link or plain ticket-number reference in a body section. Each target must already have a tracker URL or be in this publish set; otherwise ask whether to publish the target or stop with the unresolved reference.
4. Sanitize each tracker title and body per [Local-reference scan](#local-reference-scan). Fix the publish text, not the local ticket file.
5. Show the exact preview of the sanitized text: destination, fields, title and full body for the first ticket (all tickets when there are three or fewer), creation order, any final link-resolution pass, and the scan result. Get explicit approval.

## Local-reference scan

Tracker issues are read by people without the work area. Before the preview, and again before every final-pass body update, remove every reference to local material from the title and body:

| Remove | Examples |
| --- | --- |
| Work-area or local file paths and filenames | `~/.agent-work/...`, `work/<id>/...`, `reviews/...`, `tickets/07-*.md`, `./assets/x.png`, `triage.md`, `spec.md` |
| Local artifacts by name | spec, plan, ADR, glossary, breakdown, local or agent review, triage, review run, ticket file |
| Local identifiers | finding/item numbers (`triage #7`, `finding F3`), review IDs, branch keys, story/section numbers (`spec story 3`, `plan section 2`), Work-IDs, local ticket numbers without a tracker URL |
| Provenance phrasing | "per the plan", "as decided in the ADR", "flagged by the local review", "from the breakdown" |

- Rewrite so the fact stands on its own: state the requirement, decision or finding directly. Public provenance stays: PR/MR and comment URLs, releases, incidents, public docs, Figma.
- If removing a reference loses a fact the issue needs, restate the fact; if that changes meaning, ask before publishing.
- Ticket references follow the link-resolution rule below; never leave a bare local number.
- Report in the preview: `Local-reference scan: clean` or the rewrites made. Never create while any match remains.

## Todos

Use the todo tool actually exposed; do not assume tags, body fields, or persistence.

Text-only todo API: when the API is `list`, `add(text)`, `toggle(id)`, `clear`, encode everything in `text`:

```text
spec:<work-id> #NN <title>
Ticket: <work-area>/work/<work-id>/tickets/NN-<slug>.md
Blocked by: <returned todo ID> #NN | None
```

Keep details in the ticket file; the todo points to it. Todos are local, so the ticket path is allowed here and the local-reference scan does not apply. Never clear, toggle, or replace existing todos. Record each returned ID in the ticket's `Published` line and `index.md`.

## Tracker

Destination: when `<work-area>/context/trackers.md` exists, propose its matching entry as the default and still ask for confirmation. Ask for anything not already given:

- App and destination (team/project/repo/board), parent issue or epic.
- Fields: destination state, labels, priority, assignee (default: none), estimate. These come from explicit publishing choices, never from the ticket's local `Status` or `Type` header. Map `Type` to an issue type or label only when the user approves that mapping.
- Images: upload local `./assets/` images as attachments if supported; otherwise omit them, list what could not be uploaded, and ask. Keep only public or tracker-accessible external links (for example Figma, PR comment URLs).

Use the tool the user names (MCP, CLI such as `gh`, or API) and inspect its actual parameters first. If no permitted tool exists, stop and hand over the ticket text for manual creation.

Issue body: only the ticket's body sections (Context, Description, Steps to reproduce, Questions, Acceptance criteria, and Notes for the developer when present). Never publish or map the local `Type`, `Status`, `Blocked by`, `Source`, `Origin`, or `Published` headers to Linear/Jira. Do not add spec, plan, ADR, review, or triage citations. Never publish, link, or mention local spec, plan, ADR, glossary, review, triage, ticket-file, asset, or work-area paths or filenames; the local-reference scan enforces this.

Resolve every body link or plain reference to another ticket as a Markdown hyperlink to that ticket's destination issue URL. If a target URL exists, replace the reference before creation. For forward references within the same publish batch, create the issues first, record all URLs, then update the affected bodies in the approved final pass. Completion requires no local ticket links, plain unresolved ticket references, or inaccessible placeholders in published bodies.

## After create

1. Record each returned ID/URL immediately in the ticket's `Published` line and its `index.md` row.
2. Return the IDs/URLs to the caller so it can log them (for example a `triage.md` event). Never edit the caller's artifacts yourself.
3. Save the approved destination to `<work-area>/context/trackers.md`: one entry per destination with app, destination, parent, default fields, and last-used date. Update an existing entry instead of adding a duplicate. Never store tokens, credentials, or customer data there.

```markdown
# Tracker destinations

| App | Destination | Parent | Default fields | Last used |
| --- | --- | --- | --- | --- |
| Linear | team INV, project "Collections filter" | — | state Backlog, no assignee | 2026-12-04 |
```

## Partial failure

Record each created ID immediately. On failure, report `created: <IDs>; pending: <ticket numbers>`. Before retrying, list/search the target to catch items created despite a lost response; retry only missing ones. Do not delete, close, or edit created items unless asked, except for the explicitly approved final link-resolution pass.
