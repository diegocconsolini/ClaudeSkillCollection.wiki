# Hooks Best Practices

Guidelines for effective, reliable, and maintainable hooks.

## General Principles

### 1. Keep Hooks Stateless

Hooks should check **current state**, not remember past actions:

```bash
# GOOD: Checks current state
pnpm build  # Does the project build right now?
pnpm test   # Do tests pass right now?

# BAD: Tries to track history
# "Did Claude create the file I asked for 100 messages ago?"
```

**Why**: Hooks run fresh each time. After context compaction in long sessions, conversation history is summarized and may be incomplete.

### 2. Always Prevent Infinite Loops

For Stop hooks, always check `stop_hook_active`:

```bash
#!/bin/bash
input=$(cat)

# CRITICAL: Check this first
if [ "$(echo "$input" | jq -r '.stop_hook_active')" = "true" ]; then
  echo '{"decision": "approve"}'
  exit 0
fi

# Your checks here...
```

Without this, a blocking hook creates an infinite loop:
```
Hook blocks → Claude continues → Hook blocks → Claude continues → ...
```

### 3. Provide Actionable Feedback

Tell Claude exactly what to fix:

```bash
# GOOD: Specific and actionable
echo '{"decision": "block", "reason": "TypeScript error in src/utils.ts line 42: Property X does not exist. Add the property or fix the type."}'

# BAD: Vague
echo '{"decision": "block", "reason": "Something is wrong."}'
```

### 4. Set Appropriate Timeouts

Match timeout to task complexity:

| Task | Timeout |
|------|---------|
| File check | 5s |
| Lint single file | 15s |
| Build check | 60-120s |
| Full test suite | 120-300s |

```json
{
  "type": "command",
  "command": ".claude/hooks/build-check.sh",
  "timeout": 120
}
```

### 5. Use Matchers to Reduce Overhead

Don't run hooks unnecessarily:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",  // Only file modifications
        "hooks": [...]
      }
    ]
  }
}
```

Available matchers: `Edit`, `Write`, `Bash`, `Read`, `Glob`, `Grep`, etc.

---

## Stop Hook Best Practices

### Do: Check Build/Test/Lint
```bash
cd "$CLAUDE_PROJECT_DIR"
pnpm build && pnpm test && pnpm lint
```

### Do: Exit Early on Second Attempt
```bash
if [ "$(echo "$input" | jq -r '.stop_hook_active')" = "true" ]; then
  echo '{"decision": "approve"}'
  exit 0
fi
```

### Do: Log Debug Info to stderr
```bash
echo "Running build check..." >&2  # Won't affect JSON output
```

### Don't: Make Expensive Network Calls
```bash
# AVOID: Slow and unreliable
curl https://api.example.com/validate
```

### Don't: Rely on Conversation History
```bash
# AVOID: History may be compacted
# "Check if Claude created all files requested in the first message"
```

---

## PreToolUse Best Practices

### Do: Protect Critical Files
```bash
protected=("docker-compose.yml" ".env" "package-lock.json")
for p in "${protected[@]}"; do
  if [[ "$file_path" == *"$p"* ]]; then
    echo '{"decision": "block", "reason": "Protected file."}'
    exit 0
  fi
done
```

### Do: Keep Checks Fast
PreToolUse runs before every matching tool - slow hooks delay everything.

### Do: Be Specific About What's Blocked
```bash
# GOOD
echo '{"decision": "block", "reason": "Cannot edit .env files. Use .env.example instead."}'

# BAD
echo '{"decision": "block", "reason": "Blocked."}'
```

### Don't: Block Too Aggressively
Over-protection frustrates the workflow. Only protect truly critical files.

---

## PostToolUse Best Practices

### Do: Auto-Fix When Possible
```bash
# Format instead of just complaining
prettier --write "$file_path" 2>/dev/null
echo '{"decision": "approve"}'
```

### Do: Validate Silently on Success
```bash
if jq empty "$file_path" 2>/dev/null; then
  echo '{"decision": "approve"}'
else
  echo '{"decision": "block", "reason": "Invalid JSON syntax."}'
fi
```

### Do: Log Changes for Auditing
```bash
echo "{\"time\":\"$(date)\",\"file\":\"$file_path\"}" >> .claude/change-log.jsonl
echo '{"decision": "approve"}'
```

### Don't: Run Full Test Suite
Too slow for every file change. Save comprehensive checks for Stop hooks.

---

## Script Structure Template

```bash
#!/bin/bash
set -e  # Exit on error

# 1. Read input
input=$(cat)

# 2. Extract fields
tool_name=$(echo "$input" | jq -r '.tool_name // ""')
file_path=$(echo "$input" | jq -r '.tool_input.file_path // .tool_input.path // ""')
stop_hook_active=$(echo "$input" | jq -r '.stop_hook_active // false')

# 3. For Stop hooks: prevent infinite loops
if [ "$stop_hook_active" = "true" ]; then
  echo '{"decision": "approve"}'
  exit 0
fi

# 4. Your validation logic
cd "$CLAUDE_PROJECT_DIR"

# ... checks ...

# 5. Output decision
if [ $check_passed ]; then
  echo '{"decision": "approve"}'
else
  echo '{"decision": "block", "reason": "Specific error message."}'
fi
```

---

## Testing Hooks

### Manual Testing

```bash
# Test with sample input
echo '{"stop_hook_active": false}' | .claude/hooks/stop-hook.sh

# Test file protection
echo '{"tool_name": "Edit", "tool_input": {"file_path": ".env"}}' | .claude/hooks/protect-files.sh
```

### Debugging

```bash
# Add debug output to stderr (doesn't affect JSON)
echo "DEBUG: file_path=$file_path" >&2

# Check hook exit code
echo '{}' | .claude/hooks/stop-hook.sh; echo "Exit: $?"
```

### Validate JSON Output

```bash
# Ensure output is valid JSON
.claude/hooks/stop-hook.sh <<< '{}' | jq .
```

---

## Common Mistakes

| Mistake | Problem | Solution |
|---------|---------|----------|
| No `stop_hook_active` check | Infinite loops | Always check first |
| Slow hooks | Delays every tool call | Use timeouts, optimize checks |
| Vague error messages | Claude doesn't know what to fix | Be specific |
| Too many blocks | Frustrating workflow | Only protect essentials |
| Network calls in hooks | Unreliable, slow | Prefer local checks |
| Hardcoded paths | Breaks on other machines | Use `$CLAUDE_PROJECT_DIR` |
| No stderr for debugging | Hard to troubleshoot | `echo "msg" >&2` |

---

## Security Considerations

1. **Hooks run with your permissions** - They can access anything you can
2. **Don't log secrets** - Avoid capturing sensitive data in logs
3. **Validate paths** - Prevent path traversal in file checks
4. **Quote variables** - Prevent shell injection: `"$file_path"` not `$file_path`
5. **Review team hooks** - Understand what hooks do before enabling

---

## Performance Guidelines

| Guideline | Why |
|-----------|-----|
| PreToolUse hooks < 5s | Run before every tool |
| PostToolUse hooks < 15s | Run after every tool |
| Stop hooks < 120s | Run once per response |
| Use specific matchers | Avoid unnecessary runs |
| Cache expensive results | Don't recompute every time |
