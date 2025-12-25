# What Consumes Context

Understanding where your context budget goes.

---

## Context Sources

### Conversation History

Every message adds to context:

| Element | Tokens (est.) |
|---------|---------------|
| Short question | 20-50 |
| Code snippet | 100-500 |
| Long explanation | 200-800 |
| Error stack trace | 300-1000 |

**Tip**: Be concise. Don't repeat information.

---

### File Contents

Reading files loads them into context:

| File Type | Tokens (est.) |
|-----------|---------------|
| Small config (50 lines) | 100-200 |
| Average source file | 500-2000 |
| Large file (1000+ lines) | 3000-10000 |
| Entire directory | 10000+ |

**Tip**: Read specific sections, not entire files.

---

### CLAUDE.md Files

All CLAUDE.md files in the hierarchy load:

| Level | Location | Loads When |
|-------|----------|------------|
| 1 | Enterprise | Always |
| 2 | User (~/.claude/) | Always |
| 3 | Parent directories | If path rules match |
| 4 | Project root | Always |
| 5 | Subdirectories | When working there |

**Tip**: Keep CLAUDE.md files focused. Split large files.

---

### MCP Tool Outputs

External tools return data:

| Tool Type | Output Size |
|-----------|-------------|
| Schema query | 200-500 tokens |
| Data query | 500-5000 tokens |
| File listing | 100-1000 tokens |
| API response | Variable |

**Limit with**: `MAX_MCP_OUTPUT_TOKENS` environment variable.

---

### Subagent Results

Subagents return summaries:

| Operation | Result Size |
|-----------|-------------|
| File search | 200-500 tokens |
| Code analysis | 500-1500 tokens |
| Exploration | 500-2000 tokens |

**Benefit**: Work happens in isolated context.

---

## What Doesn't Consume Context

These are free:

- Disabled MCP servers
- Unread files
- Previous sessions
- Plugins not in use
- Collapsed conversation sections

---

## Measuring Context Usage

### Check Session Status

```
/status
```

Shows approximate context usage.

### Watch for Signs

High context usage symptoms:
- Responses slow down
- Earlier context forgotten
- Repeated clarifying questions

---

## Context Lifecycle

```
Session Start
    │
    ▼
┌──────────────────┐
│ CLAUDE.md loads  │ ← Base context
└────────┬─────────┘
         │
    ▼    ▼    ▼
┌─────┐ ┌─────┐ ┌─────┐
│Files│ │ MCP │ │Chat │ ← Grows over time
└─────┘ └─────┘ └─────┘
         │
    ▼    ▼    ▼
┌──────────────────┐
│ Context Window   │ ← Fills up
└────────┬─────────┘
         │
    ▼
┌──────────────────┐
│ Session Restart  │ ← Reset
└──────────────────┘
```

---

## Optimization by Source

### For Conversations

- Ask focused questions
- Don't paste full files—reference them
- Use subagents for exploration

### For Files

- Read specific line ranges
- Use Glob/Grep first to target
- Delegate to subagents

### For CLAUDE.md

- Keep under 200 lines
- Remove obsolete sections
- Use path-specific files

### For MCP

- Disable unused servers
- Limit output tokens
- Cache when possible

---

## See Also

- [Context Optimization](Context-Optimization) - Overview
- [Reduction Strategies](Context-Reduction-Strategies) - How to reduce
- [Subagent Delegation](Context-Subagent-Delegation) - Isolation technique
