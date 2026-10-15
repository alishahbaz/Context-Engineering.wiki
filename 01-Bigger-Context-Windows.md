# 1. Bigger Context Windows, Better AI Agents? Not So Fast

## The tempting assumption

Context windows have grown from a few thousand tokens to a million or more.

That means there is more room for:

- Instructions
- Tool results
- Documentation
- Code
- Logs
- Project rules
- Agent history
- User messages

So it feels obvious: if an AI agent has a bigger context window, it should be better at long-running tasks.

## The problem

More capacity does not automatically mean better reasoning.

A recent study looked at 18 frontier models and found that they all became less reliable as the context window got bigger.

```mermaid
flowchart LR
  A["A few thousand tokens"] --> B["Hundreds of thousands or millions of tokens"]
  B --> C["More room for instructions, tools, docs, and logs"]
  C --> D["Assumption: agents should get better"]
  D --> E["Study: models became less reliable as context grew"]
```

## What this means

A bigger context window gives an agent more possible information. But the model does not process that information perfectly.

The more tokens are in the window, the more everything has to compete for attention.

So the question is not:

> “Can the agent see more?”

The better question is:

> “Should the agent see this right now?”

## Key takeaway

Bigger context is useful, but it is not a solution by itself.

Long-running AI agents need careful context management.

---

[Home](README) | [Next: 2. Context Rot](./02-Context-Rot)
