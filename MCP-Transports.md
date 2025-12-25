# MCP Transports

MCP servers communicate via different transport protocols.

---

## Transport Comparison

| Transport | Use Case | Network | Startup |
|-----------|----------|---------|---------|
| **HTTP** | Cloud services, APIs | Required | Fast |
| **Stdio** | Local tools, scripts | Not required | Variable |
| **SSE** | Legacy (deprecated) | Required | Fast |

---

## HTTP Transport (Recommended)

### When to Use
- Cloud-based services (Sentry, GitHub, Notion)
- APIs with HTTP/REST endpoints
- Cross-platform compatibility needed

### Setup

```bash
# Basic
claude mcp add --transport http github https://api.githubcopilot.com/mcp/

# With authentication
claude mcp add --transport http api https://api.example.com/mcp \
  --header "Authorization: Bearer ${API_TOKEN}"

# Multiple headers
claude mcp add --transport http secure https://api.example.com/mcp \
  --header "Authorization: Bearer ${TOKEN}" \
  --header "X-Custom: value"
```

### Configuration

```json
{
  "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer ${GITHUB_TOKEN}"
      }
    }
  }
}
```

### Advantages
- No local process overhead
- Easiest to manage
- Standard for cloud services
- Supports OAuth authentication

### Disadvantages
- Requires network connectivity
- Depends on remote server availability
- May have rate limits

---

## Stdio Transport

### When to Use
- Local development servers
- System tools requiring direct access
- Custom scripts or servers
- Tools needing filesystem access

### Setup

```bash
# NPM package
claude mcp add --transport stdio airtable -- npx -y airtable-mcp-server

# With environment variables
claude mcp add --transport stdio postgres \
  --env DATABASE_URL="${DB_URL}" \
  -- npx -y @modelcontextprotocol/server-postgres

# Python script
claude mcp add --transport stdio custom -- python /path/to/server.py

# Windows (requires cmd wrapper)
claude mcp add --transport stdio tool -- cmd /c npx -y @package/name
```

### Configuration

```json
{
  "mcpServers": {
    "database": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "pg-mcp-server@2.1.0"],
      "env": {
        "DATABASE_URL": "${DB_URL}",
        "POOL_SIZE": "10"
      }
    }
  }
}
```

### Advantages
- Full system access
- No network required
- Direct filesystem access
- Custom environment variables
- Complete control

### Disadvantages
- Process overhead
- Requires local installation
- Platform-specific setup

### Windows Requirement

On Windows Native, wrap npx commands with `cmd /c`:

```bash
# WRONG
claude mcp add --transport stdio server -- npx -y @package

# CORRECT
claude mcp add --transport stdio server -- cmd /c npx -y @package
```

WSL2 works like Linux (no wrapper needed).

---

## SSE Transport (Deprecated)

### Status
SSE is deprecated. Migrate to HTTP where possible.

### When Still Used
- Legacy services still using SSE
- Real-time data streams

### Setup

```bash
claude mcp add --transport sse asana https://mcp.asana.com/sse
```

### Configuration

```json
{
  "mcpServers": {
    "legacy": {
      "type": "sse",
      "url": "https://api.example.com/sse",
      "headers": {
        "Authorization": "Bearer ${TOKEN}"
      }
    }
  }
}
```

---

## Choosing a Transport

| Scenario | Recommended |
|----------|-------------|
| Cloud API (GitHub, Sentry) | HTTP |
| Database access | Stdio |
| Local filesystem | Stdio |
| Custom scripts | Stdio |
| Third-party service | HTTP |
| Legacy integration | SSE (migrate to HTTP) |

---

## Troubleshooting

### HTTP Server Won't Connect

```bash
# Test URL directly
curl https://api.example.com/mcp

# Check proxy settings
echo $HTTP_PROXY
echo $HTTPS_PROXY
```

### Stdio Server Won't Start

```bash
# Increase timeout
MCP_TIMEOUT=15000 claude

# Test command manually
npx -y package-name

# Check dependencies
npm list -g package-name
```

---

## See Also

- [MCP Scopes](MCP-Scopes) - Local, Project, User, Enterprise
- [MCP Authentication](MCP-Authentication) - OAuth, Bearer, API keys
- [MCP Configuration](MCP-Configuration) - Full configuration guide
