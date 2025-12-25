# Settings - Security-Focused Configuration

Restrictive settings for security-sensitive environments.

---

## settings.json

Location: `.claude/settings.json` (project) or `~/.claude/settings.json` (user)

```json
{
  "permissions": {
    "allow": [
      "Read",
      "Glob",
      "Grep"
    ],
    "deny": [
      "Bash(rm:*)",
      "Bash(curl:*)",
      "Bash(wget:*)",
      "Bash(ssh:*)",
      "Bash(scp:*)",
      "Bash(git push:*)",
      "Bash(git clone:*)",
      "Bash(npm publish:*)",
      "Bash(docker push:*)",
      "Write(*.env*)",
      "Write(*credentials*)",
      "Write(*secret*)",
      "Write(*.pem)",
      "Write(*.key)"
    ]
  }
}
```

---

## Security Principles

### Minimal Permissions

Only allow what's strictly needed:

| Allowed | Why |
|---------|-----|
| `Read` | Code review requires reading |
| `Glob` | Finding files is safe |
| `Grep` | Searching content is safe |

### Explicit Denials

Block risky operations:

| Denied | Risk |
|--------|------|
| `rm:*` | Data loss |
| `curl/wget:*` | Data exfiltration |
| `ssh/scp:*` | Network access |
| `git push:*` | Unauthorized changes |
| `git clone:*` | Fetching untrusted code |
| `npm publish:*` | Publishing packages |
| `Write(*.env*)` | Secrets modification |

---

## Environment Isolation

### No Network Access

```json
{
  "permissions": {
    "deny": [
      "Bash(curl:*)",
      "Bash(wget:*)",
      "Bash(nc:*)",
      "Bash(telnet:*)",
      "Bash(ssh:*)",
      "Bash(scp:*)",
      "Bash(rsync:*)",
      "Bash(ftp:*)"
    ]
  }
}
```

### No External Services

```json
{
  "mcpServers": {}
}
```

Explicitly empty MCP configuration.

---

## Audit Trail

### Log All Commands

Enable in settings:

```json
{
  "auditLog": {
    "enabled": true,
    "path": "~/.claude/audit.log",
    "includeOutput": false
  }
}
```

### Review Regularly

```bash
# Check recent commands
tail -100 ~/.claude/audit.log

# Search for specific commands
grep "rm\|delete\|drop" ~/.claude/audit.log
```

---

## Sensitive File Protection

### Block Writes to Secrets

```json
{
  "permissions": {
    "deny": [
      "Write(*.env*)",
      "Write(*secret*)",
      "Write(*credential*)",
      "Write(*password*)",
      "Write(*.pem)",
      "Write(*.key)",
      "Write(*.p12)",
      "Write(*token*)",
      "Write(~/.ssh/*)",
      "Write(~/.aws/*)",
      "Write(~/.config/gcloud/*)"
    ]
  }
}
```

### Read-Only for Configs

```json
{
  "permissions": {
    "deny": [
      "Write(*.json)",
      "Write(*.yaml)",
      "Write(*.yml)",
      "Write(*.toml)"
    ]
  }
}
```

---

## Enterprise Scope

For organization-wide enforcement:

```json
{
  "mcpServers": {
    "approved-server": {
      "type": "http",
      "url": "https://internal.company.com/mcp/"
    }
  },
  "permissions": {
    "deny": [
      "Bash(npm install:*)",
      "Bash(pip install:*)"
    ]
  }
}
```

Users cannot override enterprise denials.

---

## Code Review Mode

Maximum restriction for reviewing untrusted code:

```json
{
  "permissions": {
    "allow": [
      "Read",
      "Glob",
      "Grep"
    ],
    "deny": [
      "Bash(*)",
      "Write(*)"
    ]
  }
}
```

---

## Security Checklist

Before working with sensitive code:

- [ ] MCP servers limited or disabled
- [ ] Network commands blocked
- [ ] Write permissions restricted
- [ ] Audit logging enabled
- [ ] No secrets in CLAUDE.md
- [ ] .env files protected

---

## Incident Response

If Claude executes unexpected commands:

1. **Stop the session**: `Ctrl+C`
2. **Check audit log**: Review recent commands
3. **Assess impact**: What was accessed/modified?
4. **Revoke credentials**: Rotate any exposed secrets
5. **Update permissions**: Add to deny list

---

## See Also

- [Minimal Settings](Examples-Settings-Minimal) - Basic setup
- [Team Settings](Examples-Settings-Team) - Collaborative setup
- [Permissions Guide](Configuration-Permissions) - Full documentation
