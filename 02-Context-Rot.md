# 2. Context Rot: Why AI Models Become Less Reliable Over Time

## What is context rot?

**Context rot** is the tendency of a model to become less reliable as the context window gets larger.

In simple terms:

> The more tokens in the window, the less reliably the model uses any of them.

This does not mean the model “forgets” the data in a literal sense. It means that extra context can interfere with the model’s ability to use the important parts correctly.

```mermaid
flowchart TD
  A["More tokens in context window"] --> B["Finite attention budget"]
  B --> C["Every token competes"]
  C --> D["Model uses context less reliably"]
  D --> E["Context rot"]
```

## The attention budget idea

A model’s context window may be large, but its attention is not unlimited.

Think of it this way:

- The window may hold a million tokens.
- The model still has only a finite amount of attention.
- Every token in the window competes for that attention.
- As the window fills up, important details can become harder to use reliably.

This is the core idea behind context engineering.

## Why it matters for agents

AI agents often run for a long time.

During a long run, they accumulate:

- Messages
- Tool calls
- File contents
- Test output
- Error logs
- Notes
- Intermediate conclusions
- Partial plans
- Repeated summaries

All of that can stay in the context window unless it is actively managed.

## Example

Imagine an agent migrating code to a new database driver.

After an hour, its context might include:

- The original task
- Project instructions
- Many file edits
- Test results
- Error messages
- Schema information
- Notes the agent wrote earlier
- Corrections it made later

Even if every piece of information was useful at some point, the full pile can make later reasoning less reliable.

## Key takeaway

Context rot happens because more context does not automatically mean more useful context.

A full context window is a risk, not a guarantee.

---

[Previous: 1. Bigger Context Windows](01-Bigger-Context-Windows) | [Next: 3. What Is Context Engineering?](03-What-Is-Context-Engineering)
