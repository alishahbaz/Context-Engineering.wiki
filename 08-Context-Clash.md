# 8. Context Clash: When Conflicting Information Breaks Reasoning

## What is context clash?

**Context clash** happens when the context window contains information that disagrees with itself.

This is especially dangerous because the model may not know which version to trust.

## Example: two versions of the truth

Remember the agent’s false note:

> The new driver retries failed connections automatically.

Later, the agent discovers this is wrong.

Maybe it sees that retries are not happening.

So it writes another note:

> The driver does not automatically retry failed connections. The old retry code is needed.

Now the context contains both:

1. “The driver auto-retries.”
2. “The driver does not auto-retry.”

```mermaid
flowchart TD
  A["Old note: driver auto-retries"] --> C["Both versions remain in context"]
  B["New correction: driver does not auto-retry"] --> C
  C --> D["Model receives conflicting instructions"]
  D --> E["Reasoning breaks"]
```

## Why this breaks reasoning

The model is trying to use the context to decide what to do next.

But if the context says two opposite things, the model has no clean answer.

It might:

- Choose the older note because it appears earlier.
- Choose the newer note because it appears later.
- Ignore both and act uncertainly.
- Alternate between the two conclusions.
- Make inconsistent decisions across steps.

The context no longer gives the agent a stable foundation.

## Why old information is the problem

In a normal run, new information should often replace old information.

But the context window is not always built like a versioned database.

It can become a pile of:

- Old assumptions
- Corrections
- Failed attempts
- Updated facts
- Outdated notes
- Contradictory logs

If the old version stays around, it can clash with the new one.

## Signs of context clash

Look for:

- Inconsistent behavior
- The agent changing its mind repeatedly
- Statements that contradict earlier context
- Actions based on outdated assumptions
- Notes and corrections sitting side by side
- The model hesitating or producing mixed conclusions

## Quick fix preview

The matching fix is **prune**.

When information is superseded, remove the old version.

If necessary, start a fresh context that restates the current corrected state of the job.

The goal is to leave the context with one clear version of the truth.

## Key takeaway

A context window should not be a graveyard of old assumptions.

If two versions of the truth are in the context at the same time, the agent may not know which one to follow.

---

[Previous: 7. Context Confusion](07-Context-Confusion) | [Next: 9. Context Engineering Fixes](09-Context-Engineering-Fixes)
