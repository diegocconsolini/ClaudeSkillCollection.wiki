# Plugin Lifecycle

How plugins load, execute, and interact with sessions.

---

## Loading Sequence

```
Session Start
    │
    ▼
┌────────────────────┐
│ 1. Core loads      │
└────────┬───────────┘
         │
    ▼
┌────────────────────┐
│ 2. Settings loaded │
│    (permissions)   │
└────────┬───────────┘
         │
    ▼
┌────────────────────┐
│ 3. CLAUDE.md files │
│    loaded          │
└────────┬───────────┘
         │
    ▼
┌────────────────────┐
│ 4. Plugins loaded  │◄── Enabled plugins
│    - Manifests     │
│    - Agents        │
│    - Skills        │
└────────┬───────────┘
         │
    ▼
┌────────────────────┐
│ 5. MCP servers     │
│    connect         │
└────────┬───────────┘
         │
    ▼
Session Ready
```

---

## Plugin States

| State | Description |
|-------|-------------|
| Installed | Plugin files present |
| Enabled | Active in sessions |
| Disabled | Present but not loading |
| Linked | Development mode, symlinked |

---

## Enabling/Disabling

### At Session Start

```bash
# Start without plugins
claude --no-plugins

# Start with specific plugins
claude --plugins=my-plugin,other-plugin
```

### During Session

```bash
# Disable
/plugin disable my-plugin

# Enable
/plugin enable my-plugin
```

### Persistent Configuration

In `~/.claude/settings.json`:

```json
{
  "plugins": {
    "enabled": ["useful-plugin"],
    "disabled": ["heavy-plugin"]
  }
}
```

---

## Agent Availability

When a plugin is enabled:

1. Plugin manifest parsed
2. Agent files loaded
3. Agents registered with names
4. Available for invocation

```
# After enabling code-analyzer plugin:
Use code-analyzer to review src/api/
```

---

## Skill Invocation

Skills from plugins:

```
# Plugin provides /my-skill
/my-skill argument

# Claude runs skill defined in plugin
```

---

## Context Impact

### Disabled Plugins

- No context consumed
- No agents available
- No overhead

### Enabled Plugins

- Agent definitions loaded (small overhead)
- Reference data available on-demand
- MCP servers from plugin connect

---

## Update Behavior

When updating a plugin:

```
/plugin update my-plugin
```

1. Current version noted
2. New version downloaded
3. Session restart recommended
4. New version loads next session

---

## Development Mode

For plugin development:

```bash
# Link local plugin
/plugin link ./my-plugin

# Changes reflect immediately
# (after session restart)
```

---

## Conflict Resolution

If multiple plugins define same agent:

1. Last-loaded wins
2. Warning displayed
3. Use explicit naming:

```
Use specific-plugin:agent-name for this task
```

---

## Dependency Order

If plugin A depends on plugin B:

```json
{
  "name": "plugin-a",
  "dependencies": {
    "plugin-b": "^1.0.0"
  }
}
```

Plugin B loads first.

---

## Lifecycle Hooks

Plugins can define hooks:

```json
{
  "hooks": {
    "onLoad": "./scripts/setup.sh",
    "onUnload": "./scripts/cleanup.sh"
  }
}
```

---

## Performance Considerations

### Fast Loading

```json
{
  "agents": ["./agents/main.md"],
  "lazyLoad": true
}
```

### Heavy Resources

```json
{
  "references": {
    "data.yaml": {
      "lazyLoad": true,
      "description": "Loaded when needed"
    }
  }
}
```

---

## See Also

- [Plugins Overview](Plugins) - Introduction
- [Creating Plugins](Plugins-Creating) - Build plugins
- [Troubleshooting](Troubleshooting-Plugins) - Fix issues
