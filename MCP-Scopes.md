# MCP Scopes

MCP servers can be configured at different scope levels.

---

## Scope Overview

| Scope | Shared | Location | Command Flag |
|-------|--------|----------|--------------|
| **Local** | No | `~/.claude.json` (per-project) | (default) |
| **Project** | Yes (git) | `.mcp.json` | `--scope project` |
| **User** | No | `~/.claude.json` (global) | `--scope user` |
| **Enterprise** | Yes | System directory | (admin only) |

**Precedence:** Local → Project → User → Enterprise

---

## Local Scope (Default)

Private to you, for the current project only.

```bash
# Default behavior
claude mcp add --transport http my-tool https://api.example.com/mcp

# Explicit
claude mcp add --scope local --transport http my-tool https://...
```

**Use for:**
- Personal development servers
- Temporary experimental configurations
- Sensitive credentials specific to your workflow

**Stored in:** `~/.claude.json` (under project-specific section)

---

## Project Scope

Shared with team via `.mcp.json` (committed to git).

```bash
claude mcp add --scope project --transport http shared-api https://...
```

**Creates/modifies:** `.mcp.json`

```json
{
  "mcpServers": {
    "shared-api": {
      "type": "http",
      "url": "https://api.example.com/mcp"
    }
  }
}
```

**Use for:**
- Team-wide integrations
- Project-specific tools
- Shared databases
- APIs everyone needs

**Security:** Use `${ENV_VAR}` for secrets (never hardcode).

---

## User Scope

Available to you across all projects.

```bash
claude mcp add --scope user --transport http global-tool https://...
```

**Stored in:** `~/.claude.json` (global mcpServers section)

**Use for:**
- Personal tools you use in many projects
- Development utilities
- Frequently used services

---

## Enterprise Scope

Deployed organization-wide by administrators.

**Locations:**
| Platform | Path |
|----------|------|
| macOS | `/Library/Application Support/ClaudeCode/managed-mcp.json` |
| Linux/WSL2 | `/etc/claude-code/managed-mcp.json` |
| Windows | `C:\Program Files\ClaudeCode\managed-mcp.json` |

**Use for:**
- Compliance requirements
- Organizational standards
- Security policies
- Approved tools only

Users cannot add/remove enterprise servers.

---

## Scope Precedence

When servers with the same name exist at multiple scopes:

1. **Local** (highest priority)
2. **Project**
3. **User**
4. **Enterprise** (lowest priority)

**Example:** If you have `github` at both project and user scope, the project version wins when in that project.

---

## Choosing the Right Scope

| Scenario | Scope | Reason |
|----------|-------|--------|
| Testing a new server | Local | Private, easy to remove |
| Team database | Project | Shared config in git |
| Your personal API key | Local | Not shared |
| Tool you use everywhere | User | Available in all projects |
| Company policy | Enterprise | IT-managed |

---

## Managing Scopes

### List All Servers

```bash
claude mcp list
# Shows servers from all scopes with their scope indicator
```

### Get Server Details

```bash
claude mcp get server-name
# Shows scope, config, and status
```

### Remove from Specific Scope

```bash
claude mcp remove server-name
# Removes from the scope where it was defined
```

---

## Project Approval

Project-scoped servers from `.mcp.json` require approval:

```bash
# In session
/mcp
# Approve servers when prompted
```

**Auto-approve in settings:**
```json
{
  "enableAllProjectMcpServers": true
}
```

**Selective approval:**
```json
{
  "enabledMcpjsonServers": ["github", "sentry"],
  "disabledMcpjsonServers": ["experimental"]
}
```

---

## See Also

- [MCP Configuration](MCP-Configuration) - Full .mcp.json format
- [MCP Transports](MCP-Transports) - HTTP, Stdio, SSE
- [MCP Authentication](MCP-Authentication) - Auth methods
