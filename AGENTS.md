# Nexa Verse — Agent Guide

You are building **The Nexa Verse**: a parent platform for access and opportunity. It contains a **student accommodation** product (registry, tenancy, rent), a **service marketplace** and a light **goods marketplace**, all on one account system. The homepage is Nexa Verse, not accommodation.

## Start of every session
1. Read this file.
2. Read [00-start/PROGRESS.md](00-start/PROGRESS.md) for current stage.
3. Read [00-start/DECISIONS.md](00-start/DECISIONS.md).
4. Read the current stage in [00-start/BUILD-PLAN.md](00-start/BUILD-PLAN.md), then only the files it lists.
5. If any code already exists, inspect it first. Do not redesign or remove working features without inspection.

## Where to look
| Working on | Read |
|---|---|
| Vision, scope | 01-product/platform-scope, accommodation-overview |
| Business logic (always) | 01-product/business-rules |
| Copy, tone | 01-product/brand |
| Scaffolding, modules | 02-architecture/stack-and-structure |
| Schema, migrations | 02-architecture/data-model, database-integrity |
| PWA, Android | 02-architecture/pwa-and-android |
| Login, roles, permissions | 03-security/auth-and-roles |
| Any endpoint or upload | 03-security/application-security-and-privacy |
| Logging, backups, release | 03-security/audit-backup-deployment |
| Properties, landlords | 04-domains/property-and-landlords |
| Occupancy, renewal, disputes | 04-domains/occupancy-and-tenancy |
| Search, reservations | 04-domains/discovery-and-booking |
| Money | 04-domains/payments-and-ledger |
| Agents, commission | 04-domains/agents-and-commissions |
| Admin, SUG | 04-domains/admin-and-sug |
| Service providers | 04-domains/service-providers |
| Service requests | 04-domains/service-discovery-and-requests, service-payments-manual |
| Goods listings | 04-domains/marketplace |
| Any UI | 05-frontend/design-system, information-architecture |
| Homepage | 05-frontend/homepage |
| Service UI | 05-frontend/services-and-provider-ux |
| Accommodation UI | 05-frontend/accommodation-ux |
| Testing, "done" | 06-delivery/acceptance-tests, testing-strategy |
| Unclear or missing | 07-open/OPEN-QUESTIONS |

All paths end in `.md`.

## If documents disagree
1. Non-negotiable rules below
2. DECISIONS.md
3. 03-security and database-integrity
4. business-rules
5. Domain files
6. Architecture and frontend files

`sources/` holds the untouched originals for audit only. Do not build from them.

## Non-negotiable rules
1. No frontend-only security. The backend decides.
2. Never trust client-provided payment status or amount.
3. No duplicate payment processing.
4. No unverified property publication.
5. No unrestricted administrative access.
6. No overlapping active room occupancy (approved shared occupancy must be explicit).
7. No silent modification of financial records.
8. No unauthorised change to tenancy agreements.
9. No permanent deletion of financial or occupancy evidence.
10. No publicly exposed identity documents or bank details.
11. No production release with open critical or high vulnerabilities.
12. No feature is complete without tests.

## Stop and ask the owner when
- A task depends on an unanswered item in OPEN-QUESTIONS.
- You would change a financial or business rule, disable a security control, or add production credentials.
- A section is marked **GAP** and you need what is missing. Never invent it silently.

## End of every session
Update PROGRESS.md: what was built, tests run and results, assumptions, blockers.
