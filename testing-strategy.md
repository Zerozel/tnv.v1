# Testing strategy and mandatory tests

**Read when:** finishing any feature. Check [DECISIONS](../00-start/DECISIONS.md) for conflicts.

---

## Test-gated process and mandatory scenarios
<sub>Source: rough.md, lines 163–216</sub>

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
