# Commit Sources

## Worktree-shared work area

User-directed storage change: artifacts move from the repository's `.agent-work/` to `~/.agent-work/<repo-key>/`, shared by every worktree of the repository, because removing a worktree deleted its ignored artifacts and work was split across worktrees. `<repo-key>` comes from `git rev-parse --path-format=absolute --git-common-dir` (local, no remote required; bare `~/Developer/acme-shop` -> `acme-shop`); `<work-area>/.repo` guards key collisions. Rejected by the user: per-worktree symlinks, git-config keys and a prompt-injecting Pi extension. Canonical rule: `docs/work-artifacts.md`. Earlier `.agent-work/` paths below are historical.

Retrieved: 2026-09-24. Class: workflow-process; shape: inline.

| Source | Trust tier | Confidence | Usage constraints |
| --- | --- | --- | --- |
| Local history `f1ff2f87ff72e170bf897326c1a6f60b64cc308e`, `3f2853b9b3cc3d16a60a620f98cd5b1591c4736d` | canonical local | high | Earlier policy required title-only messages; current user instruction allows an essential-context exception |
| https://github.com/getsentry/skills/blob/c2f99a5b04b4cd992ec3022d7c2c3e23e938d241/skills/commit/SKILL.md | candidate pattern source | high content; unknown ancestry | No Sentry commit format, automatic branches, bodies, or footers |

Decision: strengthen scope/index checks, distinguish drafting from committing, add privacy and hook-failure recovery. Preserve explicit staging and title-only default. Current user instruction permits a body only when essential context cannot be conveyed by a better title. The body must be one short paragraph in clear, simple English, with no repetition or filler. Omit it when in doubt. Apply this test independently to each commit; all trailers, including `Co-Authored-By`, remain forbidden.

Coverage/profile: workflow-process preconditions, ordered flow, safety, check results, failure recovery and handoff covered. Desk checks: draft-message request never commits; unrelated staged hunk blocks commit; failed hook prompts inspection, not bypass. Negative trigger: plain code explanation.

Stop: local policy plus current candidate covers relevant changes. Gap: exact original source unknown; obtain owner-provided URL if needed. Strict validator blocked by missing PyYAML; no runtime commit performed.

## Runtime-neutral question wording (2026-11-18)

User-approved wording change: replaced "question tool" with "ask the user interactively" / "interactive question" so the skill does not depend on one agent runtime's tool name. Behavior unchanged: still ask even for one candidate, and report a blocker when asking is unavailable. Related review-triage iteration: thinking-only tool calls hid content the agent called "shown above".

## Empty staging or diff (2026-12-17)

User-approved from session lessons. Failure handling: when staging or a diff unexpectedly shows nothing, check `.git/index.lock` and retry once with `git --no-pager` instead of blaming permissions. Evidence: `git add` staged nothing intermittently (lock contention) and was blamed on permissions; a `--stat` diff printed nothing until rerun without the pager.
