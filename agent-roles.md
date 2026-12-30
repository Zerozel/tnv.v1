# Agent responsibilities

**Read when:** splitting work between agents. Check [DECISIONS](../00-start/DECISIONS.md) for conflicts.

---

## Proposed agent roles
<sub>Source: rough.md, lines 217–232</sub>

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
