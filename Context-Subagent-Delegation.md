# Subagent Delegation

Use subagents to isolate heavy operations and preserve main context.

---

## What are Subagents?

Subagents are specialized Claude instances that:

- Have their own isolated context
- Perform specific tasks
- Return summarized results
- Don't pollute your main session

---

## How Delegation Works

```
Main Session (your context)
    │
    ├── Request: "Find all API endpoints"
    │
    ▼
┌─────────────────────────┐
│ Subagent (Explore)      │
│ ┌─────────────────────┐ │
│ │ Isolated Context    │ │
│ │ - Reads 50 files    │ │
│ │ - Searches patterns │ │
│ │ - Builds list       │ │
│ └─────────────────────┘ │
└────────────┬────────────┘
             │
    ▼
Summary returned to main session
(50 files → 500 token summary)
```

---

## Available Subagents

| Agent | Use For |
|-------|---------|
| `Explore` | Codebase exploration, file discovery |
| `Plan` | Architecture planning |
| `code-reviewer` | Code review |
| `code-analyzer` | Security and bug analysis |
| `debugger` | Debugging issues |
| `error-detective` | Error pattern analysis |
| `test-runner` | Running and analyzing tests |

---

## When to Delegate

### Always Delegate

- Searching across many files
- Exploring unfamiliar codebase
- Running comprehensive tests
- Analyzing large code sections

### Keep in Main Session

- Simple file reads (1-2 files)
- Quick edits
- Conversational context needed
- Iterative refinement

---

## Delegation Patterns

### Exploration

```
Use the Explore agent to:
1. Find all files related to authentication
2. Identify the main entry points
3. Map the authentication flow
```

### Code Review

```
Use the code-reviewer agent to review
the changes in src/api/ for security issues.
```

### Parallel Analysis

```
In parallel:
1. Use code-analyzer to check for security issues
2. Use test-runner to verify all tests pass
3. Use debugger to investigate the failing endpoint
```

### Research Task

```
Use Explore agent to understand:
1. How the database layer is structured
2. What ORM patterns are used
3. Where migrations are defined
```

---

## Controlling Subagents

### Specify Thoroughness

For Explore agent:

```
Use Explore agent (quick) to find config files

Use Explore agent (very thorough) to understand
the entire authentication architecture
```

### Set Scope

```
Use code-analyzer to check only src/auth/ directory
```

### Request Format

```
Use debugger agent and return:
1. Root cause
2. Affected files
3. Suggested fix
```

---

## Best Practices

### 1. Clear Instructions

```
# ❌ Vague
Explore the codebase

# ✅ Specific
Use Explore agent to find:
1. All REST API endpoint definitions
2. The router configuration
3. Middleware stack
```

### 2. Scope Appropriately

```
# ❌ Too broad
Analyze the entire project

# ✅ Focused
Analyze authentication module (src/auth/)
```

### 3. Request Summaries

```
Provide a concise summary with:
- Key findings
- File locations
- Recommendations
```

---

## Context Savings Example

Without delegation:
```
You: Find all database queries
Claude: *reads 50 files, 100k tokens consumed*
```

With delegation:
```
You: Use Explore agent to find all database queries
Subagent: *reads 50 files in isolated context*
Returns: 500 token summary with file list
```

**Savings**: ~99% context reduction for exploration.

---

## Chaining Subagents

For complex tasks, chain multiple agents:

```
1. Use Explore agent to find payment-related code
2. Use code-analyzer to check those files for security
3. Use code-reviewer to suggest improvements
4. Summarize all findings
```

Each agent works in isolation; you get summaries.

---

## Error Handling

If a subagent fails:

```
The Explore agent couldn't find matches.
Try:
1. Broaden search terms
2. Check different directories
3. Run manually with Grep tool
```

---

## See Also

- [Context Optimization](Context-Optimization) - Overview
- [Context Reduction Strategies](Context-Reduction-Strategies) - Other strategies
- [Session Workflow Patterns](Session-Workflow-Patterns) - Session organization
