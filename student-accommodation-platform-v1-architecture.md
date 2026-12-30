# Student Accommodation Registry and Rental Management Platform

## V1 Technical, Financial, Operational and Risk Architecture

**Document status:** Proposed V1 baseline

**Purpose:** Establish the technical stack, system architecture, data structure, financial controls, operational procedures, risk scenarios and legal considerations before implementation.

**Product scope:** Web platform, installable Progressive Web App (PWA), and Android hybrid application.

---

# Part A — Architectural Decisions

## 1. System objectives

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

## 2. Recommended technology stack

The following is the proposed V1 stack. It deliberately avoids microservices and unnecessary infrastructure.

| Layer | Selected technology | Responsibility |
|---|---|---|
| Frontend | React + TypeScript | User interfaces |
| Build tool | Vite | Frontend build and development |
| Styling | Tailwind CSS | Responsive styling |
| UI components | shadcn/ui | Consistent interface components |
| Navigation | React Router | Application routing |
| Server-state management | TanStack Query | API data fetching and caching |
| Forms | React Hook Form + Zod | Form handling and validation |
| Web application | PWA | Installable website |
| Android application | Capacitor | Hybrid Android wrapper |
| Backend | NestJS + TypeScript | Application API and business logic |
| Backend HTTP adapter | Fastify | HTTP request handling |
| API format | REST + OpenAPI | Communication between frontend and backend |
| Database | PostgreSQL | Persistent application data |
| ORM | Prisma | Database access and migrations |
| Background jobs | Redis + BullMQ | Notifications, processing and scheduled tasks |
| File storage | Cloudflare R2 | Property photos, videos and documents |
| Payments | Paystack | Payment collection and eligible settlement splits |
| DNS and protection | Cloudflare | DNS, TLS, WAF and application protection |
| Frontend hosting | Cloudflare Pages | Web application hosting |
| Backend hosting | Railway | NestJS API deployment |
| Monitoring | Sentry | Frontend and backend error monitoring |
| Source control | GitHub | Version control |
| CI/CD | GitHub Actions | Automated tests and deployment |

### Why this stack?

**React + Vite:** The same frontend can be deployed as a website, installed as a PWA and packaged into an Android application through Capacitor. This avoids building three separate user interfaces.

**NestJS:** It provides a structured backend with modules, dependency injection, validation, authentication guards and clear separation of business logic.

**PostgreSQL:** The system has relational data that must remain consistent. A room cannot have two conflicting active occupancies, a payment must belong to a transaction, and a tenancy must relate to an actual room.

**Prisma:** It provides a structured way to define database models, manage schema migrations and interact with PostgreSQL.

**Cloudflare R2:** Property photographs and videos can grow substantially. They should not be stored directly inside PostgreSQL.

**Railway:** Provides a straightforward deployment environment for the backend and managed database components. Database backups and restoration procedures must be configured independently and tested.

> **Important:** These are the recommended V1 choices, not a requirement to use every optional component from the first day. Redis can initially support background jobs and rate limiting; it should not become a second source of truth for occupancy or payments.

## 3. Overall system architecture

The platform will follow a **modular monolith architecture**.

This means one backend application containing separate functional modules, rather than several independent services communicating over networks.

```text
                  USERS
                    |
       +------------+-------------+
       |            |             |
    STUDENT       LANDLORD      ADMIN/SUG
       |            |             |
       +------------+-------------+
                    |
             FRONTEND CLIENT
          React + TypeScript + Vite
                    |
          +---------+----------+
          |                    |
       WEBSITE              ANDROID
        PWA                 CAPACITOR
          |                    |
          +---------+----------+
                    |
                 HTTPS
                    |
              BACKEND API
             NestJS + Fastify
                    |
    +---------------+------------------+
    |               |                  |
 AUTH MODULE   PROPERTY MODULE    OCCUPANCY MODULE
    |               |                  |
 BOOKING MODULE  PAYMENT MODULE   DISPUTE MODULE
    |               |                  |
 AGENT MODULE   LANDLORD MODULE   ADMIN MODULE
    |               |                  |
    +---------------+------------------+
                    |
              POSTGRESQL
                    |
        +-----------+------------+
        |           |            |
      REDIS      CLOUDFLARE    PAYSTACK
     JOB QUEUE       R2        PAYMENTS
        |
  NOTIFICATIONS
```

The backend is responsible for all important decisions.

- The frontend may display that a room is available, but the backend must confirm availability before accepting a reservation.
- The frontend may display a payment-success screen, but the backend must verify payment with the provider before recording a successful transaction.
- The frontend may allow an administrator to submit a change, but the backend must check their permissions before accepting it.

No important business rule should exist only in the frontend.

---

# Part B — Frontend and Application Delivery

## 4. Frontend structure

Use one React application with separate interfaces and role-based navigation.

### Student interface

- Accommodation discovery.
- Property details and media.
- Room availability.
- Price comparison.
- Enquiries and reservation requests.
- Existing tenancy registration.
- Current accommodation details.
- Payment and renewal history.
- Receipts and notifications.
- Dispute reporting.

### Landlord interface

- Property registration.
- Room inventory.
- Availability management.
- Approved rental prices.
- Occupant records.
- Tenancy and renewal history.
- Rental payment records.
- Property verification status.

### Agent interface

- Agent registration and verification.
- Authorised property listings.
- Referral tracking.
- Successful rental referrals.
- Commission records.
- Commission payment status.

### Administrator interface

- Property documentation.
- Landlord verification.
- Room identification and management.
- Student registration.
- Existing occupant verification.
- Property and room availability.
- Agent registration.
- Payment monitoring.
- Dispute management.
- Audit records.
- Reporting.

### SUG interface

The SUG should have a separate, limited permission scope.

It may be authorised to:

- Assist with physical property documentation.
- Submit student registration records.
- Witness or acknowledge registration activities.
- View approved accommodation reports.
- Escalate complaints and disputes.

It should not automatically have unrestricted access to financial records, sensitive student documents or administrative controls.

## 5. Progressive Web App

The website should be installable without requiring a Play Store download.

Implement:

- Web app manifest.
- Application icons in required sizes.
- Service worker.
- HTTPS.
- Installable application metadata.
- Responsive layouts.
- Appropriate offline fallback screens.

The PWA should allow users to install the platform from supported browsers.

Offline functionality should initially be limited to safe features such as the application shell and previously loaded public information. Do not cache private tenancy documents, payment information or sensitive student records indiscriminately.

## 6. Capacitor Android application

Use Capacitor to package the same React frontend into an Android application.

This provides access to native Android functionality without rebuilding the entire product in Kotlin.

### Required packages

```bash
npm install @capacitor/core
npm install @capacitor/android
npm install @capacitor/app
npm install @capacitor/browser
npm install @capacitor/network
npm install @capacitor/status-bar
npm install @capacitor/splash-screen

npm install -D @capacitor/cli
```

### Initialisation

```bash
npx cap init
```

Configure the application name and a permanent package identifier, for example:

`com.yourorganisation.accommodation`

Use the actual organisation and product identity before publishing. The package identifier should not be casually changed after release.

### Add Android

```bash
npx cap add android
```

### Build and synchronise

```bash
npm run build
npx cap sync android
npx cap open android
```

The build output from Vite is copied into the native Android project.

Use Android Studio to:

- Configure application icons.
- Configure the splash screen.
- Test on physical devices.
- Configure app permissions.
- Configure signing.
- Generate the Android App Bundle (AAB).
- Prepare the Play Store release.

Official implementation guidance: Capacitor installation and Capacitor Android documentation.

### Google Play Store requirements

Before publication, prepare:

- Google Play developer account.
- Android App Bundle.
- Application signing.
- Privacy policy.
- App description and screenshots.
- Data safety declaration.
- Appropriate permissions.
- Target Android API level required at submission time.
- Testing and release review.

Google Play's target API requirements change over time, so check the current policy before every major release (see: Google Play target API policy).

> **Important product recommendation:** Do not publish an Android application that is merely a thin website wrapper with no useful mobile experience. The app should provide a coherent mobile interface, proper navigation, reliable payment handoff, notifications where justified and useful native behaviour.

---

# Part C — Backend Engineering

## 7. Backend module structure

The NestJS backend should be organised around business domains.

```text
backend/
|
+-- src/
|   |
|   +-- auth/
|   +-- users/
|   +-- students/
|   +-- landlords/
|   +-- agents/
|   +-- properties/
|   +-- buildings/
|   +-- rooms/
|   +-- media/
|   +-- verifications/
|   +-- listings/
|   +-- occupancy/
|   +-- tenancy/
|   +-- bookings/
|   +-- payments/
|   +-- ledger/
|   +-- commissions/
|   +-- settlements/
|   +-- disputes/
|   +-- notifications/
|   +-- reports/
|   +-- audit/
|   +-- common/
|   +-- config/
|   |
|   +-- app.module.ts
|   +-- main.ts
|
+-- prisma/
|   +-- schema.prisma
|   +-- migrations/
|
+-- test/
```

Each module owns its business rules and exposes services to other modules.

For example:

- Booking calls the room availability service.
- Payment calls the booking service to validate a reservation.
- Successful payment triggers the tenancy service.
- Tenancy updates the occupancy registry.
- The audit module records important actions.

Do not allow one module to directly modify another module's internal data without going through its service or a controlled database transaction.

## 8. Authentication and permissions

Use role-based access control (RBAC).

### Proposed roles

- `STUDENT`
- `LANDLORD`
- `PROPERTY_MANAGER`
- `AGENT`
- `ADMIN`
- `SUG_REPRESENTATIVE`
- `SUPER_ADMIN`

A user may have more than one authorised role, but permissions must be checked on each protected action.

### Authentication requirements

- Secure password hashing using Argon2id.
- Short-lived access tokens.
- Rotating refresh tokens.
- Email or phone verification.
- Password reset with expiring tokens.
- Rate limiting on login and OTP endpoints.
- Multi-factor authentication for privileged administrators.
- Session revocation.
- Secure cookie handling where applicable.

### Critical access-control rule

- A landlord must not be able to view another landlord's property records.
- An agent must not edit a property unless authorised.
- A student must not access another student's tenancy documents.
- An SUG representative must not approve financial settlements merely because they can access the administrative interface.

Every sensitive operation must validate both the user's role and their relationship to the specific record.

---

# Part D — Database Design

## 9. Database architecture

PostgreSQL is the primary source of truth.

The database must preserve relationships and historical records. It should not be designed as a collection of unrelated forms.

### Core entities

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

## 10. Property and room identification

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

### Proposed identification hierarchy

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

### Example human-readable identifiers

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

### Internal IDs

Use UUIDs as immutable primary keys.

Human-readable codes should be unique, stable references for field teams, reports and printed registration forms.

Do not use room names, landlord names or addresses as primary keys.

### Room identity rules

1. Every room must belong to exactly one registered property.
2. Every room must have a unique identity within that property.
3. A room must not be listed as available while it has an active confirmed occupancy.
4. A room's physical identity must not change when its landlord changes.
5. A room's price may change, but its historical price records must remain.
6. A room must not be deleted merely because a tenancy ends.
7. A room under dispute must not be presented as freely available.
8. Shared occupancy must be explicitly supported rather than accidentally created.

### Property records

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

### Room records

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

### Property status

Suggested statuses:

- `DRAFT`
- `PENDING_VERIFICATION`
- `VERIFIED`
- `ACTIVE`
- `SUSPENDED`
- `DISPUTED`
- `INACTIVE`

### Room status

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

# Part E — Occupancy and Tenancy Records

## 11. Existing occupant registration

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

### Occupancy statuses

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

## 12. Tenancy history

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

# Part F — Financial Architecture

## 13. Financial design principles

This is the highest-risk part of the project.

The platform must not become an informal bank, wallet operator or unregulated escrow service.

The proposed V1 financial model is:

- Landlords determine and approve rent.
- The platform calculates any disclosed, agreed pl

*[Source text ends here. The rest of this section was not included.]*
