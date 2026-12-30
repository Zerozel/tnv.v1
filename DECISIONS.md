# Decisions and conflict resolutions

The source documents disagreed in places. These are **proposed** resolutions; the owner should confirm or change them.

| # | Topic | Resolution |
|---|---|---|
| D1 | Stack | React + TypeScript + Vite, NestJS (Fastify), PostgreSQL, Prisma, Redis/BullMQ, R2, Paystack. Replaces the earlier Next.js / Drizzle / Express options. |
| D2 | Architecture | Modular monolith. No microservices. |
| D3 | Sessions | Short-lived access tokens, rotating refresh tokens, Argon2id, secure cookies. |
| D4 | Name | Display name "The Nexa Verse"; code identifier `nexaverse`. |
| D5 | Identity | Nexa Verse is the parent. Accommodation is one product inside it. |
| D6 | Roles | STUDENT, LANDLORD, PROPERTY_MANAGER, SERVICE_PROVIDER, AGENT, ADMIN, FINANCE_ADMIN, SUG_REPRESENTATIVE, SUPER_ADMIN. A user can hold several. "Property contributor" is a permission, not a role. |
| D7 | Renewal | The occupancy continues; each renewal adds a new linked tenancy period. Nothing is overwritten. |
| D8 | Room status | Keep occupancy status, verification status and listing visibility as separate fields. |
| D9 | Booking names | `bookings` = accommodation. `service_requests` = services. Never share a table. |
| D10 | Service request status | Backend: REQUESTED, IN_DISCUSSION, ACCEPTED, CONFIRMED, COMPLETED, CANCELLED, REJECTED, DISPUTED. UI labels: REQUESTED = Pending, REJECTED = Declined, CONFIRMED = In Progress. |
| D11 | Provider status | DRAFT, SUBMITTED, PENDING_VERIFICATION (shown "Under Review"), MORE_INFO_REQUIRED, VERIFIED (shown "Approved"), REJECTED, SUSPENDED, INACTIVE. |
| D12 | Money | Rent goes through Paystack. Service and goods payments happen off-platform and never enter the rent ledger. |
| D13 | Build order | Accommodation core first (occupancy before payments), then services, marketplace and public site. |

## Additions needed in the data model
The source entity lists cover accommodation only. Also model: `provider_profiles`, `service_categories`, `services`, `portfolio_items`, `provider_verifications`, `provider_payment_details` (encrypted), `service_requests`, `analytics_events`, `marketplace_listings`, `announcements`, `reports`.
