# Administration and Student Union

**Read when:** building admin or SUG tools. Check [DECISIONS](../00-start/DECISIONS.md) for conflicts.

---

## Module 07
<sub>Source: V1_FOUNDATION.md, lines 231–251</sub>

#### Module 07: Administration and Student Union Management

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

---

## Administrator management
<sub>Source: nexaverse-accommodation-consolidated-architecture.md, lines 723–767</sub>

### 10. Administrator Management

The administrator dashboard must manage both the accommodation platform and Nexaverse.

However, the two areas should have separate operational sections and permissions.

#### Accommodation administration

- Property registration.
- Landlord verification.
- Room management.
- Existing occupant registration.
- Occupancy disputes.
- Rental and tenancy records.
- Payment monitoring.
- Agent management.

#### Nexaverse administration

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

#### Service category management

Administrators should be able to create, edit, activate and deactivate service categories.

Categories should not be hardcoded throughout the frontend.

#### Verification rules

An administrator should be able to:

- Review submitted identity documents.
- Approve or reject a provider.
- Request a

> ⚠️ **GAP:** the supplied source stops here. Do not invent the rest; see [OPEN-QUESTIONS](../07-open/OPEN-QUESTIONS.md).
