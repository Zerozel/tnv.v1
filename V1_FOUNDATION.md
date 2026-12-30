# STUDENT ACCOMMODATION REGISTRY AND RENTAL MANAGEMENT PLATFORM

## 1. Executive Summary

### 1.1 Project Description

The proposed platform is a centralised student accommodation registry and rental management system designed to document, verify and manage student accommodation within a defined university environment.

The system will be established through physical property documentation and coordinated enrolment involving the platform administration team and the Student Union Government (SUG) or other authorised student representative body.

The initial deployment will involve:
- Physical identification and documentation of student lodges.
- Collection of property pictures, videos, locations and room information.
- Direct registration of landlords and property managers.
- Documentation of landlord-approved rental prices.
- Collection of landlord consent and acknowledgement.
- Enrolment of existing student occupants.
- Establishment of a digital relationship between students, landlords, properties and individual rooms.

After the initial registration exercise, the platform will function as a digital accommodation marketplace, tenancy registry and rental transaction system.

Students will be able to discover vacant accommodation, register existing tenancies, make rental payments and renew their accommodation through the platform.

The platform will also provide an organised commission structure for agents who facilitate successful rental transactions.

### 1.2 Primary Objectives

1. Establish a comprehensive database of student accommodation.
2. Create a verified record of landlords and their properties.
3. Establish a reliable digital registry of student occupants.
4. Reduce double allocation and unauthorised reallocation of occupied rooms.
5. Provide transparent landlord-approved rental prices.
6. Facilitate secure rent payments and tenancy renewals.
7. Regulate agent commissions and eliminate arbitrary charges.
8. Maintain historical records of rental transactions and tenancy agreements.
9. Provide the student representative body with reliable accommodation information for monitoring and intervention.

---

## 2. Operating Model

The platform will initially operate through a centrally coordinated registration process, followed by a partially self-service digital system.

### Phase A: Physical Accommodation Documentation

The administration team and authorised student union representatives will move through designated student accommodation areas.

For each property, the team will:

- Identify and document the lodge.
- Capture photographs and videos.
- Record its physical location.
- Identify individual rooms and their configurations.
- Record room availability.
- Collect landlord details.
- Establish landlord identity and authority over the property.
- Obtain landlord-approved rental prices.
- Record relevant facilities and property conditions.
- Obtain the landlord's signature and participation acknowledgement.

Each property will receive a unique platform identification number.

Each individual room will also receive a unique identification number linked to its property.

### Phase B: Landlord Registration

Landlords will be registered and associated with their properties.

Registration information will include:
- Full name and verified contact details.
- Identity verification information.
- Property ownership or management authority.
- Registered properties.
- Approved rental prices.
- Payment and settlement information.
- Signed participation agreement.
- Agreed rental and renewal conditions.

A landlord may manage multiple properties, and a property may have an authorised manager. The system must distinguish legal ownership from delegated management authority.

### Phase C: Existing Student Enrolment

Existing students will be enrolled into the platform through physical registration exercises conducted by the administration team and authorised student representatives.

The objective is to establish an initial occupancy record for every participating student.

For each student:
- Verify student identity and institutional affiliation.
- Identify their current accommodation.
- Identify their specific room.
- Link the student to the registered property and landlord.
- Record the agreed rental amount.
- Record tenancy commencement and expected expiration dates.
- Obtain appropriate supporting evidence.
- Obtain landlord acknowledgement or confirmation.
- Create the student's digital occupancy record.

Where there is disagreement between a landlord and an existing occupant, the record must enter a disputed or pending-verification state rather than automatically favouring either party.

### Phase D: Digital Platform Operations

Following initial enrolment, students will be able to:

- Register and access their accounts.
- View their registered accommodation.
- Search for alternative accommodation.
- View vacant rooms.
- Make rental payments.
- Renew existing accommodation.
- View payment receipts.
- View tenancy history.
- Report discrepancies and disputes.

Landlords will be able to:
- Manage registered properties.
- View their registered occupants.
- Confirm room allocations.
- Confirm tenancy renewals.
- Update property availability.
- Review payment records.
- Manage authorised representatives.

The administration team will retain central oversight.

---

## 3. Core System Modules

### Module 01: Property Registry and Database

A central repository of all documented student accommodation.

Information stored:
- Property identification number.
- Property name and address.
- Geographical coordinates.
- Property photographs and videos.
- Landlord identification.
- Room inventory.
- Room configurations and facilities.
- Landlord-approved rental prices.
- Current occupancy information.
- Verification status.
- Property documentation history.

The database must distinguish between the physical property, individual rooms and advertisements.

### Module 02: Landlord Management

Manages landlord identities, authorisations, agreements and associated properties.

Features:
- Landlord registration.
- Identity verification.
- Ownership or management authorisation.
- Property association.
- Signed participation agreements.
- Rental price approval.
- Occupancy confirmation.
- Payment and renewal records.
- Landlord account management.

### Module 03: Student Registry and Occupancy Management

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

### Module 04: Accommodation Discovery and Listing

Allows students to discover registered and available accommodation.

Features:
- Search by location.
- Search by rental price.
- Search by accommodation type.
- Filter by room availability.
- View property images and videos.
- View facilities.
- View landlord-approved prices.
- View property verification status.
- Submit inspection requests.
- Initiate booking requests.

### Module 05: Rental Payments and Financial Management

Handles rental payments and financial records.

Features:
- Rent payment.
- Tenancy renewal payments.
- Payment confirmation.
- Digital receipts.
- Transaction history.
- Commission calculation.
- Landlord settlement records.
- Refund processing.
- Failed transaction management.
- Financial reconciliation.

The financial system must maintain a complete and independently auditable record of every monetary movement.

### Module 06: Agent and Commission Management

Provides an accountable framework for agents.

Features:
- Agent registration.
- Agent verification.
- Property referral attribution.
- Landlord-approved rental price.
- Commission policy.
- Commission calculation.
- Commission settlement.
- Referral history.

Only approved and attributable successful rentals qualify for commission.

### Module 07: Administration and Student Union Management

Provides separate administrative access for platform operators and authorised student union representatives.

Features:
- Property registration management.
- Landlord enrolment.
- Student enrolment.
- Verification management.
- Room occupancy monitoring.
- Listing approval.
- Financial monitoring.
- Dispute management.
- User access management.
- Activity logs.
- Reporting and analytics.

Administrative and student union permissions must be separately defined. Student representatives should only access the information and operations necessary for their authorised responsibilities.

---

## 4. Core Business Rules

These rules should be treated as foundational system constraints.

1. No property becomes publicly listed until it has passed verification.
2. Every property must have a registered landlord or authorised property manager.
3. Every individual room must have a unique identifier.
4. A room cannot have two overlapping active occupancy records unless an explicitly approved shared-occupancy arrangement exists.
5. Landlords exclusively determine and approve their rental prices.
6. Agents cannot independently modify landlord-approved rental prices.
7. Agent commission is only earned through a qualifying successful transaction.
8. Existing students must be allowed to register accommodation obtained outside the platform.
9. Manual occupancy registration must have supporting evidence and an appropriate verification process.
10. A successful payment must be associated with a confirmed room allocation before an occupancy record is activated.
11. A tenancy renewal must update the existing occupancy record rather than create an unrelated duplicate.
12. Payment alone must not automatically override an existing dispute or conflicting tenancy record.
13. Every rental payment must produce a verifiable transaction record.
14. Property availability must be updated following confirmed occupancy or termination.
15. Previous tenancy and payment records must remain available for authorised audit purposes.
16. No administrator should be able to silently rewrite historical financial or occupancy records.

---

## 5. Initial Database Structure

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

## 6. Development Priorities

### V1 — Essential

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

### Subsequent releases

- Automated accommodation recommendations.
- Advanced property analytics.
- Student accommodation ratings.
- Landlord performance ratings.
- Automated rent reminders.
- Maintenance request management.
- Advanced reporting.
- Additional university deployments.
