# Troubleshooting

Solutions for common Claude Code issues.

---

## Quick Links

| Topic | Common Issues |
|-------|---------------|
| [Context Issues](Troubleshooting-Context) | Slow responses, forgotten context |
| [Plugin Problems](Troubleshooting-Plugins) | Loading, conflicts, errors |
| [Platform Issues](Troubleshooting-Platform) | OS-specific problems |
| [MCP Problems](MCP-Troubleshooting) | Server connections, auth |

---

## Quick Fixes

### Claude Won't Start

```bash
# Check installation
claude --version

# Reinstall if needed
npm uninstall -g @anthropic-ai/claude-code
npm install -g @anthropic-ai/claude-code
```

### Authentication Failed

```bash
# Re-authenticate
claude auth

# Check status
claude auth status
```

### Slow Responses

1. Start a new session
2. Disable unused MCP servers
3. Use subagents for heavy work

See [Context Troubleshooting](Troubleshooting-Context).

### Commands Not Recognized

```bash
# Check PATH
which claude

# Ensure npm bin is in PATH
export PATH="$(npm config get prefix)/bin:$PATH"
```

---

## Diagnostic Commands

| Command | Purpose |
|---------|---------|
| `claude --version` | Check version |
| `claude auth status` | Check authentication |
| `claude mcp list` | List MCP servers |
| `/status` | Session status |
| `/help` | Available commands |

---

## Common Error Messages

### "Not authenticated"

```bash
claude auth
```

### "Node version too old"

```bash
node --version  # Check current
nvm install 20  # Update
```

### "Permission denied"

```bash
# Fix npm permissions
sudo chown -R $(whoami) $(npm config get prefix)
```

### "CLAUDE.md not found"

Not an error - CLAUDE.md is optional.

---

## Reset Steps

### Fresh Start

```bash
# 1. Exit current session
/quit

# 2. Clear cache (optional)
rm -rf ~/.claude/cache

# 3. Start fresh
claude
```

### Complete Reset

```bash
# 1. Uninstall
npm uninstall -g @anthropic-ai/claude-code

# 2. Remove config (optional, loses settings)
rm -rf ~/.claude

# 3. Reinstall
npm install -g @anthropic-ai/claude-code

# 4. Re-authenticate
claude auth
```

---

## Getting Help

### Self-Help

1. Check this wiki
2. Search [GitHub Issues](https://github.com/anthropics/claude-code/issues)
3. Review error message carefully

### Reporting Issues

Include:
- Claude Code version (`claude --version`)
- OS and version
- Steps to reproduce
- Full error message
- Relevant configuration

---

## See Also

- [Context Issues](Troubleshooting-Context)
- [Plugin Problems](Troubleshooting-Plugins)
- [Platform Issues](Troubleshooting-Platform)
- [MCP Problems](MCP-Troubleshooting)
