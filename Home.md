# Claude Code Wiki

Your comprehensive guide to mastering Claude Code - configuration, MCP servers, plugins, context optimization, and more.

---

## Quick Links

| I want to... | Go to... |
|--------------|----------|
| Get started with Claude Code | [Getting Started](Getting-Started) |
| Configure CLAUDE.md | [CLAUDE.md Guide](Configuration-CLAUDE-md) |
| Understand memory architecture | [Memory Architecture](Configuration-Memory-Architecture) |
| Set up MCP servers | [MCP Configuration](MCP-Configuration) |
| Optimize context usage | [Context Optimization](Context-Optimization) |
| See ready-to-use examples | [Examples](Examples) |
| Fix an issue | [Troubleshooting](Troubleshooting) |

---

## By Platform

| Platform | Guide | Key Differences |
|----------|-------|-----------------|
| macOS | [Platform-macOS](Platform-macOS) | Native paths, Homebrew |
| Linux | [Platform-Linux](Platform-Linux) | Standard Unix paths |
| WSL2 | [Platform-WSL2](Platform-WSL2) | Linux paths, Windows integration |
| Windows Native | [Platform-Windows-Native](Platform-Windows-Native) | PowerShell, %USERPROFILE% |

---

## Topics

### Configuration
- **[CLAUDE.md](Configuration-CLAUDE-md)** - Project-specific instructions
- **[Memory Architecture](Configuration-Memory-Architecture)** - 5-level priority system
- **[Settings](Configuration-Settings)** - settings.json configuration
- **[Permissions](Configuration-Permissions)** - Allow/deny patterns

### MCP Servers
- **[Transports](MCP-Transports)** - HTTP, Stdio, SSE
- **[Scopes](MCP-Scopes)** - Local, Project, User, Enterprise
- **[Authentication](MCP-Authentication)** - OAuth, Bearer, API keys
- **[Configuration](MCP-Configuration)** - .mcp.json format
- **[Troubleshooting](MCP-Troubleshooting)** - Common issues

### Plugins
- **[Plugin Lifecycle](Plugins-Lifecycle)** - Install, use, uninstall
- **[Plugins vs MCP](Plugins-vs-MCP)** - When to use each
- **[Creating Plugins](Plugins-Creating)** - Development guide

### Context & Sessions
- **[What Consumes Context](Context-What-Consumes)** - Understanding usage
- **[Reduction Strategies](Context-Reduction-Strategies)** - Minimize overhead
- **[Subagent Delegation](Context-Subagent-Delegation)** - Isolated context
- **[Workflow Patterns](Session-Workflow-Patterns)** - Task-based configuration

### Reference
- **[Commands](Reference-Commands)** - All CLI commands
- **[Environment Variables](Reference-Environment-Variables)** - All env vars
- **[File Locations](Reference-File-Locations)** - Paths by platform
- **[Glossary](Reference-Glossary)** - Terms and definitions

---

## Examples

Ready-to-use configurations:

| Category | Examples |
|----------|----------|
| **CLAUDE.md** | [Minimal](Examples-CLAUDE-md-Minimal), [TypeScript](Examples-CLAUDE-md-TypeScript), [Python](Examples-CLAUDE-md-Python), [Monorepo](Examples-CLAUDE-md-Monorepo) |
| **MCP Configs** | [GitHub](Examples-MCP-GitHub), [Database](Examples-MCP-Database), [Multi-Server](Examples-MCP-Multi-Server) |
| **Workflows** | [Code Review](Examples-Workflow-Code-Review), [Debugging](Examples-Workflow-Debugging), [Data Analysis](Examples-Workflow-Data-Analysis) |
| **Settings** | [Minimal](Examples-Settings-Minimal), [Team](Examples-Settings-Team), [Security](Examples-Settings-Security) |

---

## Quick Reference

### Essential Commands
```bash
# MCP
claude mcp add --transport http name url
claude mcp list
claude mcp remove name
/mcp                          # In-session management

# Session
/clear                        # Clear conversation
/cost                         # Token usage
```

### Key Environment Variables
```bash
MCP_TIMEOUT=15000             # Server startup (ms)
MCP_TOOL_TIMEOUT=120000       # Tool execution (ms)
MAX_MCP_OUTPUT_TOKENS=50000   # Output limit
```

---

## Contributing

Found an error or want to improve the documentation?
- Open an issue on [GitHub](https://github.com/diegocconsolini/ClaudeSkillCollection/issues)
- Submit a PR to the wiki repository

---

*Part of the [Claude Skill Collection](https://github.com/diegocconsolini/ClaudeSkillCollection)*
