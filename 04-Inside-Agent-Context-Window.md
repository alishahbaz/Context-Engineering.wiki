# 4. Inside an AI Agent’s Context Window: What’s Taking Up Space?

## Example: a migration agent

Imagine an AI agent is given this job:

> Migrate an aging codebase to a new database driver.

This is a long-running task. The agent may need to read code, change files, run tests, inspect logs, and remember decisions.

Let’s look at what fills up its context window.

## What is usually in the context?

| Part | What it is | Why it matters |
|---|---|---|
| System prompt | Standing instructions for how the agent operates | Sets behavior and expectations |
| Agent task | The specific job description | Usually short, but defines the goal |
| Project instructions | Files like `AGENTS.md` or project rules | Helps the agent understand the codebase |
| Tool definitions | Descriptions of tools the agent can call | Lets the agent act |
| Message history | Every step the agent has taken | Shows what happened so far |
| Tool results | File contents, test output, error logs, schema dumps | Often the largest part |
| Agent notes | Conclusions or reminders the agent writes itself | Can be helpful or harmful |

## The context becomes a running log

At the start, the context may be small.

But as the agent runs, it becomes a log:

- “I read this file.”
- “I ran this test.”
- “This failed.”
- “I changed that line.”
- “I found this schema.”
- “I decided to do this next.”

After a long run, this log can become very large.

```mermaid
flowchart TD
  subgraph Front["Front of the window"]
    S["System prompt"]
    T["Agent task: migrate to new database driver"]
    P["Project instructions, e.g. AGENTS.md"]
    D["Tool definitions"]
  end

  subgraph Log["Running log"]
    H["Message history"]
    R["Tool results: files, tests, logs, schema dumps"]
    N["Agent note: driver auto-retries failed connections"]
  end

  Front --> Log
```

## The job description is small, but the pile-up is huge

The original task may only be a few lines:

> Migrate the codebase to the new database driver.

But everything else is stuff the agent accumulates along the way.

That includes:

- File contents
- Test output
- Error logs
- Schema dumps
- Intermediate decisions
- Notes
- Corrections

## The buried note

Somewhere in this context, the agent may have written a note like:

> The new driver retries failed connections automatically, so the old retry code can be deleted.

This note matters because we will see later how a false note can poison the whole run.

## Why a full context window is a problem

A model does not look up information the way a database looks up a row.

It does not simply say:

> “Here is the fact I need.”

Instead, every token in the context competes for attention.

```mermaid
flowchart LR
  W["Context window may hold a million tokens"] --> A["Attention is finite"]
  A --> T["Each token competes for attention"]
```

So a large context can contain important information, but it can also contain interference.

## Key takeaway

An agent’s context window is not just a container.

It is an active workspace. The more irrelevant, outdated, or conflicting material it contains, the harder it becomes for the model to reason well.

---

[Previous: 3. What Is Context Engineering?](03-What-Is-Context-Engineering) | [Next: 5. Context Poisoning](05-Context-Poisoning)
