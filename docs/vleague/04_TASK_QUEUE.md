# Task queue

Codex executes approved work. ChatGPT reviews it. The Product Owner accepts it. See [status and approval rules](00_DASHBOARD.md#operating-protocol).

| ID | Assignment | Status | Authorization and evidence | Acceptance |
|---|---|---|---|---|
| TASK-001 | Audit repository and baseline | Completed | Product Owner initial audit assignment · [Audit](reports/V0.1-AUDIT.md) | Accepted 2026-12-28 |
| TASK-002 | Establish Command Center and archive audit | Completed | Product Owner Command Center assignment · [Setup report](reports/TASK-002.md) | Accepted 2026-12-28 |
| TASK-003 | Establish engineering safeguards | Completed | [Report](reports/TASK-003.md) · [Assignment](specifications/TASK-003.md) · DEC-007 | Accepted 2027-01-02 (report only) |
| TASK-004 | Football-only experience | Proposed | Separate approval required | Pending |
| TASK-005 | Dependency isolation | Proposed | Separate approval required | Pending |
| TASK-006 | Backend isolation | Proposed | Separate approval required | Pending |
| TASK-007 | V0.1 validation | Proposed | Separate approval required | Pending |

## History

- TASK-001 moved from Approved through In Progress to Ready for Review after baseline verification.
- TASK-002 moved from Approved through In Progress to Ready for Review after documentation setup.
- Originally, TASK-003 was Proposed as football-only implementation. Accepting either report alone did not authorize implementation.

- 2026-12-28: Product Owner accepted TASK-001 and TASK-002 and explicitly revised the previously unexecuted TASK-003 proposal to safeguards. Original football implementation proposal continues as TASK-004. No executed task ID reused. Only TASK-003 authorized (DEC-007/008).
- TASK-003 progressed from Approved to In Progress to Ready for Review. CTO review and owner confirmation of outstanding safeguards are pending before TASK-004 authorization.

- 2027-01-02: Owner accepted TASK-003 report following CTO diff review. Safeguards remain outstanding; TASK-004 stays Proposed.
