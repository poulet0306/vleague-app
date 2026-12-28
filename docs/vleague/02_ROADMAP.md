# VLeague roadmap

| Version | Milestone |
|---|---|
| V0.0 | Original MyLeague baseline |
| V0.1 | Football-only edition |
| V0.2 | Simplified administration |
| V0.3 | Simplified match management |
| V0.4 | HIFL competition and business rules |
| V0.5 | Premier League-inspired public website |
| V0.6 | Registration and payments |
| V0.7 | Player and staff badges |
| V0.8 | Transfers and discipline |
| V0.9 | Historical records and comprehensive testing |
| V1.0 | Production-ready release |

## V0.1 objective

Keep football seasons, tournaments, clubs, teams, players, officials, fixtures, results, standings, statistics, permissions, news and relevant shared functions. Preserve public, administration, club and match-official access.

Hide floorball, ice hockey, sport selectors, unrelated dashboards, navigation and content. Preserve shared dependencies, backend code, migrations and historical data. The [audit](reports/V0.1-AUDIT.md) proposes a sequence for review. Check the [queue](04_TASK_QUEUE.md) for authorization.

## Approved V0.1 sequence (2026-12-28)

| Version | Task | Scope |
|---|---|---|
| V0.1.0 | TASK-003 | Engineering safeguards |
| V0.1.1 | TASK-004 | Football-only public, admin, club and official experience; routes, search and background requests |
| V0.1.2 | TASK-005 | Map dependencies; extract common or football-specific components only where necessary |
| V0.1.3 | TASK-006 | Disable non-football backend operations; preserve shared services and database |
| V0.1.4 | TASK-007 | Builds, automated tests, PostgreSQL, role and desktop/mobile browser checks; football fixtures/results/standings and no unwanted sports exposure |

Preservation first: dormant source remains; no permanent cleanup required. Each implementation task needs separate authorization. V0.2–V1.0 unchanged.
