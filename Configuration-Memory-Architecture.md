# Memory Architecture

Claude Code has two memory systems: **manual memory** (CLAUDE.md files and rules you write) and **auto-memory** (learnings Claude saves automatically). Both are merged and loaded into every session.

---

## Manual Memory: CLAUDE.md & Rules

### Priority Levels

All CLAUDE.md files are **merged** (not overridden). More specific files take precedence for conflicts.

| Priority | Location | Scope | Behavior |
|----------|----------|-------|----------|
| 1 (highest) | Enterprise policy | Organization-wide | Cannot be excluded |
| 2 | `./CLAUDE.md` or `./.claude/CLAUDE.md` | Project (team-shared) | Committed to git |
| 2 (same) | `./.claude/rules/*.md` (no `paths:`) | Modular rules | Loaded at session start |
| 3 | `./CLAUDE.local.md` | Personal project | Gitignored |
| 4 (lowest) | `~/.claude/CLAUDE.md` | Global personal | All your projects |
| 4 (same) | `~/.claude/rules/*.md` | Global personal rules | All your projects |

**Notes:**
- Rules **without** `paths:` frontmatter load at the same priority as `.claude/CLAUDE.md`
- Rules **with** `paths:` frontmatter only load when Claude reads matching files (saves context)
- User-level rules (`~/.claude/rules/`) load before project rules — project rules take priority
- CLAUDE.md can be stored at either `./CLAUDE.md` or `./.claude/CLAUDE.md` (not both)

### Platform-Specific Paths

#### Enterprise Policy (Priority 1)

| Platform | Path |
|----------|------|
| **macOS** | `/Library/Application Support/ClaudeCode/CLAUDE.md` |
| **Linux/WSL2** | `/etc/claude-code/CLAUDE.md` |
| **Windows** | `C:\Program Files\ClaudeCode\CLAUDE.md` |

#### Global Personal (Priority 4)

| Platform | Path |
|----------|------|
| **macOS** | `~/.claude/CLAUDE.md` and `~/.claude/rules/*.md` |
| **Linux/WSL2** | `~/.claude/CLAUDE.md` and `~/.claude/rules/*.md` |
| **Windows** | `%USERPROFILE%\.claude\CLAUDE.md` and `%USERPROFILE%\.claude\rules\*.md` |

### Project-Level Files

```
your-project/
├── CLAUDE.md                 # Priority 2: Team-shared
├── CLAUDE.local.md           # Priority 3: Personal (gitignored)
└── .claude/
    ├── CLAUDE.md             # Alternative to root CLAUDE.md (same priority)
    ├── settings.json         # Project settings
    ├── settings.local.json   # Personal settings (gitignored)
    └── rules/                # Priority 2: Modular rules
        ├── code-style.md
        ├── testing.md
        └── frontend/
            └── react.md     # Subdirectories supported (recursive)
```

---

## Auto-Memory

Auto-memory is a system where Claude **automatically learns and saves notes** across sessions. You don't write these — Claude does.

### How It Works

1. Claude observes patterns during your session (build commands, preferences, debugging insights)
2. When Claude determines something would be useful in future sessions, it saves a note
3. Notes are stored in `MEMORY.md` and optional topic files
4. `MEMORY.md` is loaded into every session (first 200 lines)
5. Topic files are read on demand when Claude needs them

### Where It's Stored

```
~/.claude/projects/<project-path>/memory/
├── MEMORY.md              # Index file — first 200 lines loaded every session
├── debugging.md           # Detailed debugging patterns (loaded on demand)
├── api-conventions.md     # API design decisions (loaded on demand)
├── patterns.md            # Code patterns (loaded on demand)
└── ...                    # Any other topic files Claude creates
```

**Key details:**
- `<project-path>` is derived from your git repository root
- All worktrees and subdirectories in the same repo share one auto-memory directory
- Auto-memory is **machine-local only** — not shared, not in git
- Only the first **200 lines** of `MEMORY.md` load at session start (rest is truncated)
- Topic files are NOT loaded at startup — Claude reads them on demand

### What Gets Saved

| Category | Examples |
|----------|----------|
| Build commands | `npm run dev` starts on port 3000, `cargo test` needs nightly |
| Debugging insights | "Prisma errors usually mean schema out of sync" |
| Code style preferences | "User prefers async/await over .then()" |
| Architecture notes | "Auth uses JWT with refresh tokens in httpOnly cookies" |
| Workflow habits | "User always wants tests run before committing" |

### MEMORY.md vs CLAUDE.md

| | CLAUDE.md | MEMORY.md (Auto-Memory) |
|--|-----------|------------------------|
| **Who writes it** | You | Claude |
| **What it contains** | Instructions and rules | Learnings and patterns |
| **Loaded at startup** | In full | First 200 lines only |
| **Version controlled** | Yes (committed to git) | No (machine-local) |
| **Scope** | Project, user, or org | Per git repository |
| **Purpose** | Enforce standards | Accumulate knowledge |

### Managing Auto-Memory

**Enable/disable:**

```bash
# Method 1: Interactive toggle
/memory

# Method 2: In settings.json or settings.local.json
{
  "autoMemoryEnabled": false
}

# Method 3: Environment variable
CLAUDE_CODE_DISABLE_AUTO_MEMORY=1
```

Auto-memory is **ON by default**.

**View and edit:**
- `/memory` command — lists all loaded files, toggles auto-memory, opens memory folder
- Memory files are plain markdown — edit or delete them anytime
- Claude will see your edits in the next session

---

## How Merging Works

1. Claude Code discovers all memory files from all levels
2. Manual memory (CLAUDE.md, rules) is merged — higher-priority files take precedence for conflicts
3. Auto-memory (`MEMORY.md` first 200 lines) is added to context
4. Path-specific rules load later, only when Claude reads matching files

**All content coexists in the session** — nothing is overridden unless there's a direct conflict.

---

## When to Use Each Level

| Level | Use When | Example |
|-------|----------|---------|
| **Enterprise** | IT deploys org-wide policies | Security requirements, compliance rules |
| **Project CLAUDE.md** | Team standards for this repo | Coding conventions, architecture decisions |
| **Project rules** | Modular or path-specific rules | React rules for `src/components/**` |
| **Local** | Personal project preferences | Local DB URL, verbose mode |
| **Global** | Preferences for all your projects | "Never guess", "always run tests" |
| **Auto-memory** | Let Claude learn from experience | Build commands, debugging patterns |

---

## Checking Your Setup

```bash
# View all loaded memory files and toggle auto-memory
/memory

# Generate a starter CLAUDE.md from your codebase
/init

# Check file locations
ls -la ./CLAUDE.md
ls -la ./.claude/CLAUDE.md
ls -la ./.claude/rules/
ls -la ~/.claude/CLAUDE.md
ls -la ~/.claude/rules/

# Check auto-memory location
ls -la ~/.claude/projects/

# Check enterprise path (Linux/WSL2)
ls -la /etc/claude-code/CLAUDE.md
```

---

## Monorepo Support

In monorepos, use `claudeMdExcludes` in `.claude/settings.local.json` to skip irrelevant CLAUDE.md files:

```json
{
  "claudeMdExcludes": [
    "packages/legacy/**",
    "apps/deprecated-app/CLAUDE.md"
  ]
}
```

---

## Context Impact

| Source | Context Behavior |
|--------|-----------------|
| CLAUDE.md files | Loaded in full at session start |
| Rules without `paths:` | Loaded in full at session start |
| Rules with `paths:` | Loaded only when matching files are read |
| Auto-memory (MEMORY.md) | First 200 lines at session start |
| Auto-memory (topic files) | Loaded on demand |

**Tip:** Path-specific rules reduce context by only loading when relevant. Keep CLAUDE.md under 200 lines for best adherence.

---

## See Also

- [CLAUDE.md](Configuration-CLAUDE-md) — Main configuration guide
- [Settings](Configuration-Settings) — settings.json configuration
- [File Locations](Reference-File-Locations) — All paths by platform
