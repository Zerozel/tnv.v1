# Consolidated Product and Engineering Architecture

## Student Accommodation Platform with Nexaverse Service and Opportunity Marketplace

**Document type:** Product architecture, technical specification and AI implementation instructions

**Version:** V1 foundation

**Development approach:** Inspect existing system → establish core platform → integrate Nexaverse → test unified experience.

---

## 1. Product Vision

### 1.1 The bigger idea

This project brings together two related but distinct ideas.

The first is a student accommodation platform that organises accommodation discovery, landlord registration, room allocation, tenancy records and rental management.

The second is Nexaverse, an opportunity network designed to connect people with skills to individuals and organisations that need those skills.

The opportunity network is the additional concept being introduced into the existing accommodation platform.

The reasoning is straightforward:

A large percentage of students live off campus. They will have a reason to visit the platform when searching for accommodation, managing their tenancy, checking rental information or interacting with landlords.

Landlords will also have a reason to participate.

This creates an opportunity to establish a platform with an existing community rather than starting a new service marketplace and independently struggling to attract users.

The intention is to use that existing community to make skills, services and opportunities more accessible.

The accommodation platform creates the initial distribution channel. Nexaverse creates additional value from the community already present on that platform.

### 1.2 The problem Nexaverse addresses

There are people with practical skills who struggle to find consistent customers and income opportunities.

There are also students, landlords and other members of the community who need services but do not know where to find reliable people to provide them.

Examples include:

- Electrical technicians.
- Plumbers.
- Electricians.
- Phone and computer repair technicians.
- Graphic designers.
- Photographers.
- Tailors and fashion designers.
- Cleaners.
- Painters.
- Carpenters.
- Caterers.
- Tutors.
- Mechanics.
- Other skilled service providers.

The problem is not necessarily the absence of skilled people or demand. It is the friction between them.

Nexaverse aims to reduce that friction by making it easier to discover skilled people, understand what they offer, inspect their work and contact or book them.

The long-term vision is broader than a list of technicians. It is a system through which skills can meet real demand and create sustainable opportunities.

---

## 2. Product Structure

The platform should have three principal product areas.

### 2.1 Core Accommodation Platform

This is the existing product being inspected and developed.

Its responsibilities include:

- Student registration.
- Landlord registration.
- Property documentation.
- Property and room identification.
- Accommodation discovery.
- Existing occupant registration.
- Room availability.
- Booking and rental management.
- Tenancy records.
- Payments and renewals.
- Property verification.
- Dispute management.
- Administrative and SUG operations.

The accommodation platform must remain fully usable independently of Nexaverse.

### 2.2 Nexaverse Service Marketplace

This is the primary new addition.

It enables individuals to register as service providers, build basic professional profiles and make their services discoverable to students, landlords and other users.

**Users can:**

- Browse services.
- Search by service category.
- Filter by location and other basic criteria.
- View service providers.
- Inspect portfolios and experience.
- View provider profiles.
- Submit service booking requests.
- Contact providers through the platform's approved contact methods.
- View booking status.

**Service providers can:**

- Register.
- Verify their identity.
- Link their location.
- Create service profiles.
- Add multiple services.
- Upload portfolio images.
- Describe their experience.
- Provide contact information.
- Receive booking requests.
- Track profile views and booking activity.

This is the primary focus of the Nexaverse integration in V1.

### 2.3 General Marketplace

A lightweight marketplace area should exist as a separate module.

It is intended for basic listings of products or items offered by members of the community.

For V1, it should be deliberately simple:

- Product or item name.
- Description.
- Images.
- Price.
- Seller information.
- Location.
- Availability.
- Contact or enquiry action.

It should not become a complex e-commerce system.

Do not implement shopping carts, inventory automation, delivery logistics, complex checkout or multi-vendor payment settlement in V1.

### 2.4 Administrator Announcements and Featured Listings

The platform should also support a small administrative marketplace or notice area.

This allows authorised administrators to publish:

- Featured items.
- Community announcements.
- Opportunities.
- Sponsored listings.
- Important notices.
- Approved service or product promotions.

These are administrator-managed posts, not a separate complicated marketplace engine.

---

## 3. Product Navigation and User Experience

### 3.1 The main landing page must represent Nexaverse

> **This is a critical design requirement.**

The main landing page must not open with accommodation booking, lodge search or home services as its central identity.

It must introduce Nexaverse as the broader platform for discovering skills, services and opportunities.

The landing page should explain:

- What Nexaverse is.
- The problem it addresses.
- How it connects people who have skills with people who need those skills.
- How users can discover services.
- How skilled people can register and create portfolios.
- How the platform supports the community.

**Suggested headline:**

> Skills meet opportunity.

**Suggested supporting text:**

> Discover skilled people, access useful services and create opportunities within your community.

**Suggested primary actions:**

- Explore Services.
- Register as a Service Provider.
- Sign In.

Accommodation should be accessible through a separate navigation entry. For example:

- Nexaverse.
- Explore Services.
- Accommodation.
- Marketplace.
- Opportunities.
- Sign In.

The accommodation entry should take users into the dedicated accommodation experience.

### 3.2 Separate accommodation landing page

The accommodation product should have its own landing page and contextual experience.

This page can be built as a separate frontend route or page group.

Its identity should focus on:

- Finding accommodation.
- Viewing verified property information.
- Comparing rental prices.
- Managing existing accommodation.
- Registering as a landlord.
- Accessing tenancy and rental services.

The accommodation landing page must not dictate the identity of the Nexaverse homepage.

The two experiences should share the same account and application infrastructure where appropriate.

### 3.3 Application navigation

After authentication, provide a clear navigation system.

**Suggested primary navigation:**

| Navigation | Purpose |
|---|---|
| Home | Nexaverse overview and relevant activity |
| Services | Discover service providers |
| Accommodation | Find or manage accommodation |
| Marketplace | Browse basic product listings |
| My Activity | Manage service requests, bookings and accommodation |
| Profile | Manage account and personal details |

For mobile, use a compact bottom navigation with the most frequently used areas.

The service discovery action should be prominent.

For example, a button labelled **Find a Technician**, **Find a Service** or **Get a Service** should be visually more prominent than the accommodation booking action when users are inside the Nexaverse service experience.

Accommodation remains an important product function, but it is not the primary identity of Nexaverse.

---

## 4. User Roles and Account Architecture

### 4.1 Shared identity system

Do not create entirely separate accounts for the accommodation platform and Nexaverse.

Use one central user account system.

A student who already has an account should be able to register as a service provider without creating another account.

A landlord should also be able to discover services or register as a service provider if they have skills to offer.

A person may hold multiple roles.

**Proposed roles:**

- `STUDENT`
- `LANDLORD`
- `PROPERTY_MANAGER`
- `SERVICE_PROVIDER`
- `AGENT`
- `ADMIN`
- `SUG_REPRESENTATIVE`
- `SUPER_ADMIN`

These roles should be permission-based rather than mutually exclusive account types.

### 4.2 Identity versus service-provider profile

A user account and a service-provider profile must be separate records.

The user account represents the individual.

The service-provider profile represents their professional or service identity.

This distinction allows one user to maintain a normal student or landlord account while also offering services.

**A service-provider profile should contain:**

- Provider ID.
- User ID.
- Display name.
- Profile photograph.
- Short professional description.
- Location.
- Verification status.
- Contact preferences.
- Experience summary.
- Profile visibility.
- Registration date.

A user must not have to register as a service provider just to browse services.

---

## 5. Service Provider Registration

### 5.1 Entry point

Service-provider registration should be easily accessible from the main platform.

Possible entry points:

- **Register as a Service Provider** on the Nexaverse homepage.
- **Become a Provider** in the Services section.
- **Become a Provider** in the user's account dashboard.

The registration process should be separate from ordinary student registration.

However, it must reuse the existing authenticated user account.

### 5.2 Registration workflow

#### Step 1 — Start registration

The user selects **Become a Service Provider**.

If they are not authenticated, they are asked to sign in or create an account.

#### Step 2 — Identity verification

Collect the necessary identity information.

For the initial campus-focused implementation, the user uploads or submits their school ID card through a private verification process.

Capture:

- Student identification details.
- Institution.
- Verification status.
- Reviewer.
- Verification date.
- Verification outcome.

Do not expose uploaded identity documents on public profiles.

Do not treat possession of a school ID as proof of technical competence. It verifies the identity or institutional association being claimed, not the quality of the service.

#### Step 3 — Location registration

The provider identifies where they operate or are based.

Capture:

- State.
- City or campus.
- Area or neighbourhood.
- Optional street or address details.
- GPS coordinates, if the provider chooses to share them.
- Service coverage area.

The platform should allow manual location selection.

GPS should be optional rather than a requirement for completing registration.

Do not publicly expose a provider's exact residential address by default.

#### Step 4 — Service registration

The provider selects one or more service categories. Examples:

- Electrical services.
- Plumbing.
- Phone repairs.
- Laptop and computer repairs.
- Graphic design.
- Photography.
- Fashion and tailoring.
- Cleaning.
- Carpentry.
- Tutoring.

The system should support multiple services under one provider profile.

Each service record should include:

- Service name.
- Category.
- Description.
- Optional price or price range.
- Service availability.
- Service coverage area.
- Relevant experience.
- Portfolio media.

#### Step 5 — Portfolio

Allow the provider to upload:

- Images of completed work.
- Work samples.
- Relevant project descriptions.
- Experience.
- Certifications, where applicable.
- References, where appropriate.

A portfolio is important because users should have some basis for assessing a provider beyond their name and category.

#### Step 6 — Review and publication

The provider submits the profile.

An administrator reviews the identity and any required information.

The profile can move through these statuses:

- `DRAFT`
- `SUBMITTED`
- `PENDING_VERIFICATION`
- `VERIFIED`
- `REJECTED`
- `SUSPENDED`
- `INACTIVE`

Only approved profiles should receive a verified indicator.

---

## 6. Service Discovery and Booking

### 6.1 Service marketplace homepage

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

### 6.2 Provider cards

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

### 6.3 Provider profile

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

### 6.4 Search and filters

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

### 6.5 Booking workflow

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

## 7. Service Payment Architecture — Manual V1

### 7.1 No platform payment gateway for services initially

Unlike accommodation rental payments, service transactions will initially happen manually between the customer and the service provider.

The platform will facilitate discovery and booking but will not collect or hold service-payment funds.

This is an intentional V1 scope decision.

### 7.2 Provider payment details

Service providers may add:

- Bank name.
- Account name.
- Account number.
- Optional payment instructions.

The account details should be stored privately.

They should not appear publicly on the provider's profile.

### 7.3 Payment information flow

**Suggested process:**

1. Student selects a provider.
2. Student submits a service request.
3. Provider accepts the request.
4. The parties agree on the service price.
5. The provider's payment instructions become accessible to the requester.
6. The customer pays the provider directly.
7. The provider and customer handle payment confirmation.
8. The service is completed.
9. The booking can be marked completed.

The platform should clearly state:

> Payments for services are made directly to the service provider. Nexaverse does not collect or hold these service payments in V1.

The platform should not automatically mark a service as paid merely because the customer clicks a confirmation button.

Allow parties to report payment or completion disputes.

### 7.4 Payment safety

- Show payment details only to authorised parties associated with an accepted booking.
- Do not expose bank account numbers in public search results.
- Require providers to confirm their payment information.
- Warn users to confirm payment details directly with the provider.
- Record changes to bank details.
- Provide a report button for suspected fraud.
- Do not claim that manual transfers have been verified by the platform.

The platform's responsibility in V1 is to facilitate a trustworthy discovery and booking process, not to guarantee off-platform financial transactions.

---

## 8. Service Provider Dashboard

The service-provider dashboard should remain simple.

Its purpose is to help providers understand whether their profiles and services are attracting attention and generating opportunities.

### Dashboard overview

Display:

- Profile views today.
- Profile views this week.
- Service clicks today.
- Booking requests today.
- Total booking requests.
- Accepted bookings.
- Completed bookings.
- Pending requests.

### Example dashboard

```text
MY SERVICE DASHBOARD

Profile views today          24
Service clicks today         13
Booking requests today        4
Accepted bookings             2
Completed bookings            8

RECENT REQUESTS

Electrical repair
Status: Pending

Laptop repair
Status: Accepted

Lighting installation
Status: Completed
```

These numbers should be based on recorded events, not fabricated frontend counters.

### Analytics implementation

Record events such as:

- `PROVIDER_PROFILE_VIEWED`
- `SERVICE_VIEWED`
- `BOOKING_REQUESTED`
- `BOOKING_ACCEPTED`
- `BOOKING_REJECTED`
- `BOOKING_COMPLETED`

Each event should contain:

- Event ID.
- Provider ID.
- Service ID, where relevant.
- User ID, where appropriate.
- Event type.
- Timestamp.
- Source page.
- Session identifier, where appropriate.

Prevent obvious duplicate view inflation through reasonable session-based deduplication and rate limiting.

Do not expose private browsing histories or unnecessary personal information to providers.

---

## 9. General Marketplace

The general marketplace is a separate, low-priority module.

Its purpose is to allow members of the community to list simple products or items.

### V1 functions

- Create a listing.
- Upload images.
- Enter item name.
- Enter description.
- Enter price.
- Enter location.
- Set availability.
- View listings.
- Filter listings.
- Contact the seller.

### Listing statuses

- `DRAFT`
- `PENDING_APPROVAL`
- `ACTIVE`
- `SOLD`
- `SUSPENDED`
- `EXPIRED`

### V1 exclusions

Do not implement:

- Shopping carts.
- Complex checkout.
- Shipping integrations.
- Automatic delivery tracking.
- Multi-vendor settlements.
- Product inventory management.
- Complex order fulfilment.

The marketplace should be a simple directory of items and sellers.

---

## 10. Administrator Management

The administrator dashboard must manage both the accommodation platform and Nexaverse.

However, the two areas should have separate operational sections and permissions.

### Accommodation administration

- Property registration.
- Landlord verification.
- Room management.
- Existing occupant registration.
- Occupancy disputes.
- Rental and tenancy records.
- Payment monitoring.
- Agent management.

### Nexaverse administration

- Service-provider applications.
- Identity verification.
- Provider profile approval.
- Service categories.
- Portfolio moderation.
- Service reports.
- Booking complaints.
- Provider suspension.
- Marketplace listing moderation.
- Featured listings and announcements.

### Service category management

Administrators should be able to create, edit, activate and deactivate service categories.

Categories should not be hardcoded throughout the frontend.

### Verification rules

An administrator should be able to:

- Review submitted identity documents.
- Approve or reject a provider.
- Request a

*[Source text ends here. The rest of this section was not included.]*
