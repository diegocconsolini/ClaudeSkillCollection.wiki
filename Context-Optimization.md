# Context Optimization

Master context management to get more from Claude Code sessions.

---

## What is Context?

Context is everything Claude holds in memory during a session:

- Conversation history
- File contents you've read
- MCP tool outputs
- CLAUDE.md instructions
- Code snippets and diffs

Claude has a limited context window. Using it efficiently means better responses and longer productive sessions.

---

## Quick Links

| Topic | Description |
|-------|-------------|
| [What Consumes Context](Context-What-Consumes) | Understand context costs |
| [Reduction Strategies](Context-Reduction-Strategies) | Minimize usage |
| [Subagent Delegation](Context-Subagent-Delegation) | Isolate context |

---

## Key Principles

### 1. Context is Finite

Every piece of information takes space. Prioritize what matters.

### 2. Fresh Context is Better

Start new sessions for new tasks. Don't carry old baggage.

### 3. Delegation Isolates

Subagents have their own context. Use them for heavy work.

### 4. Less is More

Concise CLAUDE.md files and focused queries perform better.

---

## Quick Wins

```markdown
## Do This

- Start fresh sessions for new tasks
- Use subagents for file-heavy operations
- Keep CLAUDE.md under 200 lines
- Ask focused questions

## Avoid This

- Dumping entire files into chat
- Long exploratory sessions
- Huge CLAUDE.md files
- Asking for "everything"
```

---

## Context Budget

Rough estimates for context usage:

| Item | Context Cost |
|------|--------------|
| Average file read | 500-2000 tokens |
| CLAUDE.md | 200-500 tokens |
| Each conversation turn | 100-500 tokens |
| MCP tool output | 500-5000 tokens |
| Subagent result | 200-1000 tokens |

---

## Signs of Context Pressure

- Slower responses
- Forgotten earlier context
- Repetitive questions
- Degraded code quality

Solution: Start a new session.

---

## See Also

- [What Consumes Context](Context-What-Consumes) - Detailed breakdown
- [Reduction Strategies](Context-Reduction-Strategies) - Optimization tips
- [Subagent Delegation](Context-Subagent-Delegation) - Parallel processing
- [Session Management](Session-Management) - When to restart
