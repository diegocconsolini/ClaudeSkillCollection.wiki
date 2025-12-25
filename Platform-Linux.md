# Linux Platform Guide

Claude Code configuration and paths for Linux distributions.

---

## Installation

```bash
# Via npm (recommended)
npm install -g @anthropic-ai/claude-code

# Verify installation
claude --version
```

### Prerequisites

```bash
# Debian/Ubuntu
sudo apt update
sudo apt install nodejs npm

# Fedora
sudo dnf install nodejs npm

# Arch
sudo pacman -S nodejs npm
```

---

## File Locations

### Configuration Files

| File | Path |
|------|------|
| Global Memory | `~/.claude/CLAUDE.md` |
| Global Settings | `~/.claude/settings.json` |
| User MCP Config | `~/.claude.json` |
| Enterprise Memory | `/etc/claude-code/CLAUDE.md` |
| Enterprise MCP | `/etc/claude-code/managed-mcp.json` |

### Cache & Data

| Directory | Path |
|-----------|------|
| Claude Home | `~/.claude/` |
| Plugins | `~/.claude/plugins/` |
| Skills | `~/.claude/skills/` |
| History | `~/.claude/history.jsonl` |

---

## Environment Variables

```bash
# In terminal or shell profile (~/.bashrc, ~/.zshrc)
export MCP_TIMEOUT=15000
export MCP_TOOL_TIMEOUT=120000
export MAX_MCP_OUTPUT_TOKENS=50000

# Run Claude
claude
```

### Persistent Configuration

Add to `~/.bashrc` or `~/.zshrc`:

```bash
# Claude Code configuration
export MCP_TIMEOUT=15000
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
# NPM package
claude mcp add --transport stdio db -- npx -y pg-mcp-server

# With environment
claude mcp add --transport stdio postgres \
  --env DATABASE_URL="${DATABASE_URL}" \
  -- npx -y @modelcontextprotocol/server-postgres

# Python script
claude mcp add --transport stdio custom -- python3 /path/to/server.py
```

---

## Common Commands

```bash
# Start Claude Code
claude

# With environment variables
MCP_TIMEOUT=15000 claude

# Check status
claude mcp list

# View help
claude --help
```

---

## Distribution-Specific Notes

### Debian/Ubuntu

```bash
# Install Node.js LTS
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install -y nodejs

# Install Claude Code
npm install -g @anthropic-ai/claude-code
```

### Fedora/RHEL

```bash
# Install Node.js
sudo dnf module install nodejs:18

# Install Claude Code
npm install -g @anthropic-ai/claude-code
```

### Arch Linux

```bash
# Install Node.js
sudo pacman -S nodejs npm

# Install Claude Code
npm install -g @anthropic-ai/claude-code
```

---

## Enterprise Setup

For organization-wide configuration:

```bash
# Create enterprise directory (requires sudo)
sudo mkdir -p /etc/claude-code

# Add enterprise CLAUDE.md
sudo cat > /etc/claude-code/CLAUDE.md << 'EOF'
# Enterprise Policy

## Standards
- Follow company coding guidelines
- Use approved libraries only
EOF

# Add managed MCP servers
sudo cat > /etc/claude-code/managed-mcp.json << 'EOF'
{
  "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://api.company.github.com/mcp/"
    }
  }
}
EOF

# Set permissions
sudo chmod 644 /etc/claude-code/*
```

---

## Troubleshooting

### npm Permission Errors

```bash
# Option 1: Change npm directory
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc

# Option 2: Use nvm (recommended)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install --lts
```

### "command not found: claude"

```bash
# Check if in PATH
which claude

# Add npm global bin to PATH
echo 'export PATH="$(npm config get prefix)/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### Stdio Server Issues

```bash
# Check Node.js is accessible
which node
which npx

# Test manually
npx -y package-name
```

---

## Project Setup

```bash
# Create project
mkdir my-project && cd my-project

# Initialize CLAUDE.md
cat > CLAUDE.md << 'EOF'
# My Project

## Commands
npm run dev
npm run test
EOF

# Create settings
mkdir -p .claude
cat > .claude/settings.json << 'EOF'
{
  "permissions": {
    "allow": ["Bash(npm run *)"]
  }
}
EOF

# Add to gitignore
echo "CLAUDE.local.md" >> .gitignore
echo ".claude/settings.local.json" >> .gitignore
```

---

## See Also

- [WSL2 Guide](Platform-WSL2) - Windows Subsystem for Linux
- [macOS Guide](Platform-macOS) - Similar Unix setup
- [File Locations](Reference-File-Locations) - All paths
