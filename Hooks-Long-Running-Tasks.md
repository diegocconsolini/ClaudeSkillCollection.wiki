# Hooks in Long-Running Tasks

How hooks behave during extended Claude Code sessions and context compaction.

## Understanding Context Compaction

During long sessions, Claude's context window fills up. When this happens:

1. Claude **summarizes** the conversation
2. Older messages are **compacted** into a summary
3. Claude continues with summary + recent messages

```
Messages 1-100:    Full detail
[COMPACTION HAPPENS]
Messages 1-100:    Compressed to summary
Messages 101-200:  Full detail
```

## How Hooks Are Affected

### What Resets After Compaction

| Item | Behavior |
|------|----------|
| `stop_hook_active` | Resets to `false` - only tracks within current context |
| Hook script state | Lost - hooks are stateless |
| Conversation history | Summarized - details may be lost |

### What Survives Compaction

| Item | Behavior |
|------|----------|
| `transcript_path` | Points to session file (survives) |
| Project files | Unchanged - codebase state persists |
| Hook scripts | Unchanged - files on disk |
| External state files | Persist if you create them |

## The Key Insight

**Hooks that check codebase state work well:**
```bash
# These are reliable regardless of compaction
pnpm build      # Does it compile?
pnpm test       # Do tests pass?
git status      # What files changed?
```

**Hooks that need conversation history may fail:**
```bash
# These are unreliable after compaction
# "Did Claude implement feature X from message #5?"
# "Were all tasks from the original request completed?"
```

## Strategies for Long Tasks

### 1. Use Stateless Checks (Recommended)

Design hooks to verify current state, not history:

```bash
#!/bin/bash
input=$(cat)

if [ "$(echo "$input" | jq -r '.stop_hook_active')" = "true" ]; then
  echo '{"decision": "approve"}'
  exit 0
fi

cd "$CLAUDE_PROJECT_DIR"

# Check current state - reliable regardless of compaction
pnpm build 2>/dev/null || {
  echo '{"decision": "block", "reason": "Build failing."}'
  exit 0
}

pnpm test --run 2>/dev/null || {
  echo '{"decision": "block", "reason": "Tests failing."}'
  exit 0
}

echo '{"decision": "approve"}'
```

### 2. Use TodoWrite for Task Tracking

Claude's built-in TodoWrite tool survives compaction better than hooks:

```
You: "Implement features A, B, C"
Claude: Creates todo list with A, B, C
[COMPACTION HAPPENS]
Claude: Todo list preserved in summary, continues working
```

Hooks complement this by ensuring quality:
- **TodoWrite**: Tracks what to do
- **Stop Hook**: Ensures it's done correctly

### 3. External State Files (Advanced)

For complex scenarios, persist state to disk:

```bash
#!/bin/bash
STATE_FILE="$CLAUDE_PROJECT_DIR/.claude/hook-state.json"

# Read state
if [ -f "$STATE_FILE" ]; then
  attempts=$(jq -r '.stop_attempts // 0' "$STATE_FILE")
else
  attempts=0
fi

# Update state
attempts=$((attempts + 1))
echo "{\"stop_attempts\": $attempts, \"last_check\": \"$(date -u +%Y-%m-%dT%H:%M:%SZ)\"}" > "$STATE_FILE"

# After N attempts, force approve
if [ "$attempts" -gt 3 ]; then
  echo '{"decision": "approve", "reason": "Max attempts reached"}'
  rm "$STATE_FILE"
  exit 0
fi

# Normal checks...
```

### 4. Checkpoint Files

Create marker files to track progress:

```bash
#!/bin/bash
cd "$CLAUDE_PROJECT_DIR"

# Check for checkpoint markers
if [ ! -f ".claude/.checkpoint-build" ]; then
  if pnpm build 2>/dev/null; then
    touch ".claude/.checkpoint-build"
  else
    echo '{"decision": "block", "reason": "Build not passing yet."}'
    exit 0
  fi
fi

if [ ! -f ".claude/.checkpoint-test" ]; then
  if pnpm test --run 2>/dev/null; then
    touch ".claude/.checkpoint-test"
  else
    echo '{"decision": "block", "reason": "Tests not passing yet."}'
    exit 0
  fi
fi

# All checkpoints passed
echo '{"decision": "approve"}'
```

## What Works Well

| Approach | Long Tasks | After Compaction |
|----------|-----------|------------------|
| Build checks | ✅ | ✅ |
| Test checks | ✅ | ✅ |
| Lint checks | ✅ | ✅ |
| File existence checks | ✅ | ✅ |
| Git status checks | ✅ | ✅ |
| External state files | ✅ | ✅ |
| Conversation-based logic | ⚠️ | ❌ |

## Example: Long Task Hook

A hook designed for reliability in long sessions:

```bash
#!/bin/bash
# .claude/hooks/long-task-stop.sh

input=$(cat)

# 1. Prevent infinite loops
if [ "$(echo "$input" | jq -r '.stop_hook_active')" = "true" ]; then
  echo '{"decision": "approve"}'
  exit 0
fi

cd "$CLAUDE_PROJECT_DIR"

# 2. Track attempts via external state
STATE_FILE=".claude/.hook-state"
attempts=0
if [ -f "$STATE_FILE" ]; then
  attempts=$(cat "$STATE_FILE")
fi
echo $((attempts + 1)) > "$STATE_FILE"

# 3. Force approve after 5 attempts
if [ "$attempts" -ge 5 ]; then
  rm -f "$STATE_FILE"
  echo '{"decision": "approve", "reason": "Approved after max attempts"}'
  exit 0
fi

# 4. Stateless quality checks
errors=""

if ! pnpm typecheck 2>/dev/null; then
  errors="TypeScript errors. "
fi

if ! pnpm build 2>/dev/null; then
  errors="${errors}Build failed. "
fi

# 5. Decision
if [ -n "$errors" ]; then
  echo "{\"decision\": \"block\", \"reason\": \"${errors}(Attempt $((attempts + 1))/5)\"}"
else
  rm -f "$STATE_FILE"
  echo '{"decision": "approve"}'
fi
```

## Summary

| For Long Tasks | Do This |
|----------------|---------|
| Task tracking | Use TodoWrite |
| Quality gates | Use stateless hooks (build/test) |
| Complex state | Use external state files |
| Prevent loops | Check `stop_hook_active` + max attempts |

Hooks are best as **quality gates**, not **task managers**. They verify the result is correct, regardless of how Claude got there.
