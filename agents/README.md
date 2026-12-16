# Agent Definitions

This directory contains the organizational definitions, instructions and shared knowledge required to operate the AI Development Factory.

## 1. Agent identity

An agent's identity is independent of its individual execution environment.

Each agent has:

- A defined organizational role.
- Common organizational instructions.
- Role-specific instructions.
- Access to relevant project documentation.
- Persistent behavioural knowledge.

OpenHands executions are temporary. Agent identity and knowledge are persistent.

## 2. Directory structure

    agents/
    |
    +-- README.md
    +-- COMMON.md
    |
    +-- roles/
    |   +-- README.md
    |   +-- BusinessOwner.md
    |   +-- ProductOwner.md
    |   +-- Architect.md
    |   +-- Developer.md
    |   +-- Tester.md
    |   +-- QA.md
    |   +-- ScrumMaster.md
    |
    +-- knowledge/
        +-- README.md

Additional knowledge directories may be introduced when actual requirements justify them.

## 3. Instruction composition

Every OpenHands execution receives a combination of:

1. Common organizational instructions.
2. Instructions for the assigned role.
3. Relevant project-specific instructions.
4. Relevant architectural decisions and engineering standards.
5. Applicable persistent behavioural feedback.
6. Task-specific context.

Only relevant information should be included in an execution.

Avoid loading the entire organizational knowledgebase into every agent.

## 4. Persistent knowledge

Knowledge must survive the termination of individual executions.

The authoritative source is the factory and project documentation stored in Git repositories.

Agents must not rely on conversation history as the only source of important knowledge.

Behavioural corrections and lessons learned should be recorded in the appropriate knowledge location and incorporated into instructions when appropriate.

Changes to organizational instructions are proposed and reviewed through GitHub Pull Requests.

## 5. Project-specific knowledge

Organizational instructions define how agents work.

Project repositories provide information about what they work on.

Project-specific knowledge includes:

- Architecture.
- Engineering standards.
- Development procedures.
- Requirements.
- Technical decisions.
- Known limitations.

Organizational and project-specific knowledge should remain separate.

## 6. Adding and modifying agents

New roles may be introduced when justified by practical experience.

Every role must have:

- A clear purpose.
- Defined responsibilities.
- Explicit authority and boundaries.
- Required input.
- Expected output.
- Collaboration expectations.
- A Definition of Done.

Changes to existing role definitions should be reviewed through GitHub Pull Requests.

## 7. Design principle

Agent definitions describe persistent organizational identity.

OpenHands provides the execution environment.

GitHub provides collaboration and persistent project records.

The coordinator manages execution and task assignment.

These responsibilities should remain separated so that the factory can evolve without tying organizational identity to a particular execution mechanism.
