# Agent Knowledge Management

## 1. Purpose

This directory contains persistent organizational knowledge that helps agents improve across executions and development projects.

Individual OpenHands executions are temporary.

Knowledge, behavioural corrections and organizational experience must survive their termination.

The objective is to prevent recurring mistakes, preserve experience and continuously improve the development organization.

## 2. Knowledge categories

We distinguish four categories.

### 2.1 Behavioural feedback

Corrections concerning the behaviour of individual roles.

Examples:

- Developer repeatedly forgets input validation.
- Tester does not adequately test negative scenarios.
- Architect introduces unnecessary abstractions.
- Product Owner creates stories without testable acceptance criteria.

Feedback should describe:

- Affected role.
- Observed behaviour.
- Expected behaviour.
- Relevant GitHub Issue or Pull Request.
- Suggested correction.

Feedback is initially a learning input, not automatically an organizational rule.

### 2.2 Lessons learned

Reusable knowledge derived from experience.

Examples:

- A particular implementation approach repeatedly causes problems.
- A testing strategy is insufficient for a certain type of application.
- A Git workflow improvement reduces integration conflicts.
- A specific OpenHands configuration has operational limitations.

Lessons learned should explain the context, observation and practical recommendation.

### 2.3 Role-specific knowledge

Persistent guidance applicable to a particular role.

Examples:

- Developer security practices.
- Tester regression testing procedures.
- Architect component design conventions.
- Product Owner backlog refinement practices.

When a lesson becomes sufficiently established, it may be incorporated into the relevant role definition.

### 2.4 Organizational standards

Approved rules that apply across projects and agents.

Examples:

- Security requirements.
- Git workflow conventions.
- Documentation standards.
- Pull Request requirements.
- Organizational collaboration rules.

Organizational standards must be reviewed and approved by the appropriate maintainers.

## 3. Proposed directory structure

    agents/
    +-- knowledge/
        +-- README.md
        |
        +-- feedback/
        |   +-- README.md
        |   +-- Developer/
        |   +-- Architect/
        |   +-- Tester/
        |   +-- QA/
        |
        +-- lessons-learned/
        |   +-- README.md
        |
        +-- standards/
            +-- README.md

Create additional files and directories only when actual knowledge needs to be recorded.

Avoid empty files and unnecessary categorization.

## 4. Feedback lifecycle

Behavioural feedback follows this lifecycle:

1. Observation
2. Recording
3. Classification
4. Evaluation
5. Correction proposal
6. Review and approval
7. Integration into persistent instructions
8. Verification in subsequent executions

Example:

A Developer repeatedly forgets to validate user input.

QA identifies the problem in a Pull Request.

The finding is recorded as behavioural feedback.

The Developer's instructions are reviewed.

If the existing security guidance is insufficient, an improvement is proposed.

After approval, the instruction becomes part of the persistent Developer knowledge.

Future Developer executions receive the updated instructions.

The objective is to eliminate recurring mistakes rather than repeatedly correct individual implementations.

## 5. Feedback format

Use a simple Markdown template.

Each significant feedback item should contain:

- Date.
- Affected role.
- Source Issue or Pull Request.
- Observation.
- Expected behaviour.
- Classification.
- Proposed improvement.
- Status.

Avoid recording unnecessary personal or execution-specific information.

Feedback should focus on observable behaviour and improvement.

## 6. Knowledge maintenance

Knowledge must remain useful and maintainable.

Therefore:

- Avoid duplicate rules.
- Avoid contradictory instructions.
- Prefer updating existing documentation.
- Remove obsolete guidance.
- Distinguish recommendations from mandatory requirements.
- Include context where a rule is not universally applicable.
- Link to relevant Issues, Pull Requests and ADRs.

Knowledge changes must be traceable through Git.

## 7. Ownership and approval

Agents may:

- Record observations.
- Propose lessons learned.
- Suggest instruction improvements.
- Create documentation Pull Requests.

Agents must not unilaterally introduce organization-wide security or governance requirements.

Approval follows the relevant repository contribution and review policies.

The human owner retains final authority over organizational governance.

## 8. Knowledge consumption

Before starting an execution, the coordinator should provide:

- Common instructions.
- Role-specific instructions.
- Relevant project documentation.
- Applicable architectural decisions.
- Relevant behavioural feedback.
- Relevant lessons learned.

Knowledge selection should be context-sensitive.

Do not load the entire knowledgebase into every execution.

## 9. Future evolution

The initial implementation uses Markdown files stored in Git.

This provides:

- Human-readable knowledge.
- Version history.
- Pull Request reviews.
- External contributions.
- No additional infrastructure.
- Easy maintenance.

Later, if experience demonstrates a need, we may introduce:

- Automated knowledge retrieval.
- Structured feedback management.
- Semantic search.
- SQLite indexing.
- MCP tools for knowledge access.
- Automatic context selection.

The Markdown files remain the authoritative source unless a deliberate architectural decision changes this.

## 10. Guiding principle

The factory should not make the same mistake repeatedly.

Every significant correction is an opportunity to improve the organization.

Knowledge belongs to the organization, not to an individual conversation or temporary agent execution.
