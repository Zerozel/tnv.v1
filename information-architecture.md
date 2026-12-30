# Pages and navigation

**Read when:** adding routes or navigation. Check [DECISIONS](../00-start/DECISIONS.md) for conflicts.

---

## Information architecture
<sub>Source: nexa-verse-frontend-ui-ux-specification.md, lines 178–277</sub>

## Part 3 — Information Architecture

The platform should be organised into these main areas.

### 3.1 Public website

1. Main Nexa Verse homepage.
2. About the Nexa Verse.
3. Our Mission.
4. Explore Services.
5. Service Categories.
6. Service Provider Profile.
7. Find Accommodation.
8. Accommodation Details.
9. Marketplace.
10. Marketplace Listing Details.
11. Become a Provider.
12. Help Centre.
13. Contact.
14. Privacy Policy.
15. Terms of Service.

### 3.2 Authentication

1. Sign in.
2. Create account.
3. Forgot password.
4. Reset password.
5. Email/phone verification, depending on the existing authentication architecture.
6. Account setup.
7. Account profile.
8. Role/profile selection.

### 3.3 User dashboard

1. Overview.
2. My Profile.
3. My Service Requests.
4. My Bookings.
5. Saved Services.
6. Saved Accommodation.
7. My Marketplace Activity.
8. Notifications.
9. Account Settings.

### 3.4 Service provider dashboard

1. Provider Overview.
2. Provider Profile.
3. Services Management.
4. Portfolio Management.
5. Service Requests.
6. Request Details.
7. Availability.
8. Bank Details.
9. Performance Analytics.
10. Reviews and Reputation, if supported.
11. Provider Settings.

### 3.5 Accommodation experience

The existing accommodation product should remain its own product experience inside the Nexa Verse.

**Required views, subject to the existing implementation:**

1. Accommodation landing page.
2. Search results.
3. Filters.
4. Property details.
5. Room details.
6. Booking/request flow.
7. Booking status.
8. Tenant dashboard.
9. Landlord dashboard.
10. Property management.
11. Room management.
12. Occupancy information.
13. Payment history.
14. Support/dispute views.

> Do not redesign or remove existing working accommodation features without first inspecting the repository.

### 3.6 Administration

1. Admin overview.
2. User management.
3. Provider applications.
4. Provider verification.
5. Provider profiles.
6. Service category management.
7. Service requests overview.
8. Marketplace listing moderation.
9. Accommodation administration.
10. Announcements and featured content.
11. Reports and analytics.
12. Audit logs.
13. Platform settings.

---

---

## Navigation and landing pages
<sub>Source: nexaverse-accommodation-consolidated-architecture.md, lines 165–252</sub>

### 3. Product Navigation and User Experience

#### 3.1 The main landing page must represent Nexaverse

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

#### 3.2 Separate accommodation landing page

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

#### 3.3 Application navigation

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

---

## Accommodation interfaces by role
<sub>Source: student-accommodation-platform-v1-architecture.md, lines 138–204</sub>

## Part B — Frontend and Application Delivery

### 4. Frontend structure

Use one React application with separate interfaces and role-based navigation.

#### Student interface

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

#### Landlord interface

- Property registration.
- Room inventory.
- Availability management.
- Approved rental prices.
- Occupant records.
- Tenancy and renewal history.
- Rental payment records.
- Property verification status.

#### Agent interface

- Agent registration and verification.
- Authorised property listings.
- Referral tracking.
- Successful rental referrals.
- Commission records.
- Commission payment status.

#### Administrator interface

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

#### SUG interface

The SUG should have a separate, limited permission scope.

It may be authorised to:

- Assist with physical property documentation.
- Submit student registration records.
- Witness or acknowledge registration activities.
- View approved accommodation reports.
- Escalate complaints and disputes.

It should not automatically have unrestricted access to financial records, sensitive student documents or administrative controls.
