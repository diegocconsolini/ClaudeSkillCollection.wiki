# File Locations by Platform

Complete reference for all Claude Code file paths across platforms.

---

## Project Files (All Platforms)

```
your-project/
├── CLAUDE.md                 # Project instructions (Priority 2)
├── CLAUDE.local.md           # Personal overrides (Priority 4, gitignored)
├── .mcp.json                 # Project MCP servers
└── .claude/
    ├── settings.json         # Project settings
    ├── settings.local.json   # Personal settings (gitignored)
    └── rules/                # Modular rules (Priority 3)
        └── *.md
```

---

## Global Paths by Platform

### Memory Files

| File | macOS | Linux/WSL2 | Windows Native |
|------|-------|------------|----------------|
| **Global Memory** | `~/.claude/CLAUDE.md` | `~/.claude/CLAUDE.md` | `%USERPROFILE%\.claude\CLAUDE.md` |
| **Enterprise Memory** | `/Library/Application Support/ClaudeCode/CLAUDE.md` | `/etc/claude-code/CLAUDE.md` | `C:\Program Files\ClaudeCode\CLAUDE.md` |

### Configuration Files

| File | macOS | Linux/WSL2 | Windows Native |
|------|-------|------------|----------------|
| **Global Settings** | `~/.claude/settings.json` | `~/.claude/settings.json` | `%USERPROFILE%\.claude\settings.json` |
| **User MCP Config** | `~/.claude.json` | `~/.claude.json` | `%USERPROFILE%\.claude.json` |
| **Enterprise MCP** | `/Library/Application Support/ClaudeCode/managed-mcp.json` | `/etc/claude-code/managed-mcp.json` | `C:\Program Files\ClaudeCode\managed-mcp.json` |

### Other Directories

| Directory | macOS | Linux/WSL2 | Windows Native |
|-----------|-------|------------|----------------|
| **Cache** | `~/.claude/` | `~/.claude/` | `%USERPROFILE%\.claude\` |
| **Plugins** | `~/.claude/plugins/` | `~/.claude/plugins/` | `%USERPROFILE%\.claude\plugins\` |
| **Skills** | `~/.claude/skills/` | `~/.claude/skills/` | `%USERPROFILE%\.claude\skills\` |
| **History** | `~/.claude/history.jsonl` | `~/.claude/history.jsonl` | `%USERPROFILE%\.claude\history.jsonl` |

---

## Priority Order Summary

| Priority | File | Scope |
|----------|------|-------|
| 1 (highest) | Enterprise CLAUDE.md | Organization-wide |
| 2 | `./CLAUDE.md` | Project (team) |
| 3 | `./.claude/rules/*.md` | Project (modular) |
| 4 | `./CLAUDE.local.md` | Project (personal) |
| 5 (lowest) | `~/.claude/CLAUDE.md` | Global (personal) |

---

## Windows Path Syntax

### CMD

```cmd
REM View global settings
type %USERPROFILE%\.claude\settings.json

REM Set environment variable
set MCP_TIMEOUT=15000
claude
```

### PowerShell

```powershell
# View global settings
Get-Content $env:USERPROFILE\.claude\settings.json

# Set environment variable
$env:MCP_TIMEOUT = "15000"
claude
```

---

## Checking Your Setup

### macOS / Linux / WSL2

```bash
# Check project files
ls -la ./CLAUDE.md
ls -la ./.mcp.json
ls -la ./.claude/

# Check global files
ls -la ~/.claude/CLAUDE.md
ls -la ~/.claude/settings.json
ls -la ~/.claude.json

# Check enterprise (requires sudo)
ls -la /etc/claude-code/CLAUDE.md
```

### Windows Native (PowerShell)

```powershell
# Check project files
Test-Path .\CLAUDE.md
Test-Path .\.mcp.json

# Check global files
Test-Path $env:USERPROFILE\.claude\CLAUDE.md
Test-Path $env:USERPROFILE\.claude\settings.json
```

---

## Gitignore Recommendations

Add to your `.gitignore`:

```gitignore
# Claude Code personal files
CLAUDE.local.md
.claude/settings.local.json

# Environment files with secrets
.env
.env.local
```

---

## See Also

- [Memory Architecture](Configuration-Memory-Architecture) - Priority system
- [Settings](Configuration-Settings) - settings.json details
- [MCP Configuration](MCP-Configuration) - .mcp.json format
- [Platform Guides](Platform-macOS) - Platform-specific details
