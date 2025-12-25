# MCP Troubleshooting

Common issues and solutions for MCP servers.

---

## Quick Diagnostics

```bash
# Check all servers
claude mcp list

# Get server details
claude mcp get server-name

# In-session status
/mcp
```

---

## Server Won't Start

### Symptoms
- "Connection failed"
- "Server not responding"
- Timeout errors

### Solutions

**1. Increase timeout:**
```bash
MCP_TIMEOUT=15000 claude
```

**2. Test command manually:**
```bash
# For stdio servers
npx -y package-name

# Check if installed
npm list -g package-name
which npx
```

**3. Check dependencies:**
```bash
npm install -g package-name
# or
pip install package-name
```

**4. Windows stdio issues:**
```bash
# WRONG
claude mcp add --transport stdio server -- npx -y @package

# CORRECT (use cmd /c wrapper)
claude mcp add --transport stdio server -- cmd /c npx -y @package
```

---

## Authentication Failures

### Symptoms
- "Unauthorized"
- "Authentication failed"
- 401/403 errors

### Solutions

**OAuth issues:**
```bash
/mcp
# Select "Clear authentication"
# Then "Authenticate" again
```

**Token issues:**
```bash
# Verify environment variable is set
echo $API_TOKEN

# Check header format
claude mcp get server-name

# Test manually
curl -H "Authorization: Bearer $API_TOKEN" https://api.example.com/mcp
```

**Token expired:**
- Generate new token from service
- Update environment variable
- Restart Claude Code

---

## Network/Connectivity Issues

### Symptoms
- HTTP servers won't connect
- Connection timeouts
- DNS errors

### Solutions

**Check connectivity:**
```bash
# Test URL
curl https://mcp.example.com/mcp

# Check DNS
ping mcp.example.com
```

**Proxy configuration:**
```bash
export HTTP_PROXY=http://proxy.company.com:8080
export HTTPS_PROXY=http://proxy.company.com:8080
claude
```

**Firewall:** Check if corporate firewall blocks the connection.

---

## Tools Not Appearing

### Symptoms
- MCP server connected but no tools
- Tools missing from Claude's capabilities

### Solutions

**1. Check server status:**
```bash
/mcp
# Verify server shows as connected
```

**2. Restart Claude Code:**
```bash
exit
claude
```

**3. Check project approval:**
```bash
/mcp
# Approve project servers if prompted
```

**4. Verify server provides tools:**
Check the MCP server documentation.

---

## Large Output Warnings

### Symptoms
- "Output exceeded token limit"
- Truncated results
- Warning about large output

### Solutions

**Increase limit:**
```bash
MAX_MCP_OUTPUT_TOKENS=100000 claude
```

**Request less data:**
```
# Instead of "get all users"
> "Get first 10 users"

# Instead of "show everything"
> "Show only id and name fields"
```

**Use pagination:**
```
> "Get page 1 of results (10 items per page)"
```

---

## Slow Performance

### Symptoms
- Long response times
- Tool calls taking >30 seconds
- Session feels sluggish

### Solutions

**Increase timeouts:**
```bash
MCP_TIMEOUT=15000 MCP_TOOL_TIMEOUT=120000 claude
```

**Reduce output:**
```bash
MAX_MCP_OUTPUT_TOKENS=25000 claude
```

**Filter at source:**
- Request specific fields
- Use pagination
- Add WHERE clauses for database queries

---

## Permission Denied (Stdio)

### Symptoms
- "Permission denied" for local server
- Script won't execute

### Solutions

**Make script executable:**
```bash
chmod +x /path/to/server.py
```

**Check interpreter path:**
```bash
which python3
which node
```

**Verify full path:**
```bash
file /path/to/server.py
```

---

## Platform-Specific Issues

### Windows Native

**Stdio servers:**
```bash
# Use cmd /c wrapper
claude mcp add --transport stdio server -- cmd /c npx -y @package
```

**Environment variables:**
```powershell
# PowerShell
$env:MCP_TIMEOUT = "15000"
claude

# CMD
set MCP_TIMEOUT=15000
claude
```

### WSL2

WSL2 works like Linux - no special handling needed.

```bash
# No wrapper needed
claude mcp add --transport stdio server -- npx -y @package
```

### macOS

**Permission prompts:** Grant terminal access in System Preferences if blocked.

---

## Debug Mode

Enable verbose logging:

```bash
CLAUDE_DEBUG=1 claude
```

Or check logs:
```bash
# Session logs location
~/.claude/logs/
```

---

## Resetting Configuration

### Remove single server

```bash
claude mcp remove server-name
```

### Reset project approvals

```bash
claude mcp reset-project-choices
```

### Start fresh

```bash
# Backup then remove
cp ~/.claude.json ~/.claude.json.backup
# Edit ~/.claude.json to remove mcpServers section
```

---

## Getting Help

1. Check `/mcp` status in session
2. Review `claude mcp get server-name`
3. Test server manually outside Claude
4. Check MCP server documentation
5. File issue on [GitHub](https://github.com/diegocconsolini/ClaudeSkillCollection/issues)

---

## See Also

- [MCP Configuration](MCP-Configuration) - Full setup guide
- [MCP Transports](MCP-Transports) - Transport-specific details
- [Platform Guides](Platform-WSL2) - Platform-specific help
