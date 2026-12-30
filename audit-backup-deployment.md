# Audit, recovery, deployment, non-negotiables

**Read when:** adding logging, infrastructure or releasing. Check [DECISIONS](../00-start/DECISIONS.md) for conflicts.

---

## Audit, backup, deployment, non-negotiable rules
<sub>Source: ENGINEERING_SECURITY_AND_INTEGRITY_SPECIFICATION.md, lines 480–570</sub>

### 8. Audit Logging and Monitoring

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

### 9. Backup and Disaster Recovery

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

### 10. Development and Deployment Security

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

### 11. Non-Negotiable Engineering Rules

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
