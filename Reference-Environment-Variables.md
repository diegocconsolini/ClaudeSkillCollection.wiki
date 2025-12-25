# Environment Variables Reference

All environment variables for Claude Code.

---

## MCP Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `MCP_TIMEOUT` | 5000 | Server startup timeout (ms) |
| `MCP_TOOL_TIMEOUT` | 30000 | Tool execution timeout (ms) |
| `MAX_MCP_OUTPUT_TOKENS` | 25000 | Max tokens per tool output |

### Usage

```bash
# macOS/Linux/WSL2
MCP_TIMEOUT=15000 claude
export MCP_TIMEOUT=15000 && claude

# Windows PowerShell
$env:MCP_TIMEOUT = "15000"
claude

# Windows CMD
set MCP_TIMEOUT=15000
claude
```

---

## Debug Variables

| Variable | Description |
|----------|-------------|
| `CLAUDE_DEBUG` | Enable debug logging |

```bash
CLAUDE_DEBUG=1 claude
```

---

## Common Configurations

### High-Performance Data Work

```bash
MAX_MCP_OUTPUT_TOKENS=100000 MCP_TOOL_TIMEOUT=120000 claude
```

### Slow Network/Servers

```bash
MCP_TIMEOUT=30000 MCP_TOOL_TIMEOUT=180000 claude
```

### Quick Local Development

```bash
MCP_TIMEOUT=3000 claude
```

---

## Persistent Configuration

### macOS/Linux/WSL2

Add to `~/.bashrc` or `~/.zshrc`:

```bash
# Claude Code defaults
export MCP_TIMEOUT=15000
export MAX_MCP_OUTPUT_TOKENS=50000
```

Apply:
```bash
source ~/.bashrc
```

### Windows

**PowerShell (permanent):**
```powershell
[Environment]::SetEnvironmentVariable("MCP_TIMEOUT", "15000", "User")
[Environment]::SetEnvironmentVariable("MAX_MCP_OUTPUT_TOKENS", "50000", "User")
```

**CMD (permanent, run as admin):**
```cmd
setx MCP_TIMEOUT "15000"
setx MAX_MCP_OUTPUT_TOKENS "50000"
```

---

## Settings File Alternative

In `.claude/settings.json`:

```json
{
  "env": {
    "MCP_TIMEOUT": "15000",
    "MCP_TOOL_TIMEOUT": "120000",
    "MAX_MCP_OUTPUT_TOKENS": "50000"
  }
}
```

This is persistent and project-specific.

---

## Variable Expansion in Config

Claude Code expands environment variables in configuration files:

### .mcp.json

```json
{
  "mcpServers": {
    "api": {
      "type": "http",
      "url": "${API_BASE_URL}/mcp",
      "headers": {
        "Authorization": "Bearer ${API_TOKEN}"
      }
    }
  }
}
```

### Supported Syntax

| Syntax | Description |
|--------|-------------|
| `${VAR}` | Environment variable |
| `${VAR:-default}` | With fallback value |
| `${HOME}` | Home directory |
| `${PWD}` | Current directory |
| `${CLAUDE_PLUGIN_ROOT}` | Plugin root directory |

---

## Platform Differences

### Path Variables

| Platform | Home Directory |
|----------|----------------|
| macOS/Linux/WSL2 | `$HOME` or `~` |
| Windows | `%USERPROFILE%` or `$env:USERPROFILE` |

### Setting Variables

| Platform | Temporary | Permanent |
|----------|-----------|-----------|
| macOS/Linux | `export VAR=x` | Add to `.bashrc` |
| WSL2 | `export VAR=x` | Add to `.bashrc` |
| Windows PS | `$env:VAR = "x"` | `SetEnvironmentVariable()` |
| Windows CMD | `set VAR=x` | `setx VAR "x"` |

---

## Troubleshooting

### Variable Not Working

```bash
# Check if set
echo $MCP_TIMEOUT          # macOS/Linux/WSL2
echo $env:MCP_TIMEOUT      # Windows PowerShell
echo %MCP_TIMEOUT%         # Windows CMD
```

### Settings File Not Loading

Check file syntax:
```bash
cat .claude/settings.json | jq .
```

---

## See Also

- [Commands Reference](Reference-Commands) - All commands
- [Settings](Configuration-Settings) - settings.json guide
- [MCP Configuration](MCP-Configuration) - MCP setup
