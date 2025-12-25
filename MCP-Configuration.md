# MCP Configuration

Complete guide to configuring MCP (Model Context Protocol) servers in Claude Code.

---

## Quick Start

```bash
# HTTP (cloud services)
claude mcp add --transport http github https://api.githubcopilot.com/mcp/

# Stdio (local tools)
claude mcp add --transport stdio db -- npx -y pg-mcp-server

# With authentication
claude mcp add --transport http api https://api.example.com/mcp \
  --header "Authorization: Bearer ${TOKEN}"
```

---

## .mcp.json File Format

Project-scoped MCP servers are defined in `.mcp.json` at your project root:

```json
{
  "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer ${GITHUB_TOKEN}"
      }
    },
    "database": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "pg-mcp-server@2.1.0"],
      "env": {
        "DATABASE_URL": "${DB_URL}",
        "POOL_SIZE": "${DB_POOL:-10}"
      }
    }
  }
}
```

---

## Configuration Fields

### HTTP/SSE Servers

```json
{
  "server-name": {
    "type": "http",
    "url": "https://api.example.com/mcp",
    "headers": {
      "Authorization": "Bearer ${TOKEN}",
      "X-Custom-Header": "value"
    }
  }
}
```

### Stdio Servers

```json
{
  "server-name": {
    "type": "stdio",
    "command": "npx",
    "args": ["-y", "package-name"],
    "env": {
      "VAR_NAME": "value",
      "API_KEY": "${SECRET_KEY}"
    }
  }
}
```

---

## Variable Expansion

Claude Code supports environment variable expansion:

| Syntax | Meaning |
|--------|---------|
| `${VAR}` | Environment variable |
| `${VAR:-default}` | Variable with fallback |
| `${HOME}` | Home directory |
| `${PWD}` | Current working directory |
| `${CLAUDE_PLUGIN_ROOT}` | Plugin directory |

**Example:**
```json
{
  "mcpServers": {
    "api": {
      "type": "http",
      "url": "${API_BASE:-https://api.example.com}/mcp",
      "headers": {
        "Authorization": "Bearer ${API_TOKEN}"
      },
      "env": {
        "TIMEOUT": "${TIMEOUT:-30000}"
      }
    }
  }
}
```

---

## Platform-Specific Paths

| Scope | macOS | Linux/WSL2 | Windows Native |
|-------|-------|------------|----------------|
| **Local/User** | `~/.claude.json` | `~/.claude.json` | `%USERPROFILE%\.claude.json` |
| **Project** | `./.mcp.json` | `./.mcp.json` | `.\.mcp.json` |
| **Enterprise** | `/Library/Application Support/ClaudeCode/managed-mcp.json` | `/etc/claude-code/managed-mcp.json` | `C:\Program Files\ClaudeCode\managed-mcp.json` |

---

## Commands Reference

```bash
# Add servers
claude mcp add --transport http <name> <url> [--header "Key: Value"]
claude mcp add --transport stdio <name> [--env KEY=val] -- <command> [args]
claude mcp add --scope <local|project|user> ...

# List and inspect
claude mcp list                    # All servers
claude mcp get <name>              # Server details

# Remove
claude mcp remove <name>           # Remove server

# Advanced
claude mcp add-json <name> '<json>' [--scope scope]  # Add from JSON
claude mcp add-from-claude-desktop                    # Import from Desktop
claude mcp reset-project-choices                      # Reset approvals
claude mcp serve                                       # Run as MCP server

# In-session
/mcp                               # Manage, authenticate, view status
```

---

## Scope Selection

```bash
# Personal dev tools → Local (default)
claude mcp add --transport http my-tool https://...

# Team tools → Project (creates .mcp.json)
claude mcp add --scope project --transport http shared https://...

# Global utilities → User
claude mcp add --scope user --transport http utility https://...
```

**Scope precedence:** Local → Project → User → Enterprise

---

## Environment Variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `MCP_TIMEOUT` | 5000 | Server startup timeout (ms) |
| `MCP_TOOL_TIMEOUT` | 30000 | Tool execution timeout (ms) |
| `MAX_MCP_OUTPUT_TOKENS` | 25000 | Max output per tool call |

```bash
# Slow-starting servers
MCP_TIMEOUT=15000 claude

# Long-running queries
MCP_TOOL_TIMEOUT=120000 claude

# Large data operations
MAX_MCP_OUTPUT_TOKENS=100000 claude
```

---

## Persistent Settings

In `.claude/settings.json`:

```json
{
  "env": {
    "MCP_TIMEOUT": "15000",
    "MAX_MCP_OUTPUT_TOKENS": "50000"
  },
  "enableAllProjectMcpServers": true,
  "enabledMcpjsonServers": ["github", "sentry"],
  "disabledMcpjsonServers": ["experimental"]
}
```

---

## Security Best Practices

```bash
# NEVER hardcode secrets
# BAD:
claude mcp add ... --header "Authorization: Bearer sk-secret-123"

# GOOD:
export TOKEN="sk-secret-123"
claude mcp add ... --header "Authorization: Bearer ${TOKEN}"
```

**In .mcp.json:**
- Always use `${ENV_VAR}` for secrets
- Add `.env` to `.gitignore`
- Pin package versions: `pkg@1.2.3`

---

## Examples

See [MCP Examples](Examples-MCP-GitHub) for ready-to-use configurations:
- [GitHub Integration](Examples-MCP-GitHub)
- [Database Setup](Examples-MCP-Database)
- [Multi-Server](Examples-MCP-Multi-Server)

---

## See Also

- [MCP Transports](MCP-Transports) - HTTP, Stdio, SSE details
- [MCP Scopes](MCP-Scopes) - Local, Project, User, Enterprise
- [MCP Authentication](MCP-Authentication) - OAuth, Bearer, API keys
- [MCP Troubleshooting](MCP-Troubleshooting) - Common issues
