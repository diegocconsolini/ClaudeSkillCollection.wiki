# Hooks Overview

Hooks are custom scripts that run automatically at specific points during Claude Code's execution. They act as **quality gates** and **automation triggers** that ensure consistent, high-quality output.

## What Are Hooks?

Hooks intercept Claude Code at key moments:

```
You ask Claude something
        ↓
Claude is about to use a tool
        ↓
🔴 PreToolUse HOOK (can block/modify)
        ↓
Tool executes
        ↓
🔴 PostToolUse HOOK (can validate results)
        ↓
Claude finishes responding
        ↓
🔴 Stop HOOK (can block stopping)
        ↓
Claude stops (or continues if blocked)
```

## Hook Types

| Hook | When It Runs | Use Case |
|------|--------------|----------|
| **Stop** | Claude finishes and is about to stop | Quality gates (build, test, lint) |
| **PreToolUse** | Before a tool executes | Protect files, validate inputs |
| **PostToolUse** | After a tool completes | Validate results, auto-format |
| **SubagentStop** | Subagent finishes | Validate subagent work |

## Why Use Hooks?

### 1. Quality Gates
Ensure code always builds and tests pass before Claude stops:
```bash
pnpm build && pnpm test || echo "Fix errors before stopping"
```

### 2. File Protection
Prevent accidental modifications to critical files:
```bash
# Block edits to docker-compose.yml without explicit permission
```

### 3. Automation
Auto-format files, run linters, update documentation:
```bash
prettier --write "$file_path"
```

### 4. Consistency
Enforce team standards across all Claude sessions.

## Quick Start

1. Create hooks directory:
```bash
mkdir -p .claude/hooks
```

2. Create a simple stop hook:
```bash
cat > .claude/hooks/stop-hook.sh << 'EOF'
#!/bin/bash
input=$(cat)

if [ "$(echo "$input" | jq -r '.stop_hook_active')" = "true" ]; then
  echo '{"decision": "approve"}'
  exit 0
fi

cd "$CLAUDE_PROJECT_DIR"
pnpm build 2>/dev/null || {
  echo '{"decision": "block", "reason": "Build failed. Fix errors."}'
  exit 0
}

echo '{"decision": "approve"}'
EOF
chmod +x .claude/hooks/stop-hook.sh
```

3. Configure Claude to use it:
```json
// .claude/settings.json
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
    ]
  }
}
```

## Key Concepts

### Stateless Validation
Hooks check **current state**, not conversation history. This works well because:
- Code state is truth (does it build? do tests pass?)
- Survives context compaction in long sessions
- Simple and reliable

### Decision Output
Hooks return JSON decisions:
```json
{"decision": "approve"}
{"decision": "block", "reason": "Why Claude should continue working"}
```

### Infinite Loop Prevention
Always check `stop_hook_active` to prevent hooks from blocking forever:
```bash
if [ "$(echo "$input" | jq -r '.stop_hook_active')" = "true" ]; then
  echo '{"decision": "approve"}'
  exit 0
fi
```

## Per Project vs Global

| Scope | Location | Use Case |
|-------|----------|----------|
| **Per Project** | `.claude/settings.json` | Team-shared quality gates |
| **Global** | `~/.claude/settings.json` | Personal preferences |

Both can coexist - global hooks run first, then project hooks.

## Next Steps

- [Stop Hooks](Hooks-Stop) - Quality gates before Claude stops
- [PreToolUse Hooks](Hooks-PreToolUse) - Intercept before tool execution
- [PostToolUse Hooks](Hooks-PostToolUse) - Validate after tool completion
- [Hook Examples](Hooks-Examples) - Ready-to-use templates
