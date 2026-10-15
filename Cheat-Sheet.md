# Cheat Sheet: Context Engineering in 1 Page

## The core idea

Bigger context windows do not automatically make AI agents better.

As context grows, models can become less reliable because attention is finite.

The solution is **context engineering**: keep only the right information at each step.

## The one-sentence version

> Make the context window smaller, cleaner, and more trustworthy, not just bigger.

## Diagram

```mermaid
flowchart TD
  P1["Poisoning"] --> F1["Validate"]
  P2["Distraction"] --> F2["Compact"]
  P3["Confusion"] --> F3["Curate"]
  P4["Clash"] --> F4["Prune"]
  F1 --> L["Better long-running agents"]
  F2 --> L
  F3 --> L
  F4 --> L
```

## Failure modes and fixes

| Problem | Symptom | Fix |
|---|---|---|
| Context poisoning | Agent trusts a wrong note | Validate conclusions before saving |
| Context distraction | Agent repeats old behavior | Compact history and move details to files |
| Context confusion | Agent chooses wrong tool | Curate tools to the task |
| Context clash | Agent sees conflicting facts | Prune old or restart with corrected state |

## Four fixes

### Validate

Check important conclusions before saving them.

Examples:

- Run a test
- Read the exact docs
- Inspect real behavior
- Confirm with a tool result

### Compact

Summarize long history.

Rules:

- Keep the summary short
- Save detailed logs in files
- Pull details back only when needed
- Remember that summaries can drift

### Curate

Give the agent only the tools it needs.

Rules:

- Match tools to the task
- Avoid tool sprawl
- Fetch extra tools on demand

### Prune

Remove outdated or conflicting information.

Rules:

- Replace old facts
- Do not keep both versions in active context
- If needed, restart from a clean corrected state

## Quick checklist

Before continuing a long agent run:

- [xx] Are all saved conclusions verified?
- [xx] Is the history too long?
- [x] Are there too many tools?
- [x] Are there contradictions?
- [x] Can details be moved to files?
- [x] Should the agent restart from a cleaner state?

## If you remember only one thing

> Agents perform better with less context when that context is relevant, current, and verified.

---

[Home](Home) | [Start from page 1](01-Bigger-Context-Windows)
