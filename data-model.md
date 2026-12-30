# Entities and identifiers

**Read when:** writing schema or migrations. Check [DECISIONS](../00-start/DECISIONS.md) for conflicts.

---

## Entities, IDs, property and room records
<sub>Source: student-accommodation-platform-v1-architecture.md, lines 400–587</sub>

## Part D — Database Design

### 9. Database architecture

PostgreSQL is the primary source of truth.

The database must preserve relationships and historical records. It should not be designed as a collection of unrelated forms.

#### Core entities

| Database entity | Purpose |
|---|---|
| `users` | Login identity and account information |
| `roles` | System roles |
| `permissions` | Specific permitted actions |
| `student_profiles` | Student information |
| `landlord_profiles` | Landlord information |
| `agent_profiles` | Agent information |
| `properties` | Registered accommodation properties |
| `property_authorizations` | Evidence of authority to manage or let a property |
| `buildings` | Building/block information |
| `floors` | Floor information, where needed |
| `rooms` | Individual rooms |
| `bedspaces` | Individual bedspaces, if shared accommodation is supported |
| `property_media` | Property photographs and videos |
| `property_verifications` | Verification activity and outcomes |
| `landlord_agreements` | Landlord participation agreements |
| `listings` | Public accommodation advertisements |
| `price_history` | Historical landlord-approved rental prices |
| `occupancies` | Confirmed occupancy records |
| `occupancy_claims` | Existing or disputed occupancy claims |
| `occupancy_evidence` | Evidence supporting an occupancy claim |
| `tenancy_agreements` | Tenancy terms and signed records |
| `bookings` | Reservation requests |
| `room_reservations` | Temporary room locks |
| `payment_intents` | Intended payments |
| `payment_attempts` | Individual gateway payment attempts |
| `provider_events` | Webhook events from payment providers |
| `ledger_accounts` | Financial accounts in the internal ledger |
| `ledger_entries` | Immutable financial movements |
| `commission_rules` | Agreed commission structures |
| `commission_accruals` | Commission earned from qualifying transactions |
| `settlements` | Settlement and payout records |
| `refunds` | Refund requests and outcomes |
| `disputes` | Dispute cases |
| `dispute_evidence` | Evidence attached to disputes |
| `audit_logs` | Record of important system actions |
| `notifications` | Messages and delivery status |

### 10. Property and room identification

This is one of the most important parts of the entire platform.

The system must distinguish between:

- A property.
- A building inside that property.
- A floor.
- An individual room.
- A bedspace, if applicable.
- A listing for a room.
- An occupancy of that room.

These are different entities and must not be combined into one database record.

#### Proposed identification hierarchy

```text
INSTITUTION / COMMUNITY
        |
      AREA
        |
     PROPERTY
        |
     BUILDING
        |
      FLOOR
        |
       ROOM
        |
    BEDSPACE
```

Not every property requires multiple buildings, floors or bedspaces. The database should support simple properties without forcing unnecessary records.

#### Example human-readable identifiers

```text
MIN-BOS-P000124
MIN-BOS-P000124-B01
MIN-BOS-P000124-B01-F02
MIN-BOS-P000124-B01-F02-R008
```

These represent:

- `MIN`: location code.
- `BOS`: area code.
- `P000124`: property.
- `B01`: building.
- `F02`: floor.
- `R008`: room.

These are illustrative codes, not actual registered properties.

#### Internal IDs

Use UUIDs as immutable primary keys.

Human-readable codes should be unique, stable references for field teams, reports and printed registration forms.

Do not use room names, landlord names or addresses as primary keys.

#### Room identity rules

1. Every room must belong to exactly one registered property.
2. Every room must have a unique identity within that property.
3. A room must not be listed as available while it has an active confirmed occupancy.
4. A room's physical identity must not change when its landlord changes.
5. A room's price may change, but its historical price records must remain.
6. A room must not be deleted merely because a tenancy ends.
7. A room under dispute must not be presented as freely available.
8. Shared occupancy must be explicitly supported rather than accidentally created.

#### Property records

Each property should have:

- Internal property ID.
- Human-readable property code.
- Property name.
- Address and area.
- GPS coordinates, where available.
- Property type.
- Number of buildings.
- Number of rooms.
- Landlord or authorised manager.
- Authority verification status.
- Media records.
- Facilities.
- Participation agreement.
- Property status.

#### Room records

Each room should have:

- Internal room ID.
- Property ID.
- Building and floor references.
- Room number or label.
- Room type.
- Capacity.
- Facilities.
- Approved rental price.
- Availability status.
- Verification status.
- Current occupancy reference, where applicable.

#### Property status

Suggested statuses:

- `DRAFT`
- `PENDING_VERIFICATION`
- `VERIFIED`
- `ACTIVE`
- `SUSPENDED`
- `DISPUTED`
- `INACTIVE`

#### Room status

Suggested statuses:

- `UNVERIFIED`
- `AVAILABLE`
- `RESERVED`
- `OCCUPIED`
- `PENDING_VERIFICATION`
- `DISPUTED`
- `MAINTENANCE`
- `UNAVAILABLE`

A room's public listing status and its actual occupancy status should be separate concepts.

---

---

## Initial entity list
<sub>Source: V1_FOUNDATION.md, lines 275–308</sub>

### 5. Initial Database Structure

Principal entities:

- Users
- Students
- Landlords
- Agents
- Properties
- Rooms
- Property Submissions
- Property Media
- Property Verifications
- Landlord Agreements
- Occupancies
- Occupancy Evidence
- Tenancy Agreements
- Bookings
- Transactions
- Payment Events
- Financial Ledger
- Commissions
- Settlements
- Refunds
- Disputes
- Audit Logs
- Notifications

Relationships must be explicitly defined, with appropriate primary keys, foreign keys, uniqueness constraints and transaction boundaries.

The database must preserve historical relationships even when a landlord, property manager, student or room changes status.

---

---

## Physical identification, agreements, inspection history
<sub>Source: rough.md, lines 298–335</sub>

8. Additional Concepts Worth Considering
There are some concepts I would introduce into the architecture discussions, even if they don't all make the first release.


A. Physical property identification

Give every registered property a unique identification code, potentially displayed on a physical verification sticker or QR code. This makes it easier for administrators and students to identify the correct property.




B. Room-level identification

Every room should have a unique reference, such as PROP-001-ROOM-014. This helps avoid ambiguity when multiple rooms have similar descriptions.




C. Digital agreements and signatures

Maintain signed landlord participation agreements and tenancy documents. Preserve document versions, signing timestamps and evidence of acknowledgement.




D. Financial audit and reconciliation

Provide an administrative financial dashboard that identifies collected payments, pending settlements, refunds, agent commissions and discrepancies.




E. Property inspection history

Preserve inspection dates, photographs and room condition reports. This helps establish whether a room's physical condition or availability has changed.
