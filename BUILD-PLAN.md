# Build plan

Do one stage at a time. A stage is done only when its exit test passes and PROGRESS.md is updated.
Every stage also needs: business-rules, database-integrity, application-security-and-privacy.

| Stage | Build | Read | Exit condition |
|---|---|---|---|
| 0 | Inspect any existing code; report gaps | AGENTS, DECISIONS, OPEN-QUESTIONS | Owner approves findings |
| 1 | Schema, constraints, threat model, project scaffold | stack-and-structure, data-model | Schema and threat model approved |
| 2 | Accounts, roles, permissions, audit log | auth-and-roles, audit-backup-deployment | Access tests pass |
| 3 | Property and room registry, media | property-and-landlords, data-model | Property lifecycle works |
| 4 | Landlord and student enrolment | accommodation-overview, admin-and-sug | Manual registration works |
| 5 | Occupancy, tenancy, disputes | occupancy-and-tenancy | Conflicts and renewals handled |
| 6 | Discovery and booking | discovery-and-booking, accommodation-ux | Concurrent booking test passes |
| 7 | Payments and ledger (**blocked** until Q1–Q3 answered) | payments-and-ledger | Financial tests pass |
| 8 | Agents, commission, settlement (**needs** Q4) | agents-and-commissions | Reconciliation works |
| 9 | Admin and reporting | admin-and-sug | Operational workflows work |
| 10 | Service providers and requests | service-providers, service-discovery-and-requests, service-payments-manual, services-and-provider-ux | Request flow and privacy tests pass |
| 11 | Goods marketplace and announcements | marketplace, platform-scope | Listing moderation works |
| 12 | Nexa Verse homepage, public pages, PWA, Android | brand, design-system, information-architecture, homepage, pwa-and-android | Responsive and accessible |
| 13 | Independent security review, backup restore, release | testing-strategy, audit-backup-deployment | No critical or high findings |

Build each stage's UI with that stage, using design-system.
