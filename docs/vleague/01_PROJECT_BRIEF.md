# VLeague project brief

VLeague will replace LeagueRepublic for the Hanoi International Football League (HIFL). This noncommercial community project adapts [MyLeague](https://github.com/xamkfi/myleague-app) in the [VLeague repository](https://github.com/poulet0306/vleague-app).

The target is a responsive website in English and Vietnamese, with public pages, player accounts, team management and league administration. The baseline has Finnish and English resources.

## Responsibilities

| Participant | Responsibilities |
|---|---|
| Human CEO / Product Owner | Product direction, business analysis, UI/UX, assignment approval, acceptance testing and final acceptance |
| ChatGPT CTO / Technical Lead | Product consultation, technical guidance and review of plans, code and reports |
| Codex Software Developer | Technical analysis, implementation, testing, debugging, documentation and plain-English reporting |

Coordinate through GitHub issues, repository documents and pull requests. Follow the [operating protocol](00_DASHBOARD.md#operating-protocol).

## Approved functional scope

1. User accounts, authentication and permissions.
2. Clubs, managers and venues.
3. Seasons and annual operations.
4. Player registration and payment approval.
5. Digital and printable player and staff badges.
6. Competition management.
7. Semi-automatic fixture scheduling.
8. Match results and player statistics.
9. Standings and rankings.
10. Cup, Shield and promotion playoffs.
11. Transfers and disciplinary management.
12. Historical records and archives.
13. Security, privacy, audit and backups.
14. Deployment and maintenance.

The Product Owner will supply detailed business rules before each module is implemented. Existing MyLeague behaviour does not establish HIFL policy.

## Engineering constraints

Preserve React, TypeScript, Vite, SCSS, ASP.NET Core, .NET 10, PostgreSQL and Entity Framework Core wherever practical. Reuse authentication, football logic, APIs, database structures, tests and GitHub workflows. Avoid unnecessary frameworks and rewrites. Protect production data, keep credentials private and document changes alongside implementation.
