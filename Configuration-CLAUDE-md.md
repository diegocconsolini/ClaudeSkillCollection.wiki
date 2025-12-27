# CLAUDE.md Configuration

CLAUDE.md provides project-specific instructions that Claude Code reads automatically at session start.

---

## Purpose

Use CLAUDE.md to:
- Define coding standards and patterns
- Document project structure
- Set behavioral guidelines
- Provide context Claude needs for your project

---

## File Locations

See [Memory Architecture](Configuration-Memory-Architecture) for the complete 5-level priority system.

| Location | Scope | Shared |
|----------|-------|--------|
| `./CLAUDE.md` | Project root | Yes (git) |
| `./CLAUDE.local.md` | Personal overrides | No (gitignored) |
| `~/.claude/CLAUDE.md` | Global personal | No |
| `./.claude/rules/*.md` | Modular rules | Yes (git) |

---

## Effective Structure

```markdown
# Project Name

Brief description of what this project does.

## Tech Stack
- Language: TypeScript
- Framework: React
- Database: PostgreSQL

## Project Structure
src/
├── components/   # React components
├── services/     # Business logic
├── utils/        # Helpers
└── types/        # TypeScript types

## Commands
npm run dev      # Development server
npm run test     # Run tests
npm run build    # Production build

## Coding Standards
- Use functional components with hooks
- Prefer async/await over promises
- All functions must have JSDoc comments

## Important Files
- src/config.ts - Environment configuration
- src/api/index.ts - API routes
- .env.example - Required environment variables

## Don't
- Don't modify files in vendor/
- Don't commit .env files
- Don't use `any` type in TypeScript
```

---

## Best Practices

### DO Include
- Build/test commands (saves lookup time)
- Project structure overview
- Critical patterns to follow
- Files to never modify
- Tech stack information

### DON'T Include
- Lengthy documentation (use README instead)
- Historical context
- Marketing content
- Redundant info from README
- Obvious conventions

---

## Local Overrides

Create `CLAUDE.local.md` for personal preferences (add to `.gitignore`):

```markdown
# My Local Preferences

## Environment
- My API key: Use $DEV_API_KEY
- Local DB: postgresql://localhost/mydb

## Preferences
- I prefer verbose explanations
- Always run tests before committing
- Use TypeScript strict mode
```

---

## Path-Specific Rules

Rules in `.claude/rules/` can target specific files using YAML frontmatter:

```markdown
# .claude/rules/react.md
---
paths: src/components/**/*.tsx
---

# React Component Rules
- Use functional components
- Prefer hooks over HOCs
- Include prop types
```

**Supported glob patterns:**
- `**/*.ts` - All TypeScript files
- `src/**/*` - All files in src
- `*.md` - All markdown in current dir
- `{src,lib}/**/*.ts` - Multiple directories

---

## Importing Other Files

CLAUDE.md can import content from other files:

```markdown
See @README for project overview.
See @package.json for available commands.

# Git Workflow
@docs/git-instructions.md

# Personal Preferences
@~/.claude/my-project-instructions.md
```

**Rules:**
- Supports relative and absolute paths
- Imports not evaluated inside code blocks
- Maximum depth: 5 hops
- View loaded memories with `/memory` command

---

## Examples

See the [CLAUDE.md Examples](Examples-CLAUDE-md-Minimal) for ready-to-use templates:
- [Minimal](Examples-CLAUDE-md-Minimal)
- [TypeScript Project](Examples-CLAUDE-md-TypeScript)
- [Python Project](Examples-CLAUDE-md-Python)
- [Monorepo](Examples-CLAUDE-md-Monorepo)

---

## Global vs Project Split

Optimize context by separating global preferences from project-specific instructions.

### Global (`~/.claude/CLAUDE.md`)

Content that applies to **all** your projects:

```markdown
# Global Rules

## Behavior
- Be skeptical and concise
- Prefer AskUserQuestion tool over guessing
- No flattery

## Session Start
If project uses GitHub: `gh issue list --state open --limit 5`

## Coding Rules
- NO partial implementations
- NO code duplication
- NO dead code
- NO over-engineering
```

### Project (`./.claude/CLAUDE.md`)

Content specific to **this** project:

```markdown
# Project Session

## Issue Workflow
1. Read: `gh issue view {n}`
2. Work
3. Update: `gh issue comment {n}`
4. Close: `gh issue close {n}`

## Sub-Agents
| Task | Agent |
|------|-------|
| Analyze logs | file-analyzer |
| Run tests | test-runner |
```

### Rules Split

| Content | Location | Why |
|---------|----------|-----|
| Personal behavior | `~/.claude/` | Your preferences everywhere |
| Coding standards | `~/.claude/rules/` | Universal conventions |
| Project workflow | `./.claude/` | Project-specific |
| Project tools/agents | `./.claude/rules/` | Project-specific |

### Benefits

- **Smaller project files**: Less to maintain per-project
- **Consistent experience**: Same behavior across all projects
- **Easier updates**: Change once, applies everywhere

---

## See Also

- [Memory Architecture](Configuration-Memory-Architecture) - Priority levels
- [Settings](Configuration-Settings) - settings.json configuration
- [Permissions](Configuration-Permissions) - Allow/deny patterns
- [Reduction Strategies](Context-Reduction-Strategies) - Optimize context
