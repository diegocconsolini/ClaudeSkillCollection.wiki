# MCP Authentication

Methods for authenticating MCP servers.

---

## Authentication Methods

| Method | Transport | Use Case |
|--------|-----------|----------|
| OAuth 2.0 | HTTP | Cloud services with login |
| Bearer Token | HTTP | API tokens |
| API Key | HTTP/Stdio | Service-specific keys |
| Environment Variables | Stdio | Database, local tools |

---

## OAuth 2.0 (Interactive)

For services requiring user login.

### Setup

```bash
# Add server
claude mcp add --transport http sentry https://mcp.sentry.dev/mcp

# Authenticate in session
/mcp
# Select "Authenticate" → Browser opens → Login
```

### Supported Services
- Sentry
- GitHub (via Copilot)
- HubSpot
- Other OAuth 2.0-enabled MCP servers

### Token Management
- Tokens stored encrypted in `~/.claude.json`
- Automatically refreshed as needed
- Clear authentication: `/mcp` → Clear authentication

---

## Bearer Token

For API tokens.

### Command Line

```bash
# Set environment variable
export API_TOKEN="your-token-here"

# Add with header
claude mcp add --transport http api https://api.example.com/mcp \
  --header "Authorization: Bearer ${API_TOKEN}"
```

### .mcp.json Configuration

```json
{
  "mcpServers": {
    "api": {
      "type": "http",
      "url": "https://api.example.com/mcp",
      "headers": {
        "Authorization": "Bearer ${API_TOKEN}"
      }
    }
  }
}
```

### Security
- Use environment variables: `${TOKEN}`, not hardcoded values
- Set variables before starting Claude Code
- Never commit tokens to git

---

## API Key

For services using X-API-Key or similar headers.

### Header-Based

```bash
claude mcp add --transport http service https://api.example.com/mcp \
  --header "X-API-Key: ${SERVICE_API_KEY}"
```

```json
{
  "mcpServers": {
    "airtable": {
      "type": "http",
      "url": "https://api.airtable.com/mcp",
      "headers": {
        "X-API-Key": "${AIRTABLE_API_KEY}"
      }
    }
  }
}
```

### Environment-Based (Stdio)

```bash
claude mcp add --transport stdio tool \
  --env API_KEY="${MY_API_KEY}" \
  -- npx -y tool-server
```

---

## Database Connection Strings

For database MCP servers.

```bash
claude mcp add --transport stdio postgres \
  --env DATABASE_URL="${DB_URL}" \
  -- npx -y @modelcontextprotocol/server-postgres
```

```json
{
  "mcpServers": {
    "postgres": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "pg-mcp-server"],
      "env": {
        "DATABASE_URL": "${DATABASE_URL}",
        "DB_POOL_SIZE": "10"
      }
    }
  }
}
```

---

## Multiple Authentication

Combining headers:

```bash
claude mcp add --transport http service https://api.example.com/mcp \
  --header "Authorization: Bearer ${TOKEN}" \
  --header "X-Customer-ID: ${CUSTOMER_ID}" \
  --header "X-Version: v2"
```

```json
{
  "mcpServers": {
    "service": {
      "type": "http",
      "url": "https://api.example.com/mcp",
      "headers": {
        "Authorization": "Bearer ${TOKEN}",
        "X-Customer-ID": "${CUSTOMER_ID}",
        "X-Version": "v2"
      }
    }
  }
}
```

---

## Security Best Practices

### DO

```bash
# Use environment variables
export TOKEN="actual-secret"
claude mcp add ... --header "Authorization: Bearer ${TOKEN}"

# Store in .mcp.json with variable expansion
{
  "headers": {
    "Authorization": "Bearer ${TOKEN}"
  }
}

# Set env before starting Claude
export API_KEY="secret" && claude
```

### DON'T

```bash
# NEVER hardcode secrets
claude mcp add ... --header "Authorization: Bearer sk-secret-123"

# NEVER commit secrets
{
  "headers": {
    "Authorization": "Bearer sk-actual-secret-key"
  }
}
```

---

## Managing Credentials

### View Current Auth

```bash
/mcp
# Shows authenticated servers and status
```

### Re-authenticate

```bash
/mcp
# Select server → Clear authentication → Authenticate again
```

### Verify Token is Set

```bash
# Check environment
echo $API_TOKEN

# Check server config
claude mcp get server-name
```

---

## Troubleshooting

### "Unauthorized" Error

1. Check token is set: `echo $TOKEN`
2. Verify header format in `claude mcp get server-name`
3. Test with curl: `curl -H "Authorization: Bearer $TOKEN" https://...`
4. For OAuth: Clear and re-authenticate via `/mcp`

### Token Expired

For OAuth servers:
```bash
/mcp → Clear authentication → Authenticate again
```

For API tokens:
- Generate new token from service
- Update environment variable
- Restart Claude Code

---

## See Also

- [MCP Configuration](MCP-Configuration) - Full configuration guide
- [MCP Scopes](MCP-Scopes) - Where credentials are stored
- [MCP Troubleshooting](MCP-Troubleshooting) - Common issues
