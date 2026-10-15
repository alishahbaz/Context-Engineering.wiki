# 5. Context Poisoning: When Bad Information Becomes ‘Truth’

## What is context poisoning?

**Context poisoning** happens when a mistake enters the context window and is later treated as fact.

The model does not necessarily know that the information is wrong. To it, the note may look like a normal part of the context.

In other words:

> A false conclusion gets written down, and later steps treat it as ground truth.

## Example: the wrong retry note

Remember the agent working on the database driver migration.

It wrote a note:

> The new driver retries failed connections automatically, so the old retry code can be deleted.

But that note was wrong.

The agent skimmed the documentation, misread it, and saved a false conclusion.

```mermaid
flowchart TD
  A["Agent skims driver docs"] --> B["Misreads retry behavior"]
  B --> C["Writes false note into context"]
  C --> D["Later steps treat note as truth"]
  D --> E["Agent deletes working retry code"]
```

## Why this is dangerous

The agent’s own notes can look authoritative.

Once the note is in the context, later reasoning may assume:

- The driver already handles retries.
- The old retry code is redundant.
- It is safe to delete that code.
- The migration is working correctly.

But the starting assumption was wrong.

So the agent may delete perfectly good retry logic, not because it is stupid, but because it is trusting contaminated context.

## Signs of context poisoning

Look for patterns like:

- The agent repeats the same false assumption.
- It makes changes based on a note it wrote earlier.
- It ignores evidence that contradicts the note.
- It confidently acts on an unverified conclusion.
- It removes working code because of a mistaken earlier decision.

## Quick fix preview

The matching fix is **validate**.

Before a conclusion becomes part of the context, check it against something real.

For example:

- Run a quick connection test.
- Read the exact relevant documentation section.
- Check the actual behavior with a test.
- Verify the schema before making assumptions.
- Confirm the tool result before summarizing it.

## Key takeaway

Context poisoning is not just “bad information.”

It is bad information that becomes trusted context.

Once a false fact is treated as truth, it can steer the agent for the rest of the run.

---

[Previous: 4. Inside an Agent Context Window](04-Inside-Agent-Context-Window) | [Next: 6. Context Distraction](06-Context-Distraction)
