# Task-Based Configuration

Configure sessions based on what you're doing.

---

## Why Task-Based Config?

Different tasks need different setups:

| Task | Needs |
|------|-------|
| Code review | Read-only, GitHub MCP |
| Feature work | Full permissions, database MCP |
| Debugging | Error tracking, logs |
| Data analysis | Database access, read-only |

---

## Quick Configurations

### Code Review Mode

```bash
# Start with minimal setup
claude --no-plugins

# In session
/mcp enable github
```

CLAUDE.md addition:
```markdown
## Current Task: Code Review

Focus on:
- Security vulnerabilities
- Logic errors
- Style consistency
- Test coverage

Don't make changes without asking.
```

### Feature Development Mode

```bash
# Full environment
claude
```

CLAUDE.md addition:
```markdown
## Current Task: Feature Development

Working on: [feature name]

Key files:
- src/features/[name]/
- tests/features/[name]/

Commands:
- npm run dev
- npm test -- --grep "[feature]"
```

### Debugging Mode

```bash
# Clean session, no distractions
claude --no-plugins
```

CLAUDE.md addition:
```markdown
## Current Task: Debugging

Issue: [description]

Symptoms:
- [symptom 1]
- [symptom 2]

Already tried:
- [attempt 1]
- [attempt 2]

Focus on finding root cause, not symptoms.
```

### Data Analysis Mode

```bash
# Database access only
claude
/mcp enable postgres
```

CLAUDE.md addition:
```markdown
## Current Task: Data Analysis

Database: [name]
Access: Read-only

Focus tables:
- users
- orders
- analytics

Output format: Markdown tables
```

---

## Dynamic Configuration

### Switching Modes Mid-Session

```
Switching to review mode:
- Disable database MCP
- Focus on reading, not writing
```

### Temporary Focus

```
For the next task, only work with:
- src/api/ directory
- Related tests

Ignore other files.
```

---

## CLAUDE.md Per Task Type

Create task-specific files:

```
project/
├── CLAUDE.md              # Always loaded
├── .claude/
│   ├── review.md          # Load for reviews
│   ├── debug.md           # Load for debugging
│   └── analysis.md        # Load for analysis
```

Reference in session:
```
Read .claude/debug.md for debugging guidelines
```

---

## Session Startup Scripts

### review.sh
```bash
#!/bin/bash
echo "Starting code review session..."
export CLAUDE_MODE=review
claude --no-plugins
```

### develop.sh
```bash
#!/bin/bash
echo "Starting development session..."
export CLAUDE_MODE=develop
claude
```

### debug.sh
```bash
#!/bin/bash
echo "Starting debug session..."
export CLAUDE_MODE=debug
export LOG_LEVEL=verbose
claude
```

---

## MCP by Task

### Review Task
```bash
claude mcp enable github
claude mcp disable postgres
```

### Database Task
```bash
claude mcp enable postgres
claude mcp disable github
```

### Full Development
```bash
claude mcp enable github
claude mcp enable postgres
claude mcp enable sentry
```

---

## Permission Profiles

### Restrictive (Review)
```json
{
  "permissions": {
    "allow": ["Read", "Glob", "Grep"],
    "deny": ["Write(*)", "Bash(*)"]
  }
}
```

### Standard (Development)
```json
{
  "permissions": {
    "allow": [
      "Read", "Write", "Glob", "Grep",
      "Bash(npm:*)", "Bash(git:*)"
    ]
  }
}
```

### Full (Trusted Tasks)
```json
{
  "permissions": {
    "allow": ["*"],
    "deny": ["Bash(rm -rf:*)"]
  }
}
```

---

## Quick Reference

| Task Type | MCP | Permissions | Focus |
|-----------|-----|-------------|-------|
| Review | github | Read-only | Security, style |
| Feature | all | Standard | Building |
| Debug | logs | Standard | Root cause |
| Analysis | database | Read-only | Data queries |
| Deploy | none | Minimal | Safe execution |

---

## See Also

- [Session Management](Session-Management) - Overview
- [Workflow Patterns](Session-Workflow-Patterns) - Common workflows
- [Settings Guide](Configuration-Settings) - Permission details
