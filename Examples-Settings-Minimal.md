# Settings - Minimal Configuration

Bare minimum settings for personal use.

---

## settings.json

Location: `~/.claude/settings.json`

```json
{
  "permissions": {
    "allow": [
      "Bash(npm run:*)",
      "Bash(git:*)"
    ]
  }
}
```

---

## What This Does

| Setting | Effect |
|---------|--------|
| `Bash(npm run:*)` | Allow any npm script without prompting |
| `Bash(git:*)` | Allow git commands without prompting |

Everything else requires approval.

---

## When to Use

- Personal projects
- Quick prototypes
- Learning/exploring
- Solo development

---

## Expanding Gradually

Add permissions as you need them:

### Add Test Commands

```json
{
  "permissions": {
    "allow": [
      "Bash(npm run:*)",
      "Bash(npm test:*)",
      "Bash(git:*)"
    ]
  }
}
```

### Add Docker

```json
{
  "permissions": {
    "allow": [
      "Bash(npm run:*)",
      "Bash(git:*)",
      "Bash(docker:*)",
      "Bash(docker-compose:*)"
    ]
  }
}
```

### Add Python

```json
{
  "permissions": {
    "allow": [
      "Bash(npm run:*)",
      "Bash(git:*)",
      "Bash(python:*)",
      "Bash(pip:*)",
      "Bash(pytest:*)"
    ]
  }
}
```

---

## No Settings at All

If you have no `settings.json`:
- Every bash command requires approval
- File writes require approval
- This is the safest default

---

## Creating the File

```bash
# Create directory if needed
mkdir -p ~/.claude

# Create minimal settings
cat > ~/.claude/settings.json << 'EOF'
{
  "permissions": {
    "allow": [
      "Bash(npm run:*)",
      "Bash(git:*)"
    ]
  }
}
EOF
```

---

## See Also

- [Team Settings](Examples-Settings-Team) - Team configuration
- [Security Settings](Examples-Settings-Security) - Restrictive setup
- [Settings Guide](Configuration-Settings) - Full documentation
