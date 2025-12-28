# PreToolUse Hooks

PreToolUse hooks run **before** Claude executes a tool. They can block, modify, or approve tool calls.

## When PreToolUse Hooks Run

```
Claude decides to use a tool (Edit, Write, Bash, etc.)
        ↓
🔴 PreToolUse HOOK EXECUTES
        ↓
Hook returns "approve" → Tool executes
Hook returns "block"   → Tool blocked, Claude sees reason
```

## Configuration

### Basic Setup

**.claude/settings.json:**
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": ".claude/hooks/pre-tool.sh",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

### Matcher Patterns

Unlike Stop hooks, PreToolUse supports **matchers** to filter which tools trigger the hook:

| Matcher | Matches |
|---------|---------|
| `Edit` | Only Edit tool |
| `Write` | Only Write tool |
| `Edit\|Write` | Edit OR Write |
| `Bash` | Only Bash tool |
| `.*` | All tools |

## Input Format

Your hook receives JSON via stdin:

```json
{
  "session_id": "abc123",
  "hook_event_name": "PreToolUse",
  "tool_name": "Edit",
  "tool_input": {
    "file_path": "/path/to/file.ts",
    "old_string": "...",
    "new_string": "..."
  },
  "cwd": "/path/to/project"
}
```

### Key Fields

| Field | Description |
|-------|-------------|
| `tool_name` | Name of the tool being called (Edit, Write, Bash, etc.) |
| `tool_input` | The parameters being passed to the tool |
| `cwd` | Current working directory |

## Output Format

### Allow Tool
```json
{"decision": "approve"}
```

### Block Tool
```json
{"decision": "block", "reason": "Cannot edit protected file."}
```

## Common Use Cases

### 1. Protect Critical Files

```bash
#!/bin/bash
input=$(cat)
file_path=$(echo "$input" | jq -r '.tool_input.file_path // .tool_input.path // ""')

# List of protected files/patterns
protected=(
  "docker-compose.yml"
  "pnpm-workspace.yaml"
  ".github/workflows"
  "package-lock.json"
  ".env"
)

for pattern in "${protected[@]}"; do
  if [[ "$file_path" == *"$pattern"* ]]; then
    echo "{\"decision\": \"block\", \"reason\": \"Protected file: $pattern. Ask user for explicit permission.\"}"
    exit 0
  fi
done

echo '{"decision": "approve"}'
```

### 2. Prevent Dangerous Bash Commands

```bash
#!/bin/bash
input=$(cat)
tool_name=$(echo "$input" | jq -r '.tool_name')

if [ "$tool_name" != "Bash" ]; then
  echo '{"decision": "approve"}'
  exit 0
fi

command=$(echo "$input" | jq -r '.tool_input.command')

# Block dangerous commands
dangerous_patterns=(
  "rm -rf /"
  "rm -rf ~"
  "rm -rf \$HOME"
  "> /dev/sda"
  "mkfs"
  "dd if="
)

for pattern in "${dangerous_patterns[@]}"; do
  if [[ "$command" == *"$pattern"* ]]; then
    echo "{\"decision\": \"block\", \"reason\": \"Blocked dangerous command pattern: $pattern\"}"
    exit 0
  fi
done

echo '{"decision": "approve"}'
```

### 3. Enforce File Naming Conventions

```bash
#!/bin/bash
input=$(cat)
tool_name=$(echo "$input" | jq -r '.tool_name')

if [ "$tool_name" != "Write" ]; then
  echo '{"decision": "approve"}'
  exit 0
fi

file_path=$(echo "$input" | jq -r '.tool_input.file_path')

# Enforce kebab-case for TypeScript files
if [[ "$file_path" == *.ts || "$file_path" == *.tsx ]]; then
  filename=$(basename "$file_path")
  if [[ "$filename" =~ [A-Z] ]]; then
    echo '{"decision": "block", "reason": "TypeScript files must use kebab-case naming (e.g., my-component.tsx, not MyComponent.tsx)"}'
    exit 0
  fi
fi

echo '{"decision": "approve"}'
```

### 4. Require Test Files for New Components

```bash
#!/bin/bash
input=$(cat)
tool_name=$(echo "$input" | jq -r '.tool_name')

if [ "$tool_name" != "Write" ]; then
  echo '{"decision": "approve"}'
  exit 0
fi

file_path=$(echo "$input" | jq -r '.tool_input.file_path')

# If creating a component, check if test exists
if [[ "$file_path" == *"/components/"* && "$file_path" == *.tsx && "$file_path" != *.test.* ]]; then
  test_file="${file_path%.tsx}.test.tsx"
  if [ ! -f "$test_file" ]; then
    echo '{"decision": "block", "reason": "Create test file first: '"$test_file"'"}'
    exit 0
  fi
fi

echo '{"decision": "approve"}'
```

## Configuration with Multiple Matchers

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": ".claude/hooks/protect-files.sh"
          }
        ]
      },
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": ".claude/hooks/safe-bash.sh"
          }
        ]
      }
    ]
  }
}
```

## Best Practices

1. **Use specific matchers** - Don't run hooks for every tool unnecessarily
2. **Keep hooks fast** - PreToolUse hooks delay tool execution
3. **Be specific in block reasons** - Help Claude understand what to do instead
4. **Test with real tool inputs** - Mock the JSON structure in testing
5. **Don't over-protect** - Too many blocks frustrate the workflow

## Differences from Stop Hooks

| Aspect | PreToolUse | Stop |
|--------|-----------|------|
| **When** | Before each tool | Before Claude stops |
| **Matcher support** | Yes | No |
| **Frequency** | Many times per session | Once per response |
| **Use case** | Protect/validate specific actions | Quality gates |
