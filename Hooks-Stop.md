# Stop Hooks

Stop hooks run when Claude finishes responding and is about to stop. They act as **quality gates** that ensure work is complete and correct.

## When Stop Hooks Run

```
Claude finishes working
        ↓
About to return control to you
        ↓
🔴 STOP HOOK EXECUTES
        ↓
Hook returns "approve" → Claude stops
Hook returns "block"   → Claude continues with reason
```

**Important**: Stop hooks do NOT run when you interrupt with Ctrl+C.

## Configuration

### Basic Setup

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
    ]
  }
}
```

### Hook Types

**Command-based** (runs a script):
```json
{
  "type": "command",
  "command": ".claude/hooks/stop-hook.sh",
  "timeout": 60
}
```

**Prompt-based** (uses AI evaluation):
```json
{
  "type": "prompt",
  "prompt": "Check if all tasks are complete. Return JSON: {\"decision\": \"approve\"} or {\"decision\": \"block\", \"reason\": \"what's missing\"}",
  "timeout": 30
}
```

## Input Format

Your hook receives JSON via stdin:

```json
{
  "session_id": "abc123",
  "transcript_path": "~/.claude/projects/.../session.jsonl",
  "hook_event_name": "Stop",
  "stop_hook_active": true,
  "cwd": "/path/to/project",
  "permission_mode": "default"
}
```

### Key Fields

| Field | Description |
|-------|-------------|
| `stop_hook_active` | `true` if Claude is continuing from a previous hook block. **Check this to prevent infinite loops.** |
| `transcript_path` | Path to full conversation history (JSON lines) |
| `cwd` | Current working directory |
| `session_id` | Unique session identifier |

## Output Format

### Allow Stop
```json
{"decision": "approve"}
```

### Block Stop (Claude continues)
```json
{"decision": "block", "reason": "Tests are failing. Fix them before stopping."}
```

### Force Stop (override)
```json
{"continue": false, "stopReason": "Maximum attempts reached"}
```

## Environment Variables

Available in your hook scripts:

| Variable | Description |
|----------|-------------|
| `CLAUDE_PROJECT_DIR` | Absolute path to project root |
| `CLAUDE_CODE_REMOTE` | "true" if running in cloud |

## Preventing Infinite Loops

**Critical**: Always check `stop_hook_active`:

```bash
#!/bin/bash
input=$(cat)

# MUST CHECK THIS FIRST
if [ "$(echo "$input" | jq -r '.stop_hook_active')" = "true" ]; then
  echo '{"decision": "approve"}'
  exit 0
fi

# Your validation logic here...
```

Without this check:
1. Hook blocks → Claude continues
2. Claude tries to stop → Hook blocks again
3. Infinite loop!

## Common Patterns

### Build Check
```bash
#!/bin/bash
input=$(cat)

if [ "$(echo "$input" | jq -r '.stop_hook_active')" = "true" ]; then
  echo '{"decision": "approve"}'
  exit 0
fi

cd "$CLAUDE_PROJECT_DIR"
if pnpm build 2>/dev/null; then
  echo '{"decision": "approve"}'
else
  echo '{"decision": "block", "reason": "Build failed. Fix compilation errors."}'
fi
```

### Test Check
```bash
#!/bin/bash
input=$(cat)

if [ "$(echo "$input" | jq -r '.stop_hook_active')" = "true" ]; then
  echo '{"decision": "approve"}'
  exit 0
fi

cd "$CLAUDE_PROJECT_DIR"
if pnpm test --run 2>/dev/null; then
  echo '{"decision": "approve"}'
else
  echo '{"decision": "block", "reason": "Tests failing. Fix them before stopping."}'
fi
```

### Combined Quality Gate
```bash
#!/bin/bash
input=$(cat)

if [ "$(echo "$input" | jq -r '.stop_hook_active')" = "true" ]; then
  echo '{"decision": "approve"}'
  exit 0
fi

cd "$CLAUDE_PROJECT_DIR"
errors=""

pnpm typecheck 2>/dev/null || errors="TypeScript errors. "
pnpm build 2>/dev/null || errors="${errors}Build failed. "
pnpm test --run 2>/dev/null || errors="${errors}Tests failing. "

if [ -n "$errors" ]; then
  echo "{\"decision\": \"block\", \"reason\": \"${errors}Fix these issues.\"}"
else
  echo '{"decision": "approve"}'
fi
```

## Long-Running Tasks

Stop hooks work well in long sessions because they're **stateless**:

- They check current project state (build, tests)
- They don't rely on conversation history
- They survive context compaction

The codebase state is the source of truth, not what Claude remembers.

## Best Practices

1. **Always check `stop_hook_active`** - Prevents infinite loops
2. **Keep checks stateless** - Verify current state, not history
3. **Set appropriate timeouts** - Build checks may need 60-120s
4. **Provide clear reasons** - Tell Claude exactly what to fix
5. **Log to stderr for debugging** - `echo "Debug info" >&2`
6. **Test hooks manually first** - `echo '{"stop_hook_active": false}' | ./hook.sh`

## Limitations

- No matcher support (applies to all stops)
- Doesn't run on Ctrl+C interrupt
- Only affects main agent (subagents use SubagentStop)
- Cannot access conversation history reliably after compaction
