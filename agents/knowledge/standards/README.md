# Organizational Standards

## 1. Purpose

This directory contains approved organizational standards that apply across the AI Development Factory.

Standards define mandatory rules and conventions that agents must follow, independently of their individual roles or assigned projects.

They establish a consistent foundation for security, collaboration, engineering practices and organizational governance.

## 2. Scope

This directory is exclusively for organization-wide standards.

Examples:

- Security and credential handling.
- GitHub collaboration and contribution policies.
- Git and branching conventions.
- Documentation requirements.
- Pull Request procedures.
- Agent communication standards.
- Quality and engineering principles.

Project-specific engineering standards belong in the respective project repositories.

Role-specific instructions belong in `agents/roles/`.

Common behavioural instructions belong in `agents/COMMON.md`.

Avoid duplicating information between these locations.

## 3. Standards versus recommendations

Standards are mandatory unless explicitly stated otherwise.

Distinguish between:

- MUST: Mandatory requirement.
- MUST NOT: Prohibited behaviour.
- SHOULD: Recommended practice. Deviations require justification.
- MAY: Optional practice.

Use these terms consistently.

## 4. Creating and modifying standards

Agents may propose new standards or modifications.

The process is:

1. Identify a recurring organizational need or risk.
2. Create or update the proposed standard.
3. Explain the motivation and expected benefits.
4. Identify affected roles and processes.
5. Submit a GitHub Pull Request.
6. Obtain the required review and approval.
7. Merge the approved change.

Do not introduce organization-wide mandatory rules through unreviewed changes.

Security and governance standards require particular care.

## 5. Standard document structure

Each standard should contain:

- Purpose.
- Scope.
- Requirements.
- Responsibilities.
- Exceptions, if applicable.
- References to related standards.

Standards should be concise, actionable and unambiguous.

Avoid turning recommendations into unnecessary bureaucracy.

## 6. Exceptions

Exceptions to mandatory standards must be explicit.

An exception should document:

- The affected requirement.
- The reason for the exception.
- Associated risks.
- Scope and duration.
- Required approval.

Agents must not grant themselves exceptions to security or governance requirements.

## 7. Maintenance

Standards must evolve with the organization.

Periodically review them for:

- Relevance.
- Consistency.
- Conflicts.
- Redundancy.
- Security implications.
- Compatibility with the current factory architecture.

Obsolete standards should be updated or removed through reviewed Pull Requests.

## 8. Separation from project knowledge

Organizational standards must remain independent of individual project implementations.

Do not store:

- Project-specific architecture.
- Project-specific coding conventions.
- Project-specific credentials.
- Project-specific deployment instructions.
- Project-specific technical decisions.

Generalizable experience may be proposed as an organizational standard after appropriate review.

## 9. Guiding principle

Standards should protect the organization and improve consistency without unnecessarily restricting autonomous development.

Prefer a small number of clear, enforceable standards over extensive documentation that nobody follows.
