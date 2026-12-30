# Service provider registration and dashboard

**Read when:** building provider onboarding, verification or analytics. Check [DECISIONS](../00-start/DECISIONS.md) for conflicts.

---

## Registration
<sub>Source: nexaverse-accommodation-consolidated-architecture.md, lines 308–430</sub>

### 5. Service Provider Registration

#### 5.1 Entry point

Service-provider registration should be easily accessible from the main platform.

Possible entry points:

- **Register as a Service Provider** on the Nexaverse homepage.
- **Become a Provider** in the Services section.
- **Become a Provider** in the user's account dashboard.

The registration process should be separate from ordinary student registration.

However, it must reuse the existing authenticated user account.

#### 5.2 Registration workflow

##### Step 1 — Start registration

The user selects **Become a Service Provider**.

If they are not authenticated, they are asked to sign in or create an account.

##### Step 2 — Identity verification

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

##### Step 3 — Location registration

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

##### Step 4 — Service registration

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

##### Step 5 — Portfolio

Allow the provider to upload:

- Images of completed work.
- Work samples.
- Relevant project descriptions.
- Experience.
- Certifications, where applicable.
- References, where appropriate.

A portfolio is important because users should have some basis for assessing a provider beyond their name and category.

##### Step 6 — Review and publication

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

---

## Dashboard and analytics
<sub>Source: nexaverse-accommodation-consolidated-architecture.md, lines 607–678</sub>

### 8. Service Provider Dashboard

The service-provider dashboard should remain simple.

Its purpose is to help providers understand whether their profiles and services are attracting attention and generating opportunities.

#### Dashboard overview

Display:

- Profile views today.
- Profile views this week.
- Service clicks today.
- Booking requests today.
- Total booking requests.
- Accepted bookings.
- Completed bookings.
- Pending requests.

#### Example dashboard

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

#### Analytics implementation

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
