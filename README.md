# AI Development Factory

An open-source, self-hosted AI software development organization built around OpenHands, GitHub and collaborative autonomous agents.

## 1. Vision

The AI Development Factory is an autonomous, AI-driven software development organization.

Its purpose is to develop, maintain and improve software through a team of specialized AI agents collaborating according to established software engineering and agile development practices.

The factory is not simply a collection of AI coding assistants. It is intended to operate like a software development company:

- It receives and analyses business requirements.
- It maintains a product backlog.
- It defines software architecture and technical designs.
- It plans and implements features.
- It tests and reviews its own work.
- It maintains engineering standards.
- It learns from mistakes and continuously improves its processes.
- It delivers reviewed software through GitHub pull requests.

A human owner acts as CEO/CIO, providing strategic direction, setting priorities and supervising the organization.

The factory should operate autonomously within its defined responsibilities while remaining transparent, auditable and open to human guidance.

**An important part of the vision is that the factory develops itself.**

Its architecture, organizational standards, agent definitions, workflows and documentation are maintained in public repositories and can be improved by the agents themselves and by external contributors.

The goal is to establish a reusable and extensible model for self-hosted AI software development organizations.

## 2. Core principles

### 2.1 Open organization

The factory's architecture, organizational definitions, agent roles, engineering standards and workflows are public.

External developers and other AI agents should be able to contribute to the factory and its projects.

GitHub is the primary collaboration platform.

### 2.2 OpenHands-first

OpenHands is the preferred environment for agent execution and software development.

Existing OpenHands capabilities should be used wherever practical.

Custom infrastructure should only be introduced when existing functionality does not adequately meet our requirements.

### 2.3 Persistent agent identity, temporary execution

An agent's execution environment is temporary, but its identity, organizational instructions and knowledge are persistent.

Each agent has:

- A defined organizational role.
- Persistent instructions and responsibilities.
- Access to organizational standards.
- Access to relevant project knowledge.
- Persistent behavioural feedback and lessons learned.
- An execution history.

Individual tasks are executed in separate OpenHands conversations and isolated runtime environments.

A new execution must receive the current knowledge relevant to its role and project.

### 2.4 Autonomous collaboration

Agents should be able to:

- Assign and delegate work.
- Exchange information asynchronously.
- Create and update tasks.
- Review each other's work.
- Challenge requirements and propose alternatives.
- Identify technical debt and organizational weaknesses.
- Improve their own processes and knowledge.

The system should not require the human owner to coordinate every individual development action.

### 2.5 Continuous improvement

Corrections and feedback must not be forgotten when an agent's execution environment is terminated.

Relevant lessons should be recorded and incorporated into persistent organizational or role-specific knowledge.

Knowledge changes should be version-controlled and reviewable.

The factory must be able to improve its own engineering standards, processes and role definitions through the same contribution workflow used for software development.

### 2.6 Security and least privilege

Security and isolation are fundamental requirements.

- Agent executions have isolated workspaces and runtimes.
- Credentials are never stored in prompts, shared documentation or conversation history.
- Secrets are injected into authorized runtimes through controlled mechanisms.
- Agents receive only the access necessary for their responsibilities.
- The human owner's repositories are isolated from the agents' credentials.
- Protected operations follow explicit authorization policies.
- Shared information is provided through controlled interfaces.

The system must never rely on prompt instructions alone as a security boundary.

### 2.7 KISS and reuse

Prefer existing standards and functionality.

In particular:

- GitHub should provide project management and collaboration.
- OpenHands should provide agent execution and automation wherever possible.
- Markdown and Git should provide human-readable, version-controlled organizational knowledge.
- Custom services should remain small and focused.

Avoid duplicating functionality that already exists in GitHub or OpenHands.

## 3. Organizational model

The factory operates as an agile software development organization.

The initial roles are:

| Role | Responsibilities |
|---|---|
| Business Owner | Defines business needs, requirements and business acceptance. Acts as the contact point for customer feedback. |
| Product Owner | Maintains the backlog, prepares specifications, defines acceptance criteria, prioritizes work and coordinates sprint scope. |
| Architect | Defines system architecture, components, modules, interfaces, package structure and architectural guardrails. Monitors technical debt and architectural compliance. |
| Full-Stack Developer | Implements features and fixes, creates unit tests, follows engineering standards and manages development branches and pull requests. |
| Tester | Defines and executes automated tests, performs integration testing and reports defects. |
| QA | Independently reviews implementation quality, security, test results and acceptance criteria. |
| Scrum Master | Facilitates the development process, identifies impediments and monitors workflow health. |

The initial Developer role is full-stack.

Backend, frontend, UI/UX and other specialist capabilities may be introduced when justified, but should not initially become separate permanent organizational roles.

The Scrum Master may initially be partially implemented through coordinator functionality.

## 4. Technical architecture

The factory consists of four principal parts.

### 4.1 OpenHands

OpenHands provides the execution environment for the agents.

Relevant components:

- **Agent Server:** Manages conversations, workspaces, tools and agent execution.
- **Agent Canvas:** Provides a user-facing interface for managing and inspecting agent activity.
- **OpenHands Automation:** Provides scheduling, webhooks, run history and execution dispatching, subject to validation of self-hosted capabilities.

Each agent execution receives its own conversation and isolated runtime.

Agent execution is initially sequential because of limited inference capacity. The architecture should support configurable parallel execution in the future.

### 4.2 GitHub

GitHub is the primary platform for project management, collaboration and source control.

The agents' GitHub organization is the primary development organization.

It owns:

- Development repositories.
- GitHub Issues.
- GitHub Projects.
- Pull requests and reviews.
- The engineering handbook.
- Organizational and project documentation.

Use native GitHub functionality wherever possible.

The intended work hierarchy is:

Epic → Feature → Story → Implementation tasks.

Use GitHub's native parent/sub-issue relationships where available, without introducing unnecessary custom issue types or elaborate project management schemas.

GitHub Issues and Projects are the primary interfaces through which humans and agents communicate and coordinate work.

### 4.3 Engineering knowledge

Organizational knowledge is maintained primarily as Markdown files in public Git repositories.

It includes:

- Organizational principles.
- Role definitions and instructions.
- Engineering standards.
- Security policies.
- Coding standards.
- Architecture documentation.
- Development workflows.
- Behavioural feedback.
- Lessons learned.
- Reusable templates.

Git provides history, review and versioning.

GitHub PRs are used to propose and review changes to organizational knowledge.

### 4.4 Development Coordinator

The coordinator is a lightweight orchestration component responsible for coordinating the organization.

Its responsibilities include:

- Agent registry and identity configuration.
- Agent execution lifecycle.
- Scheduling and resource coordination.
- Task dispatching where needed.
- Knowledge distribution.
- Behavioural feedback processing.
- Execution status and reporting.
- Workflow monitoring.
- Authorization and approval coordination.

The coordinator should reuse OpenHands functionality wherever possible. A custom coordinator should only fill gaps not covered by OpenHands and GitHub.

**The coordinator coordinates the team; it is not the team's brain.**

Agents remain responsible for reasoning, planning and proposing solutions within their roles.

## 5. GitHub ownership and repository boundaries

There are two distinct trust domains.

### Agent organization

The agents own and manage their development repositories.

They can autonomously:

- Create branches.
- Commit and push changes.
- Create pull requests.
- Review and approve other agents' pull requests.
- Merge internally approved changes.
- Manage issues and projects.
- Accept external contributions.

External human developers and foreign agents may contribute to these repositories.

All incoming contributions must be tracked through an existing GitHub Issue before merging.

The receiving organization is responsible for reviewing and accepting external contributions.

### Human owner's organization

The human owner's repositories are protected upstream repositories and backups during the initial development phase.

Agents have no direct repository access.

Their only means of contributing is through pull requests from their development repositories or forks.

The human owner reviews and approves these contributions.

The long-term goal is for the agent organization to become the primary source of truth, with the human-owned repositories serving as backups or mirrors where appropriate.

## 6. Knowledge and behavioural improvement

Persistent agent knowledge is a fundamental architectural requirement.

Knowledge is divided into:

- Organizational knowledge: applies to all agents.
- Role knowledge: applies to all agents performing a particular role.
- Project knowledge: applies to a specific project.
- Agent-specific feedback: observations and corrections concerning an individual agent identity.

For example, if a Developer repeatedly forgets authorization checks, the correction should become persistent Developer knowledge rather than being repeated in every task.

Feedback must distinguish between:

- Corrections to an individual implementation.
- Behavioural corrections.
- Project-specific engineering rules.
- Organization-wide standards.

Not every observation automatically becomes a permanent rule. Knowledge changes should be evaluated, appropriately scoped and version-controlled.

## 7. Security model

The existing infrastructure is based on Linux, Docker and rootless Docker.

The deployed OpenHands runtime has been adapted to support rootless Docker operation and has already been tested for conversation persistence, workspace operations and Git functionality.

These existing implementation changes are considered established infrastructure and are outside the scope of the initial multi-agent architecture work.

Security requirements for the factory:

- Independent execution environments.
- No unrestricted host filesystem access.
- No implicit workspace sharing.
- Explicitly controlled access to shared knowledge.
- Credential isolation.
- Least-privilege GitHub access.
- No secrets in prompts, logs or shared memory.
- Review and approval requirements for protected operations.
- Auditable execution and organizational changes.

The existing rootless Docker implementation and its submitted [upstream PR](https://github.com/OpenHands/software-agent-sdk/pull/7614) should not be revisited unless a new issue arises.

## 8. Execution workflow

The workflow is proportional to the change. Small, well-understood fixes and documentation changes use a focused path: clarify the task, make the change, run relevant checks and obtain the required review. They do not automatically require every organizational role or a full feature lifecycle.

Substantial, cross-cutting, ambiguous or high-risk work uses the full feature development workflow:

1. A user or external contributor creates a feature request as a GitHub Issue.
2. Business Owner analyses the business requirement.
3. Product Owner prepares the specification, acceptance criteria and backlog structure.
4. Architect defines the technical design, modules, interfaces and architectural constraints.
5. Developer creates a feature branch and implements the feature.
6. Tester develops and executes automated tests.
7. QA reviews the implementation and verifies acceptance criteria.
8. Architect performs the required architectural review.
9. Internal pull requests are approved and merged according to review policy.
10. A contribution pull request is created against the human owner's repository when appropriate.
11. Business Owner verifies the delivered functionality.
12. The human owner receives a report of the completed work.

Choose the workflow based on impact, complexity, uncertainty, security implications and reversibility. Involve additional roles when the change warrants their expertise, and escalate to the fuller workflow if material risks or scope emerge during implementation. Required pull request reviews and security controls still apply to every change.

Rejected reviews and additional requirements result in new or updated tasks and further execution cycles.

Behavioural feedback is recorded and incorporated into persistent knowledge where appropriate.

## 9. Implementation strategy

Development of the factory itself will be incremental.

The initial priorities are:

1. Establish this public repository and its architectural documentation.
2. Define organizational roles and persistent agent knowledge.
3. Validate OpenHands Agent Server, Agent Canvas and Automation integration.
4. Establish GitHub organization and repository workflows.
5. Implement a complete feature development workflow.
6. Introduce behavioural feedback and persistent improvements.
7. Improve automation, governance and failure recovery.
8. Introduce parallel agent execution when inference resources allow.

Each step must have a clear objective, implementation scope and test criteria.

Avoid unnecessary infrastructure and premature abstractions.

## 10. Architectural governance

The factory should be able to propose improvements to its own architecture, instructions, standards and processes.

However, organizational changes must remain traceable and reviewable.

Important architectural decisions should be documented separately in `docs/ARCHITECTURE.md` or associated Architecture Decision Records.

Security policy changes, role changes and changes to the development workflow should be reviewed before adoption.

The factory should remain open to contributions from external developers and other AI agents.

## 11. Project status

Current status:

- [ ] Organizational knowledgebase initialized.
- [ ] Agent roles formally defined.
- [ ] OpenHands Automation self-hosted integration validated.
- [ ] Persistent agent knowledge and feedback workflow implemented.
- [ ] GitHub agile development workflow established.
- [ ] Complete multi-agent feature workflow validated.

## 12. Instructions for future development discussions

When working on this project, treat this README and the associated architecture documentation as the authoritative context.

The following working principles apply:

- Discuss architecture before implementation.
- Prefer existing OpenHands and GitHub functionality.
- Do not introduce unnecessary infrastructure.
- Preserve the existing rootless Docker implementation.
- Work incrementally and test every step.
- Do not assume details of the existing deployment without verification.
- Check current OpenHands and GitHub documentation and source code when needed.
- Explain trade-offs and alternatives.
- Give precise repository and file paths for implementation instructions.
- Maintain backward compatibility where practical.
- Keep organizational knowledge human-readable and version-controlled.
- Preserve the distinction between persistent agent identity and temporary execution.
- Treat the agents' organization as the primary development environment.
- Never give agents access to the human owner's repositories.
- Never give up! Never surrender!

The long-term objective is a self-hosted, autonomous and continuously improving AI software development organization that produces high-quality software through collaborative agents, transparent engineering processes and GitHub-based development workflows.
