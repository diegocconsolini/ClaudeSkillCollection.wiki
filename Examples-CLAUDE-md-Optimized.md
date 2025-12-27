# CLAUDE.md - Optimized Structure

A context-efficient setup using global + project split.

---

## Overview

This structure achieved **85% context reduction** in a real project:

| Before | After |
|--------|-------|
| 35 KB auto-loaded | 5 KB auto-loaded |
| 21% context at start | 5-7% context |

---

## Global Setup (`~/.claude/`)

### `~/.claude/CLAUDE.md`

Personal preferences for all projects:

```markdown
# Global Rules

## Behavior
- Be skeptical and concise
- Criticize when wrong
- **Prefer AskUserQuestion tool** over guessing intent
- No flattery

## Session Start
If project uses GitHub: `gh issue list --state open --limit 5`

## Coding Rules
- NO partial implementations
- NO code duplication
- NO dead code
- NO over-engineering
- NO resource leaks

## Context Management
- Save findings to files before context runs low
```

### `~/.claude/rules/datetime.md`

```markdown
# DateTime

Use real system time - never guess or use placeholders.

```bash
date -u +"%Y-%m-%dT%H:%M:%SZ"
```

Format: ISO 8601 UTC (e.g., `2024-01-15T14:30:45Z`)
```

### `~/.claude/rules/github-operations.md`

```markdown
# GitHub CLI

Don't pre-check auth - just run and handle failure:
```bash
gh {command} || echo "GitHub CLI failed. Run: gh auth login"
```

## Common Commands
```bash
gh issue view {n} --json state,title,labels,body
gh issue create --title "{title}" --body-file {file}
gh issue edit {n} --add-label "{label}"
gh issue comment {n} --body-file {file}
```

## Principles
- Use `--json` for structured output
- One atomic operation per command
```

### `~/.claude/rules/standard-patterns.md`

```markdown
# Standard Patterns

## Principles
1. Fail fast - check essentials, then proceed
2. Trust the system - don't over-validate
3. Clear errors: `{What failed}: {Exact fix}`
4. Minimal output - results only, no decoration

## File Operations
- Create directories silently: `mkdir -p {dir} 2>/dev/null`
- Prefer editing existing files over creating new ones
```

---

## Project Setup (`./.claude/`)

### `./CLAUDE.md`

Project reference (stable, rarely changes):

```markdown
# ProjectName

Brief description - what it does, key tech.

**Live**: https://example.com

## Architecture
```
src/
├── api/      # Backend (port 4000)
├── web/      # Frontend (port 3000)
└── shared/   # Common types
```

## Commands
```bash
npm start      # Full startup
npm run dev    # Dev mode
npm test       # Run tests
```

## Critical Patterns
- Pattern 1 that's project-specific
- Pattern 2 that Claude needs to know

## Key Files
| File | Purpose |
|------|---------|
| src/config.ts | Configuration |
| src/api/index.ts | API entry |
```

### `./.claude/CLAUDE.md`

Session behavior (can change per sprint):

```markdown
# Project Session

## Issue Workflow
1. Read: `gh issue view {n}`
2. Work on it
3. Update: `gh issue comment {n} --body "Progress: ..."`
4. Close: `gh issue close {n}`

## Priority Order
`critical` → `high` → `medium` → `low`

## Sub-Agents
| Task | Agent |
|------|-------|
| Analyze files/logs | file-analyzer |
| Search/trace code | code-analyzer |
| Run tests | test-runner |
```

### `./.claude/rules/` (project-specific only)

Only include rules that are truly project-specific:

```markdown
# .claude/rules/testing.md

## Principles
1. No mocking - test against real services
2. Verbose output
3. One test at a time

## Cleanup
```bash
pkill -f "jest|mocha|pytest" 2>/dev/null || true
```
```

---

## Structure Summary

```
~/.claude/                     # GLOBAL (all projects)
├── CLAUDE.md                  # ~500 bytes - behavior
└── rules/
    ├── datetime.md            # ~180 bytes
    ├── github-operations.md   # ~500 bytes
    └── standard-patterns.md   # ~600 bytes

project/
├── CLAUDE.md                  # ~1.5 KB - architecture
└── .claude/
    ├── CLAUDE.md              # ~400 bytes - workflow
    └── rules/
        └── testing.md         # ~300 bytes (only if needed)
```

**Total**: ~4 KB vs typical 25-35 KB unoptimized

---

## Migration Checklist

1. **Audit current rules**: `wc -c .claude/rules/*.md`
2. **Identify global content**: Behavior, coding standards, common tools
3. **Create `~/.claude/rules/`**: Move universal rules
4. **Trim verbose files**: Reduce examples Claude doesn't need
5. **Delete unused**: Rules for tools you don't use
6. **Test**: Start new session, check context %

---

## See Also

- [CLAUDE.md Guide](Configuration-CLAUDE-md) - Complete documentation
- [Reduction Strategies](Context-Reduction-Strategies) - Strategy 11: Rules optimization
- [What Consumes Context](Context-What-Consumes) - Understand costs
- [Minimal Example](Examples-CLAUDE-md-Minimal) - Bare minimum setup
