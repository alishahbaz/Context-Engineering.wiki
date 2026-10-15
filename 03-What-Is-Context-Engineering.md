# 3. What Is Context Engineering and Why Does It Matter?

## Definition

**Context engineering** is deciding what actually goes into the context window at each step of an agent’s run.

It is not just “putting more stuff in.”

It is a continuous decision:

- What should the model see right now?
- What is outdated?
- What is noise?
- What is relevant to the current step?
- What should be summarized?
- What should be deleted?
- What tools are actually needed?
- What conclusions have been verified?

## Why it matters

AI agents do not only answer one question. They often work through multi-step tasks.

Over time, the context window can become crowded.

Context engineering matters because bad context can cause failure.

There are four main failure modes covered in this wiki:

| Failure mode | Simple description |
|---|---|
| Context poisoning | A mistake enters the context and is treated as truth |
| Context distraction | Long history starts steering the agent |
| Context confusion | Too many tools or instructions make decision-making harder |
| Context clash | The context contains conflicting information |

## The surprising part

The fixes often involve throwing information away.

That seems counterintuitive:

> How can an agent get better by holding less context?

Because attention is finite. If the context is clean, relevant, and current, the model can use it more reliably.

```mermaid
flowchart LR
  Step["Agent step"] --> Decide{"What should the model see now?"}
  Decide --> Keep["Keep: task, relevant facts, needed tools, concise history"]
  Decide --> Drop["Drop: noise, stale data, unused tools, conflicting duplicates"]
  Keep --> Window["Context window"]
  Window --> Model["Model response"]
  Model --> Step
```

## Context engineering is not memory management only

It is related to memory, but it is broader.

It includes:

- Choosing tools
- Summarizing history
- Validating conclusions
- Removing outdated facts
- Keeping the task goal visible
- Avoiding contradictions
- Deciding what belongs in files versus the active context

## Key takeaway

Context engineering is the practice of making the context window useful, not just large.

The goal is not maximum information. The goal is the right information at the right time.

---

[Previous: 2. Context Rot](./02-Context-Rot) | [Next: 4. Inside an Agent Context Window](./04-Inside-Agent-Context-Window)
