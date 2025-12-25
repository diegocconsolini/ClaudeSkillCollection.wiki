# When to Restart Sessions

Know when a fresh start is better than continuing.

---

## Clear Restart Signals

### 1. Task Change

```
# Previous task
Fixing authentication bug

# New task (unrelated)
Adding export feature

→ RESTART
```

### 2. Context Exhaustion

Signs:
- Responses slow down
- Claude forgets earlier context
- Repeated clarifying questions
- Lower quality suggestions

→ RESTART

### 3. After Major Completion

```
✓ Feature implemented
✓ Tests passing
✓ Code reviewed
✓ Merged to main

→ RESTART for next task
```

### 4. Wrong Direction

When the session went off track:
- Many failed attempts
- Conflicting approaches tried
- Confusion about requirements

→ RESTART with clearer goal

### 5. After Long Break

If you step away for hours:
- Context may be stale
- Files may have changed
- Better to start fresh

→ RESTART

---

## When to Continue

### Same Task Flow

Keep going when:
- Working on same feature
- Iterating on solution
- Follow-up questions
- Testing changes

### Built-Up Context Valuable

Continue if Claude has:
- Important file knowledge
- Established patterns
- Ongoing debugging state

### Quick Follow-Ups

```
User: Thanks! One more thing...
→ CONTINUE
```

---

## Decision Framework

```
Should I restart?
    │
    ├─ New task? ──────────────── Yes → RESTART
    │
    ├─ Same task, but slow? ───── Yes → RESTART
    │
    ├─ Confused/wrong path? ───── Yes → RESTART
    │
    ├─ Long break taken? ──────── Yes → RESTART
    │
    └─ Same task, going well? ─── Yes → CONTINUE
```

---

## Pre-Restart Checklist

Before restarting:

- [ ] Commit or stash any changes
- [ ] Save important context to notes
- [ ] Document next steps
- [ ] Clean up temporary files

### Quick Save

```
Before I restart, summarize:
1. What we accomplished
2. Current state
3. Next steps

Save to SESSION_NOTES.md
```

---

## Post-Restart Setup

After restarting:

```
# 1. Navigate to project
cd /path/to/project

# 2. Start fresh session
claude

# 3. Re-establish context (if needed)
Read SESSION_NOTES.md for context from previous session
```

---

## Context Preservation

### For Complex Tasks

```
# End of session
Document the current debugging state:
- Files examined
- Hypotheses tested
- Current best theory
- Next steps to try
```

### For Team Handoffs

```
Create a handoff note for the next person:
- What was done
- What's remaining
- Known issues
- Suggested approach
```

---

## Restart Shortcuts

### Quick Restart (Same Directory)

```bash
/quit && claude
```

### Restart with Different Config

```bash
/quit
claude --no-plugins  # Fresh, minimal
```

### Restart and Compress

```bash
/compact              # Summarize current
/quit                 # Then exit
claude                # Fresh start
```

---

## Anti-Patterns

### Don't Do This

```
# ❌ Endless session
[Hours of accumulated context]
[Multiple unrelated tasks]
[Degraded performance]
```

### Do This Instead

```
# ✅ Focused sessions
[Task 1 → Complete → Restart]
[Task 2 → Complete → Restart]
[Task 3 → Complete → Restart]
```

---

## See Also

- [Session Management](Session-Management) - Overview
- [Context Optimization](Context-Optimization) - Why context matters
- [Workflow Patterns](Session-Workflow-Patterns) - Session strategies
