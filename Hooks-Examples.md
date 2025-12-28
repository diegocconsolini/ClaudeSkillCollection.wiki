# Hook Examples

Ready-to-use hook templates for common scenarios.

## Complete Project Setup

### Directory Structure

```
your-project/
├── .claude/
│   ├── settings.json
│   └── hooks/
│       ├── stop-hook.sh
│       ├── protect-files.sh
│       └── auto-format.sh
```

### Full Configuration

**.claude/settings.json:**
```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": ".claude/hooks/stop-hook.sh",
            "timeout": 120
          }
        ]
      }
    ],
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": ".claude/hooks/protect-files.sh",
            "timeout": 5
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": ".claude/hooks/auto-format.sh",
            "timeout": 15
          }
        ]
      }
    ]
  }
}
```

---

## Stop Hook Templates

### Basic Build Check

```bash
#!/bin/bash
# .claude/hooks/stop-hook.sh
input=$(cat)

if [ "$(echo "$input" | jq -r '.stop_hook_active')" = "true" ]; then
  echo '{"decision": "approve"}'
  exit 0
fi

cd "$CLAUDE_PROJECT_DIR"
if pnpm build 2>/dev/null; then
  echo '{"decision": "approve"}'
else
  echo '{"decision": "block", "reason": "Build failed. Fix errors before stopping."}'
fi
```

### TypeScript + Lint + Test

```bash
#!/bin/bash
# .claude/hooks/stop-hook.sh
input=$(cat)

if [ "$(echo "$input" | jq -r '.stop_hook_active')" = "true" ]; then
  echo '{"decision": "approve"}'
  exit 0
fi

cd "$CLAUDE_PROJECT_DIR"
errors=""

# TypeScript check
echo "Running typecheck..." >&2
if ! pnpm typecheck 2>&1 >/dev/null; then
  errors="TypeScript errors. "
fi

# Lint check
echo "Running lint..." >&2
if ! pnpm lint 2>&1 >/dev/null; then
  errors="${errors}Lint errors. "
fi

# Test check
echo "Running tests..." >&2
if ! pnpm test --run 2>&1 >/dev/null; then
  errors="${errors}Tests failing. "
fi

if [ -n "$errors" ]; then
  echo "{\"decision\": \"block\", \"reason\": \"${errors}Fix these before stopping.\"}"
else
  echo '{"decision": "approve"}'
fi
```

### Python Project

```bash
#!/bin/bash
# .claude/hooks/stop-hook.sh
input=$(cat)

if [ "$(echo "$input" | jq -r '.stop_hook_active')" = "true" ]; then
  echo '{"decision": "approve"}'
  exit 0
fi

cd "$CLAUDE_PROJECT_DIR"
errors=""

# Type check with mypy
if ! mypy . 2>&1 >/dev/null; then
  errors="Type errors (mypy). "
fi

# Lint with ruff
if ! ruff check . 2>&1 >/dev/null; then
  errors="${errors}Lint errors (ruff). "
fi

# Tests
if ! pytest 2>&1 >/dev/null; then
  errors="${errors}Tests failing. "
fi

if [ -n "$errors" ]; then
  echo "{\"decision\": \"block\", \"reason\": \"${errors}Fix these issues.\"}"
else
  echo '{"decision": "approve"}'
fi
```

### Monorepo (pnpm workspaces)

```bash
#!/bin/bash
# .claude/hooks/stop-hook.sh
input=$(cat)

if [ "$(echo "$input" | jq -r '.stop_hook_active')" = "true" ]; then
  echo '{"decision": "approve"}'
  exit 0
fi

cd "$CLAUDE_PROJECT_DIR"

# Check all packages build
if ! pnpm -r build 2>&1 >/dev/null; then
  echo '{"decision": "block", "reason": "One or more packages failed to build."}'
  exit 0
fi

# Check all packages typecheck
if ! pnpm -r typecheck 2>&1 >/dev/null; then
  echo '{"decision": "block", "reason": "TypeScript errors in one or more packages."}'
  exit 0
fi

echo '{"decision": "approve"}'
```

---

## PreToolUse Templates

### Protect Critical Files

```bash
#!/bin/bash
# .claude/hooks/protect-files.sh
input=$(cat)
file_path=$(echo "$input" | jq -r '.tool_input.file_path // .tool_input.path // ""')

protected=(
  "docker-compose.yml"
  "docker-compose.yaml"
  "pnpm-workspace.yaml"
  "package-lock.json"
  "pnpm-lock.yaml"
  ".env"
  ".env.local"
  ".github/workflows"
)

for pattern in "${protected[@]}"; do
  if [[ "$file_path" == *"$pattern"* ]]; then
    echo "{\"decision\": \"block\", \"reason\": \"Protected file: $pattern. Describe what you want to change and I'll guide you.\"}"
    exit 0
  fi
done

echo '{"decision": "approve"}'
```

### Block Dangerous Bash Commands

```bash
#!/bin/bash
# .claude/hooks/safe-bash.sh
input=$(cat)
tool_name=$(echo "$input" | jq -r '.tool_name')

if [ "$tool_name" != "Bash" ]; then
  echo '{"decision": "approve"}'
  exit 0
fi

command=$(echo "$input" | jq -r '.tool_input.command')

# Dangerous patterns
if [[ "$command" == *"rm -rf /"* ]] || \
   [[ "$command" == *"rm -rf ~"* ]] || \
   [[ "$command" == *"rm -rf \$HOME"* ]] || \
   [[ "$command" == *"mkfs"* ]] || \
   [[ "$command" == *"> /dev/"* ]] || \
   [[ "$command" == *"dd if="* && "$command" == *"of=/dev/"* ]]; then
  echo '{"decision": "block", "reason": "Blocked potentially dangerous command."}'
  exit 0
fi

echo '{"decision": "approve"}'
```

### Enforce File Naming

```bash
#!/bin/bash
# .claude/hooks/naming-convention.sh
input=$(cat)
tool_name=$(echo "$input" | jq -r '.tool_name')

if [ "$tool_name" != "Write" ]; then
  echo '{"decision": "approve"}'
  exit 0
fi

file_path=$(echo "$input" | jq -r '.tool_input.file_path')
filename=$(basename "$file_path")

# React components should be PascalCase
if [[ "$file_path" == *"/components/"* && "$file_path" == *.tsx ]]; then
  if [[ ! "$filename" =~ ^[A-Z] ]]; then
    echo '{"decision": "block", "reason": "Component files should use PascalCase (e.g., MyComponent.tsx)"}'
    exit 0
  fi
fi

# Hooks should start with 'use'
if [[ "$file_path" == *"/hooks/"* && "$file_path" == *.ts ]]; then
  if [[ ! "$filename" =~ ^use ]]; then
    echo '{"decision": "block", "reason": "Hook files should start with use (e.g., useMyHook.ts)"}'
    exit 0
  fi
fi

echo '{"decision": "approve"}'
```

---

## PostToolUse Templates

### Auto-Format Code

```bash
#!/bin/bash
# .claude/hooks/auto-format.sh
input=$(cat)
file_path=$(echo "$input" | jq -r '.tool_input.file_path // .tool_input.path // ""')

cd "$CLAUDE_PROJECT_DIR"

# JavaScript/TypeScript
if [[ "$file_path" == *.ts || "$file_path" == *.tsx || "$file_path" == *.js || "$file_path" == *.jsx ]]; then
  prettier --write "$file_path" 2>/dev/null || true
fi

# Python
if [[ "$file_path" == *.py ]]; then
  black "$file_path" 2>/dev/null || true
  isort "$file_path" 2>/dev/null || true
fi

# JSON
if [[ "$file_path" == *.json ]]; then
  prettier --write "$file_path" 2>/dev/null || true
fi

echo '{"decision": "approve"}'
```

### Validate and Report

```bash
#!/bin/bash
# .claude/hooks/validate-code.sh
input=$(cat)
file_path=$(echo "$input" | jq -r '.tool_input.file_path // ""')

cd "$CLAUDE_PROJECT_DIR"

# TypeScript validation
if [[ "$file_path" == *.ts || "$file_path" == *.tsx ]]; then
  if ! npx tsc --noEmit "$file_path" 2>&1; then
    echo '{"decision": "block", "reason": "TypeScript errors in this file. Fix them."}'
    exit 0
  fi
fi

# Python validation
if [[ "$file_path" == *.py ]]; then
  if ! python -m py_compile "$file_path" 2>&1; then
    echo '{"decision": "block", "reason": "Python syntax error. Fix it."}'
    exit 0
  fi
fi

echo '{"decision": "approve"}'
```

### Log Changes

```bash
#!/bin/bash
# .claude/hooks/log-changes.sh
input=$(cat)
tool_name=$(echo "$input" | jq -r '.tool_name')
file_path=$(echo "$input" | jq -r '.tool_input.file_path // .tool_input.path // .tool_input.command // "unknown"')
timestamp=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
session_id=$(echo "$input" | jq -r '.session_id')

log_dir="$CLAUDE_PROJECT_DIR/.claude/logs"
mkdir -p "$log_dir"

echo "{\"ts\":\"$timestamp\",\"session\":\"$session_id\",\"tool\":\"$tool_name\",\"target\":\"$file_path\"}" >> "$log_dir/changes.jsonl"

echo '{"decision": "approve"}'
```

---

## Testing Your Hooks

### Test Stop Hook

```bash
# Simulate normal stop
echo '{"stop_hook_active": false, "session_id": "test"}' | .claude/hooks/stop-hook.sh

# Simulate second attempt (should approve)
echo '{"stop_hook_active": true, "session_id": "test"}' | .claude/hooks/stop-hook.sh
```

### Test PreToolUse Hook

```bash
# Simulate Edit on protected file
echo '{"tool_name": "Edit", "tool_input": {"file_path": "docker-compose.yml"}}' | .claude/hooks/protect-files.sh

# Simulate Edit on normal file
echo '{"tool_name": "Edit", "tool_input": {"file_path": "src/index.ts"}}' | .claude/hooks/protect-files.sh
```

### Test PostToolUse Hook

```bash
# Simulate Write completion
echo '{"tool_name": "Write", "tool_input": {"file_path": "src/test.ts"}, "tool_result": {"success": true}}' | .claude/hooks/auto-format.sh
```

---

## Prompt-Based Hook Examples

### AI-Powered Stop Validation

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Review the conversation. Check if:\n1. All requested features are implemented\n2. All errors have been fixed\n3. Tests pass (if mentioned)\n\nRespond with JSON only:\n{\"decision\": \"approve\"} if complete\n{\"decision\": \"block\", \"reason\": \"what's missing\"} if incomplete",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

### AI Code Review on Edit

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit",
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Review this code change. Check for:\n1. Obvious bugs\n2. Security issues\n3. Breaking changes\n\nFile: $TOOL_INPUT_FILE_PATH\nChange: $TOOL_INPUT\n\nRespond with JSON:\n{\"decision\": \"approve\"} if OK\n{\"decision\": \"block\", \"reason\": \"issue found\"} if problematic",
            "timeout": 20
          }
        ]
      }
    ]
  }
}
```
