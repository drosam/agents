# Grill With Docs Sources

## Worktree-shared work area

User-directed storage change: artifacts move from the repository's `.agent-work/` to `~/.agent-work/<repo-key>/`, shared by every worktree of the repository, because removing a worktree deleted its ignored artifacts and work was split across worktrees. `<repo-key>` comes from `git rev-parse --path-format=absolute --git-common-dir` (local, no remote required; bare `~/Developer/acme-shop` -> `acme-shop`); `<work-area>/.repo` guards key collisions. Rejected by the user: per-worktree symlinks, git-config keys and a prompt-injecting Pi extension. Canonical rule: `docs/work-artifacts.md`. Earlier `.agent-work/` paths below are historical.

## 2026-10-14 persistence iteration

- Example intake: **positive fix**, human-verified. In a user-selected prior Pi session, the successful proposal used `.agent-work/work/<work-id>/notes.md` to preserve already-collected source links, research facts, conflicts, decisions, open questions, and the next round. The user explicitly selected this approach and requested it become mandatory skill behavior.
- Behavior delta: replaced the conversation-only rule and narrowed lazy creation. Recovery notes now exist before substantive questions, update after every answer/research round, are reread fully after compaction or continuity loss, and receive a final handoff sync. Spec and plan creation remain separately approved.
- Shape decision: retained the inline workflow; added one directly routed format reference because the mandatory ledger needs a stable schema. No script or worker is warranted.
- Working replay: an interview with substantial pre-existing research now writes that context before round one and updates before round two — improved. A denied notes write now blocks rather than risking loss — improved.
- Holdout replay: a standalone architecture grill still creates notes under a user-confirmed Work-ID while leaving Spec/Plan as `Not created` — intended. An existing notes file is merged, not overwritten — intended. Ordinary non-grill requests remain outside the manual trigger — unchanged.
- Residual risk: skill guidance cannot detect a runtime event hidden from the model; recovery rereads depend on visible compaction/resume cues or suspected context loss.

## Later local work-area contract

User-directed storage change: new glossary/maps go under `.agent-work/context/`, approved ADRs under `.agent-work/decisions/`. Existing project docs are evidence, not automatic write destinations. Require confirmed work identity and ADR spec/plan links; ask about stale/conflicting requirements before handoff. This supersedes historical root-glossary/existing-ADR-directory preferences below. Preserve sparse ADR offers, inline glossary updates and no implementation without handoff.

Retrieved: 2026-09-24. Class: workflow-process; shape: self-contained inline rounds + format references. Manual invocation (`disable-model-invocation: true`) matches upstream and local `grill-me`.

| Source | Trust tier | Confidence | Usage constraints |
| --- | --- | --- | --- |
| https://github.com/mattpocock/skills/blob/c55ee46073ed923f86ce59a5eb3b6d895095d1b7/skills/engineering/grill-with-docs/SKILL.md | canonical upstream | high | One-line delegation to `grilling` + `domain-modeling`; MIT (Matt Pocock 2026) |
| https://github.com/mattpocock/skills/blob/c55ee46073ed923f86ce59a5eb3b6d895095d1b7/skills/productivity/grilling/SKILL.md | canonical upstream | high | Design tree, frontier rounds, recommended answers, facts via lookup |
| https://github.com/mattpocock/skills/blob/c55ee46073ed923f86ce59a5eb3b6d895095d1b7/skills/engineering/domain-modeling/SKILL.md (+ `CONTEXT-FORMAT.md`, `ADR-FORMAT.md`) | canonical upstream | high | Glossary challenge, scenario probing, code cross-check, inline `CONTEXT.md` writes, three-gate ADR rule; formats re-expressed locally, not vendored |
| https://github.com/mattpocock/skills/blob/c55ee46073ed923f86ce59a5eb3b6d895095d1b7/docs/engineering/grill-with-docs.md | canonical upstream docs | high | Known failures: dependency skills not loading, silent no-write inside orchestration wrappers, decisions lost to conversation; naming discontent |
| Former local `grill-me/SKILL.md`, `SPEC.md` (absorbed into this skill) | canonical local | high | Interview steps, one-at-a-time pace, blocked-tool rule, explicit handoff |
| GitHub repository search `grill-with-docs` | secondary discovery | medium | Several derivatives credit mattpocock/skills (MIT); confirms lineage, not quality |

Pin: mattpocock/skills main `c55ee46073ed923f86ce59a5eb3b6d895095d1b7` (2026-09-18T10:12:29Z). skills.sh search UI returned no parsable results; websearch tool failed (`fetch failed`).

## Adopted / changed

- Adopted: frontier rounds with recommendations; facts vs decisions split; inline glossary writes; sparse three-gate ADRs; glossary-only `CONTEXT.md`; multi-context via `CONTEXT-MAP.md`; lazy file creation; closing note that most decisions live only in the conversation.
- Changed: self-contained instead of two-skill delegation (upstream's most reported failure). Reused local `grill-me` interview steps and question-tool preference instead of upstream's emoji round format. Added: one-line write announcements, honor existing ADR conventions, denied writes reported not retried, explicit handoff approval.
- Rejected: sub-agent dispatch as mandatory; upstream chain (`to-spec → to-tickets`) as required next step - local equivalents (`to-prd`, `create-plan`) are suggested generically.

## Local consolidation

- Kept `grill-with-docs` as the sole interview skill; removed `grill-me` and its live symlinks by user decision.
- Preserved independent question rounds, prerequisite ordering, codebase fact discovery, optional workers with direct-inspection fallback, pace/timebox preferences, stop conditions, and explicit implementation handoff.
- Broadened the description to cover plain "grill me" requests; retained manual invocation, inline glossary writes, and explicit ADR acceptance.
- Earlier validation below predates this consolidation; it is not a new runtime-validation result.

## Desk cases

Term conflict challenged before proceeding; "account" resolved to Customer written immediately with `_Avoid_`; Postgres write-model decision earns ADR offer, helper naming does not; no `CONTEXT.md` yet → created on first term; finished interview does not implement.

## Validation

- Links: `~/.agents/skills/grill-with-docs`, `~/.claude/skills/grill-with-docs` → canonical dir; resolved.
- Dependency-free structural check: PASS (5 files, 39-line body, 352-char description, references resolve, no host paths, fences/whitespace).
- `quick_validate.py --skill-class workflow-process --strict-depth`: exit 1, `ModuleNotFoundError: No module named 'yaml'`; not installed by policy.
- Interview quality and inline-write behavior not exercised at runtime.

## Discussion-mode iteration (22 Dec)

- Example intake: **negative + fix**, human-verified, from a long grill on a product repository's design work item (anonymized; notes file in that repo's work area).
  - Negative: rounds 1-8 were batched interactive question rounds. The user said the skill "was always asking", wanted one question at a time to focus, and in one topic rejected the option list ("this is not what i say"), asked to stop the question tool, talk it through, and give the best approach as a solutions architect fitting the repo.
  - Negative: one answer was voided because a stated fact was wrong (columns checked in model files, not the schema); a decisive repo precedent (a domain table that rows reference) was found only after several turns.
  - Fix (positive): after switching to plain discussion with a verdict, proposal, cost and one question per turn, five decisions settled quickly; the notes captured proposals, corrections and the user's ideas, which the user wants reused for specs and plans.
- Behavior delta: replaced batched rounds with one question per turn at the same depth; each question carries facts, repo precedent, options, recommendation, challenge and still uses the interactive question tool. Pushback, rejected options, a user idea, or "what is best?" switches to plain-reply discussion until agreement, then questions resume. User ideas assessed as stated; wrong fact voids dependent decisions. Notes update after every state-changing turn, gain `Topics` and `Discussion log`, standalone decision entries, and `research/<topic>.md` for bulk. `to-feature-spec` and `create-plan` now read `notes.md` when present.
- Correction (same day): a first draft made plain discussion the default and limited the question tool to crisp picks. The user rejected it: keep the same level and detail of questions, only one by one, and discuss only when a point needs it.
- Working replay (desk): the rejected-options turn now switches to discussion with a verdict, then resumes questions - improved. Batched round 1 becomes sequential single questions with the same coverage - improved. Wrong-fact case now voids and reopens explicitly - improved.
- Holdout replay (desk): Work-ID identity question still precedes notes - unchanged. ADR offers stay sparse - unchanged. Glossary writes inline - unchanged. Interview quality not exercised at runtime.

## Runtime-neutral question wording (2026-11-18)

User-approved wording change: replaced "question tool" with "ask the user interactively" / "interactive question" so the skill does not depend on one agent runtime's tool name. Behavior unchanged: still ask even for one candidate, and report a blocker when asking is unavailable. Related review-triage iteration: thinking-only tool calls hid content the agent called "shown above".
