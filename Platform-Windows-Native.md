# Windows Native Platform Guide

Claude Code configuration for Windows (PowerShell/CMD).

---

## Installation

```powershell
# PowerShell (as Administrator)
npm install -g @anthropic-ai/claude-code

# Verify
claude --version
```

### Prerequisites

Install Node.js from https://nodejs.org/ or via:

```powershell
# Using winget
winget install OpenJS.NodeJS.LTS

# Using Chocolatey
choco install nodejs-lts
```

---

## File Locations

### Configuration Files

| File | Windows Path |
|------|--------------|
| Global Memory | `%USERPROFILE%\.claude\CLAUDE.md` |
| Global Settings | `%USERPROFILE%\.claude\settings.json` |
| User MCP Config | `%USERPROFILE%\.claude.json` |
| Enterprise Memory | `C:\Program Files\ClaudeCode\CLAUDE.md` |
| Enterprise MCP | `C:\Program Files\ClaudeCode\managed-mcp.json` |

### PowerShell Paths

```powershell
# Using environment variable
$env:USERPROFILE\.claude\CLAUDE.md

# Expanded
C:\Users\YourName\.claude\CLAUDE.md
```

---

## Environment Variables

### PowerShell

```powershell
# Temporary (current session)
$env:MCP_TIMEOUT = "15000"
$env:MCP_TOOL_TIMEOUT = "120000"
$env:MAX_MCP_OUTPUT_TOKENS = "50000"
claude

# Permanent (user profile)
[Environment]::SetEnvironmentVariable("MCP_TIMEOUT", "15000", "User")
```

### CMD

```cmd
REM Temporary (current session)
set MCP_TIMEOUT=15000
set MCP_TOOL_TIMEOUT=120000
set MAX_MCP_OUTPUT_TOKENS=50000
claude

REM Permanent (run as admin)
setx MCP_TIMEOUT "15000"
```

---

## MCP Server Setup

### HTTP Servers

```powershell
claude mcp add --transport http github https://api.githubcopilot.com/mcp/
```

### Stdio Servers (IMPORTANT)

**Windows Native requires `cmd /c` wrapper for npx:**

```powershell
# CORRECT - use cmd /c
claude mcp add --transport stdio db -- cmd /c npx -y pg-mcp-server

# WRONG - will fail
claude mcp add --transport stdio db -- npx -y pg-mcp-server
```

### With Environment Variables

```powershell
$env:DATABASE_URL = "postgresql://localhost/mydb"
claude mcp add --transport stdio postgres `
  --env DATABASE_URL="$env:DATABASE_URL" `
  -- cmd /c npx -y @modelcontextprotocol/server-postgres
```

---

## Windows vs WSL2

| Feature | Windows Native | WSL2 |
|---------|----------------|------|
| Paths | `%USERPROFILE%`, `C:\` | `~/`, `/home/` |
| Stdio MCP | **Requires `cmd /c`** | Direct command |
| Env syntax | `$env:VAR` (PS), `set VAR` (CMD) | `export VAR` |
| Shell | PowerShell, CMD | bash, zsh |
| Line endings | CRLF | LF |

---

## Common Commands

### PowerShell

```powershell
# Start Claude
claude

# With environment variable
$env:MCP_TIMEOUT = "15000"; claude

# Check MCP servers
claude mcp list

# Get server details
claude mcp get github
```

### CMD

```cmd
REM Start Claude
claude

REM With environment variable
set MCP_TIMEOUT=15000 && claude

REM Check MCP servers
claude mcp list
```

---

## IDE Integration

### VS Code

Claude Code works in VS Code integrated terminal.

```powershell
# Open folder and use terminal
code .
# Then in VS Code terminal:
claude
```

### Windows Terminal

Recommended for best experience:
1. Install from Microsoft Store
2. Configure PowerShell as default profile
3. Enable Unicode support

---

## Troubleshooting

### "'claude' is not recognized"

```powershell
# Check if in PATH
where.exe claude

# Add npm global bin to PATH
$npmBin = npm config get prefix
$env:PATH = "$npmBin;$env:PATH"
```

### Stdio Server Fails

**Most common issue:** Missing `cmd /c` wrapper.

```powershell
# WRONG
claude mcp add --transport stdio server -- npx -y @package

# CORRECT
claude mcp add --transport stdio server -- cmd /c npx -y @package
```

### "Connection closed" Errors

Usually caused by missing `cmd /c`:

```powershell
# Fix: Re-add with cmd /c
claude mcp remove server-name
claude mcp add --transport stdio server-name -- cmd /c npx -y package
```

### Long Path Issues

Enable long paths in Windows:

```powershell
# Run as Administrator
New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem" `
  -Name "LongPathsEnabled" -Value 1 -PropertyType DWORD -Force
```

---

## Project Setup

### PowerShell

```powershell
# Create project directory
mkdir my-project
cd my-project

# Create CLAUDE.md
@"
# My Project

## Commands
npm run dev
npm run test
"@ | Out-File -FilePath CLAUDE.md -Encoding UTF8

# Create .claude directory
mkdir .claude

# Create settings
@"
{
  "permissions": {
    "allow": ["Bash(npm run *)"]
  }
}
"@ | Out-File -FilePath .claude\settings.json -Encoding UTF8

# Add to .gitignore
Add-Content -Path .gitignore -Value "CLAUDE.local.md"
Add-Content -Path .gitignore -Value ".claude/settings.local.json"
```

### CMD

```cmd
REM Create project
mkdir my-project
cd my-project

REM Create CLAUDE.md (use notepad or editor)
notepad CLAUDE.md

REM Create settings directory
mkdir .claude
```

---

## Best Practices

### Use PowerShell 7+

PowerShell 7 (pwsh) is recommended over Windows PowerShell 5.1:

```powershell
# Install PowerShell 7
winget install Microsoft.PowerShell
```

### Git Configuration

```powershell
# Handle line endings
git config --global core.autocrlf true
```

### Consider WSL2

For better compatibility with Unix tools, consider using [WSL2](Platform-WSL2).

---

## See Also

- [WSL2 Guide](Platform-WSL2) - Linux on Windows
- [File Locations](Reference-File-Locations) - All paths
- [MCP Troubleshooting](MCP-Troubleshooting) - Common issues
