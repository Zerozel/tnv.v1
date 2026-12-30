3. Recommended Technical Architecture
I would recommend a modular monolith with a relational database, rather than starting with microservices.

You have multiple interconnected business processes, but they need strong consistency. Splitting payments, bookings, occupancy and property management into separate services immediately would introduce unnecessary distributed-system complexity.

A modular monolith allows independent modules while retaining database transactions across critical operations.
Proposed architecture
Client Applications

Student · Landlord · Agent · SUG · Administration

Backend API and Authentication

Access control · Validation · Rate limiting · Business rules

Property module


Identity module


Occupancy module


Booking module


Payment module


Commission module


Verification module


Audit module



PostgreSQL Database

Relational integrity · Transactions · Constraints · Financial ledger

Object Storage

Photos, videos and private documents


Payment Provider

Collections, verification and settlements



External integrations communicate through controlled backend interfaces.

Suggested technology choices
Layer	Recommendation
Frontend	React / Next.js
Backend	Node.js with NestJS or structured Express
Database	PostgreSQL
ORM	Prisma or Drizzle
Authentication	Secure server-managed sessions or established authentication provider
Media storage	Cloudflare R2 or equivalent
Payments	Nigerian payment provider with suitable settlement capabilities
Hosting	Railway, Render or equivalent
Monitoring	Sentry and structured application logs
Source control	GitHub
Automated testing	Vitest/Jest, Playwright and API integration tests
The exact stack is open to discussion. The important part is preserving the architectural constraints regardless of framework.
One particularly important database recommendation
Keep the following as distinct concepts:
- properties: physical accommodation.
- rooms: individual rentable spaces.
- occupancies: the relationship between a student and a room over a defined period.
- tenancy_agreements: the agreed rental terms.
- transactions: individual payment attempts and their verified outcomes.
- ledger_entries: financial movements.
- bookings: temporary requests and confirmed allocations.
Do not combine these into one giant property or student table.

A student can occupy multiple rooms over their lifetime. A room can have many occupants over time. A landlord can own or manage multiple properties. A property can have multiple rooms with different rental prices.

These relationships must be represented explicitly.
4. Financial Architecture: Where the Biggest Risks Exist
I want to emphasise something: a payment gateway does not automatically make a financial system secure.

The gateway processes money. Your application determines who is entitled to that money, what the payment was for, whether the transaction should activate occupancy, and how commissions and settlements are calculated.

Those are separate responsibilities.
A. Separate payment collection from financial accounting
Suppose a student pays ₦150,000 for a room.

The system should not simply execute:

student.paid = true

Instead, it should record a financial event and derive the resulting obligations.

For example, using hypothetical amounts:
Illustrative rental transaction
₦150,000
Student's confirmed rental payment
Landlord settlement obligation

₦140,000

Agent commission

₦5,000

Platform revenue

₦5,000

Total allocated

₦150,000

Illustrative distribution only. Actual commission, gateway fees, deductions and settlement terms must be defined separately.

The system must know exactly where every naira is supposed to go.
B. Introduce a financial transaction state machine
Payment initiated

Pending verification

Provider confirms successful payment

Verified
Financial ledger updated

Landlord / agent / platform allocations recorded

Settlement tracked independently


An important exception: if payment succeeds but the room allocation cannot be activated because of a conflicting occupancy record, the system must preserve the successful payment and initiate an exception/refund workflow. It must never simply discard the financial event.
C. Critical financial attack scenarios
Attack or failure	Required defence
Student changes amount in browser	Backend calculates amount from approved terms
Fake successful payment screenshot	Verify directly with provider
Replayed payment webhook	Signature verification and idempotency
Duplicate payment callback	Unique event and transaction constraints
Payment for another student's booking	Bind transaction to booking and payer
Fake refund request	Authorised refund workflow
Agent changes commission	Server-side commission policy
Admin manipulates ledger	Append-only ledger and privileged audit
Settlement failure	Reconciliation and retry workflow
Payment succeeds but occupancy fails	Preserve payment and initiate exception handling
D. Do not trust a single payment confirmation channel
For every important payment, the platform should have:
1. A locally generated transaction reference.
2. A payment-provider reference.
3. A verified provider response.
4. A unique payment event record.
5. A corresponding ledger entry.
6. A reconciliation mechanism.
The platform must also detect cases where the provider has received money but the application's database did not successfully update.

That is a particularly important failure scenario.
5. Continuous Inspection and Testing Strategy
Your idea of having AI agents build the product incrementally and continuously inspect it is good. However, I would not allow the agents to build the entire system in one uncontrolled generation.

Use a test-gated development process.
1. Architecture and database design
   
   Establish schemas, relationships, constraints, permissions and business rules. Review before feature implementation.
2. Module implementation
   
   Build one module at a time, with tests and documentation.
3. Integration testing
   
   Test interactions between modules, especially booking, payments and occupancy.
4. Adversarial testing
   
   Attempt to bypass permissions, manipulate requests, duplicate payments and create conflicting occupancy.
5. Staging deployment
   
   Run the system with test accounts, simulated payment events and realistic accommodation data.
6. Independent review
   
   Have a separate review agent inspect the implementation against the original requirements and security specification.
7. Controlled production release
   
   Deploy only after critical tests pass, backups are verified and payment settlement arrangements are validated.

Mandatory test scenarios
These are examples of tests the AI agents must implement rather than simply claim to have considered.
Test	Expected outcome
Two students book the same room simultaneously	Only one confirmed allocation
Student attempts to access another student's record	Access denied
Agent attempts to change landlord's price	Rejected
Unverified property is requested publicly	Not published
Payment webhook is delivered twice	One financial effect
Payment amount is manipulated	Rejected
Student renews an expired tenancy	New period created with proper validation
Landlord attempts to delete an active occupant	Rejected or enters controlled dispute workflow
Landlord changes current rental price	Existing agreement remains unchanged
Existing occupant registers manually	Pending verification until evidence requirements are met
Payment succeeds but application crashes	Payment recoverable through reconciliation
Administrator changes a commission rate	Existing transactions remain unchanged
Database restoration is attempted	Data is recoverable and consistent
Special tests I would insist on
Concurrency tests: Simulate dozens of students trying to book the same room.

Financial reconciliation tests: Compare internal ledger totals against simulated payment-provider records.

Authorisation tests: Attempt to access other users' records by changing IDs in API requests.

Failure recovery tests: Interrupt the application at different points during a payment or booking operation.

Historical integrity tests: Change property prices, landlords and room statuses, then verify that previous tenancy and payment records remain intact.

Migration tests: Ensure database updates do not destroy existing student, room, occupancy or financial records.
6. How I Would Organise the AI Development Agents
Since you intend to use AI agents to build the application, I recommend separating implementation responsibilities.

Do not give every agent permission to modify the entire codebase. That creates architectural drift, duplicated logic and security gaps.

A proposed structure:
Agent	Responsibility
Architect Agent	Maintains architecture, database relationships and technical standards
Database Agent	Schema, migrations, constraints, indexes and integrity
Backend Agent	APIs, business logic and permissions
Frontend Agent	Student, landlord, agent and administration interfaces
Financial Agent	Payment integration, ledger, commission and reconciliation
Security Agent	Threat modelling, access-control testing and vulnerability inspection
QA Agent	Automated tests, integration tests and regression testing
Review Agent	Independently checks implementations against requirements
One agent can perform multiple roles if resources are limited, but the security review should remain independent of the implementation being reviewed.
Recommended build order
Recommended sequence
Stage	Development milestone	Exit requirement
1	Architecture and database	Approved schema and constraints
2	Authentication and permissions	Role and access tests pass
3	Property and room registry	Property lifecycle works
4	Landlord and student enrolment	Manual registration works
5	Occupancy management	Conflicts and renewals handled
6	Discovery and booking	Room availability protected
7	Payment and ledger	Financial tests pass
8	Commission and settlements	Reconciliation works
9	Administration and reporting	Operational workflows work
10	Security and production readiness	Independent inspection passes
I would deliberately develop occupancy management before payment integration. You need to establish the correctness of the tenancy lifecycle before introducing financial consequences.
7. Important Loopholes to Present to the Student Union / ECG Body
This is where I would use the experience of the student representatives. They understand the actual accommodation market, landlord behaviour, agent practices and disputes much better than a developer sitting behind a computer.

The objective of the consultation should be to discover what the architecture does not yet account for.
Area	Questions to investigate
Landlord identification	How do we establish that the person signing is actually authorised to rent out the property?
Property registration	Can one landlord register the same lodge under different names?
Existing occupants	How do we handle students who have no written rental agreement?
Double allocation	What evidence should be accepted when two students claim the same room?
Rent increases	What happens when landlords increase rent during an existing tenancy?
Agent practices	How do agents collect unofficial charges, and how can they bypass the platform?
Room sharing	How do we distinguish one room with multiple authorised occupants from two independent allocations?
Tenancy renewal	What happens when a landlord refuses renewal despite an existing student's desire to continue?
Landlord participation	What incentives would make landlords consistently use the platform?
Payment disputes	What happens when a student pays but the landlord denies receiving the money?
Vacant rooms	How do we independently establish that a room is genuinely vacant?
Property changes	What happens when a landlord sells, transfers or delegates management of a lodge?
Student exit	How do we know a student has actually vacated a room?
Dispute resolution	Who has authority to intervene, and what evidence determines the outcome?
Five scenarios I particularly want the team to discuss
These are not theoretical edge cases. They could undermine the entire system if ignored.

Scenario 1: The landlord refuses to acknowledge an existing occupant.

A student has lived in a room for six months, but the landlord denies the tenancy during the registration exercise.

What evidence will the platform accept? Payment receipts? Neighbour confirmation? Previous agreements? Student union verification?

The system must support disputed registrations rather than simply rejecting them.

Scenario 2: The landlord changes the rent after registration.

A student has a registered tenancy with a documented rental amount. The landlord subsequently claims that the rent has increased.

The platform must preserve the original agreement and distinguish a proposed renewal price from the current contractual price.

Scenario 3: An agent submits a property already registered by another person.

Who receives attribution? Does the original contributor get anything? Does the authorised agent receive the commission?

The platform needs a clear rule before this happens.

Scenario 4: A student pays but the landlord refuses to allocate the room.

The payment system must be able to reverse or refund the transaction through an authorised process, without creating an invalid occupancy record.

Scenario 5: A landlord attempts to reallocate an occupied room.

The landlord changes the room status to vacant, but an active student tenancy exists.

The system must prevent the status change from overriding the existing occupancy record.
8. Additional Concepts Worth Considering
There are some concepts I would introduce into the architecture discussions, even if they don't all make the first release.


A. Physical property identification

Give every registered property a unique identification code, potentially displayed on a physical verification sticker or QR code. This makes it easier for administrators and students to identify the correct property.




B. Room-level identification

Every room should have a unique reference, such as PROP-001-ROOM-014. This helps avoid ambiguity when multiple rooms have similar descriptions.




C. Digital agreements and signatures

Maintain signed landlord participation agreements and tenancy documents. Preserve document versions, signing timestamps and evidence of acknowledgement.




D. Financial audit and reconciliation

Provide an administrative financial dashboard that identifies collected payments, pending settlements, refunds, agent commissions and discrepancies.




E. Property inspection history

Preserve inspection dates, photographs and room condition reports. This helps establish whether a room's physical condition or availability has changed.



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
10. What I Would Give the Student Union for Review
I would not give them the entire engineering specification as the main consultation document.

Give them the product architecture and operational workflows first. The technical security specification can be an accompanying document.

Their responsibility is to challenge the assumptions based on real accommodation experiences.
Proposed consultation deliverables
Document 1: Product architecture and operational model

Document 2: Engineering security and integrity requirements

Document 3: Operational loopholes and stakeholder feedback


Ask them to identify:
- What happens in the real accommodation market that the system hasn't considered?
- Which proposed processes are impractical?
- Which parties might resist participation?
- How could landlords, agents or students exploit the system?
- What additional protections are necessary?
- What features must be included before the first deployment?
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
