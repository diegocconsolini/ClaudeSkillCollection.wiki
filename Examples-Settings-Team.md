# Settings - Team Configuration

Shared settings for collaborative development.

---

## Project settings.json

Location: `.claude/settings.json` (committed to repo)

```json
{
  "permissions": {
    "allow": [
      "Bash(npm:*)",
      "Bash(pnpm:*)",
      "Bash(yarn:*)",
      "Bash(git status:*)",
      "Bash(git diff:*)",
      "Bash(git log:*)",
      "Bash(git branch:*)",
      "Bash(docker-compose up:*)",
      "Bash(docker-compose down:*)",
      "Bash(docker-compose logs:*)",
      "Read",
      "Glob",
      "Grep"
    ],
    "deny": [
      "Bash(rm -rf:*)",
      "Bash(git push --force:*)",
      "Bash(git reset --hard:*)",
      "Bash(docker system prune:*)"
    ]
  },
  "env": {
    "NODE_ENV": "development",
    "LOG_LEVEL": "debug"
  }
}
```

---

## What This Configuration Does

### Allows (No Prompt)

| Permission | Purpose |
|------------|---------|
| `npm:*`, `pnpm:*`, `yarn:*` | Package manager commands |
| `git status/diff/log/branch` | Safe git read operations |
| `docker-compose up/down/logs` | Container management |
| `Read`, `Glob`, `Grep` | File exploration |

### Denies (Always Blocked)

| Permission | Why Blocked |
|------------|-------------|
| `rm -rf` | Prevent accidental deletion |
| `git push --force` | Protect remote history |
| `git reset --hard` | Protect local changes |
| `docker system prune` | Prevent data loss |

---

## User Overrides

Team members can add personal permissions in `~/.claude/settings.json`:

```json
{
  "permissions": {
    "allow": [
      "Bash(code:*)",
      "Bash(cursor:*)"
    ]
  }
}
```

Project denials cannot be overridden by users.

---

## MCP Configuration

### Shared MCP (.mcp.json)

```json
{
  "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer ${GITHUB_TOKEN}"
      }
    }
  }
}
```

### Local Overrides (.mcp.json.local)

```json
{
  "mcpServers": {
    "local-db": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres"],
      "env": {
        "DATABASE_URL": "${LOCAL_DATABASE_URL}"
      }
    }
  }
}
```

Add to `.gitignore`:
```
.mcp.json.local
```

---

## Environment Setup

### Required Variables

Document in README:

```markdown
## Environment Variables

Required for Claude Code:

| Variable | Purpose | Example |
|----------|---------|---------|
| `GITHUB_TOKEN` | GitHub MCP | `ghp_xxx` |
| `DATABASE_URL` | Database access | `postgres://...` |

Create `.env.local` with your values.
```

### .env.local Template

```bash
# Copy to .env.local and fill in values
GITHUB_TOKEN=
DATABASE_URL=
```

---

## Onboarding New Team Members

### Setup Script

```bash
#!/bin/bash
# scripts/setup-claude.sh

echo "Setting up Claude Code..."

# Check for required env vars
if [ -z "$GITHUB_TOKEN" ]; then
  echo "Warning: GITHUB_TOKEN not set"
  echo "Get one at: https://github.com/settings/tokens"
fi

# Create local MCP config if needed
if [ ! -f ".mcp.json.local" ]; then
  echo "Creating .mcp.json.local template..."
  cat > .mcp.json.local << 'EOF'
{
  "mcpServers": {}
}
EOF
fi

echo "Done! Run 'claude' to start."
```

---

## Git Hooks Integration

### Pre-commit Hook

```bash
#!/bin/bash
# .git/hooks/pre-commit

# Prevent committing sensitive files
if git diff --cached --name-only | grep -E "\.(env|env\.local|mcp\.json\.local)$"; then
  echo "Error: Attempting to commit sensitive files"
  exit 1
fi
```

---

## See Also

- [Minimal Settings](Examples-Settings-Minimal) - Personal setup
- [Security Settings](Examples-Settings-Security) - Restrictive setup
- [Permissions Guide](Configuration-Permissions) - Full documentation
