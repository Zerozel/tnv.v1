# Original priorities and build order

**Read when:** checking what is in V1. Check [DECISIONS](../00-start/DECISIONS.md) for conflicts.

---

## V1 essential vs later
<sub>Source: V1_FOUNDATION.md, lines 309–341</sub>

### 6. Development Priorities

#### V1 — Essential

- Role-based registration and authentication.
- Property and room registry.
- Physical registration and administrative data entry.
- Landlord registration and verification.
- Student enrolment.
- Existing occupant registration.
- Landlord acknowledgement.
- Property and room availability.
- Accommodation search.
- Booking and room allocation.
- Secure rental payments.
- Tenancy records.
- Rent renewal.
- Commission calculation.
- Financial transaction records.
- Administrative dashboard.
- Audit trail.
- Dispute reporting.

#### Subsequent releases

- Automated accommodation recommendations.
- Advanced property analytics.
- Student accommodation ratings.
- Landlord performance ratings.
- Automated rent reminders.
- Maintenance request management.
- Advanced reporting.
- Additional university deployments.

---

## Recommended build order
<sub>Source: rough.md, lines 233–246</sub>

Recommended build order
Recommended sequence
Stage	Development milestone	Exit requirement
1	Architecture and database	Approved schema and constraints
2	Authentication and permissions	Role and access tests pass
3	Property and room registry	Property lifecycle works
4	Landlord and student enrolment	Manual registration works
5	Occupancy management	Conflicts and renewals handled
6	Discovery and booking	Room availability protected
7	Payment and ledger	Financial tests pass
8	Commission and settlements	Reconciliation works
9	Administration and reporting	Operational workflows work
10	Security and production readiness	Independent inspection passes
I would deliberately develop occupancy management before payment integration. You need to establish the correctness of the tenancy lifecycle before introducing financial consequences.
