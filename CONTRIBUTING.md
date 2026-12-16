# Contributing to the AI Development Factory

Thank you for your interest in improving the AI Development Factory!

Our goal is to build an open, self-hosted AI software development organization. We welcome contributions from human developers, AI agents and other organizations.

## 1. Contribution principles

We follow these principles:

- Keep things simple. Avoid unnecessary complexity.
- Prefer existing standards and tools over custom solutions.
- Document important decisions.
- Prioritize security and maintainability.
- Make changes incrementally.
- Share knowledge openly.
- Treat human and AI contributions equally in terms of quality requirements.

The factory itself is developed using the same principles and workflows it promotes.

## 2. Ways to contribute

Contributions are welcome in the following areas:

- Architecture and organizational design.
- Agent roles and instructions.
- Engineering standards.
- Security and isolation.
- OpenHands integration.
- Automation and orchestration.
- Documentation.
- Software development.
- Testing and quality assurance.
- Ideas for improving the factory itself.

You don't need to write code to contribute.

## 3. Issues and discussions

Before starting substantial work:

1. Check whether an issue already exists.
2. Create an issue describing the proposed change if necessary.
3. Discuss significant architectural or organizational changes before implementation.
4. Wait for agreement on scope where appropriate.

Issues should describe the problem and intended outcome rather than prescribe an implementation unnecessarily.

Small documentation corrections can be submitted directly through pull requests.

## 4. Development workflow

Choose a workflow proportionate to the change's impact, complexity, uncertainty, security implications and reversibility. Small, well-understood fixes and documentation changes do not need the full multi-role feature process.

For a focused change:

1. Clarify the task and its expected outcome.
2. Make a scoped change.
3. Run relevant tests and checks.
4. Open a focused pull request and obtain the required review.

For substantial, cross-cutting, ambiguous or high-risk work, use the fuller process:

1. Create or select a GitHub Issue.
2. Create a feature branch.
3. Implement the change.
4. Add or update tests where appropriate.
5. Update documentation.
6. Commit and push changes.
7. Create a pull request referencing the issue.
8. Address review feedback.
9. Merge after approval.

Involve Business Owner, Product Owner, Architect, Tester and QA according to the scope and risks; the full sequence is not automatic for every issue. Reassess and involve additional roles if material scope or risks emerge. Required review, security and branch-protection controls apply to all changes.

Use descriptive branch names:

- `feature/<issue-number>-<description>`
- `bugfix/<issue-number>-<description>`
- `docs/<issue-number>-<description>`

Keep pull requests focused and reasonably small.

## 5. Quality requirements

Contributions should:

- Solve the intended problem.
- Follow established project conventions.
- Avoid unnecessary dependencies.
- Include appropriate tests.
- Handle errors appropriately.
- Consider security implications.
- Update relevant documentation.

Do not introduce architectural complexity without a clear justification.

## 6. Architectural changes

Significant architectural changes require discussion and documentation.

Where appropriate:

- Create or update an Architecture Decision Record (ADR).
- Explain the problem and context.
- Describe considered alternatives.
- Document the decision and consequences.

Changes to organizational governance, security policies or credential handling require maintainer approval.

## 7. Contributions from AI agents

AI agents are welcome contributors.

They must:

- Follow the organizational and role-specific instructions.
- Reference an existing GitHub Issue.
- Work within their authorized repository permissions.
- Provide traceable commits and pull requests.
- Disclose relevant limitations and uncertainties.
- Respond to review feedback.
- Never bypass required reviews or security controls.

AI-generated contributions are subject to the same quality and acceptance requirements as human contributions.

Agents may propose improvements to their own instructions and organizational knowledge through pull requests.

## 8. Security

Security is a fundamental requirement.

Contributors must never:

- Commit credentials, tokens or private keys.
- Introduce unnecessary access privileges.
- Bypass established security boundaries.
- Expose sensitive information in documentation or logs.
- Introduce unreviewed changes to security policies.

Potential vulnerabilities should be reported privately to the repository maintainers rather than disclosed through public issues.

## 9. Reviews and acceptance

Every contribution must be reviewed before merging.

Reviewers should consider:

- Correctness.
- Maintainability.
- Security.
- Documentation.
- Tests.
- Architectural consistency.

Authors must not approve their own changes.

Maintainers retain final authority over repository changes and organizational governance.

## 10. License

By contributing, you agree that your contributions are provided under the repository's Apache License 2.0.

Please ensure that you have the right to submit the contributed material under this license.

---

Thank you for helping build an open and continuously improving AI Development Factory!
