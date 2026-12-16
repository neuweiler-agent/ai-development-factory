# Behavioural Feedback

## Purpose

This directory contains feedback about agent behaviour that may help prevent recurring mistakes and improve the development organization.

It contains organizational feedback only.

Project-specific defects, implementation details and technical discussions belong in the respective project repositories.

## When to record feedback

Record feedback when:

- An agent repeatedly makes the same mistake.
- An agent ignores established instructions.
- An agent demonstrates an undesirable working pattern.
- A correction should influence future executions.
- A problem reveals a gap in organizational instructions.

Do not create feedback entries for every minor code review comment.

## Feedback lifecycle

1. Observe undesirable behaviour.
2. Record the feedback.
3. Identify the affected role.
4. Evaluate whether existing instructions are sufficient.
5. Propose an improvement if necessary.
6. Review and approve the improvement.
7. Update the relevant role definition or common instructions.
8. Close the feedback item.

## Storage rules

- One Markdown file per significant feedback item.
- Use the filename format `YYYY-MM-DD-short-description.md`.
- Organize feedback by affected role.
- Reference the original project Issue or Pull Request using its URL.
- Never copy project-specific source code, secrets or confidential information.
- Remove project-specific details when extracting general lessons.

## Status values

- `OPEN`: Feedback recorded, not yet evaluated.
- `UNDER_REVIEW`: Being evaluated.
- `ACTION_REQUIRED`: An instruction or process improvement is needed.
- `RESOLVED`: Improvement implemented and reviewed.
- `REJECTED`: No organizational change required.

## Important distinction

Feedback is not automatically a new rule.

A single mistake may be an isolated incident.

Recurring mistakes or systemic problems should lead to improvements in persistent organizational knowledge.
