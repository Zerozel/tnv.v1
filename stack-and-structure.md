# Stack, system shape, backend modules

**Read when:** scaffolding or adding a module. Check [DECISIONS](../00-start/DECISIONS.md) for conflicts.

---

## Selected stack and architecture
<sub>Source: student-accommodation-platform-v1-architecture.md, lines 32–137</sub>

### 2. Recommended technology stack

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

#### Why this stack?

**React + Vite:** The same frontend can be deployed as a website, installed as a PWA and packaged into an Android application through Capacitor. This avoids building three separate user interfaces.

**NestJS:** It provides a structured backend with modules, dependency injection, validation, authentication guards and clear separation of business logic.

**PostgreSQL:** The system has relational data that must remain consistent. A room cannot have two conflicting active occupancies, a payment must belong to a transaction, and a tenancy must relate to an actual room.

**Prisma:** It provides a structured way to define database models, manage schema migrations and interact with PostgreSQL.

**Cloudflare R2:** Property photographs and videos can grow substantially. They should not be stored directly inside PostgreSQL.

**Railway:** Provides a straightforward deployment environment for the backend and managed database components. Database backups and restoration procedures must be configured independently and tested.

> **Important:** These are the recommended V1 choices, not a requirement to use every optional component from the first day. Redis can initially support background jobs and rate limiting; it should not become a second source of truth for occupancy or payments.

### 3. Overall system architecture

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

---

## Backend modules
<sub>Source: student-accommodation-platform-v1-architecture.md, lines 303–360</sub>

## Part C — Backend Engineering

### 7. Backend module structure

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

---

## Background reasoning (stack choices here are superseded: see DECISIONS)
<sub>Source: rough.md, lines 1–85</sub>

3. Recommended Technical Architecture
I would recommend a modular monolith with a relational database, rather than starting with microservices.

You have multiple interconnected business processes, but they need strong consistency. Splitting payments, bookings, occupancy and property management into separate services immediately would introduce unnecessary distributed-system complexity.

A modular monolith allows independent modules while retaining database transactions across critical operations.
Proposed architecture
Client Applications

Student · Landlord · Agent · SUG · Administration

Backend API and Authentication

Access control · Validation · Rate limiting · Business rules

Property module


Identity module


Occupancy module


Booking module


Payment module


Commission module


Verification module


Audit module



PostgreSQL Database

Relational integrity · Transactions · Constraints · Financial ledger

Object Storage

Photos, videos and private documents


Payment Provider

Collections, verification and settlements



External integrations communicate through controlled backend interfaces.

Suggested technology choices
Layer	Recommendation
Frontend	React / Next.js
Backend	Node.js with NestJS or structured Express
Database	PostgreSQL
ORM	Prisma or Drizzle
Authentication	Secure server-managed sessions or established authentication provider
Media storage	Cloudflare R2 or equivalent
Payments	Nigerian payment provider with suitable settlement capabilities
Hosting	Railway, Render or equivalent
Monitoring	Sentry and structured application logs
Source control	GitHub
Automated testing	Vitest/Jest, Playwright and API integration tests
The exact stack is open to discussion. The important part is preserving the architectural constraints regardless of framework.
One particularly important database recommendation
Keep the following as distinct concepts:
- properties: physical accommodation.
- rooms: individual rentable spaces.
- occupancies: the relationship between a student and a room over a defined period.
- tenancy_agreements: the agreed rental terms.
- transactions: individual payment attempts and their verified outcomes.
- ledger_entries: financial movements.
- bookings: temporary requests and confirmed allocations.
Do not combine these into one giant property or student table.

A student can occupy multiple rooms over their lifetime. A room can have many occupants over time. A landlord can own or manage multiple properties. A property can have multiple rooms with different rental prices.

These relationships must be represented explicitly.
