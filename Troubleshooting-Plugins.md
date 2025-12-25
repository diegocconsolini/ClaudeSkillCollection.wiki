# Troubleshooting Plugin Issues

Solve problems with Claude Code plugins.

---

## Plugin Won't Load

### Symptoms

- Plugin not appearing in `/plugin list`
- Plugin agents not available

### Check Manifest

```bash
# Validate JSON syntax
cat my-plugin/.claude-plugin/plugin.json | jq .

# Check required fields
{
  "name": "required",
  "version": "required",
  "description": "required"
}
```

### Check File Structure

```bash
# Required structure
my-plugin/
├── .claude-plugin/
│   └── plugin.json    # Must exist
└── agents/            # If agents defined
    └── *.md           # Agent files
```

### Check Agent Paths

In `plugin.json`:
```json
{
  "agents": ["./agents/my-agent.md"]  // Must start with ./
}
```

---

## Agent Not Available

### Symptoms

- "Agent not found" error
- Agent listed but won't run

### Check Agent Frontmatter

```markdown
---
name: my-agent            # Required
description: What it does # Required
tools: [Read, Grep]       # Optional but recommended
---
```

### Verify YAML Syntax

```bash
# Check for YAML errors
head -20 agents/my-agent.md
```

Common issues:
- Missing `---` delimiters
- Invalid YAML syntax
- Missing required fields

---

## Plugin Conflicts

### Symptoms

- Wrong agent runs
- Unexpected behavior

### Multiple Plugins Same Name

```bash
# Check for duplicates
/plugin list | grep -i "agent-name"
```

### Resolution

```bash
# Disable conflicting plugin
/plugin disable other-plugin

# Or use explicit naming
"Use my-plugin:agent-name for this task"
```

---

## Skill Won't Execute

### Symptoms

- `/my-skill` not recognized
- Skill runs but fails

### Check Skill Definition

```markdown
---
name: my-skill
description: What it does
invocation: /my-skill [args]
---
```

### Verify Plugin Enabled

```bash
/plugin list
# Check my-plugin is enabled
```

---

## Permission Errors

### Plugin Directory Access

```bash
# Check permissions
ls -la ~/.claude/plugins/

# Fix if needed
chmod -R 755 ~/.claude/plugins/
```

### Script Execution

```bash
# Make scripts executable
chmod +x my-plugin/scripts/*.sh
```

---

## Update Issues

### After Update, Plugin Broken

```bash
# Check for breaking changes
cat my-plugin/CHANGELOG.md

# Roll back if needed
/plugin install my-plugin@1.0.0
```

### Cache Problems

```bash
# Clear plugin cache
rm -rf ~/.claude/cache/plugins/

# Restart session
/quit
claude
```

---

## Development Mode Issues

### Linked Plugin Not Updating

```bash
# Unlink and relink
/plugin unlink my-plugin
/plugin link ./my-plugin
```

### Changes Not Reflecting

Session restart required after:
- Manifest changes
- New agent files
- Skill modifications

```bash
/quit
claude
```

---

## Dependency Issues

### Missing Dependencies

```bash
# Check plugin requirements
cat my-plugin/requirements.txt

# Install if Python plugin
pip install -r my-plugin/requirements.txt
```

### Wrong Node Version

```bash
# Check required version
cat my-plugin/.claude-plugin/plugin.json | jq .engines

# Update Node if needed
nvm install 20
```

---

## Debugging Checklist

1. [ ] Manifest JSON valid?
2. [ ] Agent YAML frontmatter correct?
3. [ ] File paths start with `./`?
4. [ ] Plugin enabled?
5. [ ] Session restarted after changes?
6. [ ] No conflicting plugins?
7. [ ] Permissions correct?

---

## Getting Plugin Info

```bash
# List all plugins
/plugin list

# Check specific plugin
/plugin status my-plugin

# View plugin files
ls -la ~/.claude/plugins/my-plugin/
```

---

## Complete Reset

If nothing works:

```bash
# 1. Remove plugin
/plugin remove my-plugin

# 2. Clear cache
rm -rf ~/.claude/cache/plugins/my-plugin

# 3. Reinstall
/plugin install my-plugin

# 4. Restart
/quit
claude
```

---

## See Also

- [Plugins Overview](Plugins) - Plugin basics
- [Creating Plugins](Plugins-Creating) - Development guide
- [Plugin Lifecycle](Plugins-Lifecycle) - How plugins work
