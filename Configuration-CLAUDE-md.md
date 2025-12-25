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

## See Also

- [Memory Architecture](Configuration-Memory-Architecture) - Priority levels
- [Settings](Configuration-Settings) - settings.json configuration
- [Permissions](Configuration-Permissions) - Allow/deny patterns
