# AI Development Factory – Roadmap

**Status:** Initial roadmap
**Version:** 0.1
**Last updated:** 2026-12-16

## 1. Purpose

This roadmap defines the incremental implementation of the AI Development Factory.

It translates the vision and architecture into manageable, testable development steps.

The roadmap prioritizes a working MVP over a comprehensive infrastructure implementation.

The factory should become operational as early as possible, with additional capabilities introduced when practical experience demonstrates their value.

## 2. Implementation principles

### 2.1 Working software over infrastructure

The primary objective is to get a team of agents successfully developing software.

Infrastructure should only be implemented when required by an actual workflow.

### 2.2 OpenHands-first

Before implementing custom functionality, investigate whether OpenHands already provides it.

This applies particularly to:

- Agent execution.
- Conversation management.
- Execution scheduling.
- Automation.
- Runtime management.
- Agent Canvas.
- Tool integration.

### 2.3 GitHub-first

GitHub is the primary collaboration platform.

Prefer GitHub Issues, Projects, Pull Requests and repository documentation over custom task management or communication systems.

### 2.4 Incremental implementation

Every implementation step should:

- Have a clearly defined objective.
- Be independently testable.
- Deliver a useful result.
- Avoid unnecessary dependencies.
- Be documented.
- Be reversible where practical.

### 2.5 Persistent knowledge from the beginning

Agent identity, organizational instructions and behavioural feedback must be persistent from the beginning.

This is a fundamental architectural requirement, not a later enhancement.

### 2.6 Sequential execution initially

The initial implementation must work with one active inference execution at a time.

Parallel execution is a future scalability feature.

## 3. Overall roadmap

The implementation is divided into the following phases.

| Phase | Objective |
|---|---|
| 0 | Establish organizational foundations |
| 1 | Define agents and persistent knowledge |
| 2 | Validate OpenHands automation and integration |
| 3 | Establish GitHub-based collaboration |
| 4 | Implement the first working development team |
| 5 | Introduce continuous improvement |
| 6 | Improve security and operational reliability |
| 7 | Introduce parallel execution and scaling |
| 8 | Achieve organizational autonomy |

Phases are not necessarily strict chronological boundaries.

Where dependencies permit, individual tasks may overlap.

The first complete development workflow is an important capability milestone, but it should be used when the scope and risk warrant it. The factory must also handle small fixes through a focused path without unnecessary role handoffs.

# Phase 0 – Organizational foundations

## Objective

Establish the public organizational repository as the authoritative source for the factory's architecture, principles and development processes.

## Step 0.1 – Initialize repository documentation

Create:

- `README.md`
- `docs/ARCHITECTURE.md`
- `docs/ROADMAP.md`
- `LICENSE`

The README describes the vision and organizational model.

The architecture document describes the technical design.

The roadmap describes the implementation sequence.

## Step 0.2 – Define contribution guidelines

Create `CONTRIBUTING.md`.

It should explain:

- How humans and agents contribute.
- How issues are created.
- How pull requests are reviewed.
- How architectural changes are proposed.
- How documentation is maintained.
- How security issues are reported.

Keep the initial contribution process simple.

## Step 0.3 – Establish documentation structure

Create a maintainable directory structure for organizational knowledge.

Proposed initial structure:

    ai-development-factory/
    |
    +-- README.md
    +-- LICENSE
    +-- CONTRIBUTING.md
    |
    +-- docs/
    |   +-- ARCHITECTURE.md
    |   +-- ROADMAP.md
    |   +-- decisions/
    |   +-- organization/
    |   +-- engineering/
    |   +-- security/
    |
    +-- agents/
    |   +-- roles/
    |   +-- templates/
    |
    +-- knowledge/
        +-- feedback/
        +-- lessons-learned/

The structure may evolve as actual requirements become clearer.

Avoid creating empty documentation for every conceivable future topic.

## Step 0.4 – Establish architectural decision records

Create an ADR template in:

`docs/decisions/ADR-TEMPLATE.md`

Record significant architectural decisions.

The initial decisions from ARCHITECTURE.md can subsequently be transferred into individual ADR files.

## Definition of Done

- [ ] Public repository is established.
- [ ] README is committed.
- [ ] Architecture documentation is committed.
- [ ] Roadmap is committed.
- [ ] Contribution guidelines are available.
- [ ] Documentation structure is established.
- [ ] Apache 2.0 license is present.
- [ ] Repository can be understood by an external contributor.

# Phase 1 – Organizational definitions and agent knowledge

## Objective

Define the organizational roles and establish persistent instructions and behavioural knowledge.

This phase creates the foundation for agent identity.

## Step 1.1 – Define the organizational model

Create documentation describing:

- Organizational responsibilities.
- Role boundaries.
- Decision authority.
- Delegation rules.
- Communication expectations.
- Escalation procedures.

The goal is to avoid overlapping responsibilities and unclear ownership.

## Step 1.2 – Define agent role instructions

Create one Markdown definition for each initial role:

- Business Owner.
- Product Owner.
- Architect.
- Full-Stack Developer.
- Tester.
- Quality Assurance.
- Scrum Master.

Each definition should contain:

- Role purpose.
- Responsibilities.
- Required input.
- Expected output.
- Decision authority.
- Collaboration partners.
- Tools and access requirements.
- Definition of Done.
- Behavioural expectations.

Role instructions should be concise and actionable.

## Step 1.3 – Define common agent instructions

Create shared instructions that apply to all agents.

Topics include:

- Organizational principles.
- Security.
- Communication.
- Git workflow.
- Documentation.
- Quality expectations.
- Behavioural feedback.
- Escalation.
- Handling ambiguous requirements.

## Step 1.4 – Establish persistent behavioural feedback

Define how corrections and lessons are recorded.

The initial implementation uses Markdown.

For example:

    knowledge/
    +-- feedback/
    |   +-- developer/
    |   +-- architect/
    |   +-- tester/
    |
    +-- lessons-learned/
        +-- engineering/
        +-- security/
        +-- organization/

Feedback must be classified and reviewed before becoming permanent organizational guidance.

## Definition of Done

- [ ] All initial roles are documented.
- [ ] Shared instructions exist.
- [ ] Role-specific responsibilities are clear.
- [ ] Feedback classification is defined.
- [ ] Persistent knowledge can be maintained through GitHub PRs.
- [ ] Instructions can be consumed by an OpenHands execution.

# Phase 2 – OpenHands integration and automation

## Objective

Determine how much of the required agent lifecycle and orchestration functionality can be provided by OpenHands.

Do not implement a custom coordinator until the existing capabilities have been investigated.

## Step 2.1 – Investigate OpenHands Automation

**Priority: Highest**

Create the first technical GitHub Issue.

Investigate the deployed OpenHands version and its available Automation functionality.

Questions to answer:

- Can executions be triggered through GitHub webhooks?
- Can executions be triggered through HTTP APIs?
- Can executions be scheduled?
- Can executions be associated with GitHub Issues?
- Can execution status be retrieved?
- Can failures be detected?
- Can executions be restarted?
- Can executions be cancelled?
- Can concurrency be controlled?
- Can different agent configurations be selected?
- Can agent instructions be provided dynamically?
- Can execution results be retrieved programmatically?

Also investigate:

- Agent Server APIs.
- Conversation management.
- Runtime lifecycle.
- Agent Canvas capabilities.
- Available integration mechanisms.

Use the current deployed OpenHands version as the reference.

Consult the official documentation and source code where necessary.

### Expected deliverable

A technical investigation report containing:

1. Available functionality.
2. Relevant APIs and integration points.
3. Configuration requirements.
4. Limitations.
5. Missing functionality.
6. Recommended integration approach.

The report must distinguish verified functionality from assumptions.

**Decision gate:**

Only after this investigation should we decide whether a custom coordinator is necessary.

## Step 2.2 – Validate agent execution configuration

Create a reproducible execution configuration for each role.

Determine how to configure:

- Agent identity.
- Role instructions.
- LLM model.
- Runtime.
- Workspace.
- GitHub access.
- Shared knowledge.
- Task-specific context.

Validate that the same persistent identity can be used across multiple conversations.

## Step 2.3 – Validate execution isolation

Verify that:

- Each execution receives an independent workspace.
- Conversations remain persistent.
- Runtime data is preserved as intended.
- Agents cannot automatically access other execution workspaces.
- Required shared knowledge can be made available.
- Credentials are only provided to authorized executions.

The existing rootless Docker implementation must remain unchanged unless a new issue is discovered.

## Step 2.4 – Implement minimal execution dispatching

Using the results of Step 2.1, implement the smallest possible mechanism for starting an agent execution.

It should support:

- Selecting a role.
- Providing a GitHub Issue reference.
- Loading relevant instructions.
- Starting an OpenHands execution.
- Retrieving its result.
- Recording execution status.

Do not implement functionality already provided by OpenHands.

## Step 2.5 – Validate sequential scheduling

Test the complete lifecycle:

1. A task becomes available.
2. An execution is started.
3. The execution completes.
4. Its result is recorded.
5. Another execution can start.

Ensure that two executions do not consume the inference resources simultaneously.

## Definition of Done

- [ ] OpenHands Automation has been investigated.
- [ ] Agent Server integration points are understood.
- [ ] Agent Canvas has been evaluated.
- [ ] A role-specific execution can be started.
- [ ] Persistent instructions can be loaded.
- [ ] GitHub Issue references can be passed to executions.
- [ ] Execution results can be retrieved.
- [ ] Sequential scheduling works.
- [ ] A decision has been made about the need for custom coordination.

# Phase 3 – GitHub-based collaboration

## Objective

Establish GitHub as the primary task management, communication and development platform.

The agents should be able to collaborate through GitHub without requiring a separate project management application.

## Step 3.1 – Establish the agent organization

Verify:

- Agent GitHub account.
- Agent organization.
- Development repositories.
- SSH authentication.
- Repository ownership.
- Access permissions.

The existing agent identity should initially be used.

More granular identities can be introduced later.

## Step 3.2 – Establish issue conventions

Define lightweight conventions for:

- Epics.
- Features.
- Stories.
- Bugs.
- Technical tasks.
- Architectural decisions.

Use native GitHub Issues and parent/sub-issue relationships where available.

Avoid unnecessary custom issue types.

Define a small number of labels only where they provide real value.

## Step 3.3 – Establish GitHub Projects

Create an initial project board.

It should provide visibility into:

- Backlog.
- Ready for development.
- In progress.
- In review.
- Blocked.
- Done.

Use standard GitHub functionality wherever possible.

The board should reflect the actual workflow rather than introducing a complicated project management methodology.

## Step 3.4 – Establish pull request workflow

Define:

- Branch naming.
- Commit conventions.
- Pull request templates.
- Review expectations.
- Approval requirements.
- Merge strategy.

Establish the internal review process.

Developers must not approve their own changes.

## Step 3.5 – Establish external contribution workflow

Verify that external contributors can:

- Create issues.
- Submit pull requests.
- Participate in discussions.

Define the mandatory issue association requirement.

External pull requests must be reviewed under the same engineering standards as internal contributions.

## Step 3.6 – Establish human repository boundary

Verify that:

- Agents cannot clone the human owner's private repositories using their credentials.
- Agents cannot push directly to the human owner's repositories.
- Contributions can be submitted through pull requests.
- The human owner can review and approve those pull requests.

## Definition of Done
# Phase 4 – First working development team

## Objective

Demonstrate both a focused path for a small change and an end-to-end feature development cycle for work that warrants the full role sequence, using OpenHands and GitHub.

The full cycle is a capability, not the default process for every issue. The factory must select a proportionate workflow and escalate when scope or risk grows.

The factory must demonstrate that it can develop software through collaboration rather than isolated coding sessions, without introducing unnecessary coordination overhead for small changes.

## Step 4.1 – Implement Business Owner workflow

The Business Owner must be able to:

- Receive a feature request.
- Analyse the business objective.
- Identify missing information.
- Request clarification.
- Create or update GitHub Issues.
- Document business requirements.
- Communicate acceptance expectations.

Test with a real feature request.

## Step 4.2 – Implement Product Owner workflow

The Product Owner must be able to:

- Review business requirements.
- Structure epics, features and stories.
- Define acceptance criteria.
- Identify dependencies.
- Prioritize backlog items.
- Prepare work for development.
- Coordinate scope with the Business Owner and Architect.

The result must be understandable and actionable by the Developer.

## Step 4.3 – Implement Architect workflow

The Architect must be able to:

- Review the existing project architecture.
- Analyse the requested feature.
- Define component design.
- Define module responsibilities.
- Define interfaces and dependencies.
- Specify package and directory structure.
- Identify architectural risks.
- Document relevant decisions.
- Provide implementation guardrails.

The Architect should produce a technical design before implementation where the feature requires one.

For small, well-understood changes within existing architectural guardrails, the Developer may proceed without a separate design handoff. Escalate to the Architect when the change affects boundaries, interfaces or significant technical decisions.

## Step 4.4 – Implement Developer workflow

The Developer must be able to:

- Select an assigned story.
- Understand its acceptance criteria.
- Review the technical design.
- Create a feature branch.
- Implement the feature.
- Create unit tests.
- Follow security and coding standards.
- Commit and push changes.
- Create an internal pull request.
- Respond to review feedback.

The Developer must not merge its own unreviewed changes.

## Step 4.5 – Implement Tester workflow

The Tester must be able to:

- Read requirements and acceptance criteria.
- Analyse the implementation.
- Identify relevant test scenarios.
- Create automated tests.
- Execute tests.
- Report defects.
- Verify bug fixes.

The Tester must work independently from the Developer's implementation decisions.

Testing effort and independent Tester involvement should match the change's risk. Focused changes still receive relevant tests; the full independent testing role is used when the scope or risk justifies it.

## Step 4.6 – Implement QA workflow

QA must be able to:

- Review pull requests.
- Evaluate code quality.
- Verify acceptance criteria.
- Review security-sensitive changes.
- Evaluate test results.
- Identify maintainability issues.
- Approve or reject implementations.

The depth of QA review should be proportionate to risk. A focused pull request review may be sufficient for a small change; the full QA acceptance step is reserved for work that warrants it.

Rejected reviews must result in additional development work.

## Step 4.7 – Implement Architect review

Implement an Architect review path for changes with architectural impact. It is not a mandatory handoff for every focused change.

The review covers:

- Architectural guardrails.
- Component boundaries.
- Module responsibilities.
- Dependencies.
- Package structure.
- Technical debt.
- Maintainability.

Architectural deviations must be documented and either corrected or explicitly accepted.

## Step 4.8 – Implement internal merge workflow

Verify that the required internal reviews are completed before merging.

A pull request should not be considered ready merely because the Developer reports completion.

The required approvals must be visible in GitHub.

## Step 4.9 – Implement Business Owner acceptance

For work requiring business acceptance, the Business Owner verifies the delivered result after the relevant technical reviews and internal integration.

The Business Owner checks the original business requirements and acceptance criteria.

If the result is insufficient:

- The issue is reopened or updated.
- Additional requirements are recorded.
- The Product Owner adjusts the backlog.
- Further development is scheduled.

## Step 4.10 – Implement contribution to human repository

Once the agent organization's implementation has passed its internal review process:

- Create a contribution pull request.
- Link the relevant issue.
- Include a summary of the implementation.
- Include test results.
- Document relevant design decisions.

The human owner reviews and approves the contribution.

## Step 4.11 – Implement final reporting

The factory provides a final report containing:

- Original request.
- Implemented functionality.
- Relevant issues and pull requests.
- Architectural decisions.
- Tests performed.
- Review results.
- Known limitations.
- Outstanding work.

## Definition of Done

- [ ] A small, well-understood change can use a focused path with relevant checks and required review.
- [ ] A substantial feature can enter the full lifecycle.
- [ ] Business Owner can analyse business needs where needed.
- [ ] Product Owner can prepare actionable requirements and acceptance criteria.
- [ ] Architect can define technical design when the feature requires one.
- [ ] Developer can implement the feature.
- [ ] Independent testing and QA can be engaged when the scope or risk warrants them.
- [ ] Architectural review can be engaged when architectural impact warrants it.
- [ ] Required internal review and merge controls work for both paths.
- [ ] Business Owner can accept or reject the result when business acceptance is required.
- [ ] The human owner receives a contribution PR when appropriate and can approve it.
- [ ] The factory provides a final report proportionate to the work.

**Milestone: Both focused changes and warranted full feature cycles are handled appropriately.**

# Phase 5 – Continuous improvement and organizational learning

## Objective

Ensure that the factory improves over time and that agents retain behavioural corrections between executions.

## Step 5.1 – Implement feedback recording

Create a consistent feedback format.

Feedback should contain:

- Agent identity.
- Role.
- Project.
- Reference to the relevant issue or PR.
- Description of the observed problem.
- Expected behaviour.
- Suggested correction.
- Classification.
- Review status.

## Step 5.2 – Implement feedback classification

Classify feedback into:

- Individual implementation correction.
- Agent-specific behavioural feedback.
- Role-specific guidance.
- Project-specific engineering rule.
- Organization-wide standard.
- Security requirement.

## Step 5.3 – Implement knowledge updates

Allow agents to propose changes to persistent knowledge.

Knowledge changes must be submitted through GitHub PRs.

Relevant reviews must be completed before adoption.

## Step 5.4 – Validate persistent learning

Test a complete feedback cycle:

1. A Developer makes a recurring mistake.
2. QA identifies the problem.
3. The Developer receives corrective feedback.
4. The correction is classified.
5. Persistent Developer knowledge is updated.
6. The updated knowledge is committed.
7. A new Developer execution receives the correction.
8. The same mistake is avoided.

This test is particularly important.

The system must demonstrate that learning survives the termination of the original execution.

## Step 5.5 – Introduce organizational improvement proposals

Allow agents to propose improvements to:

- Role definitions.
- Engineering standards.
- Development processes.
- Architecture.
- Security guidelines.
- Organizational structure.

The human owner retains approval authority over important organizational and security changes.

## Definition of Done

- [ ] Feedback can be recorded.
- [ ] Feedback can be classified.
- [ ] Persistent knowledge can be updated.
- [ ] Knowledge changes are reviewed.
- [ ] New executions receive updated knowledge.
- [ ] A behavioural correction survives multiple execution cycles.
- [ ] Agents can propose organizational improvements.

# Phase 6 – Security and operational reliability

## Objective

Improve the security, reliability and auditability of the factory based on experience from actual development workflows.

Security improvements must not compromise the simplicity of the initial architecture.

## Step 6.1 – Evaluate role-specific GitHub permissions

Investigate:

- GitHub Apps.
- Fine-grained personal access tokens.
- Dedicated bot identities.
- Role-specific permissions.
- Short-lived credentials.

Determine the most maintainable approach for granting different permissions to different roles.

## Step 6.2 – Improve secret management

Evaluate a controlled credential management mechanism.

Requirements:

- Credentials are never stored in Git.
- Credentials are never included in agent prompts.
- Credentials are not written to shared knowledge.
- Only authorized executions receive credentials.
- Credentials can be revoked.
- Credential access is auditable where possible.

## Step 6.3 – Improve execution isolation

Review the existing runtime isolation model.

Verify:

- Workspace separation.
- Runtime permissions.
- Shared storage access.
- Credential injection.
- Network access.
- Container capabilities.
- Access to host resources.

Do not revisit established rootless Docker implementation details without a concrete new issue.

## Step 6.4 – Introduce execution recovery

Improve handling of:

- Interrupted conversations.
- Failed agent executions.
- LLM inference failures.
- Network interruptions.
- GitHub API errors.
- Duplicate execution requests.
- Failed pull request operations.

The system must not lose task state when an execution fails.

## Step 6.5 – Improve authorization and approval

Introduce explicit policies for sensitive operations.

Examples:

- Merging protected branches.
- Deleting important branches.
- Changing repository permissions.
- Changing security policies.
- Modifying organizational governance.

Use GitHub permissions and branch protection wherever possible.

## Step 6.6 – Improve auditability

Ensure that important operations can be traced to:

- Agent identity.
- Execution.
- GitHub Issue.
- Repository.
- Pull request.
- Review.
- Authorization decision.

## Definition of Done

- [ ] Role-specific credential strategy documented.
- [ ] Secret handling reviewed.
- [ ] Execution isolation verified.
- [ ] Failure recovery tested.
- [ ] Duplicate dispatch prevention implemented.
- [ ] Protected operations have appropriate authorization.
- [ ] Important actions are traceable.

# Phase 7 – Parallel execution and scalability

## Objective

Expand the factory beyond sequential execution when inference resources permit.

Parallel execution must preserve the existing organizational and collaboration model.

## Step 7.1 – Introduce configurable concurrency

Allow the coordinator to configure:

- Maximum concurrent executions.
- Resource limits.
- Agent scheduling priorities.
- Execution timeouts.
- Cancellation policies.

## Step 7.2 – Introduce dependency-aware scheduling

The scheduler should understand task dependencies.

Independent tasks may run simultaneously.

Dependent tasks must wait for their prerequisites.

Examples:

- Frontend and backend implementation may run in parallel after architecture and interfaces are agreed.
- Testing must wait for a sufficiently complete implementation.
- Final QA must wait for required test results.

## Step 7.3 – Evaluate specialist development roles

Evaluate whether additional developer roles improve throughput.

Potential specializations:

- Backend Developer.
- Frontend Developer.
- UI/UX Designer.
- Database Specialist.
- Infrastructure/DevOps Engineer.
- Security Specialist.

Do not introduce specialization simply because a human software company would have these positions.

Measure coordination overhead against actual productivity gains.

The Full-Stack Developer remains the default where specialization does not provide a clear advantage.

## Step 7.4 – Improve project scalability

Support:

- Multiple development projects.
- Multiple repositories.
- Multiple agent identities.
- Independent project backlogs.
- Shared organizational standards.
- Project-specific knowledge.

## Definition of Done

- [ ] Parallel executions work.
- [ ] Concurrency limits are respected.
- [ ] Task dependencies are respected.
- [ ] Resource conflicts are handled.
- [ ] Multiple projects can be managed.
- [ ] Additional roles can be introduced without architectural redesign.

# Phase 8 – Organizational autonomy

## Objective

Establish a mature development organization that can manage and improve itself with limited human intervention.

## Step 8.1 – Autonomous backlog management

Agents should be able to:

- Analyse incoming requests.
- Identify missing information.
- Create and structure issues.
- Prioritize work.
- Identify dependencies.
- Propose sprint scope.
- Identify unproductive or blocked work.

The human owner retains strategic direction.

## Step 8.2 – Autonomous quality management

The factory should continuously evaluate:

- Defect trends.
- Test coverage.
- Review quality.
- Technical debt.
- Security issues.
- Delivery reliability.
- Repeated behavioural mistakes.

## Step 8.3 – Organizational self-improvement

Agents should be able to:

- Identify inefficient processes.
- Propose improved workflows.
- Improve role instructions.
- Update engineering standards.
- Improve documentation.
- Propose architectural improvements.

Changes remain traceable and subject to appropriate governance.

## Step 8.4 – External collaboration

The factory should support contributions from:

- Human developers.
- Other AI development organizations.
- External autonomous agents.
- Open-source communities.

All contributions are handled through GitHub and the established review process.

## Step 8.5 – Factory self-development

The factory should be able to develop and maintain its own software, documentation and organizational infrastructure.

It should use the same development workflow for itself as it uses for external projects.

The long-term objective is a continuously improving software development organization in which humans focus primarily on vision, strategy, governance and stakeholder relationships.

## Definition of Done

This phase does not have a single completion date.

It represents the long-term direction of the project.

# 4. Initial implementation priorities

The following tasks should be tackled first.

| Priority | Task | Phase |
|---|---|---|
| P0 | Complete organizational documentation | 0 |
| P0 | Define agent roles and common instructions | 1 |
| P0 | Investigate OpenHands Automation | 2 |
| P0 | Validate OpenHands execution configuration | 2 |
| P0 | Establish GitHub issue and PR workflow | 3 |
| P1 | Implement sequential execution dispatching | 2 |
| P1 | Demonstrate focused changes and a warranted full feature cycle | 4 |
| P1 | Implement persistent behavioural feedback | 5 |
| P2 | Improve credential separation | 6 |
| P2 | Improve execution recovery and monitoring | 6 |
| P3 | Introduce parallel execution | 7 |
| P3 | Evaluate specialist development roles | 7 |
| P4 | Introduce greater organizational autonomy | 8 |

# 5. Working method

The roadmap is a living document.

It should be updated as implementation progresses and new information becomes available.

## 5.1 GitHub Issues

Each concrete implementation task should be represented by a GitHub Issue.

Issues should reference the relevant roadmap phase and step.

Large tasks should be decomposed into smaller, independently testable issues.

## 5.2 Progress tracking

GitHub Projects provides the operational view of progress.

The roadmap describes the intended direction; GitHub Issues and Projects describe the actual work.

The roadmap should not become a second task management system.

## 5.3 Architectural changes

If implementation reveals that an architectural decision is incorrect:

1. Document the problem.
2. Evaluate alternatives.
3. Propose an architectural change.
4. Update the relevant ADR.
5. Update this roadmap if necessary.

## 5.4 No premature implementation

A roadmap item does not automatically justify implementation.

Before starting a task:

- Verify that the requirement still exists.
- Check whether OpenHands or GitHub already provides the functionality.
- Identify dependencies.
- Define an acceptance criterion.
- Keep the implementation as small as possible.

## 5.5 Success criteria

The primary success criterion is not the number of agents, tools or services.

It is the ability of the factory to:

- Understand a software requirement.
- Plan the implementation.
- Produce high-quality code.
- Test and review its work.
- Deliver changes through pull requests.
- Learn from mistakes.
- Improve its own processes.
- Operate securely and reliably.
- Do so with decreasing human coordination effort.

The ultimate goal is a self-hosted AI software development organization that can continuously develop software and improve the factory itself.

- [ ] Agent organization is operational.
- [ ] GitHub authentication works.
- [ ] Issues can represent the work hierarchy.
- [ ] Projects provide workflow visibility.
- [ ] Internal pull requests work.
- [ ] Agent-to-agent reviews work.
- [ ] External contributions can be received.
- [ ] Issue association is part of the merge process.
- [ ] Human repository boundary is verified.

