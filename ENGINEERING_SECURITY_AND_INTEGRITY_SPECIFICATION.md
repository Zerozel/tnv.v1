# ENGINEERING SECURITY AND INTEGRITY SPECIFICATION

## Mandatory Development Constraints for the Student Accommodation Platform

**Classification:** Critical engineering requirements  
**Applies to:** Backend, frontend, database, payment integrations, administration tools and automated agents.

## 1\. Security-First Development Philosophy

The platform handles:

- Personal identity information.
- Student records.
- Landlord information.
- Property and tenancy agreements.
- Financial transactions.
- Occupancy rights and disputes.

A vulnerability could result in financial loss, fraudulent accommodation allocation, unauthorised changes to tenancy records or exposure of sensitive personal information.

Security must therefore be considered at the database, API, application and operational levels.

The development team must not assume that frontend validation, hidden interface elements or user honesty provide security.

All critical business rules must be enforced by trusted backend services and database constraints.

---

## 2\. Database Integrity and Consistency

### 2.1 Unique Identification

Every major entity must have a stable, unique identifier.

Examples:

- User ID.
- Student ID.
- Landlord ID.
- Property ID.
- Room ID.
- Booking ID.
- Occupancy ID.
- Transaction ID.

Names, phone numbers and email addresses must never be used as primary identifiers.

### 2.2 Referential Integrity

The database must enforce relationships between entities.

Examples:

- A room must belong to an existing property.
- An occupancy must reference an existing student and room.
- A property must reference an existing landlord or authorised management relationship.
- A payment must reference a valid transaction and, where applicable, a booking.
- A commission must reference a qualifying transaction and an eligible agent.

Deleting a user must not silently delete historical financial or tenancy records.

Use appropriate foreign keys and restricted deletion policies.

### 2.3 Duplicate Prevention

The database must prevent:

- Duplicate student accounts for the same verified institutional identity.
- Duplicate landlord identities where identity verification establishes the same person.
- Duplicate property registrations where the same physical property is already registered.
- Duplicate room identifiers within a property.
- Duplicate active occupancy for the same room during overlapping tenancy periods.
- Duplicate processing of the same payment event.

Application-level checks alone are insufficient.

Where supported, enforce critical uniqueness and exclusion rules at the database level.

### 2.4 Room Occupancy Integrity

A room must have an occupancy lifecycle.

Suggested states:

- AVAILABLE
- RESERVED
- OCCUPIED
- PENDING\_VERIFICATION
- DISPUTED
- MAINTENANCE
- UNAVAILABLE

The system must not permit a room to be allocated to a second student while a conflicting active allocation exists.

Booking and occupancy transitions must be atomic.

If two students attempt to reserve the same room simultaneously, only one request should succeed.

Implement appropriate database transactions, locking or equivalent concurrency controls.

Where tenancy dates are used, prevent overlapping active tenancy intervals.

### 2.5 Historical Record Preservation

Occupancy and financial records are historical records.

Do not permanently overwrite:

- Previous rental prices.
- Previous tenancy dates.
- Previous occupants.
- Previous landlord associations.
- Previous room allocations.
- Payment history.
- Commission history.

Use effective dates, status transitions and historical records.

A landlord changing a room's rental price must not alter the price in an existing agreement or historical transaction.

### 2.6 Transactional Consistency

Operations involving multiple related records must use database transactions.

Examples:

- Confirming a booking.
- Activating an occupancy.
- Processing a verified payment.
- Creating a commission entitlement.
- Completing a tenancy renewal.
- Processing a refund.

If one required operation fails, the system must not leave partially updated records.

For example, a successful payment must not result in an occupancy record being created without the corresponding confirmed room allocation and financial transaction reference.

---

## 3\. Payment Security and Financial Integrity

**CRITICAL: Financial operations must be designed independently of ordinary application CRUD operations.**

A payment record is not proof that money was received.

The platform must distinguish between:

- Payment initiated.
- Payment pending.
- Payment successful.
- Payment failed.
- Payment reversed.
- Refund pending.
- Refund completed.
- Settlement pending.
- Settlement completed.

### 3.1 Payment Provider Integration

Use an established payment service provider with appropriate Nigerian regulatory authorisation and supported settlement arrangements.

The platform must not directly store:

- Card numbers.
- Card CVV values.
- Raw banking credentials.
- Payment gateway secret keys in frontend code.

Use hosted checkout or provider-approved payment interfaces.

All payment credentials and API secrets must remain on the server side.

### 3.2 Never Trust Frontend Payment Confirmation

The frontend must never be allowed to declare a transaction successful.

The trusted backend must verify the payment through the payment provider's server-side verification mechanism.

Payment verification should include:

- Transaction reference.
- Amount.
- Currency.
- Payment status.
- Merchant account or receiving account.
- Expected transaction details.
- Booking or payment purpose.

A student must not be able to manipulate a request and pay ₦10,000 while the system records ₦100,000.

### 3.3 Webhook Security

Payment webhooks are a major attack surface.

Mandatory controls:

- Verify provider webhook signatures.
- Use the provider's documented signature-validation process.
- Reject invalid signatures.
- Validate the event structure.
- Check event and transaction references.
- Prevent duplicate event processing.
- Store received events for audit.
- Process events idempotently.
- Never rely on webhook arrival order.
- Reconcile important transactions directly with the provider.

A webhook must not be accepted merely because it contains a successful payment status.

### 3.4 Idempotency

Repeated payment requests or webhook deliveries must not produce duplicate financial effects.

For every payment operation, maintain a unique transaction reference and idempotency mechanism.

If a provider sends the same successful event five times, the platform must still record only one successful financial transaction and one corresponding occupancy activation.

### 3.5 Financial Ledger

Implement an append-only financial ledger.

Every financial movement should have:

- Unique ledger entry ID.
- Transaction reference.
- Associated user or business entity.
- Debit or credit classification.
- Amount.
- Currency.
- Timestamp.
- Financial event type.
- Related booking or transaction.
- Reversal reference where applicable.

Never edit a completed ledger entry to correct a mistake.

Create a reversal or adjustment entry with an audit trail.

The ledger should support reconciliation between:

- Student payments.
- Payment provider records.
- Landlord settlement obligations.
- Agent commission obligations.
- Platform revenue.
- Refunds and reversals.

Financial totals should be derived from ledger entries rather than independently editable balance fields.

### 3.6 Commission Integrity

Commission must be calculated using a server-side, versioned commission policy.

Record:

- Applicable commission policy.
- Commission rate.
- Calculation basis.
- Commission amount.
- Eligible agent.
- Associated rental transaction.
- Commission status.

A later commission policy change must not retroactively alter an already completed transaction.

Commission must not be awarded merely because an agent created a property listing.

### 3.7 Settlement and Refunds

Do not assume that a successful payment means the landlord has received the money.

Track collection and settlement as separate financial events.

Implement:

- Settlement status.
- Settlement reference.
- Refund eligibility.
- Refund approval.
- Refund transaction.
- Partial refund handling where supported.
- Failed settlement handling.
- Reconciliation reports.

Use an appropriate payment-provider settlement model. Do not create an informal customer-money holding wallet without validating the applicable financial and regulatory requirements.

### 3.8 Rent Renewal Protection

A renewal must reference an existing active or eligible tenancy.

The system must:

- Identify the current occupancy.
- Retrieve the agreed renewal terms.
- Record the applicable rental price.
- Generate a renewal payment request.
- Verify payment.
- Extend the tenancy period only after the required conditions are satisfied.
- Preserve previous tenancy periods.

A failed or pending payment must not extend a tenancy.

A landlord must not be able to silently change an existing rental agreement through a new property price update.

---

## 4\. Authentication and Access Control

### 4.1 Role-Based Access Control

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

### 4.2 Separation of Duties

Where practical, separate:

- Property verification.
- Financial reconciliation.
- Refund approval.
- Commission policy modification.
- User suspension.
- Dispute resolution.

Sensitive actions should require additional approval or independent review.

A person should not be able to create a fraudulent financial transaction, approve it and erase the evidence using one account.

### 4.3 Authentication Requirements

Implement:

- Secure password hashing using an established modern algorithm.
- Email or phone verification where appropriate.
- Secure password recovery.
- Session expiration.
- Secure session invalidation.
- Rate limiting on login attempts.
- Protection against credential stuffing.
- Multi-factor authentication for privileged accounts.

### 4.4 Object-Level Authorisation

A student must only access their own tenancy and payment records.

A landlord must only access properties and records they are authorised to manage.

An agent must not access private student information simply because they submitted a property.

Student union representatives must only access data within their assigned responsibilities.

Administrators must be subject to permission checks too.

Every backend endpoint that reads or modifies a specific record must verify whether the requesting user is authorised to access that particular record.

Never rely on a frontend route guard as the only protection.

---

## 5\. API and Application Security

Implement protection against:

- SQL injection.
- Cross-site scripting (XSS).
- Cross-site request forgery where applicable.
- Broken access control.
- Insecure direct object references.
- Server-side request forgery.
- Malicious file uploads.
- Brute-force attacks.
- Automated scraping and abuse.
- Request manipulation.
- Privilege escalation.

Additional requirements:

1. Validate all incoming data on the backend.
2. Use parameterised database queries or a properly configured ORM.
3. Apply request size limits.
4. Rate-limit sensitive endpoints.
5. Restrict CORS to approved origins.
6. Enforce HTTPS.
7. Store secrets in protected environment variables or a secrets manager.
8. Never expose stack traces or internal infrastructure details to users.
9. Use secure file upload validation.
10. Keep dependencies updated and scan for known vulnerabilities.

---

## 6\. Privacy and Personal Information Protection

The platform will hold personally identifiable information about students and landlords.

Implement:

- Data minimisation.
- Purpose-based access.
- Restricted document access.
- Encryption in transit.
- Encryption at rest where appropriate.
- Secure backups.
- Defined data retention policies.
- Data export and correction procedures.
- Secure account recovery.
- Incident response procedures.

Student identity documents, tenancy agreements and financial records must not be publicly accessible through predictable URLs.

Property photographs intended for public discovery should be stored separately from private identity documents.

The system must also consider applicable Nigerian data protection requirements, including the Nigeria Data Protection Act and the responsibilities of the platform as a data controller or processor.

Student union participation must not automatically grant unrestricted access to sensitive personal or financial information.

---

## 7\. Occupancy Rights and Dispute Protection

This is a core business requirement, not merely a database feature.

The platform must maintain evidence of the relationship between a student, landlord, property and room.

### Existing Occupant Registration

Every manually enrolled student should have:

- Verified student identity.
- Identified property and room.
- Landlord acknowledgement.
- Agreed rental amount.
- Tenancy period.
- Supporting evidence.
- Registration timestamp.
- Verification status.

### Disputed Occupancy

Where a landlord disputes an existing occupant's claim, the system must not automatically delete the student's record.

Instead:

- Preserve the existing record.
- Mark the relevant occupancy as disputed.
- Prevent conflicting new allocations while the dispute is being reviewed, where the evidence and applicable policy justify this restriction.
- Record statements and supporting evidence from both parties.
- Maintain an administrative resolution record.

### Rent Increase

A landlord may propose a new rental price, but it must not automatically modify the current tenancy agreement.

The platform must distinguish:

- Current agreed rent.
- Proposed future rent.
- Approved renewal rent.
- Historical rent.

Renewal pricing and notice must follow the applicable tenancy agreement and legal requirements.

### Unauthorised Reallocation

A landlord must not be able to make an occupied room available through a simple vacancy-status toggle.

A room can only return to AVAILABLE following a valid tenancy termination or expiry process, with appropriate checks for active disputes and outstanding obligations.

---

## 8\. Audit Logging and Monitoring

Maintain an audit trail for important activities.

Log:

- Login and authentication events.
- Property submissions and edits.
- Verification decisions.
- Landlord and student registrations.
- Occupancy creation and changes.
- Room allocation changes.
- Rental price changes.
- Payment verification.
- Refunds.
- Commission calculations.
- Settlement changes.
- Administrative actions.
- Dispute resolutions.
- Permission changes.

Audit entries should include:

- Actor ID.
- Action.
- Affected entity.
- Timestamp.
- Relevant before-and-after values.
- Request or correlation ID.
- Reason for sensitive administrative changes.

Audit logs must be protected against ordinary user modification and deletion.

Avoid logging passwords, secret keys, card details or unnecessary sensitive personal information.

---

## 9\. Backup and Disaster Recovery

The platform must not depend on a single database copy.

Requirements:

- Automated database backups.
- Encrypted backup storage.
- Regular backup verification.
- Point-in-time recovery where supported.
- Documented restoration procedure.
- Recovery testing.
- Separate storage of essential media and documents.
- Monitoring of backup failures.

A backup that has never been tested for restoration must not be considered reliable.

---

## 10\. Development and Deployment Security

- Separate development, staging and production environments.
- Never test payments with real money in development.
- Use payment-provider sandbox environments.
- Never commit secrets to source control.
- Require code review for sensitive changes.
- Run automated tests before deployment.
- Use database migrations rather than uncontrolled schema changes.
- Preserve backward compatibility where required.
- Maintain deployment and rollback procedures.
- Monitor production errors and suspicious activity.

No AI coding agent should independently introduce production credentials, disable security controls or modify financial business rules without explicit review.

---

## 11\. Non-Negotiable Engineering Rules

The following must never be violated:

1. No frontend-only security.
2. No trusting client-provided payment status.
3. No duplicate payment processing.
4. No unverified property publication.
5. No unrestricted administrative access.
6. No overlapping active room occupancy.
7. No silent modification of historical financial records.
8. No unauthorised modification of existing tenancy agreements.
9. No permanent deletion of critical financial or occupancy evidence.
10. No publicly exposed identity documents.
11. No production deployment with unresolved critical or high-severity security vulnerabilities.
12. No feature considered complete without corresponding tests.

**Acceptance principle:** Every important operation must be authorised, validated, recorded and recoverable.
