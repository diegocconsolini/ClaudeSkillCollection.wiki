# Memory Architecture

Claude Code uses a 5-level memory system that **merges** all CLAUDE.md files found (not override).

---

## Priority Levels

| Priority | Location | Scope | Behavior |
|----------|----------|-------|----------|
| 1 (highest) | Enterprise policy | Organization-wide | Cannot be overridden |
| 2 | `./CLAUDE.md` | Project (team-shared) | Committed to git |
| 3 | `./.claude/rules/*.md` | Modular rules | Path-specific possible |
| 4 | `./CLAUDE.local.md` | Personal project | Gitignored |
| 5 (lowest) | `~/.claude/CLAUDE.md` | Global personal | All your projects |

---

## Platform-Specific Paths

### Enterprise Policy (Priority 1)

| Platform | Path |
|----------|------|
| **macOS** | `/Library/Application Support/ClaudeCode/CLAUDE.md` |
| **Linux/WSL2** | `/etc/claude-code/CLAUDE.md` |
| **Windows Native** | `C:\Program Files\ClaudeCode\CLAUDE.md` |

### Global Personal (Priority 5)

| Platform | Path |
|----------|------|
| **macOS** | `~/.claude/CLAUDE.md` |
| **Linux/WSL2** | `~/.claude/CLAUDE.md` |
| **Windows Native** | `%USERPROFILE%\.claude\CLAUDE.md` |

---

## Project-Level Files

```
your-project/
├── CLAUDE.md                 # Priority 2: Team-shared
├── CLAUDE.local.md           # Priority 4: Personal (gitignored)
└── .claude/
    ├── settings.json         # Project settings
    ├── settings.local.json   # Personal settings (gitignored)
    └── rules/                # Priority 3: Modular rules
        ├── code-style.md
        ├── testing.md
        └── frontend/
            └── react.md
```

---

## How Merging Works

1. Claude Code reads all memory files from all levels
2. Files are **concatenated** in priority order (highest first)
3. More specific/local files take precedence for conflicts
4. All content is loaded into context at session start

**Example:**
- Enterprise policy defines security requirements
- Project CLAUDE.md defines coding standards
- Local CLAUDE.local.md defines personal preferences
- All three are combined in the session

---

## When to Use Each Level

| Level | Use When |
|-------|----------|
| **Enterprise** | IT deploys org-wide policies, compliance requirements |
| **Project** | Team standards, architecture decisions, coding conventions |
| **Rules** | Complex projects needing path-specific or modular rules |
| **Local** | Personal project preferences, local environment settings |
| **Global** | Preferences that apply to ALL your projects |

---

## Checking Your Setup

```bash
# View what's loaded
/memory

# Check file exists
ls -la ./CLAUDE.md
ls -la ~/.claude/CLAUDE.md

# Check enterprise path (Linux/WSL2)
ls -la /etc/claude-code/CLAUDE.md
```

---

## Context Impact

| Source | Impact |
|--------|--------|
| Single CLAUDE.md | Low (~1-2K tokens) |
| Multiple files | Same (all merged) |
| Path-specific rules | **Lower** - only loads for matching files |

**Tip:** Path-specific rules in `.claude/rules/` can reduce context by only loading rules relevant to the files you're working with.

---

## See Also

- [CLAUDE.md](Configuration-CLAUDE-md) - Main configuration guide
- [Settings](Configuration-Settings) - settings.json configuration
- [File Locations](Reference-File-Locations) - All paths by platform
