# 6. Context Distraction: How Long Histories Derail Agent Performance

## What is context distraction?

**Context distraction** happens when the sheer size of the agent’s history starts steering the agent.

A language model is, at its core, a pattern-continuation system. It looks at what is in the context and predicts what should come next.

When the context contains a long history of the agent’s own past actions, that history can become the strongest available pattern.

```mermaid
flowchart TD
  A["Long message history"] --> B["Model sees many past actions"]
  B --> C["History becomes the strongest pattern"]
  C --> D["Agent repeats old behavior instead of solving the next need"]
```

## Why long history can take over

The model was trained with a lot of general reasoning ability. But at run time, it is also influenced heavily by what is already in the context.

If the context contains an hour of agent activity, the model may focus on:

- What it did before
- What patterns it has already repeated
- What kind of edits it has been making
- What kind of messages it has been generating
- What sequence of steps it is already following

That can override the more useful question:

> What does the task actually need next?

## What it looks like

An agent in this state may:

- Keep editing files that are already done.
- Repeat the same test runs unnecessarily.
- Drift back into earlier parts of the codebase.
- Make changes that fit the previous pattern but not the actual goal.
- Get stuck in loops.
- Over-explain or restate old work.
- Stop making progress toward the original task.

It is not always obvious. The agent may still look busy.

The problem is that it is following the context’s history instead of the task’s next requirement.

## Example

Suppose the migration agent has already updated many database calls.

But its history is full of repeated test failures and old edits.

Instead of moving to the next meaningful step, it may keep:

- Rerunning the same tests
- Revisiting the same files
- Repeating similar fixes
- Continuing a pattern that no longer helps

The history has become the strongest signal.

## Signs of context distraction

Watch for:

- Repetition
- Going over old ground
- Circular reasoning
- Repeated tool calls without new information
- Agent behavior that mirrors past actions more than the current goal
- Loss of focus on the original task

## Quick fix preview

The matching fix is **compact**.

When history gets too long, summarize it.

Instead of carrying the full log forward, the agent can:

- Keep a short summary
- Preserve only important decisions
- Move detailed logs into files
- Restart from a cleaner state
- Pull details back in only when needed

## Key takeaway

Context distraction is caused by history becoming too powerful.

A long context can pull the agent toward “more of the same” instead of “what is needed next.”

---

[Previous: 5. Context Poisoning](05-Context-Poisoning) | [Next: 7. Context Confusion](07-Context-Confusion)
