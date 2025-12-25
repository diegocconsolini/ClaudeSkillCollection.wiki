# Settings Configuration

Configure Claude Code behavior via settings.json files.

---

## File Locations

| Scope | File | Priority |
|-------|------|----------|
| **Global** | `~/.claude/settings.json` | Lowest |
| **Project** | `.claude/settings.json` | Higher |
| **Personal** | `.claude/settings.local.json` | Highest (gitignored) |

**Platform paths:**
| Platform | Global Settings |
|----------|-----------------|
| macOS/Linux/WSL2 | `~/.claude/settings.json` |
| Windows Native | `%USERPROFILE%\.claude\settings.json` |

---

## Complete Settings Reference

```json
{
  "permissions": {
    "allow": [
      "Bash(npm run *)",
      "Bash(git *)",
      "Read(**)",
      "Write(src/**)",
      "Edit(src/**)"
    ],
    "deny": [
      "Bash(rm -rf *)",
      "Write(.env*)",
      "Read(~/.ssh/*)"
    ]
  },
  "env": {
    "MCP_TIMEOUT": "15000",
    "MAX_MCP_OUTPUT_TOKENS": "50000"
  },
  "enableAllProjectMcpServers": false,
  "enabledMcpjsonServers": ["github", "sentry"],
  "disabledMcpjsonServers": ["experimental"]
}
```

---

## Permissions

### Allow Patterns

```json
{
  "permissions": {
    "allow": [
      "Bash(npm run *)",        // NPM scripts
      "Bash(git *)",            // Git commands
      "Bash(docker-compose *)", // Docker
      "Read(**)",               // All files
      "Write(src/**)",          // Source directory
      "Edit(src/**)",           // Edit source
      "Bash(pytest *)"          // Python tests
    ]
  }
}
```

### Deny Patterns

```json
{
  "permissions": {
    "deny": [
      "Bash(rm -rf *)",         // Destructive commands
      "Write(.env*)",           // Secret files
      "Read(~/.ssh/*)",         // SSH keys
      "Bash(sudo *)",           // Sudo commands
      "Write(node_modules/**)"  // Dependencies
    ]
  }
}
```

---

## Environment Variables

Set default environment variables:

```json
{
  "env": {
    "MCP_TIMEOUT": "15000",
    "MCP_TOOL_TIMEOUT": "120000",
    "MAX_MCP_OUTPUT_TOKENS": "50000",
    "NODE_ENV": "development"
  }
}
```

---

## MCP Server Control

### Auto-Approve Project Servers

```json
{
  "enableAllProjectMcpServers": true
}
```

### Selective Enable/Disable

```json
{
  "enabledMcpjsonServers": ["github", "sentry", "database"],
  "disabledMcpjsonServers": ["experimental", "legacy"]
}
```

---

## Project vs Personal Settings

### Project Settings (`.claude/settings.json`)
- Shared with team (committed to git)
- Common permissions and environment
- Team-approved MCP servers

### Personal Settings (`.claude/settings.local.json`)
- Your overrides (gitignored)
- Personal preferences
- Local environment specifics

**Example personal override:**
```json
{
  "env": {
    "DATABASE_URL": "postgresql://localhost/mydb",
    "API_KEY": "my-dev-key"
  },
  "permissions": {
    "allow": [
      "Bash(my-custom-script *)"
    ]
  }
}
```

---

## Common Configurations

### Minimal

```json
{
  "permissions": {
    "allow": ["Bash(npm run *)"]
  }
}
```

### Team Project

```json
{
  "permissions": {
    "allow": [
      "Bash(npm run *)",
      "Bash(git *)",
      "Read(**)",
      "Write(src/**)",
      "Edit(src/**)"
    ],
    "deny": [
      "Bash(rm -rf *)",
      "Write(.env*)"
    ]
  },
  "enabledMcpjsonServers": ["github"]
}
```

### Security-Focused

```json
{
  "permissions": {
    "allow": [
      "Bash(npm run test)",
      "Bash(npm run lint)",
      "Read(src/**)",
      "Edit(src/**)"
    ],
    "deny": [
      "Bash(rm *)",
      "Bash(curl *)",
      "Bash(wget *)",
      "Write(.env*)",
      "Write(*.key)",
      "Read(~/.ssh/*)",
      "Read(~/.aws/*)"
    ]
  },
  "enableAllProjectMcpServers": false
}
```

---

## See Also

- [Permissions](Configuration-Permissions) - Detailed permission patterns
- [Memory Architecture](Configuration-Memory-Architecture) - File priority
- [Settings Examples](Examples-Settings-Minimal) - Ready-to-use configs
