# Database integrity requirements

**Read when:** writing schema, constraints or transactions. Check [DECISIONS](../00-start/DECISIONS.md) for conflicts.

---

## Integrity and consistency
<sub>Source: ENGINEERING_SECURITY_AND_INTEGRITY_SPECIFICATION.md, lines 29–139</sub>

### 2. Database Integrity and Consistency

#### 2.1 Unique Identification

Every major entity must have a stable, unique identifier.

Examples:

- User ID.
- Student ID.
- Landlord ID.
- Property ID.
- Room ID.
- Booking ID.
- Occupancy ID.
- Transaction ID.

Names, phone numbers and email addresses must never be used as primary identifiers.

#### 2.2 Referential Integrity

The database must enforce relationships between entities.

Examples:

- A room must belong to an existing property.
- An occupancy must reference an existing student and room.
- A property must reference an existing landlord or authorised management relationship.
- A payment must reference a valid transaction and, where applicable, a booking.
- A commission must reference a qualifying transaction and an eligible agent.

Deleting a user must not silently delete historical financial or tenancy records.

Use appropriate foreign keys and restricted deletion policies.

#### 2.3 Duplicate Prevention

The database must prevent:

- Duplicate student accounts for the same verified institutional identity.
- Duplicate landlord identities where identity verification establishes the same person.
- Duplicate property registrations where the same physical property is already registered.
- Duplicate room identifiers within a property.
- Duplicate active occupancy for the same room during overlapping tenancy periods.
- Duplicate processing of the same payment event.

Application-level checks alone are insufficient.

Where supported, enforce critical uniqueness and exclusion rules at the database level.

#### 2.4 Room Occupancy Integrity

A room must have an occupancy lifecycle.

Suggested states:

- AVAILABLE
- RESERVED
- OCCUPIED
- PENDING_VERIFICATION
- DISPUTED
- MAINTENANCE
- UNAVAILABLE

The system must not permit a room to be allocated to a second student while a conflicting active allocation exists.

Booking and occupancy transitions must be atomic.

If two students attempt to reserve the same room simultaneously, only one request should succeed.

Implement appropriate database transactions, locking or equivalent concurrency controls.

Where tenancy dates are used, prevent overlapping active tenancy intervals.

#### 2.5 Historical Record Preservation

Occupancy and financial records are historical records.

Do not permanently overwrite:

- Previous rental prices.
- Previous tenancy dates.
- Previous occupants.
- Previous landlord associations.
- Previous room allocations.
- Payment history.
- Commission history.

Use effective dates, status transitions and historical records.

A landlord changing a room's rental price must not alter the price in an existing agreement or historical transaction.

#### 2.6 Transactional Consistency

Operations involving multiple related records must use database transactions.

Examples:

- Confirming a booking.
- Activating an occupancy.
- Processing a verified payment.
- Creating a commission entitlement.
- Completing a tenancy renewal.
- Processing a refund.

If one required operation fails, the system must not leave partially updated records.

For example, a successful payment must not result in an occupancy record being created without the corresponding confirmed room allocation and financial transaction reference.

---
