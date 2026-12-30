# Accommodation platform and operating model

**Read when:** working on any accommodation feature. Check [DECISIONS](../00-start/DECISIONS.md) for conflicts.

---

## Summary, objectives, operating phases
<sub>Source: V1_FOUNDATION.md, lines 1–126</sub>

## STUDENT ACCOMMODATION REGISTRY AND RENTAL MANAGEMENT PLATFORM

### 1. Executive Summary

#### 1.1 Project Description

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

#### 1.2 Primary Objectives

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

### 2. Operating Model

The platform will initially operate through a centrally coordinated registration process, followed by a partially self-service digital system.

#### Phase A: Physical Accommodation Documentation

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

#### Phase B: Landlord Registration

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

#### Phase C: Existing Student Enrolment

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

#### Phase D: Digital Platform Operations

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

---

## System objectives
<sub>Source: student-accommodation-platform-v1-architecture.md, lines 1–31</sub>

## Student Accommodation Registry and Rental Management Platform

### V1 Technical, Financial, Operational and Risk Architecture

**Document status:** Proposed V1 baseline

**Purpose:** Establish the technical stack, system architecture, data structure, financial controls, operational procedures, risk scenarios and legal considerations before implementation.

**Product scope:** Web platform, installable Progressive Web App (PWA), and Android hybrid application.

---

## Part A — Architectural Decisions

### 1. System objectives

The platform must provide a reliable way to:

1. Register and verify accommodation properties.
2. Identify every individual room within a registered property.
3. Record existing occupants and their tenancy information.
4. Make verified accommodation discoverable to students.
5. Manage enquiries, reservations, rental payments and renewals.
6. Register landlords, property managers and agents.
7. Control and record agreed agent commissions.
8. Preserve evidence and history when tenancy or allocation disputes arise.
9. Provide administrators and authorised SUG representatives with operational tools.
10. Maintain reliable financial records and reconcile payment-provider transactions.

The platform must not assume that a property is legitimate simply because someone submits it, that a person is a landlord because they claim to be one, or that an occupant has no rights because a landlord refuses to acknowledge them.
