# 10. The Key Lesson: Why AI Agents Often Perform Better with Less Context

## The core lesson

All four fixes work by throwing something away.

An agent can get better at long tasks by holding less context, as long as the context it keeps is:

- Relevant
- Current
- Verified
- Non-contradictory
- Task-focused

Bigger context windows are not bad. They are necessary.

But they are not sufficient.

## Why less can be better

The model has a finite attention budget.

If the context contains only what matters, the model can use that information more reliably.

If the context contains everything, important details can get buried under noise.

So the goal is not:

> “Keep every byte the agent ever saw.”

The goal is:

> “Keep the information that helps the agent make the next correct move.”

## Simple decision rules

| If this happens | Use this fix |
|---|---|
| A false conclusion gets saved | Validate |
| The history has taken over | Compact |
| The agent has more tools than the task needs | Curate |
| The context disagrees with itself | Prune |

## A practical recipe

For a long-running agent, consider using this loop:

1. **Start focused**
   - Load only the task, relevant project instructions, and needed tools.

2. **Verify important conclusions**
   - Do not save guesses as facts.

3. **Summarize as the run grows**
   - Keep a short active summary.
   - Put detailed logs in files.

4. **Keep tools task-specific**
   - Add tools on demand, not all at once.

5. **Replace old information**
   - When a fact changes, remove or replace the old version.

6. **Restart if needed**
   - If the context becomes too polluted, create a fresh window with the corrected current state.

## What this means for agent design

A good agent harness should not just grow context.

It should actively manage context.

That means the system should support:

- Validation before conclusions are saved
- Summarization or compaction
- External files for detailed state
- Tool selection scoped to the task
- Deletion or replacement of outdated facts
- Clean restarts from a corrected state

## Final takeaway

Bigger context windows give agents more room.

But better agents come from better context.

The agent that survives long tasks is not the one that remembers everything.

It is the one that knows what to keep, what to discard, and what to verify.

---

[Previous: 9. Context Engineering Fixes](09-Context-Engineering-Fixes) | [Home](Home)
