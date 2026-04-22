# Result Examples

Human-only examples showing the difference between answering normally and answering with the `ubiquitous-language` skill.

## Example 1

### Prompt

```text
Create a ubiquitous language glossary from this conversation.
```

### Without Skill

```text
The conversation seems to use terms like order, invoice, customer, and user. It would be helpful to document what each one means and make sure the team uses them consistently.
```

### With `ubiquitous-language`

```text
Generated `UBIQUITOUS_LANGUAGE.md` with canonical domain terms, relationships, and flagged ambiguities.

Key clarifications:
- **Customer** = paying organization or person
- **User** = authentication identity
- **Order** = request to purchase
- **Invoice** = payment request generated after fulfillment

Flagged ambiguity:
- "account" was used for both **Customer** and **User**. Recommendation: stop using "account" without qualification.
```

## Example 2

### Prompt

```text
We keep using subscription, plan, and billing cycle interchangeably. Can you fix our terminology?
```

### Without Skill

```text
You should define each of those terms clearly and make sure the team agrees on them. It may help to standardize one word for each concept so people do not mix them up.
```

### With `ubiquitous-language`

```text
Canonical proposal:
- **Subscription**: the customer's commercial agreement for recurring service
- **Plan**: the pricing package or feature tier selected by the customer
- **Billing Cycle**: the recurring time interval that determines when charges are generated

Aliases to avoid:
- Do not use "subscription" to mean billing interval
- Do not use "plan" to mean the active commercial agreement

Flagged ambiguity:
- The conversation overloaded "subscription" to mean both the agreement and the charge schedule. These should be separated.

Generated `UBIQUITOUS_LANGUAGE.md` with these terms and a clarified example dialogue.
```

## Example 3

### Prompt

```text
Update the glossary with the new language from this thread.
```

### Without Skill

```text
You can revise the glossary by adding the new terms and adjusting any definitions that changed based on the latest discussion.
```

### With `ubiquitous-language`

```text
Read existing `UBIQUITOUS_LANGUAGE.md`, incorporated the new terms from this thread, updated affected definitions, and rechecked ambiguities.

Changes:
- Added **Workspace** as the operational boundary for teams
- Refined **Member** to mean a user attached to a workspace
- Updated the example dialogue to show how **Workspace**, **Member**, and **Owner** relate

Remaining ambiguity:
- "team" is still being used loosely. Recommendation: use **Workspace** for the product object and reserve "team" for informal conversation only.
```

## Example 4

### Prompt

```text
What would this skill produce?
```

### Without Skill

```text
It would probably create a glossary or some kind of terminology guide based on the terms used in the discussion.
```

### With `ubiquitous-language`

```text
It produces:
- a `UBIQUITOUS_LANGUAGE.md` file in the working directory
- grouped tables of canonical domain terms
- one-sentence definitions
- aliases to avoid
- relationships between terms
- an example dialogue
- an explicit list of flagged ambiguities
```
