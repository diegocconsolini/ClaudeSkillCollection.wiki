# WSL2 Platform Guide

Claude Code configuration for Windows Subsystem for Linux 2.

---

## Overview

WSL2 runs a full Linux kernel, so Claude Code works like native Linux with some Windows integration considerations.

**Key Point:** WSL2 uses Linux paths, not Windows paths.

---

## Installation

```bash
# Inside WSL2 terminal

# Install Node.js (Ubuntu/Debian)
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install -y nodejs

# Install Claude Code
npm install -g @anthropic-ai/claude-code

# Verify
claude --version
```

---

## File Locations

### Configuration Files

| File | WSL2 Path |
|------|-----------|
| Global Memory | `~/.claude/CLAUDE.md` |
| Global Settings | `~/.claude/settings.json` |
| User MCP Config | `~/.claude.json` |
| Enterprise Memory | `/etc/claude-code/CLAUDE.md` |
| Enterprise MCP | `/etc/claude-code/managed-mcp.json` |

### Windows Files from WSL2

Access Windows files via `/mnt/c/`:

| Windows Path | WSL2 Path |
|--------------|-----------|
| `C:\Users\name` | `/mnt/c/Users/name` |
| `C:\Projects` | `/mnt/c/Projects` |

---

## Environment Variables

```bash
# In ~/.bashrc or ~/.zshrc
export MCP_TIMEOUT=15000
export MCP_TOOL_TIMEOUT=120000
export MAX_MCP_OUTPUT_TOKENS=50000
```

Apply changes:
```bash
source ~/.bashrc
```

---

## MCP Server Setup

### HTTP Servers

```bash
claude mcp add --transport http github https://api.githubcopilot.com/mcp/
```

### Stdio Servers

```bash
# Works like Linux (no cmd /c wrapper needed)
claude mcp add --transport stdio db -- npx -y pg-mcp-server

# With environment
claude mcp add --transport stdio postgres \
  --env DATABASE_URL="${DATABASE_URL}" \
  -- npx -y @modelcontextprotocol/server-postgres
```

**Note:** Unlike Windows Native, WSL2 does NOT need `cmd /c` wrapper.

---

## WSL2 vs Windows Native

| Feature | WSL2 | Windows Native |
|---------|------|----------------|
| Paths | Linux (`~/`, `/home/`) | Windows (`%USERPROFILE%`) |
| Stdio MCP | Direct command | Requires `cmd /c` |
| Env syntax | `export VAR=x` | `set VAR=x` |
| Shell | bash/zsh | PowerShell/CMD |
| Performance | Near-native | Native |

---

## Accessing Windows Files

### From WSL2

```bash
# Windows C: drive
cd /mnt/c/Users/YourName/Projects

# Run Claude in Windows project
claude
```

### Path Conversion

```bash
# Windows → WSL2
# C:\Users\name\project → /mnt/c/Users/name/project

# WSL2 → Windows (in Windows Explorer)
# \\wsl$\Ubuntu\home\name\project
```

---

## IDE Integration

### VS Code

1. Install "Remote - WSL" extension
2. Open WSL2 folder: `code .` from WSL2 terminal
3. Use VS Code terminal for Claude Code

### JetBrains IDEs

1. Configure WSL as remote interpreter
2. Use terminal within IDE

---

## Network Considerations

### Localhost Access

WSL2 and Windows share localhost, so:
- Windows server on `localhost:3000` is accessible from WSL2
- WSL2 server on `localhost:8080` is accessible from Windows

### HTTP MCP Servers

Work normally - WSL2 has full network access.

---

## Troubleshooting

### "command not found: claude"

```bash
# Ensure npm bin is in PATH
echo 'export PATH="$(npm config get prefix)/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### Slow File Access

Files on Windows drive (`/mnt/c/`) are slower than native WSL2 filesystem.

**Recommendation:** Keep projects in WSL2 filesystem (`~/projects/`).

### Permission Issues

```bash
# Fix npm permissions
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

### Windows Line Endings

Configure git to handle line endings:

```bash
git config --global core.autocrlf input
```

---

## Best Practices

### Project Location

Store projects in WSL2 filesystem for best performance:

```bash
# Good - fast
~/projects/my-app/

# Slower - Windows filesystem
/mnt/c/Users/name/projects/my-app/
```

### Git Configuration

```bash
# Set username/email
git config --global user.name "Your Name"
git config --global user.email "your@email.com"

# Handle line endings
git config --global core.autocrlf input
```

### Memory Management

WSL2 can consume significant RAM. Configure in `~/.wslconfig` (Windows side):

```ini
[wsl2]
memory=4GB
processors=2
```

---

## Project Setup

```bash
# Create in WSL2 filesystem (fast)
mkdir -p ~/projects/my-project
cd ~/projects/my-project

# Initialize
cat > CLAUDE.md << 'EOF'
# My Project

## Commands
npm run dev
npm run test
EOF

# Settings
mkdir -p .claude
cat > .claude/settings.json << 'EOF'
{
  "permissions": {
    "allow": ["Bash(npm run *)"]
  }
}
EOF
```

---

## See Also

- [Windows Native Guide](Platform-Windows-Native) - PowerShell/CMD
- [Linux Guide](Platform-Linux) - Same commands
- [File Locations](Reference-File-Locations) - All paths
