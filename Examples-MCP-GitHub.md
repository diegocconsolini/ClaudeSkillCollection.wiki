# MCP - GitHub Integration Example

Configure Claude Code to work with GitHub for PR reviews, issues, and code context.

---

## Quick Setup

```bash
claude mcp add --transport http github https://api.githubcopilot.com/mcp/
```

---

## .mcp.json Configuration

```json
{
  "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    }
  }
}
```

---

## With Personal Access Token

If you need authenticated access:

```bash
# Set token in environment
export GITHUB_TOKEN="ghp_your_token_here"

# Add with auth header
claude mcp add --transport http github https://api.githubcopilot.com/mcp/ \
  --header "Authorization: Bearer ${GITHUB_TOKEN}"
```

**.mcp.json with auth:**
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

---

## Authentication via OAuth

For OAuth authentication (recommended):

```bash
# Add server
claude mcp add --transport http github https://api.githubcopilot.com/mcp/

# Authenticate in session
/mcp
# Select "Authenticate" → Browser opens → Login to GitHub
```

---

## Use Cases

Once configured, Claude Code can:
- Review pull requests
- Analyze issues
- Search repositories
- Access code context
- Create issues and PRs

---

## Example Prompts

```
Review PR #123 and provide feedback

Summarize the open issues in this repository

Search for authentication-related code in the repo

Create an issue for the bug we just discussed
```

---

## Troubleshooting

**Authentication fails:**
```bash
# Clear and re-authenticate
/mcp → Clear authentication → Authenticate again
```

**Server not responding:**
```bash
# Check status
/mcp

# Verify server
claude mcp get github
```

---

## See Also

- [MCP Configuration](MCP-Configuration) - Full configuration guide
- [MCP Authentication](MCP-Authentication) - Auth methods
- [Database Example](Examples-MCP-Database) - Database setup
