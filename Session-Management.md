# Session Management

Organize sessions for maximum productivity.

---

## What is a Session?

A session is one continuous Claude Code conversation:

- Starts: `claude` command
- Ends: `/quit` or closing terminal
- Context: Accumulated throughout

---

## Quick Links

| Topic | Description |
|-------|-------------|
| [Task-Based Config](Session-Task-Based-Config) | Configure per task type |
| [When to Restart](Session-When-to-Restart) | Know when to start fresh |
| [Workflow Patterns](Session-Workflow-Patterns) | Common session strategies |

---

## Session Lifecycle

```
Start Session
    │
    ▼
┌──────────────────┐
│ CLAUDE.md loads  │
│ MCP connects     │
│ Context: Low     │
└────────┬─────────┘
         │
    Work Phase
         │
    ▼    ▼    ▼
┌─────────────────┐
│ Files read      │
│ Tools used      │
│ Context: Medium │
└────────┬────────┘
         │
    Continue or Restart?
         │
    ┌────┴────┐
    ▼         ▼
Continue    Restart
(same task) (new task)
```

---

## Core Principles

### 1. One Task Per Session

Focus each session on a specific goal:

```
# ✅ Good session scope
- Fix the login bug
- Add user avatar feature
- Refactor database layer

# ❌ Poor session scope
- General codebase work
- Multiple unrelated tasks
- Open-ended exploration
```

### 2. Fresh Starts Beat Tired Context

Long sessions accumulate:
- Conversation history
- File contents
- Old decisions

New sessions give:
- Full context capacity
- Fresh perspective
- Clean slate

### 3. Persist Important Context

Don't lose valuable work:

```
Before ending, save:
1. Current progress to NOTES.md
2. Decisions made
3. Next steps
```

---

## Session Commands

| Command | Action |
|---------|--------|
| `claude` | Start new session |
| `/quit` | End session |
| `/status` | Check session state |
| `/clear` | Clear conversation |
| `/compact` | Summarize and compress |

---

## Session Types

### Quick Task Session

Short, focused work:

```bash
claude
> Fix the typo in README.md
> /quit
```

Duration: Minutes

### Feature Session

Building something new:

```bash
claude
> [Work on feature over multiple turns]
> [When done] Commit and /quit
```

Duration: 30-60 minutes

### Exploration Session

Understanding code:

```bash
claude
> [Use Explore subagent heavily]
> [Save findings to notes]
> /quit
```

Duration: 15-30 minutes

### Debug Session

Finding and fixing issues:

```bash
claude
> [Investigate, fix, test]
> [Verify fix works]
> /quit
```

Duration: Variable

---

## Best Practices

### Start of Session

1. Know your goal
2. Gather context (run status, read relevant files)
3. State the task clearly

### During Session

1. Stay focused on the task
2. Use subagents for exploration
3. Monitor for context pressure

### End of Session

1. Complete or reach stopping point
2. Save any important notes
3. Clean exit with `/quit`

---

## See Also

- [Task-Based Config](Session-Task-Based-Config) - Per-task setup
- [When to Restart](Session-When-to-Restart) - Restart signals
- [Workflow Patterns](Session-Workflow-Patterns) - Common patterns
- [Context Optimization](Context-Optimization) - Manage context
