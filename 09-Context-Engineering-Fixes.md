# 9. 4 Context Engineering Fixes: Validate, Compact, Curate & Prune

## The four fixes

Each failure mode has a matching fix.

| Failure mode | Problem | Fix |
|---|---|---|
| Context poisoning | False conclusion enters context | Validate |
| Context distraction | Long history dominates behavior | Compact |
| Context confusion | Too many tools or options | Curate |
| Context clash | Conflicting information remains | Prune |

```mermaid
flowchart TD
  P["Poisoning: false conclusion"] --> V["Validate before saving"]
  D["Distraction: history dominates"] --> K["Compact history and move details to files"]
  C["Confusion: too many tools"] --> U["Curate tools to the task"]
  L["Clash: conflicting info"] --> R["Prune old info or restart with corrected state"]
```

## 1. Validate

**Use for:** context poisoning

A false note should not become trusted context.

Before the agent saves a conclusion, it should check it against something real.

### Example

Before writing:

> The new driver retries failed connections automatically

the agent should:

- Run a quick connection test
- Read the exact documentation section
- Confirm behavior with a minimal test
- Check the actual driver configuration

If the conclusion is unverified, keep it as a hypothesis, not a fact.

### Rule

> Do not let unverified conclusions become part of the agent’s working truth.

## 2. Compact

**Use for:** context distraction

When history gets too long, summarize it.

Compaction means replacing a long raw log with a shorter, useful version.

### What compaction can do

- Remove repetitive steps
- Keep key decisions
- Preserve important constraints
- Summarize failures and fixes
- Leave out raw noise
- Start the next phase from a cleaner state

### Important caveat

Compaction is lossy.

A summary can drift. A summary of a summary can become less accurate over time, like a photocopy of a photocopy.

So a good practice is:

- Keep detailed information in permanent files
- Keep only the active summary in the context
- Pull details back in only when needed

### Rule

> Keep the context short enough to stay useful, but keep the details available in files.

## 3. Curate

**Use for:** context confusion

The agent should not get every possible tool for every task.

Give it the tools the current task actually needs.

### Example

For a database driver migration, the agent may need:

- File editing
- Code search
- Test runner
- Database schema inspection
- Version control

It may not need:

- Ticketing system
- Broad deployment tools
- General web search
- Unrelated infrastructure tools

If it later needs something else, it can fetch that capability on demand.

### Rule

> Prefer a small, task-specific tool set over a large, general one.

## 4. Prune

**Use for:** context clash

When information is superseded, delete the old version.

Do not leave both the old claim and the correction in the active context.

### Options

1. **Delete the old note**
   - Remove the false statement
   - Keep only the corrected one

2. **Replace it explicitly**
   - “Earlier assumption was wrong. Correct state is: …”

3. **Start a fresh window**
   - Restate the current corrected state of the job
   - Leave the poisoned history behind

### Rule

> One context, one clear current state.

## Practical checklist

Before continuing a long agent run, ask:

- [ ] Are any saved conclusions unverified?
- [ ] Is the history so long that it may be steering the agent?
- [ ] Are more tools available than the task needs?
- [ ] Are there old notes that have been superseded?
- [ ] Does the context contain conflicting claims?
- [ ] Could detailed logs be moved to files instead of staying in context?
- [ ] Could the agent restart from a cleaner, corrected state?

## The common theme

All four fixes work by throwing something away.

- Validate removes untrusted conclusions.
- Compact removes unnecessary history.
- Curate removes unnecessary tools.
- Prune removes outdated or conflicting information.

An agent can become more reliable by holding less, but better, context.

---

[Previous: 8. Context Clash](08-Context-Clash) | [Next: 10. Key Lesson](10-Key-Lesson)
