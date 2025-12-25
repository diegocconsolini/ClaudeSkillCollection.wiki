# Commands Reference

Complete list of Claude Code commands.

---

## CLI Commands

### Starting Claude Code

```bash
claude                    # Start Claude Code
claude --version          # Show version
claude --help             # Show help
```

### MCP Commands

```bash
# Add servers
claude mcp add --transport http <name> <url>
claude mcp add --transport http <name> <url> --header "Key: Value"
claude mcp add --transport stdio <name> -- <command> [args]
claude mcp add --transport stdio <name> --env KEY=val -- <command>
claude mcp add --scope <local|project|user> ...

# List and inspect
claude mcp list                    # List all servers
claude mcp get <name>              # Get server details

# Remove
claude mcp remove <name>           # Remove server

# Advanced
claude mcp add-json <name> '<json>'        # Add from JSON
claude mcp add-from-claude-desktop         # Import from Desktop
claude mcp reset-project-choices           # Reset approvals
claude mcp serve                           # Run as MCP server
```

---

## In-Session Commands

### Navigation

| Command | Description |
|---------|-------------|
| `/help` | Show help |
| `/clear` | Clear conversation |
| `/exit` or `exit` | Exit Claude Code |

### Information

| Command | Description |
|---------|-------------|
| `/cost` | Show token usage |
| `/memory` | Show loaded memories |
| `/mcp` | Manage MCP servers |

### Plugins

| Command | Description |
|---------|-------------|
| `/plugin install <name>` | Install plugin |
| `/plugin uninstall <name>` | Uninstall plugin |
| `/plugin list` | List installed plugins |

### Session

| Command | Description |
|---------|-------------|
| `/compact` | Compact conversation context |
| `/resume` | Resume previous session |

---

## MCP Command Details

### Add HTTP Server

```bash
claude mcp add --transport http <name> <url> [options]

Options:
  --header "Key: Value"     Add header (can use multiple times)
  --scope local|project|user    Set scope (default: local)
```

**Examples:**
```bash
# Basic
claude mcp add --transport http github https://api.githubcopilot.com/mcp/

# With auth
claude mcp add --transport http api https://api.example.com/mcp \
  --header "Authorization: Bearer ${TOKEN}"

# Project scope
claude mcp add --scope project --transport http shared https://...
```

### Add Stdio Server

```bash
claude mcp add --transport stdio <name> [options] -- <command> [args]

Options:
  --env KEY=value           Set environment variable
  --scope local|project|user    Set scope (default: local)
```

**Examples:**
```bash
# Basic
claude mcp add --transport stdio db -- npx -y pg-mcp-server

# With environment
claude mcp add --transport stdio postgres \
  --env DATABASE_URL="${DB_URL}" \
  -- npx -y @modelcontextprotocol/server-postgres

# Windows (requires cmd /c)
claude mcp add --transport stdio tool -- cmd /c npx -y @package
```

### Add from JSON

```bash
claude mcp add-json <name> '<json>' [--scope scope]
```

**Example:**
```bash
claude mcp add-json api '{"type":"http","url":"https://api.example.com/mcp","headers":{"Authorization":"Bearer token"}}'
```

---

## Environment Variables

### MCP Control

| Variable | Default | Description |
|----------|---------|-------------|
| `MCP_TIMEOUT` | 5000 | Server startup timeout (ms) |
| `MCP_TOOL_TIMEOUT` | 30000 | Tool execution timeout (ms) |
| `MAX_MCP_OUTPUT_TOKENS` | 25000 | Max output per tool call |

### Debug

| Variable | Description |
|----------|-------------|
| `CLAUDE_DEBUG` | Enable debug logging |

### Usage

```bash
# Set before running
MCP_TIMEOUT=15000 claude

# Or export
export MCP_TIMEOUT=15000
claude
```

---

## Common Patterns

### Quick MCP Setup

```bash
# GitHub integration
claude mcp add --transport http github https://api.githubcopilot.com/mcp/

# Database
claude mcp add --transport stdio db -- npx -y pg-mcp-server
```

### Check Status

```bash
# List all
claude mcp list

# Get details
claude mcp get github

# In-session
/mcp
```

### Cleanup

```bash
# Remove server
claude mcp remove old-server

# Reset approvals
claude mcp reset-project-choices
```

---

## See Also

- [Environment Variables](Reference-Environment-Variables) - All variables
- [MCP Configuration](MCP-Configuration) - Full MCP guide
- [File Locations](Reference-File-Locations) - All paths
