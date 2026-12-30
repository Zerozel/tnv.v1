# Accounts, roles, permissions

**Read when:** touching login, sessions or any protected endpoint. Check [DECISIONS](../00-start/DECISIONS.md) for conflicts.

---

## Shared identity and provider profile
<sub>Source: nexaverse-accommodation-consolidated-architecture.md, lines 253–307</sub>

### 4. User Roles and Account Architecture

#### 4.1 Shared identity system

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

#### 4.2 Identity versus service-provider profile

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

---

## Roles and authentication
<sub>Source: student-accommodation-platform-v1-architecture.md, lines 361–399</sub>

### 8. Authentication and permissions

Use role-based access control (RBAC).

#### Proposed roles

- `STUDENT`
- `LANDLORD`
- `PROPERTY_MANAGER`
- `AGENT`
- `ADMIN`
- `SUG_REPRESENTATIVE`
- `SUPER_ADMIN`

A user may have more than one authorised role, but permissions must be checked on each protected action.

#### Authentication requirements

- Secure password hashing using Argon2id.
- Short-lived access tokens.
- Rotating refresh tokens.
- Email or phone verification.
- Password reset with expiring tokens.
- Rate limiting on login and OTP endpoints.
- Multi-factor authentication for privileged administrators.
- Session revocation.
- Secure cookie handling where applicable.

#### Critical access-control rule

- A landlord must not be able to view another landlord's property records.
- An agent must not edit a property unless authorised.
- A student must not access another student's tenancy documents.
- An SUG representative must not approve financial settlements merely because they can access the administrative interface.

Every sensitive operation must validate both the user's role and their relationship to the specific record.

---

---

## Access control requirements
<sub>Source: ENGINEERING_SECURITY_AND_INTEGRITY_SPECIFICATION.md, lines 307–369</sub>

### 4. Authentication and Access Control

#### 4.1 Role-Based Access Control

Use explicit permissions for:

- Student.
- Landlord.
- Property manager.
- Agent.
- Property contributor.
- Student union representative.
- Platform administrator.
- Financial administrator.

Do not give every administrator unrestricted access.

#### 4.2 Separation of Duties

Where practical, separate:

- Property verification.
- Financial reconciliation.
- Refund approval.
- Commission policy modification.
- User suspension.
- Dispute resolution.

Sensitive actions should require additional approval or independent review.

A person should not be able to create a fraudulent financial transaction, approve it and erase the evidence using one account.

#### 4.3 Authentication Requirements

Implement:

- Secure password hashing using an established modern algorithm.
- Email or phone verification where appropriate.
- Secure password recovery.
- Session expiration.
- Secure session invalidation.
- Rate limiting on login attempts.
- Protection against credential stuffing.
- Multi-factor authentication for privileged accounts.

#### 4.4 Object-Level Authorisation

A student must only access their own tenancy and payment records.

A landlord must only access properties and records they are authorised to manage.

An agent must not access private student information simply because they submitted a property.

Student union representatives must only access data within their assigned responsibilities.

Administrators must be subject to permission checks too.

Every backend endpoint that reads or modifies a specific record must verify whether the requesting user is authorised to access that particular record.

Never rely on a frontend route guard as the only protection.

---
