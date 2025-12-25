# MCP - Multi-Server Configuration

Configure multiple MCP servers for comprehensive project integration.

---

## Full-Stack Development Setup

Complete configuration for a typical web application:

```json
{
  "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer ${GITHUB_TOKEN}"
      }
    },
    "postgres": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres"],
      "env": {
        "DATABASE_URL": "${DATABASE_URL}"
      }
    },
    "filesystem": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "./src"]
    },
    "sentry": {
      "type": "http",
      "url": "https://mcp.sentry.io/",
      "headers": {
        "Authorization": "Bearer ${SENTRY_TOKEN}"
      }
    }
  }
}
```

---

## DevOps Stack

For infrastructure and deployment workflows:

```json
{
  "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer ${GITHUB_TOKEN}"
      }
    },
    "docker": {
      "type": "stdio",
      "command": "docker-mcp",
      "args": ["--socket", "/var/run/docker.sock"]
    },
    "kubernetes": {
      "type": "stdio",
      "command": "kubectl-mcp",
      "args": ["--context", "production"]
    },
    "terraform": {
      "type": "stdio",
      "command": "terraform-mcp",
      "args": ["--workdir", "./infrastructure"]
    }
  }
}
```

---

## Data Engineering Stack

For data pipelines and analytics:

```json
{
  "mcpServers": {
    "postgres": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres"],
      "env": {
        "DATABASE_URL": "${WAREHOUSE_URL}"
      }
    },
    "bigquery": {
      "type": "stdio",
      "command": "bq-mcp",
      "args": ["--project", "${GCP_PROJECT}"]
    },
    "airflow": {
      "type": "http",
      "url": "${AIRFLOW_URL}/api/mcp",
      "headers": {
        "Authorization": "Bearer ${AIRFLOW_TOKEN}"
      }
    }
  }
}
```

---

## Scope Strategy

Organize servers by scope for better management:

### User Scope (Personal Tools)
```bash
# Add to ~/.claude/settings.json
claude mcp add --scope user github ...
claude mcp add --scope user slack ...
```

### Project Scope (Team Shared)
```bash
# Add to .mcp.json (committed)
claude mcp add --scope project postgres ...
claude mcp add --scope project sentry ...
```

### Local Scope (Dev-only)
```bash
# Add to .mcp.json.local (gitignored)
claude mcp add --scope local localstack ...
claude mcp add --scope local mock-api ...
```

---

## Performance Optimization

### Lazy Loading (Recommended)

Only connect when tools are first used:

```json
{
  "mcpServers": {
    "expensive-server": {
      "type": "stdio",
      "command": "heavy-mcp",
      "lazy": true
    }
  }
}
```

### Disable Unused Servers

```bash
# Disable temporarily
claude mcp disable sentry

# Re-enable when needed
claude mcp enable sentry
```

### Timeout Configuration

```bash
# Global timeout
export MCP_TIMEOUT=30000

# Per-tool timeout
export MCP_TOOL_TIMEOUT=120000
```

---

## Environment Variables

Keep credentials organized:

```bash
# .env (gitignored)
GITHUB_TOKEN=ghp_xxx
DATABASE_URL=postgres://...
SENTRY_TOKEN=sntrys_xxx
SLACK_TOKEN=xoxb-xxx

# Load in shell
export $(cat .env | xargs)
```

---

## Common Combinations

### Frontend Development
- GitHub (PRs, issues)
- Figma (design specs)
- Sentry (error tracking)

### Backend Development
- GitHub
- PostgreSQL/MySQL
- Redis
- Sentry

### Mobile Development
- GitHub
- Firebase
- App Store Connect
- TestFlight

### ML/AI Projects
- GitHub
- Weights & Biases
- BigQuery
- S3/GCS

---

## Troubleshooting

### Too Many Servers

```
Warning: 10+ MCP servers configured. Consider:
1. Disable unused servers
2. Use lazy loading
3. Split across scopes
```

### Conflicting Tools

If multiple servers provide same tool:
```bash
# Check which server provides tool
claude mcp list --tools

# Disable conflicting server
claude mcp disable duplicate-server
```

### High Memory Usage

```bash
# Monitor MCP processes
ps aux | grep mcp

# Restart heavy servers
claude mcp restart expensive-server
```

---

## See Also

- [MCP Configuration](MCP-Configuration) - Setup basics
- [MCP Scopes](MCP-Scopes) - Scope management
- [Database Setup](Examples-MCP-Database) - Database servers
