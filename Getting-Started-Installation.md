# Installation

Install Claude Code on your system.

---

## Requirements

| Requirement | Version |
|-------------|---------|
| Node.js | 18.0.0+ |
| npm | 8.0.0+ |
| OS | macOS, Linux, Windows, WSL2 |

---

## Quick Install

```bash
npm install -g @anthropic-ai/claude-code
```

Verify installation:

```bash
claude --version
```

---

## Platform-Specific

### macOS

```bash
# Using npm
npm install -g @anthropic-ai/claude-code

# Using Homebrew (if available)
brew install claude-code
```

### Linux

```bash
# Ensure Node.js 18+
node --version

# Install
npm install -g @anthropic-ai/claude-code
```

### WSL2

```bash
# Inside WSL2 terminal
npm install -g @anthropic-ai/claude-code
```

See [WSL2 Guide](Platform-WSL2) for details.

### Windows Native

```powershell
# In PowerShell
npm install -g @anthropic-ai/claude-code
```

See [Windows Guide](Platform-Windows-Native) for details.

---

## Authentication

After installation, authenticate:

```bash
claude auth
```

This opens a browser for Anthropic login.

### Verify Authentication

```bash
claude auth status
```

---

## Configuration

### Optional: Create User Settings

```bash
mkdir -p ~/.claude
```

### Optional: Set Up MCP

```bash
# Example: Add GitHub
claude mcp add github https://api.githubcopilot.com/mcp/
```

---

## Updating

```bash
npm update -g @anthropic-ai/claude-code
```

Or specify version:

```bash
npm install -g @anthropic-ai/claude-code@latest
```

---

## Uninstalling

```bash
npm uninstall -g @anthropic-ai/claude-code
```

To remove configuration:

```bash
rm -rf ~/.claude
```

---

## Troubleshooting

### Permission Errors

```bash
# Fix npm permissions
sudo chown -R $(whoami) $(npm config get prefix)/{lib/node_modules,bin,share}
```

Or use nvm:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install 20
nvm use 20
npm install -g @anthropic-ai/claude-code
```

### Node Version Too Old

```bash
# Check version
node --version

# Update via nvm
nvm install 20
```

### Command Not Found

```bash
# Ensure npm bin is in PATH
export PATH="$(npm config get prefix)/bin:$PATH"

# Add to shell profile
echo 'export PATH="$(npm config get prefix)/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### Network Issues

```bash
# Try with explicit registry
npm install -g @anthropic-ai/claude-code --registry https://registry.npmjs.org
```

---

## Verifying Installation

```bash
# Check version
claude --version

# Check auth
claude auth status

# Start session
claude
```

---

## Next Steps

1. [First Session](Getting-Started-First-Session) - Start using Claude Code
2. [CLAUDE.md](Configuration-CLAUDE-md) - Configure your project
3. [Quick Reference](Getting-Started-Quick-Reference) - Learn commands

---

## See Also

- [Platform: macOS](Platform-macOS)
- [Platform: Linux](Platform-Linux)
- [Platform: WSL2](Platform-WSL2)
- [Platform: Windows](Platform-Windows-Native)
