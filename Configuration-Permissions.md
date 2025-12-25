# Permissions Configuration

Control what Claude Code can do in your project.

---

## Permission Types

| Type | Description | Example |
|------|-------------|---------|
| `Bash(pattern)` | Shell commands | `Bash(npm run *)` |
| `Read(pattern)` | File reading | `Read(src/**)` |
| `Write(pattern)` | File creation | `Write(src/**)` |
| `Edit(pattern)` | File modification | `Edit(src/**)` |

---

## Pattern Syntax

| Pattern | Matches |
|---------|---------|
| `*` | Any single path segment |
| `**` | Any path (recursive) |
| `src/**` | Everything in src/ |
| `*.ts` | All .ts files in current dir |
| `**/*.ts` | All .ts files anywhere |
| `{src,lib}/**` | Multiple directories |

---

## Allow Patterns

### Common Allow Rules

```json
{
  "permissions": {
    "allow": [
      "Bash(npm run *)",        // NPM scripts
      "Bash(npm test)",         // Specific command
      "Bash(npm install *)",    // Package installation
      "Bash(git *)",            // All git commands
      "Bash(docker-compose *)", // Docker commands
      "Bash(make *)",           // Makefile targets
      "Read(**)",               // Read all files
      "Write(src/**)",          // Write to src/
      "Edit(src/**)",           // Edit in src/
      "Write(tests/**)",        // Write tests
      "Edit(tests/**)"          // Edit tests
    ]
  }
}
```

### Language-Specific

**JavaScript/TypeScript:**
```json
{
  "permissions": {
    "allow": [
      "Bash(npm *)",
      "Bash(npx *)",
      "Bash(yarn *)",
      "Bash(pnpm *)",
      "Bash(node *)",
      "Bash(tsc *)"
    ]
  }
}
```

**Python:**
```json
{
  "permissions": {
    "allow": [
      "Bash(python *)",
      "Bash(python3 *)",
      "Bash(pip *)",
      "Bash(pip3 *)",
      "Bash(pytest *)",
      "Bash(poetry *)",
      "Bash(uv *)"
    ]
  }
}
```

**Go:**
```json
{
  "permissions": {
    "allow": [
      "Bash(go *)",
      "Bash(go run *)",
      "Bash(go test *)",
      "Bash(go build *)"
    ]
  }
}
```

---

## Deny Patterns

### Common Deny Rules

```json
{
  "permissions": {
    "deny": [
      "Bash(rm -rf *)",         // Destructive deletion
      "Bash(sudo *)",           // Elevated privileges
      "Bash(chmod 777 *)",      // Insecure permissions
      "Write(.env*)",           // Environment files
      "Write(*.key)",           // Key files
      "Write(*.pem)",           // Certificates
      "Read(~/.ssh/*)",         // SSH keys
      "Read(~/.aws/*)",         // AWS credentials
      "Read(~/.gnupg/*)",       // GPG keys
      "Write(node_modules/**)", // Dependencies
      "Write(vendor/**)"        // Vendor directory
    ]
  }
}
```

### Network Security

```json
{
  "permissions": {
    "deny": [
      "Bash(curl *)",           // HTTP requests
      "Bash(wget *)",           // Downloads
      "Bash(nc *)",             // Netcat
      "Bash(ssh *)",            // SSH connections
      "Bash(scp *)"             // Secure copy
    ]
  }
}
```

### System Protection

```json
{
  "permissions": {
    "deny": [
      "Bash(shutdown *)",
      "Bash(reboot *)",
      "Bash(systemctl *)",
      "Bash(service *)",
      "Write(/etc/**)",
      "Write(/var/**)"
    ]
  }
}
```

---

## Precedence Rules

1. **Deny takes precedence over Allow**
2. More specific patterns override general ones
3. Personal settings override project settings

**Example:**
```json
{
  "permissions": {
    "allow": ["Bash(rm *)"],      // Allow rm commands
    "deny": ["Bash(rm -rf *)"]    // But deny rm -rf specifically
  }
}
```

---

## Common Configurations

### Development (Permissive)

```json
{
  "permissions": {
    "allow": [
      "Bash(*)",
      "Read(**)",
      "Write(**)",
      "Edit(**)"
    ],
    "deny": [
      "Bash(rm -rf /)",
      "Write(.env.production)"
    ]
  }
}
```

### Production-Safe

```json
{
  "permissions": {
    "allow": [
      "Bash(npm run build)",
      "Bash(npm run test)",
      "Read(**)"
    ],
    "deny": [
      "Write(**)",
      "Edit(**)",
      "Bash(npm install *)"
    ]
  }
}
```

### Read-Only Analysis

```json
{
  "permissions": {
    "allow": [
      "Read(**)"
    ],
    "deny": [
      "Write(**)",
      "Edit(**)",
      "Bash(*)"
    ]
  }
}
```

---

## Troubleshooting

**Permission denied errors:**
1. Check your settings.json for deny rules
2. Add specific allow rule for the operation
3. Check personal settings.local.json for overrides

**Commands not running:**
```json
{
  "permissions": {
    "allow": ["Bash(your-command *)"]
  }
}
```

---

## See Also

- [Settings](Configuration-Settings) - Full settings reference
- [Settings Examples](Examples-Settings-Security) - Security-focused config
