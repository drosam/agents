---
name: grill-with-docs
description: Stress-tests a plan, design, or decision through a detailed interview asked one question at a time, each with repo research, a recommended option, and a challenge to the user's approach; pauses for open discussion when a point needs it, reaches agreement, then resumes. Saves the whole discussion as compaction-safe notes that later feed specs and plans, and records settled domain terms and approved ADRs in the worktree-shared ~/.agent-work/<repo-key>/ work area. Use when the user says "grill me", "grill me with docs", "challenge my approach", "discuss this design", wants assumptions challenged or a grooming session, or wants to document a repo's domain language.
disable-model-invocation: true
---

# Grill With Docs

Settle user-owned design decisions through a thorough interview asked one question at a time, each backed by codebase research, a recommendation, and a challenge to the user's approach; pause to discuss when a point needs it, then resume. Persist the whole discussion so compaction cannot strand it and specs/plans can be built from it. Record settled domain terms during the session and offer ADRs sparingly. Self-contained; do not require other skills to load.

## Work context

Use the repository's work area, shared by all worktrees: `<work-area>` = `~/.agent-work/<repo-key>/`, where `<repo-key>` is the name of the `git rev-parse --path-format=absolute --git-common-dir` directory, or its parent's name when that is `.git`/`.bare`, without a trailing `.git`. `<work-area>/.repo` records that directory: write it on first write; if it names another repository, stop and ask for a distinct key. Layout: `work/<work-id>/notes.md` for the discussion record, `work/<work-id>/spec.md` for requirements, `work/<work-id>/plan.md` for designs, shared `context/` for glossaries and `decisions/` for ADRs. Read selected spec/plan status, acceptance criteria, non-goals, design and testing decisions. Confirm Work-ID and reciprocal Spec/Plan links. An explicit user path, current-session confirmation, or validated reciprocal link establishes identity. Otherwise shortlist titles/statuses/summaries and ask the user interactively, even for one candidate; offer Other / None—standalone discussion. Never choose by names, slugs, branch, or recency. If asking is unavailable, report the blocker. Clarify conflicts and missing links; do not pair or migrate documents automatically. A standalone discussion needs no spec/plan, but it still needs a user-confirmed Work-ID and recovery notes. Pass confirmed paths/constraints to research workers, who return missing-context questions instead of guessing.

## Recovery notes: mandatory preflight

1. Resolve or ask for the Work-ID before the first substantive interview question. This identity question is the only permitted question before recovery notes exist; do not infer the ID.
2. Read `references/notes-format.md`. Inspect `<work-area>/work/<work-id>/notes.md`; create it if absent or merge into it without erasing unrelated history.
3. Before the interview starts, capture all relevant information already present in the active session: objective, scope, constraints, sources, verified findings, user-reported facts, settled decisions, contradictions, open questions, and the ordered topic list. Summarize; never copy secrets, customer data, full transcripts, or large raw outputs.
4. If the notes write is denied or fails, stop before the interview and report the recovery blocker. Do not rely on conversation-only state.
5. Update notes after every turn that changes state (new fact, proposal, user position or challenge, decision, rejection, correction, parked topic) and every material research batch, before sending the next question. Perform a final sync before closing or handing off to spec, plan, or implementation work.
6. After compaction, resume, branch switch, or suspected context loss, re-read the entire notes file before any other action. If it is missing, stale, or identity-conflicted, stop and reconcile it with the user instead of continuing from memory.

## Interview: one question at a time

Grill thoroughly: cover every branch and edge case with detailed questions, asked one by one. Act as the solutions architect for this repository: research, recommend, challenge. When a question needs discussion, pause, discuss to agreement, then resume questions.

1. Read the recovery notes, selected spec/plan, relevant code, `<work-area>/context/CONTEXT.md`, any `<work-area>/context/CONTEXT-MAP.md`, and `<work-area>/decisions/`. Also consult existing project glossaries/ADRs as evidence; do not modify or migrate those outside `<work-area>` without an explicit request. Identify settled decisions, open topics, factual unknowns, and terms already defined. Order open topics so a topic waits while its prerequisite is open; keep that list in the notes.
2. Ask exactly ONE question per turn. Never batch questions, even independent ones, unless the user asks for a batch. One-by-one changes the pace, not the depth: every branch and edge case still gets its question.
3. Build each question from:
   - **Facts**: what code and sources say, with file references. Check load-bearing facts at the source of truth (schema, not only model files) before stating them; label unchecked claims as guesses.
   - **Precedent**: the closest existing repo pattern for this kind of decision; search for it before recommending.
   - **Options**: only real ones, each with its observable consequence.
   - **Recommendation**: pick one and say why it fits this repo. Never leave a decision without a recommendation.
   - **Challenge**: when the user already holds an approach, name its weakest point with a concrete failing or costly scenario. Agree only when it holds.
   - **Question**: the one question that settles this point.
4. Ask through an interactive question when available (one question per call; facts, precedent, options, and recommendation inside the question itself; recommended option marked); otherwise ask in the reply.
5. Switch to discussion when the user pushes back, rejects the options, brings their own idea, asks for your opinion or "what is best?", or the point is too entangled for options. Then talk in plain replies: engage with the user's idea as stated, do not squeeze it into an option list, concede when right, hold with evidence when wrong, give a verdict, not a menu. Continue until you agree or the user parks it, record the outcome, then resume one-by-one questions with the next point.
6. Facts are your job: discover them with bounded exploration. Use a worker when useful and available; otherwise inspect directly. Decisions are the user's; a decision is settled only when the user accepts it. Blocked tools are a blocked prerequisite, not permission to guess or retry endlessly.
7. If a fact you stated proves wrong, say so at once, mark decisions that relied on it void in the notes, and reopen them.
8. After each answer, agreement, or new code finding, sync notes and update the topic list: add topics it opened, drop ones it made moot, reorder by prerequisite. Check the code again when an answer raises a new factual unknown. Write the next question only then, from the updated list; never draft questions ahead. Honor a user timebox.
9. Stop when topics are settled, the user stops, or remaining assumptions are explicitly accepted.

## Domain discipline (during every turn)

- **Challenge against the glossary.** If the user's word conflicts with an existing `CONTEXT.md` definition, say so and ask which meaning applies.
- **Sharpen fuzzy terms.** For vague or overloaded words, propose one canonical term and name the alternatives to avoid.
- **Probe with scenarios.** Invent concrete edge cases that force precise boundaries between concepts.
- **Cross-check code.** When the user states how something works and the code disagrees, surface the contradiction with file references.

## Paper trail

| What resolved | Where it lands | When |
| --- | --- | --- |
| Evidence, per-topic discussion, decisions, conflicts, open questions, and topic list | `<work-area>/work/<work-id>/notes.md` (see [notes-format.md](references/notes-format.md)) | Before the first topic, after every state-changing turn/research batch, and before handoff |
| Bulky research findings (code maps, reader lists, source extracts) | `<work-area>/work/<work-id>/research/<topic>.md`, linked from notes | When a research batch is too large for the notes |
| A project-specific term, settled by the user's answer | `<work-area>/context/CONTEXT.md` (see [context-format.md](references/context-format.md)) | Immediately, inline |
| A decision that is hard to reverse **and** surprising without context **and** a real trade-off | `<work-area>/decisions/NNNN-slug.md` (see [adr-format.md](references/adr-format.md)) | Only after the user accepts the offer |

- Recovery notes are the complete record of the discussion and the input for later specs and plans: every fact, proposal, challenge, decision, rejected alternative, and correction, summarized. They are not a transcript, draft spec, plan, or glossary. Specs and plans remain `Not created` until an explicitly approved handoff creates them.
- Except for mandatory recovery notes, create files lazily; inspect destinations before editing and preserve unrelated content. For multiple contexts, use `<work-area>/context/CONTEXT-MAP.md` and `<work-area>/context/<context>/CONTEXT.md`; ask which context when unclear. Existing maps outside this folder are evidence, not permission to write elsewhere. New artifacts stay inside `<work-area>` unless the user explicitly requests otherwise.
- In each ADR, include the confirmed Work-ID and relative Spec/Plan links, or `Not created` for absent artifacts. Do not invent a relationship. If an accepted decision changes a selected spec/plan, flag the affected sections and request approval to reconcile them; report the mismatch until resolved. No silent implementation handoff with conflicting requirements.
- `CONTEXT.md` is a glossary only: no implementation details, spec prose, or scratch notes. Terms must be specific to this domain, not general programming concepts; working detail belongs in recovery notes.
- Offer ADRs sparingly. Most sessions produce none; that is correct.
- Announce each write in one line (`notes: D7 added, next topic retention`, `glossary: added "Invoice"`, `adr: 0003-...`). Every write goes through normal file permissions; a denied write is reported, not retried silently.

## Closing

Sync recovery notes, then summarize: notes path, settled decisions, glossary entries written, ADRs written or declined, unresolved risks, and next frontier. Recommend the next step (spec, plan, or implement), pass the notes path as required handoff context, and ask for explicit approval. Do not create those artifacts or implement merely because the interview ended.

Example: tenancy model is the first question; tenant-index design waits for tenancy; retention policy gets its own later question. The user rejects the options and proposes a booleans-only marker: drop the question tool, discuss it with the repo precedent (a domain table that rows point at), the scenario the booleans miss, and a verdict; once agreed, record it and ask the next question. When "account" resolves to Customer, write the `Customer` entry with `_Avoid_: account` right then. "Postgres for the write model" earns an ADR offer; "name the helper `parseOrder`" does not.
