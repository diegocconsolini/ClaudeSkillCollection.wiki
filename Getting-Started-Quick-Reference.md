# Quick Reference

Essential commands and patterns for daily use.

---

## Session Commands

| Command | Action |
|---------|--------|
| `claude` | Start new session |
| `/quit` or `/q` | End session |
| `/help` | Show help |
| `/status` | Show session status |
| `/clear` | Clear conversation |
| `/compact` | Compress context |

---

## Common Tasks

### Explore

```
What is this project?
Show me the project structure
Where is [feature] implemented?
```

### Read

```
Show me [file path]
Read lines 50-100 of [file]
What does [function name] do?
```

### Edit

```
Fix the bug in [file]
Add [feature] to [component]
Refactor [function] to be more readable
```

### Search

```
Find all files that use [pattern]
Where is [class/function] defined?
Search for [string] in the codebase
```

### Run

```
Run the tests
Build the project
Start the dev server
```

---

## Subagents

| Agent | Use For |
|-------|---------|
| `Explore` | Codebase discovery |
| `code-reviewer` | Code review |
| `code-analyzer` | Security/bug analysis |
| `debugger` | Debugging |
| `test-runner` | Test execution |

Usage:
```
Use the Explore agent to find all API endpoints
```

---

## MCP Commands

```bash
claude mcp list              # List servers
claude mcp add [name] [url]  # Add server
claude mcp remove [name]     # Remove server
claude mcp enable [name]     # Enable server
claude mcp disable [name]    # Disable server
```

---

## Plugin Commands

```bash
/plugin list                 # List installed
/plugin install [name]       # Install plugin
/plugin remove [name]        # Remove plugin
/plugin enable [name]        # Enable plugin
/plugin disable [name]       # Disable plugin
```

---

## CLAUDE.md Template

Create at project root:

```markdown
# ProjectName

Brief description.

## Commands
npm run dev      # Development
npm run build    # Production build
npm test         # Run tests

## Structure
src/             # Source code
tests/           # Tests
docs/            # Documentation

## Conventions
- Use TypeScript
- Test all new code
- Follow ESLint rules
```

---

## File Locations

| File | Location |
|------|----------|
| User CLAUDE.md | `~/.claude/CLAUDE.md` |
| Project CLAUDE.md | `./CLAUDE.md` |
| User settings | `~/.claude/settings.json` |
| Project settings | `.claude/settings.json` |
| MCP config | `.mcp.json` |

---

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Ctrl+C` | Cancel current operation |
| `Ctrl+D` | End input/exit |
| `Up/Down` | Command history |
| `Tab` | Autocomplete (if available) |

---

## Best Practices

### Do

- Start focused sessions
- Use subagents for exploration
- Keep CLAUDE.md concise
- Provide context with questions

### Don't

- Run endless sessions
- Paste huge files directly
- Skip reviewing changes
- Ignore error messages

---

## Common Patterns

### Debug an Error

```
I'm getting this error:
[paste error]

Help me understand and fix it.
```

### Add a Feature

```
Add [feature] to [location].
Include tests.
```

### Review Code

```
Review [file or PR] for:
- Security issues
- Performance problems
- Best practices
```

### Refactor

```
Refactor [code] to:
- Be more readable
- Follow [pattern]
- Use [approach]
```

---

## Getting Help

```
/help                  # In-session help
claude --help          # CLI help
```

Wiki: [Home](Home)
Issues: [github.com/anthropics/claude-code](https://github.com/anthropics/claude-code/issues)

---

## See Also

- [Commands Reference](Reference-Commands) - All commands
- [Environment Variables](Reference-Environment-Variables) - Configuration
- [File Locations](Reference-File-Locations) - All paths
- [Examples](Examples) - Real-world examples
