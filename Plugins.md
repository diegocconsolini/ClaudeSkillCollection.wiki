# Plugins

Extend Claude Code with packaged functionality.

---

## What are Plugins?

Plugins are packaged extensions that add:

- Custom commands/skills
- Specialized agents
- MCP server configurations
- Reference materials

---

## Quick Links

| Topic | Description |
|-------|-------------|
| [Lifecycle](Plugins-Lifecycle) | How plugins load and work |
| [Plugins vs MCP](Plugins-vs-MCP) | When to use which |
| [Creating Plugins](Plugins-Creating) | Build your own |

---

## Plugin Structure

```
my-plugin/
├── .claude-plugin/
│   └── plugin.json       # Plugin manifest
├── agents/
│   └── my-agent.md       # Agent definitions
├── skills/
│   └── my-skill.md       # Skill definitions
├── references/
│   └── data.yaml         # Reference data
└── README.md
```

---

## Installing Plugins

### From Marketplace

```bash
# Add a marketplace
/plugin marketplace add owner/repo

# Install from marketplace
/plugin install plugin-name@marketplace
```

### Local Development

```bash
# Install from local path
/plugin install ./my-plugin

# Or symlink for development
/plugin link ./my-plugin
```

---

## Managing Plugins

### List Installed

```bash
/plugin list
```

### Enable/Disable

```bash
/plugin disable plugin-name
/plugin enable plugin-name
```

### Update

```bash
/plugin update plugin-name
```

### Remove

```bash
/plugin remove plugin-name
```

---

## Plugin Manifest

Minimal `plugin.json`:

```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "description": "What it does",
  "author": {
    "name": "Your Name"
  },
  "agents": ["./agents/my-agent.md"]
}
```

---

## Using Plugin Agents

Once installed, agents are available:

```
Use the my-agent from my-plugin to analyze this code
```

Or via skills:

```
/my-skill argument
```

---

## Plugin vs Session Scope

- **Session**: Plugins load when enabled
- **Project**: Can configure default plugins in `.claude/settings.json`
- **User**: Personal plugins in `~/.claude/plugins/`

---

## Security Considerations

Plugins can:
- Define agents with tool access
- Include reference data
- Configure MCP servers

Review before installing:
- Check source code
- Verify author
- Understand permissions

---

## See Also

- [Lifecycle](Plugins-Lifecycle) - Loading and execution
- [Plugins vs MCP](Plugins-vs-MCP) - Choose the right tool
- [Creating Plugins](Plugins-Creating) - Development guide
- [Troubleshooting](Troubleshooting-Plugins) - Fix plugin issues
