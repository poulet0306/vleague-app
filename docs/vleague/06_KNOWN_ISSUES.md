# Known issues

All entries are open findings from [TASK-001](reports/V0.1-AUDIT.md). Remediation requires separate authorization.

| ID | Impact | Next action |
|---|---|---|
| ISS-001 | Public deployment blocked by unclear upstream rights | Verify permission for modification, redistribution and hosting. Review public fork and asset rights. |
| ISS-002 | Dependency audit reported 2 critical and 30 high frontend findings plus a high NuGet advisory | Triage development and production exposure separately. Keep Vite private. |
| ISS-003 | Inherited workflows may trigger Azure deployment | Check triggers, credentials configuration and environment protections before merging. |
| ISS-004 | Football reuses floorball types, styles and translations. Shared queries combine sports | Preserve dependencies and test mixed data, direct links and background requests. |
| ISS-005 | No frontend test runner. Signed-in journeys and populated upgrades remain unverified | Plan browser acceptance, role checks and database upgrade tests. |
| ISS-006 | Vietnamese resources and dedicated self-service player role are missing | Define requirements for later milestones. |
| ISS-007 | In-memory timer may lose state across restarts or multiple servers | Review before production scaling. |
