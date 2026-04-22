# Result Examples

Human-only examples showing the difference between answering normally and answering with the `prd` skill.

## Example 1

### Prompt

```text
Turn this conversation into a PRD.
```

### Without Skill

```text
This feature is about improving onboarding. The team wants a clearer flow for new users, better visibility into setup progress, and fewer support issues. A document describing the requirements, user journey, and acceptance criteria would help align implementation.
```

### With `prd`

```markdown
# Onboarding Progress Tracking

## Problem

New users do not know how far they are through setup, which creates confusion and increases support requests.

## Goal

Give new users clear, step-by-step onboarding progress so they can complete setup without assistance.

## Users

- New workspace admins completing initial setup

## Requirements

### Must have (P0)
- [ ] Show the current onboarding step
- [ ] Show remaining required steps
- [ ] Persist progress if the user leaves and returns

### Should have (P1)
- [ ] Show estimated completion time

### Won't have (this version)
- Personalized onboarding paths

## User flows

1. User creates a workspace
2. System shows the onboarding checklist
3. User completes setup steps one by one
4. System updates progress after each completed step

## Edge cases

- What happens if setup is interrupted midway?
- What if a step fails due to a permissions error?

## Open questions

- [ ] Should onboarding progress be shared across multiple admins?

## Out of scope

- Role-specific onboarding variants

## Acceptance criteria

- [ ] Given a new workspace, when the admin opens onboarding, then the current required steps are visible
- [ ] Given a completed step, when the page refreshes, then progress remains accurate
```

## Example 2

### Prompt

```text
Write a PRD from this thread, but do not make up missing details.
```

### Without Skill

```text
You could write a PRD that includes the goal, users, requirements, and acceptance criteria. If some details are missing, you should probably ask follow-up questions or make reasonable assumptions.
```

### With `prd`

```markdown
# Bulk User Import

## Problem

Admins need a way to import many users from CSV instead of creating accounts one by one.

## Goal

Allow admins to submit a CSV and track the import status.

## Users

- Workspace admins

## Requirements

### Must have (P0)
- [ ] Accept CSV upload
- [ ] Validate required headers
- [ ] Process users asynchronously
- [ ] Show import status

### Should have (P1)
- [ ] [TBD]

### Won't have (this version)
- [TBD]

## User flows

1. Admin uploads a CSV file
2. System validates the file
3. System starts background processing
4. Admin checks import progress

## Edge cases

- What happens when headers are invalid?
- What if some rows are valid and others fail?

## Open questions

- [ ] [TBD] What row-level error reporting should admins receive?
- [ ] [TBD] What is the maximum supported CSV size?

## Out of scope

- [TBD]

## Acceptance criteria

- [ ] Given a valid CSV, when an admin uploads it, then an import record is created and processing begins
- [ ] Given an invalid header row, when the CSV is submitted, then the import is rejected with a validation error
```

## Example 3

### Prompt

```text
Create a one-page PRD for the feature we just scoped.
```

### Without Skill

```text
Here is a short summary of the feature: users want easier report sharing, especially by link, and the product should make that simpler while keeping access under control.
```

### With `prd`

```markdown
# Shareable Report Links

## Problem

Users cannot easily share reports with teammates without exporting files manually.

## Goal

Enable users to share reports through secure links with clear access rules.

## Users

- Internal team members who consume reports
- Report owners who need to distribute insights quickly

## Requirements

### Must have (P0)
- [ ] Generate a shareable link for a report
- [ ] Restrict access to authorized viewers
- [ ] Allow report owners to revoke access

### Should have (P1)
- [ ] Expiring links

### Won't have (this version)
- Public anonymous links

## User flows

1. User opens a report
2. User clicks Share
3. System generates a secure link
4. Recipient opens the link and sees the report if authorized

## Edge cases

- What happens if a revoked link is used?
- What if the recipient does not have permission?

## Open questions

- [ ] Should access be user-based, team-based, or both?

## Out of scope

- Report editing through shared links

## Acceptance criteria

- [ ] Given a report owner, when they generate a link, then the link grants access only to allowed viewers
- [ ] Given a revoked link, when a recipient opens it, then access is denied
```
