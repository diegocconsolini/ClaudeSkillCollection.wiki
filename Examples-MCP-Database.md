# MCP - Database Server Example

Configure MCP servers for database access.

---

## PostgreSQL Setup

### Using Stdio Transport

```json
{
  "mcpServers": {
    "postgres": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres"],
      "env": {
        "POSTGRES_HOST": "localhost",
        "POSTGRES_PORT": "5432",
        "POSTGRES_USER": "${POSTGRES_USER}",
        "POSTGRES_PASSWORD": "${POSTGRES_PASSWORD}",
        "POSTGRES_DATABASE": "mydb"
      }
    }
  }
}
```

### With Connection URL

```json
{
  "mcpServers": {
    "postgres": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres"],
      "env": {
        "DATABASE_URL": "${DATABASE_URL}"
      }
    }
  }
}
```

---

## SQLite Setup

```json
{
  "mcpServers": {
    "sqlite": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-sqlite", "./data/app.db"]
    }
  }
}
```

---

## MySQL Setup

```json
{
  "mcpServers": {
    "mysql": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-mysql"],
      "env": {
        "MYSQL_HOST": "localhost",
        "MYSQL_PORT": "3306",
        "MYSQL_USER": "${MYSQL_USER}",
        "MYSQL_PASSWORD": "${MYSQL_PASSWORD}",
        "MYSQL_DATABASE": "mydb"
      }
    }
  }
}
```

---

## Read-Only Mode

For production safety, use read-only configurations:

```json
{
  "mcpServers": {
    "postgres-readonly": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres", "--readonly"],
      "env": {
        "DATABASE_URL": "${DATABASE_URL}"
      }
    }
  }
}
```

---

## Available Tools

Database MCP servers typically provide:

| Tool | Description |
|------|-------------|
| `query` | Execute SELECT queries |
| `execute` | Run INSERT/UPDATE/DELETE |
| `schema` | Get table schema |
| `tables` | List all tables |
| `describe` | Describe table structure |

---

## Security Best Practices

1. **Never hardcode credentials**
   ```json
   // ❌ Bad
   "POSTGRES_PASSWORD": "mypassword123"

   // ✅ Good
   "POSTGRES_PASSWORD": "${POSTGRES_PASSWORD}"
   ```

2. **Use read-only for exploration**
   - Start with `--readonly` flag
   - Only enable writes when needed

3. **Limit database scope**
   - Connect to specific database, not entire server
   - Use restricted database users

4. **Project scope for shared**
   ```bash
   # Don't commit credentials
   claude mcp add --scope local postgres ...
   ```

---

## Usage Examples

### Query Data

```
Query the users table for all active users created this month
```

### Explore Schema

```
Show me the schema for the orders table and its relationships
```

### Data Analysis

```
What are the top 10 products by sales volume?
```

---

## Troubleshooting

### Connection Failed

```bash
# Test connection manually
psql $DATABASE_URL -c "SELECT 1"

# Check MCP logs
claude mcp logs postgres
```

### Permission Denied

```bash
# Verify user has required permissions
GRANT SELECT ON ALL TABLES IN SCHEMA public TO myuser;
```

### Timeout Issues

```bash
# Increase MCP timeout
export MCP_TIMEOUT=60000
```

---

## Multiple Databases

For projects with multiple databases:

```json
{
  "mcpServers": {
    "postgres-main": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres"],
      "env": { "DATABASE_URL": "${MAIN_DB_URL}" }
    },
    "postgres-analytics": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres", "--readonly"],
      "env": { "DATABASE_URL": "${ANALYTICS_DB_URL}" }
    }
  }
}
```

---

## See Also

- [MCP Configuration](MCP-Configuration) - Full setup guide
- [MCP Troubleshooting](MCP-Troubleshooting) - Fix common issues
- [Multi-Server Setup](Examples-MCP-Multi-Server) - Multiple servers
