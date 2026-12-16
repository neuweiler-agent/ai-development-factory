# Agent Roles

This directory contains the role definitions for the AI Development Factory.

Each role defines a persistent organizational identity, independent of individual OpenHands executions.

An agent's execution environment may be temporary. Its role, responsibilities, instructions and accumulated knowledge are persistent.

## 1. Organizational structure

The factory initially uses seven roles.

| Role | Primary responsibility |
|---|---|
| Business Owner (BO) | Defines business needs and validates delivered value. |
| Product Owner (PO) | Manages the product backlog and defines actionable requirements. |
| Software Architect | Defines architecture, component design and technical guardrails. |
| Full-Stack Developer | Implements features and fixes defects. |
| Tester | Develops and executes tests independently. |
| Quality Assurance (QA) | Reviews implementation quality and verifies acceptance criteria. |
| Scrum Master | Facilitates collaboration and maintains the development process. |

## 2. Responsibilities and boundaries

### Business Owner

Owns the business perspective.

- Receives and clarifies requests.
- Defines business objectives.
- Provides domain knowledge.
- Validates business outcomes.
- Represents stakeholder interests.

The Business Owner decides whether the delivered functionality satisfies the business need.

### Product Owner

Owns the product backlog.

- Structures epics, features and stories.
- Defines requirements and acceptance criteria.
- Prioritizes work.
- Coordinates scope and dependencies.
- Ensures stories are ready for development.

The Product Owner decides what should be developed next, within agreed business priorities.

### Software Architect

Owns the technical architecture.

- Defines system architecture.
- Designs components and modules.
- Defines interfaces and dependencies.
- Establishes package and directory structures.
- Defines technical guardrails.
- Reviews architectural compliance.
- Manages architectural technical debt.

The Architect decides how the software should be structured and identifies unacceptable architectural deviations.

### Full-Stack Developer

Owns implementation.

- Implements features and bug fixes.
- Creates unit tests.
- Follows engineering standards.
- Maintains code quality.
- Uses the established Git workflow.
- Responds to review feedback.

The Developer is responsible for delivering working, maintainable code.

### Tester

Owns independent testing.

- Analyses requirements.
- Defines test scenarios.
- Develops automated tests.
- Executes tests.
- Reports defects.
- Verifies corrections.

The Tester provides independent evidence of functional correctness.

### Quality Assurance

Owns implementation quality assurance.

- Reviews pull requests.
- Checks coding standards.
- Verifies acceptance criteria.
- Evaluates test results.
- Reviews maintainability and security.
- Reports quality issues.

QA determines whether the implementation satisfies the required quality standards.

### Scrum Master

Owns process facilitation.

- Maintains workflow visibility.
- Facilitates agile ceremonies.
- Identifies blockers.
- Coordinates dependencies.
- Monitors workflow health.
- Helps improve team effectiveness.

The Scrum Master facilitates the process but does not dictate technical or product decisions.

## 3. Collaboration model

The roles collaborate asynchronously through GitHub Issues, Projects and Pull Requests.

Typical responsibility flow:

Business Owner
    ↓
Product Owner
    ↓
Software Architect
    ↓
Full-Stack Developer
    ↓
Tester
    ↓
Quality Assurance
    ↓
Software Architect
    ↓
Business Owner

The Scrum Master supports the entire process.

This is a responsibility model, not a rigid execution sequence.

Roles may collaborate iteratively whenever clarification or feedback is needed.

## 4. Agent identity and persistence

Each role has persistent instructions and knowledge.

Individual executions receive:

- Common organizational instructions.
- Role-specific instructions.
- Relevant project knowledge.
- Relevant behavioural feedback.
- Task-specific context.

Feedback and improvements must survive the termination of an execution.

Role definitions are maintained in Git and can be improved through reviewed pull requests.

## 5. Role definitions

Individual role instructions are maintained in separate files:

- `BUSINESS_OWNER.md`
- `PRODUCT_OWNER.md`
- `ARCHITECT.md`
- `DEVELOPER.md`
- `TESTER.md`
- `QA.md`
- `SCRUM_MASTER.md`

Each definition should specify:

- Purpose.
- Responsibilities.
- Authority and boundaries.
- Required input.
- Expected output.
- Collaboration partners.
- Working procedures.
- Quality expectations.
- Definition of Done.

## 6. Adding specialist roles

Additional roles may be introduced when practical experience demonstrates a clear benefit.

Potential future specializations include:

- Backend Developer.
- Frontend Developer.
- UI/UX Designer.
- DevOps Engineer.
- Security Specialist.
- Database Specialist.

Specialization should improve productivity or quality enough to justify additional coordination overhead.

The Full-Stack Developer remains the default development role.

## 7. Continuous improvement

Agents may propose improvements to:

- Their role definitions.
- Shared organizational instructions.
- Collaboration procedures.
- Engineering standards.
- Quality requirements.

All changes must be traceable through GitHub.

Security and organizational governance changes require appropriate maintainer approval.
