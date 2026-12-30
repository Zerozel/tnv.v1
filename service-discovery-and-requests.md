# Service search and requests

**Read when:** building the service directory or request flow. Check [DECISIONS](../00-start/DECISIONS.md) for conflicts.

---

## Discovery and booking
<sub>Source: nexaverse-accommodation-consolidated-architecture.md, lines 431–547</sub>

### 6. Service Discovery and Booking

#### 6.1 Service marketplace homepage

The service section should be a simple service directory.

It should not depend on an advanced recommendation algorithm.

The primary interface should contain:

- Search bar.
- Service categories.
- Popular services.
- Nearby providers, where location is available.
- Recently added providers.
- Basic filters.
- Provider cards.

**Example:**

A student opens the platform and selects **Services**. They see:

- Electricians.
- Plumbers.
- Phone repairs.
- Computer repairs.
- Cleaning.
- Photography.
- Graphic design.
- Other services.

The student selects **Electricians** and sees registered providers.

#### 6.2 Provider cards

Each card should display:

- Profile image.
- Provider name.
- Service category.
- General location.
- Verification indicator.
- Short experience description.
- Portfolio preview.
- **View Profile** action.
- **Book Service** action.

Do not overload cards with unnecessary information.

#### 6.3 Provider profile

Each provider should have a public profile page containing:

- Name.
- Profile photograph.
- Verification status.
- General location.
- Services offered.
- Experience.
- Description.
- Portfolio.
- Service availability.
- Optional pricing information.
- Booking action.

#### 6.4 Search and filters

V1 filtering should be straightforward.

Support:

- Service category.
- Location or area.
- Provider verification status.
- Availability.
- Optional price range.

Search can initially use PostgreSQL text search and ordinary database queries.

Do not implement vector databases, AI matching, machine-learning ranking or a recommendation engine as part of this V1 scope.

Search results should be predictable and understandable.

#### 6.5 Booking workflow

The main action should be service booking or service request.

**Suggested workflow:**

1. User views a provider profile.
2. User selects **Book Service**.
3. User enters the service required.
4. User describes the problem or job.
5. User provides their location.
6. User selects a preferred date or time, if relevant.
7. User submits the request.
8. Provider receives the request.
9. Provider accepts, rejects or requests clarification.
10. Both parties can view the booking status.

**Booking statuses:**

- `REQUESTED`
- `ACCEPTED`
- `REJECTED`
- `IN_DISCUSSION`
- `CONFIRMED`
- `COMPLETED`
- `CANCELLED`
- `DISPUTED`

A booking request is not proof that the service has been delivered.

A completed booking should ideally require confirmation from the parties or an authorised resolution process.

---
