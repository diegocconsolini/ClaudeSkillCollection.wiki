# Getting Started

Welcome to Claude Code! Get up and running in minutes.

---

## Quick Links

| Topic | Description |
|-------|-------------|
| [Installation](Getting-Started-Installation) | Install Claude Code |
| [First Session](Getting-Started-First-Session) | Your first experience |
| [Quick Reference](Getting-Started-Quick-Reference) | Commands cheat sheet |

---

## What is Claude Code?

Claude Code is Anthropic's official CLI for Claude. It's designed for software engineering tasks:

- Code writing and editing
- Debugging and troubleshooting
- Code review and analysis
- Project exploration
- Documentation

---

## Prerequisites

- Node.js 18+
- npm or yarn
- Terminal access
- Anthropic account

---

## Installation Overview

```bash
# Install globally
npm install -g @anthropic-ai/claude-code

# Start your first session
claude
```

See [Installation](Getting-Started-Installation) for detailed instructions.

---

## First Steps

### 1. Install

```bash
npm install -g @anthropic-ai/claude-code
```

### 2. Authenticate

```bash
claude auth
# Follow browser prompts
```

### 3. Navigate to Project

```bash
cd /path/to/your/project
```

### 4. Start Claude

```bash
claude
```

### 5. Ask Something

```
> Help me understand this codebase
```

---

## Key Concepts

### CLAUDE.md

A markdown file with project instructions:

```markdown
# MyProject

## Commands
npm run dev    # Start dev server
npm test       # Run tests

## Structure
src/           # Source code
tests/         # Test files
```

See [CLAUDE.md Guide](Configuration-CLAUDE-md).

### MCP Servers

External tools and data sources:

```bash
# Add GitHub integration
claude mcp add github https://api.githubcopilot.com/mcp/
```

See [MCP Configuration](MCP-Configuration).

### Subagents

Specialized agents for specific tasks:

```
Use the Explore agent to understand this codebase
```

See [Subagent Delegation](Context-Subagent-Delegation).

---

## Common First Tasks

### Explore Codebase

```
What does this project do?
Give me an overview of the architecture.
```

### Fix a Bug

```
I'm getting this error: [paste error]
Help me fix it.
```

### Add a Feature

```
Add a logout button to the navbar.
```

### Review Code

```
Review the changes in the last commit.
```

---

## Getting Help

### In-Session

```
/help
```

### This Wiki

Browse the sidebar for all topics.

### Community

Report issues at [github.com/anthropics/claude-code](https://github.com/anthropics/claude-code/issues).

---

## Next Steps

1. Read [First Session](Getting-Started-First-Session)
2. Create a [CLAUDE.md](Configuration-CLAUDE-md) for your project
3. Explore [Examples](Examples) for your use case

---

## See Also

- [Installation](Getting-Started-Installation) - Detailed setup
- [First Session](Getting-Started-First-Session) - Walkthrough
- [Quick Reference](Getting-Started-Quick-Reference) - Commands
- [Home](Home) - Wiki home
