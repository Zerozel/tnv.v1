# Core business rules and principles

**Read when:** implementing ANY domain logic. Check [DECISIONS](../00-start/DECISIONS.md) for conflicts.

---

## Core business rules
<sub>Source: V1_FOUNDATION.md, lines 252–274</sub>

### 4. Core Business Rules

These rules should be treated as foundational system constraints.

1. No property becomes publicly listed until it has passed verification.
2. Every property must have a registered landlord or authorised property manager.
3. Every individual room must have a unique identifier.
4. A room cannot have two overlapping active occupancy records unless an explicitly approved shared-occupancy arrangement exists.
5. Landlords exclusively determine and approve their rental prices.
6. Agents cannot independently modify landlord-approved rental prices.
7. Agent commission is only earned through a qualifying successful transaction.
8. Existing students must be allowed to register accommodation obtained outside the platform.
9. Manual occupancy registration must have supporting evidence and an appropriate verification process.
10. A successful payment must be associated with a confirmed room allocation before an occupancy record is activated.
11. A tenancy renewal must update the existing occupancy record rather than create an unrelated duplicate.
12. Payment alone must not automatically override an existing dispute or conflicting tenancy record.
13. Every rental payment must produce a verifiable transaction record.
14. Property availability must be updated following confirmed occupancy or termination.
15. Previous tenancy and payment records must remain available for authorised audit purposes.
16. No administrator should be able to silently rewrite historical financial or occupancy records.

---

---

## Three distinctions (legal and operational)
<sub>Source: rough.md, lines 336–360</sub>

9. Three Important Distinctions Before Development
I want to highlight three things because they could become serious legal or operational problems.
1. Occupancy registration is not ownership registration
The platform should establish that a student has a documented tenancy or occupancy interest in a particular room.

It should not describe the student as the owner of that room.

The student's rights depend on the tenancy agreement and applicable law. The platform's registry provides supporting evidence, accountability and transaction history; it does not independently establish property title or guarantee protection against eviction.
2. A landlord's signature needs a defined meaning
The initial registration agreement should specify:
- Which properties and rooms are being registered.
- The landlord's authority over them.
- The accuracy of submitted information.
- The agreed rental prices.
- The process for updating availability.
- How existing occupants will be recognised.
- How tenancy renewals and exits will be recorded.
- How disputes and unauthorised allocations will be handled.
- What happens when the property changes ownership or management.
Have the agreement reviewed for applicable Nigerian tenancy, contract and data protection requirements.
3. Financial custody needs to be decided
You need to decide whether the payment provider:
- Collects rent and settles the landlord directly, with separately arranged commission settlement; or
- Supports an approved split-settlement arrangement between the landlord, agent and platform.
Do not assume that receiving rent into the platform's own bank account and distributing it later is automatically permissible. Get the appropriate payment-provider and regulatory advice before implementing that model.

---

## Founding architectural principle
<sub>Source: rough.md, lines 382–409</sub>

11. My Final Architectural Recommendation
There is one principle I would make the foundation of this entire build:

Every property, room, occupant, tenancy agreement and financial transaction must have an independently traceable history.

Think of the system as maintaining two connected records:
Accommodation record

Who owns or manages the property, which rooms exist, who occupies them and under what tenancy terms.


Financial record

Who paid, how much was paid, what it was for, who is entitled to the funds and whether settlement occurred.



Neither record should be allowed to silently rewrite the other.

For example, a payment cannot automatically erase a conflicting tenancy, and a landlord changing room availability cannot erase an existing financial or occupancy history.

That separation is fundamental.

My advice on the AI build: Give the agents the product architecture, the engineering specification and a third document containing explicit acceptance tests. Require them to produce the database schema and threat model before generating the full application. Then build incrementally, testing every module and every connection between modules.

You can generate an impressive-looking accommodation platform very quickly with AI. Building one that can safely handle hundreds or thousands of students, landlords and rental transactions is a different challenge.

The second is what this architecture should aim for.
