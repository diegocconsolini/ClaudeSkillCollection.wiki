# Context Reduction Strategies

Practical techniques to minimize context consumption.

---

## Strategy 1: Start Fresh

**Problem**: Accumulated context from previous tasks.

**Solution**: New session for new task.

```bash
# End current session
/quit

# Start fresh
claude
```

**When**:
- Switching between unrelated tasks
- Context feels bloated
- Responses degrading

---

## Strategy 2: Delegate to Subagents

**Problem**: Heavy exploration fills context.

**Solution**: Use subagents for research.

```
Use the Explore agent to find all authentication-related files
```

**Benefits**:
- Subagent has isolated context
- Only summary returns to you
- Main session stays lean

**Good Candidates for Delegation**:
- File searching
- Code exploration
- Pattern analysis
- Test running

---

## Strategy 3: Targeted File Reading

**Problem**: Reading entire files wastes context.

**Solution**: Read specific sections.

```
# ❌ Wasteful
Read the entire file src/auth/service.ts

# ✅ Efficient
Read lines 50-100 of src/auth/service.ts
```

**Or use search first**:
```
Find the login function in src/auth/
Then read just that function
```

---

## Strategy 4: Lean CLAUDE.md

**Problem**: Large CLAUDE.md files load every session.

**Solution**: Keep files focused.

```markdown
# ❌ Bloated (500+ lines)
- Full API documentation
- All coding standards
- Complete troubleshooting guide
- Historical decisions

# ✅ Lean (100-150 lines)
- Project structure
- Key commands
- Current focus areas
- Critical conventions
```

Split detailed docs into separate files Claude can read on-demand.

---

## Strategy 5: Limit MCP Output

**Problem**: MCP tools return too much data.

**Solution**: Configure output limits.

```bash
# Limit MCP output tokens
export MAX_MCP_OUTPUT_TOKENS=10000

# Limit tool timeout
export MCP_TOOL_TIMEOUT=30000
```

**In queries**:
```
Query users table - show only first 10 rows
Get schema for orders table (no data)
```

---

## Strategy 6: Focused Questions

**Problem**: Vague questions require broad context.

**Solution**: Ask specific questions.

```
# ❌ Vague
Tell me about the authentication system

# ✅ Specific
How does the JWT refresh token flow work in src/auth/tokens.ts?
```

---

## Strategy 7: Reference, Don't Repeat

**Problem**: Repeating information wastes context.

**Solution**: Reference existing context.

```
# ❌ Repetitive
Fix the bug. The file is src/auth/login.ts.
Remember, we're using JWT tokens.
The function is handleLogin.
Make sure to check the token expiry.

# ✅ Referential
Fix the handleLogin bug (you already read the file)
```

---

## Strategy 8: Use Path-Specific CLAUDE.md

**Problem**: One CLAUDE.md for everything.

**Solution**: Distribute instructions by path.

```
project/
├── CLAUDE.md              # Core only
├── src/
│   └── CLAUDE.md          # Source conventions
├── tests/
│   └── CLAUDE.md          # Testing specifics
└── docs/
    └── CLAUDE.md          # Doc conventions
```

Only relevant files load based on working directory.

---

## Strategy 9: Disable Unused MCP

**Problem**: MCP servers consume resources even when unused.

**Solution**: Disable what you don't need.

```bash
# Check status
claude mcp list

# Disable unused
claude mcp disable sentry
claude mcp disable analytics

# Re-enable when needed
claude mcp enable sentry
```

---

## Strategy 10: Summarize Before Switching

**Problem**: Losing context when starting new session.

**Solution**: Create handoff summary.

```
Before ending this session, summarize:
1. What we accomplished
2. Current state
3. Next steps

Save to NOTES.md
```

Then in new session:
```
Read NOTES.md for context on previous work
```

---

## Strategy 11: Audit and Optimize Rules

**Problem**: Rules files in `.claude/rules/` accumulate and bloat.

**Solution**: Regular audit and consolidation.

### Real-World Case Study

A project had 9 rules files consuming 25KB at session start:

| Before | After | Reduction |
|--------|-------|-----------|
| 9 files, 25.5 KB | 6 files, 2.9 KB | **89%** |
| 21% context at start | 5-7% context | **~15% saved** |

### Audit Checklist

```bash
# Check current rules size
wc -c ~/.claude/rules/*.md .claude/rules/*.md 2>/dev/null

# List all rules files
ls -la ~/.claude/rules/ .claude/rules/
```

### Common Issues Found

| Issue | Example | Fix |
|-------|---------|-----|
| Over-explained | 117 lines for `date -u` command | Reduce to 3 lines |
| Duplicated | Same content in 3 files | Merge into one |
| Wrong tool | Cursor rules in Claude Code | Delete |
| Generic advice | "Be concise" (Claude knows) | Remove |
| Unused | Rules for tools not installed | Delete |

### Optimization Actions

1. **Delete unused**: Rules for tools/workflows you don't use
2. **Merge related**: Combine overlapping files
3. **Trim verbose**: Remove examples Claude doesn't need
4. **Split global/project**: Move universal rules to `~/.claude/rules/`

### Global vs Project Rules

| Content | Location | Why |
|---------|----------|-----|
| Personal behavior (tone, style) | `~/.claude/` | Applies everywhere |
| Coding standards (no dead code) | `~/.claude/` | Universal preference |
| Project workflow (issue tracking) | `./.claude/` | Project-specific |
| Project agents/tools | `./.claude/` | Project-specific |

---

## Quick Reference

| Issue | Solution |
|-------|----------|
| Session feels slow | Start new session |
| Exploring codebase | Use subagents |
| Reading many files | Search first, read targeted |
| Large CLAUDE.md | Split into smaller files |
| MCP returning too much | Limit output tokens |
| Vague responses | Ask specific questions |
| High context at start | Audit rules files |
| Rules accumulating | Merge and optimize |

---

## See Also

- [Context Optimization](Context-Optimization) - Overview
- [What Consumes Context](Context-What-Consumes) - Understand costs
- [Subagent Delegation](Context-Subagent-Delegation) - Delegation details
- [Session Management](Session-Management) - Session strategies
