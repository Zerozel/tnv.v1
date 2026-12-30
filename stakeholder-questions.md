# Real-world loopholes to validate

**Read when:** designing disputes, agents or payments. Check [DECISIONS](../00-start/DECISIONS.md) for conflicts.

---

## Loopholes and five scenarios
<sub>Source: rough.md, lines 247–297</sub>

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

---

## Consultation deliverables
<sub>Source: rough.md, lines 361–381</sub>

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
