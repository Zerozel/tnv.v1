# API security and privacy

**Read when:** adding any endpoint, upload or personal data. Check [DECISIONS](../00-start/DECISIONS.md) for conflicts.

---

## Security-first principles
<sub>Source: ENGINEERING_SECURITY_AND_INTEGRITY_SPECIFICATION.md, lines 1–28</sub>

## ENGINEERING SECURITY AND INTEGRITY SPECIFICATION

### Mandatory Development Constraints for the Student Accommodation Platform

**Classification:** Critical engineering requirements  
**Applies to:** Backend, frontend, database, payment integrations, administration tools and automated agents.

### 1. Security-First Development Philosophy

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

---

## API security and privacy
<sub>Source: ENGINEERING_SECURITY_AND_INTEGRITY_SPECIFICATION.md, lines 370–427</sub>

### 5. API and Application Security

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

### 6. Privacy and Personal Information Protection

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
