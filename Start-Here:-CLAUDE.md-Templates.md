---
title: CLAUDE.md Templates
description: Choose the right CLAUDE.md template for your project size and complexity
parent: Start Here
nav_order: 3
---

# CLAUDE.md Templates: Finding Your Fit

CLAUDE.md files don't need to be massive. The right template depends on your project's complexity and team size. This guide helps you choose—and provides ready-to-use templates for each tier.

## Section 1: Which Structure Fits Your Project?

### Decision Tree

**Small Projects (< 5 files)**
- Single script, utility library, or minimal demo
- Use: **Minimal Template** (~50 lines)
- Store: Just `CLAUDE.md` in root
- Example: CLI tool, single package, data processing script

**Medium Projects (5-20 files)**
- Typical web app, library with docs, small service
- Use: **Standard Template** (~80 lines)
- Store: `CLAUDE.md` + 2-3 files in `.claude/rules/`
- Example: Flask API, Next.js app, Python package

**Complex Projects (20+ files, monorepo)**
- Microservices, large monorepo, multi-team workspace
- Use: **Modular Structure** (~110 lines main + 5+ rules files)
- Store: `CLAUDE.md` + 5+ focused `.claude/rules/` files
- Example: Kubernetes services, Next.js + backend, polyglot monorepo

Choose the simplest option that fits your project today—you can always expand later.

---

## Section 2: Minimal Template

Use this for projects with a single clear purpose and under 5 key files.

```markdown
---
title: Project Name
---

# Project Name

Brief description of what this does.

## Tech Stack

- Node.js 18+ / Python 3.10+ / [runtime]
- [Key framework: Express, FastAPI, etc.]
- [Key library if important]

## Quick Start

\`\`\`bash
npm install              # Install dependencies
npm run dev             # Start dev server
npm run test            # Run tests
npm run build           # Build for production
\`\`\`

## Key Patterns

- All routes in `src/routes/`, controllers in `src/controllers/`
- Configuration from environment variables in `.env.example`
- Database migrations in `db/migrations/` (date-stamped)

## Important Files

- `src/index.js` — Application entry point
- `.env.example` — Copy to `.env` and fill in values
- `package.json` — Dependencies and scripts

## Constraints

- No secrets in version control (use `.env` and `.env.example`)
- All async operations use async/await (not promises)
- Tests required for all public functions
```

**Length:** ~45 lines. Saves ~200 tokens per session.

---

## Section 3: Standard Template

Use this for typical web apps, services, or libraries (5-20 files).

```markdown
---
title: Project Name
---

# Project Name

One-sentence description. Two-sentence explanation of why it exists.

## Tech Stack

- **Runtime:** Node.js 18+
- **Framework:** Express.js 4.18
- **Database:** PostgreSQL 14+
- **Testing:** Jest 29+

## Architecture

Key directories and their purposes:

- `src/` — All application code
  - `routes/` — HTTP endpoints
  - `controllers/` — Business logic
  - `services/` — Database and external service calls
  - `middleware/` — Express middleware (auth, logging)
  - `utils/` — Shared helper functions
- `db/` — Database migrations (date-stamped) and seeds
- `tests/` — Unit and integration tests (mirror `src/` structure)
- `config/` — Environment-specific configuration

## Quick Commands

```bash
npm run dev          # Start dev server (port 3000)
npm run test         # Run Jest with coverage
npm run build        # Build for production
npm run migrate      # Run pending database migrations
npm run seed         # Seed database with test data
```

## Error Handling

- All async errors caught with try/catch
- HTTP errors use standard status codes: 400 (bad input), 401 (auth), 404 (not found), 500 (server error)
- Errors logged with context (user ID, request ID, timestamp)
- User-facing errors never leak internal stack traces

## Testing Strategy

- Unit tests for all business logic (services, utils)
- Integration tests for all API endpoints
- Test database seeded before each test suite
- Minimum 80% code coverage for `src/`

## Setup

1. Copy `.env.example` to `.env` and fill required variables
2. Run `npm install`
3. Run `npm run migrate` to set up database
4. Run `npm run seed` for test data (optional)
5. Run `npm run dev` and visit `http://localhost:3000`

## Important Files

- `.env.example` — Copy this, fill values, rename to `.env`
- `src/index.js` — Express app setup and server start
- `db/migrations/` — Add new migrations here when schema changes

## Constraints

- No secrets in code (use environment variables)
- All async operations use async/await
- All public functions have tests and JSDoc comments
- Database queries via ORM, never raw SQL strings
```

**Length:** ~95 lines. Saves ~350 tokens per session.

**Supporting Rules Files:**

Create `.claude/rules/coding.md`:
```markdown
# Coding Standards

## JavaScript/Node.js

- Use `const` by default, `let` for reassignment, never `var`
- Format with Prettier (configured in `.prettierrc`)
- Lint with ESLint (configured in `.eslintrc.js`)

## SQL/Migrations

- Migrations are immutable: never edit past migrations
- Each migration is a single logical change
- Name migrations: `YYYYMMDDHHMMSS_description.sql`
```

Create `.claude/rules/workflow.md`:
```markdown
# Development Workflow

## Git Commits

- Format: `type(scope): description`
- Types: feat, fix, refactor, test, docs
- Example: `feat(auth): add JWT refresh tokens`

## Pull Requests

- One feature per PR
- Tests must pass
- Code must have 80%+ coverage
```

---

## Section 4: Before/After Example

**Real Case: ecommerce-api**

**Before:** Bloated CLAUDE.md (991 lines)
- 15 different rule sections mixed together
- Repetitive constraints mentioned 3+ times each
- Style guide for front-end (irrelevant to backend project)
- Entire API endpoint reference in CLAUDE.md
- Every decision and historical note included

**After:** Clean modular structure (110 lines main + 4 rules)
- `CLAUDE.md` — Purpose, tech stack, architecture, quick commands (110 lines)
- `.claude/rules/coding.md` — JavaScript and SQL conventions (25 lines)
- `.claude/rules/workflow.md` — Git and PR process (20 lines)
- `.claude/rules/testing.md` — Test naming and coverage (15 lines)
- `.claude/rules/api.md` — API versioning and status codes (30 lines)

**Result:**
- Reduced per-session context by ~1,700 tokens
- Each rule file is skimmable (under 40 lines)
- Easier to update one aspect without touching everything
- New team members reference the right file for their question

**Why it worked:**
- Rules files are optional—Claude loads only when relevant
- Short, focused files = faster reading + better retention
- Main CLAUDE.md stays under 120 lines (sweet spot for context)

---

## Section 5: Checklist

Before you're done, verify your CLAUDE.md:

- [ ] **Tech stack** — Every language, runtime, and framework listed with versions
- [ ] **3-5 common commands** — Copy/pasteable and actually work
- [ ] **One architectural pattern** — How are files organized? Why?
- [ ] **Under 150 lines** — If longer, move sections to `.claude/rules/`
- [ ] **No secrets** — No API keys, passwords, or internal URLs
- [ ] **No style guides** — Skip linting rules, prettier config, or formatting wars
- [ ] **No historical notes** — Skip "we used to use X but switched to Y"
- [ ] **Links to actual files** — If mentioning `.env.example`, it exists

---

## Next Steps

- **Start small:** Begin with the Minimal Template, expand as needed
- **Use rules files:** When CLAUDE.md hits 120 lines, split to `.claude/rules/`
- **Share with teammates:** "Copy this template" → saves everyone 30 minutes
- **Iterate:** Your CLAUDE.md evolves with your project

See [Memory Architecture](Memory-Architecture.md) for how Claude loads these files during sessions.
