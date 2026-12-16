# AI Development Factory – Architecture

**Status:** Initial architecture
**Version:** 0.1
**Last updated:** 2026-12-16

## 1. Purpose

This document defines the technical architecture of the AI Development Factory.

It describes:

- The overall system architecture.
- The responsibilities of individual components.
- Agent identity and execution management.
- Communication and collaboration between agents.
- Persistent organizational knowledge.
- GitHub integration and repository boundaries.
- Security and isolation requirements.
- Development workflows.
- Extensibility and future architectural evolution.

This document complements the project's README.md.

The README describes the vision and objectives. This document describes the intended technical implementation.

The architecture is intentionally incremental. Not every component described here needs to exist in the initial implementation.

Architectural decisions should be implemented only when required by an actual use case.

## 2. Architectural vision

The AI Development Factory is a distributed, asynchronous, multi-agent software development organization.

Its architecture is based on three principal systems:

1. **OpenHands:** Agent execution and development environments.
2. **GitHub:** Collaboration, project management, source control and organizational knowledge.
3. **Development Coordinator:** Lightweight orchestration, scheduling and coordination.

The agents themselves provide the intelligence and decision-making capabilities.

The coordinator manages execution and organizational processes but should not become a central intelligence that makes all technical decisions.

The architecture should maximize the use of existing OpenHands and GitHub functionality.

Custom components should only be introduced where existing functionality does not satisfy a clearly identified requirement.

### 2.1 Fundamental architectural concept

The key distinction is:

**An agent's execution environment is temporary, but its identity, organizational instructions and knowledge are persistent.**

An agent is not defined by an individual OpenHands conversation or Docker container.

An agent is defined by:

- Its organizational identity.
- Its assigned role.
- Its responsibilities and authority.
- Its persistent instructions.
- Its access to organizational knowledge.
- Its behavioural feedback and lessons learned.
- Its project assignments.

Individual executions are temporary instances of that persistent identity.

This separation allows agents to restart, execute new tasks and use different environments without losing their organizational identity or accumulated knowledge.

## 3. High-level architecture

The system consists of the following logical components.

### 3.1 Human interface

The human owner acts as CEO/CIO.

Primary interaction takes place through GitHub:

- GitHub Issues for requests, requirements, feedback and discussions.
- GitHub Projects for backlog and workflow visibility.
- GitHub Pull Requests for reviewing and approving contributions.
- GitHub Discussions where appropriate for broader organizational discussions.

OpenHands Agent Canvas may provide an additional operational interface for inspecting and managing agent executions.

The human owner should not need to interact directly with internal coordination services during normal operation.

### 3.2 Agent organization

The agent organization contains the specialized organizational roles:

- Business Owner
- Product Owner
- Architect
- Full-Stack Developer
- Tester
- Quality Assurance
- Scrum Master

Each role has persistent instructions and access to the knowledge relevant to its responsibilities.

Roles define responsibilities, not necessarily separate software processes.

An individual agent execution is created when work needs to be performed.

### 3.3 OpenHands execution infrastructure

OpenHands provides:

- Agent execution.
- Conversation management.
- Runtime management.
- Workspace isolation.
- Tool access.
- Git operations.
- Access to development repositories.
- Execution history.

Each execution receives its own conversation and isolated runtime.

Multiple executions belonging to different roles must not automatically share workspaces.

Shared information is provided through GitHub or explicitly controlled knowledge interfaces.

### 3.4 GitHub collaboration infrastructure

GitHub provides:

- Source repositories.
- Issues and task tracking.
- Parent/sub-issue relationships.
- Project boards.
- Branches and commits.
- Pull requests.
- Code reviews.
- Discussions.
- Organizational documentation.
- Version-controlled agent instructions and engineering standards.

GitHub is the primary persistent collaboration and work-tracking platform.

### 3.5 Development Coordinator

The coordinator manages the execution lifecycle and organizational workflow.

Its responsibilities include:

- Maintaining the agent registry.
- Determining which agent role should handle a task.
- Dispatching work to OpenHands.
- Scheduling executions.
- Preventing conflicting executions.
- Tracking execution status.
- Providing agents with relevant persistent knowledge.
- Recording execution results.
- Monitoring workflow progress.
- Reporting impediments and failures.

The coordinator should use existing OpenHands Automation and Agent Server functionality wherever possible.

It should not duplicate GitHub's issue management, project management or source control functionality.

### 3.6 Organizational knowledge repository

A dedicated public repository contains the organizational definitions and persistent knowledge of the factory.

It is the authoritative source for:

- Organizational principles.
- Agent role definitions.
- Agent instructions.
- Engineering standards.
- Security requirements.
- Architectural documentation.
- Development processes.
- Behavioural feedback.
- Lessons learned.
- Reusable templates.

The repository is version-controlled and maintained through normal GitHub pull requests.

## 4. Architectural principles

### 4.1 OpenHands-first

OpenHands is the preferred execution platform.

Use its existing functionality for agent execution, conversations, runtime management and automation.

Do not implement a separate agent execution framework.

A custom coordinator may integrate with OpenHands but should not replace it.

### 4.2 GitHub-first collaboration

GitHub is the primary communication and collaboration platform.

Agents communicate asynchronously through:

- Issues.
- Issue comments.
- Pull requests.
- Pull request reviews.
- Commit history.
- Repository documentation.
- Project boards.

Avoid introducing a separate task management platform or communication system unless a concrete limitation justifies it.

### 4.3 Markdown-first knowledge

Organizational knowledge is stored in Markdown files in public repositories.

Benefits:

- Human-readable.
- Easy to maintain.
- Version-controlled.
- Easy to review.
- Accessible to external contributors.
- Independent of a particular database or application.
- Easily consumed by OpenHands agents.

A database may be introduced later for operational state, indexing or scheduling if required.

It must not become a competing source of truth for organizational knowledge.

### 4.4 Asynchronous communication

Agents do not need to be running simultaneously to collaborate.

One agent records its findings or delegates work through GitHub.

Another agent can process the task later.

This approach supports the current sequential inference infrastructure while allowing future parallel execution.

### 4.5 Sequential execution initially

Only one agent execution should consume the available inference resources at a time.

The coordinator is responsible for scheduling and enforcing this constraint.

The architecture must not assume that agents are permanently running.

### 4.6 Extensibility

The architecture should allow:

- Additional agent roles.
- Multiple developers.
- Multiple projects.
- Multiple development repositories.
- Different LLM providers.
- Different OpenHands execution backends.
- Parallel execution.
- Alternative coordination implementations.
- More granular credential management.

These capabilities should not require redesigning the organizational model.

### 4.7 No unnecessary infrastructure

Avoid introducing:

- A dedicated message broker.
- A separate project management application.
- A mandatory central MCP server.
- A custom database for information already managed by GitHub.
- A separate agent execution framework.
- Unnecessary microservices.

Prefer existing standards and services.
## 5. Agent identity and lifecycle

### 5.1 Persistent agent identity

An agent identity exists independently of its execution environment.

An identity consists of:

| Attribute | Description |
|---|---|
| Agent ID | Unique organizational identifier |
| Role | Assigned organizational responsibility |
| Instructions | Persistent role-specific instructions |
| Knowledge | Relevant organizational and project knowledge |
| Feedback | Persistent behavioural corrections and lessons |
| Permissions | Authorized tools and resource access |
| Status | Active, inactive or retired |

The initial implementation does not require a separate identity management service.

Agent definitions can be stored as Markdown files in the organizational knowledge repository.

The coordinator may maintain a lightweight registry if required for execution management.

### 5.2 Execution instances

An execution instance represents one concrete task performed by an agent.

For example:

- A Business Owner execution analyses a feature request.
- A Product Owner execution prepares acceptance criteria.
- An Architect execution creates a technical design.
- A Developer execution implements a feature.
- A Tester execution executes tests.
- A QA execution reviews a pull request.

Each execution has:

- An agent identity.
- A role.
- A task reference, normally a GitHub Issue.
- An OpenHands conversation.
- An isolated runtime and workspace.
- Relevant organizational instructions.
- Relevant project knowledge.
- An execution result.

Execution environments may be terminated after completion.

The resulting knowledge, task updates and deliverables remain persistent.

### 5.3 Execution lifecycle

The intended lifecycle is:

1. A task becomes available.
2. The coordinator determines the responsible role.
3. The coordinator selects the appropriate agent identity.
4. Relevant organizational and project knowledge is assembled.
5. An OpenHands execution is created.
6. The agent performs the task.
7. The agent records results in GitHub.
8. The coordinator evaluates the execution result and workflow state.
9. The execution is completed or marked as requiring further action.

The coordinator must retain enough execution information to recover from interrupted or failed runs.

### 5.4 Knowledge injection

Before an execution starts, the agent receives the applicable knowledge.

The initial knowledge hierarchy is:

1. Organizational instructions.
2. Role-specific instructions.
3. Project-specific architecture and standards.
4. Relevant previous feedback and lessons.
5. Task-specific requirements and context.

The amount of knowledge loaded should be relevant to the task.

Agents should not automatically receive every document in the organization.

The mechanism for providing knowledge may initially be implemented by reading Markdown files and including relevant content in the execution context.

The exact integration with OpenHands should be validated before custom mechanisms are introduced.

## 6. Agent roles and responsibilities

Roles define responsibilities and decision authority.

They do not necessarily correspond to permanently running processes.

### 6.1 Business Owner

Responsibilities:

- Receive business requests.
- Clarify business objectives.
- Define expected business outcomes.
- Maintain contact with stakeholders.
- Review delivered functionality.
- Evaluate customer satisfaction.
- Accept or reject business outcomes.

The Business Owner is responsible for business correctness, not technical implementation.

### 6.2 Product Owner

Responsibilities:

- Maintain the product backlog.
- Structure epics, features and stories.
- Ensure requirements are sufficiently specified.
- Define acceptance criteria.
- Prioritize work.
- Coordinate sprint scope.
- Resolve requirement ambiguities with the Business Owner and development team.

The Product Owner ensures that developers have sufficiently defined work.

### 6.3 Architect

Responsibilities:

- Define system architecture.
- Define component boundaries.
- Design modules and their responsibilities.
- Define package and directory structures.
- Define interfaces and dependencies.
- Establish architectural guardrails.
- Evaluate technology choices.
- Review architectural compliance.
- Identify and manage technical debt.
- Propose architectural improvements.

The Architect participates in feature planning before implementation and reviews the resulting implementation.

Architecture decisions should be documented and traceable.

### 6.4 Full-Stack Developer

Responsibilities:

- Analyse assigned stories.
- Discuss technical questions with the Architect and Product Owner.
- Create feature branches.
- Implement functionality.
- Create unit tests.
- Follow coding standards.
- Follow security requirements.
- Maintain code quality.
- Commit and push changes.
- Create internal pull requests.
- Respond to review feedback.
- Fix reported defects.

The initial implementation uses a full-stack Developer role.

Specialization into backend, frontend, UI/UX or other roles should only be considered when the workload and coordination requirements justify it.

### 6.5 Tester

Responsibilities:

- Analyse acceptance criteria.
- Define test scenarios.
- Create automated tests.
- Execute unit, integration and functional tests where appropriate.
- Identify defects.
- Record reproducible bug reports.
- Verify fixes.

The Tester should independently verify the implementation rather than simply relying on tests supplied by the Developer.

### 6.6 Quality Assurance

Responsibilities:

- Review implementation quality.
- Verify adherence to requirements.
- Review test coverage and results.
- Inspect security-sensitive changes.
- Verify engineering standards.
- Identify maintainability problems.
- Approve or reject implementations.

QA is an independent quality gate.

### 6.7 Scrum Master

Responsibilities:

- Monitor workflow health.
- Identify blocked tasks.
- Facilitate agile ceremonies.
- Ensure work is sufficiently prepared.
- Monitor sprint progress.
- Identify process improvements.
- Help resolve coordination problems.

Initially, some Scrum Master responsibilities may be implemented by the coordinator.

## 7. Development Coordinator

### 7.1 Purpose

The coordinator manages the operational aspects of the development organization.

It does not replace the reasoning capabilities of the individual agents.

The coordinator is responsible for making sure that the right work reaches the right agent at the right time.

### 7.2 Responsibilities

The coordinator provides:

- Agent registry.
- Execution dispatching.
- Execution scheduling.
- Resource management.
- Workflow state monitoring.
- Knowledge distribution.
- Execution status tracking.
- Failure detection and recovery.
- Reporting.
- Authorization checks for protected operations.

### 7.3 OpenHands integration

The coordinator should use OpenHands functionality wherever possible.

Preferred integration points:

- OpenHands Agent Server for conversation and execution management.
- OpenHands Automation for triggering and scheduling executions where suitable.
- Agent Canvas for operational visibility and human interaction where suitable.

The coordinator should not implement its own agent runtime.

The exact responsibilities of Agent Server, Automation and Agent Canvas must be validated against the deployed OpenHands version before implementation.

### 7.4 Scheduling

The initial scheduler supports sequential execution.

A task can be dispatched when:

- Its dependencies are satisfied.
- The required agent role is available.
- The inference infrastructure is available.
- The task has sufficient information.
- No conflicting execution is active.

The scheduler must prevent accidental duplicate dispatches.

An execution should have a unique identifier and a reference to its GitHub Issue.

### 7.5 Future parallel execution

Parallel execution may be introduced when inference resources permit.

The coordinator must then support:

- Configurable concurrency limits.
- Independent task scheduling.
- Dependency tracking.
- Resource-aware scheduling.
- Conflict detection.
- Execution cancellation.
- Recovery of interrupted tasks.

Parallelism should be introduced without changing the GitHub-based collaboration model.

## 8. Agent communication

### 8.1 Asynchronous communication model

Agents communicate asynchronously.

An agent does not need to contact another agent directly or wait for that agent to be running.

Instead, it records a request, result or delegation in GitHub.

The receiving agent processes the information during a subsequent execution.

### 8.2 Primary communication mechanisms

GitHub is the default communication mechanism.

| Mechanism | Purpose |
|---|---|
| Issues | Tasks, delegation, requirements and bug reports |
| Issue comments | Questions, feedback and progress reports |
| Pull requests | Proposed implementation changes |
| PR reviews | Technical and quality feedback |
| Repository Markdown | Persistent documentation and shared knowledge |
| GitHub Projects | Backlog and workflow visibility |

### 8.3 Agent delegation

An agent can delegate work by:

1. Identifying the required responsibility.
2. Creating a new issue or sub-issue, or updating an existing issue.
3. Describing the expected outcome.
4. Specifying dependencies and relevant context.
5. Assigning the appropriate role or agent.
6. Recording the delegation in the original issue.

The coordinator detects the new work and schedules an appropriate execution.

### 8.4 Agent responses

An agent must record its results in the relevant GitHub issue.

A result should include:

- Summary of work performed.
- Decisions made.
- Files or repositories affected.
- Tests performed.
- Outstanding questions.
- Identified risks.
- Follow-up tasks.
- Links to relevant pull requests.

This ensures that information survives the termination of an execution environment.

### 8.5 Direct agent-to-agent communication

Direct synchronous agent communication is not required.

Agents communicate through persistent artifacts.

This avoids dependencies on simultaneously running agents and simplifies execution scheduling.

### 8.6 MCP consideration

MCP is not a mandatory architectural component.

It may become useful as a standardized interface for exposing shared capabilities to OpenHands agents.

Potential future MCP tools include:

- Retrieving organizational knowledge.
- Looking up agent definitions.
- Recording behavioural feedback.
- Querying workflow state.
- Requesting task delegation.
- Reporting execution status.

However, these functions should not be duplicated if OpenHands and GitHub already provide suitable interfaces.

The initial implementation should use native GitHub and OpenHands capabilities.

An MCP server should only be introduced when a concrete integration requirement justifies it.

## 9. GitHub architecture

### 9.1 GitHub as the primary collaboration platform

GitHub is the central system for:

- Project management.
- Task tracking.
- Requirements.
- Development discussions.
- Source control.
- Code reviews.
- Contribution management.
- Organizational documentation.

The factory should use GitHub functionality as intended instead of implementing parallel systems.

### 9.2 Repository ownership

There are two separate trust domains.

**Agent organization**

The agent organization owns the development repositories.

Agents have the necessary permissions to manage their repositories and collaborate with other contributors.

**Human owner's organization**

The human owner's repositories are protected upstream repositories.

Agents have no direct access to these repositories.

The only contribution mechanism is a pull request.

### 9.3 Internal development workflow

Within the agent organization:

1. A Developer creates a feature branch.
2. The Developer implements the assigned story.
3. The Developer commits and pushes changes.
4. The Developer creates a pull request.
5. The Tester performs the required testing.
6. QA reviews the implementation.
7. The Architect verifies architectural compliance.
8. Another authorized agent reviews and approves the pull request.
9. The changes can be merged into the agent organization's development branch.

A Developer must not approve their own changes.

The required review process should be enforced through GitHub permissions and branch protection where available, rather than relying exclusively on agent instructions.

### 9.4 External contributions

The agent organization must also handle contributions from external developers and foreign agents.

External contributions are treated as regular development work.

Before an external pull request can be merged:

- An associated GitHub Issue must exist.
- The issue must describe the intended change.
- The contribution must be checked against the issue.
- The implementation must pass the required testing.
- QA must review the contribution.
- The Architect must review architectural implications where applicable.
- An authorized agent must approve the pull request.

A pull request without an associated issue must not be merged.

The organization must not automatically trust contributions merely because they originate from a known contributor.

### 9.5 Contributions to the human owner's repositories

The agent organization contributes to the human owner's repositories exclusively through pull requests.

The workflow is:

1. The agent completes development in its own repository.
2. The relevant internal reviews are completed.
3. The agent creates a contribution branch or fork as appropriate.
4. The agent creates a pull request against the human owner's repository.
5. The human owner reviews and approves or rejects the contribution.

Agents must never receive credentials that grant direct access to the human owner's repositories.

The human owner is the final authority for accepting contributions.

### 9.6 Git workflow

The initial development workflow follows conventional Git flow principles.

Recommended branch conventions:

- `main`: Stable development baseline.
- `develop`: Integration branch, if required by the project.
- `feature/<issue-number>-<description>`: Feature development.
- `bugfix/<issue-number>-<description>`: Bug fixes.
- `hotfix/<issue-number>-<description>`: Urgent fixes.

The exact branch model may be adapted to the repository.

Each feature branch must reference its associated GitHub Issue.

Commits should be meaningful and traceable.

Pull requests should reference the relevant issue and describe:

- The problem being solved.
- The proposed solution.
- Important implementation decisions.
- Tests performed.
- Known limitations.

### 9.7 GitHub Projects

GitHub Projects provides the backlog and workflow overview.

The intended hierarchy is:

Epic → Feature → Story → Implementation tasks.

Use GitHub's native issue hierarchy and project functionality wherever available.

Avoid custom issue types and unnecessary project configuration.

The initial workflow should work with standard GitHub Issues even if advanced project functionality is unavailable.

## 10. Persistent organizational knowledge

### 10.1 Knowledge repository

The factory maintains a dedicated public repository containing organizational definitions and knowledge.

The repository is the authoritative source for persistent agent knowledge.

The initial implementation uses Markdown files and Git.

No dedicated knowledge database is required.

### 10.2 Knowledge categories

Knowledge is divided into four categories.

**Organizational knowledge**

Applies to all agents.

Examples:

- Organizational principles.
- Security policies.
- Development processes.
- Communication standards.
- Definition of Done.

**Role-specific knowledge**

Applies to all agents performing a particular role.

Examples:

- Developer coding standards.
- QA review procedures.
- Architect design principles.
- Product Owner requirements standards.

**Project-specific knowledge**

Applies to a particular development project.

Examples:

- Project architecture.
- Component responsibilities.
- Technology choices.
- Coding conventions.
- Known limitations.
- Technical debt.

**Agent-specific feedback**

Contains observations and corrections concerning a particular agent identity.

Examples:

- Repeatedly forgetting to add unit tests.
- Inadequate error handling.
- Ignoring security requirements.
- Failing to update documentation.
- Poor Git branch management.

### 10.3 Knowledge hierarchy

When instructions conflict, the following priority applies:

1. Security and authorization policies.
2. Organizational standards.
3. Role-specific instructions.
4. Project-specific architecture and standards.
5. Agent-specific behavioural guidance.
6. Task-specific instructions.

Task-specific instructions cannot override security policies or authorization boundaries.

Conflicting requirements must be reported rather than silently resolved.

### 10.4 Behavioural feedback

Feedback must survive the termination of individual executions.

When an agent makes a mistake:

1. The issue or review identifies the problem.
2. The responsible agent receives corrective feedback.
3. The correction is classified.
4. A decision is made whether it represents an isolated implementation problem or a reusable lesson.
5. Reusable lessons are recorded in the appropriate knowledge category.
6. The knowledge change is reviewed and committed.
7. Future executions receive the updated instructions.

The system must avoid turning every isolated mistake into a permanent organizational rule.

Knowledge changes should be traceable and reviewable.

### 10.5 Self-improvement

Agents may propose improvements to:

- Their own role definitions.
- Organizational standards.
- Engineering procedures.
- Security guidelines.
- Development workflows.
- Architectural documentation.

Changes are submitted through normal GitHub pull requests.

Initially, changes to security policies and organizational governance require human approval.

The long-term goal is a factory that can improve its own organizational capabilities while retaining transparent governance.

### 10.6 Knowledge loading

At the beginning of an execution, the relevant knowledge is made available to the agent.

The initial implementation may use a Git checkout or read-only access to the knowledge repository.

The knowledge repository must not require direct access to another agent's workspace.

Knowledge should be supplied according to role and project relevance.

A future knowledge service or MCP interface may simplify retrieval, but is not required for the MVP.

## 11. Development workflow

### 11.1 Workflow selection

The factory must not run the complete multi-role feature lifecycle for every change. Select the lightest workflow that adequately manages the change's impact, complexity, uncertainty, security implications and reversibility. The person or agent triaging the work records the chosen path and rationale when the choice is not obvious.

- **Focused change:** Small, well-understood bug fixes, maintenance and documentation changes. The assigned agent clarifies the task, makes a scoped change, runs relevant checks and requests the required pull request review. Bring in another role only when its expertise is needed.
- **Coordinated change:** Work with multiple components, dependencies or meaningful acceptance criteria. The Product Owner clarifies scope; the Developer works with the relevant technical or testing roles as needed; review and verification cover the affected risks.
- **Full feature lifecycle:** New capabilities, substantial or cross-cutting changes, significant uncertainty, or work with material security, data-integrity or operational impact. Use the role sequence in section 11.2, tailoring the participants and review gates to the risks.

These are decision guides, not rigid size thresholds. If implementation reveals greater scope or risk than expected, pause and re-triage; move to a more coordinated path when warranted. Every change remains subject to repository permissions, required pull request reviews and security controls. A focused path does not mean bypassing review or merging one's own work.

### 11.2 Feature lifecycle

The full feature workflow, used when warranted, is:

1. Business Owner receives a request.
2. Business Owner clarifies business objectives.
3. Product Owner creates or updates the relevant GitHub issues.
4. Product Owner defines specifications and acceptance criteria.
5. Architect defines the technical design.
6. Developer implements the feature.
7. Tester develops and executes tests.
8. QA reviews implementation and test results.
9. Architect verifies architectural compliance.
10. Internal pull request is approved and merged.
11. Business Owner verifies the business outcome.
12. A contribution PR to the human owner's repository is created when appropriate.
13. The human owner reviews the contribution.
14. The final result is reported.

### 11.3 Review rejection

A rejected review does not terminate the workflow.

The responsible agent must:

- Analyse the feedback.
- Clarify misunderstandings if necessary.
- Create or update the relevant tasks.
- Implement corrections.
- Provide updated test results.
- Request another review.

The workflow continues until the required approvals are obtained or the task is escalated.

### 11.4 Additional requirements

If new requirements arise during development:

- The Product Owner evaluates their scope.
- The Business Owner confirms business relevance where necessary.
- The Architect evaluates technical implications.
- New stories or tasks are created as appropriate.
- Existing acceptance criteria are updated.
- Work is reprioritized.

New requirements must not silently expand the scope of an existing task.

### 11.5 Failures and blocked tasks

If an agent cannot complete a task:

- The execution reports the problem.
- The relevant GitHub Issue is updated.
- The task is marked as blocked or otherwise appropriately classified.
- The reason is documented.
- The coordinator determines whether another execution or role is required.
- The issue is escalated when human intervention is necessary.

Failed executions must not silently result in tasks being considered complete.

### 11.6 Definition of Done

For work using the full feature lifecycle, a feature is considered complete when:

- Requirements are implemented.
- Acceptance criteria are satisfied.
- Required tests have been created and executed.
- QA has approved the implementation.
- Architectural requirements have been verified.
- Required reviews have been completed.
- Documentation has been updated where necessary.
- The internal pull request has been merged.
- The Business Owner has accepted the business outcome.

The exact Definition of Done may be refined as the organization matures.

## 12. Security architecture

Security is a fundamental architectural requirement.

The system must preserve isolation between agent executions, repositories and organizational trust domains.

### 12.1 Execution isolation

Each OpenHands execution receives its own runtime and workspace.

Requirements:

- No unrestricted host filesystem access.
- No automatic access to other agent workspaces.
- No automatic sharing of conversation data.
- No unnecessary Linux capabilities.
- No implicit access to host services.
- Explicitly controlled access to shared resources.

The existing rootless Docker implementation provides the foundation for runtime isolation.

It is considered established infrastructure and should not be modified as part of the initial factory implementation.

### 12.2 Credential management

Credentials must be separated from agent instructions and organizational knowledge.

They must never be stored in:

- Markdown files.
- Git repositories.
- GitHub Issues.
- Pull request comments.
- Agent prompts.
- Shared knowledge.
- Application logs.

Credentials are injected into authorized execution environments through environment variables, SSH agent forwarding or another controlled secret injection mechanism.

The initial implementation uses the existing dedicated GitHub agent account and its SSH identity.

This identity must only have access to the agent organization's repositories.

The human owner's GitHub credentials must never be provided to agent executions.

### 12.3 Future credential model

The architecture should support more granular access control.

Potential future solutions include:

- GitHub Apps.
- Fine-grained personal access tokens.
- Dedicated bot identities.
- Role-specific credentials.
- Short-lived credentials.
- Centralized secret management.

The preferred long-term model is permission separation by role.

For example:

| Role | Intended GitHub permissions |
|---|---|
| Business Owner | Issues and project management |
| Product Owner | Issues, projects and backlog management |
| Architect | Repository read access, issues and PR reviews |
| Developer | Repository write access, branches and PR creation |
| Tester | Repository read access, test branches and issue reporting |
| QA | Repository read access, PR reviews and comments |
| Scrum Master | Issues, projects and workflow visibility |

These are logical target permissions, not a requirement to create separate GitHub identities immediately.

The initial implementation may use the existing agent account with broader permissions restricted to the agent organization.

### 12.4 Protected operations

Certain operations require explicit authorization.

Examples:

- Merging pull requests.
- Deleting important branches.
- Changing repository permissions.
- Modifying security policies.
- Changing organizational governance.
- Modifying protected repository settings.

GitHub permissions and branch protection should enforce these restrictions wherever possible.

The coordinator may additionally enforce workflow-specific authorization requirements.

Prompt instructions alone are not sufficient to protect destructive operations.

### 12.5 External contributions

External contributions are treated as untrusted input.

Agents must not automatically trust:

- Contributor identity.
- Pull request descriptions.
- Issue content.
- Code comments.
- Documentation.
- Instructions embedded in external repositories.

External contributions must undergo the same requirements and quality reviews as internal work.

Untrusted repository content must never be allowed to override organizational instructions or security policies.

### 12.6 Auditability

Important operations should be traceable.

The system should retain:

- Agent identity.
- Execution identifier.
- Associated GitHub Issue.
- Repository and branch.
- Pull request references.
- Review results.
- Execution outcome.
- Relevant authorization decisions.

GitHub history provides the primary audit trail for development work.

Additional execution records may be maintained by OpenHands or the coordinator.

## 13. Infrastructure and deployment

### 13.1 Existing infrastructure

The current infrastructure consists of:

- Linux host.
- Rootless Docker daemon.
- OpenHands Agent Server containers.
- Local inference server.
- GitHub repositories.
- Persistent conversation and runtime storage.

### 13.2 OpenHands execution

OpenHands Agent Server is the preferred execution environment.

A separate execution is created for each assigned task and role.

Execution configuration determines:

- LLM provider and model.
- Agent instructions.
- Runtime configuration.
- Workspace.
- Available tools.
- Credentials.
- Relevant knowledge.

The exact configuration mechanism must be verified against the deployed OpenHands version.

### 13.3 OpenHands Automation

OpenHands Automation is the preferred starting point for triggering and scheduling agent executions.

Its suitability for the following responsibilities must be investigated:

- Issue-triggered execution.
- Webhook-triggered execution.
- Scheduled execution.
- Execution history.
- Failure reporting.
- Sequential scheduling.
- Execution status retrieval.

Where Automation already provides the required functionality, the coordinator should use it.

Missing functionality may be implemented through a small integration component.

### 13.4 Agent Canvas

Agent Canvas is available in the existing environment.

It should be evaluated as a potential operational interface for:

- Monitoring agent activity.
- Inspecting executions.
- Managing conversations.
- Observing workflow progress.
- Interacting with the development organization.

It is not assumed to replace GitHub Issues or Projects.

Its exact role will be determined after practical evaluation.

### 13.5 Persistence

Persistence is divided into three categories.

**Organizational persistence**

Stored in GitHub repositories as Markdown and other version-controlled files.

Examples:

- Role definitions.
- Engineering standards.
- Architecture.
- Behavioural feedback.

**Development persistence**

Stored in GitHub.

Examples:

- Source code.
- Issues.
- Pull requests.
- Reviews.
- Project information.

**Execution persistence**

Managed by OpenHands and, where necessary, the coordinator.

Examples:

- Conversations.
- Runtime metadata.
- Execution history.
- Scheduling state.
- Failure and recovery information.

There is no requirement for a separate organizational knowledge database.

A lightweight SQLite database may be introduced later if the coordinator requires operational state that cannot reasonably be maintained by OpenHands or GitHub.

SQLite must not duplicate information already adequately represented in GitHub.

## 14. Initial MVP architecture

The MVP should implement the smallest useful version of the factory.

### 14.1 Components

| Component | MVP implementation |
|---|---|
| Agent execution | OpenHands Agent Server |
| Agent identity | Markdown role definitions |
| Organizational knowledge | Public GitHub repository |
| Project management | GitHub Issues |
| Workflow visibility | GitHub Projects |
| Source control | GitHub |
| Internal reviews | GitHub Pull Requests |
| Execution scheduling | OpenHands Automation, subject to validation |
| Coordination | Existing OpenHands capabilities plus minimal custom logic if required |
| Operational UI | GitHub and optionally Agent Canvas |
| Persistence | GitHub and OpenHands |
| Inference | Existing local inference infrastructure |

### 14.2 MVP limitations

The following are intentionally deferred:

- Multiple simultaneous agent executions.
- Separate GitHub identities for every role.
- Dedicated MCP coordination infrastructure.
- Complex agent-to-agent messaging.
- Advanced automated sprint planning.
- Dedicated knowledge databases.
- Automatic organizational policy changes.
- Fully autonomous repository permission management.

These capabilities can be introduced incrementally.

### 14.3 First operational milestone

The first meaningful milestone is demonstrating both a focused change path and a complete feature development cycle for work that warrants it. The full cycle is a capability for substantial work, not a required process for every issue.

For a substantial feature, the full workflow may be:

1. Business Owner.
2. Product Owner.
3. Architect.
4. Developer.
5. Tester.
6. QA.
7. Architect review.
8. Internal pull request and merge.
9. Business acceptance.
10. Final report.

The workflow should be executable sequentially, without requiring all agents to run simultaneously.

The human owner must be able to inspect every step through GitHub.

## 15. Architectural decisions

The following decisions establish the initial architectural baseline.

| ID | Decision | Status |
|---|---|---|
| ADR-001 | OpenHands is the primary agent execution environment. | Accepted |
| ADR-002 | GitHub is the primary collaboration and project management platform. | Accepted |
| ADR-003 | Organizational knowledge is maintained as Markdown in Git. | Accepted |
| ADR-004 | Agent identity is persistent and independent of execution environments. | Accepted |
| ADR-005 | Agent communication is asynchronous. | Accepted |
| ADR-006 | Sequential execution is used initially. | Accepted |
| ADR-007 | The coordinator should reuse OpenHands functionality. | Accepted |
| ADR-008 | MCP is optional and introduced only when justified. | Accepted |
| ADR-009 | The agent organization is the primary development environment. | Accepted |
| ADR-010 | The human owner's repositories are accessible only through pull requests. | Accepted |
| ADR-011 | Internal development requires independent reviews before merging. | Accepted |
| ADR-012 | External contributions require an associated GitHub Issue. | Accepted |
| ADR-013 | Persistent knowledge is stored in version-controlled Markdown. | Accepted |
| ADR-014 | SQLite is not required for the initial organizational knowledgebase. | Accepted |
| ADR-015 | Developer is initially a full-stack role. | Accepted |
| ADR-016 | The existing rootless Docker implementation remains unchanged. | Accepted |

### 15.1 Decisions requiring further investigation

The following questions remain open:

- Which OpenHands Automation features are available in the deployed self-hosted version?
- Can Automation provide all required execution scheduling and lifecycle management?
- What functionality does Agent Canvas provide for our intended operational workflow?
- How should role-specific instructions and knowledge be injected into executions?
- What is the simplest reliable mechanism for triggering executions from GitHub Issues?
- Which GitHub webhook events should initiate or update workflows?
- Does a lightweight custom coordinator need to be developed?
- What operational state, if any, needs to be stored outside GitHub and OpenHands?
- How should role-specific GitHub permissions be enforced in the future?
- Which operations require human approval?

These questions should be resolved through small technical investigations rather than speculative infrastructure development.

## 16. Architectural evolution

The architecture should evolve through incremental improvements.

### Stage 1 – Foundation

- Establish organizational documentation.
- Define roles.
- Establish engineering standards.
- Validate OpenHands integration.
- Establish GitHub workflows.

### Stage 2 – First autonomous team

- Implement the execution lifecycle.
- Connect GitHub Issues to agent execution.
- Implement sequential scheduling.
- Introduce persistent behavioural feedback.
- Demonstrate a focused change workflow and the first warranted full feature workflow.

### Stage 3 – Improved coordination

- Improve execution monitoring.
- Introduce reliable failure recovery.
- Improve task dependency management.
- Evaluate MCP where useful.
- Introduce more granular credentials.
- Improve operational visibility.

### Stage 4 – Scalability

- Introduce parallel execution.
- Support multiple projects.
- Support multiple developer agents.
- Improve resource-aware scheduling.
- Introduce additional specialist roles where justified.

### Stage 5 – Organizational autonomy

- Agents maintain their organizational knowledge.
- Agents propose improvements to their own processes.
- External contributors participate in improving the factory.
- The factory can maintain and develop itself.
- Human involvement focuses increasingly on strategic direction, governance and final oversight.

## 17. Architectural governance

This document is the authoritative description of the intended system architecture.

Changes should be made through reviewed GitHub pull requests.

Significant architectural changes should be recorded as Architecture Decision Records (ADRs).

An ADR should contain:

- Context.
- Problem statement.
- Considered alternatives.
- Decision.
- Consequences.
- Status.

The architecture must remain understandable and maintainable by human contributors.

The goal is not to build the most sophisticated multi-agent framework.

The goal is to build a reliable, secure and continuously improving AI software development organization using the simplest architecture that achieves the required capabilities.

