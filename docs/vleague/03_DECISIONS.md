# Decision history

Append new records with ID, source, status, rationale, impact and any earlier decision superseded. Preserve original records and link subsequent changes.

| ID | Source and status | Decision and rationale |
|---|---|---|
| DEC-001 | Product Owner project brief · Approved | Adapt MyLeague and preserve its existing architecture wherever practical to reuse working functionality. |
| DEC-002 | Product Owner project brief · Approved | Work on `feature/football-only` from `development`. Protect production data. Require approval before merging or deploying. |
| DEC-003 | Product Owner project brief · Approved direction | Hide or disable unwanted sports first to protect shared functionality and data. Implementation approval remains pending. |
| DEC-004 | Product Owner project brief · Approved | Verify upstream rights before public deployment because licensing remains unresolved. |
| DEC-005 | Product Owner TASK-002 assignment · Approved | Use the [Command Center](00_DASHBOARD.md) to coordinate work, preserve requirements and reserve final acceptance for the Product Owner. |
| DEC-006 | [TASK-001 audit](reports/V0.1-AUDIT.md) · Proposed | Keep direct sport API endpoints under existing permissions during initial website filtering. Confirm acceptable exposure before implementing TASK-003. |

| DEC-007 | Product Owner approval in ChatGPT · 2026-12-28 · Approved | Accept TASK-001 and TASK-002; reported tests are not independently rerun. Approve revised V0.1 roadmap and authorize TASK-003 safeguards only. Supersedes proposed TASK-003 implementation scope and DEC-006 sequencing; football implementation now TASK-004. |
| DEC-008 | Product Owner approval in ChatGPT · 2026-12-28 · Approved | Preservation-first policy: configure football only; preserve dormant floorball/hockey source and database, isolate dependencies only as needed, disable unwanted operations before release. Small recoverable commits, narrow scope, separate approval for destructive changes, merges and deployment. Technical protections and independent backups must be verified, not assumed. |

| DEC-009 | Product Owner approval in ChatGPT · 2027-01-02 · Approved | Accept TASK-003 report following CTO verification of five documentation files and two commits. Recovery drill reported passed, not independently rerun. Branch protection, independent backup, baseline protection, deployment isolation and app access review remain outstanding. TASK-004 remains Proposed until confirmed. |
