# Occupancy, tenancy, disputes

**Read when:** building occupancy, renewal or dispute features. Check [DECISIONS](../00-start/DECISIONS.md) for conflicts.

---

## Module 03
<sub>Source: V1_FOUNDATION.md, lines 163–180</sub>

#### Module 03: Student Registry and Occupancy Management

Maintains the relationship between students and the specific rooms they occupy.

Features:
- Student identity registration.
- Institutional identity verification.
- Existing occupant enrolment.
- Room allocation.
- Tenancy commencement and expiration dates.
- Landlord acknowledgement.
- Digital occupancy records.
- Renewal history.
- Occupancy termination.
- Dispute management.

A student should not be linked to a property alone. The record must identify the exact room.

---

## Existing occupants and tenancy history
<sub>Source: student-accommodation-platform-v1-architecture.md, lines 588–647</sub>

## Part E — Occupancy and Tenancy Records

### 11. Existing occupant registration

The system must support students who rented accommodation outside the platform.

The physical registration team should be able to register these occupants without requiring them to make a new rental payment through the platform.

The process should be:

1. Identify the property.
2. Identify the exact room.
3. Identify the existing occupant.
4. Record the tenancy start and expected end date.
5. Record the agreed rent and payment arrangement.
6. Capture supporting evidence.
7. Record the landlord's acknowledgement or refusal.
8. Record the field officer or SUG representative involved.
9. Assign a verification status.
10. Preserve the original submission and subsequent decisions.

#### Occupancy statuses

- `CLAIMED`
- `PENDING_VERIFICATION`
- `LANDLORD_ACKNOWLEDGED`
- `CONFIRMED`
- `DISPUTED`
- `REJECTED_WITH_REASON`
- `EXPIRED`
- `TERMINATED`

Do not treat a landlord's refusal to acknowledge an occupant as automatic proof that the occupant is not a tenant.

Likewise, do not treat a student's claim or a SUG representative's signature as conclusive proof of a legal tenancy.

The platform records evidence and decisions. It does not replace a court or determine property ownership.

### 12. Tenancy history

Each tenancy should have its own record.

A renewal should create a new tenancy period or tenancy amendment linked to the previous record, rather than overwriting the original start and end dates.

The system should preserve:

- Original tenancy agreement.
- Agreed rental amount.
- Payment records.
- Renewal history.
- Changes to tenancy terms.
- Occupancy evidence.
- Landlord acknowledgements.
- Dispute history.
- Termination or exit records.

This creates an auditable history of the room's occupancy.

---

---

## Occupancy rights and disputes
<sub>Source: ENGINEERING_SECURITY_AND_INTEGRITY_SPECIFICATION.md, lines 428–479</sub>

### 7. Occupancy Rights and Dispute Protection

This is a core business requirement, not merely a database feature.

The platform must maintain evidence of the relationship between a student, landlord, property and room.

#### Existing Occupant Registration

Every manually enrolled student should have:

- Verified student identity.
- Identified property and room.
- Landlord acknowledgement.
- Agreed rental amount.
- Tenancy period.
- Supporting evidence.
- Registration timestamp.
- Verification status.

#### Disputed Occupancy

Where a landlord disputes an existing occupant's claim, the system must not automatically delete the student's record.

Instead:

- Preserve the existing record.
- Mark the relevant occupancy as disputed.
- Prevent conflicting new allocations while the dispute is being reviewed, where the evidence and applicable policy justify this restriction.
- Record statements and supporting evidence from both parties.
- Maintain an administrative resolution record.

#### Rent Increase

A landlord may propose a new rental price, but it must not automatically modify the current tenancy agreement.

The platform must distinguish:

- Current agreed rent.
- Proposed future rent.
- Approved renewal rent.
- Historical rent.

Renewal pricing and notice must follow the applicable tenancy agreement and legal requirements.

#### Unauthorised Reallocation

A landlord must not be able to make an occupied room available through a simple vacancy-status toggle.

A room can only return to AVAILABLE following a valid tenancy termination or expiry process, with appropriate checks for active disputes and outstanding obligations.

---
