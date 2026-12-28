# TASK-003 · Engineering safeguards (V0.1.0)

Status: Approved — Product Owner, 2026-12-28, ChatGPT approval conversation.
Scope: safeguards and documentation only. No application implementation authorized.

## Deliverables
- Identify and verify original baseline 22ce25fb06440be292055534cb986866d9f12613 and current working head; propose a protected recovery reference and independent owner-controlled backup. Verify recovery instructions without altering existing refs.
- Inspect branch protection, rulesets, app permissions and inherited CI/deployment triggers. Report actual settings and any access limitations. Provide exact owner steps for protections or backup that require owner access. Do not trigger deployment or change repository-wide settings without separate owner confirmation.
- Append preservation-first rules to AGENTS.md, retaining original instructions. Work only within approved paths; preserve existing source, data, dependencies and history; small recoverable commits; explicit approval for destructive changes, merges and deployment; no force pushes or branch/repository removal. Keep secrets out of records.
- Review licensing and dependency-security blockers; document mitigation proposals, not application fixes.
- Write reports/TASK-003.md with changed files, commit refs, evidence, checks, remaining blockers and owner actions. Update dashboard and queue to Ready for Review (or Blocked if necessary).

## Acceptance
Baseline and recovery procedure verified; protection and deployment status evidenced or explicitly unverified; owner-controlled backup status reported; AGENTS rules consistent; documentation-only diff checked; no application, database, deployment or existing branch changes beyond approved documentation commits on feature/football-only. Owner must confirm outstanding safeguards before TASK-004 authorization.

TASK-004 through TASK-007 remain Proposed. Stop after handoff.
