# Plugins vs MCP

Understand when to use plugins versus MCP servers.

---

## Quick Comparison

| Aspect | Plugins | MCP Servers |
|--------|---------|-------------|
| **Purpose** | Package functionality | Provide tools/data |
| **Contains** | Agents, skills, configs | Tool implementations |
| **Runs** | In Claude Code | As separate process |
| **State** | Stateless | Can be stateful |
| **Communication** | Direct | Protocol-based |
| **Distribution** | Plugin marketplace | npm, custom servers |

---

## When to Use Plugins

### Custom Agents

Package specialized agent behavior:

```markdown
# my-agent.md
---
name: code-reviewer
description: Security-focused code review
tools: [Read, Grep, Glob]
---

Review code with focus on:
1. OWASP Top 10 vulnerabilities
2. Authentication/authorization flaws
3. Data validation
```

### Curated Prompts/Skills

```markdown
# /review skill
Review the current PR following our team standards:
- Security checklist
- Performance considerations
- Style guide compliance
```

### Reference Data

```yaml
# references/security-rules.yaml
rules:
  - id: sql-injection
    pattern: "raw query.*\$\{"
    severity: critical
```

### Configuration Bundles

Package multiple configs together:

```json
{
  "name": "team-standards",
  "agents": ["./agents/reviewer.md"],
  "settings": {
    "permissions": { ... }
  }
}
```

---

## When to Use MCP

### External Data Access

Connect to live data sources:

```json
{
  "mcpServers": {
    "postgres": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres"]
    }
  }
}
```

### Third-Party Integrations

Connect to services:

```json
{
  "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    },
    "sentry": {
      "type": "http",
      "url": "https://mcp.sentry.io/"
    }
  }
}
```

### Stateful Operations

When operations need to maintain state:
- Database connections
- Session management
- Cache operations

### Custom Tool Implementation

Build tools with any language:

```python
# My custom MCP server
@mcp.tool()
def analyze_logs(path: str) -> dict:
    # Complex analysis logic
    return results
```

---

## Decision Matrix

| Need | Solution |
|------|----------|
| Custom review process | Plugin (agent) |
| Database queries | MCP (postgres server) |
| Team coding standards | Plugin (reference data) |
| GitHub integration | MCP (http server) |
| Specialized prompts | Plugin (skills) |
| Live API access | MCP (custom server) |
| Packaged workflows | Plugin |
| External service auth | MCP |

---

## Combined Usage

Plugins can include MCP configurations:

```json
{
  "name": "data-analysis-pack",
  "agents": ["./agents/data-analyst.md"],
  "mcpServers": {
    "bigquery": {
      "type": "stdio",
      "command": "bq-mcp"
    }
  }
}
```

Best of both worlds:
- Plugin provides the agent
- MCP provides the data access

---

## Architecture View

```
┌─────────────────────────────────────┐
│           Claude Code               │
│  ┌───────────┐    ┌───────────┐    │
│  │  Plugins  │    │   Core    │    │
│  │ ┌───────┐ │    │           │    │
│  │ │Agents │ │    │           │    │
│  │ │Skills │ │    │           │    │
│  │ │Refs   │ │    │           │    │
│  │ └───────┘ │    │           │    │
│  └───────────┘    └─────┬─────┘    │
│                         │          │
└─────────────────────────┼──────────┘
                          │ MCP Protocol
          ┌───────────────┼───────────────┐
          │               │               │
    ┌─────▼─────┐   ┌─────▼─────┐   ┌─────▼─────┐
    │  GitHub   │   │ Postgres  │   │  Sentry   │
    │  Server   │   │  Server   │   │  Server   │
    └───────────┘   └───────────┘   └───────────┘
```

---

## Migration Path

### From Scripts to Plugin

```bash
# Before: manual scripts
./scripts/review.sh

# After: plugin skill
/review
```

### From MCP Config to Plugin

```json
// Before: manual MCP setup
"mcpServers": { "db": { ... } }

// After: plugin with MCP included
"name": "database-tools",
"mcpServers": { "db": { ... } }
```

---

## See Also

- [Plugins Overview](Plugins) - Plugin basics
- [MCP Configuration](MCP-Configuration) - MCP setup
- [Creating Plugins](Plugins-Creating) - Build plugins
