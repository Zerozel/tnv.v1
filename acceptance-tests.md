# Acceptance tests

Implement these as automated tests; do not just claim they were considered. AT14–AT19 are derived from stated rules.

| ID | Scenario | Expected | Stage |
|---|---|---|---|
| AT01 | Two students book the same room at once | Only one confirmed allocation | 6 |
| AT02 | Student opens another student’s record | Access denied | 2 |
| AT03 | Agent changes a landlord’s price | Rejected | 8 |
| AT04 | Public request for unverified property | Not published | 3 |
| AT05 | Payment webhook delivered twice | One financial effect | 7 |
| AT06 | Payment amount manipulated | Rejected | 7 |
| AT07 | Student renews an expired tenancy | New period created after validation | 5 |
| AT08 | Landlord deletes an active occupant | Rejected or moved to dispute workflow | 5 |
| AT09 | Landlord changes current rent | Existing agreement unchanged | 5 |
| AT10 | Existing occupant registers manually | Pending until evidence requirements met | 5 |
| AT11 | Payment succeeds, app crashes | Recovered by reconciliation | 7 |
| AT12 | Admin changes commission rate | Existing transactions unchanged | 8 |
| AT13 | Database restored from backup | Data consistent and complete | 13 |
| AT14 | Payment succeeds but room conflicts | Payment kept; exception/refund workflow starts | 7 |
| AT15 | Landlord toggles occupied room to vacant | Rejected | 5 |
| AT16 | Forged webhook signature | Rejected | 7 |
| AT17 | Public or unrelated user requests bank details | Not returned | 10 |
| AT18 | Identity document URL opened without permission | Access denied | 2 |
| AT19 | Migration run on populated database | No records lost | 13 |

Also run: concurrency (dozens of bookings), ledger-versus-provider reconciliation, ID-tampering authorisation, interrupted-operation recovery, and historical-integrity tests.
