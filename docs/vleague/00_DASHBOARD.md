# VLeague Command Center

**V0.0 audit accepted. V0.1.0 safeguards report accepted; owner controls pending. Application implementation awaits separate approval.**

Working branch `feature/football-only` · Base `development`

| Review item | Status | Next action |
|---|---|---|
| [TASK-001 · Repository audit](reports/V0.1-AUDIT.md) | Completed | Owner accepted 2026-12-28 |
| [TASK-002 · Command Center](reports/TASK-002.md) | Completed | Owner accepted 2026-12-28 |
| [TASK-003 · Engineering safeguards](specifications/TASK-003.md) | Completed | [Outstanding owner checklist](reports/TASK-003.md) |
| TASK-004–007 · Football-only implementation and validation | Proposed | Separate owner authorization required |

Public deployment remains blocked by unresolved upstream licensing. Review [known issues](06_KNOWN_ISSUES.md) before planning a release.

## Operating protocol

1. Begin each assignment by reading this dashboard, the [project brief](01_PROJECT_BRIEF.md), [decisions](03_DECISIONS.md) and [task queue](04_TASK_QUEUE.md).
2. Register each assignment with a permanent sequential ID such as TASK-001. Never reuse or renumber IDs. Use the ID in related GitHub issues, commits, pull requests and reports.
3. Execute only approved assignments. Record authorization and scope in the queue. A roadmap entry or CTO recommendation alone does not authorize work.
4. Use Proposed, Approved, In Progress, Blocked, Ready for Review, Changes Requested or Completed. Record blockers and the decision needed to resume. Keep review feedback linked to the task.
5. Preserve approved requirements in [specifications](specifications/README.md). Seek approval for major architecture or business-rule changes. Append decisions and link any superseded records. Never silently replace requirements.
6. Write implementation reports under `reports/`. Include task ID, scope, changed files, commit references, actual test results, checks omitted, blockers and outstanding issues. Keep secrets and credentials out of all records.
7. At handoff, update this dashboard, the queue, [changelog](05_CHANGELOG.md) and affected documentation. Set Ready for Review and request CTO review. Record requested changes and recheck revisions.
8. Only after explicit Product Owner acceptance, record the approval reference, mark Completed and update the dashboard and queue. Obtain separate approval before merging or deploying.

See the [roadmap](02_ROADMAP.md) for milestone scope.

## Current policy

Preservation first (DEC-008). No application changes authorized. Three inspected branches report no protection. Recovery drill passed. Owner backup and deployment controls remain unverified. Owner confirmation is required before TASK-004. Historical reports retain their original handoff status; the queue records current acceptance.
