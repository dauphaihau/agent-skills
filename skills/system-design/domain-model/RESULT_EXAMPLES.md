# Result Examples

Human-only examples showing the difference between answering normally and answering with the `domain-model` skill.

## Example 1

### Prompt

```text
We want to add order cancellation. Can you review the plan?
```

### Without Skill

```text
You should think about when an order can be cancelled, who is allowed to do it, and how the rest of the system reacts. It would also help to document the behavior clearly.
```

### With `domain-model`

```text
First conflict: you said "order cancellation", but I need to know whether cancellation applies to the whole Order or to individual Order Lines. Those are different domain concepts.

Recommended answer:
"Cancellation applies to an entire Order before fulfillment starts. After fulfillment starts, only returns are allowed."

Question 1:
Can a customer cancel part of an Order, or only the whole Order?
```

## Example 2

### Prompt

```text
Help me define the right language for account onboarding.
```

### Without Skill

```text
Try to define the key terms clearly and make sure everyone uses them consistently. It can be helpful to document the onboarding process and list the main entities involved.
```

### With `domain-model`

```text
"Account" is already a risky term because it often collapses multiple concepts. I need to know whether you mean the legal customer, the login identity, or the workspace being created.

Recommended answer:
Use three separate terms unless the code proves otherwise:
- Customer: the paying organization
- User: the individual who logs in
- Workspace: the operational area created during onboarding

Question 1:
When onboarding finishes, what is the primary thing that now exists in the system: a Customer, a User, a Workspace, or more than one of these?
```

## Example 3

### Prompt

```text
Should this decision go into CONTEXT.md or an ADR?
```

### Without Skill

```text
It depends on how important the decision is. If it is a major architectural choice, an ADR may make sense. If it is just terminology, that probably belongs in documentation.
```

### With `domain-model`

```text
Use `CONTEXT.md` for vocabulary and relationships. Use an ADR only if all three are true:
1. Hard to reverse
2. Surprising without context
3. Result of a real trade-off

Example:
- "Invoice means a payment request generated after fulfillment" -> `CONTEXT.md`
- "Billing and Ordering communicate via domain events instead of synchronous HTTP" -> ADR
```

## Example 4

### Prompt

```text
We decided that "Subscription" means the commercial agreement, not the billing schedule.
```

### Without Skill

```text
That sounds like a good distinction. You should document it somewhere so the team stays aligned.
```

### With `domain-model`

```text
This should be captured immediately in `CONTEXT.md`.

Suggested entry:

**Subscription**:
A customer's commercial agreement for recurring service.
_Avoid_: Billing schedule, plan cycle

Flagged ambiguity:
- "subscription" was being used to mean both the commercial agreement and the recurring invoice cadence — resolved: these are distinct concepts.
```
