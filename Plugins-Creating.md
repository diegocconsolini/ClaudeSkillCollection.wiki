# Creating Plugins

Build your own Claude Code plugins.

---

## Minimum Structure

```
my-plugin/
├── .claude-plugin/
│   └── plugin.json
└── agents/
    └── my-agent.md
```

---

## Step 1: Plugin Manifest

Create `.claude-plugin/plugin.json`:

```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "description": "What this plugin does",
  "author": {
    "name": "Your Name",
    "email": "you@example.com"
  },
  "agents": ["./agents/my-agent.md"]
}
```

### Required Fields

| Field | Description |
|-------|-------------|
| `name` | Unique identifier (lowercase, hyphens ok) |
| `version` | Semantic version (X.Y.Z) |
| `description` | Brief description |

### Optional Fields

| Field | Description |
|-------|-------------|
| `author` | Author information |
| `license` | License type |
| `agents` | Array of agent file paths |
| `skills` | Array of skill definitions |
| `mcpServers` | MCP server configurations |

---

## Step 2: Create an Agent

Create `agents/my-agent.md`:

```markdown
---
name: my-agent
description: What this agent does
trigger: When to use this agent
tools: [Read, Write, Glob, Grep, Bash]
---

# My Agent Instructions

## Purpose
Describe what this agent specializes in.

## Approach
1. First, analyze the request
2. Then, gather information
3. Finally, provide solution

## Guidelines
- Be specific
- Follow best practices
- Provide examples

## Output Format
Describe expected output structure.
```

---

## Step 3: Test Locally

```bash
# Link plugin for development
/plugin link ./my-plugin

# Test agent
Use my-agent to analyze this file

# Check for errors
/plugin status my-plugin
```

---

## Adding Skills

Create `skills/my-skill.md`:

```markdown
---
name: my-skill
description: Quick action
invocation: /my-skill [argument]
---

When /my-skill is invoked:

1. Take the argument as input
2. Perform the action
3. Return results
```

Update manifest:

```json
{
  "skills": ["./skills/my-skill.md"]
}
```

---

## Adding Reference Data

Create `references/data.yaml`:

```yaml
patterns:
  - name: singleton
    description: Single instance pattern
    example: |
      class Singleton:
          _instance = None
          def __new__(cls):
              if cls._instance is None:
                  cls._instance = super().__new__(cls)
              return cls._instance
```

Reference in agent:

```markdown
## Reference Data
Use patterns from references/data.yaml when suggesting solutions.
```

---

## Including MCP Servers

Add to manifest:

```json
{
  "name": "database-tools",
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

## Full Example

Complete plugin structure:

```
security-reviewer/
├── .claude-plugin/
│   └── plugin.json
├── agents/
│   ├── security-scanner.md
│   └── vulnerability-reporter.md
├── skills/
│   ├── scan.md
│   └── report.md
├── references/
│   ├── owasp-top-10.yaml
│   └── security-patterns.yaml
├── scripts/
│   └── setup.sh
└── README.md
```

### plugin.json

```json
{
  "name": "security-reviewer",
  "version": "1.0.0",
  "description": "Security analysis and reporting",
  "author": {
    "name": "Security Team"
  },
  "license": "MIT",
  "agents": [
    "./agents/security-scanner.md",
    "./agents/vulnerability-reporter.md"
  ],
  "skills": [
    "./skills/scan.md",
    "./skills/report.md"
  ]
}
```

### agents/security-scanner.md

```markdown
---
name: security-scanner
description: Scans code for security vulnerabilities
trigger: When security analysis is needed
tools: [Read, Grep, Glob]
---

# Security Scanner

## Purpose
Analyze code for common security vulnerabilities.

## Checks
1. SQL Injection
2. XSS vulnerabilities
3. Authentication issues
4. Authorization bypasses
5. Sensitive data exposure

## Process
1. Scan for dangerous patterns
2. Check input validation
3. Review authentication flow
4. Assess authorization rules
5. Look for hardcoded secrets

## Output
- List of findings
- Severity ratings
- Remediation suggestions
```

---

## Publishing

### To Marketplace

1. Create GitHub repository
2. Add to marketplace registry
3. Tag releases

### Share Directly

```bash
# Package as zip
zip -r my-plugin.zip my-plugin/

# Share the zip file
```

---

## Best Practices

### Naming

```
# ✅ Good names
code-reviewer
security-scanner
data-analyzer

# ❌ Bad names
my_plugin
Plugin1
testPlugin
```

### Versioning

Follow semantic versioning:
- `1.0.0` → Initial release
- `1.0.1` → Bug fix
- `1.1.0` → New feature
- `2.0.0` → Breaking change

### Documentation

Include README.md:

```markdown
# My Plugin

## Installation
/plugin install ./my-plugin

## Usage
Use my-agent to [task]

## Configuration
Required environment variables:
- VAR_NAME: Description
```

---

## Troubleshooting Development

### Plugin Not Loading

```bash
# Check manifest syntax
cat .claude-plugin/plugin.json | jq .

# Verify agent paths
ls -la agents/
```

### Agent Not Available

```bash
# Check agent frontmatter
head -20 agents/my-agent.md

# Verify YAML is valid
```

### Skill Not Working

```bash
# Check skill registration
/plugin status my-plugin
```

---

## See Also

- [Plugins Overview](Plugins) - Plugin basics
- [Lifecycle](Plugins-Lifecycle) - How plugins load
- [Troubleshooting](Troubleshooting-Plugins) - Fix issues
