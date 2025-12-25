# Troubleshooting Context Issues

Solve problems related to context and session performance.

---

## Symptoms

### Slow Responses

Claude takes longer to respond as session progresses.

**Causes:**
- Context filling up
- Large files in memory
- Many MCP tool calls

**Solutions:**

1. Start a new session
```bash
/quit
claude
```

2. Use subagents for exploration
```
Use Explore agent to find the files I need
```

3. Limit MCP output
```bash
export MAX_MCP_OUTPUT_TOKENS=10000
```

---

### Claude Forgets Earlier Context

Earlier conversation seems forgotten.

**Causes:**
- Context window limit reached
- Too much new information

**Solutions:**

1. Start fresh for new tasks
2. Summarize before continuing
```
Summarize what we've done so far
```

3. Use `/compact` to compress history
```
/compact
```

---

### Repeated Questions

Claude asks for information already provided.

**Causes:**
- Information pushed out of context
- Ambiguous initial input

**Solutions:**

1. Provide key info in CLAUDE.md (persistent)
2. Reference files instead of pasting content
3. Start fresh session if heavily loaded

---

### Degraded Response Quality

Responses become less accurate or detailed.

**Causes:**
- Context pressure
- Conflicting information accumulated

**Solutions:**

1. Start new session
2. Be more specific in requests
3. Reduce CLAUDE.md size

---

## Preventive Measures

### Keep CLAUDE.md Lean

```markdown
# ❌ Too much (500+ lines)
[Full documentation, all standards, examples]

# ✅ Just enough (100-150 lines)
[Key commands, structure, current focus]
```

### Use Subagents

Delegate exploration to avoid filling context:

```
Use Explore agent to find all database queries
```

### Focused Sessions

One task per session, not general exploration.

### Reference, Don't Paste

```
# ❌ Wastes context
Here's the entire 500-line file...

# ✅ Efficient
Read src/api/users.ts and focus on lines 50-100
```

---

## Context Budget Estimation

| Item | Tokens (approx) |
|------|-----------------|
| Small file (50 lines) | 100-200 |
| Average file | 500-2000 |
| Large file | 3000-10000 |
| Each conversation turn | 100-500 |
| MCP tool output | 500-5000 |
| CLAUDE.md | 200-500 |

---

## Checking Context Status

```
/status
```

Look for context usage indicators.

---

## Quick Recovery

When session is bogged down:

```bash
# 1. Save important state
"Save current progress to NOTES.md"

# 2. Exit
/quit

# 3. Start fresh
claude

# 4. Restore context
"Read NOTES.md for context"
```

---

## MCP-Related Context Issues

### Too Much MCP Output

```bash
# Limit globally
export MAX_MCP_OUTPUT_TOKENS=10000

# Or per-query
"Query users table - show only 10 rows"
```

### Disable Unused Servers

```bash
# Check status
claude mcp list

# Disable unused
claude mcp disable heavy-server
```

---

## CLAUDE.md Optimization

### Split Large Files

```
project/
├── CLAUDE.md           # Core only (50 lines)
├── docs/
│   └── CLAUDE.md       # Doc-specific
└── src/
    └── CLAUDE.md       # Source-specific
```

### Remove Stale Content

Regularly review and remove:
- Old decisions
- Completed tasks
- Obsolete patterns

---

## See Also

- [Context Optimization](Context-Optimization) - Prevention strategies
- [What Consumes Context](Context-What-Consumes) - Understand costs
- [Session Management](Session-Management) - When to restart
