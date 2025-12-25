# Glossary

Terms and concepts used in Claude Code documentation.

---

## A

### Agent
A specialized AI assistant within Claude Code that handles specific tasks. Examples: Explore agent, Plan agent, code-reviewer.

---

## C

### CLAUDE.md
A markdown file containing project-specific instructions that Claude Code reads automatically. See [CLAUDE.md Guide](Configuration-CLAUDE-md).

### Context
The combined information Claude holds during a session, including conversation history, file contents, and MCP outputs. Limited by token capacity.

### Context Window
The maximum amount of text Claude can process at once. Consuming less context improves performance.

---

## E

### Enterprise Scope
Organization-wide configuration deployed by administrators. Cannot be overridden by users.

---

## H

### HTTP Transport
MCP server communication via HTTP requests. Used for cloud services like GitHub, Sentry.

---

## L

### Local Scope
MCP configuration private to you, for the current project only. Default scope.

---

## M

### MCP (Model Context Protocol)
A protocol for connecting Claude Code to external tools and data sources. See [MCP Configuration](MCP-Configuration).

### Memory
Project instructions and context stored in CLAUDE.md files. Multiple memory files are merged.

### Memory Architecture
The 5-level priority system for CLAUDE.md files. See [Memory Architecture](Configuration-Memory-Architecture).

---

## P

### Permissions
Rules controlling what Claude Code can do. Defined in settings.json. See [Permissions](Configuration-Permissions).

### Plugin
A packaged collection of commands, agents, and/or MCP servers. Can be installed and shared.

### Project Scope
MCP configuration shared with team via `.mcp.json` (committed to git).

---

## S

### Scope
The level at which configuration applies: Local, Project, User, or Enterprise.

### Settings
Configuration in settings.json controlling Claude Code behavior. See [Settings](Configuration-Settings).

### Stdio Transport
MCP server communication via standard input/output. Used for local tools and scripts.

### Subagent
A child agent spawned to handle specific tasks in isolated context.

---

## T

### Token
Unit of text processing. Roughly 4 characters = 1 token. Limits apply to context and MCP output.

### Transport
The communication method for MCP servers: HTTP, Stdio, or SSE (deprecated).

---

## U

### User Scope
MCP configuration that applies to you across all projects.

---

## W

### Wiki
This documentation system. Located at the [GitHub Wiki](https://github.com/diegocconsolini/ClaudeSkillCollection/wiki).

---

## Common Abbreviations

| Abbreviation | Meaning |
|--------------|---------|
| CLI | Command Line Interface |
| MCP | Model Context Protocol |
| SSE | Server-Sent Events (deprecated) |
| WSL2 | Windows Subsystem for Linux 2 |
| OAuth | Open Authorization |
| API | Application Programming Interface |
| JSON | JavaScript Object Notation |
| YAML | YAML Ain't Markup Language |

---

## See Also

- [Home](Home) - Wiki home
- [Commands](Reference-Commands) - All commands
- [File Locations](Reference-File-Locations) - All paths
