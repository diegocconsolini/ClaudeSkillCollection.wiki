# PostToolUse Hooks

PostToolUse hooks run **after** a tool completes. They can validate results, trigger follow-up actions, or block based on output.

## When PostToolUse Hooks Run

```
Tool executes (Edit, Write, Bash, etc.)
        ↓
Tool returns result
        ↓
🔴 PostToolUse HOOK EXECUTES
        ↓
Hook can validate, log, or trigger actions
```

## Configuration

### Basic Setup

**.claude/settings.json:**
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": ".claude/hooks/post-tool.sh",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

### Matcher Patterns

Same as PreToolUse - filter by tool name:

| Matcher | Matches |
|---------|---------|
| `Edit` | Only Edit tool |
| `Write` | Only Write tool |
| `Edit\|Write` | Edit OR Write |
| `Bash` | Only Bash tool |
| `.*` | All tools |

## Input Format

Your hook receives JSON via stdin including the tool result:

```json
{
  "session_id": "abc123",
  "hook_event_name": "PostToolUse",
  "tool_name": "Write",
  "tool_input": {
    "file_path": "/path/to/file.ts",
    "content": "..."
  },
  "tool_result": {
    "success": true,
    "message": "File written successfully"
  },
  "cwd": "/path/to/project"
}
```

### Key Fields

| Field | Description |
|-------|-------------|
| `tool_name` | Name of the tool that executed |
| `tool_input` | Parameters that were passed to the tool |
| `tool_result` | Output/result from the tool |
| `cwd` | Current working directory |

## Output Format

### Approve (continue normally)
```json
{"decision": "approve"}
```

### Block (signal issue to Claude)
```json
{"decision": "block", "reason": "File failed lint check. Fix the issues."}
```

## Common Use Cases

### 1. Auto-Format After Write/Edit

```bash
#!/bin/bash
input=$(cat)
file_path=$(echo "$input" | jq -r '.tool_input.file_path // .tool_input.path // ""')

# Only format TypeScript/JavaScript
if [[ "$file_path" == *.ts || "$file_path" == *.tsx || "$file_path" == *.js || "$file_path" == *.jsx ]]; then
  cd "$CLAUDE_PROJECT_DIR"

  # Run prettier
  if command -v prettier &> /dev/null; then
    prettier --write "$file_path" 2>/dev/null
  fi

  # Run eslint fix
  if command -v eslint &> /dev/null; then
    eslint --fix "$file_path" 2>/dev/null
  fi
fi

echo '{"decision": "approve"}'
```

### 2. Validate TypeScript After Edit

```bash
#!/bin/bash
input=$(cat)
file_path=$(echo "$input" | jq -r '.tool_input.file_path // ""')

# Only check TypeScript files
if [[ "$file_path" != *.ts && "$file_path" != *.tsx ]]; then
  echo '{"decision": "approve"}'
  exit 0
fi

cd "$CLAUDE_PROJECT_DIR"

# Run typecheck on the specific file
if ! npx tsc --noEmit "$file_path" 2>&1; then
  echo '{"decision": "block", "reason": "TypeScript errors in '"$file_path"'. Fix type errors."}'
  exit 0
fi

echo '{"decision": "approve"}'
```

### 3. Run Tests After Component Changes

```bash
#!/bin/bash
input=$(cat)
file_path=$(echo "$input" | jq -r '.tool_input.file_path // ""')

# Only for component files
if [[ "$file_path" != *"/components/"* ]]; then
  echo '{"decision": "approve"}'
  exit 0
fi

cd "$CLAUDE_PROJECT_DIR"

# Find and run related test
test_file="${file_path%.tsx}.test.tsx"
if [ -f "$test_file" ]; then
  if ! pnpm test --run "$test_file" 2>/dev/null; then
    echo '{"decision": "block", "reason": "Tests failing for this component. Fix them."}'
    exit 0
  fi
fi

echo '{"decision": "approve"}'
```

### 4. Log All File Changes

```bash
#!/bin/bash
input=$(cat)
tool_name=$(echo "$input" | jq -r '.tool_name')
file_path=$(echo "$input" | jq -r '.tool_input.file_path // .tool_input.path // "unknown"')
timestamp=$(date -u +"%Y-%m-%dT%H:%M:%SZ")

# Log to file
log_file="$CLAUDE_PROJECT_DIR/.claude/change-log.jsonl"
mkdir -p "$(dirname "$log_file")"

echo "{\"timestamp\": \"$timestamp\", \"tool\": \"$tool_name\", \"file\": \"$file_path\"}" >> "$log_file"

echo '{"decision": "approve"}'
```

### 5. Validate JSON Files

```bash
#!/bin/bash
input=$(cat)
file_path=$(echo "$input" | jq -r '.tool_input.file_path // ""')

# Only check JSON files
if [[ "$file_path" != *.json ]]; then
  echo '{"decision": "approve"}'
  exit 0
fi

# Validate JSON syntax
if ! jq empty "$file_path" 2>/dev/null; then
  echo '{"decision": "block", "reason": "Invalid JSON syntax in '"$file_path"'. Fix the JSON."}'
  exit 0
fi

echo '{"decision": "approve"}'
```

### 6. Check for Secrets in Code

```bash
#!/bin/bash
input=$(cat)
file_path=$(echo "$input" | jq -r '.tool_input.file_path // ""')

# Skip non-code files
if [[ "$file_path" == *.md || "$file_path" == *.json || "$file_path" == *.yaml ]]; then
  echo '{"decision": "approve"}'
  exit 0
fi

# Check for potential secrets
if grep -qE "(api[_-]?key|password|secret|token)\s*[:=]\s*['\"][^'\"]+['\"]" "$file_path" 2>/dev/null; then
  echo '{"decision": "block", "reason": "Potential hardcoded secret detected in '"$file_path"'. Use environment variables instead."}'
  exit 0
fi

echo '{"decision": "approve"}'
```

## Configuration with Multiple Post-Hooks

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": ".claude/hooks/auto-format.sh"
          },
          {
            "type": "command",
            "command": ".claude/hooks/validate-ts.sh"
          }
        ]
      },
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": ".claude/hooks/log-commands.sh"
          }
        ]
      }
    ]
  }
}
```

## Best Practices

1. **Keep it fast** - Post-hooks run after every matching tool
2. **Don't break the flow** - Use "approve" unless there's a real issue
3. **Auto-fix when possible** - Format code instead of just complaining
4. **Log for debugging** - Useful for tracking what Claude changed
5. **Be selective with matchers** - Don't run heavy hooks on every tool

## Differences from Other Hooks

| Aspect | PostToolUse | PreToolUse | Stop |
|--------|-------------|-----------|------|
| **When** | After tool completes | Before tool runs | Before Claude stops |
| **Has result** | Yes | No | No |
| **Can modify** | No (already done) | Can block | Can block |
| **Best for** | Validate, format, log | Protect, prevent | Quality gates |
