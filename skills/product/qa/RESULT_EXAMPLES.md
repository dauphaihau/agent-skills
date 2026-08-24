# Result Examples

Human-only examples showing the difference between answering normally and answering with the `qa` skill.

## Example 1

### Prompt

```text
The import screen says success, but half the users were not created.
```

### Without Skill

```text
That sounds like a bug in the import flow. You should capture what happened, what you expected, and the steps to reproduce so someone can investigate.
```

### With `qa`

```text
Two quick clarifiers:
1. Does this happen on every import or only some CSV files?
2. When it says success, does the import summary show any failed rows?

Draft issue:

## What happened

After submitting a user import, the import flow reports success even though only part of the CSV was actually applied and some users were not created.

## What I expected

The import result should accurately reflect whether all requested users were created, and partial failures should be clearly surfaced.

## Steps to reproduce

1. Open the user import flow
2. Upload a CSV containing multiple users
3. Submit the import
4. Observe a success result
5. Check the resulting user list and confirm that some expected users are missing

## Additional context

The main issue is misleading completion feedback: the import outcome appears fully successful even when the actual result is partial.

Next issue, or are we done?
```

## Example 2

### Prompt

```text
Checkout is broken: discount is wrong, success page never loads, and the confirmation email is missing.
```

### Without Skill

```text
There are several problems in checkout. It would probably be best to split them into separate issues for discounts, navigation, and email delivery.
```

### With `qa`

```text
This should be broken into multiple issues because the failures are independently fixable.

Issue 1: Incorrect discounted total during checkout
- Blocked by: None — can start immediately

Issue 2: Checkout does not navigate to the success page after completion
- Blocked by: None — can start immediately

Issue 3: Order confirmation email is not sent after successful checkout
- Blocked by: None — can start immediately

Draft issue 1:

## Parent issue

Reported during QA session

## What's wrong

Checkout applies an incorrect discounted total, causing the final charge to differ from the expected amount.

## What I expected

The final checkout total should match the discount rules shown to the user.

## Steps to reproduce

1. Add a discounted item to the cart
2. Proceed to checkout
3. Review the final charged total
4. Compare it with the expected discounted amount

## Blocked by

None — can start immediately

## Additional context

This is a pricing behavior issue and should be tracked separately from navigation and email delivery failures.

Next issue, or are we done?
```

## Example 3

### Prompt

```text
Users say report links sometimes open an access denied page even when they should have permission.
```

### Without Skill

```text
You should gather more details about when it happens and then file a bug explaining that authorized users are being denied access unexpectedly.
```

### With `qa`

```text
Two quick clarifiers:
1. Is this happening consistently for the same shared report link, or only intermittently?
2. Are affected users direct recipients of the shared link, or accessing through a team permission model?

Draft issue:

## What happened

Authorized users sometimes open a shared report link and see an access denied page instead of the shared report.

## What I expected

Users with valid access to a shared report should be able to open the link successfully every time.

## Steps to reproduce

1. Generate a shared report link for a report
2. Grant access to an intended viewer
3. Open the shared link as that viewer
4. Observe that access is sometimes denied instead of showing the report

## Additional context

The failure appears to affect the report-sharing behavior boundary rather than report generation itself.

Next issue, or are we done?
```

## Example 4

### Prompt

```text
What does this skill produce?
```

### Without Skill

```text
It helps turn bug reports into better issue write-ups.
```

### With `qa`

```text
It produces:
- short clarifying questions when needed
- one or more durable issue reports per bug
- issue breakdowns when a report actually contains multiple separate failures
- reproduction steps written in project domain language
- issue drafts or filed issue URLs, depending on the environment
```
