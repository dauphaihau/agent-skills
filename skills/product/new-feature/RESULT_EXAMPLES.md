# Result Examples

Human-only examples showing the difference between answering normally and answering with the `new-feature` skill.

## Example 1

### Prompt

```text
I need to add a bulk user import feature.
```

### Without Skill

```text
You could build a CSV upload flow, validate the file, process rows in the background, and then show import progress to the user. It would also be good to add tests and handle errors.
```

### With `new-feature`

```text
Before implementation, I need four scope points:
1. What user problem does bulk import solve?
2. What is the happy path from file upload to completion?
3. What does success look like when this ships?
4. What is explicitly out of scope for v1?

After that, I would:
- inspect existing import or background-job patterns in the codebase
- propose the public interface first, for example `POST /user-imports` plus import status polling/subscription
- write the first behavior test if the repo has test coverage
- implement in narrow chunks without expanding scope into unrelated admin tooling
```

## Example 2

### Prompt

```text
Add shareable report links.
```

### Without Skill

```text
We should add a way to generate report links, control permissions, and let users revoke access. Then we can update the UI and add tests.
```

### With `new-feature`

```text
First I would clarify the feature boundary:
- Who can create a shared link?
- Who should be able to open it?
- Is revocation required in v1?
- Are expiring links in scope or not?

Then I would explore the codebase for:
- existing report access patterns
- existing sharing or invite flows
- how permission checks are currently expressed

Proposed interface before build:
- `POST /reports/:id/share-links`
- `DELETE /report-share-links/:id`
- UI action: "Share report"

Only after interface approval would I move into tests and implementation.
```

## Example 3

### Prompt

```text
Build this new onboarding checklist feature end to end.
```

### Without Skill

```text
We can create the checklist UI, track completion state, and store the user’s progress so onboarding is easier to follow.
```

### With `new-feature`

```text
The right sequence is:
1. Clarify user problem, happy path, success criteria, and out-of-scope
2. Find similar progress-tracking patterns in the repo
3. Propose the public interface: data shape, persistence API, and UI entry points
4. Write the first failing behavior test if the repo already uses tests
5. Implement one logical slice at a time
6. Verify the feature works end to end and leaves no dead code behind

Key discipline:
- do not start coding before interface approval
- do not fold adjacent onboarding improvements into the same change unless they are part of the agreed scope
```

## Example 4

### Prompt

```text
What does this skill produce?
```

### Without Skill

```text
It helps add a new feature in a structured way.
```

### With `new-feature`

```text
It produces a staged feature delivery flow:
- clarified scope
- codebase exploration
- proposed public interface
- tests for behavior when applicable
- implementation in narrow chunks
- integration verification and cleanup
```
