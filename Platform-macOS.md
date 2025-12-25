# macOS Platform Guide

Claude Code configuration and paths for macOS.

---

## Installation

```bash
# Via npm
npm install -g @anthropic-ai/claude-code

# Or via Homebrew (if available)
brew install claude-code
```

---

## File Locations

### Configuration Files

| File | Path |
|------|------|
| Global Memory | `~/.claude/CLAUDE.md` |
| Global Settings | `~/.claude/settings.json` |
| User MCP Config | `~/.claude.json` |
| Enterprise Memory | `/Library/Application Support/ClaudeCode/CLAUDE.md` |
| Enterprise MCP | `/Library/Application Support/ClaudeCode/managed-mcp.json` |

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
# In Terminal or shell profile (~/.zshrc, ~/.bash_profile)
export MCP_TIMEOUT=15000
export MCP_TOOL_TIMEOUT=120000
export MAX_MCP_OUTPUT_TOKENS=50000

# Then run Claude
claude
```

### Persistent Configuration

Add to `~/.zshrc` (or `~/.bash_profile`):

```bash
# Claude Code configuration
export MCP_TIMEOUT=15000
export MAX_MCP_OUTPUT_TOKENS=50000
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

# With custom settings
MCP_TIMEOUT=15000 claude

# Check version
claude --version

# View MCP servers
claude mcp list
```

---

## Homebrew Integration

If you use Homebrew for package management:

```bash
# Node.js (required for npx MCP servers)
brew install node

# Python (for Python MCP servers)
brew install python

# Useful tools
brew install gh     # GitHub CLI
brew install jq     # JSON processing
```

---

## Terminal Integration

### iTerm2

Works out of the box. For best experience:
- Enable "Applications in terminal may access clipboard"
- Set terminal type to `xterm-256color`

### Terminal.app

Works without additional configuration.

### VS Code Terminal

Claude Code works in the integrated terminal.

---

## Troubleshooting

### Permission Issues

If you get permission errors:

```bash
# Fix npm global permissions
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.zshrc
source ~/.zshrc
```

### Keychain Access

If OAuth authentication fails:
- Open Keychain Access
- Search for "claude"
- Delete any old entries
- Re-authenticate via `/mcp`

### System Preferences

If terminal access is blocked:
1. System Preferences → Security & Privacy → Privacy
2. Add Terminal (or iTerm) to allowed apps

---

## Project Setup

```bash
# Create project structure
mkdir my-project && cd my-project

# Initialize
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

- [Linux Guide](Platform-Linux) - Similar Unix setup
- [File Locations](Reference-File-Locations) - All paths
- [MCP Configuration](MCP-Configuration) - MCP setup
