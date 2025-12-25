# Workflow - Debugging Session

Optimized setup for debugging and troubleshooting.

---

## Session Setup

### Start Fresh

For complex debugging, start a clean session:

```bash
# New session with debugging focus
claude --no-plugins
```

### Add Debugging Context

Add to project CLAUDE.md:

```markdown
## Debugging Guidelines

### Error Analysis
1. Read the full stack trace
2. Identify the root cause, not symptoms
3. Check recent changes (git diff)
4. Look for similar issues in codebase

### Fix Approach
1. Reproduce the issue first
2. Write a failing test
3. Make minimal fix
4. Verify test passes
5. Check for side effects
```

---

## Debugging Prompts

### Stack Trace Analysis

```
I'm getting this error:

[paste stack trace]

Help me understand:
1. What's the root cause?
2. Which file/line is the issue?
3. How do I fix it?
```

### Bisect a Bug

```
This feature was working in commit abc123 but broken in def456.
Help me bisect and find where it broke.
```

### Performance Issue

```
This function is slow:
[paste code or file path]

Profile it and suggest optimizations.
```

### Memory Leak

```
The app's memory usage grows over time.
Help me find memory leaks in src/services/.
```

---

## Using Subagents

Delegate to specialized agents:

```
Debug this issue using subagents:
1. Use error-detective to find the root cause
2. Use code-analyzer to check for related issues
3. Suggest a fix
```

### Available Debug Agents

| Agent | Use For |
|-------|---------|
| `error-detective` | Error patterns, log analysis |
| `code-analyzer` | Code issues, vulnerabilities |
| `debugger` | General debugging |
| `test-runner` | Test failures |

---

## Common Debugging Scenarios

### Test Failure

```
This test is failing:

npm test -- --grep "user authentication"

Output:
[paste error]

Help me fix the test or the code.
```

### Build Error

```
Build is failing:

npm run build

Error:
[paste error]

Find and fix the issue.
```

### Type Error

```
TypeScript error:
[paste error]

What's wrong and how do I fix it?
```

### Runtime Exception

```
Uncaught exception in production:
[paste error and context]

1. What caused it?
2. How to prevent it?
```

---

## Debug Checklist

```markdown
## Debug Session: [Issue Description]

### Symptoms
- [ ] Error message documented
- [ ] Steps to reproduce known
- [ ] Environment identified (dev/prod/test)

### Investigation
- [ ] Stack trace analyzed
- [ ] Recent commits reviewed
- [ ] Logs checked
- [ ] Related code read

### Root Cause
[Description of actual cause]

### Fix
- [ ] Minimal fix implemented
- [ ] Test added/updated
- [ ] No regression introduced

### Prevention
- [ ] Error handling improved
- [ ] Monitoring added (if needed)
- [ ] Documentation updated
```

---

## Git Integration

### Find Breaking Change

```bash
# Let Claude help with git bisect
git bisect start
git bisect bad HEAD
git bisect good abc123
```

Then ask:
```
Run the test suite and tell me if this commit is good or bad.
```

### Check Recent Changes

```
What changed in the last 5 commits that could cause:
[describe the issue]
```

---

## Log Analysis

### Structured Logging

```
Analyze these logs for errors and anomalies:
[paste logs or path to log file]

Focus on:
1. Error patterns
2. Timing issues
3. Unusual sequences
```

### Production Logs

With Sentry MCP:

```
Check Sentry for recent errors in the authentication module.
Summarize the top issues and their frequency.
```

---

## Tips

1. **Start narrow** - Focus on one issue at a time
2. **Reproduce first** - Confirm the bug before fixing
3. **Read before asking** - Check error messages carefully
4. **Minimal changes** - Fix only what's broken
5. **Test the fix** - Don't assume it works

---

## Example Session

```
User: Getting "Cannot read property 'id' of undefined"
      in src/components/UserProfile.tsx:42

Claude: Let me read that file and understand the context...

[Reads file]

The issue is that `user` can be null when the component
first renders. Line 42:

const userId = user.id;  // user might be undefined

Fix: Add null check:

const userId = user?.id;

Or guard the entire render:

if (!user) return <Loading />;

Want me to apply this fix?
```

---

## See Also

- [Code Review Workflow](Examples-Workflow-Code-Review) - Review code
- [Data Analysis Workflow](Examples-Workflow-Data-Analysis) - Analyze data
- [Context Reduction](Context-Reduction-Strategies) - Save context
